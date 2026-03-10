# OpenHive - Database Schema

## Overview

All runtime data is persisted in **SQLite** (WAL mode) via **Drizzle ORM**, running exclusively in the root container (see [[Design Rules#inv-04]]). Non-root containers stream log events to root via WebSocket. The schema is defined in `backend/src/store/schema.ts`.

> **Single-Writer Model:** SQLite in WAL mode supports concurrent reads but only one writer at a time. For a single-user system this is acceptable -- write operations are serialized through the root container's orchestrator. High-frequency operations (heartbeats, log events) should use batched inserts (e.g., accumulate for 1-2 seconds, then write in a single transaction) to minimize write contention. If multi-user scaling is needed in the future, migration to PostgreSQL is the recommended path.

## Tables

### Table: tasks

Stores tasks dispatched to teams. Supports DAG tracking via parent_id.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | text | PK | Unique task identifier |
| parent_id | text | NOT NULL, default '' | Parent task ID (for DAG/subtask tracking) |
| team_slug | text | NOT NULL, default '' | Team this task is dispatched to |
| agent_aid | text | NOT NULL, default '' | Agent assigned to this task |
| jid | text | NOT NULL, default '' | Chat/channel JID (links task to conversation) |
| status | integer | NOT NULL, default 0 | Task lifecycle status |
| prompt | text | NOT NULL, default '' | Task prompt/instructions |
| result | text | NOT NULL, default '' | Task result (on completion) |
| error | text | NOT NULL, default '' | Error message (on failure) |
| priority | integer | NOT NULL, default 0 | Task urgency (higher = more urgent). Influences scheduling order but does not override `blocked_by` dependencies. |
| retry_count | integer | NOT NULL, default 0 | Number of retries attempted so far |
| max_retries | integer | NOT NULL, default 0 | Maximum allowed retries (0 = no retry). When `retry_count >= max_retries`, `failed` is terminal. Set to 0 for no retries (default). |
| created_at | integer (timestamp_ms) | NOT NULL | Creation timestamp |
| updated_at | integer (timestamp_ms) | NOT NULL | Last update timestamp |
| completed_at | integer (timestamp_ms) | NULLABLE | Completion timestamp (null if not completed) |
| blocked_by | text | NULLABLE | JSON array of task IDs that must complete before this task can start |

### Table: task_dependencies

Task dependencies are tracked via the `blocked_by` column on the `tasks` table (JSON array of task IDs). See [Task Dependency System](#task-dependency-system) below for details on how dependencies are resolved.

### Table: messages

Stores chat messages from messaging channels.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | text | PK | Unique message identifier |
| chat_jid | text | NOT NULL, default '' | Chat/channel JID this message belongs to |
| role | text | NOT NULL, default '' | Message role (user, assistant, system) |
| content | text | NOT NULL, default '' | Message content body |
| timestamp | integer (timestamp_ms) | NOT NULL | Message timestamp |

### Table: sessions (chat_sessions)

Stores active chat sessions for each messaging channel JID.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| chat_jid | text | PK | Chat/channel JID (primary key) |
| channel_type | text | NOT NULL, default '' | Channel type (discord, whatsapp, api, cli) |
| last_timestamp | integer (timestamp_ms) | NOT NULL | Last message timestamp |
| last_agent_timestamp | integer (timestamp_ms) | NOT NULL | Last agent response timestamp |
| session_id | text | NOT NULL, default '' | SDK session ID for resume |
| agent_aid | text | NOT NULL, default '' | Agent AID handling this session |

### Table: log_events (log_entries)

Stores structured log entries written to the database. Verbose logging with all parameters.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | integer | PK, autoincrement | Auto-incrementing log entry ID |
| level | integer | NOT NULL, default 0 | Log severity level |
| component | text | NOT NULL, default '' | Source component name |
| action | text | NOT NULL, default '' | Action being performed |
| message | text | NOT NULL, default '' | Human-readable log message |
| params | text | NOT NULL, default '' | Structured parameters (JSON string) |
| team_name | text | NOT NULL, default '' | Team context for this log entry |
| task_id | text | NOT NULL, default '' | Associated task ID |
| agent_name | text | NOT NULL, default '' | Associated agent name |
| request_id | text | NOT NULL, default '' | Request correlation ID |
| error | text | NOT NULL, default '' | Error details (if applicable) |
| duration_ms | integer | NOT NULL, default 0 | Operation duration in milliseconds |
| created_at | integer (timestamp_ms) | NOT NULL | Log entry timestamp |

### Table: teams

Team configuration and state is derived from workspace `team.yaml` files and cached in the root's in-memory org chart. The org chart tracks:

- TID to team config
- TID to container ID / WebSocket connection
- TID to member AIDs
- TID to lead AID
- TID to parent team
- TID to nested workspace path (e.g. `.run/workspace/teams/team-a/`)
- slug to TID (workspace lookups use slug)

### Table: org_chart

The org chart is maintained in-memory at root, derived from config files and `org_chart_update` WebSocket messages. The agent registry tracks:

- AID to agent config (definition file, skills, provider)
- AID to home team (which container the agent runs in)
- AID to led teams (which teams this agent leads)

### Table: agent_memories

Part of the agent memory system's two-tier storage. The SQLite `agent_memories` table serves as a searchable index (the workspace files under `<workspace>/memory/<agent-aid>/` are the source of truth).

- Indexed by agent AID and team slug for cross-team memory queries
- Supports search and analytics across all agents
- Rows are soft-deleted when agents or teams are removed (purged after 30 days)

## Indexes

| Table | Index Name | Column(s) |
|-------|-----------|-----------|
| tasks | idx_tasks_parent_id | parent_id |
| tasks | idx_tasks_team_slug | team_slug |
| tasks | idx_tasks_agent_aid | agent_aid |
| tasks | idx_tasks_jid | jid |
| tasks | idx_tasks_status | status |
| messages | idx_messages_chat_jid | chat_jid |
| messages | idx_messages_timestamp | timestamp |
| log_entries | idx_log_entries_level | level |
| log_entries | idx_log_entries_component | component |
| log_entries | idx_log_entries_team_name | team_name |
| log_entries | idx_log_entries_task_id | task_id |
| log_entries | idx_log_entries_request_id | request_id |
| log_entries | idx_log_entries_created_at | created_at |
| chat_sessions | _(PK only)_ | chat_jid |

## Task Dependency System

The `blocked_by` column stores a JSON array of task IDs that must complete before the blocked task can transition to `running`. When a task completes, the orchestrator:

1. Queries all tasks that reference the completed task ID in their `blocked_by` field
2. Removes the completed task ID from each dependent's `blocked_by` list
3. If a dependent's `blocked_by` becomes empty AND it is in `pending` state, auto-starts it

This enables DAG execution: "Task C blocked by A,B" will only start after both A and B complete.

> **Atomic Updates:** `blocked_by` is a JSON array stored as TEXT. All reads and writes must be atomic -- read the full array, modify, write back within a single transaction. SQLite's `json_each()` function can be used for queries like "find all tasks blocked by task X". Do not use string manipulation (split/join) on the raw column value.

## Task Status Enum

Canonical task states: `pending -> running -> completed | failed | cancelled | escalated`.

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running : Orchestrator dispatches to agent
    pending --> cancelled : Parent cancels
    pending --> escalated : All blockers terminal (auto-escalate)
    running --> completed : Success
    running --> failed : Agent error or crash
    running --> cancelled : Parent cancels
    running --> escalated : Agent requests escalation
    failed --> pending : Retry (if retries remaining)
    failed --> escalated : No retries remaining, escalate to lead
    escalated --> pending : Lead resolves and re-queues
    completed --> [*]
    cancelled --> [*]
```

| Status | Description | Allowed Transitions |
|--------|-------------|---------------------|
| pending | Task created, awaiting dispatch | running, cancelled, escalated |
| running | Agent actively working on the task | completed, failed, cancelled, escalated |
| completed | Task finished successfully (terminal) | _(terminal)_ |
| failed | Task failed with error | pending (retry), escalated |
| cancelled | Task cancelled by parent (terminal) | _(terminal)_ |
| escalated | Task escalated to team lead for resolution | pending (lead re-queues) |

### State Transition Matrix

All valid task state transitions:

| From | To | Trigger |
|------|----|---------|
| pending | running | Orchestrator dispatches to agent |
| pending | cancelled | Parent cancels |
| pending | escalated | All blockers reached terminal failed/cancelled state |
| running | completed | Agent finishes successfully |
| running | failed | Agent error or crash |
| running | cancelled | Parent cancels |
| running | escalated | Agent explicitly requests escalation |
| failed | pending | Retry (if retries_remaining > 0) |
| failed | escalated | No retries remaining, auto-escalate to team lead |
| escalated | pending | Lead resolves the escalation and re-queues the task |

> **Recovery:** The `failed -> pending` transition is the only recovery path. Tasks track `retry_count` and `max_retries` (default: 0). When `retry_count >= max_retries`, the task remains in `failed` as a terminal state. Automatic retry is opt-in per task dispatch.

**cancel_task semantics:** `cancel_task` targets a single task, not the container. The container orchestrator stops only the SDK session executing the cancelled task's agent. Other agents and tasks in the same container continue running. Subtasks of the cancelled task are also cancelled (cascade). A separate `stop_team`/`delete_team` tool handles full container shutdown.

## Container Status Enum

Canonical container states: `creating -> running -> stopping -> stopped -> removing -> removed -> failed`.

```mermaid
stateDiagram-v2
    [*] --> creating
    creating --> running : Container started + WS connected
    creating --> failed : Docker create/start/connect error
    running --> stopping : Shutdown requested
    running --> failed : Crash or heartbeat timeout
    stopping --> stopped : Clean exit
    stopping --> failed : Stop timeout exceeded (force kill)
    stopped --> removing : Cleanup initiated
    stopped --> creating : Restart requested
    removing --> removed : Container removed
    removing --> failed : Remove error
    removed --> [*]
    failed --> creating : Retry
    failed --> removing : Cleanup
    failed --> [*]
```

| Status | Description | Allowed Transitions |
|--------|-------------|---------------------|
| creating | Docker container being created, started, and connecting via WS | running, failed |
| running | Fully operational, receiving heartbeats | stopping, failed |
| stopping | Shutdown requested, draining active tasks | stopped, failed |
| stopped | Clean exit, container still exists | removing, creating (restart) |
| removing | Container being removed from Docker | removed, failed |
| removed | Container fully removed (terminal) | _(terminal)_ |
| failed | Fatal error at any stage | creating (retry), removing (cleanup) |

## System Limits

Default operational limits prevent runaway recursion and resource exhaustion. All limits are configurable in `openhive.yaml` under a `limits:` key. See [[Design Rules]] for enforcement details.

| Limit | Default | Description |
|-------|---------|-------------|
| `max_depth` | 5 | Maximum team nesting depth (root = depth 0) |
| `max_teams` | 20 | Maximum total teams across all depths |
| `max_agents_per_team` | 10 | Maximum agents in a single team |
| `max_concurrent_tasks` | 50 | Maximum tasks in `running` state across all teams |
| `escalation_timeout_ms` | 300000 | Timeout for escalation chain resolution (5 min) |
| `team_creation_timeout_ms` | 120000 | Timeout for blocking `create_team` call (2 min) |

**Depth counting:** `max_depth` counts from root (depth 0). The main assistant's team is depth 0. A team created by the main assistant is depth 1. Enforcement occurs in the `create_team` tool handler -- requests exceeding `max_depth` are rejected with an error.

**Graceful enforcement:** When a limit is hit, the tool handler returns a descriptive error to the calling agent. The agent can then adjust its approach (e.g., reuse an existing team instead of creating a new one, or escalate to its lead for guidance).

## Failure Isolation & Recovery

Agent failure does NOT cascade-delete child teams or subtasks. The failure model follows the existing hierarchical escalation chain:

```
Agent crashes or times out
  |
Orchestrator logs failure (agent AID, task ID, error, elapsed time, last activity)
  |
Task status: running -> failed
  |
Orchestrator escalates to team lead (via existing escalation mechanism)
  |
Team lead evaluates and decides:
  +-- Retry: new SDK instance, same task (retryTask())
  +-- Reassign: dispatch task to a different agent
  +-- Escalate: forward to its own lead (up the chain)
  +-- Cancel: cancelTask() with optional cascade to subtasks
```

### SDK Instance Kill Chain

1. Agent timeout exceeded (default 30 min) or initialization timeout exceeded (default 60s)
2. Orchestrator sends **SIGTERM** to the SDK child process
3. 5-second grace period for cleanup
4. If still alive: **SIGKILL**
5. Task marked `failed`, escalated to team lead

### Root Restart Recovery

1. Root loads config files (`openhive.yaml`, `providers.yaml`)
2. Rebuilds org chart from config + workspace `team.yaml` files
3. Reconciles task states: `running` -> `pending` (agents may have lost progress)
4. Accepts container reconnections (containers use exponential backoff with jitter)
5. Issues fresh WS auth tokens (old tokens invalidated)
6. Replays completed-but-undelivered task results to reconnecting containers

---

See also: [[Core Interfaces#persistence-stores]], [[Architecture]], [[Design Rules#inv-04]]
