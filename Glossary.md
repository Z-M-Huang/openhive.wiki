# Glossary

Canonical definitions for domain-specific terms used throughout the OpenHive wiki. When a term has a specific technical meaning in the OpenHive context, it is defined here.

| Term | Definition |
|------|-----------|
| **Agent** | A single Claude Agent SDK instance running inside a container. Each agent has its own AID, skills, memory, and model tier. |
| **Agent-as-Feature** | Pattern where features are built from Teams + Agents + Skills + Triggers instead of coded services. See [[Agent-as-Feature]]. |
| **AID** | Agent Identifier -- globally unique ID. Format: `aid-name-hexchars` (e.g. `aid-weatherbot-abc12345`). Primary key for agent lookup, message routing, and authorization. |
| **Bind Mount** | Docker volume mount mapping a host directory into a container. Workspace directories are bind-mounted at `/app/workspace` inside every container. |
| **ChannelAdapter** | Interface for bridging external messaging platforms into the internal message routing system. Built-in adapters exist for Discord, Slack, email, and CLI. Future plugin-based adapters may extend this set (D28). |
| **Common Override** | A team-scoped skill file placed in `.claude/skills/` that shadows a same-named common skill from `/app/common/skills/`. Full file replacement, not merge. See [[Skill-Standards]]. |
| **Control Plane** | The root process that orchestrates, validates, and audits all system operations. See [[Control-Plane]]. |
| **Correlation ID** | Tracks escalation chains across teams. Format: `esc-xxx-xxx`. The same ID is used for the entire escalation-resolution chain so all hops can be traced. |
| **Declarative Integration Config** | YAML configuration that defines how to connect to an external service, validated and executed by infrastructure. See [[Self-Developing-Integrations]]. |
| **Escalation** | Routing a task upward through the org chart when an agent cannot complete it. Tracked by correlation ID. |
| **Hot-Reload** | File watcher detects changes to config and skill files and reloads them without restarting the container. Uses a 500ms debounce to avoid race conditions. |
| **Hub-and-Spoke** | Network topology where all containers connect to root's WebSocket hub via a single persistent connection. No direct container-to-container communication. |
| **Infrastructure Layer** | Code that provides I/O, containers, storage, and security (~4,000-5,000 lines TS). Distinct from the [[Skill-Standards|Skill Layer]]. |
| **Invariant** | A rule enforced by code that cannot be violated (e.g., single-writer SQLite, container isolation). See [[Design-Rules]]. |
| **JID** | Chat/channel conversation identifier, prefixed by channel type (e.g. `discord:123456`). |
| **KeyManager** | Infrastructure component that manages the credential vault. Encrypts secrets with AES-256-GCM. Resolves `_env` suffix references in integration and plugin configs. |
| **Lead** | The agent designated as a team's leader. Receives tasks routed to the team and delegates to members. |
| **Main Assistant** | The primary agent running in the root container. Handles user-facing conversation, top-level routing, team creation, and plugin authorship. The only agent authorized to create plugins. |
| **MCP** | Model Context Protocol -- standard for tool servers. OpenHive exposes ~22 built-in tools via an in-process MCP server (`openhive-tools`). |
| **MCP Tool** | A Model Context Protocol tool exposed to agents for I/O operations (~22 tools in v2). See [[MCP-Tools]]. |
| **MCPBridge** | Forwards tool calls from the in-process MCP server over WebSocket to root's backend handler. Correlates responses by `call_id`. |
| **Member** | An agent within a team that is not the lead. Receives tasks from the lead and reports results back. |
| **MEMORY.md** | Agent's curated long-term memory file, injected into the system prompt at task start. Written via the `save_memory` tool. |
| **MessageRouter** | Infrastructure component in root that routes inbound channel messages to the correct team orchestrator via WebSocket. Implements two-tier routing (config-defined + LLM fallback). |
| **MetricsEmitter** | Future plugin interface for exporting runtime metrics to external monitoring systems (Prometheus, Datadog, etc.). See [[Plugin-System]]. |
| **Orchestrator** | Unified process running in every container. Manages agent SDK instances, routes tasks, forwards tool calls, and reports heartbeats. Infrastructure code, not an agent. |
| **Policy** | A behavioral guideline encoded in a SKILL.md file, interpreted by the LLM at runtime. |
| **PROACTIVE.md** | Agent proactive check definition dispatched on a configurable interval as a `proactive_check` task. |
| **Root Container** | The container with `OPENHIVE_IS_ROOT=true`. Runs messaging channels, SQLite database, REST API, web portal, WebSocket hub, and Docker socket management. |
| **SDK** | Claude Agent SDK (`@anthropic-ai/claude-agent-sdk`). Each agent is a standalone SDK instance with its own `query()` invocation, config, model, and session. |
| **Self-Developing Integration** | An integration where the LLM generates the declarative config, and code validates/sandboxes/executes it. See [[Self-Developing-Integrations]]. |
| **Skill Layer** | The 20-30 SKILL.md files that guide LLM decision-making. The primary abstraction in v2. See [[Skill-Standards]]. |
| **SKILL.md** | Skill definition file -- YAML frontmatter (`name`, `description`, `model`, `allowed-tools`) plus a Markdown body with skill instructions. |
| **Staged Lifecycle** | The propose, validate, smoke test, approve, activate pipeline for integrations. See [[Self-Developing-Integrations]]. |
| **Task** | A unit of work assigned to an agent. Has a status lifecycle: `pending` to `active` to `completed` or `failed`. |
| **Team** | A group of agents with a lead and zero or more members. Each team runs in its own Docker container with an isolated workspace. |
| **TID** | Team Identifier -- unique ID. Format: `tid-name-hexchars` (e.g. `tid-backend-a1b2c3d4`). |
| **TriggerScheduler** | Infrastructure component that manages timer-based triggers (cron), webhook endpoints, channel event subscriptions, and task completion listeners. Fires trigger events into the task dispatch flow. |
| **TriggerSource** | Future plugin interface for event-driven agent activation from external sources (Redis pub/sub, S3 bucket watch, etc.). See [[Plugin-System]]. |
| **Two-Tier Routing** | Routing strategy where code handles known routes (config-defined) and LLM handles novel/ambiguous requests. See [[Architecture]]. |
| **Extension Surface** | A point where the system can be extended at runtime without code changes. Five surfaces exist: skills, integrations, log sink plugins, agent-as-feature, and common overrides. See [[Extensibility]]. |
| **Log Sink Plugin** | A JS module + YAML config pair in `workspace/plugins/sinks/` that routes log entries to an external backend (Loggly, Elasticsearch, etc.). Hot-reloaded at runtime. See [[Plugin-System]]. |
| **Plugin** | A runtime-loaded JS module that extends infrastructure capabilities. Currently only log sinks; designed to generalize to channel adapters, trigger sources, etc. See [[Plugin-System]]. |
| **PluginManager** | Infrastructure component that watches `workspace/plugins/` for file changes (500ms debounce), loads/unloads plugins via dynamic `import()`, and validates shape compliance. |
| **PROPOSAL.md** | Structured document created by an agent during the Propose stage of self-evolution. Contains problem description, options, recommendation, risk assessment, and rollback plan. See [[Self-Evolution]]. |
| **Self-Evolution** | The process by which agents detect issues, propose fixes, consult users, apply changes, and learn from outcomes. Seven stages: Detect, Analyze, Propose, Consult, Apply, Monitor, Learn. See [[Self-Evolution]]. |
| **Self-Extending** | A self-evolution mode where agents add entirely new capabilities (new teams, integrations, skills) to handle requests that fall outside current scope. See [[Self-Evolution]]. |
| **Self-Healing** | A self-evolution pattern focused on fixing broken things (error recovery, integration repair, config correction). |
| **Self-Optimizing** | A self-evolution pattern focused on improving working things (encapsulating repeated patterns, tuning configurations). |
| **User** | A human interacting with the system through a messaging channel (Discord, WhatsApp, etc.). |
| **Workspace** | Per-team directory containing all team files. On host: `.run/workspace/teams/<slug>/`. Inside container: `/app/workspace`. Workspaces nest recursively. |

---

> **Convention:** When using a term for the first time on any wiki page, link to this glossary: `[[Glossary#term-name]]`
