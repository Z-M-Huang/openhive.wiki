# OpenHive - WebSocket Protocol

## Overview

All communication between the root container and team containers uses **WebSocket** -- a single bidirectional JSON channel per container (hub-and-spoke topology). The root container uses the `ws` library (via `ws.WebSocketServer` in `noServer` mode) for full upgrade control.

- **Root container <-> Team containers**: WebSocket (persistent connection, one per container)
- **Orchestrator <-> Agent SDK instances**: Internal process management (within each container)
- All inter-container communication goes through root -- no direct container-to-container communication. Root routes messages based on the org chart.

### End-to-End Message Flow Example

The following diagram traces a user message from Discord through the entire system, showing how it reaches an agent in a team container and how the result flows back.

```mermaid
sequenceDiagram
    participant U as User
    participant D as Discord
    participant CA as ChannelAdapter
    participant MS as MessageStore
    participant MR as MessageRouter
    participant MA as MainAssistant
    participant TL as TeamLead
    participant WS as WebSocket Hub
    participant CO as ContainerOrch
    participant AG as Agent

    U->>D: Send message
    D->>CA: Gateway event
    CA->>MS: Store inbound message
    CA->>MR: Route message
    MR->>MA: Dispatch to assistant
    MA->>MA: Analyze task
    MA->>WS: tool_call (dispatch_task)
    WS->>CO: task_dispatch
    CO->>AG: Start SDK session

    AG->>AG: Execute task
    AG->>CO: Task complete
    CO->>WS: task_result
    WS->>MA: Forward result
    MA->>MR: Response ready
    MR->>CA: Send reply
    CA->>MS: Store outbound message
    CA->>D: Send message
    D->>U: Display reply
```

## Connection Lifecycle

```
1. Root container spawns team container with Docker API (dockerode)
   - Mounts: workspace (rw), config (ro), skills (ro)
   - Network: openhive-network
   - No secrets in env vars (except one-time WS auth token)

2. Container orchestrator starts up
   - Connects to ws://openhive:8080/ws/container?team=<tid>&token=<token>
   - Token passed as query parameter on the HTTP upgrade request
   - Root validates token during HTTP upgrade handshake — connection rejected before any WS frames if invalid
   - Token generated per-container, passed via env var (never written to disk), single-use
   - No separate auth message type needed

3. Root sends container_init message over WebSocket
   - Team config, agent definitions, secrets, provider config, MCP server config

4. Container orchestrator:
   - Starts 3rd-party MCP server processes (if configured)
   - Registers agents with SDK instances
   - Reports ready

> **Version Negotiation:** Both `container_init` and `ready` messages carry `protocol_version`. Root validates compatibility on receiving `ready`. Major version mismatch (e.g., "2.0" vs "1.0") results in connection rejection with a descriptive error logged. Minor version differences (e.g., "1.1" vs "1.0") are accepted with a warning log.

5. Bidirectional message flow begins
   - Root -> Container: task dispatches, shutdown signals, tool results, agent hot-reload
   - Container -> Root: results, heartbeats, escalations, status, tool calls
   - All messages verbose by default (full detail for debugging + UI)

6. Heartbeat every 30 seconds from container
   - Full verbose agent status (idle, busy, error, starting + detail)

7. On container shutdown:
   - Root sends {"type":"shutdown","data":{"reason":"...","timeout":30000}}
   - Container gracefully stops all agents and MCP servers
   - WebSocket connection closes
   - Root detects close, updates status

8. On unexpected disconnect:
   - Root detects via ping/pong timeout (ping every 30s, pong deadline 10s)
   - Pending task dispatches queued in TaskStore
   - On reconnection, root replays queued tasks

9. Reconnection strategy (exponential backoff):
   - Containers reconnect with exponential backoff: 1s, 2s, 4s, 8s, 16s, max 30s
   - Jitter: ±20% randomization on each delay to prevent thundering herd
   - On root restart: all containers attempt reconnection simultaneously — backoff + jitter spreads the load
   - Max reconnection attempts: unlimited (containers keep trying until root is available)
   - On successful reconnect: container re-authenticates with a fresh token, root sends container_init to re-synchronize state
   - Old WS auth tokens are invalidated on root restart
```

The following diagram shows the full connection lifecycle as a sequence of interactions between the container and root.

```mermaid
sequenceDiagram
    participant R as Root Container
    participant D as Docker API
    participant C as Team Container

    R->>D: Create container (env: WS token)
    D->>C: Start container
    C->>R: HTTP upgrade (?team=tid&token=token)
    R->>R: Validate token (single-use)
    R->>C: 101 Switching Protocols
    R->>C: container_init
    C->>C: Start MCP servers
    C->>C: Register agents
    C->>R: ready (team_id, agent_count)

    loop Every 30 seconds
        C->>R: heartbeat (agent statuses)
    end

    R->>C: task_dispatch
    C->>R: task_result

    R->>C: shutdown (reason, timeout)
    C->>C: Stop agents + MCP servers
    C--xR: WebSocket close
    R->>R: Update team status
```

## Authentication

Connection authentication uses **one-time tokens** passed as a query parameter on the HTTP upgrade request, managed by the `TokenManager` class:

- Container connects to `ws://openhive:8080/ws/container?team=<tid>&token=<token>`
- Root validates the token during the HTTP upgrade handshake — connection is rejected before any WS frames if the token is invalid
- No separate auth message type in the WS protocol
- Tokens are 32 bytes of cryptographic randomness, hex-encoded to 64 characters
- Each token is associated with a team ID and has a 5-minute TTL
- Tokens are consumed on first use (validate-then-delete)
- Expired tokens are cleaned up by a background interval every 60 seconds
- The token is the **only** secret passed as an env var to the container (needed before the WS connection is established)
- Local Docker network — TLS not required for initial implementation

## Message Envelope

Every WebSocket message is a JSON object with two fields: `type` (discriminator) and `data` (typed payload). The wire protocol uses **snake_case** field names.

### Type Definitions (`backend/src/ws/messages.ts`)

```typescript
/** Union of all WebSocket messages in both directions. */
export type WSMessage = RootToContainerMessage | ContainerToRootMessage;

/**
 * WebSocket envelope for Root-to-Container direction.
 * The 'type' field is the discriminator that narrows 'data' at compile time.
 */
export type RootToContainerMessage =
  | { type: 'container_init'; data: ContainerInitMsg }
  | { type: 'task_dispatch'; data: TaskDispatchMsg }
  | { type: 'shutdown'; data: ShutdownMsg }
  | { type: 'tool_result'; data: ToolResultMsg }
  | { type: 'agent_added'; data: AgentAddedMsg }
  | { type: 'escalation_response'; data: EscalationResponseMsg }
  | { type: 'task_cancel'; data: TaskCancelMsg };

/**
 * WebSocket envelope for Container-to-Root direction.
 * The 'type' field is the discriminator that narrows 'data' at compile time.
 */
export type ContainerToRootMessage =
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

The codebase uses **camelCase** internally and converts to/from **snake_case** on the wire boundary via `toWireFormat()` and `parseMessage()`.

### Example on the Wire

```json
{
  "type": "task_dispatch",
  "data": {
    "task_id": "task-abc-123",
    "agent_aid": "aid-backend-dev-1-abc12345",
    "prompt": "Implement the login endpoint",
    "session_id": null,
    "work_dir": "/app/workspace/work/tasks/task-abc-123"
  }
}
```

## Direction Enforcement

All messages flow between root and containers. Root enforces strict direction constraints via `validateDirection()` in `protocol.ts`. Root routes messages based on the org chart -- containers never communicate directly with each other.

```typescript
/** Message types that root sends to containers (root-to-container only). */
const rootToContainerTypes = new Set<string>([
  'container_init',
  'task_dispatch',
  'shutdown',
  'tool_result',
  'agent_added',
  'escalation_response',
  'task_cancel',
]);

/** Message types that containers send to root (container-to-root only). */
const containerToRootTypes = new Set<string>([
  'ready',
  'heartbeat',
  'task_result',
  'escalation',
  'log_event',
  'tool_call',
  'status_update',
  'agent_ready',
  'org_chart_update',
]);
```

The following diagram shows the strict direction enforcement between root and containers. Each message type flows in exactly one direction.

```mermaid
graph LR
    subgraph Root["Root Container"]
        R["Root Hub"]
    end

    subgraph R2C["Root-to-Container"]
        CI["container_init"]
        TD["task_dispatch"]
        SD["shutdown"]
        TR["tool_result"]
        AA["agent_added"]
        ER["escalation_response"]
        TCN["task_cancel"]
    end

    subgraph C2R["Container-to-Root"]
        RD["ready"]
        HB["heartbeat"]
        TRS["task_result"]
        ESC["escalation"]
        LE["log_event"]
        TC["tool_call"]
        SU["status_update"]
        AR["agent_ready"]
        OCU["org_chart_update"]
    end

    subgraph Team["Team Container"]
        CO["Container Orch"]
    end

    R -->|"sends"| CI
    R -->|"sends"| TD
    R -->|"sends"| SD
    R -->|"sends"| TR
    R -->|"sends"| AA
    R -->|"sends"| ER
    R -->|"sends"| TCN

    CI --> CO
    TD --> CO
    SD --> CO
    TR --> CO
    AA --> CO
    ER --> CO
    TCN --> CO

    CO -->|"sends"| RD
    CO -->|"sends"| HB
    CO -->|"sends"| TRS
    CO -->|"sends"| ESC
    CO -->|"sends"| LE
    CO -->|"sends"| TC
    CO -->|"sends"| SU
    CO -->|"sends"| AR
    CO -->|"sends"| OCU

    RD --> R
    HB --> R
    TRS --> R
    ESC --> R
    LE --> R
    TC --> R
    SU --> R
    AR --> R
    OCU --> R
```

## Message Types

### Root-to-Container (7 types)

#### `container_init` -- Initialization

Sent once by root after the WebSocket connection is established. Root spawns all containers and resolves provider configs from global presets before sending. Each agent gets its own resolved provider credentials (flattened per-agent, no provider preset references). The agents list contains **only the agents that run in this container** -- the team lead is NOT included (it runs in the parent container).

The workspace inside every container is always mounted at `/app/workspace` (fixed path, no configuration needed). Root maps the team's host workspace directory (e.g., `.run/workspace/teams/backend-team/`) to `/app/workspace` in the container.

```typescript
/** Carries initialization data for a team container. */
export interface ContainerInitMsg {
  protocol_version: string;
  is_main_assistant: boolean;
  team_config: JsonValue;
  agents: AgentInitConfig[];
  secrets?: Record<string, string>;
  mcp_servers?: MCPServerConfig[];
}

/** Agent role within a container (determines system prompt). */
export type AgentRole = 'assistant' | 'leader' | 'worker';

/** Holds flattened agent config sent to containers. */
export interface AgentInitConfig {
  aid: string;
  name: string;
  provider: ProviderConfig;
  model_tier: string;
  skills?: string[];
  role?: AgentRole;
  leads_team?: string;
}

/** Holds resolved provider credentials for a single agent. */
export interface ProviderConfig {
  type: string;
  api_key?: string;
  api_url?: string;
  oauth_token?: string;
}

/** Holds MCP server configuration sent to a container. */
export interface MCPServerConfig {
  name: string;
  command: string;
  args?: string[];
  env?: Record<string, string>;
}
```

**ContainerInitMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `protocol_version` | `string` | Yes | Protocol version (e.g., `"1.0"`). Major version mismatch causes connection rejection. |
| `is_main_assistant` | `boolean` | Yes | Whether this is the main assistant container |
| `team_config` | `JsonValue` | Yes | Full team configuration object |
| `agents` | `AgentInitConfig[]` | Yes | List of agent configurations for this container |
| `secrets` | `Record<string, string>` | No | Secret key-value pairs for MCP servers |
| `mcp_servers` | `MCPServerConfig[]` | No | 3rd-party MCP server configurations |
| `workspace_root` | `string` | No | Workspace root path override |

**AgentInitConfig fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `aid` | `string` | Yes | Globally unique agent ID (`aid-xxx-xxx`) |
| `name` | `string` | Yes | Agent display name |
| `provider` | `ProviderConfig` | Yes | Resolved provider credentials |
| `model_tier` | `string` | Yes | Model tier (`haiku` / `sonnet` / `opus`) |
| `skills` | `string[]` | No | List of skill names |
| `role` | `AgentRole` | No | Agent role (`assistant` / `leader` / `worker`) |
| `leads_team` | `string` | No | TID of the team this agent leads (root translates slug -> TID during `container_init`) |

**ProviderConfig fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `string` | Yes | Provider type (`oauth` or `anthropic_direct`) |
| `api_key` | `string` | No | API key (for `anthropic_direct`) |
| `api_url` | `string` | No | API endpoint URL |
| `oauth_token` | `string` | No | OAuth token (for `oauth` type) |

**MCPServerConfig fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | Yes | MCP server display name |
| `command` | `string` | Yes | Command to start the server |
| `args` | `string[]` | No | Command arguments |
| `env` | `Record<string, string>` | No | Environment variables (`{secrets.KEY}` syntax) |

Example on the wire:

```json
{
  "type": "container_init",
  "data": {
    "is_main_assistant": false,
    "team_config": { "slug": "backend-team" },
    "agents": [
      {
        "aid": "aid-backend-dev-1-abc12345",
        "name": "backend-dev-1",
        "provider": {
          "type": "oauth",
          "oauth_token": "user-oauth-token-..."
        },
        "model_tier": "sonnet",
        "skills": ["typescript_development", "code_review"],
        "role": "worker"
      },
      {
        "aid": "aid-backend-dev-2-def67890",
        "name": "backend-dev-2",
        "provider": {
          "type": "anthropic_direct",
          "api_key": "sk-ant-...",
          "api_url": "https://api.anthropic.com"
        },
        "model_tier": "sonnet",
        "skills": ["typescript_development"],
        "role": "worker",
        "leads_team": "tid-database-789"
      }
    ],
    "secrets": {
      "GITHUB_TOKEN": "ghp-..."
    },
    "mcp_servers": [
      {
        "name": "github",
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-github"],
        "env": {
          "GITHUB_TOKEN": "{secrets.GITHUB_TOKEN}"
        }
      }
    ]
  }
}
```

> **Note:** `leads_team` uses TID in wire protocol messages. Configuration files (team.yaml) use the slug. The root orchestrator translates slug -> TID during `container_init`.

When `is_main_assistant` is true:
- The assistant agent gets all built-in tools (admin, team, task, status, skills, memory)
- Team lead agents get team-scoped built-in tools (dispatch_subtask, escalate, memory, etc.)
- Regular team member agents get no built-in management tools (only memory tools)

#### `task_dispatch` -- Task Assignment

```typescript
/** Instructs a container to execute a task. */
export interface TaskDispatchMsg {
  task_id: string;
  agent_aid: string;
  prompt: string;
  session_id?: string;
  work_dir?: string;
  blocked_by: string[];
}
```

**TaskDispatchMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `task_id` | `string` | Yes | Unique task identifier |
| `agent_aid` | `string` | Yes | Target agent AID |
| `prompt` | `string` | Yes | Task prompt/instructions |
| `session_id` | `string` | No | Resume session ID |
| `work_dir` | `string` | No | Task working directory |
| `blocked_by` | `string[]` | Yes | Task IDs that must complete before this task can start. Empty array if no dependencies. |

#### `shutdown` -- Graceful Shutdown

```typescript
/** Instructs a container to shut down gracefully. */
export interface ShutdownMsg {
  reason: string;
  timeout: number;
}
```

**ShutdownMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `reason` | `string` | Yes | Shutdown reason |
| `timeout` | `number` | Yes | Graceful shutdown timeout (ms) |

#### `tool_result` -- SDK Tool Response

Sent in response to a `tool_call` from the container. The `call_id` matches the originating tool call.

```typescript
/** Carries the result of a tool call back to the container. */
export interface ToolResultMsg {
  call_id: string;
  result?: JsonValue;
  error_code?: string;
  error_message?: string;
}
```

**ToolResultMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `call_id` | `string` | Yes | Matching `tool_call` ID |
| `result` | `JsonValue` | No | Tool result payload (on success) |
| `error_code` | `string` | No | WS error code (on failure) |
| `error_message` | `string` | No | Error description (on failure) |

#### `agent_added` -- Hot-Reload Agent

Sent to a running container to add a new agent without restarting.

```typescript
/** Carries a new agent config to a running container for hot-reload. */
export interface AgentAddedMsg {
  agent: AgentInitConfig;
}
```

**AgentAddedMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agent` | `AgentInitConfig` | Yes | Full agent configuration for hot-reload |

#### `escalation_response` -- Escalation Response

Sent by root to a container carrying the downward response to an escalation. The `correlation_id` matches the original escalation, enabling the originating agent to correlate the response with its pending escalated task.

```typescript
/** Carries a response to an escalation back down the hierarchy. */
export interface EscalationResponseMsg {
  correlation_id: string;
  task_id: string;
  agent_aid: string;
  source_team: string;
  destination_team: string;
  resolution: string;
  context: Record<string, JsonValue>;
}
```

**EscalationResponseMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `correlation_id` | `string` | Yes | Same `correlation_id` as the original escalation |
| `task_id` | `string` | Yes | Task the escalation was about |
| `agent_aid` | `string` | Yes | AID of the agent sending the response |
| `source_team` | `string` | Yes | TID of the team sending the response |
| `destination_team` | `string` | Yes | TID of the team receiving the response |
| `resolution` | `string` | Yes | The response/answer to the escalation |
| `context` | `Record<string, JsonValue>` | Yes | Additional context accompanying the resolution |

#### `task_cancel` -- Task Cancellation

Sent by root to a container to cancel a specific task. The container orchestrator stops the SDK session for the task's agent. Unlike `shutdown`, the container and other agents/tasks continue running.

```typescript
/** Instructs a container to cancel a specific task. */
export interface TaskCancelMsg {
  task_id: string;
  cascade: boolean;
  reason?: string;
}
```

**TaskCancelMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `task_id` | `string` | Yes | Task to cancel |
| `cascade` | `boolean` | Yes | If true, also cancel all subtasks |
| `reason` | `string` | No | Reason for cancellation |

### Container-to-Root (9 types)

#### `ready` -- Initialization Complete

```typescript
/** Signals that a container has initialised and is ready. */
export interface ReadyMsg {
  team_id: string;
  agent_count: number;
  protocol_version: string;
}
```

**ReadyMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `team_id` | `string` | Yes | Team TID |
| `agent_count` | `number` | Yes | Number of agents initialized |
| `protocol_version` | `string` | Yes | Protocol version supported by this container |

#### `heartbeat` -- Periodic Health Data

Sent every 30 seconds. Contains full verbose agent status for every agent in the container.

```typescript
/** Carries periodic health data from a container. */
export interface HeartbeatMsg {
  team_id: string;
  agents: AgentStatus[];
}

/** Represents one agent's health in a heartbeat. */
export interface AgentStatus {
  aid: string;
  status: string;
  detail?: string;
  elapsed_seconds: number;
  memory_mb: number;
}
```

**HeartbeatMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `team_id` | `string` | Yes | Team TID |
| `agents` | `AgentStatus[]` | Yes | Status of all agents |

**AgentStatus fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `aid` | `string` | Yes | Agent AID |
| `status` | `string` | Yes | Agent status (`idle` / `busy` / `error` / `starting`) |
| `detail` | `string` | No | Current activity detail (verbose) |
| `elapsed_seconds` | `number` | Yes | Time since last status change |
| `memory_mb` | `number` | Yes | Agent memory usage in MB |

Agent status values:
- `idle` -- waiting for work
- `busy` -- executing a task (includes detail, elapsed_seconds)
- `error` -- agent encountered an error
- `starting` -- SDK instance is initializing

The `detail` field is **verbose by default** -- contains the agent SDK's current activity with full context. This feeds directly into the database log and UI.

#### `task_result` -- Task Completion

```typescript
/**
 * Carries the result of a completed task.
 * Duration is nanoseconds on the wire.
 */
export interface TaskResultMsg {
  task_id: string;
  agent_aid: string;
  status: string;
  result?: string;
  error?: string;
  files_created?: string[];
  duration: number;
}
```

**TaskResultMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `task_id` | `string` | Yes | Task identifier |
| `agent_aid` | `string` | Yes | Agent that completed the task |
| `status` | `string` | Yes | Result status (`completed` / `failed`) |
| `result` | `string` | No | Task result text |
| `error` | `string` | No | Error message (on failure) |
| `files_created` | `string[]` | No | List of created file paths |
| `duration` | `number` | Yes | Task duration (nanoseconds) |

**Task Result Delivery Guarantees:**

Task results are persisted to SQLite by root immediately on receipt — before forwarding to the requesting team lead. This ensures results survive crashes:

1. Root receives `task_result` from container
2. Root persists result to TaskStore (SQLite) — status, result text, error, duration
3. Root forwards result to the requesting team lead (or main assistant)
4. If the requesting agent crashes before receiving the result, the result is not lost
5. On reconnection, root checks for completed-but-undelivered results and replays them to the reconnected container
6. Results have a configurable TTL (default 24 hours) — expired results are archived with logs

This guarantees at-least-once delivery. Receivers must be idempotent — processing the same `task_result` twice should be safe (the TaskStore's `update()` is idempotent by task ID).

#### `escalation` -- Task Escalation

```typescript
/** Requests that a task be escalated to a supervisor. */
export interface EscalationMsg {
  correlation_id: string;
  task_id: string;
  agent_aid: string;
  source_team: string;
  destination_team: string;
  escalation_level: number;
  reason: string;
  context: Record<string, JsonValue>;
}
```

**EscalationMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `correlation_id` | `string` | Yes | Unique ID tracking the entire escalation chain (same for follow-up questions) |
| `task_id` | `string` | Yes | Task being escalated |
| `agent_aid` | `string` | Yes | AID of the agent escalating |
| `source_team` | `string` | Yes | TID of the container the escalation came from |
| `destination_team` | `string` | Yes | TID of the container the escalation is routed to |
| `escalation_level` | `number` | Yes | Depth of the escalation (1 = direct supervisor, 2 = supervisor's supervisor, etc.) |
| `reason` | `string` | Yes | Escalation reason (`need_guidance` / `out_of_scope` / `error` / `timeout`) |
| `context` | `Record<string, JsonValue>` | Yes | Additional context for the supervisor |

Standard escalation reasons:
- `need_guidance` -- agent needs information or a decision from its supervisor
- `out_of_scope` -- the dispatched task falls outside the team's purpose/scope. The supervisor (parent team lead or main assistant) re-routes the work to an appropriate team. The task is not marked as failed.
- `error` -- agent encountered an unrecoverable error
- `timeout` -- agent exceeded its time limit

> **Note:** Escalations always flow upward through the team hierarchy. Downward responses use the separate `escalation_response` message type, providing clean type discrimination at the handler level.

#### `log_event` -- Structured Log Transport

Non-root containers stream structured log entries to root for centralized DB storage. This avoids each container needing direct database access and ensures all logs are aggregated in a single location.

```typescript
/** Non-root container log transport. Containers stream structured log entries to root for centralized DB storage. */
export interface LogEventMsg {
  type: 'log_event';
  level: 'debug' | 'info' | 'warn' | 'error';
  source_aid: string;
  message: string;
  metadata: Record<string, JsonValue>;
  timestamp: string;
}
```

**LogEventMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `string` | Yes | Always `'log_event'` |
| `level` | `string` | Yes | Log severity: `debug`, `info`, `warn`, `error` |
| `source_aid` | `string` | Yes | AID of the originating agent |
| `message` | `string` | Yes | Human-readable log message |
| `metadata` | `object` | Yes | Structured context (tool name, task ID, etc.) |
| `timestamp` | `string` | Yes | ISO 8601 timestamp from the originating container |

#### `tool_call` -- SDK Custom Tool Invocation

Sent when an agent invokes an SDK custom tool. Root processes the call via its `SDKToolHandler` and responds with a `tool_result`.

```typescript
/** Sent by a container when an agent invokes an SDK tool. */
export interface ToolCallMsg {
  call_id: string;
  tool_name: string;
  arguments: JsonValue;
  agent_aid: string;
}
```

**ToolCallMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `call_id` | `string` | Yes | Unique call identifier |
| `tool_name` | `string` | Yes | SDK tool name (e.g., `create_team`) |
| `arguments` | `JsonValue` | Yes | Tool arguments |
| `agent_aid` | `string` | Yes | Agent making the call |

#### `status_update` -- Agent Status Change

```typescript
/** Carries an agent status change notification. */
export interface StatusUpdateMsg {
  agent_aid: string;
  status: string;
  detail?: string;
}
```

**StatusUpdateMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agent_aid` | `string` | Yes | Agent AID |
| `status` | `string` | Yes | New agent status |
| `detail` | `string` | No | Status detail |

#### `agent_ready` -- Agent Hot-Reload Acknowledgment

Sent by a container to acknowledge that an `agent_added` message was processed.

```typescript
/** Ack from a container that an agent_added was processed. */
export interface AgentReadyMsg {
  aid: string;
}
```

**AgentReadyMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `aid` | `string` | Yes | AID of the agent that was initialized |

#### `org_chart_update` -- Agent Creation/Deletion Reporting

Reports agent creation or deletion to root for org chart synchronization. Sent whenever an agent is added or removed from a team — both during initial team setup (via `create_team`) and dynamically mid-flight.

```typescript
/** Reports an agent creation or deletion for org chart synchronization. */
export interface OrgChartUpdateMsg {
  action: 'agent_added' | 'agent_removed';
  team_slug: string;
  agent_aid: string;
  agent_name: string;
  timestamp: string;  // ISO 8601
}
```

**OrgChartUpdateMsg fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `action` | `string` | Yes | `agent_added` or `agent_removed` |
| `team_slug` | `string` | Yes | Slug of the team the change applies to (slug, not TID -- container sends its own slug; root resolves to TID internally) |
| `agent_aid` | `string` | Yes | AID of the affected agent |
| `agent_name` | `string` | Yes | Display name of the affected agent |
| `timestamp` | `string` | Yes | ISO 8601 timestamp |

Root updates its in-memory OrgChart index on receipt, logs the change to SQLite (org_chart_changes table) and stdout, and pushes the update to the web portal's event stream. If root misses an update due to a WS disconnect, a full org chart sync is performed on reconnect.

## Built-in Tools

See [[Built-in Tools]] for the canonical tool catalog, schemas, timeouts, and role-based access.

The wire format for tool calls uses the `tool_call` and `tool_result` message types documented above.

## Escalation Routing

When an agent escalates a task, the task is **paused** (status: `escalated`) and the `escalation` message travels over the single WS connection to root. Each escalation carries a **correlation ID** that tracks the entire escalation chain. Root looks up the org chart to determine the correct destination agent and container, then routes the message accordingly. Every hop through root's WS hub is logged to SQLite and stdout with source agent, destination agent, correlation ID, message type, and message summary.

The answer flows back **layer-by-layer** through the same escalation chain — each team lead in the chain forwards the response down. If a team lead in the chain has additional questions, those can be sent back up as follow-up escalations using the same correlation ID. When the final answer reaches the originating agent, the task resumes (status: `running`).

### Routing Example

```
Agent-4 (worker in Team A1 container)
  └─ escalates via WS → Root  [correlationId: "esc-abc-123", type: escalation]
       └─ org chart lookup: Agent-4's supervisor = Agent-3 (Team A1 lead, lives in Team A container)
       └─ root routes escalation to Team A container → Agent-3
       └─ Agent-4's task paused (status: escalated)

Agent-3 (Team A1 lead in Team A container)
  └─ can't resolve, escalates via WS → Root  [correlationId: "esc-abc-123", type: escalation]
       └─ org chart lookup: Agent-3's supervisor = Team-A Lead (lives in root container)
       └─ root routes escalation to local orchestrator → Team-A Lead

Team-A Lead (in root container)
  └─ makes decision, response flows back down:
       Root → Team A container (Agent-3)  [correlationId: "esc-abc-123", type: escalation_response]
       Agent-3 forwards → Root → Team A1 container (Agent-4)  [correlationId: "esc-abc-123", type: escalation_response]
       Agent-4's task resumes (status: running)
```

Each hop is a separate WS message. Root never short-circuits routing -- even when source and destination are in the same container, the message passes through root's hub so the hop is logged.

The following diagram shows a multi-level escalation with correlation ID tracking and the possibility of follow-up questions flowing back through the chain.

```mermaid
sequenceDiagram
    participant A4 as Agent-4 (Team A1)
    participant R as Root Hub
    participant A3 as Agent-3 (Team A Lead, in Team A)
    participant TL as Team-A Lead (Root)

    Note over A4: Task paused (status: escalated)
    A4->>R: escalation [corr: esc-abc-123]
    R->>R: Org chart lookup: A4 supervisor = A3
    R->>A3: Route escalation [corr: esc-abc-123]

    Note over A3: Cannot resolve
    A3->>R: escalation [corr: esc-abc-123]
    R->>R: Org chart lookup: A3 supervisor = Team-A Lead
    R->>TL: Route escalation [corr: esc-abc-123]

    alt Follow-up question needed
        TL->>R: escalation_response [corr: esc-abc-123]
        R->>A3: Route response [corr: esc-abc-123]
        A3->>R: escalation [corr: esc-abc-123]
        R->>TL: Route escalation [corr: esc-abc-123]
    end

    TL->>R: escalation_response [corr: esc-abc-123]
    R->>A3: Route response [corr: esc-abc-123]
    A3->>R: forward escalation_response [corr: esc-abc-123]
    R->>A4: Route response [corr: esc-abc-123]
    Note over A4: Task resumes (status: running)
```

### Escalation Log Fields

| Field | Description |
|-------|-------------|
| `source_aid` | AID of the agent that initiated the escalation |
| `destination_aid` | AID of the resolved supervisor agent |
| `source_team` | TID of the container the escalation came from |
| `destination_team` | TID of the container the escalation is routed to |
| `correlation_id` | Unique ID tracking the entire escalation chain (same for follow-up questions) |
| `escalation_level` | Depth of the escalation (1 = direct supervisor, 2 = supervisor's supervisor, etc.) |
| `task_id` | The task being escalated |
| `reason` | Agent's stated reason for escalation (e.g., `need_guidance`, `out_of_scope`, `error`, `timeout`) |
| `message_summary` | Truncated context for log readability |

## Error Codes

When a tool call fails, the `tool_result` message carries an `error_code` and `error_message` instead of a `result`. The error codes are defined in `messages.ts`:

```typescript
export type WSErrorCode =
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
| `NOT_FOUND` | 404 | Resource not found |
| `VALIDATION_ERROR` | 400 | Input validation failed (user-facing detail preserved) |
| `CONFLICT` | 409 | Resource conflict (e.g., duplicate slug) |
| `ENCRYPTION_LOCKED` | 423 | Encryption locked, unlock required |
| `RATE_LIMITED` | 429 | Rate limit exceeded |
| `ACCESS_DENIED` | 403 | Access denied |
| `INTERNAL_ERROR` | 500 | Internal error (message sanitized -- file paths and stack traces stripped) |
| `DEPTH_LIMIT_EXCEEDED` | 422 | Team creation rejected -- max nesting depth reached |
| `CYCLE_DETECTED` | 422 | Task dependency would create a circular dependency in the DAG |

Domain errors are mapped to WS error codes via `mapDomainErrorToWSError()` in `protocol.ts`. Error messages for `INTERNAL_ERROR` are sanitized to strip file paths and stack traces before being sent to the container.

## Connection Implementation

The `Connection` class (`backend/src/ws/connection.ts`) wraps a `ws.WebSocket` instance with:

| Feature | Detail |
|---------|--------|
| Write queue | 256-message capacity, closes connection if full |
| Rate limiter | Token bucket: 100 msgs/sec, burst 100 |
| Ping/pong keepalive | Ping every 30s, close if no pong within 10s |
| Max message size | 1 MB inbound limit |
| Write flush | Queue flushed via `queueMicrotask` |

The `Hub` class (`backend/src/ws/hub.ts`) manages connections from all containers:
- One connection per team ID (`Map<string, WSConnection>`)
- `noServer` mode for full HTTP upgrade control
- Only handles upgrades on the `/ws/container` path
- Origin header validation (optional, for non-container clients)
- `sendToTeam()`, `broadcastAll()`, `getConnectedTeams()`

## 3rd-Party MCP Servers

Teams can configure external MCP servers for additional capabilities. These are started as child processes inside the container and connected to agent SDK instances.

```yaml
# in team.yaml
mcp_servers:
  - name: "github"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_TOKEN: "{secrets.GITHUB_TOKEN}"
  - name: "postgres"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-postgres"]
    env:
      DATABASE_URL: "{secrets.TEAM_DB_URL}"
  - name: "web-search"
    command: "uvx"
    args: ["mcp-server-fetch"]
```

Lifecycle:
1. Container orchestrator receives MCP server config in `container_init`
2. Starts each MCP server as a child process (stdio transport)
3. Connects agent SDK instances to configured MCP servers
4. MCP server status reported in heartbeats
5. MCP servers stopped on container shutdown

All containers run the same `openhive` image with Node.js + Python pre-installed, so `npx` and `uvx` commands work out of the box.

## Heartbeat and Timeout System

### Heartbeat

The following diagram shows the heartbeat monitoring cycle, including the healthy path, unhealthy detection, and recovery behavior.

```mermaid
sequenceDiagram
    participant C as Team Container
    participant R as Root Hub
    participant HM as HealthManager

    loop Every 30s (healthy)
        C->>R: heartbeat {team_id, agents[]}
        R->>HM: Update last_heartbeat
        HM->>HM: Mark healthy
    end

    Note over C,HM: Container becomes unresponsive
    R->>R: 30s... no heartbeat
    R->>R: 60s... no heartbeat
    R->>HM: 90s threshold exceeded
    HM->>HM: Mark unhealthy

    alt Container reconnects
        C->>R: heartbeat {team_id, agents[]}
        R->>HM: Update last_heartbeat
        HM->>HM: Mark healthy
        R->>C: Replay queued tasks
    else Container unrecoverable
        R->>R: Log container failure
        R->>R: Queue pending tasks in TaskStore
    end
```

- Container orchestrator sends heartbeat every **30 seconds**
- Contains full verbose agent status: idle, busy (with task detail), error, starting
- `detail` field is **verbose by default** -- full context of current SDK activity
- Root tracks `last_heartbeat` per container
- If no heartbeat received within **90 seconds** (3 missed), container marked as unhealthy

### Timeout
- Per-agent timeout: configurable, default **30 minutes**
- If an agent has been `busy` for longer than its timeout, container orchestrator kills the SDK instance
- Task marked as `timeout` in root's TaskStore
- Timeout applies to team leads and members equally
- Max turns set to **200** as a safety cap (rarely hit, timeout is the primary limit)

### Recovery
- On unexpected disconnect: root queues pending dispatches in TaskStore
- On reconnection: root replays queued tasks
- On agent timeout: task marked failed, escalated to team lead (or user if no lead)

## Security

- **Secrets** passed via WebSocket `container_init` message, NOT via env vars or disk
- **Exception:** The one-time WS auth token is the ONLY secret passed as an env var (needed before WebSocket connection is established)
- Orchestrator sets provider env vars per agent SDK instance based on `provider.type`:
  - `type: "anthropic_direct"` -> sets `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL`
  - `type: "oauth"` -> sets `CLAUDE_CODE_OAUTH_TOKEN` (Claude Agent SDK recognizes this natively)
  - Both types -> sets `ANTHROPIC_DEFAULT_HAIKU_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL` from provider model mappings
  - Agent's `model_tier` determines `ANTHROPIC_DEFAULT_MODEL`
- MCP server secrets resolved from the `secrets` object using template syntax: `{secrets.GITHUB_TOKEN}` -> actual value
- All agents run with `permissionMode: 'bypassPermissions'` (isolated container environment)
- WebSocket connection authenticated by one-time token passed as query parameter on HTTP upgrade (`?team=<tid>&token=<token>`), validated at upgrade handshake level (generated by root, passed as env var to container)
- Internal WebSocket endpoint not exposed externally (Docker network only)

> **Permission Violation Handling:** When an agent invokes a tool not listed in its `allowedTools` (configured via `.claude/settings.json`), the SDK returns a structured error response -- not a silent failure. The error indicates the tool is unavailable, allowing the agent to adjust its approach or escalate to its team lead. This behavior is enforced by the SDK's built-in permission system and does not require custom error handling in the orchestrator.
