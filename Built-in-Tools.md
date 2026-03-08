# OpenHive - Built-in Tools

## Overview

Agents access 28 built-in management tools via an in-process [[Glossary#mcp]] server (`openhive-tools`) created by the Claude Agent SDK's `createSdkMcpServer()`. This server runs in the same Node.js process as the agent -- no separate process or subprocess overhead.

When an agent calls a tool, the in-process MCP server forwards it through the [[Glossary#mcpbridge]], which sends a `tool_call` message over the single WebSocket connection to root's backend handler ([[Core Interfaces#sdktoolhandler]]), which performs the actual work (creating directories, writing configs, provisioning containers, etc.) and returns the result.

Built-in tools are **internal management tools**, separate from 3rd-party MCP servers (which provide external capabilities like GitHub, databases, etc.). Any container can invoke these tools -- not just root. This enables recursive team creation: a team lead in any container can create child teams via the same tool pipeline.

Each built-in tool is also documented as a [[Glossary#skillmd]] file in `main-assistant/.claude/skills/`, which gets copied into every team workspace during scaffolding. These skill files teach agents how to use each tool (parameters, examples, usage patterns).

---

## Tool Categories

| Category | Count | Tools |
|----------|-------|-------|
| Admin | 6 | `get_config`, `update_config`, `get_system_status`, `list_channels`, `enable_channel`, `disable_channel` |
| Team Management | 7 | `create_team`, `create_agent`, `delete_team`, `delete_agent`, `list_teams`, `get_team`, `update_team` |
| Task Management | 6 | `dispatch_task`, `dispatch_task_and_wait`, `dispatch_subtask`, `get_task_status`, `cancel_task`, `list_tasks` |
| Status & Coordination | 3 | `get_member_status`, `escalate`, `consolidate_results` |
| Skill Management | 4 | `create_skill`, `load_skill`, `refine_skill`, `install_skill` |
| Memory | 2 | `save_memory`, `recall_memory` |
| **Total** | **28** | |

---

## Admin Tools (6)

| Tool | Description | Key Args | Return | Timeout |
|------|-------------|----------|--------|---------|
| `get_config` | Get the current system configuration | -- | System config object | 10s |
| `update_config` | Update a configuration value | `path`, `value` | Updated config | 60s |
| `get_system_status` | Get current system status including connected teams and agents | -- | Teams, agents, health | 10s |
| `list_channels` | List all messaging channels and their status | -- | Channel list + status | 10s |
| `enable_channel` | Enable a messaging channel | `channel_name` | Success confirmation | 60s |
| `disable_channel` | Disable a messaging channel | `channel_name` | Success confirmation | 60s |

## Team Management Tools (7)

| Tool | Description | Key Args | Return | Timeout |
|------|-------------|----------|--------|---------|
| `create_team` | Create a new team. Blocking -- waits until team is fully staffed. | `slug`, `leader_aid`, `purpose` | Team slug, members, status | 60s |
| `create_agent` | Create a new agent in a team | `name`, `description`, `team_slug` | Agent AID | 60s |
| `delete_team` | Delete a team and its configuration | `slug` | Success confirmation | 60s |
| `delete_agent` | Delete an agent from a team | `aid` | Success confirmation | 60s |
| `list_teams` | List all teams in the org chart | -- | Team list | 10s |
| `get_team` | Get configuration for a specific team | `slug` | Team config | 10s |
| `update_team` | Update a team configuration field | `slug`, `field`, `value` | Updated team config | 60s |

> **Two-step team creation:** Creating a team requires two separate tool calls. First `create_agent` to create the lead agent in the parent team (returns an [[Glossary#aid]]). Then `create_team` with the returned AID as `leader_aid`. The `create_team` call is blocking and may take 30-60 seconds.

## Task Management Tools (6)

| Tool | Description | Key Args | Return | Timeout |
|------|-------------|----------|--------|---------|
| `dispatch_task` | Dispatch a task to an agent (top-level task creation) | `agent_aid`, `prompt` | Task ID | 60s |
| `dispatch_task_and_wait` | Dispatch a task and block until completion | `agent_aid`, `prompt` | Task result | 5m |
| `dispatch_subtask` | Dispatch a subtask linked to a parent task | `parent_task_id`, `agent_aid`, `prompt` | Subtask ID | 60s |
| `get_task_status` | Get the current status of a task | `task_id` | Task status object | 10s |
| `cancel_task` | Cancel a pending or running task | `task_id` | Success confirmation | 60s |
| `list_tasks` | List tasks filtered by team or status | `team_slug`, `status` | Task list | 10s |

## Status and Coordination Tools (3)

| Tool | Description | Key Args | Return | Timeout |
|------|-------------|----------|--------|---------|
| `get_member_status` | Get the status of an agent or team member | `aid` | Agent status detail | 10s |
| `escalate` | Escalate a task to a supervisor | `task_id`, `reason`, `context` | Escalation confirmation | 60s |
| `consolidate_results` | Retrieve and consolidate subtask results | `task_ids` | Merged subtask results | 10s |

## Skill Management Tools (4)

| Tool | Description | Key Args | Return | Timeout |
|------|-------------|----------|--------|---------|
| `create_skill` | Create a new skill definition file in a workspace | `name`, `description`, `body` | Skill path | 60s |
| `load_skill` | Load a skill definition by name | `name` | Skill definition | 10s |
| `refine_skill` | Read and update an existing skill definition | `name`, `updates` | Updated skill path | 60s |
| `install_skill` | Download a skill from registry URL or direct URL into workspace | `name`, `registry_url` or `url` | Installed skill path | 30s |

## Memory Tools (2)

| Tool | Description | Key Args | Return | Timeout |
|------|-------------|----------|--------|---------|
| `save_memory` | Write to agent's MEMORY.md or daily log file | `content`, `memory_type` | Success confirmation | 10s |
| `recall_memory` | Search agent's memory files and SQLite memory store | `query`, `since` | Memory entries | 10s |

---

## Tool Scope by Role

Not all tools are available to every agent role. The scope depends on the agent's position in the hierarchy:

| Tool Category | Main Assistant | Team Lead | Regular Member |
|---------------|:-:|:-:|:-:|
| Admin (6) | Yes | -- | -- |
| Team Management (7) | Yes | -- | -- |
| Task Management (6) | Yes | Yes (scoped) | -- |
| Status & Coordination (3) | Yes | Yes | -- |
| Skill Management (4) | Yes | Yes | -- |
| Memory (2) | Yes | Yes | Yes |

- **Main Assistant:** All 28 tools (admin, team, task, status, skill management, memory)
- **Team Leads:** Team-scoped tools (`dispatch_subtask`, `get_member_status`, `escalate`, `consolidate_results`, skill tools, memory tools)
- **Regular Members:** No built-in management tools (only their configured 3rd-party MCP servers and memory tools)

**Enforcement:** Tool access is controlled by the SDK's built-in permission system via `.claude/settings.json` (see `settingSources: ['project']` in SDK Workspace Contract below). Each agent role gets a different `settings.json` with its `allowedTools` list. The orchestrator writes the appropriate settings file to the agent's workspace before starting the SDK instance.

**Permission violations:** When an agent invokes a tool not listed in its `allowedTools`, the SDK returns a structured error response — not a silent failure. The error indicates the tool is unavailable, allowing the agent to adjust its approach or escalate to its team lead. This is enforced by the SDK itself; no custom error handling is needed in the orchestrator. See [[WebSocket Protocol]] for the `ACCESS_DENIED` error code.

---

## End-to-End Tool Call Flow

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

---

## Timeout Categories

Tools are categorized into three timeout tiers (see [[Design Rules#con-09]], [[Design Rules#con-10]], [[Design Rules#con-11]]):

```typescript
export const QUERY_TIMEOUT_MS = 10_000;         // 10s -- read/query operations
export const MUTATING_TIMEOUT_MS = 60_000;       // 60s -- mutating/container operations
export const LONG_RUNNING_TIMEOUT_MS = 300_000;  // 5m  -- blocking operations
```

Only `dispatch_task_and_wait` uses the 5-minute long-running timeout. `install_skill` uses a 30-second timeout (between query and mutating tiers).

---

## SDK Workspace Contract

The Claude Agent SDK is configured with `settingSources: ['project']`, which means it loads configuration exclusively from the workspace's `.claude/` directory. This includes:

- `.claude/settings.json` -- allowed tools configuration
- `.claude/agents/<name>.md` -- agent definitions (YAML frontmatter + Markdown body)
- `.claude/skills/<name>/SKILL.md` -- skill definitions

---

## Role-Based SDK Configuration

Each agent role receives different SDK configuration when its executor is created:

| Setting | Main Assistant | Team Lead | Regular Member |
|---------|---------------|-----------|----------------|
| MCP servers | `openhive-tools` (28 tools) | `openhive-tools` (scoped subset) | 3rd-party MCP only |
| `settingSources` | `['project']` | `['project']` | `['project']` |
| `permissionMode` | `'bypassPermissions'` | `'bypassPermissions'` | `'bypassPermissions'` |
| Working directory | `/app/workspace` | `/app/workspace` | `/app/workspace/work/tasks/<id>` |
| System prompt additions | MEMORY.md content | MEMORY.md content | MEMORY.md content |

---

## See Also

- [[Core Interfaces#sdktoolhandler]] -- handler interface for tool calls
- [[Configuration Schemas#agent-definition-files]] -- agent definition file format
- [[WebSocket Protocol]] -- wire protocol for tool_call / tool_result messages
- [[Skills]] -- skill definition system
- [[Agent Memory]] -- memory tools detail
