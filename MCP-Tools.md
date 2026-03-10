# MCP Tools

Agents access ~22 built-in management tools via an in-process MCP server (`openhive-tools`) created by the Claude Agent SDK. This server runs in the same Node.js process as the agent -- no separate process or subprocess overhead.

Built-in tools are internal management tools, separate from third-party MCP servers (which provide external capabilities like GitHub, databases, etc.). Any container can invoke these tools -- not just root. This enables recursive operations: a team lead in any container can create child teams via the same tool pipeline.

For the skill layer that guides how agents use these tools, see [[Skill-Standards]]. For the wire protocol that carries tool calls between containers, see [[WebSocket-Protocol]].

> **Note:** The tool catalog below represents the v2 target. Individual tool signatures may evolve during implementation, but the categories and tool count (22 tools across 10 categories) are stable.

---

## Tool Catalog

### Container Tools (3)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `spawn_container` | Create and start a new Docker container for a team. Blocking -- waits until container is ready and connected via WebSocket. | `team_slug`, `image` (opt), `env` (opt) | Container ID, connection status |
| `stop_container` | Stop a running team container gracefully. Sends SIGTERM, waits for shutdown, then SIGKILL if unresponsive. | `team_slug` | Confirmation, final status |
| `list_containers` | List all running containers with their team associations and health status. | -- | Container list with health |

### Team Tools (2)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `create_team` | Create a new team with workspace scaffolding. Provisions workspace directory, writes team.yaml, and updates org chart. | `slug`, `leader_aid`, `purpose` | Team slug, leader AID, status |
| `create_agent` | Create a new agent within an existing team. Writes agent definition file and registers in org chart. | `name`, `description`, `team_slug`, `model` (opt), `skills` (opt) | Agent AID |

### Task Tools (3)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `create_task` | Create a top-level task and assign it to an agent. | `agent_aid`, `prompt`, `priority` (opt), `blocked_by` (opt), `max_retries` (opt) | Task ID |
| `dispatch_subtask` | Create a subtask linked to a parent task. Inherits the parent's escalation chain. | `agent_aid`, `prompt`, `parent_task_id`, `blocked_by` (opt), `priority` (opt) | Subtask ID |
| `update_task_status` | Update a task's status (completed, failed, cancelled). Includes result or error payload. | `task_id`, `status`, `result` (opt), `error` (opt) | Updated task status |

### Messaging Tool (1)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `send_message` | Send a message to another agent or team lead. Routed through the WebSocket hub. | `target_aid`, `content`, `correlation_id` (opt) | Delivery confirmation |

### Orchestration Tool (1)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `escalate` | Escalate a task to the agent's supervisor. Pauses the current task and routes the escalation up the chain of command. | `task_id`, `reason`, `context` | Escalation confirmation, correlation ID |

### Memory Tools (2)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `save_memory` | Save a memory entry for the calling agent. Writes to both workspace file and SQLite index. | `content`, `memory_type` (`curated` or `daily`) | Memory ID, status |
| `recall_memory` | Search agent memories by keyword query. Searches workspace files and SQLite index. | `query`, `limit` (opt), `since` (opt) | Memory entries array |

### Integration Tools (3)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `create_integration` | Create a new integration configuration. Scaffolds the integration directory with config template. | `name`, `type`, `config` | Integration ID, config path |
| `test_integration` | Test an integration configuration against its target service. Validates credentials and connectivity. | `integration_id` | Test result, errors (if any) |
| `activate_integration` | Activate a tested integration, making it available to agents. | `integration_id` | Activation status |

### Secret Management Tools (2)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `get_credential` | Retrieve a credential by key. Scoped to the calling agent's team. Decrypted at read time (AES-256-GCM). | `key` | Credential value |
| `set_credential` | Store or update a credential. Encrypted at rest. Scoped to the calling agent's team. | `key`, `value`, `scope` (opt) | Confirmation |

### Query Tools (4)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `get_team` | Get configuration and status for a specific team. | `slug` | Team config, agent list, status |
| `get_task` | Get the current status, result, and metadata for a task. Supports filtering by status. | `task_id`, `status` (opt filter) | Task detail object |
| `get_health` | Get health status for agents and containers. Includes heartbeat recency, task load, and memory usage. | `scope` (opt: team slug or agent AID) | Health report |
| `inspect_topology` | Get the full org chart tree: teams, agents, parent-child relationships, and container mappings. | `depth` (opt) | Topology tree |

### Event Tool (1)

| Tool | Description | Key Parameters | Returns |
|------|-------------|----------------|---------|
| `register_webhook` | Register a webhook endpoint for external event triggers. Creates a route at `/api/v1/hooks/<path>`. | `path`, `target_team`, `event_type` (opt) | Webhook URL, registration ID |

---

## What Changed from v1

### Removed Tools

| v1 Tool | Replacement | Rationale |
|---------|-------------|-----------|
| `get_config`, `update_config` | Config portal | Admin configuration belongs in the web portal, not in agent tool calls. |
| `get_system_status` | `get_health` + `inspect_topology` | Split into focused query tools with clearer scope. |
| `list_channels`, `enable_channel`, `disable_channel` | Config portal | Channel management is an admin concern, not an agent concern. |
| `delete_team`, `delete_agent` | Config portal (admin-only) | Destructive operations removed from agent tooling. Require admin confirmation through the portal. |
| `update_team` | Config portal | Team configuration updates are admin operations. |
| `dispatch_task` (fire-and-forget) | `create_task` | Renamed for clarity. Same semantics. |
| `dispatch_task_and_wait` | `create_task` + poll via `get_task` | Eliminated the blocking variant. Agents poll for completion, which is more resilient to timeouts and allows interleaving. |
| `cancel_task` | `update_task_status(status: 'cancelled')` | Folded into the general status update tool. |
| `list_tasks` | `get_task` with filters, `inspect_topology` | Task listing merged into existing query tools. |
| `list_teams` | `inspect_topology` | Team listing merged into topology inspection. |
| `get_member_status` | `get_health`, `inspect_topology` | Agent status merged into health and topology queries. |
| `consolidate_results` | LLM does this via skills | Result consolidation is a judgment task (what to include, how to summarize). Belongs in skills, not tools. |
| `create_skill`, `load_skill` | File operations (Read, Write, Edit) | Skill management is file I/O. No special tool needed when agents can read and write files directly. |

### New in v2

| Tool | Category | Rationale |
|------|----------|-----------|
| `spawn_container`, `stop_container`, `list_containers` | Container | Explicit container lifecycle management. v1 embedded this in team creation; v2 separates the concerns. |
| `create_integration`, `test_integration`, `activate_integration` | Integration | Supports the [[Self-Developing-Integrations]] pattern. Agents create, test, and activate their own integrations. |
| `get_credential`, `set_credential` | Secrets | Agents managing integrations need secure credential storage. Scoped per-team with AES-256-GCM encryption. |
| `register_webhook` | Events | Event-driven triggers. Agents can register webhook endpoints for external services to call. |

---

## Tool Scope by Role

Not all tools are available to every agent. Access depends on the agent's role in the hierarchy.

| Tool | Main Assistant | Team Lead | Member |
|------|:-:|:-:|:-:|
| `spawn_container` | Yes | -- | -- |
| `stop_container` | Yes | -- | -- |
| `list_containers` | Yes | -- | -- |
| `create_team` | Yes | Yes (sub-teams) | -- |
| `create_agent` | Yes | Yes (own team) | -- |
| `create_task` | Yes | Yes (scoped) | -- |
| `dispatch_subtask` | Yes | Yes | -- |
| `update_task_status` | Yes | Yes | Yes |
| `send_message` | Yes | Yes | Yes |
| `escalate` | Yes | Yes | Yes |
| `save_memory` | Yes | Yes | Yes |
| `recall_memory` | Yes | Yes | Yes |
| `create_integration` | Yes | Yes | -- |
| `test_integration` | Yes | Yes | -- |
| `activate_integration` | Yes | Yes | -- |
| `get_credential` | Yes | Yes | Yes |
| `set_credential` | Yes | Yes | -- |
| `get_team` | Yes | Yes | -- |
| `get_task` | Yes | Yes | Yes |
| `get_health` | Yes | Yes | -- |
| `inspect_topology` | Yes | Yes | -- |
| `register_webhook` | Yes | Yes | -- |

**Summary:**

- **Main Assistant:** Full access to all ~22 tools.
- **Team Lead:** Team-scoped access. Can manage sub-teams, tasks, integrations, and query topology. Cannot manage containers directly.
- **Member:** Minimal tool access. Can update task status, send messages, escalate, manage own memory, read credentials, and query own tasks.

**Enforcement:** Tool access is controlled by the SDK's permission system via `.claude/settings.json`. Each agent role receives a `settings.json` with the appropriate `allowedTools` list, written by the orchestrator before starting the SDK instance. Permission violations return a structured error (not a silent failure), allowing the agent to adjust or escalate. See [[WebSocket-Protocol]] for `ACCESS_DENIED` error handling.

---

## Tool Call Flow

The following diagram traces a tool call from an agent through the in-process MCP server, across WebSocket to root, and back.

```mermaid
sequenceDiagram
    participant AG as Agent (SDK)
    participant MCP as In-Process MCP<br/>(openhive-tools)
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

    STH->>STH: Execute tool logic
    alt Success
        STH->>HUB: tool_result {call_id, result}
    else Failure
        STH->>HUB: tool_result {call_id, error_code, error_message}
    end
    HUB->>WS: Forward result
    WS->>BR: Correlate by call_id
    BR->>MCP: Resolve promise
    MCP->>AG: Return result to SDK
```

Every tool call crosses the root WebSocket hub, where it is authorized against the org chart before execution. The `call_id` enables async correlation -- the bridge holds a pending promise map keyed by `call_id` and resolves when the matching result arrives.

---

## Timeout Tiers

Tools are assigned to timeout tiers based on their operational characteristics. See [[Design-Rules]] CON-09, CON-10, CON-11.

| Tier | Timeout | Tools |
|------|---------|-------|
| **Query** | 10s | `get_team`, `get_task`, `get_health`, `inspect_topology`, `recall_memory`, `get_credential`, `list_containers` |
| **Mutating** | 60s | `create_team`, `create_agent`, `create_task`, `dispatch_subtask`, `update_task_status`, `send_message`, `escalate`, `save_memory`, `set_credential`, `register_webhook` |
| **Blocking** | 5 min | `spawn_container`, `stop_container`, `create_integration`, `test_integration`, `activate_integration` |

Query tools are read-only and should complete fast. Mutating tools modify state but complete within a bounded time. Blocking tools involve external operations (Docker lifecycle, API connectivity tests) that may take significant time.

---

## SDK Workspace Contract

Each container runs an in-process MCP server with tools scoped to its role. The SDK is configured with `settingSources: ['project']`, meaning it loads configuration exclusively from the workspace's `.claude/` directory.

| File | Purpose |
|------|---------|
| `.claude/settings.json` | Allowed tools, permission configuration |
| `.claude/agents/<name>.md` | Agent definitions (YAML frontmatter + Markdown body) |
| `.claude/skills/<name>/SKILL.md` | Skill definitions |

The workspace path is injected via environment variable. All file operations performed by agents are scoped to their workspace directory. This prevents agents from accessing files outside their team's boundary.

### Role-Based SDK Configuration

| Setting | Main Assistant | Team Lead | Member |
|---------|:-:|:-:|:-:|
| MCP servers | `openhive-tools` (all tools) | `openhive-tools` (scoped) | `openhive-tools` (minimal) |
| `settingSources` | `['project']` | `['project']` | `['project']` |
| `permissionMode` | `bypassPermissions` | `bypassPermissions` | `bypassPermissions` |
| Working directory | `/app/workspace` | `/app/workspace` | `/app/workspace/work/tasks/<id>` |
| System prompt additions | MEMORY.md | MEMORY.md | MEMORY.md |

All agents run with `permissionMode: bypassPermissions` because they operate in isolated containers. Security is enforced at the tool scope level (which tools are available) and at the root hub level (authorization checks on every tool call), not at the SDK permission prompt level.

---

## Cross-References

| Topic | Page |
|---|---|
| Skill format and authoring conventions | [[Skill-Standards]] |
| Design invariants and timeout constraints | [[Design-Rules]] |
| Architecture and dispatch chain | [[Architecture]] |
| WebSocket wire protocol for tool_call / tool_result | [[WebSocket-Protocol]] |
| Self-developing integration pattern | [[Self-Developing-Integrations]] |
| Control plane internals and container lifecycle | [[Control-Plane]] |
| Database tables for tasks, messages, memories | [[Database-Schema]] |
