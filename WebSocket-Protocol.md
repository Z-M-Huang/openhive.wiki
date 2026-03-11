# WebSocket Protocol

All communication between the root container and team containers uses WebSocket -- a single bidirectional JSON channel per container. The topology is hub-and-spoke: every container connects to root, and root routes messages based on the org chart. No direct container-to-container communication exists. For the tool catalog carried over this protocol, see [[MCP-Tools]]. For the architecture that defines the hub-and-spoke model, see [[Architecture]].

Root uses the `ws` library (`ws.WebSocketServer` in `noServer` mode) for full HTTP upgrade control.

---

## Connection Lifecycle

```mermaid
sequenceDiagram
    participant R as Root Container
    participant D as Docker API
    participant C as Team Container

    R->>D: Create container (env: one-time WS token)
    D->>C: Start container
    C->>R: HTTP upgrade (?token=token&team=tid)
    R->>R: Validate token (single-use, 5-min TTL)
    R->>C: 101 Switching Protocols
    R->>C: container_init (config, agents, secrets)
    C->>C: Start MCP servers, register agents
    C->>R: ready (team_id, agent_count, protocol_version)

    loop Every 30 seconds
        C->>R: heartbeat (agent statuses)
    end

    R->>C: task_dispatch / tool_result / escalation_response
    C->>R: task_result / tool_call / escalation / log_event

    R->>C: shutdown (reason, timeout)
    C->>C: Drain agents + MCP servers
    C--xR: WebSocket close
    R->>R: Update team status
```

**Step-by-step:**

1. **Spawn** -- Root creates a team container via Docker API (dockerode). Mounts: workspace (rw), config (ro). Network: `openhive-network`. The one-time WS auth token is the only secret passed as an env var.

2. **Connect** -- Container connects to `ws://openhive:8080/ws/container?token=<token>&team=<tid>`. Root validates the token during the HTTP upgrade handshake -- rejected before any WS frames if invalid.

3. **Initialize** -- Root sends `container_init` with team config, agent definitions, resolved provider credentials, MCP server configs, and secrets.

4. **Ready** -- Container starts MCP servers, registers agents with SDK instances, and sends `ready`. Root validates `protocol_version` -- major mismatch causes rejection, minor mismatch logs a warning.

5. **Operate** -- Bidirectional message flow: task dispatches, tool calls/results, escalations, heartbeats, log events.

6. **Heartbeat** -- Container sends heartbeat every 30 seconds with verbose agent status. Root marks container unhealthy after 90 seconds (3 missed beats).

7. **Shutdown** -- Root sends `shutdown` with reason and timeout. Container drains, then closes the connection.

8. **Disconnect** -- On unexpected disconnect, root detects via ping/pong timeout (ping every 30s, pong deadline 10s). Pending task dispatches are queued in TaskStore. See [Reconnection](#reconnection).

---

## Authentication

Connection authentication uses **one-time tokens** managed by `TokenManager`:

| Property | Value |
|----------|-------|
| Token format | 32 bytes cryptographic randomness, hex-encoded (64 chars) |
| Delivery | Env var to container (needed before WS exists) |
| TTL | 5 minutes from generation |
| Usage | Single-use: validate-then-delete |
| Cleanup | Background interval every 60 seconds purges expired tokens |
| Scope | Each token is bound to a specific team ID |

The token is the **only** secret passed as an env var. All other secrets (API keys, MCP server credentials) are delivered over the established WebSocket via `container_init`.

Authentication occurs at the HTTP upgrade layer -- no separate auth message type exists in the protocol. Local Docker network means TLS is not required for the initial implementation.

On root restart, all previously issued tokens are invalidated. Reconnecting containers receive fresh tokens via the recovery process.

---

## Message Envelope

Every WebSocket message is a JSON object with two fields: `type` (discriminator) and `data` (typed payload). Wire protocol message types and their top-level fields use **snake_case**. Nested domain types (`AgentInitConfig`, `ResolvedProvider`) currently retain camelCase from `domain/interfaces.ts`; wire-specific snake_case conversion will be added in L4 implementation. `toWireFormat()` and `parseMessage()` perform serialization and structural validation only.

```typescript
type WSMessage = RootToContainerMessage | ContainerToRootMessage;

type RootToContainerMessage =
  | { type: 'container_init'; data: ContainerInitMsg }
  | { type: 'task_dispatch'; data: TaskDispatchMsg }
  | { type: 'shutdown'; data: ShutdownMsg }
  | { type: 'tool_result'; data: ToolResultMsg }
  | { type: 'agent_added'; data: AgentAddedMsg }
  | { type: 'escalation_response'; data: EscalationResponseMsg }
  | { type: 'task_cancel'; data: TaskCancelMsg };

type ContainerToRootMessage =
  | { type: 'ready'; data: ReadyMsg }
  | { type: 'heartbeat'; data: HeartbeatMsg }
  | { type: 'task_result'; data: TaskResultMsg }
  | { type: 'escalation'; data: EscalationMsg }
  | { type: 'log_event'; data: LogEventMsg }
  | { type: 'tool_call'; data: ToolCallMsg }
  | { type: 'status_update'; data: StatusUpdateMsg }
  | { type: 'agent_ready'; data: AgentReadyMsg }
  | { type: 'org_chart_update'; data: OrgChartUpdateMsg };
```

Example on the wire:

```json
{
  "type": "task_dispatch",
  "data": {
    "task_id": "task-abc-123",
    "agent_aid": "aid-backend-dev-1-abc12345",
    "prompt": "Implement the login endpoint",
    "session_id": null,
    "work_dir": "/app/workspace/work/tasks/task-abc-123",
    "blocked_by": []
  }
}
```

---

## Direction Enforcement

Root enforces strict direction constraints via `validateDirection()`. Each message type flows in exactly one direction.

**Root-to-Container (7 types):** `container_init`, `task_dispatch`, `shutdown`, `tool_result`, `agent_added`, `escalation_response`, `task_cancel`

**Container-to-Root (9 types):** `ready`, `heartbeat`, `task_result`, `escalation`, `log_event`, `tool_call`, `status_update`, `agent_ready`, `org_chart_update`

---

## Message Types

### Root-to-Container

#### `container_init` -- Initialization

Sent once after WebSocket establishment. Carries everything the container needs to start operating.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `protocol_version` | `string` | Yes | Protocol version (e.g., `"1.0"`). Major mismatch causes rejection. |
| `is_main_assistant` | `boolean` | Yes | Whether this is the main assistant container |
| `team_config` | `JsonValue` | Yes | Full team configuration |
| `agents` | `AgentInitConfig[]` | Yes | Agent configs for this container (team lead excluded -- it runs in the parent) |
| `secrets` | `Record<string, string>` | No | Secret key-value pairs for MCP servers |
| `mcp_servers` | `MCPServerConfig[]` | No | Third-party MCP server configurations |

Each agent receives resolved provider credentials (flattened, no preset references). The workspace inside every container is mounted at `/app/workspace`.

#### `task_dispatch` -- Task Assignment

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `task_id` | `string` | Yes | Unique task identifier |
| `agent_aid` | `string` | Yes | Target agent AID |
| `prompt` | `string` | Yes | Task instructions |
| `session_id` | `string` | No | Resume session ID |
| `work_dir` | `string` | No | Task working directory |
| `blocked_by` | `string[]` | Yes | Task IDs that must complete first (empty array if none) |

#### `shutdown` -- Graceful Shutdown

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `reason` | `string` | Yes | Shutdown reason |
| `timeout` | `number` | Yes | Graceful shutdown timeout (ms) |

#### `tool_result` -- Tool Call Response

Sent in response to a `tool_call`. The `call_id` correlates request and response.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `call_id` | `string` | Yes | Matching `tool_call` ID |
| `result` | `JsonValue` | No | Tool result payload (on success) |
| `error_code` | `string` | No | WS error code (on failure) |
| `error_message` | `string` | No | Error description (on failure) |

#### `agent_added` -- Hot-Reload Agent

Sent to a running container to add a new agent without restart. Container acknowledges with `agent_ready`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agent` | `AgentInitConfig` | Yes | Full agent configuration |

#### `escalation_response` -- Downward Resolution

Carries a supervisor's response back down the escalation chain. See [[Architecture]] for the escalation routing model.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `correlation_id` | `string` | Yes | Same ID as the original escalation |
| `task_id` | `string` | Yes | Task the escalation concerned |
| `agent_aid` | `string` | Yes | AID of the responding agent |
| `source_team` | `string` | Yes | TID of the responding team |
| `destination_team` | `string` | Yes | TID of the receiving team |
| `resolution` | `string` | Yes | The response text |
| `context` | `Record<string, JsonValue>` | Yes | Additional context |

#### `task_cancel` -- Task Cancellation

Cancels a specific task. The container stops the SDK session for the task's agent; other agents and tasks continue running.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `task_id` | `string` | Yes | Task to cancel |
| `cascade` | `boolean` | Yes | If true, also cancel all subtasks |
| `reason` | `string` | No | Reason for cancellation |

### Container-to-Root

#### `ready` -- Initialization Complete

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `team_id` | `string` | Yes | Team TID |
| `agent_count` | `number` | Yes | Number of agents initialized |
| `protocol_version` | `string` | Yes | Protocol version this container supports |

#### `heartbeat` -- Periodic Health

Sent every 30 seconds with verbose agent status.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `team_id` | `string` | Yes | Team TID |
| `agents` | `AgentStatus[]` | Yes | Per-agent health data |

**AgentStatus fields:**

| Field | Type | Description |
|-------|------|-------------|
| `aid` | `string` | Agent AID |
| `status` | `string` | `idle`, `busy`, `error`, or `starting` |
| `detail` | `string` | Verbose current activity (feeds UI and logs) |
| `elapsed_seconds` | `number` | Time since last status change |
| `memory_mb` | `number` | Agent memory usage in MB |

#### `task_result` -- Task Completion

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `task_id` | `string` | Yes | Task identifier |
| `agent_aid` | `string` | Yes | Agent that completed the task |
| `status` | `string` | Yes | `completed` or `failed` |
| `result` | `string` | No | Task result text |
| `error` | `string` | No | Error message (on failure) |
| `files_created` | `string[]` | No | Created file paths |
| `duration` | `number` | Yes | Task duration (nanoseconds) |

**Delivery guarantee:** Root persists results to SQLite immediately on receipt, before forwarding to the requesting agent. On reconnection, root replays completed-but-undelivered results. This provides at-least-once delivery; receivers must be idempotent.

#### `escalation` -- Task Escalation

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `correlation_id` | `string` | Yes | Tracks the entire escalation chain |
| `task_id` | `string` | Yes | Task being escalated |
| `agent_aid` | `string` | Yes | AID of the escalating agent |
| `source_team` | `string` | Yes | TID of the originating container |
| `destination_team` | `string` | Yes | TID of the destination container |
| `escalation_level` | `number` | Yes | Depth (1 = direct supervisor, 2 = supervisor's supervisor) |
| `reason` | `string` | Yes | `need_guidance`, `out_of_scope`, `error`, or `timeout` |
| `context` | `Record<string, JsonValue>` | Yes | Additional context for the supervisor |

Escalations always flow upward through the hierarchy. Downward responses use `escalation_response`. Root routes based on the org chart and logs every hop. See [[Architecture]] for the full escalation model.

#### `log_event` -- Structured Log Transport

Non-root containers stream structured logs to root for centralized storage.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `level` | `string` | Yes | `debug`, `info`, `warn`, or `error` |
| `source_aid` | `string` | Yes | AID of the originating agent |
| `message` | `string` | Yes | Human-readable log message |
| `metadata` | `Record<string, JsonValue>` | Yes | Structured context (tool name, task ID, etc.) |
| `timestamp` | `string` | Yes | ISO 8601 timestamp |

#### `tool_call` -- SDK Tool Invocation

Sent when an agent invokes a built-in tool (e.g., `create_team`, `dispatch_subtask`, `escalate`). Root processes via `SDKToolHandler` and responds with `tool_result`. See [[MCP-Tools]] for the full catalog of ~22 tools.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `call_id` | `string` | Yes | Unique call identifier for correlation |
| `tool_name` | `string` | Yes | Tool name (e.g., `create_team`, `send_message`) |
| `arguments` | `JsonValue` | Yes | Tool arguments |
| `agent_aid` | `string` | Yes | Agent making the call |

#### `status_update` -- Agent Status Change

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agent_aid` | `string` | Yes | Agent AID |
| `status` | `string` | Yes | New status (`idle`, `busy`, `error`, `starting`) |
| `detail` | `string` | No | Status detail |

#### `agent_ready` -- Hot-Reload Acknowledgment

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `aid` | `string` | Yes | AID of the newly initialized agent |

#### `org_chart_update` -- Org Chart Change Report

Reports agent or team changes to root for org chart synchronization.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `action` | `string` | Yes | `agent_added`, `agent_removed`, `team_created`, or `team_deleted` |
| `team_slug` | `string` | Yes | Slug of the affected team |
| `agent_aid` | `string` | No | AID of the affected agent (required for agent actions) |
| `agent_name` | `string` | No | Display name (required for agent actions) |
| `timestamp` | `string` | Yes | ISO 8601 timestamp |

Root updates its in-memory OrgChart, logs the change to SQLite, and pushes to the web portal event stream. On missed updates (WS disconnect), a full org chart sync runs on reconnect.

---

## Tool Call Protocol

Tool calls follow a request/response pattern correlated by `call_id`. The in-process MCP server (`openhive-tools`) bridges between the Agent SDK and the WebSocket.

```mermaid
sequenceDiagram
    participant AG as Agent (SDK)
    participant MCP as In-Process MCP Server
    participant BR as MCPBridge
    participant WS as WebSocket
    participant HUB as Root WS Hub
    participant STH as SDKToolHandler

    AG->>MCP: Tool call (e.g., create_team)
    MCP->>BR: callTool(name, args)
    BR->>BR: Generate call_id, start timeout
    BR->>WS: tool_call {call_id, tool_name, args, agent_aid}
    WS->>HUB: Forward message
    HUB->>STH: Route to handler

    STH->>STH: Authorize (org chart) + execute
    alt Success
        STH->>HUB: tool_result {call_id, result}
    else Failure
        STH->>HUB: tool_result {call_id, error_code, error_message}
    end
    HUB->>WS: Forward result
    WS->>BR: Correlate by call_id
    BR->>MCP: Resolve promise
    MCP->>AG: Return result
```

The bridge holds a pending promise map keyed by `call_id`. Every tool call crosses the root hub, where it is authorized against the org chart before execution.

**Timeout tiers** (see [[Design-Rules]] for enforcement details):

| Tier | Timeout | Tools |
|------|---------|-------|
| Query | 10s | `get_team`, `get_task`, `get_health`, `inspect_topology`, `recall_memory`, `get_credential`, `list_containers` |
| Mutating | 60s | `create_team`, `create_agent`, `create_task`, `dispatch_subtask`, `update_task_status`, `send_message`, `escalate`, `save_memory`, `set_credential`, `register_webhook` |
| Blocking | 5 min | `spawn_container`, `stop_container`, `create_integration`, `test_integration`, `activate_integration` |

---

## Error Codes

When a tool call fails, the `tool_result` carries `error_code` and `error_message` instead of `result`.

```typescript
type WSErrorCode =
  | 'NOT_FOUND'
  | 'VALIDATION_ERROR'
  | 'CONFLICT'
  | 'ENCRYPTION_LOCKED'
  | 'RATE_LIMITED'
  | 'ACCESS_DENIED'
  | 'INTERNAL_ERROR'
  | 'DEPTH_LIMIT_EXCEEDED'
  | 'CYCLE_DETECTED';
```

| Error Code | HTTP Equiv | Description |
|------------|------------|-------------|
| `NOT_FOUND` | 404 | Resource not found (team, task, agent) |
| `VALIDATION_ERROR` | 400 | Input validation failed (detail preserved for agent) |
| `CONFLICT` | 409 | Resource conflict (e.g., duplicate slug) |
| `ENCRYPTION_LOCKED` | 423 | KeyManager locked, unlock required before credential operations |
| `RATE_LIMITED` | 429 | Rate limit exceeded (per-agent or provider-level) |
| `ACCESS_DENIED` | 403 | Tool not permitted for this agent's role (see [[MCP-Tools#tool-scope-by-role]]) |
| `INTERNAL_ERROR` | 500 | Internal error (file paths and stack traces stripped before sending) |
| `DEPTH_LIMIT_EXCEEDED` | 422 | Team nesting depth exceeds `max_depth` (see [[Database-Schema#system-limits]]) |
| `CYCLE_DETECTED` | 422 | Adding dependency would create a cycle in the task DAG |

Domain errors are mapped to WS error codes via `mapDomainErrorToWSError()` in `protocol.ts`.

---

## Reconnection

Containers reconnect with exponential backoff when the WebSocket connection drops unexpectedly.

| Parameter | Value |
|-----------|-------|
| Base delay | 1 second |
| Multiplier | 2x |
| Max delay | 30 seconds |
| Jitter | +/-20% randomization per attempt |
| Max attempts | Unlimited (containers retry until root is available) |

**On root restart:**

1. All previously issued WS tokens are invalidated.
2. All containers attempt reconnection simultaneously -- jitter spreads the load.
3. Reconnecting containers receive fresh tokens.
4. Root sends `container_init` to re-synchronize state.
5. Root checks for completed-but-undelivered task results and replays them.
6. Active tasks are marked as `failed` with a `recovery` reason, then retried (failed → pending transition) so agents can restart their work.

**On container disconnect (root still running):**

1. Root detects via ping/pong timeout (30s ping, 10s pong deadline).
2. Pending task dispatches are queued in TaskStore.
3. On reconnection, root replays queued tasks.

---

## Heartbeat and Timeout

### Heartbeat Monitoring

| Parameter | Value |
|-----------|-------|
| Heartbeat interval | 30 seconds |
| Unhealthy threshold | 90 seconds (3 missed heartbeats) |
| Agent timeout | 30 minutes (configurable per-agent) |
| Max SDK turns | 200 (safety cap) |

The `detail` field in heartbeats is verbose by default -- full context of the agent's current SDK activity. This feeds the database log and web portal UI.

### Agent Timeout Recovery

1. Agent has been `busy` longer than its timeout.
2. Container orchestrator sends SIGTERM to the SDK child process.
3. 5-second grace period for cleanup.
4. If still alive: SIGKILL.
5. Task marked `failed`, escalated to team lead.

---

## Connection Implementation

The `Connection` class wraps `ws.WebSocket` with production safeguards:

| Feature | Detail |
|---------|--------|
| Write queue | 256-message capacity; connection closed if full |
| Rate limiter | Token bucket: 100 msgs/sec, burst 100 |
| Ping/pong | Ping every 30s, close if no pong within 10s |
| Max message size | 1 MB inbound limit |
| Write flush | Queue flushed via `queueMicrotask` |

The `Hub` class manages all connections (`Map<string, WSConnection>`): one connection per team ID, `noServer` mode, upgrades only on `/ws/container` path.

---

## Security

**Secrets delivery:**
- All secrets (API keys, MCP server tokens) delivered via `container_init` over WebSocket -- never written to disk.
- Exception: the one-time WS auth token is the only secret passed as env var (needed before the connection exists).

**Provider credential mapping:**

| Provider type | Env vars set per agent SDK instance |
|---------------|-------------------------------------|
| `anthropic_direct` | `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL` |
| `oauth` | `CLAUDE_CODE_OAUTH_TOKEN` |
| Both | `ANTHROPIC_DEFAULT_HAIKU_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL` |

**MCP server secrets** are resolved from the `secrets` object using template syntax: `{secrets.GITHUB_TOKEN}` resolves to the actual value at container startup.

**Network isolation:** The WebSocket endpoint (`/ws/container`) is internal to the Docker network and not exposed externally.

**Permission violations:** When an agent invokes a tool not in its `allowedTools` list (configured via `.claude/settings.json`), the SDK returns a structured error -- not a silent failure. The agent can adjust its approach or escalate. See [[MCP-Tools#tool-scope-by-role]] for role-based access.

---

## Third-Party MCP Servers

Teams can configure external MCP servers for additional capabilities (GitHub, databases, web search). These run as child processes inside the container, connected to agent SDK instances via stdio transport.

Lifecycle:

1. Container receives MCP server config in `container_init`.
2. Starts each server as a child process.
3. Connects agent SDK instances to configured servers.
4. Server status reported in heartbeats.
5. Servers stopped on container shutdown.

Configuration example in `team.yaml`:

```yaml
mcp_servers:
  - name: "github"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_TOKEN: "{secrets.GITHUB_TOKEN}"
```

All containers run the same `openhive` image with Node.js and Python pre-installed, so `npx` and `uvx` commands work out of the box.

---

## Cross-References

| Topic | Page |
|-------|------|
| Tool catalog, schemas, and role-based access | [[MCP-Tools]] |
| System architecture and escalation model | [[Architecture]] |
| Design invariants and timeout constraints | [[Design-Rules]] |
| Database tables, store interfaces, system limits | [[Database-Schema]] |
| Container lifecycle and provisioning | [[Control-Plane]] |
