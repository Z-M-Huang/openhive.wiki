# OpenHive - Architecture Decisions Log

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
**Decision:** Team containers are siblings managed by host Docker daemon via socket mount.
**Context:** True Docker-in-Docker requires `--privileged` which defeats isolation.
**Implication:** Go backend mounts Docker socket. Each team gets its own container. No nested daemons.

## Decision 4: Main Assistant in Container (not Go process)
**Date:** 2026-02-28
**Decision:** Main assistant runs in a Docker container with Node.js + Claude Agent SDK.
**Context:** Claude Agent SDK is TypeScript-only. Same runtime as team agents.
**Auth support:** Both `CLAUDE_CODE_OAUTH_TOKEN` and `API_KEY + BASE_URL + MODEL`.
**Implication:** Go backend is pure orchestration. All AI execution happens in containers.

## Decision 5: Config Files (not Database) for Organization Structure
**Date:** 2026-02-28
**Decision:** YAML config files for org structure, agents, providers, skills. Database for runtime data only.
**Context:** User preference. Config files are portable, version-controllable, easy to backup.
**Implication:**
- `openhive.yaml` = master config (system + assistant + channels)
- `data/teams/<name>/team.yaml` = per-team config (recursive schema)
- GORM/SQLite = tasks, messages, logs, sessions only

## Decision 6: SQLite Only (No PostgreSQL for Now)
**Date:** 2026-02-28
**Decision:** GORM with SQLite for v1. PostgreSQL deferred to future.
**Context:** Personal tool, keep it simple. GORM makes driver swap easy later.
**Implication:** No PostgreSQL code or config. Just SQLite.

## Decision 7: ~~Centralized Workspace Directory~~ → SUPERSEDED by Decision 38 (Nested Workspaces)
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
**Implication:** Assistant needs SDK custom tools to create teams, add agents, etc. All via Go backend.

## Decision 10: Verbose DB-Backed Logging with Auto-Archive
**Date:** 2026-02-28
**Decision:** ALL actions logged to database with ALL parameters. Auto-archive on size threshold.
**Context:** "All actions should be logged verbosely, include all the parameters used. EVERYTHING."
**Implication:**
- LogEntry model in GORM with component, action, params (JSON)
- Background archiver: export oldest logs to .json.gz when DB exceeds max_size_mb
- Keep N archive copies (configurable)
- Web portal views current + archived logs

## Decision 11: URL-Based Skill Loading
**Date:** 2026-02-28
**Decision:** Users can provide URLs to skill definitions. Assistant fetches and adds to team config.
**Context:** "User can send a skill link from skills.sh or any website that has the skill definition."
**Implication:** Need skill definition parser (YAML, JSON, SKILL.md formats). Need HTTP fetcher in SDK tools.

## Decision 12: Go Backend + Node.js Containers (Polyglot)
**Date:** 2026-02-28
**Decision:** Go for the control plane. Node.js inside containers for AI execution.
**Context:** User requires Go backend. Claude Agent SDK is TypeScript-only.
**Implication:** Two languages to maintain. Agent runner is intentionally minimal to reduce TS surface area.

## Decision 13: Frontend is Config + Monitoring Only
**Date:** 2026-02-28
**Decision:** React web portal for viewing logs, tasks, org chart, and editing configs. No AI.
**Context:** "The frontend should only be used for configuration purposes. It should not have any AI."
**Implication:** No chat interface in web portal. No conversational agent creation via web.

## Decision 14: ~~NanoClaw IPC Protocol~~ → SUPERSEDED by Decision 24 (WebSocket)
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

## Decision 17: Two-Layer Orchestration (Go + Container)
**Date:** 2026-02-28
**Decision:** Recursive orchestration pattern: Go Orchestrator (inter-container) + Container Orchestrator (intra-container).
**Context:** Agents in different containers need to communicate. Direct container-to-container would be fragile and hard to enforce hierarchy.
**Implication:**
- Go Orchestrator: routes ALL inter-container messages via WebSocket, enforces hierarchy, tracks global task state
- Container Orchestrator: WebSocket client, manages multiple SDK instances, routes messages locally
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
**Decision:** All inter-container messages go through the Go Orchestrator. No direct communication.
**Context:** "I think all containers talk with each other using Go orchestrator would be the best because we could also enforce the hierarchy communication scope."
**Implication:** Go Orchestrator is the single point of routing and authorization. It reads the org chart to determine which agents can communicate with which.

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

## Decision 22: Anthropic-Protocol Only Providers
**Date:** 2026-02-28
**Decision:** Only Anthropic-protocol compatible APIs. No OpenAI-compatible API support.
**Context:** Claude Agent SDK natively supports Anthropic API. No need for translation layers.
**Implication:** Provider config: `type: "anthropic_direct"` or `type: "oauth"`. Model selection via env vars. Any Anthropic-compatible proxy works.

## Decision 23: Shared Agent Model (Agent Leads External Team)
**Date:** 2026-02-28
**Decision:** An agent can be a member of one team (runs in that container) and simultaneously lead another team (communicates via Go Orchestrator).
**Context:** "A leader agent can be a team member from another team, so it's like a shared structure for all agents."
**Implication:**
- Agent's "home" = the team container where it runs as a member
- Agent can lead another team by dispatching through Go Orchestrator → other team's container
- Team scope = its lead agent's role definition (no separate team role_definition)

## Decision 24: WebSocket Communication Protocol (replaces Decision 14)
**Date:** 2026-03-01
**Decision:** All Go backend ↔ container communication uses WebSocket — one persistent bidirectional connection per container. Replaces stdin/stdout markers and file-based IPC entirely.
**Context:** Investigated 6 options (File IPC, Redis Streams, HTTP bidirectional, WebSocket, gRPC, NATS). WebSocket won because: single mechanism replacing three (stdin, stdout, file IPC), no stdout parsing fragility, native heartbeat support, <1ms latency, no new infrastructure, Go already uses WebSocket for the web portal.
**Implication:**
- `gorilla/websocket` on Go side, `ws` on Node.js side
- Container opens WS to `ws://openhive:8080/ws/container?team=<id>` on startup
- JSON messages with `type` field: `container_init`, `task_dispatch`, `shutdown`, `ready`, `heartbeat`, `task_result`, `escalation`, `tool_call`, `tool_result`
- No more `/workspace/ipc/` directory, no stdout markers, no file polling

## Decision 25: Fixed Team Lead Placement (Always in Parent Container)
**Date:** 2026-03-01
**Decision:** Team lead ALWAYS runs in the parent container. This is fixed, not flexible.
**Context:** User clarified: "Team A's manager (lead) should be in main assistant container." The lead needs to be in the same container as its supervisor for efficient intra-container communication.
**Implication:**
- Main Assistant Container holds: main assistant + all top-level team leads
- Team A Container holds: Team A members (+ any sub-team leads who are also Team A members)
- Communication: lead dispatches to members via Go orchestrator → WebSocket → team container
- Lead receives results via the same reverse path

## Decision 26: SDK Custom Tools (Not MCP)
**Date:** 2026-03-01
**Decision:** Main assistant and team leads use SDK custom tools (registered with the Claude Agent SDK), not an MCP server.
**Context:** User questioned whether MCP was needed. SDK custom tools are simpler: registered directly with the SDK, intercepted by container orchestrator, forwarded to Go backend via WebSocket. No separate MCP server process needed.
**Implication:**
- Container orchestrator registers tool handlers per agent
- Tool calls intercepted: container orch → WebSocket → Go backend → process → WebSocket → container orch → SDK returns result
- Main assistant: create_team, delete_team, list_teams, create_agent, dispatch_task, etc.
- Team leads: dispatch_subtask, get_member_status, escalate, consolidate_results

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

## Decision 29: Agent Definition Files (Not Inline YAML)
**Date:** 2026-03-01
**Decision:** Agent role definitions and system prompts are stored in separate `.role.md` and `.prompt.md` files, not inline in team.yaml.
**Context:** "Agent definitions should be in separate files with meaningful names containing the agent name. Role definition and system prompt can be thousands of lines."
**Implication:**
- `data/teams/<name>/agents/<agent-name>.role.md` — role definition
- `data/teams/<name>/agents/<agent-name>.prompt.md` — system prompt
- `team.yaml` references files via `role_file` and `prompt_file` fields
- Files mounted read-only in container at `/workspace/config/agents/`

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

## Decision 34: Team IDs (TIDs) vs Names
**Date:** 2026-03-01
**Decision:** Teams have system-generated unique TIDs (`tid-xxx-xxx` format) for internal references. Team names are user-facing strings.
**Context:** User confirmed: "Yes, we have AID (agent id as unique), we should also have TID (Team ID as unique)."
**Implication:** `team.yaml` has both `tid` and `name` fields. Wire protocol uses `tid`. Config files use names for readability. Go resolves name→TID at config load time. Name-to-TID mapping in org chart cache.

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
- Go backend stores full detail in DB
- Web portal tree view can show brief status; clicking shows full detail
- No brief-only messages in the protocol

## Decision 37: 3rd-Party MCP Server Support
**Date:** 2026-03-01
**Decision:** Teams can configure 3rd-party MCP servers (GitHub, databases, etc.) in team.yaml. MCP servers are started as child processes inside the container.
**Context:** Agents may need external capabilities beyond our SDK custom tools. Claude Agent SDK supports MCP server connections.
**Implication:**
- `mcp_servers` section in team.yaml: name, command, args, env
- Container orchestrator starts MCP server processes on init, connects to agent SDK instances
- Both images (master + team) have Node.js + Python pre-installed for MCP server support
- MCP servers are per-team (all agents in the team can use them)
- Agents run with `permissionMode: 'bypassPermissions'` (isolated container)
- MCP server status reported in heartbeats

## Decision 38: Nested Workspaces (Mirror Team Hierarchy)
**Date:** 2026-03-01
**Decision:** Workspaces are nested to mirror the team hierarchy. Parent teams can see child team workspaces. Cross-team file transfer uses copy-on-dispatch.
**Context:** User's newsletter example: News Team creates files, assistant needs to pass them to Email Team. Nested workspaces let parents see children, but siblings can't see each other.
**Implication:**
- `data/workspaces/main-assistant/teams/<team>/` structure
- Parent container mounts subtree → sees all child workspaces
- Cross-team file transfer: Go backend copies files from source team to target team's task folder (logged)
- Each task gets its own folder: `work/tasks/<task-id>/` (no collisions)

## Decision 39: Master Container (Go + Main Assistant Combined)
**Date:** 2026-03-01
**Decision:** Go backend and main assistant Node.js orchestrator run in the same container. Go is PID 1 and spawns Node.js as a child process.
**Context:** User wants two images only: one master (everything) and one team base. Simplifies deployment to a single master container + on-demand team containers.
**Implication:**
- Master image extends team image (adds Go binary)
- Go process (PID 1) spawns Node.js orchestrator as child process
- Node.js orchestrator connects to Go via `ws://localhost:8080/ws/container?team=main`
- Same WebSocket protocol as remote team containers — no special case
- `docker compose up` starts one container; teams spawn on demand

## Decision 40: Two Docker Images (Team Base + Master)
**Date:** 2026-03-01
**Decision:** Two images: `openhive-team` (base for all containers) and `openhive` (master, extends team).
**Context:** User wants both images MCP-capable and minimal.
**Implication:**
- Team image: `node:22-bookworm-slim` + Python 3 + compiled JS + production node_modules
- Master image: team image + Go binary (static, with embedded React SPA)
- Alpine rejected (musl libc compatibility issues with Python/Node native packages)
- Both images have `npx` + `uvx` for running 3rd-party MCP servers

## Decision 41: Compiled Code Only in Containers
**Date:** 2026-03-01
**Decision:** Containers contain only compiled code — no TypeScript source, no Go source, no devDependencies.
**Context:** User said "containers should only contain compiled code, not any source code."
**Implication:**
- Multi-stage Docker builds
- TypeScript compiled via tsc/esbuild → only `.js` files + production `node_modules/` in image
- Go compiled as static binary → copied into master image
- React SPA built → embedded in Go binary via `//go:embed`
- No `src/`, `tsconfig.json`, `package.json` (dev), source maps in final images

## Decision 42: Task-Scoped Workspace Folders
**Date:** 2026-03-01
**Decision:** Each task gets its own folder under `work/tasks/<task-id>/` in the team workspace.
**Context:** User wanted collision-free file management: "each task should have its own taskID, which could be tracked in the backend, so the folder it creates are always unique and no collisions."
**Implication:**
- Agents work in `/workspace/work/tasks/<task-id>/`
- Task result includes `files_created` and `files_modified` relative to task folder
- Go backend can track which files belong to which task
- Cross-team file copy is task-to-task (source task folder → target task folder)

## Decision 43: Team Lead External to Team's Agents List
**Date:** 2026-03-01
**Decision:** The team lead is a MEMBER of the parent team, not listed in the child team's agents. The child team's `leader_aid` references an agent AID from the parent team.
**Context:** User clarified: "Agent X is one of the agents, and Agent X manages a team. So Agent X is in the same container with assistant because assistant will need to dispatch works internally inside the container." The lead is a native member of the parent team who ALSO leads the child team.
**Implication:**
- `team.yaml` has `leader_aid` field (references AID in parent team's config)
- `team.yaml` agents list contains ONLY members (lead is never listed)
- `container_init` sends only the team's members to the container (lead runs elsewhere)
- Lead's agent definition files live in the parent team's `agents/` directory (or `data/agents/` for root leads)
- Top-level team leads are listed in `openhive.yaml` → `agents` section

## Decision 44: Per-Agent Provider Config in container_init (Flattened)
**Date:** 2026-03-01
**Decision:** Each agent in `container_init` gets its own resolved `provider_config` with credentials already flattened. No provider preset name references in the wire protocol.
**Context:** User chose option B (flattened per-agent) over option A (provider map + per-agent ref). Simplifies container orchestrator — no need to resolve provider references.
**Implication:**
- Go backend resolves provider preset name → full config (type, credentials, models) per agent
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
- Go orchestrator handles queuing and delivery
- WebSocket message type: `agent_message` (future)
- Only supervisor ↔ subordinate communication (no peer-to-peer)

## Decision 47: Container Authentication (One-Time Token)
**Date:** 2026-03-01
**Decision:** WebSocket connections are authenticated by team ID + a one-time token generated by Go backend and passed as an environment variable to the container.
**Context:** Team ID alone is insufficient for authentication — any process on the Docker network could connect. One-time token adds a layer of security.
**Implication:**
- Go generates unique token per container spawn, passes as env var
- Container includes token in WS connection query params or first message
- Go validates token + team ID on connection
- Token is single-use (consumed on successful connection)

## Decision 48: Team Naming Model (Slug + Auto-Derived Display Name)
**Date:** 2026-03-01
**Decision:** Teams are identified by a slug (directory name). Display names are auto-derived from the slug (replace hyphens with spaces, title case). No separate `name` field in team.yaml.
**Context:** User said the display name "can be auto derived from the slug field." The slug is already the directory name and the canonical identifier in config files.
**Implication:**
- Slug is the directory name: `data/teams/backend-team/`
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
- `create_team` creates the team directory and config, references the lead agent's AID
- Go backend updates the agent's `leads_team` field when the team is created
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
