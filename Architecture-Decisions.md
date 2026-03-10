# OpenHive - Architecture Decisions Log

**Note:** This project was originally designed with a Go backend. It has since been migrated to TypeScript/Bun. Decisions marked **[SUPERSEDED]** are no longer applicable but kept for historical context.

Decisions made during planning conversations with the user.

## Decision 1: User Interaction via Messaging (not Web UI)
**Date:** 2026-02-28
**Decision:** Primary user interaction is through messaging channels, not the web portal.
**Context:** Inspired by NanoClaw where users create agents by talking to them.
**Implication:** Web portal is for monitoring + config editing only. No AI in the frontend.

## Decision 2: Single User System
**Date:** 2026-02-28
**Decision:** Single-user personal tool. No multi-user auth system.
**Context:** Like NanoClaw - personal assistant. Master key only for API key encryption.
**Implication:** No user registration, login, or RBAC needed.

## Decision 3: Docker Sibling Containers (No DinD)
**Date:** 2026-02-28
**Decision:** Team containers are siblings managed by host Docker daemon via socket mount. Only the root container has Docker socket access — it spawns and manages all child containers.
**Context:** True Docker-in-Docker requires `--privileged` which defeats isolation.
**Implication:** Root container mounts Docker socket via dockerode. Each team gets its own container. No nested daemons. Child containers have no Docker socket — all container creation requests are forwarded via WebSocket to root.

## Decision 4: [SUPERSEDED] Main Assistant in Container (not backend process)
**Date:** 2026-02-28
**Decision:** ~~Main assistant runs in a Docker container with Node.js + Claude Agent SDK.~~
**Superseded:** Backend is now TypeScript/Bun. The main assistant's agent-runner runs as a child process within the master container (same runtime), not in a separate container. All AI execution still uses the Claude Agent SDK.
**Auth support:** Both `CLAUDE_CODE_OAUTH_TOKEN` and `API_KEY + BASE_URL + MODEL`.

## Decision 5: Config Files (not Database) for Organization Structure
**Date:** 2026-02-28
**Decision:** YAML config files for org structure, agents, providers, skills. Database for runtime data only.
**Context:** User preference. Config files are portable, version-controllable, easy to backup.
**Implication:**
- `data/openhive.yaml` = master config (system + assistant + channels)
- `data/providers.yaml` = global AI provider presets
- `<workspace>/team.yaml` = per-team config, stored in the team's own workspace (e.g., `.run/workspace/teams/backend-team/team.yaml`)
- Drizzle ORM/SQLite = tasks, messages, logs, sessions only

## Decision 6: SQLite Only (No PostgreSQL for Now)
**Date:** 2026-02-28
**Decision:** Drizzle ORM with SQLite (WAL mode) for v1. PostgreSQL deferred to future.
**Context:** Personal tool, keep it simple. Drizzle ORM makes driver swap easy later.
**Implication:** No PostgreSQL code or config. Just SQLite.

## Decision 7: [SUPERSEDED] ~~Centralized Workspace Directory~~ → SUPERSEDED by Decision 38 (Nested Workspaces)
**Date:** 2026-02-28
**Decision:** ~~All team workspaces under a single host directory.~~
**Superseded:** Nested workspaces mirror team hierarchy. See Decision 38.

## Decision 8: Recursive Team Config Schema
**Date:** 2026-02-28
**Decision:** Every team config follows the same schema. Teams can have child teams.
**Context:** "All team should have its own configuration, which follows the same schema we define."
**Implication:** `team.yaml` schema is identical at every level. Enables unlimited nesting.

## Decision 9: Assistant Creates Teams Dynamically
**Date:** 2026-02-28
**Decision:** No teams exist at startup. Assistant creates them when user asks.
**Context:** "From the beginning, there is no team created, just user and the assistant."
**Implication:** Assistant needs built-in tools (exposed via in-process MCP server) to create teams, add agents, etc. This extends recursively: any team lead (not just the main assistant) can create child teams via the same built-in tools. Tool calls are forwarded over WebSocket to root, which handles all container provisioning.

## Decision 10: Verbose DB-Backed Logging with Auto-Archive
**Date:** 2026-02-28
**Decision:** ALL actions logged to database with ALL parameters. Auto-archive on size threshold.
**Context:** "All actions should be logged verbosely, include all the parameters used. EVERYTHING."
**Implication:**
- LogEntry model in Drizzle ORM with component, action, params (JSON)
- Background archiver: export oldest logs to .json.gz when DB exceeds max_size_mb
- Keep N archive copies (configurable)
- Web portal views current + archived logs

## Decision 11: URL-Based Skill Loading
**Date:** 2026-02-28
**Decision:** Users can provide URLs to skill definitions. Assistant fetches and adds to team config.
**Context:** "User can send a skill link from skills.sh or any website that has the skill definition."
**Implication:** Need skill definition parser (YAML, JSON, SKILL.md formats). Need HTTP fetcher in SDK tools.

## Decision 12: [SUPERSEDED] ~~Go Backend + Node.js Containers (Polyglot)~~
**Date:** 2026-02-28
**Decision:** ~~Go for the control plane. Node.js inside containers for AI execution.~~
**Superseded:** Backend is now pure TypeScript/Bun. No Go process. The entire stack is TypeScript: backend (Bun), agent-runner (Node.js), and web portal (React/Vite).

## Decision 13: Frontend is Config + Monitoring Only
**Date:** 2026-02-28
**Decision:** React web portal for viewing logs, tasks, org chart, and editing configs. No AI.
**Context:** "The frontend should only be used for configuration purposes. It should not have any AI."
**Implication:** No chat interface in web portal. No conversational agent creation via web.

## Decision 14: [SUPERSEDED] ~~NanoClaw IPC Protocol~~ → SUPERSEDED by Decision 24 (WebSocket)
**Date:** 2026-02-28
**Decision:** ~~Replicate NanoClaw's proven IPC pattern in Go.~~
**Superseded:** WebSocket replaces stdin/stdout markers and file-based IPC entirely. See Decision 24.

## Decision 15: Three Core Definitions Only (User, Agent, Team)
**Date:** 2026-02-28
**Decision:** The entire system reduces to three definitions: User, Agent, Team.
**Context:** User wanted a clean, simple conceptual model. No special "assistant" type — the main assistant is just an agent. Team leads are just agents. Everyone is an agent.
**Implication:**
- User = the person using the app, team lead of root level
- Agent = a Claude Agent SDK instance (standalone process) with AID, role, skills
- Team = a group of agents with a designated team lead (also an agent)
- No separate "main assistant" type — it's an agent with management capabilities

## Decision 16: Agent IDs (AIDs) for Unique Identification
**Date:** 2026-02-28
**Decision:** Every agent gets a globally unique Agent ID (AID).
**Context:** With shared agents (member of one team, leader of another), routing must be unambiguous.
**Implication:** AID is the primary key for agent lookup, message routing, and authorization.

## Decision 17: [SUPERSEDED] Two-Layer Orchestration (Backend + Container)
**Date:** 2026-02-28
**Decision:** **SUPERSEDED by Decision 53.** Recursive orchestration pattern: Backend Orchestrator (inter-container) + Container Orchestrator (intra-container).
**Note:** Replaced by unified orchestrator. Same code runs in every container. Root's orchestrator additionally manages DB, channels, web portal.
**Context:** Agents in different containers need to communicate. Direct container-to-container would be fragile and hard to enforce hierarchy.
**Implication:**
- Backend Orchestrator (TypeScript/Bun): routes ALL inter-container messages via WebSocket, enforces hierarchy, tracks global task state
- Container Orchestrator (Node.js agent-runner): WebSocket client, manages multiple SDK instances, routes messages locally
- Container Orchestrator is infrastructure code, NOT an agent
- Same structural pattern at both levels

## Decision 18: Multiple Agent SDK Instances Per Container
**Date:** 2026-02-28
**Decision:** Each agent is a separate Claude Agent SDK instance (standalone process). Multiple instances per container.
**Context:** "We do not want to use Claude Code's team feature... there will be multiple Claude Agent SDK instances running inside the container." Each agent must be independently trackable and manageable.
**Implication:**
- Container orchestrator (Node.js) manages agent lifecycle
- Each agent = separate `query()` invocation with its own config, model, session
- Not sub-agents within a single SDK session
- Container orchestrator spawns/stops SDK instances on demand

## Decision 19: No Direct Container-to-Container Communication
**Date:** 2026-02-28
**Decision:** All inter-container messages go through root's WS hub. No direct communication.
**Context:** "I think all containers talk with each other using [the] orchestrator would be the best because we could also enforce the hierarchy communication scope."
**Implication:** Root's WS hub is the single point of routing and authorization. It reads the org chart to determine which agents can communicate with which.

## Decision 20: Extensible Channel Interface (No Limits)
**Date:** 2026-02-28
**Decision:** Channels are fully extensible via interface. Any messaging platform: Discord, WhatsApp, email, social media, SMS, Slack, Telegram, etc.
**Context:** "User can basically interact via any channel they want... do not set a limit on this."
**Implication:** `ChannelAdapter` interface with `Connect()`, `SendMessage()`, etc. Implement the interface → it works.

## Decision 21: Team-Specific Skills (No Sharing)
**Date:** 2026-02-28
**Decision:** Skills are team-specific, stored in each team's `skills/` folder. No cross-team sharing.
**Context:** "Skills should be team specific... I don't really want to share at the moment, because that would be so messy."
**Implication:** Each team directory has a `skills/` folder. Agents reference skill names from their team's folder.

> **Clarification (Decision 75):** Teams can now install skills from external registries (ClawHub, skills.sh, custom URLs) via the `install_skill` tool or direct URL. Each installation creates a team-local copy — skills are never shared live references between teams. The "no sharing" principle still applies to runtime: each team's skill files are independent.

## Decision 22: Anthropic-Protocol Only Providers
**Date:** 2026-02-28
**Decision:** Only Anthropic-protocol compatible APIs. No OpenAI-compatible API support.
**Context:** Claude Agent SDK natively supports Anthropic API. No need for translation layers.
**Implication:** Provider config: `type: "anthropic_direct"` or `type: "oauth"`. Model selection via env vars. Any Anthropic-compatible proxy works.

## Decision 23: Shared Agent Model (Agent Leads External Team)
**Date:** 2026-02-28
**Decision:** An agent can be a member of one team (runs in that container) and simultaneously lead another team (communicates via backend orchestrator).
**Context:** "A leader agent can be a team member from another team, so it's like a shared structure for all agents."
**Implication:**
- Agent's "home" = the team container where it runs as a member
- Agent can lead another team by dispatching through backend orchestrator → other team's container
- Team scope = its lead agent's role definition (no separate team role_definition)

## Decision 24: WebSocket Communication Protocol (replaces Decision 14)
**Date:** 2026-03-01
**Decision:** All backend ↔ container communication uses WebSocket — one persistent bidirectional connection per container. Replaces stdin/stdout markers and file-based IPC entirely.
**Context:** Investigated 6 options (File IPC, Redis Streams, HTTP bidirectional, WebSocket, gRPC, NATS). WebSocket won because: single mechanism replacing three (stdin, stdout, file IPC), no stdout parsing fragility, native heartbeat support, <1ms latency, no new infrastructure.
**Implication:**
- `ws` library on both backend (TypeScript/Bun) and container (Node.js) sides
- Container opens WS to `ws://openhive:8080/ws/container?team=<id>` on startup
- JSON messages with `type` field: `container_init`, `task_dispatch`, `shutdown`, `ready`, `heartbeat`, `task_result`, `escalation`, `tool_call`, `tool_result`
- No more `/workspace/ipc/` directory, no stdout markers, no file polling

## Decision 25: Fixed Team Lead Placement (Always in Parent Container)
**Date:** 2026-03-01
**Decision:** Team lead ALWAYS runs in the parent container. This is fixed, not flexible.
**Context:** User clarified: "Team A's manager (lead) should be in main assistant container." The lead needs to be in the same container as its supervisor for efficient intra-container communication.
**Implication:**
- Root container holds: main assistant + all top-level team leads
- Team A Container holds: Team A members (+ any sub-team leads who are also Team A members)
- Communication: lead dispatches to members via WS to root, root routes to child container
- Lead receives results via the same reverse path

## Decision 26: Built-in Tools via In-Process MCP Server
**Date:** 2026-03-01
**Decision:** Internal management tools (create_team, dispatch_task, etc.) are exposed to agents via an in-process MCP server created by the Claude Agent SDK's `createSdkMcpServer()`. This is distinct from 3rd-party MCP servers which run as separate processes.
**Context:** The Claude Agent SDK's only mechanism for registering custom tools is MCP. The in-process MCP server runs in the same Node.js process as the agent — no separate process, no subprocess overhead. Tool calls are forwarded via an MCPBridge over the existing WebSocket connection to root's backend handlers.
**Implication:**
- Each container creates an in-process MCP server (`openhive-tools`) with all 28 built-in tool schemas
- Tool call flow: Agent SDK → in-process MCP server → MCPBridge → WebSocket → root's SDKToolHandler → result flows back
- Main assistant: all 28 tools (admin, team, task, status, skill management, memory)
- Team leads: team-scoped tools (dispatch_subtask, get_member_status, escalate, consolidate_results)
- Regular members: no built-in tools (only their configured 3rd-party MCP servers)
- 28 built-in SKILL.md files in `main-assistant/.claude/skills/` provide documentation/usage instructions for each tool

## Decision 27: Heartbeat System (30-Second Status Reports)
**Date:** 2026-03-01
**Decision:** Containers send heartbeat every 30 seconds with full agent status. Per-agent timeout (default 30 minutes). Max turns = 200 as safety cap.
**Context:** User wanted visibility into agent activity and timeout protection. "Heartbeat should show SDK response/current status INCLUDING idle."
**Implication:**
- Agent status values: `idle`, `busy` (with task_id + detail + elapsed_seconds), `error`, `starting`
- `detail` field shows current SDK activity (tool use, text generation, etc.)
- 3 missed heartbeats (90s) → container marked unhealthy
- Agent busy past timeout → killed, task marked failed, escalated
- Real-time visibility in web portal from heartbeat data

## Decision 28: Bi-directional Deletion (Team ↔ Lead)
**Date:** 2026-03-01
**Decision:** Delete team → deletes its lead agent. Delete lead agent → deletes its team. With cascade warnings and reassignment feature.
**Context:** User confirmed deletion should be bi-directional: "bi-directional is correct."
**Implication:**
- Team can't exist without a lead; lead's existence is owned by the team
- Cascade warning: if team members lead sub-teams, deleting cascades to those sub-teams
- Reassignment feature: team lead can be reassigned before deletion to prevent cascade
- User MUST be warned before cascade deletions

## Decision 29: [SUPERSEDED] Agent Definition Files (Not Inline YAML)
**Date:** 2026-03-01
**Decision:** ~~Agent role definitions and system prompts are stored in separate `.role.md` and `.prompt.md` files, not inline in team.yaml.~~
**Superseded:** Replaced by single `.claude/agents/<name>.md` file with YAML frontmatter. See Architecture.md and CLAUDE.md for current format.
**Context:** "Agent definitions should be in separate files with meaningful names containing the agent name. Role definition and system prompt can be thousands of lines."
**Implication:**
- Agent definitions live in the team's workspace: `.run/workspace/teams/<path>/.claude/agents/<name>.md`
- Each file has YAML frontmatter (`name`, `description`, optional `model`, `tools`) followed by free-form content
- Files available inside the container at `/app/workspace/.claude/agents/`

## Decision 30: No Team-Level Role Definition
**Date:** 2026-03-01
**Decision:** Teams do not have their own `role_definition` or `scope`. Team scope is determined by its lead agent's role.
**Context:** User said team-level role definition is redundant since the lead agent's role already defines what the team handles.
**Implication:** Removed `role_definition` and `scope` from `team.yaml`. Team's scope = lead agent's `role_file` content.

## Decision 31: Model Tier System (haiku/sonnet/opus)
**Date:** 2026-03-01
**Decision:** Skills specify a model tier (haiku, sonnet, opus). Providers map tiers to actual model names via environment variables.
**Context:** User wants cost optimization (lighter models for simple tasks) and flexibility (non-Anthropic models via compatible proxies).
**Implication:**
- Skills: `model_tier: "haiku"` / `"sonnet"` / `"opus"`
- Provider: `models: { haiku: "...", sonnet: "...", opus: "..." }`
- Env vars: `ANTHROPIC_DEFAULT_HAIKU_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL`
- Agent's `model_tier` determines default; skill can override for specific tasks

## Decision 32: bun Package Manager (Not npm)
**Date:** 2026-03-01
**Decision:** Use bun instead of npm for the Node.js agent runner.
**Context:** User preference for bun over npm.
**Implication:** `bun install`, `bun run`, `bun.lockb` instead of npm equivalents.

## Decision 33: No CI/CD Pipeline (For Now)
**Date:** 2026-03-01
**Decision:** No CI/CD pipeline. Build and test locally for now.
**Context:** User said "No CI/CD for now."
**Implication:** No GitHub Actions config. May add later.

## Decision 34: [SUPERSEDED] Team IDs (TIDs) vs Names
**Date:** 2026-03-01
**Decision:** ~~Teams have system-generated unique TIDs (`tid-xxx-xxx` format) for internal references. Team names are user-facing strings.~~
**Superseded:** Replaced by slug-based naming (Decision 48). No `name` field in team.yaml. Display name auto-derived from slug.
**Context:** User confirmed: "Yes, we have AID (agent id as unique), we should also have TID (Team ID as unique)."
**Implication:** `team.yaml` has both `tid` and `name` fields. Wire protocol uses `tid`. Config files use names for readability. Backend resolves name->TID at config load time. Name-to-TID mapping in org chart cache.

## Decision 35: Per-Team Environment Variables
**Date:** 2026-03-01
**Decision:** Each team can define custom environment variables in team.yaml, passed to its container.
**Context:** Teams may need project-specific env vars (paths, versions, feature flags).
**Implication:** `env_vars` section in team.yaml. Passed in `container_init` WebSocket message. Set in container environment (not per-agent, per-container).

## Decision 36: Verbose Messages by Default
**Date:** 2026-03-01
**Decision:** All WebSocket messages carry full verbose detail by default. Summary fields added later where needed for UI.
**Context:** User wants maximum information for debugging: "verbose is the key now."
**Implication:**
- `detail` field in heartbeats, task_result, escalation, tool_call — all verbose by default
- Backend stores full detail in DB
- Web portal tree view can show brief status; clicking shows full detail
- No brief-only messages in the protocol

## Decision 37: 3rd-Party MCP Server Support
**Date:** 2026-03-01
**Decision:** Teams can configure 3rd-party MCP servers (GitHub, databases, etc.) in team.yaml. MCP servers are started as child processes inside the container.
**Context:** Agents may need external capabilities beyond our built-in tools. Claude Agent SDK supports MCP server connections.
**Implication:**
- `mcp_servers` section in team.yaml: name, command, args, env
- Container orchestrator starts MCP server processes on init, connects to agent SDK instances
- All containers (single image) have Node.js + Python pre-installed for MCP server support
- MCP servers are per-team (all agents in the team can use them)
- Agents run with `permissionMode: 'bypassPermissions'` (isolated container)
- MCP server status reported in heartbeats

## Decision 38: Nested Workspaces (Mirror Team Hierarchy)
**Date:** 2026-03-01
**Decision:** Workspaces are **physically** nested on disk to mirror the team hierarchy. The directory tree recursively contains child teams. Parent teams can see child team workspaces. Cross-team file transfer uses copy-on-dispatch.
**Context:** User's newsletter example: News Team creates files, assistant needs to pass them to Email Team. Nested workspaces let parents see children, but siblings can't see each other.
**Implication:**
- Recursive nesting: `.run/workspace/teams/teamA/teams/teamA1/` (physical directories, not flat)
- Team config (`team.yaml`) lives in the team's own workspace directory (NOT in `data/teams/`)
- `data/` contains ONLY `openhive.yaml` and `providers.yaml`
- Parent container mounts subtree -> sees all child workspaces
- Cross-team file transfer: backend copies files from source team to target team's task folder (logged)
- Each task gets its own folder: `work/tasks/<task-id>/` (no collisions)
- Deletion cascade is physical: `rm -rf` on a parent workspace removes all child workspaces
- Inside every container, the workspace is always mounted at `/app/workspace` (fixed path)
- Container user is `node` with sudo NOPASSWD

## Decision 39: [SUPERSEDED] Master Container (Backend + Main Assistant Combined)
**Date:** 2026-03-01
**Decision:** **SUPERSEDED by Decision 51.** TypeScript/Bun backend and main assistant agent-runner run in the same container. Backend is PID 1 and spawns the agent-runner as a child process.
**Note:** Replaced by single image with root flag. No PID 1 / child process distinction. All containers run same `openhive` image.
**Context:** User wants two images only: one master (everything) and one team base. Simplifies deployment to a single master container + on-demand team containers.
**Implication:**
- Master image extends team image (adds compiled backend JS with embedded React SPA)
- Backend process (PID 1) spawns Node.js agent-runner as child process
- Agent-runner connects to backend via `ws://localhost:8080/ws/container?team=main`
- Same WebSocket protocol as remote team containers — no special case
- `docker compose up` starts one container; teams spawn on demand

## Decision 40: [SUPERSEDED] Two Docker Images (Team Base + Master)
**Date:** 2026-03-01
**Decision:** **SUPERSEDED by Decision 51.** Two images: `openhive-team` (base for all containers) and `openhive` (master, extends team).
**Note:** Replaced by single `openhive` image. `OPENHIVE_IS_ROOT=true` enables channels, DB, REST API, web portal.
**Context:** User wants both images MCP-capable and minimal.
**Implication:**
- Team image: `node:22-bookworm-slim` + Python 3 + compiled JS + production node_modules
- Master image: team image + compiled backend JS with embedded React SPA
- Alpine rejected (musl libc compatibility issues with Python/Node native packages)
- Both images have `npx` + `uvx` for running 3rd-party MCP servers

## Decision 41: Compiled Code Only in Containers
**Date:** 2026-03-01
**Decision:** Containers contain only compiled code — no TypeScript source, no devDependencies.
**Context:** User said "containers should only contain compiled code, not any source code."
**Implication:**
- Multi-stage Docker builds
- TypeScript compiled via tsc → only `.js` files + production `node_modules/` in image
- React SPA built → served as static files by the backend (Fastify)
- No `src/`, `tsconfig.json`, `package.json` (dev), source maps in final images

## Decision 42: Task-Scoped Workspace Folders
**Date:** 2026-03-01
**Decision:** Each task gets its own folder under `work/tasks/<task-id>/` in the team workspace.
**Context:** User wanted collision-free file management: "each task should have its own taskID, which could be tracked in the backend, so the folder it creates are always unique and no collisions."
**Implication:**
- Agents work in `/app/workspace/work/tasks/<task-id>/`
- Task result includes `files_created` and `files_modified` relative to task folder
- Backend can track which files belong to which task
- Cross-team file copy is task-to-task (source task folder → target task folder)

## Decision 43: Team Lead External to Team's Agents List
**Date:** 2026-03-01
**Decision:** The team lead is a MEMBER of the parent team, not listed in the child team's agents. The child team's `leader_aid` references an agent AID from the parent team.
**Context:** User clarified: "Agent X is one of the agents, and Agent X manages a team. So Agent X is in the same container with assistant because assistant will need to dispatch works internally inside the container." The lead is a native member of the parent team who ALSO leads the child team.
**Implication:**
- `team.yaml` has `leader_aid` field (references AID in parent team's config)
- `team.yaml` agents list contains ONLY members (lead is never listed)
- `container_init` sends only the team's members to the container (lead runs elsewhere)
- Lead's agent definition files live in the parent team's workspace `.claude/agents/` directory
- Top-level team leads are listed in `openhive.yaml` → `agents` section

## Decision 44: Per-Agent Provider Config in container_init (Flattened)
**Date:** 2026-03-01
**Decision:** Each agent in `container_init` gets its own resolved `provider_config` with credentials already flattened. No provider preset name references in the wire protocol.
**Context:** User chose option B (flattened per-agent) over option A (provider map + per-agent ref). Simplifies container orchestrator — no need to resolve provider references.
**Implication:**
- Backend resolves provider preset name → full config (type, credentials, models) per agent
- `container_init` message includes full `provider_config` per agent
- Container orchestrator uses the config directly — no lookup needed
- Config files still use provider preset names for DRY

## Decision 45: Global Provider Presets (data/providers.yaml)
**Date:** 2026-03-01
**Decision:** AI provider presets are global (not per-team), stored in `data/providers.yaml`, configurable from the React web portal.
**Context:** User said "providers.yaml may be better, we always should have the default as Claude Code subscription CLAUDE_CODE_OAUTH_TOKEN." Inspired by dev-buddy's preset model.
**Implication:**
- `data/providers.yaml` with named presets (e.g., "default", "anthropic-api")
- Default preset: `type: "oauth"`, `oauth_token_env: "CLAUDE_CODE_OAUTH_TOKEN"`
- Agents reference presets by name in their config
- Startup validation: clear console error if no provider has valid credentials
- React web portal can add/edit/remove provider presets

## Decision 46: Inter-Agent Messaging (Queued, Future)
**Date:** 2026-03-01
**Decision:** Agents can communicate with their supervisor agent. Messages are queued if the target agent is busy, delivered when idle.
**Context:** User said: "I would like to see some kind of interactions between them to happen to tackle difficult problems." Chose queued delivery over interrupt/callback.
**Implication:**
- Design noted for future implementation
- Backend orchestrator handles queuing and delivery
- WebSocket message type: `agent_message` (future)
- Only supervisor ↔ subordinate communication (no peer-to-peer)

## Decision 47: Container Authentication (One-Time Token)
**Date:** 2026-03-01
**Decision:** WebSocket connections are authenticated by team ID + a one-time token generated by the backend and passed as an environment variable to the container.
**Context:** Team ID alone is insufficient for authentication — any process on the Docker network could connect. One-time token adds a layer of security.
**Note:** Refined by Decision 56 — token is now passed as a query parameter on the HTTP upgrade request (`?token=<token>`), not in the first WS message. Validation happens at the HTTP upgrade handshake level.
**Implication:**
- Backend generates unique token per container spawn, passes as env var
- Container includes team ID and token in WS upgrade query params (`?team=<tid>&token=<token>`)
- Backend validates token + team ID during HTTP upgrade handshake
- Token is single-use (consumed on successful connection)

## Decision 48: Team Naming Model (Slug + Auto-Derived Display Name)
**Date:** 2026-03-01
**Decision:** Teams are identified by a slug (directory name). Display names are auto-derived from the slug (replace hyphens with spaces, title case). No separate `name` field in team.yaml.
**Context:** User said the display name "can be auto derived from the slug field." The slug is already the directory name and the canonical identifier in config files.
**Implication:**
- Slug is the directory name under the parent's `teams/` folder (e.g., `.run/workspace/teams/backend-team/`)
- Display name auto-derived: `backend-team` → `Backend Team`
- Config references use slugs: `parent: "engineering"`, `leads_team: "backend-team"`, `children: ["api-team"]`
- Wire protocol uses TID (not slug, not display name)
- No `name` field in team.yaml — eliminated redundancy

## Decision 49: create_team Tool Contract (Two-Step: Agent First, Then Team)
**Date:** 2026-03-01
**Decision:** Creating a team is a two-step process: `create_agent` first (creates the lead in the parent team), then `create_team` (creates the team referencing the agent's AID).
**Context:** User chose Option B (separate calls) over Option A (single combined call): "Option B. Because the agent would be the most critical part in the team."
**Implication:**
- `create_agent` adds the lead to the parent team's config, creates definition files, returns AID
- `create_team` creates the team workspace directory under the parent team and writes `team.yaml`, references the lead agent's AID
- Backend updates the agent's `leads_team` field when the team is created
- Clean separation: agent identity is established before team structure

## Decision 50: OAuth Runtime Mapping (CLAUDE_CODE_OAUTH_TOKEN)
**Date:** 2026-03-01
**Decision:** For providers with `type: "oauth"`, the container orchestrator sets `CLAUDE_CODE_OAUTH_TOKEN` (not `ANTHROPIC_API_KEY`). The Claude Agent SDK recognizes this natively.
**Context:** User confirmed: "Yes" to setting CLAUDE_CODE_OAUTH_TOKEN for oauth providers at runtime.
**Implication:**
- `provider_config.type: "oauth"` → container orchestrator sets `CLAUDE_CODE_OAUTH_TOKEN` env var per SDK instance
- `provider_config.type: "anthropic_direct"` → container orchestrator sets `ANTHROPIC_API_KEY` + `ANTHROPIC_BASE_URL`
- Both types set model tier env vars (`ANTHROPIC_DEFAULT_HAIKU_MODEL`, etc.)
- One-time WS auth token is the ONLY secret passed as container env var (all others via container_init)

## Decision 51: Single Image with Root Flag
**Date:** 2026-03-07
**Decision:** One `openhive` image. `OPENHIVE_IS_ROOT=true` env var enables channels, DB, REST API, web portal. All containers run the same orchestrator code.
**Context:** Previously used two images (`openhive-team` base + `openhive` master). This added build complexity and maintenance overhead.
**Supersedes:** Decision 39 (Master Container), Decision 40 (Two Docker Images)
**Implication:**
- Single Docker image for all containers
- Root container: sets `OPENHIVE_IS_ROOT=true`, runs channels, DB (SQLite), REST API, web portal, WS hub server, Docker socket management
- Non-root containers: run the same code, root-only services are not started
- No separate team base image, no image inheritance

## Decision 52: Hub-and-Spoke WS (Simplified)
**Date:** 2026-03-07
**Decision:** Single WS connection per container to root. Root routes all messages based on org chart. Simple, debuggable, same topology as original design.
**Context:** Considered a hybrid model with separate event channel (hub) + command channel (tree). Rejected as too complex — added WS servers to every container, relay logic, and two connection types per container.
**Benefit:** Every message passes through root where it's logged. Escalation hops are traceable in DB + stdout.
**Implication:**
- Each non-root container opens one WebSocket connection to root
- Root's WS hub routes messages based on the org chart hierarchy
- No WS servers in non-root containers
- No relay logic, no parent-to-child WS chains

## Decision 53: Unified Orchestrator
**Date:** 2026-03-07
**Decision:** One orchestrator codebase runs in every container. Root's orchestrator additionally manages DB, channels, web portal. Non-root containers run the same code minus root-only services.
**Context:** Previously had two-layer orchestration (Backend Orchestrator for inter-container + Container Orchestrator for intra-container).
**Supersedes:** Decision 17 (Two-Layer Orchestration)
**Implication:**
- Same orchestrator code in every container
- Root additionally runs: channels, DB (SQLite), REST API, web portal, WS hub server, Docker socket management
- Non-root containers run: orchestrator, agent executors, WS client to root
- No separate "Backend Orchestrator" vs "Container Orchestrator" distinction

## Decision 54: Merged Codebase
**Date:** 2026-03-07
**Decision:** Single unified package. `agent-runner` modules (agent-executor, container-orchestrator, ws-client, sdk-tools) absorbed into `backend/src/`. Same entry point everywhere. Root flag determines startup behavior.
**Context:** Previously had separate `backend/` and `agent-runner/` packages with different entry points and dependencies.
**Implication:**
- One `backend/` package with all orchestrator, agent executor, and WS code
- No separate `agent-runner/` directory
- Same compiled code in every container
- `OPENHIVE_IS_ROOT=true` determines which services start at runtime

## Decision 55: Escalation Logging
**Date:** 2026-03-07
**Decision:** Every escalation hop is logged to SQLite + stdout with: source agent AID, destination agent AID, escalation level, and message summary. Enables debugging of multi-level decision chains.
**Context:** Escalation messages route through root's WS hub. This creates a natural logging point.
**Implication:**
- Root's WS hub logs every escalation message as it routes through
- Log entries include: source AID, destination AID, escalation level, message summary, timestamp
- Queryable in SQLite for post-mortem analysis
- Visible in stdout for real-time debugging
- Web portal can visualize escalation chains

## Decision 56: WS Authentication via Token-on-Upgrade
**Date:** 2026-03-07
**Decision:** WebSocket authentication uses a one-time token passed as a query parameter on the HTTP upgrade request: `ws://openhive:8080/ws/container?team=<tid>&token=<token>`. Root generates the token when spawning a container and passes it via environment variable. Root validates the token during the HTTP upgrade handshake — connection is rejected before any WS frames if the token is invalid. No separate auth message type needed.
**Context:** Local Docker network communication. Need simple, secure authentication without TLS overhead. Token-on-upgrade is the simplest approach that prevents unauthenticated messages.
**Implication:**
- Token generated per-container, single-use
- Passed to container via env var (never written to disk)
- Validated at HTTP upgrade level (before WebSocket connection is established)
- No auth message type in the WS protocol
- Local Docker network — TLS not required for initial implementation

## Decision 57: Container Path Contracts
**Date:** 2026-03-07
**Decision:** Every container (root and non-root) uses fixed internal paths: `/app/workspace` for the team workspace, `/app/data` for configuration data. The root container mounts host volumes to these paths. For child containers, root mounts the child's workspace directory to `/app/workspace` (e.g., host path `.run/workspace/teams/<child-slug>/` → container `/app/workspace`). Root's own workspace is `.run/workspace/` mounted at `/app/workspace`.
**Context:** Need consistent path contracts so the orchestrator code works identically in every container without path-awareness.
**Implication:**
- Root container: host `.run/workspace/` → `/app/workspace`, host `data/` → `/app/data`
- Child container of root: host `.run/workspace/teams/<slug>/` → `/app/workspace`
- Deeper nesting: parent's `/app/workspace/teams/<slug>/` → child's `/app/workspace`
- `/app/data` in non-root containers receives config via `container_init` WS message (not volume mount)
- All orchestrator code uses `/app/workspace` as the working directory — no path resolution logic needed

## Decision 58: Escalation Pauses Task and Correlates Responses
**Date:** 2026-03-07
**Decision:** When an agent escalates, its current task is paused (status: `escalated`). The escalation message carries a correlation ID. The answer flows back layer-by-layer through the same escalation chain — each team lead in the chain forwards the response down. If a team lead in the chain has additional questions, those can be sent back up as follow-up escalations using the same correlation ID. When the final answer reaches the originating agent, the task resumes.
**Context:** Need clear escalation semantics. Without pausing, the agent might continue work based on incorrect assumptions. Layer-by-layer response routing ensures each lead in the chain can add context or raise follow-up questions.
**Implication:**
- Task status transitions: `running` → `escalated` → `running` (on answer received)
- Escalation message includes: `correlationId`, `sourceAID`, `taskId`, `question`
- Response message includes: `correlationId`, `responderAID`, `answer`
- Root's WS hub routes responses back through the original escalation path
- Each hop logged to SQLite + stdout (source, destination, correlationId, direction)
- Follow-up questions use the same correlationId

## Decision 59: Hot-Reload for Config Changes
**Date:** 2026-03-07
**Decision:** The following changes are hot-applied without container restart: agent definition file changes (add/update/delete), skill definition file changes (add/update/delete), team.yaml config changes (members, settings), provider preset changes. Container restarts are required for: Docker image changes, environment variable changes, workspace path changes.
**Context:** During operation, users modify team configs conversationally. Requiring container restart for every change would disrupt running agents and lose session context.
**Implication:**
- Config file watchers detect changes and apply them to running orchestrator
- Agent add: new SDK instance started
- Agent update: existing SDK instance restarted with new config
- Agent delete: SDK instance stopped and removed
- Skill changes: applied on next skill invocation (no running state to update)
- Provider changes: propagated via WS to affected containers, agents restarted with new credentials
- Running tasks on modified agents: current task completes, then agent restarts with new config

## Decision 60: Task State Machine
**Date:** 2026-03-07
**Decision:** Tasks follow a formal state machine with these states and transitions:

States: `pending` → `assigned` → `running` → `completed` | `failed` | `cancelled`

Transitions:
- `pending` → `assigned`: orchestrator assigns agent
- `pending` → `cancelled`: parent cancels before assignment
- `assigned` → `running`: agent begins execution
- `assigned` → `cancelled`: parent cancels before execution
- `running` → `completed`: agent finishes successfully (result stored)
- `running` → `failed`: agent error or crash (error stored, retry policy applies)
- `running` → `cancelled`: parent cancels (cascades to subtasks)
- `failed` → `pending`: retry (if `retry_count < max_retries`)

**Context:** Need formal task lifecycle for implementation, debugging, and UI display.
**Implication:**
- Each transition logged to SQLite + stdout
- Subtask cancellation cascades: cancelling a parent cancels all pending/assigned/running subtasks
- `completed` and `cancelled` are terminal states
- `failed` can transition to `pending` (retry) or remain terminal when `retry_count >= max_retries`
- Task store tracks: id, parentId, teamSlug, agentAID, status, prompt, result, error, retryCount, maxRetries, createdAt, updatedAt
- Dependencies stored as edges in the task DAG (parentId + blockedBy JSON array)

## Decision 61: Container State Machine
**Date:** 2026-03-07
**Decision:** Containers follow a formal state machine:

States: `creating` → `running` → `stopping` → `stopped` → `removing` → `removed` → `failed`

Transitions:
- `creating` → `running`: container started + WS connected + container_init sent
- `creating` → `failed`: Docker create/start/connect error
- `running` → `stopping`: explicit stop/restart requested
- `running` → `failed`: crash or heartbeat timeout
- `stopping` → `stopped`: container stopped successfully
- `stopping` → `failed`: stop timeout exceeded (force kill)
- `stopped` → `removing`: cleanup initiated
- `stopped` → `creating`: restart requested
- `removing` → `removed`: container fully removed
- `removing` → `failed`: remove error
- `failed` → `creating`: retry
- `failed` → `removing`: cleanup

**Context:** Need formal container lifecycle for health management, restart logic, and UI status display.
**Implication:**
- Each transition logged to SQLite + stdout
- Root tracks state for all containers in-memory (ContainerManager)
- Web portal displays current state with last transition timestamp
- `failed` containers can be retried (transition back to `creating`) or cleaned up (transition to `removing`)
- Restart = `stopping` → `stopped` → `creating` → ... (full cycle)
- `removed` is the terminal state after full cleanup

## Decision 62: create_team Blocks Until Team Staffed
**Date:** 2026-03-07
**Decision:** `create_team` is a blocking SDK tool call. It scaffolds the workspace, spawns the container, and then the team lead receives the team's purpose. The team lead analyzes the purpose and creates all member agents it needs (writing `.claude/agents/<name>.md` files). The container orchestrator starts each agent's SDK instance. `create_team` returns only when all agents are running and the team is operational. The tool accepts a `purpose` parameter.
**Context:** Without this, `create_team` returns an empty team with no agents. The caller would need to know what agents to create (violating separation of concerns) or the team lead would need a separate initialization step (adding complexity and race conditions).
**Implication:**
- `create_team` tool args: `slug`, `leaderAID`, `purpose`
- Team lead decides team composition based on purpose (not the caller)
- Each agent definition file is detailed and task-specific (not generic templates)
- Call may take 30-60 seconds as agents are created and started
- Caller can immediately `dispatch_task` after `create_team` returns

## Decision 63: Team Lead as Team Architect
**Date:** 2026-03-07
**Decision:** The team lead is solely responsible for its team's composition. It decides what agents to create, what each agent's definition contains, and how many agents the team needs. The team lead can: (1) create initial agents during `create_team`, (2) add agents dynamically when new capabilities are needed mid-flight, (3) reject out-of-scope work by escalating back to its supervisor. Agent definitions are detailed and purpose-specific — not generic role templates.
**Context:** Centralizing team composition decisions in the team lead follows the hierarchical authority principle. The team lead understands its domain best and can make the most informed decisions about what capabilities are needed.
**Implication:**
- Team lead creates agents via `create_agent` SDK tool calls
- Each agent's `.claude/agents/<name>.md` contains rich context: scope, constraints, focus areas, expected outputs
- Dynamic agent addition follows the same path as initial creation (write file → hot-reload → start)
- Out-of-scope rejection uses the existing `escalation` message with a scope rejection reason
- Parent team lead or main assistant handles re-routing rejected work

## Decision 64: Org Chart Change Reporting
**Date:** 2026-03-07
**Decision:** Every agent creation or deletion (whether during initial team setup via `create_team` or dynamically mid-flight) is reported to root via WebSocket as an `org_chart_update` message. Root updates its in-memory org chart and logs the change to SQLite and stdout. This ensures root always has an accurate, real-time view of all agents across all containers.
**Context:** Root routes messages based on the org chart. If agents are added or removed without root knowing, message routing breaks. The root also serves the web portal which displays the org chart.
**Implication:**
- `org_chart_update` WS message type: `{ type: "org_chart_update", action: "agent_added" | "agent_removed", teamSlug, agentAID, agentName, timestamp }`
- Root updates OrgChart in-memory index on receipt
- Root logs change to SQLite (org_chart_changes table) and stdout
- Web portal receives real-time org chart updates via its event stream
- If root misses an update (WS disconnect), full org chart sync on reconnect

## Decision 65: SDK settingSources Required for Workspace Files

**Context:** The Claude Agent SDK defaults to isolation mode — no filesystem-based settings (CLAUDE.md, .claude/settings.json, agent definitions, skill definitions) are loaded unless explicitly requested. Without configuration, all workspace scaffolding is silently ignored.

**Decision:** Always pass `settingSources: ['project']` in SDK query options when starting an agent session. This ensures the SDK discovers and loads CLAUDE.md, settings.json, agent definitions, and skill definitions from the team workspace root (`/app/workspace`).

**Consequences:** Agent executor startup code must include `settingSources` in every SDK initialization call. Workspace scaffolding (CLAUDE.md, .claude/ directory) becomes meaningful — the SDK actually reads it.

## Decision 66: Workspace Persistence via Host Bind Mounts

**Context:** Docker containers are ephemeral — removing a container destroys its filesystem. However, team workspace data (agent definitions, skill files, task work directories, team config) must survive container restarts and recreation.

**Decision:** All team workspaces live on the host under `.run/workspace/` and are bind-mounted into containers at `/app/workspace`. Container removal does not lose workspace data. Only an explicit `delete_team` operation removes the host-side workspace directory.

**Consequences:** Container recreation is safe — workspace state is preserved. Backup/restore operates on the host-side `.run/workspace/` tree. The `.run/` directory must be included in backup strategies.

## Decision 67: WebSocket Protocol Versioning

**Context:** The Codex feasibility review identified protocol/schema drift as the #1 issue. Without versioning, root and container may run incompatible protocol versions after updates.

**Decision:** Add `protocol_version: "1.0"` to the WebSocket handshake (`container_init` and `ready` messages). Root validates the version on connection. Major version mismatch (e.g., "2.0" vs "1.0") results in connection rejection with a descriptive error. Minor version differences (e.g., "1.1" vs "1.0") are accepted with a warning log.

**Implication:** All `container_init` messages include `protocol_version`. Root's connection handler checks compatibility before proceeding. Version bumps are documented in Architecture-Decisions.md as new decisions.

## Decision 68: Failure Isolation — Escalate, Don't Delete

**Date:** 2026-03-07
**Decision:** Agent failure does NOT cascade-delete child teams or subtasks. Instead: log failure with full context → escalate to team lead → team lead decides (retry agent, reassign task, or escalate further up the chain).
**Context:** Multi-model feasibility review (MiniMax-M2.5, Qwen3.5-plus, Kimi-K2.5, GLM-5) raised the question: when an agent crashes, should its subtree (child teams, subtasks) be automatically deleted? The answer is no — destroying work in progress is wasteful and dangerous. The hierarchical escalation chain already exists; use it for failure recovery too.
**Implication:**
- Orchestrator's failure handler escalates rather than destroys
- Task status transitions on agent crash: `running` → `failed` → escalated to team lead
- Team lead can call `retryTask()` (new SDK instance, same task), reassign to another agent, or `cancelTask()` (with cascade if needed)
- All failure events logged with: agent AID, task ID, error details, elapsed time, last known activity
- The existing `max_retries` field on tasks governs automatic retry before escalation

## Decision 69: Loop Prevention via Orchestrator-Level Rate Limiting

**Date:** 2026-03-07
**Decision:** The orchestrator (infrastructure code, not an agent) tracks behavioral rate limits on team creation, task dispatch, and escalation hops. When anomalies are detected, the offending agent/team is paused and the main assistant is notified to decide (restart, kill team, or escalate to user).
**Context:** All four models in the feasibility review flagged unbounded recursion and task creation as a risk. Without guardrails, a misbehaving agent could spawn teams or dispatch tasks in a loop. A full cost-tracking system was considered but rejected as over-engineering for a personal tool. Instead, the orchestrator performs cheap, constant monitoring while the main assistant handles expensive, occasional decision-making.
**Implication:**
- New rate-tracking logic in the orchestrator (in-memory counters, not DB)
- New configurable limits under `limits:` in `openhive.yaml`: `max_team_creates_per_minute` (default 5), `max_task_dispatches_per_minute` (default 30), `max_escalation_hops` (default 10)
- When a limit is hit: action rejected, agent receives descriptive error, main assistant notified via existing dispatch mechanism
- Circular escalation detection: track correlation IDs — if the same ID exceeds `max_escalation_hops`, break the cycle and escalate directly to user
- This is complementary to existing static limits (`max_depth`, `max_teams`, `max_agents_per_team`, `max_concurrent_tasks`)

## Decision 70: Root Restart Recovery — Stateless Reconstruct from DB

**Date:** 2026-03-07
**Decision:** On root restart, recover by reconstructing all state from SQLite + YAML config files. Running containers reconnect via WebSocket with exponential backoff. Tasks in `running` or `assigned` state are transitioned to `pending` on recovery. Container WS auth tokens are invalidated; containers must re-authenticate with fresh tokens.
**Context:** All four feasibility review models flagged root restart as the biggest operational gap. Root holds in-memory state (org chart, container connections, task status). A crash loses all of this. Three strategies were considered: (A) stateless reconstruct from DB, (B) periodic in-memory state dump, (C) full system restart. Option A was chosen because it requires no additional persistence mechanism — SQLite and config files already contain all critical state.
**Implication:**
- All critical state must be persisted to SQLite, not held only in-memory
- `Orchestrator.start()` includes a recovery path: load config → rebuild org chart from config files → reconcile task states (reset `running`/`assigned` → `pending`) → accept container reconnections
- Container reconnection uses exponential backoff (1s, 2s, 4s, 8s, 16s, max 30s) with ±20% jitter to prevent thundering herd
- Fresh WS auth tokens issued on reconnection (old tokens invalidated)
- Completed-but-undelivered task results are replayed to reconnecting containers

## Decision 71: SDK Instance Lifecycle — Hard Kill Path

**Date:** 2026-03-07
**Decision:** The orchestrator manages SDK instances with a defined kill chain: timeout exceeded → SIGTERM → 5-second grace period → SIGKILL. Applicable to both stuck initialization and long-running tasks. All kills logged with full context (agent AID, task ID, elapsed time, last known SDK activity).
**Context:** GLM-5 raised in the feasibility review: if an SDK instance hangs during initialization or mid-execution, what mechanism kills it? The orchestrator spawns SDK instances as child processes, but without a defined termination path, a hung instance becomes a zombie consuming resources indefinitely.
**Implication:**
- Orchestrator's child process management must track PID per agent
- Kill chain: agent timeout exceeded → send SIGTERM → wait 5 seconds → send SIGKILL if still alive
- Timeout is the agent's configured timeout (default 30 minutes, safety cap `max_turns=200`)
- Initialization timeout: separate, shorter timeout (configurable, default 60 seconds) for SDK startup
- All kill events logged: agent AID, task ID, elapsed time, signal sent, last heartbeat detail
- After SIGKILL: task marked `failed`, escalated to team lead per Decision 68

## Decision 72: Proactive Agent Loop (Heartbeat-Driven Autonomous Behavior)

**Date:** 2026-03-07
**Decision:** Extend the existing heartbeat system with a per-agent proactive loop. The **orchestrator** (not the agent itself) manages proactive timers. On each interval, the orchestrator dispatches a special `proactive_check` task to the agent with the contents of its `PROACTIVE.md` file as the prompt. The agent evaluates the checks and may create follow-up tasks through normal dispatch.
**Context:** Comparison with OpenClaw revealed that OpenHive agents are purely reactive. OpenClaw's heartbeat daemon reads a HEARTBEAT.md file every 30 minutes and proactively acts without user prompting. For the target use cases (email management, social media, calendar), proactive behavior is essential. The Trigger System (cron, webhooks) provides system-level scheduling, but agent-level proactive checks let each agent define its own monitoring behavior.
**Implication:**
- New per-agent config field: `proactive_interval_minutes` (default 30, min 5, 0 = disabled)
- New workspace file: `<workspace>/PROACTIVE.md` — content injected as task prompt by orchestrator
- **Orchestrator-driven, not agent-driven**: the orchestrator reads PROACTIVE.md and dispatches a task. The agent has no special timer — it just receives a task like any other. This is compatible with the existing tool/role model where members receive tasks from above.
- Cooldown: if agent is already busy (status: `busy`), the proactive check is skipped and logged as `proactive.skip`
- Idempotency: proactive tasks carry a `proactive_check_id` (date + agent AID) to prevent duplicate dispatches
- PROACTIVE.md file format: plain Markdown instructions (same as skill body), no YAML frontmatter

## Decision 73: Agent Persistent Memory (File + SQLite Hybrid)

**Date:** 2026-03-07
**Decision:** Agents persist memory using per-agent workspace files plus a centralized SQLite memory table in the root DB for cross-team search. Memory is **agent-scoped** (not team-scoped) because multiple agents share a team workspace.
**Context:** OpenClaw comparison revealed OpenHive agents are stateless between tasks. For recurring work, agents need to remember past interactions, learned patterns, and user preferences. The file + SQLite hybrid was chosen: (1) workspace files leverage existing bind-mount persistence (Decision 66), (2) SQLite is already the primary data store, (3) no new infrastructure.
**Implication:**
- New workspace directory structure (per-agent within team workspace):
  ```
  <workspace>/memory/<agent-aid>/
    MEMORY.md          # curated long-term memory, loaded into agent context at task start
    YYYY-MM-DD.md      # daily append-only logs
  ```
- New SQLite table: `agent_memories` (indexed by agent AID, searchable by team)
- Two new built-in tools: `save_memory` (write to MEMORY.md or daily log), `recall_memory` (search memory files + DB)
- Memory injection: orchestrator prepends the agent's MEMORY.md content to system prompt on task start
- Memory files survive container restart (bind-mount persistence, Decision 66)
- **Deletion behavior:**
  - `delete_team`: workspace `rm -rf` cascade deletes all agent memory files. SQLite rows for all team agents are soft-deleted (marked `deleted_at`, purged after 30 days).
  - `delete_agent`: agent's `memory/<agent-aid>/` directory is removed. SQLite rows for that agent are soft-deleted.
  - No archival in v1. Future: archive to workspace before deletion.
- Semantic search via sqlite-vec extension is a future enhancement.

## Decision 74: Self-Evolving Skills (Agents Write and Refine Their Own Skills)

**Date:** 2026-03-07
**Decision:** Agents are explicitly encouraged to create and refine skills autonomously. The existing `create_skill` tool and hot-reload mechanism (Decision 59) already provide the infrastructure. A new `refine_skill` tool allows updating existing skills. Agent definitions can include `self_evolve: true` to signal that the agent should proactively codify useful workflows into skills.
**Context:** The original OpenHive design included `create_skill` and hot-reload (Decision 59), but the self-evolution intent was not explicitly documented. OpenClaw's agents can write their own skills because they have filesystem access and a file watcher refreshes skills mid-session. OpenHive already has all the pieces — this decision makes the intent explicit.
**Implication:**
- New built-in tool: `refine_skill` — reads an existing skill file, allows the agent to modify it, writes back. Hot-reload picks up changes (500ms debounce).
- New optional field in agent definition frontmatter: `self_evolve: true`
- Agents writing skills use the existing hot-reload file watcher (Decision 59)
- Team leads can review skill changes in child workspaces (parent sees child files)

## Decision 75: External Skill Registry Support

**Date:** 2026-03-07
**Decision:** OpenHive supports loading skills from external registries via URL. This extends Decision 11 (URL-based skill loading) to configured registries. Direct URL loading (Decision 11) remains fully supported. A new `install_skill` built-in tool accepts either a direct URL or a skill name + optional registry URL. Skills remain team-scoped instances (local copies), not shared references.
**Context:** OpenClaw's ClawHub marketplace has 13,700+ community skills. For OpenHive to be practical, agents need access to pre-built skills for Gmail, Google Calendar, social media APIs, etc. Decision 21 (team-specific, no sharing) still applies to runtime isolation — each team gets its own copy of installed skills.
**Implication:**
- New config field in MasterConfig: `skill_registries: string[]` (list of base URLs, default empty)
- New built-in tool: `install_skill` — accepts `{ name, registry_url? }` or `{ url }` (direct URL, per Decision 11)
- Registry URL format: `{registry_url}/{skill_name}/SKILL.md` (simple, no versioning in v1)
- Skills are downloaded as copies (team-scoped, per Decision 21's isolation principle)
- Security: skills are Markdown files with YAML frontmatter — no executable code. Agents review downloaded skills before using them.

## Decision 76: Trigger System Promoted to Core Architecture

**Date:** 2026-03-07
**Decision:** The Trigger System (cron, webhooks, channel events, task completion) is promoted from Future-Features to core architecture.
**Context:** Proactive autonomous behavior (Decision 72) requires system-level scheduling. For target use cases (email, social media, calendar), triggers are not optional.
**Implication:**
- Trigger config added to `MasterConfig` (global triggers) and `Team` (team-scoped triggers)
- Four trigger types: `cron`, `webhook`, `channel_event`, `task_completion`
- Implementation: `node-cron` for scheduling, new `/api/v1/hooks/` routes for webhooks, EventBus subscriber for task/channel events
- Triggers create Tasks through normal dispatch pipeline (no special handling)
- Future-Features.md updated to reference promotion
- The `channel_event` trigger type replaces the informal "trigger pattern" concept in channel config

## Decision 77: Team Routing and Scope Evolution
**Date:** 2026-03-10
**Decision:** The main assistant checks existing teams (`list_teams` + `get_team`) before creating new ones. If a user request overlaps with an existing team's scope, the main assistant asks the user whether to extend the existing team or create a new one. When extending, the team lead owns the entire scope evolution: creating new agents, updating its own definition file, and updating the team's CLAUDE.md.
**Context:** Without routing guidance, the main assistant creates a new team for every request regardless of overlap. This mirrors real organizations -- work goes to the right team, and teams grow their scope when needed rather than spawning duplicate departments.
**Implication:**
- Main assistant uses `list_teams` + `get_team` to evaluate scope overlap before `create_team`
- Ambiguous fit prompts user confirmation (extend existing vs create new)
- Team lead updates its own `.claude/agents/<lead>.md` to reflect broader scope
- Team lead updates `CLAUDE.md` with new delegation instructions for added capabilities
- No new tools needed -- uses existing `list_teams`, `get_team`, `create_agent`, `dispatch_task`
- Team scope = lead's definition (per Decision 25) -- updating the lead's definition IS updating team scope
