# Database Schema

All runtime data is persisted in **SQLite** (WAL mode) via **Drizzle ORM**, running exclusively in the root container (see [[Design-Rules]] INV-04). Non-root containers stream log events to root via WebSocket (see [[WebSocket-Protocol]]). The schema is defined in `src/store/schema.ts`.

**Single-writer model:** SQLite in WAL mode supports concurrent reads but only one writer at a time. All write operations are serialized through the root container's orchestrator. High-frequency operations (heartbeats, log events) use batched inserts to minimize write contention. If multi-user scaling is needed, migration to PostgreSQL is the recommended path.

---

## Tables

### tasks

Stores tasks dispatched to teams. Supports DAG tracking via `blocked_by`.

```sql
CREATE TABLE tasks (
  id              TEXT PRIMARY KEY,
  parent_id       TEXT NOT NULL DEFAULT '',
  team_slug       TEXT NOT NULL DEFAULT '',
  agent_aid       TEXT NOT NULL DEFAULT '',
  title           TEXT NOT NULL DEFAULT '',
  status          TEXT NOT NULL DEFAULT 'pending' CHECK(status IN ('pending','active','completed','failed','escalated','cancelled')),
  prompt          TEXT NOT NULL DEFAULT '',
  result          TEXT NOT NULL DEFAULT '',
  error           TEXT NOT NULL DEFAULT '',
  blocked_by      TEXT,            -- JSON array of task IDs, NULL if none
  priority        INTEGER NOT NULL DEFAULT 0,
  retry_count     INTEGER NOT NULL DEFAULT 0,
  max_retries     INTEGER NOT NULL DEFAULT 0,
  created_at      INTEGER NOT NULL, -- timestamp_ms
  updated_at      INTEGER NOT NULL, -- timestamp_ms
  completed_at    INTEGER           -- timestamp_ms, NULL if not completed
);
```

The `priority` field influences scheduling order but does not override `blocked_by` dependencies. The `blocked_by` column stores a JSON array as TEXT; all reads and writes must be atomic within a single transaction.

### task_dependencies

Task dependencies are tracked via the `blocked_by` column on the `tasks` table (JSON array of task IDs). No separate junction table is required. SQLite's `json_each()` function supports queries like "find all tasks blocked by task X". See [Task Dependency System](#task-dependency-system) for resolution logic.

### messages

Stores chat messages from messaging channels.

```sql
CREATE TABLE messages (
  id              TEXT PRIMARY KEY,
  chat_jid        TEXT NOT NULL DEFAULT '',
  role            TEXT NOT NULL DEFAULT '',   -- user, assistant, system
  content         TEXT NOT NULL DEFAULT '',
  type            TEXT NOT NULL DEFAULT '',
  timestamp       INTEGER NOT NULL            -- timestamp_ms
);
```

### sessions (chat_sessions)

Stores active chat sessions for each messaging channel.

```sql
CREATE TABLE chat_sessions (
  chat_jid              TEXT PRIMARY KEY,
  channel_type          TEXT NOT NULL DEFAULT '',   -- discord, whatsapp, api, cli
  last_timestamp        INTEGER NOT NULL,           -- timestamp_ms
  last_agent_timestamp  INTEGER NOT NULL,           -- timestamp_ms
  session_id            TEXT NOT NULL DEFAULT '',    -- SDK session ID for resume
  agent_aid             TEXT NOT NULL DEFAULT ''     -- agent handling this session
);
```

### log_entries

Unified log table. All log events land here. Specialized tables (below) link back via `log_entry_id` for structured querying.

```sql
CREATE TABLE log_entries (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  level           INTEGER NOT NULL DEFAULT 0,    -- 0=trace,10=debug,20=info,30=warn,40=error,50=audit
  event_type      TEXT NOT NULL DEFAULT '',       -- tool_call, task_event, decision, system, etc.
  component       TEXT NOT NULL DEFAULT '',
  action          TEXT NOT NULL DEFAULT '',
  message         TEXT NOT NULL DEFAULT '',
  params          TEXT NOT NULL DEFAULT '',       -- JSON string (redacted)
  team_slug       TEXT NOT NULL DEFAULT '',
  task_id         TEXT NOT NULL DEFAULT '',
  agent_aid       TEXT NOT NULL DEFAULT '',
  request_id      TEXT NOT NULL DEFAULT '',
  correlation_id  TEXT NOT NULL DEFAULT '',
  error           TEXT NOT NULL DEFAULT '',
  duration_ms     INTEGER NOT NULL DEFAULT 0,
  created_at      INTEGER NOT NULL               -- timestamp_ms
);
```

Level values: `trace=0`, `debug=10`, `info=20`, `warn=30`, `error=40`, `audit=50`. See [[Control-Plane]] for the full logging architecture, sink system, and retention policies.

### task_events

Task lifecycle events. One row per state transition. FK-linked to `log_entries` for unified querying.

```sql
CREATE TABLE task_events (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  log_entry_id    INTEGER NOT NULL REFERENCES log_entries(id),
  task_id         TEXT NOT NULL,
  from_status     TEXT NOT NULL DEFAULT '',       -- previous state (empty for creation)
  to_status       TEXT NOT NULL,                  -- new state
  agent_aid       TEXT NOT NULL DEFAULT '',       -- agent that triggered the transition
  reason          TEXT NOT NULL DEFAULT '',       -- e.g., 'completed', 'recovery', 'timeout'
  created_at      INTEGER NOT NULL               -- timestamp_ms
);
```

### tool_calls

Tool invocation records. Captured automatically by SDK `PreToolUse`/`PostToolUse` hooks. FK-linked to `log_entries`.

```sql
CREATE TABLE tool_calls (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  log_entry_id    INTEGER NOT NULL REFERENCES log_entries(id),
  tool_use_id     TEXT NOT NULL,                  -- SDK-assigned tool use ID
  tool_name       TEXT NOT NULL,
  agent_aid       TEXT NOT NULL,
  team_slug       TEXT NOT NULL DEFAULT '',
  task_id         TEXT NOT NULL DEFAULT '',
  params          TEXT NOT NULL DEFAULT '',       -- JSON string (redacted)
  result_summary  TEXT NOT NULL DEFAULT '',       -- truncated result for audit
  error           TEXT NOT NULL DEFAULT '',
  duration_ms     INTEGER NOT NULL DEFAULT 0,
  created_at      INTEGER NOT NULL               -- timestamp_ms
);
```

### decisions

LLM decision points. Logged when an agent makes a routing, escalation, or delegation decision. FK-linked to `log_entries`.

```sql
CREATE TABLE decisions (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  log_entry_id    INTEGER NOT NULL REFERENCES log_entries(id),
  decision_type   TEXT NOT NULL,                  -- 'routing', 'escalation', 'delegation', 'prioritization'
  agent_aid       TEXT NOT NULL,
  task_id         TEXT NOT NULL DEFAULT '',
  chosen_action   TEXT NOT NULL DEFAULT '',       -- what the agent decided to do
  alternatives    TEXT NOT NULL DEFAULT '',       -- JSON array of considered alternatives
  reasoning       TEXT NOT NULL DEFAULT '',       -- LLM's reasoning (for audit trail)
  created_at      INTEGER NOT NULL               -- timestamp_ms
);
```

### teams

Team configuration and state is derived from workspace `team.yaml` files and cached in root's in-memory org chart. The org chart tracks TID-to-config, TID-to-container, TID-to-member-AIDs, TID-to-lead-AID, TID-to-parent, TID-to-workspace-path, and slug-to-TID mappings. See [[Architecture]] for the org chart structure.

### agents

Agent configuration is derived from agent definition files and registered in the org chart. The agent registry tracks AID-to-config, AID-to-home-team, and AID-to-led-teams mappings.

### memory (agent_memories)

Two-tier storage: SQLite serves as a searchable index; workspace files under `<workspace>/memory/<agent-aid>/` are the source of truth.

```sql
CREATE TABLE agent_memories (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  agent_aid       TEXT NOT NULL,
  team_slug       TEXT NOT NULL,
  content         TEXT NOT NULL,
  memory_type     TEXT NOT NULL,     -- 'curated' or 'daily'
  created_at      INTEGER NOT NULL,  -- timestamp_ms
  deleted_at      INTEGER            -- timestamp_ms, NULL if active
);
```

Indexed by agent AID and team slug for cross-team queries. Rows are soft-deleted when agents or teams are removed, purged after 30 days.

### integrations

Stores integration configurations created via `create_integration`. New in v2.

```sql
CREATE TABLE integrations (
  id              TEXT PRIMARY KEY,
  team_id         TEXT NOT NULL,
  name            TEXT NOT NULL,
  config_path     TEXT NOT NULL DEFAULT '',
  status          TEXT NOT NULL DEFAULT 'proposed' CHECK(status IN ('proposed','validated','tested','approved','active','failed','rolled_back')),
  created_at      INTEGER NOT NULL                 -- timestamp_ms
);
```

See [[Self-Developing-Integrations]] for the integration lifecycle.

### credentials

Stores encrypted credentials managed via `get_credential` / `set_credential`. New in v2.

```sql
CREATE TABLE credentials (
  id              TEXT PRIMARY KEY,
  name            TEXT NOT NULL,
  encrypted_value TEXT NOT NULL,     -- AES-256-GCM encrypted
  team_id         TEXT NOT NULL,
  created_at      INTEGER NOT NULL   -- timestamp_ms
);
```

Credentials are scoped per-team. Encryption/decryption is handled by `KeyManager` at read/write time. See [[MCP-Tools#secret-management-tools-2]].

---

## Indexes

| Table | Index Name | Column(s) |
|-------|-----------|-----------|
| tasks | idx_tasks_parent_id | parent_id |
| tasks | idx_tasks_team_slug | team_slug |
| tasks | idx_tasks_agent_aid | agent_aid |
| tasks | idx_tasks_status | status |
| messages | idx_messages_chat_jid | chat_jid |
| messages | idx_messages_timestamp | timestamp |
| log_entries | idx_log_entries_level | level |
| log_entries | idx_log_entries_event_type | event_type |
| log_entries | idx_log_entries_component | component |
| log_entries | idx_log_entries_team_slug | team_slug |
| log_entries | idx_log_entries_task_id | task_id |
| log_entries | idx_log_entries_agent_aid | agent_aid |
| log_entries | idx_log_entries_request_id | request_id |
| log_entries | idx_log_entries_correlation_id | correlation_id |
| log_entries | idx_log_entries_created_at | created_at |
| task_events | idx_task_events_task_id | task_id |
| task_events | idx_task_events_log_entry_id | log_entry_id |
| task_events | idx_task_events_created_at | created_at |
| tool_calls | idx_tool_calls_tool_name | tool_name |
| tool_calls | idx_tool_calls_agent_aid | agent_aid |
| tool_calls | idx_tool_calls_task_id | task_id |
| tool_calls | idx_tool_calls_log_entry_id | log_entry_id |
| tool_calls | idx_tool_calls_created_at | created_at |
| decisions | idx_decisions_decision_type | decision_type |
| decisions | idx_decisions_agent_aid | agent_aid |
| decisions | idx_decisions_log_entry_id | log_entry_id |
| decisions | idx_decisions_created_at | created_at |
| agent_memories | idx_memories_agent_aid | agent_aid |
| agent_memories | idx_memories_team_slug | team_slug |
| integrations | idx_integrations_team_id | team_id |
| credentials | idx_credentials_team_id | team_id |
| credentials | idx_credentials_name | name |

---

## Store Interfaces

All store interfaces use Drizzle ORM with SQLite (WAL mode). Methods throw on database error. Defined in `src/domain/interfaces.ts`.

### TaskStore

```typescript
interface TaskStore {
  create(task: Task): Promise<void>;
  get(id: string): Promise<Task>;
  update(task: Task): Promise<void>;
  delete(id: string): Promise<void>;
  listByTeam(teamSlug: string): Promise<Task[]>;
  listByStatus(status: TaskStatus): Promise<Task[]>;
  getSubtree(rootID: string): Promise<Task[]>;
  getBlockedBy(taskId: string): Promise<string[]>;
  unblockTask(taskId: string, completedDependencyId: string): Promise<boolean>;
  retryTask(taskId: string): Promise<boolean>;
  validateDependencies(taskId: string, blockedByIds: string[]): Promise<void>;
}
```

`unblockTask` removes a completed dependency from `blocked_by` and returns `true` if the task is now fully unblocked. `retryTask` increments `retry_count` and resets status to `pending` if retries remain. `validateDependencies` uses DFS to detect cycles before adding dependencies, throwing `CycleDetectedError` if a cycle would result.

### MessageStore

```typescript
interface MessageStore {
  create(msg: Message): Promise<void>;
  getByChat(chatJID: string, since: Date, limit: number): Promise<Message[]>;
  getLatest(chatJID: string, n: number): Promise<Message[]>;
  deleteByChat(chatJID: string): Promise<void>;
  deleteBefore(before: Date): Promise<number>;
}
```

### LogStore

`create` accepts an array for batch insert. `deleteBefore` returns the count of deleted rows. `deleteByLevelBefore` supports tiered retention (different retention per log level).

```typescript
interface LogStore {
  create(entries: LogEntry[]): Promise<void>;
  query(opts: LogQueryOpts): Promise<LogEntry[]>;
  deleteBefore(before: Date): Promise<number>;
  deleteByLevelBefore(level: number, before: Date): Promise<number>;
  count(): Promise<number>;
  getOldest(limit: number): Promise<LogEntry[]>;
}
```

### TaskEventStore

```typescript
interface TaskEventStore {
  create(event: TaskEvent): Promise<void>;
  getByTask(taskId: string): Promise<TaskEvent[]>;
  getByLogEntry(logEntryId: number): Promise<TaskEvent | null>;
}
```

### ToolCallStore

```typescript
interface ToolCallStore {
  create(call: ToolCall): Promise<void>;
  getByTask(taskId: string): Promise<ToolCall[]>;
  getByAgent(agentAid: string, since: Date): Promise<ToolCall[]>;
  getByToolName(toolName: string, since: Date): Promise<ToolCall[]>;
}
```

### DecisionStore

```typescript
interface DecisionStore {
  create(decision: Decision): Promise<void>;
  getByTask(taskId: string): Promise<Decision[]>;
  getByAgent(agentAid: string, since: Date): Promise<Decision[]>;
  getByType(type: string, since: Date): Promise<Decision[]>;
}
```

### SessionStore

`get` throws `NotFoundError` when the session does not exist.

```typescript
interface SessionStore {
  get(chatJID: string): Promise<ChatSession>;
  upsert(session: ChatSession): Promise<void>;
  delete(chatJID: string): Promise<void>;
  listAll(): Promise<ChatSession[]>;
}
```

### MemoryStore

Agent memory is scoped per-agent (not per-team) because multiple agents share a team workspace. Soft-delete with retention-based purge.

```typescript
interface MemoryStore {
  save(entry: MemoryEntry): Promise<void>;
  search(query: MemoryQuery): Promise<MemoryEntry[]>;
  getByAgent(agentAID: string): Promise<MemoryEntry[]>;
  deleteBefore(date: Date): Promise<number>;
  softDeleteByAgent(agentAID: string): Promise<number>;
  softDeleteByTeam(teamSlug: string): Promise<number>;
  purgeDeleted(olderThanDays: number): Promise<number>;
}
```

### Transactor

Transaction wrapper with auto-rollback. If the callback throws, the transaction rolls back and the error propagates.

```typescript
type TxHandle = unknown;
type TransactionCallback<T = void> = (tx: TxHandle) => Promise<T>;

interface Transactor {
  withTransaction<T = void>(fn: TransactionCallback<T>): Promise<T>;
}
```

---

## Task Dependency System

The `blocked_by` column stores a JSON array of task IDs that must complete before the blocked task can transition to `active`.

**Resolution on task completion:**

1. Query all tasks referencing the completed task ID in `blocked_by` (via `json_each()`).
2. Remove the completed task ID from each dependent's `blocked_by` list.
3. If a dependent's `blocked_by` becomes empty and it is in `pending` state, auto-start it.

This enables DAG execution: "Task C blocked by [A, B]" starts only after both A and B complete.

**Cycle prevention:** Before adding dependencies, `validateDependencies` performs a depth-first traversal from each dependency back through `blocked_by` chains. If the traversal reaches the original task, a `CycleDetectedError` is thrown and the dependency is rejected (mapped to `CYCLE_DETECTED` on the wire -- see [[WebSocket-Protocol]]).

**Blocked task rule:** A task cannot transition from `pending` to `active` while its `blocked_by` array is non-empty. The orchestrator enforces this at dispatch time.

**Atomic updates:** All `blocked_by` modifications (read-modify-write) must occur within a single transaction. Do not use string manipulation on the raw column value.

---

## Task Status Enum

Canonical states: `pending`, `active`, `completed`, `failed`, `escalated`, `cancelled`.

The authoritative state machine diagram and full transition table are in [[Architecture]] (Task State Machine section). The `status` column in the `tasks` table stores one of these six values as a `TEXT` field with a `CHECK` constraint.

---

## Tiered Retention

Log entries follow level-based retention policies enforced by a background job (default interval: 1 hour). Audit-level entries are never auto-deleted.

| Level | Retention | Configurable Key |
|-------|-----------|-----------------|
| `audit` (50) | Permanent | `log_retention.audit` |
| `error` (40) | 90 days | `log_retention.error` |
| `warn` (30) | 30 days | `log_retention.warn` |
| `info` (20) | 30 days | `log_retention.info` |
| `debug` (10) | 7 days | `log_retention.debug` |
| `trace` (0) | 3 days | `log_retention.trace` |

Retention is configured in `openhive.yaml` under `server.log_retention`. When entries are deleted, they are first exported to archive files if archiving is enabled. The `deleteByLevelBefore` method on `LogStore` handles per-level deletion. Cascade: deleting a `log_entries` row also deletes any linked rows in `task_events`, `tool_calls`, and `decisions` (via FK with `ON DELETE CASCADE`).

See [[Control-Plane]] for the full logging architecture and archive configuration.

---

## System Limits

Default operational limits prevent runaway recursion and resource exhaustion. All limits are configurable in `openhive.yaml` under the `limits:` key. These are tuneable per deployment, not hard limits.

| Limit | Default | Description |
|-------|---------|-------------|
| `max_depth` | 3 | Maximum team nesting depth (root = depth 0) |
| `max_teams` | 10 | Maximum teams per parent |
| `max_agents_per_team` | 5 | Maximum agents in a single team |
| `max_concurrent_tasks` | 50 | Maximum tasks in `active` state across all teams |
| `escalation_timeout_ms` | 300000 | Timeout for escalation chain resolution (5 min) |
| `team_creation_timeout_ms` | 120000 | Timeout for blocking `spawn_container` call (2 min) |

**Depth counting:** `max_depth` counts from root (depth 0). A team created by the main assistant is depth 1. Enforcement occurs in the `create_team` tool handler -- requests exceeding `max_depth` are rejected with `DEPTH_LIMIT_EXCEEDED`.

**Graceful enforcement:** When a limit is hit, the tool handler returns a descriptive error to the calling agent. The agent can adjust (e.g., reuse an existing team) or escalate to its lead. See [[Design-Rules]] for enforcement invariants.

---

## SQLite Configuration

| Pragma | Value | Purpose |
|--------|-------|---------|
| `journal_mode` | WAL | Write-ahead logging for read concurrency |
| `synchronous` | NORMAL | Balance between safety and performance |
| `busy_timeout` | 5000 | Wait up to 5s for write lock |
| `foreign_keys` | ON | Enforce referential integrity |

The single-writer model (root container only) avoids write contention. WAL mode allows non-root containers to read the database concurrently if direct access were ever needed, though the current design routes all reads through root as well.

---

## Cross-References

| Topic | Page |
|-------|------|
| WebSocket wire protocol and error codes | [[WebSocket-Protocol]] |
| Tool catalog (create_task, save_memory, etc.) | [[MCP-Tools]] |
| Design invariants (INV-04: single SQLite writer) | [[Design-Rules]] |
| System architecture and org chart | [[Architecture]] |
| Integration lifecycle | [[Self-Developing-Integrations]] |
| Container lifecycle and provisioning | [[Control-Plane]] |
