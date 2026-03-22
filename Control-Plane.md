# Control Plane

This page covers the internals of OpenHive's control plane: the root container's role as orchestrator, the container infrastructure, workspace layout, communication topology, logging, monitoring, and security. For the high-level architecture and philosophy, see [[Architecture]]. For the invariants referenced throughout, see [[Design-Rules]].

---

## Root as Control Plane

The root container is not a pass-through message bus. It actively orchestrates, validates, and audits every operation that crosses a container boundary (INV-10).

Core responsibilities:

- **Validation.** Every tool call arriving via WebSocket is validated at root before execution. Authorization checks confirm the caller's scope against the org chart.
- **Single writer.** Root is the only process that writes to SQLite (INV-04). Non-root containers forward data via WebSocket; root persists it.
- **Container lifecycle.** Root manages all Docker container operations -- create, start, stop, restart, health check, cleanup (INV-05).
- **Message routing.** All inter-container messages flow through root's WebSocket hub (INV-02). Root logs, authorizes, and routes each message.
- **Audit trail.** Every dispatch, escalation, tool call, and state transition is logged to both SQLite and stdout.

What root does NOT do:

- Execute leaf work. Agents in team containers do the actual task execution.
- Make behavioral decisions. Policy lives in skills; root enforces structural invariants (INV-09).
- Store state outside SQLite and workspace files. There is no external database or cache.

---

## Container Infrastructure

### Single Docker Image

All containers -- root and team -- run from the same `openhive` Docker image (INV-06). Role is determined entirely by environment variables at startup.

The image contains:

| Component | Purpose |
|---|---|
| Node.js runtime | Application execution |
| Claude Agent SDK | LLM-powered agent instances |
| MCP server | Tool registration and dispatch |
| `/app/common/` folder | Shared skills, scripts, and templates |

When `OPENHIVE_IS_ROOT=true`, root-only services activate: WebSocket hub server, SQLite database, REST API, Docker socket access, and channel adapters. Non-root containers run the orchestrator, agent executors, and a WebSocket client that connects back to root.

### Container Spawning

Root spawns team containers via the Docker API (dockerode). No other container calls Docker directly.

Each spawned container receives:

- **Workspace mount.** The team's workspace directory (host path) bind-mounted to `/app/workspace` (fixed internal path).
- **WebSocket connection.** Connection parameters to reach root's hub (`?team=<tid>&token=<token>`).
- **Role config.** Environment variables specifying team ID, team slug, and non-root mode.

Containers are ephemeral. They can be stopped and restarted without data loss because all durable state lives on the host filesystem (workspace bind mount) and in root's SQLite database.

### Docker Network

All containers run on a single Docker bridge network with inter-container communication (ICC) disabled.

```
openhive-network (bridge, ICC disabled)
  |
  +-- openhive-root   (OPENHIVE_IS_ROOT=true, host port 8080)
  +-- team-a           (WS client -> root)
  +-- team-b           (WS client -> root)
  +-- team-a1          (WS client -> root)
```

Containers communicate only via WebSocket through root. ICC is disabled at the network level to enforce INV-03 -- no direct container-to-container traffic is possible even if application code attempted it.

---

## What Ships in Every Container

Every container includes the `/app/common/` directory baked into the Docker image. This provides baseline capabilities for all agents regardless of team.

```
Container filesystem:

/app/common/                              <- Baked into image (read-only)
+-- skills/                               <- Shared skills
|   +-- escalation/SKILL.md
|   +-- memory-management/SKILL.md
|   +-- health-report/SKILL.md
|   +-- task-completion/SKILL.md
|   +-- integration-usage/SKILL.md
+-- scripts/                              <- I/O helper scripts
|   +-- send-email.py
|   +-- http-client.ts
|   +-- parse-rss.py
|   +-- render-template.ts
|   +-- format-html-email.ts
+-- templates/                            <- Reusable config templates
    +-- team-claude-md.tmpl
    +-- agent-definition.tmpl
    +-- integration-config.tmpl

/app/workspace/                           <- Mounted from host (read-write)
+-- team.yaml                             <- Team config (agents, system_prompt, coordinator_aid)
+-- .claude/
|   +-- agents/                           <- Agent definition files (<name>.md)
|   +-- skills/                           <- Team-specific skills
|   +-- CLAUDE.md                         <- SDK subprocess project context (tool catalog)
|   +-- settings.json                     <- Allowed tools for Claude Agent SDK
+-- .credentials/                         <- Credential store (<key>.txt files)
+-- memory/                               <- Agent memory storage
+-- work/                                 <- Working directory
+-- integrations/                         <- Integration configs
+-- plugins/
|   +-- sinks/                            <- Log sink plugins (.js + .yaml)
+-- teams/                                <- Nested sub-team workspaces
```

Properties:

- **Read-only.** `/app/common/` is part of the image. Agents read from it but cannot modify it.
- **One copy per container.** Not duplicated per agent or per workspace.
- **Team overrides.** A team skill with the same filename as a common skill takes precedence (full file shadow, not merge).
- **Scripts are I/O helpers.** Small utilities for HTTP, email, and RSS so integration configs do not reinvent these. See [[Skill-Standards]] for how skills reference common scripts.

---

## Workspace Layout

Workspaces are recursively nested under `.run/workspace/`. Each team's workspace lives inside its parent team's workspace, forming a tree that mirrors the team hierarchy on physical disk.

### Nested Workspace Layout

```
.run/workspace/                              <- Root workspace (recursive design — has team.yaml like all teams)
+-- team.yaml                                <- Root team config (system_prompt, coordinator_aid)
+-- .claude/
|   +-- agents/
|   +-- skills/
|   +-- CLAUDE.md
|   +-- settings.json
+-- .credentials/                            <- Root credential store
+-- work/
+-- integrations/
+-- plugins/
|   +-- sinks/                               <- log sink plugins
+-- teams/
|   +-- team-a/
|   |   +-- team.yaml
|   |   +-- .claude/
|   |   |   +-- agents/
|   |   |   +-- skills/
|   |   |   +-- CLAUDE.md
|   |   |   +-- settings.json
|   |   +-- .credentials/
|   |   +-- work/
|   |   +-- plugins/
|   |   |   +-- sinks/
|   |   +-- teams/
|   |       +-- team-a1/                  <- sub-team of Team A
|   |           +-- team.yaml
|   |           +-- .claude/
|   |           |   +-- agents/
|   |           |   +-- skills/
|   |           +-- .credentials/
|   |           +-- work/
|   +-- team-b/
|       +-- team.yaml
|       +-- .claude/
|       |   +-- agents/
|       |   +-- skills/
|       +-- .credentials/
|       +-- work/
```

Key properties:

- Physical disk mirrors team hierarchy. Team A1's workspace is physically nested under Team A's workspace.
- The main assistant creates sub-teams; workspaces nest under the parent's `teams/` directory.
- Root workspace is the top level (`.run/workspace/`). It has its own `team.yaml` — the same recursive pattern used by all team containers.
- `team.yaml` contains `system_prompt` (orchestrator/coordinator instructions), `coordinator_aid`, and agent references.
- Agent definition files (`.claude/agents/<name>.md`) are the source of truth for member system prompts. The `.md` file body is read at `container_init` time.
- `.claude/CLAUDE.md` serves the SDK subprocess (project context and tool catalog) — it is separate from agent system prompts.
- Parent teams can see child team files (Team A sees Team A1 at `/app/workspace/teams/team-a1/`).
- Sibling teams cannot see each other (Team A cannot see Team B's workspace).

### Container Mount Points

Every container uses the same internal path `/app/workspace`, mapped to the appropriate host directory:

| Container | Host Path | Container Path |
|---|---|---|
| Root | `.run/workspace/` | `/app/workspace` |
| Root (data) | `data/` | `/app/data` |
| Team A | `.run/workspace/teams/team-a/` | `/app/workspace` |
| Team A1 | `.run/workspace/teams/team-a/teams/team-a1/` | `/app/workspace` |
| Team B | `.run/workspace/teams/team-b/` | `/app/workspace` |

The fixed path contract means the same orchestrator code works identically in every container without path resolution logic. See [[Configuration-Schemas]] for workspace path resolution details.

---

## Nested Workspace Creation Flow

When a new team is requested, workspace creation follows a validated chain through root.

```mermaid
flowchart TD
    REQ["User requests team<br/>or main assistant decides to create"]
    VALIDATE["Root validates:<br/>depth limit (CON-01),<br/>team count (CON-02),<br/>slug uniqueness"]
    MKDIR["Workspace directory created<br/>under parent teams/ dir"]
    CONFIG["Config files generated:<br/>CLAUDE.md from template,<br/>agent definitions from template,<br/>team.yaml"]
    SPAWN["Docker container spawned<br/>(workspace bind-mounted)"]
    CONNECT["Container connects via WebSocket<br/>root sends container_init"]
    START["Member agents started<br/>in new container"]
    READY["Container reports ready<br/>root updates org chart"]

    REQ --> VALIDATE
    VALIDATE --> MKDIR
    MKDIR --> CONFIG
    CONFIG --> SPAWN
    SPAWN --> CONNECT
    CONNECT --> START
    START --> READY
```

### Team Provisioning Details

The TeamProvisioner handles workspace scaffolding. For each new team it creates:

1. **Workspace directory** under the parent's `teams/` directory.
2. **`.claude/` structure** with `agents/` and `skills/` subdirectories.
3. **CLAUDE.md** generated from the `team-claude-md.tmpl` template, populated with team purpose, delegation instructions, and parent context.
4. **Agent definitions** (`.claude/agents/<name>.md`) with YAML frontmatter (aid, name, description, model, tools) and a body that serves as the agent's system prompt.
5. **team.yaml** with team metadata (`slug`, `coordinator_aid`, `system_prompt`, agent references).
6. **`.credentials/`** directory for the file-backed credential store.
7. **`settings.json`** with allowed tools for the Claude Agent SDK subprocess.

Workspace is isolated at the container level (INV-08). The team container can only see its own workspace mount.

---

## Communication: Hub-and-Spoke Topology

All inter-container communication uses a hub-and-spoke model with root at the center.

```mermaid
graph TD
    Root["Root Container<br/>(WebSocket Hub)"]

    TA["Team A Container"]
    TB["Team B Container"]
    TA1["Team A1 Container"]
    TC["Team C Container"]

    TA -->|"WS"| Root
    TB -->|"WS"| Root
    TA1 -->|"WS"| Root
    TC -->|"WS"| Root

    Root -.->|"All messages route<br/>through root"| Root
```

Every message between containers passes through root's WebSocket hub, where it is:

1. **Authenticated.** Token-based auth verified on the WebSocket connection.
2. **Authorized.** Org chart checked to confirm the sender can reach the destination.
3. **Logged.** Source AID, destination AID, message type, correlation ID, and timestamp written to the audit trail.
4. **Routed.** Forwarded to the correct destination container.

There is no direct container-to-container communication (INV-03). For the WebSocket wire format and message types, see [[WebSocket-Protocol]].

### Hierarchy Enforcement

Messages only flow along the team hierarchy:

- **Main assistant to members.** The main assistant dispatches work to members in team containers.
- **Members to main assistant.** Members escalate to the main assistant via root.
- **Cross-team messages** must travel through the main assistant. There is no direct team-to-team communication.
- **Root can reach any container** directly because it is the ancestor of all teams.

This means a Team A member cannot send a message to a Team B member without the message traveling through root to the main assistant, then back down through root to Team B. Root enforces this at the routing layer.

### Channel Adapters

Channel adapters provide an abstraction for external messaging platforms. They bridge user-facing channels (Discord, Slack, email, CLI) to the internal message routing system.

The `ChannelAdapter` interface:

| Method | Purpose |
|---|---|
| `connect()` | Establish connection to the external platform |
| `disconnect()` | Tear down the connection cleanly |
| `sendMessage(msg)` | Send an outbound message to the channel |
| `onMessage(handler)` | Register a handler for inbound messages |

The `MessageRouter` maps incoming channel messages to the appropriate team or agent using two-tier routing (see [[Architecture]] for routing details). Channel adapters run exclusively in the root container -- non-root containers have no direct access to external platforms.

---

## Orchestrator

The orchestrator is the central coordination logic running in the root container. It ties together message routing, lifecycle management, and state tracking.

Core functions:

- **Tool call dispatch.** Receives tool calls from agents via WebSocket, validates authorization against the org chart, and dispatches to the appropriate handler.
- **Task lifecycle.** Creates tasks, tracks state transitions (see [[Architecture]] for the task state machine), enforces dependency ordering, and handles retries.
- **Team lifecycle.** Coordinates team creation, scope changes, and deletion through the TeamProvisioner and container manager.
- **Container lifecycle.** Starts, stops, restarts, and monitors containers through the Docker API.
- **Escalation routing.** Routes escalations upward through the hierarchy, tracking each hop with correlation IDs.

The orchestrator runs in all containers but with different capabilities. In non-root containers, it handles local agent execution and forwards cross-container operations to root via WebSocket. In root, it has full access to Docker, SQLite, and the message hub.

### Coordinator-Aware Dispatch and Escalation

When a team designates a coordinator (via `coordinator_aid` in `create_team` or `is_coordinator` in `create_agent`), the orchestrator adjusts two behaviors:

**Dispatch preference.** `getDispatchTarget` checks whether the team has a coordinator. If one exists and is idle, the coordinator receives the task. If the coordinator is busy, the orchestrator falls back to normal member selection. This is a preference, not a hard rule -- the coordinator is still a regular member.

**Escalation routing.** When a member escalates, the control plane checks whether the member's team has a coordinator. If so, the escalation routes to the coordinator first. The coordinator can resolve the escalation (sending `escalation_response` back down) or re-escalate upward to the main assistant. If the team has no coordinator, escalations go directly to the main assistant as before.

Coordinator behavior -- how it triages incoming tasks, when to re-dispatch vs. handle directly, when to re-escalate -- is defined by the `team-coordination` skill, not by infrastructure code (INV-09). The orchestrator only provides the routing preference; all decision-making lives in the skill layer.

### Agent Prompt Assembly

System prompts are assembled at `container_init` time from multiple sources. The assembly varies by agent role:

**Member agents.** The `.claude/agents/<name>.md` file body (everything after the YAML frontmatter `---` block) is the single source of truth for the system prompt. If no `.md` file exists, the agent's `description` from `team.yaml` is used as a fallback.

**Coordinator.** The coordinator's system prompt is built from three parts, concatenated in order:

1. `team.yaml` `system_prompt` field (team-level orchestration instructions)
2. Auto-generated team roster (list of all member agents with names, AIDs, and descriptions)
3. The coordinator's own `.md` file body (if present)

**Root assistant.** The root `team.yaml` `system_prompt` is generated at startup from `openhive.yaml` assistant config. It includes credential management instructions, agent description guidelines, and trigger notification guidance. The root reads this back from `team.yaml` as the single source of truth.

**`.claude/CLAUDE.md`** is a separate concern -- it provides project context to the Claude Agent SDK subprocess (tool catalog, usage instructions). It does not contribute to the agent's system prompt.

### Trigger Notifications

The `register_trigger` tool accepts an optional `reply_to` parameter specifying a channel JID (e.g., `discord:guild:channel` or `cli:local:0`) for routing trigger results back to a conversation. If `reply_to` is not provided, the system falls back to the most recent `origin_chat_jid` from the calling team's task history.

Failure notifications are sent for terminal task outcomes: when a triggered task reaches `Failed` or `Escalated` status, the notification is routed to the `reply_to` channel so the user is informed without polling.

---

## Idempotency and Dedup

All entry points into the system have deduplication to prevent double-execution from retries or network issues.

| Entry Point | Dedup Mechanism |
|---|---|
| Tool calls | `call_id` tracked in memory; duplicate `call_id` returns cached result |
| Webhook events | `request_id` from webhook payload; duplicates rejected with 409 |
| Channel messages | Platform-specific message ID checked against recent window |
| Proactive checks | `proactive_check_id` (date + agent AID) prevents duplicate dispatch |
| Escalation responses | `correlation_id` + direction prevents duplicate resolution |

Request IDs are tracked in a bounded in-memory set with a configurable TTL (default: 5 minutes). This provides constant-time lookup without unbounded memory growth. Duplicates are rejected immediately with an appropriate error code; the original result is returned where available.

---

## Logging

OpenHive uses a pluggable, leveled logging system. Every log entry flows through a central `Logger` that fans out to multiple **log sinks** -- pluggable output backends. Two sinks are built-in (SQLite and stdout); additional sinks can be added at runtime by the main assistant via the plugin system.

### Log Levels

Six log levels, each with a numeric value. Entries below `min_level` are discarded -- except `audit`, which always bypasses the level filter.

| Level | Value | Usage |
|---|---|---|
| `trace` | 0 | Verbose internal tracing, message payloads, loop iterations |
| `debug` | 10 | Detailed debugging, internal state, SDK hook data |
| `info` | 20 | Normal operations: task dispatch, container start, API requests |
| `warn` | 30 | Batch overflow, deprecation, non-critical issues |
| `error` | 40 | Failures: DB write error, container crash, SDK error |
| `audit` | 50 | Security events, permission checks, credential access, state transitions. Always logged regardless of `min_level`. |

### How Logging Is Triggered

Logging is instrumented at three layers:

**1. SDK Hooks (automatic tool call logging).** The Claude Agent SDK's `PreToolUse` and `PostToolUse` hooks automatically log every tool invocation without manual instrumentation in each tool handler. When an agent calls any MCP tool, the hooks fire and emit structured log entries:

```typescript
// Registered once per agent session at SDK init
const hooks = {
  PreToolUse: [new HookMatcher({ hooks: [async (input, toolUseId, ctx) => {
    logger.log({
      level: LogLevel.INFO,
      event_type: "tool_call_start",
      tool_name: input.tool_name,
      params: input.tool_input,  // redacted before storage
      agent_aid: containerConfig.agentAid,
      tool_use_id: toolUseId,
    });
    return {};
  }]})],
  PostToolUse: [new HookMatcher({ hooks: [async (output, toolUseId, ctx) => {
    logger.log({
      level: output.error ? LogLevel.ERROR : LogLevel.INFO,
      event_type: "tool_call_end",
      tool_use_id: toolUseId,
      duration_ms: output.duration_ms,
      error: output.error || null,
    });
    return {};
  }]})],
};
```

**2. Code-level instrumentation.** Infrastructure code logs at explicit points:

| Component | Events Logged | Level |
|---|---|---|
| Orchestrator | Task state transitions (`pending` → `active`, etc.) | `info` / `audit` |
| Container Manager | Container start, stop, health state changes | `info` |
| WebSocket Hub | Connection established, auth success/failure, message routed | `info` / `audit` |
| Escalation Router | Escalation dispatched, resolved, timed out | `info` / `warn` |
| TeamProvisioner | Team created, deleted, scope changed | `audit` |
| KeyManager | Credential accessed, rotated | `audit` |

**3. LLM decision logging.** When an agent makes a routing, escalation, or delegation decision, the skill instructs it to call `logger.log()` with `event_type: "decision"` and a `reasoning` field. This captures the LLM's thinking process for audit purposes.

### Pluggable Log Sink Interface

All log output flows through sink implementations. A sink receives batches of entries and writes them to a backend.

```typescript
interface LogSink {
  write(entries: LogEntry[]): Promise<void>;
  close(): Promise<void>;
}

// Optional interfaces for sinks that support querying or custom formatting
interface LogQuery {
  query(filter: LogFilter): Promise<LogEntry[]>;
}

interface LogFormatter {
  format(entry: LogEntry): string;
}

interface Redactor {
  redact(entry: LogEntry): LogEntry;
}
```

### Built-In Sinks

| Sink | Technology | Purpose |
|---|---|---|
| **SQLite** | Drizzle ORM + better-sqlite3 (WAL mode) | Web portal querying, structured search, retention management |
| **Stdout** | pino (JSON) | `docker logs` visibility, terminal debugging, log aggregator ingestion |

Both built-in sinks receive redacted entries. They are always active and cannot be removed.

### Plugin System (Hot-Reload Log Sinks)

The main assistant can create additional log sinks at runtime by writing plugin files to `workspace/plugins/sinks/`. Plugins are discovered and loaded automatically without container restart.

**Plugin directory structure:**

```
workspace/
└── plugins/
    └── sinks/
        ├── loggly.js        <- sink implementation (JS module)
        ├── loggly.yaml      <- sink config + credentials
        ├── elasticsearch.js
        └── elasticsearch.yaml
```

**Plugin contract.** Each `.js` file exports a default factory function that receives the parsed YAML config and returns a `LogSink`:

```javascript
// workspace/plugins/sinks/loggly.js
export default function createSink(config) {
  const token = config.token;
  const tag = config.tag || "openhive";
  const endpoint = `https://logs-01.loggly.com/bulk/${token}/tag/${tag}/`;
  return {
    async write(entries) {
      const body = entries.map(e => JSON.stringify({
        level: e.level, message: e.message, component: e.component,
        agent: e.agent_aid, task: e.task_id, timestamp: e.timestamp_ms,
      })).join("\n");
      await fetch(endpoint, { method: "POST", body,
        headers: { "Content-Type": "application/x-ndjson" } });
    },
    async close() {},
  };
}
```

**Plugin YAML config.** Credentials can be stored directly in the YAML file or resolved from the credential vault via the `_env` suffix convention:

```yaml
# workspace/plugins/sinks/loggly.yaml
name: loggly
enabled: true
min_level: warn          # only send warn+ to this sink
config:
  token: "actual-loggly-token"     # direct credential (option A)
  token_env: LOGGLY_TOKEN          # vault-resolved credential (option B)
  tag: openhive-prod
  batch_size: 100
```

Credential resolution order: if both `token` and `token_env` exist, the direct value (`token`) takes precedence. The `_env` suffix pattern resolves credentials from the vault at plugin load time via `KeyManager`.

**Hot-reload.** The `PluginManager` watches `workspace/plugins/sinks/` with a 500ms debounce. When a `.js` or `.yaml` file is created, modified, or deleted:

1. New/modified plugins: load the JS module via `import()` with cache-busting (`?t=<timestamp>`), parse the YAML config, call the factory, validate the returned object implements `LogSink` (shape check: `write` and `close` must be functions), and register the sink with the Logger.
2. Deleted plugins: call `close()` on the active sink and remove it from the Logger.
3. Disabled plugins (`enabled: false` in YAML): treated as deletion.

Runtime shape validation prevents malformed plugins from crashing the system. Factory errors are logged to the built-in sinks and the plugin is skipped.

### Log Entry Flow

```mermaid
graph LR
    SDK["SDK Hooks<br/>(PreToolUse/PostToolUse)"]
    Code["Infrastructure Code<br/>(orchestrator, hub, etc.)"]
    LLM["LLM Decisions<br/>(via skill instructions)"]

    SDK --> Log["Logger.log()"]
    Code --> Log
    LLM --> Log

    Log --> Filter{"Level Filter<br/>(audit bypasses)"}
    Filter -- "Below min_level" --> Discard["Discard"]
    Filter -- "At or above" --> Redact["Redactor"]
    Redact --> Batch["Batch Array"]
    Batch --> Flush{"Flush Trigger<br/>50 entries or 100ms"}
    Flush --> Sinks["Fan-out to all sinks"]
    Sinks --> S1["SQLite (built-in)"]
    Sinks --> S2["pino stdout (built-in)"]
    Sinks --> S3["Plugin sinks<br/>(Loggly, ES, etc.)"]
```

### Batch Writer

Entries are buffered in an internal batch array. Two mechanisms trigger a flush:

1. **Eager flush.** When the batch reaches 50 entries, `flush()` fires immediately.
2. **Periodic flush.** A 100ms interval timer flushes any partial batches.

Flushing is non-blocking. The batch array is swapped to a new empty array synchronously; the old batch is written to all sinks concurrently via `Promise.allSettled()`. If any sink's `write()` rejects, the failure is logged to stdout (pino) and the dropped count for that sink increments. One failing sink does not block or crash other sinks. The logger never crashes the process.

### Redaction

Every log entry passes through two redaction stages before reaching any sink:

**JSON params redaction.** Recursively walks the params object and replaces values of sensitive keys with `[REDACTED]`. Sensitive keys (case-insensitive): `api_key`, `master_key`, `oauth_token`, `token`, `authorization`, `secrets`.

**String message redaction.** Scans the message for `FIELD=value` patterns (where `FIELD` is an uppercased sensitive key) and replaces the value portion with `[REDACTED]`.

### Tiered Retention

Log entries in SQLite follow a tiered retention policy based on level. A background job runs on a configurable interval (default: 1 hour) and deletes expired entries.

| Level | Retention |
|---|---|
| `audit` | Permanent (never auto-deleted) |
| `error` | 90 days |
| `warn` | 30 days |
| `info` | 30 days |
| `debug` | 7 days |
| `trace` | 3 days |

Retention periods are configurable in `openhive.yaml`. When entries are deleted, they are first exported to gzip-compressed NDJSON archive files if archiving is enabled.

### Auto-Archive

Log archival runs on a 5-minute timer. When the entry count exceeds `max_entries` (default: 100,000), the archiver exports the oldest 1,000 entries to a gzip-compressed NDJSON file (`logs-YYYYMMDD-HHMMSS.json.gz`), deletes the archived rows from SQLite, and rotates old archive files to keep only `keep_copies` (default: 5).

Configuration in `openhive.yaml`:

```yaml
system:
  log_level: info          # min_level for built-in sinks (trace|debug|info|warn|error)
  log_retention:
    audit: permanent
    error: 90d
    warn: 30d
    info: 30d
    debug: 7d
    trace: 3d
    check_interval: 1h
  log_archive:
    enabled: true
    max_entries: 100000
    keep_copies: 5
    archive_dir: data/archives
```

---

## Monitoring: Heartbeat and Health

### Heartbeat Protocol

Every container sends a heartbeat to root at a configurable interval (CON-05, default: 30 seconds). Root tracks the last heartbeat timestamp per container.

- **Healthy.** Heartbeat received within the expected interval.
- **Degraded.** One missed heartbeat (30-60 seconds since last).
- **Unhealthy.** Heartbeat missed beyond the threshold (CON-06, default: 90 seconds / 3 missed heartbeats).
- **Unreachable.** WebSocket connection lost entirely.

### Container Lifecycle States

```mermaid
stateDiagram-v2
    [*] --> starting
    starting --> running : Container connected + ready
    running --> degraded : 1 missed heartbeat
    degraded --> running : Heartbeat received
    degraded --> unhealthy : Threshold exceeded (90s)
    running --> unhealthy : Threshold exceeded (90s)
    unhealthy --> running : Recovery succeeds
    unhealthy --> stopping : Recovery fails / manual stop
    running --> stopping : Requested stop
    running --> unreachable : WS connection lost
    unreachable --> stopping : Auto-recovery triggered
    stopping --> stopped : Container exited
    stopped --> starting : Respawn requested
    stopped --> [*]
```

### Recovery Procedures

| State | Action |
|---|---|
| `degraded` | Log warning, continue monitoring. No intervention yet. |
| `unhealthy` | Restart the container. Running tasks marked as `failed` with a `recovery` reason; the orchestrator can retry them (failed → pending transition). |
| `unreachable` | Stop the container, then respawn. Same recovery as unhealthy but with a full stop/start cycle. |

Recovery is automatic. The container manager monitors health states and triggers recovery without human intervention. If a container repeatedly fails recovery (configurable retry limit), it is left stopped and the situation is escalated to the main assistant.

---

## Workspace Locking

Concurrent access control prevents two operations from modifying the same workspace simultaneously.

Advisory locks are used at the workspace level. Before any mutating operation on a workspace (scaffolding, config generation, agent definition writes), the orchestrator acquires an advisory lock keyed to the workspace path. The lock is released when the operation completes.

This prevents race conditions during:

- Simultaneous team creation under the same parent.
- Concurrent agent definition writes in the same team.
- Overlapping workspace scaffolding and deletion operations.

Locks are advisory and in-memory (held by root). They do not survive root restarts, but this is acceptable because root restart recovery (see below) serializes all reconnection operations.

---

## Deletion Cascades

When a team is deleted, the system performs a cascading cleanup.

### Deletion Flow

1. **Stop container.** The team's Docker container is stopped gracefully (SIGTERM, then SIGKILL after timeout).
2. **Cascade to sub-teams.** All child teams are deleted recursively, depth-first. Each child follows the same stop-archive-delete sequence.
3. **Archive workspace.** The workspace directory is compressed and moved to the archive directory. Retained for a configurable period (soft delete).
4. **Remove from org chart.** Team and all its agents removed from the in-memory org chart.
5. **Database cleanup.** Team records, agent records, and associated memory entries cascade-deleted from SQLite.

### Cascade Rules

- **Delete team implies delete all member agents.** Member agents are owned by the team; they cannot exist without it.
- **Physical cascade.** Deleting a team workspace directory physically removes all nested child team workspaces (they are subdirectories).
- **Soft delete.** Archived workspaces are retained for a configurable period before permanent removal.
- **Memory entries.** Agent memory entries are cascade-deleted when their owning agent is deleted.
- **Cascade warning.** The system warns before deleting a team that has nested child teams. User confirmation is required for cascading deletes.

---

## Security

### Credential Storage

Credentials are stored as plaintext files in a file-backed credential store under each team's `.credentials/` directory. At `container_init`, root reads the team's credentials and delivers them over the authenticated WebSocket connection.

**Storage paths:**

| Team | Credential path |
|---|---|
| Root (`main`) | `<workspace>/.credentials/<key>.txt` |
| Sub-team | `<workspace>/teams/<slug>/.credentials/<key>.txt` |

**Cross-team credential storage.** The `set_credential` tool accepts an optional `team_slug` parameter. The main assistant uses this to store credentials for sub-teams before their containers start:

```
set_credential(key="GITHUB_TOKEN", value="ghp_...", team_slug="code-review")
  → writes to <workspace>/teams/code-review/.credentials/GITHUB_TOKEN.txt
```

Agents retrieve their own team's credentials via `get_credential(key)`, which reads from the `.credentials/` directory in their workspace. An agent cannot access credentials belonging to another team.

**Secret templates in MCP server configs.** Team `team.yaml` files can reference credentials using `{secrets.KEY_NAME}` templates in MCP server `env` fields. These templates are resolved at `container_init` time by reading the team's credential store and performing string substitution before delivering the config to the container.

**Key sanitization.** Credential keys must be alphanumeric with hyphens and underscores only (`[a-zA-Z0-9_-]`). Path traversal characters are rejected.

### WebSocket Authentication

Every container authenticates when establishing its WebSocket connection to root. The connection URL includes a token parameter (`?team=<tid>&token=<token>`) that is verified during the upgrade handshake. Connections with invalid or expired tokens are rejected before the WebSocket upgrade completes.

For the full authentication protocol, wire format, and message types, see [[WebSocket-Protocol]].

### Container Isolation

Each container has limited filesystem access:

- Non-root containers can only see their own workspace (bind-mounted to `/app/workspace`).
- Sibling team workspaces are not visible to each other.
- Parent teams can see child team workspaces (they are subdirectories), but child teams cannot see the parent workspace.
- `/app/common/` is read-only (baked into the image).
- Only root has access to the Docker socket, SQLite database, and `/app/data` directory.

---

## Root Restart Recovery

When root restarts (crash, upgrade, or manual restart), it must reconstruct its in-memory state from persistent storage.

### Recovery Sequence

1. **Database reconnect.** Root opens the SQLite database and loads the org chart, team configurations, and task states.
2. **Container scan.** Root queries the Docker API for existing containers on the `openhive-network`. Containers that are still running are identified by their labels.
3. **WebSocket reconnect.** Running containers detect the lost WebSocket connection and attempt to reconnect. Root accepts these reconnections and re-authenticates each container.
4. **State rebuild.** Root rebuilds its in-memory state: org chart, health tracking, dedup sets, and advisory locks.
5. **Task recovery.** Tasks that were `active` at the time of the crash are marked as `failed` with a `recovery` reason. The orchestrator can retry them via the existing failed → pending transition if retries remain, or escalate to the main assistant if retries are exhausted.
6. **Health monitoring resumes.** Heartbeat tracking restarts. Containers that did not reconnect within the threshold are marked unreachable and go through normal recovery.

### Durability Guarantees

No data is lost on root restart:

- **Persistent state** lives in SQLite (tasks, teams, agents, logs, memory) and workspace files (agent definitions, skills, work artifacts).
- **Ephemeral state** (in-memory org chart, dedup sets, advisory locks) is reconstructed from persistent storage.
- **Running tasks** are recoverable because workspace files contain the work-in-progress and task metadata is in SQLite.

---

## Cross-References

| Topic | Page |
|---|---|
| System architecture and dispatch chain | [[Architecture]] |
| Design invariants (INV-01 through INV-10) | [[Design-Rules]] |
| WebSocket wire format and auth protocol | [[WebSocket-Protocol]] |
| Skill format and memory conventions | [[Skill-Standards]] |
| Configuration schemas and workspace paths | [[Configuration-Schemas]] |
| Database tables and task state enum | [[Database-Schema]] |
| Architecture decision log | [[Architecture-Decisions]] |
| Agent-as-Feature model | [[Agent-as-Feature]] |
