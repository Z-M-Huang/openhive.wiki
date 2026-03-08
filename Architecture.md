# OpenHive - Architecture

## System Overview

```
User (any channel: Discord, WhatsApp, API, CLI, ...)
  |
  v
+--------------------------------------------------------------+
|                    ROOT CONTAINER                             |
|                    (openhive image, OPENHIVE_IS_ROOT=true)    |
|                                                              |
|  +--------------------------------------------------------+  |
|  |               UNIFIED ORCHESTRATOR                      |  |
|  |                                                        |  |
|  |  +---------------+ +----------------+ +--------------+ |  |
|  |  | Channel       | | Message        | | REST API     | |  |
|  |  | Router        | | Router         | | Server       | |  |
|  |  | (extensible   | |                | | (Fastify +   | |  |
|  |  |  interface)   | | Routes ALL     | |  Web Portal  | |  |
|  |  |              | | inter-agent    | |  + Internal  | |  |
|  |  | Discord,     | | messages via   | |  API)        | |  |
|  |  | WhatsApp,    | | WebSocket.     | |              | |  |
|  |  | API, CLI     | | Enforces       | | + WebSocket  | |  |
|  |  |              | | hierarchy.     | |   (portal)   | |  |
|  |  +------+-------+ +-------+--------+ +------+------+ |  |
|  |         |                 |                  |        |  |
|  |  +------+-------+ +------+--------+ +-------+------+ |  |
|  |  | Message      | | Container     | | Config       | |  |
|  |  | Store        | | Manager       | | Manager      | |  |
|  |  | (Drizzle/    | | (dockerode)   | | (YAML files) | |  |
|  |  |  SQLite)     | |               | |              | |  |
|  |  +--------------+ +---------------+ +--------------+ |  |
|  |                                                        |  |
|  |  +--------------------------------------------------+ |  |
|  |  | Drizzle ORM + SQLite: messages, tasks, logs,     | |  |
|  |  | sessions                                          | |  |
|  |  +--------------------------------------------------+ |  |
|  |                                                        |  |
|  |  +-----------+ +-------------+ +-------------------+  |  |
|  |  | Crypto    | | Event Bus   | | Logging           |  |  |
|  |  | (AES-256  | | (pub/sub    | | (DB + stdout,     |  |  |
|  |  |  -GCM)    | |  + WS)      | |  auto-archive)    |  |  |
|  |  +-----------+ +-------------+ +-------------------+  |  |
|  |                                                        |  |
|  |  +--------------------------------------------------+ |  |
|  |  |        AGENT EXECUTORS (in root container)        | |  |
|  |  |                                                    | |  |
|  |  |  +------------+ +-------------+ +-------------+   | |  |
|  |  |  | Main Asst  | | Team A      | | Team B      |   | |  |
|  |  |  | (SDK)      | | Lead (SDK)  | | Lead (SDK)  |   | |  |
|  |  |  +------------+ +-------------+ +-------------+   | |  |
|  |  +--------------------------------------------------+ |  |
|  +--------------------------------------------------------+  |
|                                                              |
|  .run/workspace/ (recursive: own work + nested child teams)  |
|  data/ (openhive.yaml + providers.yaml only)                 |
+-----------------------------+--------------------------------+
                              |
                         Docker API (socket, root-only)
                              |
             +----------------+-------------------+
             |                                    |
     +-------v-------+                    +-------v-------+
     | Team A        |                    | Team B        |
     | Container     |                    | Container     |
     | (openhive,    |                    | (openhive,    |
     |  non-root)    |                    |  non-root)    |
     |               |                    |               |
     | +------------+|                    | +------------+|
     | | Unified    ||                    | | Unified    ||
     | | Orch.      ||                    | | Orch.      ||
     | |    <> WS   ||                    | |    <> WS   ||
     | |            ||                    | |            ||
     | | +--------+ ||                    | | +--------+ ||
     | | |Agt-1   | ||                    | | |Agt-4   | ||
     | | |(member) | ||                    | | |(member)| ||
     | | +--------+ ||                    | | +--------+ ||
     | | +--------+ ||                    | | +--------+ ||
     | | |Agt-2   | ||                    | | |Agt-5   | ||
     | | |(member) | ||                    | | |(member)| ||
     | | +--------+ ||                    | | +--------+ ||
     | | +--------+ ||                    | +------------+|
     | | |Agt-3   | ||                    |               |
     | | |(member  | ||                    | /app/workspace|
     | | |+leads   | ||                    +-------+-------+
     | | |Team A1) | ||                            |
     | | +--------+ ||               All containers connect
     | +------------+|               to root via WS
     |               |
     | /app/workspace|            +-------v-------+
     +-------+-------+           | Team A1       |
             |                    | Container     |
             |  create_team       | (openhive,    |
             |  via WS to        |  non-root)    |
             |  root container   |               |
             +-------+---------> | +------------+|
                                 | | Unified    ||
                                 | | Orch.      ||
                                 | |    <> WS   ||
                                 | |            ||
                                 | | +--------+ ||
                                 | | |Agt-6   | ||
                                 | | |(member)| ||
                                 | | +--------+ ||
                                 | | +--------+ ||
                                 | | |Agt-7   | ||
                                 | | |(member)| ||
                                 | | +--------+ ||
                                 | +------------+|
                                 |               |
                                 | /app/workspace|
                                 +---------------+

  <> WS = WebSocket connection to root container (all non-root containers)
  Team A1 spawned by Team A's lead via create_team -> root's orchestrator
  Team A1's workspace is nested: .run/workspace/teams/team-a/teams/team-a1/
  Team A sees Team A1's files at /app/workspace/teams/team-a1/
```

The following diagram provides a simplified view of the system architecture:

```mermaid
graph TB
    User["User (Discord / WhatsApp / API / CLI)"]

    subgraph Root["Root Container (OPENHIVE_IS_ROOT=true)"]
        subgraph Orch["Unified Orchestrator"]
            CR["Channel Router"]
            MR["Message Router"]
            API["REST API + Web Portal"]
            DB["SQLite (Drizzle ORM)"]
            CM["Container Manager"]
            CFG["Config Manager"]
            EB["Event Bus"]
            CRY["Crypto (AES-256-GCM)"]
            LOG["Logging"]
        end
        subgraph RootAgents["Agent Executors (root)"]
            MA["Main Assistant"]
            TLA["Team A Lead"]
            TLB["Team B Lead"]
        end
    end

    subgraph TeamA["Team A Container"]
        OA["Orchestrator"]
        A1["Agent-1 (member)"]
        A2["Agent-2 (member)"]
        A3["Agent-3 (member)"]
    end

    subgraph TeamB["Team B Container"]
        OB["Orchestrator"]
        A4["Agent-4 (member)"]
        A5["Agent-5 (member)"]
    end

    User -->|messages| CR
    API -->|portal| User
    Orch --- RootAgents
    Root -->|Docker API| TeamA
    Root -->|Docker API| TeamB
    TeamA -->|WebSocket| MR
    TeamB -->|WebSocket| MR
```

**Key: Single `openhive` image, one unified orchestrator codebase.**
- Every container runs the same image and the same orchestrator code
- The root container sets `OPENHIVE_IS_ROOT=true`, which enables extra services: channels, DB, REST API, web portal, WS hub server, Docker socket access
- Non-root containers run only the orchestrator, agent executors, and WS client
- Team lead is ALWAYS in the parent container
- Any team container can spawn child team containers (recursive hierarchy) by requesting creation through root
- All containers connect directly to the root container via WebSocket -- no container-to-container connections

## Single Image

```
openhive image:
  Base: node:22-bookworm-slim
  + Python 3 + pip (for MCP servers)
  + Claude Code CLI (installed as 'node' user)
  + bun (package manager)
  + Compiled JS only (no source code):
    backend/dist/ (unified orchestrator, agent-executor, ws, api, channels, etc.)
  + Production node_modules (Claude Agent SDK, ws, Fastify, Drizzle, dockerode, etc.)
  + Pre-built React SPA (web/dist/)
  Runs as: 'node' user with sudo (NOPASSWD), zero security prompts
  Entry: node backend/dist/index.js

Root container (OPENHIVE_IS_ROOT=true):
  Shared:   orchestrator, agent executor, WS client
  Extras:   channels, DB (Drizzle + SQLite), REST API, web portal,
            WS hub server, Docker socket, config data directory (data/)

Non-root container (OPENHIVE_IS_ROOT unset):
  Shared:   orchestrator, agent executor, WS client
  No:       channels, DB, REST API, web portal, Docker socket
```

The image is MCP-capable (Node.js + Python pre-installed for 3rd-party MCP servers).
Containers contain ONLY compiled code -- no TypeScript source, no devDependencies.

> **Runtime Model:** Bun is the development toolchain — used for package management (`bun install`), script execution (`bun run`), and test runner (`bun run test`). Node.js 22 is the production runtime inside Docker containers (`node dist/index.js`). This separation exists because native modules (notably `better-sqlite3`) require Node.js N-API compatibility, and Node.js 22 LTS provides the stability guarantees needed for production workloads.

## Communication: WebSocket

All inter-container communication uses **WebSocket** -- one persistent bidirectional connection per container.

```
Container startup -> opens WS to ws://openhive:8080/ws/container?team=<tid>&token=<token>
Root's orchestrator sends init config (agents, secrets, providers, MCP servers) as first message
Then: bidirectional JSON message flow

Root -> Container:  container_init, task_dispatch, tool_result, shutdown
Container -> Root:  ready, heartbeat, task_result, escalation, tool_call, log_event*

  * log_event: non-root containers stream log/event data to root via generic WS messages
```

All messages are verbose by default -- full detail for debugging, logging, and UI display.
No stdin/stdout marker parsing. No file-based IPC. No polling. See [[WebSocket Protocol]] for full protocol spec. See [[Communication Patterns]] for detailed message routing and escalation flows.

The following diagram shows the hub-and-spoke WebSocket topology. All non-root containers connect inward to the root; there are no direct container-to-container connections:

```mermaid
graph TB
    Root["Root Container<br/>(WS Hub Server)"]

    TA["Team A Container<br/>(WS Client)"]
    TB["Team B Container<br/>(WS Client)"]
    TA1["Team A1 Container<br/>(WS Client)"]
    TC["Team C Container<br/>(WS Client)"]

    TA -->|"WS ?team=tid-a&token=..."| Root
    TB -->|"WS ?team=tid-b&token=..."| Root
    TA1 -->|"WS ?team=tid-a1&token=..."| Root
    TC -->|"WS ?team=tid-c&token=..."| Root

    Root -.-|"All messages route<br/>through root"| Root
```

## Unified Orchestrator

The same orchestrator code runs in every container. The root container's orchestrator additionally manages channels, DB, REST API, and web portal.

| Responsibility | All Containers | Root-Only |
|---------------|:-:|:-:|
| Agent lifecycle (spawn, track, stop SDK instances) | Yes | |
| MCP server lifecycle (start/stop 3rd-party MCP servers) | Yes | |
| Local message routing (task dispatches to correct agent) | Yes | |
| SDK tool bridge (forward tool calls via WS, return results) | Yes | |
| Heartbeat sender (30s, full verbose agent status) | Yes | |
| Result collection (gather agent results, send via WS) | Yes | |
| WebSocket client (connect to root, handle reconnection) | Yes | |
| Inter-container message routing (route via WS hub) | | Yes |
| Hierarchy enforcement (org chart authorization) | | Yes |
| Task state tracking (global task DAG, dependencies) | | Yes |
| Container lifecycle (start, stop, health, cleanup via dockerode) | | Yes |
| Container spawning (centralized Docker API calls) | | Yes |
| Org chart management (AID registry, authorization map) | | Yes |
| Workspace scaffolding (nested directories under parent team) | | Yes |
| Channel routing (Discord, WhatsApp, API, CLI adapters) | | Yes |
| DB persistence (Drizzle ORM + SQLite) | | Yes |
| REST API + web portal (Fastify, static SPA) | | Yes |
| Event bus (in-memory pub/sub, relayed to WS for portal) | | Yes |
| Escalation logging (source, destination, level, context to DB + stdout) | | Yes |
| Verbose logging (all actions to DB with ALL parameters) | | Yes |

The orchestrator is **infrastructure code, NOT an agent**.

## Container Lifecycle

Teams run in isolated Docker containers spawned by root. The `create_team` tool triggers workspace scaffolding, container creation via dockerode, WebSocket connection, and `container_init` configuration delivery.

See [[Docker and Containers]] for full container spawning flow, workspace layout, and network topology.

## Component Responsibilities

### Orchestrator (All Containers)
| Component | Responsibility |
|-----------|---------------|
| Agent Executor | One per agent -- wraps Claude Agent SDK `query()` calls, independently trackable |
| In-Process MCP Server | Creates `openhive-tools` MCP server via `createSdkMcpServer()`, exposing 28 built-in tools to agent SDK instances. MCPBridge forwards calls to root via WebSocket, correlates responses. |
| MCP Server Manager | Start/stop 3rd-party MCP server processes, connect to agent SDK instances |
| Local Message Router | Route task dispatches from root to correct local agent |
| Heartbeat | Reports full verbose agent status every 30 seconds |

Built-in tools are exposed via an **in-process MCP server** (`openhive-tools`) created by the Claude Agent SDK's `createSdkMcpServer()`. The MCPBridge forwards tool calls to root via WebSocket and correlates responses by call_id. This is distinct from 3rd-party MCP servers which run as separate child processes.
3rd-party **MCP servers** can be configured per-team for additional capabilities (GitHub, databases, etc.).

### Root-Only Services
| Component | Responsibility |
|-----------|---------------|
| Channel Router | Extensible channel adapters (Discord, WhatsApp, API, CLI), message routing |
| Message Router | Routes all inter-container messages via WebSocket hub, enforces hierarchy, task dispatch and aggregation |
| Container Manager | Docker lifecycle via dockerode (create, start, stop, health, cleanup). All container spawning centralized here. |
| Config Manager | Load/save/validate/watch YAML config files (openhive.yaml, providers.yaml, per-team team.yaml in workspaces) |
| REST API Server | Fastify-based web portal API + internal API |
| Store Layer | Drizzle ORM + SQLite (WAL mode) persistence for messages, tasks, logs, sessions |
| Event Bus | In-memory pub/sub, relayed to WebSocket for web portal |
| Logging | DB-backed verbose logging with auto-archive. Receives log_event messages from all containers. |
| Crypto | API key encryption/decryption (AES-256-GCM) |
| Org Chart Service | Agent registry (AIDs), team-agent mapping, authorization |

## Built-in Tools

The system provides 28 built-in tools via an in-process MCP server (`openhive-tools`), organized into 6 categories: Admin (6), Team (7), Task (6), Status (3), Skills (4), Memory (2).

See [[Built-in Tools]] for the full tool catalog, schemas, and role-based access.

### React Web Portal
| Component | Responsibility |
|-----------|---------------|
| Log Viewer | Query and display DB-backed logs with filters |
| Team Visualizer | Org chart tree view -- brief status per node, click for full detail |
| Task Monitor | Real-time task status, DAG view, agent activity (from heartbeats) |
| Config Editor | Edit openhive.yaml and team.yaml files |
| Settings | System status, channel status, master key unlock |

## Communication & Escalation

All inter-container communication flows through root's WebSocket hub. Agents follow a strict chain-of-command for both task dispatch (top-down) and escalation (bottom-up with correlation IDs).

See [[Communication Patterns]] for detailed message routing, escalation chains, and hierarchy enforcement rules.

## Team Lead Placement (FIXED, not flexible)

Team lead ALWAYS lives in the **parent container** (see [[Design Rules#inv-01]]).

The following diagram shows the org chart hierarchy with fixed lead placement. Each lead runs in its parent's container, not in the team's own container:

```mermaid
graph TB
    User["User"]
    MA["Main Assistant<br/>(root container)"]
    TLA["Team A Lead<br/>(root container)"]
    TLB["Team B Lead<br/>(root container)"]

    A1["Agent-1<br/>(Team A container)"]
    A2["Agent-2<br/>(Team A container)"]
    A3["Agent-3 + Team A1 Lead<br/>(Team A container)"]

    A4["Agent-4<br/>(Team A1 container)"]
    A5["Agent-5<br/>(Team A1 container)"]

    A6["Agent-6<br/>(Team B container)"]
    A7["Agent-7<br/>(Team B container)"]

    User --> MA
    MA --> TLA
    MA --> TLB
    TLA --> A1
    TLA --> A2
    TLA --> A3
    A3 --> A4
    A3 --> A5
    TLB --> A6
    TLB --> A7
```

```
Root Container (OPENHIVE_IS_ROOT=true):
  +-- Unified Orchestrator (with root-only services)
  +-- Agent Executors:
  |     +-- Main Assistant (agent)
  |     +-- Team A Lead (agent)      <-- leads Team A, runs here
  |     +-- Team B Lead (agent)      <-- leads Team B, runs here

Team A Container (non-root):
  workspace: .run/workspace/teams/team-a/ -> /app/workspace
  +-- Agent-1 (member)
  +-- Agent-2 (member)
  +-- Agent-3 (member, leads Team A1)  <-- also leads child team

Team A1 Container (non-root):
  workspace: .run/workspace/teams/team-a/teams/team-a1/ -> /app/workspace
  +-- Agent-4 (member)
  +-- Agent-5 (member)

Team B Container (non-root):
  workspace: .run/workspace/teams/team-b/ -> /app/workspace
  +-- Agent-6 (member)
  +-- Agent-7 (member)
```

## Deletion Behavior (Cascading)

Workspace nesting makes deletion cascading and physical:

- **Delete team -> deletes its lead agent** (lead is owned by the team)
- **Delete lead agent -> deletes its team** (team can't exist without lead)
- **Physical cascade:** Deleting a team workspace directory physically removes all nested child team workspaces. Deleting Team A's workspace at `.run/workspace/teams/team-a/` also removes `.run/workspace/teams/team-a/teams/team-a1/` and any deeper nesting.
- **Cascade warning:** User MUST be warned before deleting a team that has nested child teams.
- **Reassignment feature:** Before deletion, team lead can be reassigned to another team to prevent cascade.

## Data Flow

The following diagram shows the high-level data flow through the system, from user messages to team task execution and back:

```mermaid
graph LR
    User["User"]
    CH["Channel<br/>(Discord / WhatsApp / API)"]
    MA["Main Assistant"]
    TL["Team Lead"]
    TM["Team Members"]

    DB["SQLite DB<br/>(messages, tasks, logs)"]
    WS["WebSocket Hub"]
    CFG["Config Files<br/>(YAML)"]

    User -->|message| CH
    CH -->|store + route| MA
    MA -->|dispatch_task| WS
    WS -->|task_dispatch| TL
    TL -->|subtasks| TM
    TM -->|task_result| WS
    WS -->|aggregate| MA
    MA -->|response| CH
    CH -->|reply| User

    CH -.->|persist| DB
    WS -.->|log events| DB
    TL -.->|read| CFG
```

### Configuration Data (YAML files + agent definition files)
```
data/openhive.yaml (master config)
  -> Read by root's orchestrator at startup
  -> Hot-reloaded on file change (FileWatcher with 500ms debounce)
  -> Contains: system settings, main assistant config, channel configs

data/providers.yaml (global AI provider presets)
  -> Global presets, NOT per-team
  -> Agents reference presets by name

  data/ contains ONLY these two files. No per-team configs in data/.

<workspace>/team.yaml (per-team config, stored in team's own workspace)
  -> Created by assistant via SDK tools -> root's orchestrator
  -> Lives at e.g. .run/workspace/teams/team-a/team.yaml
  -> Contains: TID, leader_aid, agents (with AIDs, provider preset refs),
     MCP servers, env vars (no inline providers -- agents reference global presets)

<workspace>/.claude/agents/<name>.md (agent definition files)
  -> YAML frontmatter (name, description, optional model, tools)
  -> Followed by optional free-form content
  -> Written to team workspace by the orchestrator

<workspace>/.claude/skills/<name>/SKILL.md (skill definition files)
  -> YAML frontmatter (name, description, optional argumentHint, allowedTools, model)
  -> Followed by the skill body/instructions
  -> Written to team workspace by the orchestrator
```

### Runtime Data (Drizzle ORM + SQLite, root-only)
```
Messages    -> stored on receive from channels, queried for conversation context
Tasks       -> created on dispatch, DAG tracking, dependencies, status
TaskResults -> stored on completion, linked to tasks
LogEntries  -> ALL actions with ALL parameters, auto-archived on size threshold
              (non-root containers stream log events to root via WS)
Sessions    -> per-agent session IDs for resume
```

### Org Chart Data (derived from configs, cached in memory at root)
```
Agent Registry:
  - AID -> agent config (definition file, skills, provider)
  - AID -> home team (which container the agent runs in)
  - AID -> led teams (which teams this agent leads)

Team Registry:
  - TID -> team config
  - TID -> container ID / WebSocket connection
  - TID -> member AIDs
  - TID -> lead AID
  - TID -> parent team
  - TID -> nested workspace path (e.g. .run/workspace/teams/team-a/)
  - slug -> TID (workspace lookups use slug)
```

## Database

SQLite (WAL mode) via Drizzle ORM. Single writer in root container only.

See [[Database Schema]] for table definitions, task status enums, and system limits.

## Agent Autonomy

Agents operate autonomously through three mechanisms:
- **[[Proactive Behavior]]** — Orchestrator-driven periodic checks via PROACTIVE.md files
- **[[Agent Memory]]** — Per-agent persistent memory (workspace files + SQLite index)
- **[[Trigger System]]** — Cron schedules, webhooks, channel events, and task completion triggers

### Loop Prevention

The orchestrator (infrastructure code, not an agent) monitors behavioral patterns to detect and break loops (see [Decision 69](Architecture-Decisions#decision-69-loop-prevention-via-orchestrator-level-rate-limiting)). This is complementary to the static limits above (`max_depth`, `max_teams`, etc.).

| Loop Type | Detection | Response |
|-----------|-----------|----------|
| Retry loop | `max_retries` per task exceeded | Task fails terminal, escalated to lead |
| Team spawn loop | `create_team` calls per agent exceed `max_team_creates_per_minute` (default 5) | Action rejected with `RATE_LIMIT_EXCEEDED` error |
| Task flood | `dispatch_task` calls per agent exceed `max_task_dispatches_per_minute` (default 30) | Action rejected with `RATE_LIMIT_EXCEEDED` error |
| Circular escalation | Same correlation ID exceeds `max_escalation_hops` (default 10) | Cycle broken, escalated directly to user |
| Stuck agent | Heartbeat shows same task beyond agent timeout | SDK instance killed (SIGTERM → SIGKILL) |

**Anomaly notification flow:**

```
Orchestrator detects anomaly (loop, rate exceeded, stuck agent)
  ↓
Orchestrator pauses the offending agent/team
  ↓
Orchestrator notifies main assistant via existing dispatch mechanism
  ↓
Main assistant decides:
  ├── Restart the agent
  ├── Kill the team
  └── Escalate to user (via messaging channel)
```

The orchestrator does cheap, constant monitoring (in-memory counters). The main assistant does expensive, occasional reasoning (only invoked when an anomaly is detected).

**Rate limit configuration** (under `limits:` in `openhive.yaml`):

| Limit | Default | Description |
|-------|---------|-------------|
| `max_team_creates_per_minute` | 5 | Maximum `create_team` calls per agent per minute |
| `max_task_dispatches_per_minute` | 30 | Maximum `dispatch_task` calls per agent per minute |
| `max_escalation_hops` | 10 | Maximum hops for a single escalation chain before breaking |

## Container Infrastructure

See [[Docker and Containers]] for Docker network topology, workspace layout, and container mount points.

## Source Code Layout

```
openhive/
+-- backend/                          # Unified TypeScript codebase (runs in all containers)
|   +-- src/
|   |   +-- index.ts                  # Entry point (checks OPENHIVE_IS_ROOT for startup behavior)
|   |   +-- api/                      # REST API handlers (Fastify) [root-only]
|   |   +-- channel/                  # Discord, WhatsApp, API, CLI adapters [root-only]
|   |   +-- config/                   # YAML config management
|   |   +-- container/                # Docker container lifecycle (dockerode) [root-only]
|   |   +-- crypto/                   # AES-256-GCM key encryption
|   |   +-- domain/                   # Domain types, errors, enums
|   |   +-- event/                    # Event bus (pub/sub)
|   |   +-- executor/                 # Agent executor (one per agent, wraps SDK query)
|   |   +-- logging/                  # DB-backed structured logging [root], stdout [non-root]
|   |   +-- orchestrator/             # Unified orchestrator, task dispatch, agent/skill files
|   |   +-- store/                    # Drizzle ORM + SQLite layer [root-only]
|   |   +-- ws/                       # WebSocket hub [root] + WS client [non-root]
|   +-- package.json
|   +-- tsconfig.json
|   +-- vitest.config.ts
+-- web/                              # React SPA (monitoring + config)
+-- main-assistant/                   # Main assistant static template (git-tracked, baked into Docker image)
|   +-- CLAUDE.md                    # Main assistant system prompt and skill index
|   +-- .claude/
|   |   +-- settings.json           # Allowed tools config
|   |   +-- skills/                 # 28 built-in SKILL.md files (copied into team workspaces)
|   |       +-- create-team/
|   |       |   +-- SKILL.md
|   |       +-- dispatch-task/
|   |       |   +-- SKILL.md
|   |       +-- ...                  # (28 skill directories total)
|   +-- work/                        # Empty work directory template
+-- deployments/
|   +-- Dockerfile                    # Single image (unified codebase + web SPA)
|   +-- docker-compose.yml
+-- data/
|   +-- openhive.yaml                # Master config
|   +-- providers.yaml               # Global AI provider presets
+-- .run/                            # Runtime state (gitignored)
|   +-- workspace/                   # Root workspace (→ /app/workspace in root container)
|       +-- openhive.db              # SQLite DB (root only)
|       +-- CLAUDE.md
|       +-- .claude/
|       |   +-- settings.json
|       |   +-- agents/
|       |   |   +-- <name>.md
|       |   +-- skills/
|       |       +-- <name>/
|       |           +-- SKILL.md
|       +-- work/
|       |   +-- tasks/
|       +-- teams/                   # Child team workspaces (recursive)
|           +-- <team-slug>/
|               +-- team.yaml
|               +-- CLAUDE.md
|               +-- .claude/
|               +-- work/tasks/
|               +-- teams/           # Grandchild teams (recursive)
+-- package.json
+-- README.md
```
