# OpenHive - Glossary

Canonical definitions for domain-specific terms used throughout the OpenHive wiki. When a term has a specific technical meaning in the OpenHive context, it is defined here.

| Term | Definition |
|------|-----------|
| **AID** | Agent Identifier -- globally unique ID for agents. Format: `aid-name-hexchars` (e.g. `aid-weatherbot-abc12345`). Used as the primary key for agent lookup, message routing, and authorization. |
| **TID** | Team Identifier -- unique ID for teams. Format: `tid-name-hexchars` (e.g. `tid-backend-a1b2c3d4`). Used in the wire protocol and database. The root orchestrator resolves slug to TID at config load time. |
| **JID** | Chat/channel conversation identifier -- prefixed by channel type (e.g. `discord:123456`). Each messaging channel adapter provides its own prefix via `getJIDPrefix()`. |
| **MCP** | Model Context Protocol -- standard for tool servers. OpenHive exposes 28 built-in management tools via an in-process MCP server (`openhive-tools`) created by the SDK's `createSdkMcpServer()`. Separate from 3rd-party MCP servers which provide external capabilities. |
| **SDK** | Claude Agent SDK -- `@anthropic-ai/claude-agent-sdk`. Each agent is a standalone SDK instance with its own `query()` invocation, config, model, and session. |
| **Orchestrator** | Unified process running in every container. Same code everywhere; the root flag (`OPENHIVE_IS_ROOT=true`) determines which services start. The orchestrator is infrastructure code, NOT an agent. It manages agent SDK instances, routes tasks, forwards tool calls, and reports heartbeats. |
| **Root container** | The container with `OPENHIVE_IS_ROOT=true`. Runs all orchestrator services plus root-only services: messaging channels, SQLite database, REST API, web portal, WebSocket hub server, and Docker socket management. |
| **Hub-and-spoke** | Network topology where all containers connect to root's WebSocket hub via a single persistent WebSocket connection. No direct container-to-container communication (ICC disabled on the Docker bridge network). Root routes all messages based on the org chart hierarchy. |
| **Hot-reload** | File watcher (chokidar) detects changes to config and skill files and reloads them without restarting the container. Uses a 500ms debounce (see [[Design Rules#con-04]]) to avoid race conditions with concurrent agent writes. |
| **Bind mount** | Docker volume mount mapping a host directory into a container. Workspace directories are bind-mounted at `/app/workspace` inside every container. Parent containers can see descendant workspaces under `teams/`. |
| **SKILL.md** | Skill definition file -- YAML frontmatter (`name`, `description`, `model`, `allowed_tools`) followed by a Markdown body containing skill instructions for the agent. Stored at `<workspace>/.claude/skills/<name>/SKILL.md`. |
| **PROACTIVE.md** | Agent proactive check definition -- plain Markdown (no frontmatter) describing periodic checks the agent should perform. Read by the orchestrator on a configurable interval and dispatched as a `proactive_check` task. |
| **MEMORY.md** | Agent's curated long-term memory file -- injected into the agent's system prompt at task start. Located at `<workspace>/memory/<agent-aid>/MEMORY.md`. Written via the `save_memory` built-in tool. |
| **Workspace** | Per-team directory containing all team files. On host: `.run/workspace/teams/<slug>/`. Inside container: `/app/workspace` (fixed path). Workspaces are recursively nested -- a parent workspace physically contains its children's workspaces under a `teams/` subdirectory. |
| **Agent executor** | SDK instance wrapper per agent -- manages the lifecycle of a single `query()` call with appropriate environment variables, working directory, and settings. One executor per agent in each container. |
| **MCPBridge** | Forwards tool calls from the in-process MCP server (`openhive-tools`) over WebSocket to root's backend handler (`SDKToolHandler`), which performs the actual work. Correlates responses by `call_id` and enforces per-tool timeouts. |
| **Correlation ID** | Tracks escalation chains across teams. The same correlation ID is used for the entire escalation-resolution chain so all hops can be traced. Format: `esc-xxx-xxx`. Logged to SQLite and stdout at each hop through root's WebSocket hub. |

---

> **Convention:** When using a term for the first time on any wiki page, link to this glossary: `[[Glossary#term-name]]`
