# OpenHive - Architecture

## System Overview

```
User (any channel: Discord, WhatsApp, email, social media, ...)
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│                   MASTER CONTAINER                            │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              GO BACKEND (PID 1)                          │ │
│  │                                                          │ │
│  │  ┌──────────────┐ ┌───────────────┐ ┌──────────────┐   │ │
│  │  │ Channel      │ │ Go            │ │ REST API     │   │ │
│  │  │ Router       │ │ Orchestrator  │ │ Server       │   │ │
│  │  │ (extensible  │ │               │ │ (Web Portal  │   │ │
│  │  │  interface)  │ │ Routes ALL    │ │  + Internal  │   │ │
│  │  │              │ │ inter-agent   │ │  API)        │   │ │
│  │  │ Discord,     │ │ messages via  │ │              │   │ │
│  │  │ WhatsApp,    │ │ WebSocket.    │ │ + WebSocket  │   │ │
│  │  │ email, ...   │ │ Enforces      │ │   (portal)   │   │ │
│  │  │              │ │ hierarchy.    │ │              │   │ │
│  │  └──────┬───────┘ └───────┬───────┘ └──────┬──────┘   │ │
│  │         │                 │                │           │ │
│  │  ┌──────┴───────┐ ┌──────┴───────┐ ┌──────┴────────┐  │ │
│  │  │ Message      │ │ Container    │ │ Config        │  │ │
│  │  │ Store        │ │ Manager      │ │ Manager       │  │ │
│  │  │ (GORM/       │ │ (Docker SDK) │ │ (YAML files)  │  │ │
│  │  │  SQLite)     │ │              │ │               │  │ │
│  │  └──────────────┘ └──────────────┘ └───────────────┘  │ │
│  │                                                          │ │
│  │  ┌────────────────────────────────────────────────┐     │ │
│  │  │ GORM/SQLite: messages, tasks, logs, sessions   │     │ │
│  │  └────────────────────────────────────────────────┘     │ │
│  │                                                          │ │
│  │  ┌──────────┐ ┌────────────┐ ┌────────────────────┐    │ │
│  │  │ Crypto   │ │ Event Bus  │ │ Logging            │    │ │
│  │  │ (AES-256 │ │ (pub/sub   │ │ (DB + stdout,      │    │ │
│  │  │  -GCM)   │ │  + WS)     │ │  auto-archive)     │    │ │
│  │  └──────────┘ └────────────┘ └────────────────────┘    │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │         NODE.JS ORCHESTRATOR (child process)             │ │
│  │              ↕ WS (localhost)                             │ │
│  │                                                          │ │
│  │  ┌───────────┐ ┌────────────┐ ┌────────────┐           │ │
│  │  │ Main Asst │ │ Team A     │ │ Team B     │           │ │
│  │  │ (SDK)     │ │ Lead (SDK) │ │ Lead (SDK) │           │ │
│  │  └───────────┘ └────────────┘ └────────────┘           │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  /workspace/ (nested: own work + child team workspaces)       │
│  /config/                                                     │
└──────────────────────────────┬───────────────────────────────┘
                               │
                          Docker API (socket)
                               │
              ┌────────────────┼────────────────────┐
              │                │                    │
      ┌───────▼───────┐ ┌─────▼──────────┐ ┌───────▼──────┐
      │ Team A        │ │ Team B         │ │ Team A1      │
      │ Container     │ │ Container      │ │ Container    │
      │               │ │                │ │              │
      │ ┌────────────┐│ │ ┌────────────┐ │ │ ┌──────────┐ │
      │ │ Container  ││ │ │ Container  │ │ │ │ Contain. │ │
      │ │ Orch.      ││ │ │ Orch.      │ │ │ │ Orch.    │ │
      │ │ (Node.js)  ││ │ │ (Node.js)  │ │ │ │ (Node)   │ │
      │ │    ↕ WS    ││ │ │    ↕ WS    │ │ │ │   ↕ WS   │ │
      │ │            ││ │ │            │ │ │ │          │ │
      │ │ ┌────────┐ ││ │ │ ┌────────┐ │ │ │ │┌────────┐│ │
      │ │ │Agt-1   │ ││ │ │ │Agt-4   │ │ │ │ ││Agt-6   ││ │
      │ │ │(member)│ ││ │ │ │(member)│ │ │ │ ││(member)││ │
      │ │ └────────┘ ││ │ │ └────────┘ │ │ │ │└────────┘│ │
      │ │ ┌────────┐ ││ │ │ ┌────────┐ │ │ │ │┌────────┐│ │
      │ │ │Agt-2   │ ││ │ │ │Agt-5   │ │ │ │ ││Agt-7   ││ │
      │ │ │(member)│ ││ │ │ │(member)│ │ │ │ ││(member)││ │
      │ │ └────────┘ ││ │ │ └────────┘ │ │ │ │└────────┘│ │
      │ │ ┌────────┐ ││ │ └────────────┘ │ │ └──────────┘ │
      │ │ │Agt-3   │ ││ │                │ │              │
      │ │ │(member ││ │ │  /workspace/   │ │  /workspace/  │
      │ │ │+leads  │ ││ │  /config/      │ │  /config/     │
      │ │ │Team A1)│ ││ │  /skills/      │ │  /skills/     │
      │ │ └────────┘ ││ └────────────────┘ └──────────────┘
      │ └────────────┘│
      │               │
      │  /workspace/  │
      │  /config/     │
      └───────────────┘

  ↕ WS = WebSocket connection to Go backend
```

**Key: Master container = Go backend + main assistant orchestrator (same container).**
- Go backend is PID 1, spawns Node.js orchestrator as child process
- Node.js orchestrator connects to Go via localhost WebSocket (same protocol as remote containers)
- Team lead is ALWAYS in the parent container

## Two Images

```
Team Image (openhive-team):
  Base: node:22-bookworm-slim
  + Python 3 + pip + uvx (for MCP servers)
  + Compiled JS only (no source code):
    orchestrator.js, agent-executor.js, tool-bridge.js, heartbeat.js
  + Production node_modules (Claude Agent SDK, ws, etc.)

Master Image (openhive):
  Base: openhive-team (extends team image)
  + Go binary (statically compiled) → /usr/local/bin/openhive
  + React SPA embedded in Go binary via //go:embed
  → Go is PID 1, spawns Node.js orchestrator as child process
```

Both images are MCP-capable (Node.js + Python pre-installed for 3rd-party MCP servers).
Containers contain ONLY compiled code — no TypeScript source, no Go source.

## Communication: WebSocket

All Go backend ↔ container communication uses **WebSocket** — one persistent bidirectional connection per container.

```
Container startup → opens WS to ws://openhive:8080/ws/container?team=<id>
                     (master container uses ws://localhost:8080/ws/container?team=main)
Go sends init config (agents, secrets, providers, MCP servers) as first message
Then: bidirectional JSON message flow

Go → Container:  task_dispatch, tool_result, shutdown
Container → Go:  ready, heartbeat, task_result, escalation, tool_call
```

All messages are verbose by default — full detail for debugging, logging, and UI display.
No stdin/stdout marker parsing. No file-based IPC. No polling. See [[WebSocket Protocol]] for full protocol spec.

## Two-Layer Orchestration

### Go Orchestrator (Go backend)
| Responsibility | Detail |
|---------------|--------|
| Inter-container routing | Routes ALL messages between containers via WebSocket |
| Hierarchy enforcement | Agents can only communicate with authorized peers per org chart |
| Task state tracking | Global task DAG, status, dependencies, results |
| Container lifecycle | Start, stop, health check, cleanup via Docker SDK |
| Org chart management | Agent-to-team mapping, AID registry, authorization map |
| Heartbeat monitoring | Track agent status, detect timeouts, flag stuck agents |
| SDK tool handler | Processes tool_call messages from main assistant / team leads |
| File transfer | Copies files between team workspaces on task dispatch (logged) |
| Logging | All actions logged verbosely to DB |

### Container Orchestrator (Node.js, inside each container)
| Responsibility | Detail |
|---------------|--------|
| WebSocket client | Maintains connection to Go backend, handles reconnection |
| Agent lifecycle | Spawn, track, stop Claude Agent SDK instances |
| MCP server lifecycle | Start/stop 3rd-party MCP server processes, connect to agent SDK instances |
| Local message routing | Route task dispatches from Go backend to correct agent |
| SDK tool bridge | Intercept agent tool calls, forward to Go backend via WS, return results |
| Heartbeat sender | Every 30s, report full verbose agent status (idle/busy/error + current activity) |
| Result collection | Gather agent results, send back through WebSocket |

The container orchestrator is **infrastructure code, NOT an agent**.

## Component Responsibilities

### Go Backend (PID 1 in Master Container)
| Component | Responsibility |
|-----------|---------------|
| Channel Router | Extensible channel adapters (Discord, WhatsApp, email, any), message routing, trigger detection |
| Go Orchestrator | Routes all inter-container messages via WebSocket, enforces hierarchy, task dispatch and aggregation |
| Container Manager | Docker lifecycle (create, start, stop, health, cleanup) |
| Config Manager | Load/save/validate/watch YAML config files (master + per-team) |
| REST API Server | Web portal API + internal API |
| Message Store | GORM/SQLite persistence for messages, tasks, logs, sessions |
| Event Bus | In-memory pub/sub, relayed to WebSocket for web portal |
| Logging | DB-backed verbose logging with auto-archive |
| Crypto | API key encryption/decryption (AES-256-GCM) |
| Org Chart Manager | Agent registry (AIDs), team-agent mapping, authorization |
| File Transfer | Copy files between workspaces on cross-team task dispatch (logged) |

### Container (Node.js)
| Component | Responsibility |
|-----------|---------------|
| Container Orchestrator | WebSocket client, manages multiple Agent SDK instances, routes messages |
| Agent SDK Instances | One per agent — separate SDK `query()` calls, independently trackable |
| SDK Tool Bridge | Forwards agent tool calls to Go backend via WebSocket, returns results |
| Heartbeat | Reports full verbose agent status every 30 seconds |
| MCP Server Manager | Starts/stops 3rd-party MCP server processes configured in team.yaml |

Tools are **SDK custom tools** — registered with the Claude Agent SDK, handled by the container orchestrator, forwarded to Go backend via WebSocket.
3rd-party **MCP servers** can be configured per-team for additional capabilities (GitHub, databases, etc.).

### React Web Portal
| Component | Responsibility |
|-----------|---------------|
| Log Viewer | Query and display DB-backed logs with filters |
| Team Visualizer | Org chart tree view — brief status per node, click for full detail |
| Task Monitor | Real-time task status, DAG view, agent activity (from heartbeats) |
| Config Editor | Edit openhive.yaml and team.yaml files |
| Settings | System status, channel status, master key unlock |

## Communication Patterns

### User → Main Assistant (via any channel)
```
1. User sends message via Discord/WhatsApp/email/etc.
2. Go channel adapter stores message in DB
3. Channel router checks trigger pattern
4. Go orchestrator sends task_dispatch via WebSocket to main assistant (localhost)
5. Container orchestrator routes to main assistant agent SDK instance
6. Agent processes, produces response
7. Response sent as task_result via WebSocket to Go backend
8. Go backend sends response to user via same channel
```

### Main Assistant → Team (task dispatch via SDK tool)
```
1. Main assistant agent calls SDK tool: dispatch_task({team: "Team A", task: "..."})
2. Container orchestrator intercepts tool call
3. Sends tool_call message via WebSocket to Go backend (localhost)
4. Go orchestrator validates authorization
5. Go ensures Team A container is running
6. Go sends task_dispatch via WebSocket to Team A container
7. Team A container orchestrator routes to team member agents
8. Members execute work as separate SDK instances
9. Results flow back via WebSocket: container → Go → main assistant orchestrator
10. SDK tool returns result to main assistant agent
```

### Cross-Container Communication (Team A lead dispatches to Team A)
```
Team A lead lives in Master container (alongside main assistant).

1. Team A lead receives task from main assistant (same container, routed by container orch)
2. Team A lead decomposes into subtasks
3. Team A lead calls SDK tool: dispatch_subtask({aid: "agt-002", task: "..."})
4. Container orchestrator → WebSocket (localhost) → Go orchestrator
5. Go validates: Team A lead is authorized to dispatch to agt-002 (Team A member)
6. Go → WebSocket → Team A container
7. Team A container orchestrator spawns agt-002 SDK instance
8. agt-002 completes work → result via WebSocket → Go → Master container → Team A lead
```

### Cross-Team File Transfer (newsletter example)
```
1. Main assistant dispatches to News Team: "Summarize AI news"
   Go creates task-002, News Team works in /workspace/work/tasks/task-002/

2. News Team creates newsletter-2026-03-01.md in its task folder

3. task_result returns with files_created: ["work/tasks/task-002/newsletter-2026-03-01.md"]

4. Main assistant dispatches to Email Team: "Send this newsletter"
   Go creates task-003

5. Go backend COPIES file from News Team workspace to Email Team workspace:
   FROM: .../news-team/work/tasks/task-002/newsletter-2026-03-01.md
   TO:   .../email-team/work/tasks/task-003/newsletter-2026-03-01.md
   (copy action logged verbosely)

6. Email Team reads file from its own workspace, sends email
```

### Escalation (bottom-up)
```
1. Team A Agent-2 encounters issue beyond scope
2. Agent-2 → container orch → WebSocket → Go orchestrator
3. Go routes escalation to Team A lead (in Master container)
4. Team A lead evaluates — if within knowledge, decides
5. If not: Team A lead → escalation → Go → Main Assistant agent
6. If main assistant can't resolve: → channel → User
7. User responds → flows back down the same chain
```

## Team Lead Placement (FIXED, not flexible)

Team lead ALWAYS lives in the **parent container**:

```
Master Container:
  ├── Go Backend (PID 1)
  ├── Node.js Orchestrator (child process)
  │     ├── Main Assistant (agent)
  │     ├── Team A Lead (agent)      ← leads Team A, runs here
  │     └── Team B Lead (agent)      ← leads Team B, runs here

Team A Container:
  ├── Agent-1 (member)
  ├── Agent-2 (member)
  └── Agent-3 (member, leads Team A1)  ← also leads child team

Team A1 Container:
  ├── Agent-4 (member)
  └── Agent-5 (member)
```

## Deletion Behavior (Bi-directional)

- **Delete team → deletes its lead agent** (lead is owned by the team)
- **Delete lead agent → deletes its team** (team can't exist without lead)
- **Cascade warning:** If a team has members who lead sub-teams, deleting the team cascades to those sub-teams. User MUST be warned.
- **Reassignment feature:** Before deletion, team lead can be reassigned to another team to prevent cascade.

## Data Flow

### Configuration Data (YAML files + agent definition files)
```
openhive.yaml (master config)
  → Read by Go backend at startup
  → Hot-reloaded on file change
  → Contains: system settings, main assistant config, channel configs

data/teams/<name>/team.yaml (per-team config)
  → Created by assistant via SDK tools → Go backend
  → Contains: TID, agents (with AIDs, provider preset refs), MCP servers, env vars (no inline providers — agents reference global presets)
  → No team role_definition (covered by lead agent's role)

data/teams/<name>/agents/<agent-name>.role.md (agent role definition)
  → Can be thousands of lines
  → Mounted read-only in container

data/teams/<name>/agents/<agent-name>.prompt.md (agent system prompt)
  → Can be thousands of lines
  → Mounted read-only in container

data/teams/<name>/skills/ (per-team skills)
  → Team-specific skill definitions
  → Skills specify model tier (haiku/sonnet/opus)
  → Mounted read-only in container
```

### Runtime Data (GORM/SQLite)
```
Messages    → stored on receive from channels, queried for conversation context
Tasks       → created on dispatch, DAG tracking, dependencies, status
TaskResults → stored on completion, linked to tasks
TaskEvents  → audit log of all task state transitions
LogEntries  → ALL actions with ALL parameters, auto-archived on size threshold
Sessions    → per-agent session IDs for resume
```

### Org Chart Data (derived from configs, cached in memory)
```
Agent Registry:
  - AID → agent config (role file, prompt file, skills, provider)
  - AID → home team (which container the agent runs in)
  - AID → led teams (which teams this agent leads)

Team Registry:
  - Team ID → team config
  - Team ID → container ID / WebSocket connection
  - Team ID → member AIDs
  - Team ID → lead AID
  - Team ID → parent team
  - Team name → Team ID (user-facing names mapped to IDs)
```

## Docker Network

```
openhive-network (bridge)
  │
  ├── openhive (master container: Go backend + main assistant, host port 8080)
  ├── openhive-team-alpha (team container)
  ├── openhive-team-beta (team container)
  └── ...
```

All team containers connect to master container via WebSocket.
Master container's Node.js orchestrator connects via localhost WebSocket.
No direct container-to-container communication.
Go backend is the single point of message routing and hierarchy enforcement.

## Workspace Layout (Nested, Mirrors Team Hierarchy)

Workspaces are nested so parent teams can see child team files:

```
data/workspaces/
└── main-assistant/                           # Master container workspace
    ├── work/                                 # Assistant's own files
    │   └── tasks/
    │       └── task-001/                     # Per-task folders (no collisions)
    └── teams/
        ├── news-team/                        # News Team workspace
        │   ├── work/
        │   │   └── tasks/
        │   │       └── task-002/
        │   │           └── newsletter.md     # Created by agent
        │   └── teams/                        # Sub-team workspaces (if any)
        │       └── scraper-team/
        │           └── work/
        │               └── tasks/
        └── email-team/                       # Email Team workspace
            └── work/
                └── tasks/
                    └── task-003/
                        └── newsletter.md     # COPIED here by Go backend
```

Container mount points:
- **Master container**: `data/workspaces/main-assistant/` → `/workspace/` (read-write)
  - Can see: own files + all child team workspaces
  - Parent workspace access is primarily for reading child team outputs; agents should write to their own `work/tasks/` folders
- **Team A container**: `data/workspaces/main-assistant/teams/team-a/` → `/workspace/` (read-write)
  - Can see: own files + sub-team workspaces
- Files never cross sibling boundaries directly — Go backend copies on dispatch

## Source Code Layout

```
/app/openhive/                        # Project root (source code)
  ├── cmd/openhive/main.go
  ├── internal/                       # Go packages
  │   ├── api/                        # REST API handlers
  │   ├── channel/                    # Channel adapters (extensible)
  │   ├── config/                     # Config file management
  │   ├── container/                  # Docker container management
  │   ├── crypto/                     # Key encryption
  │   ├── domain/                     # Domain types (User, Agent, Team)
  │   ├── event/                      # Event bus
  │   ├── logging/                    # Structured logging & DB logger
  │   ├── orchestrator/               # Go orchestrator (inter-container routing)
  │   ├── ws/                         # WebSocket hub
  │   └── store/                      # GORM database layer
  ├── agent-runner/                   # Node.js container code (TypeScript source)
  │   ├── src/
  │   │   ├── orchestrator.ts         # Container orchestrator (WS client, manages agents)
  │   │   ├── agent-executor.ts       # Claude Agent SDK wrapper (one per agent)
  │   │   ├── tool-bridge.ts          # Forwards SDK tool calls to Go backend via WS
  │   │   ├── heartbeat.ts            # Periodic status reporting
  │   │   ├── mcp-manager.ts          # Starts/stops 3rd-party MCP server processes
  │   │   └── types.ts
  │   ├── package.json
  │   ├── bun.lockb
  │   └── tsconfig.json
  ├── web/                            # React SPA
  ├── deployments/
  │   ├── Dockerfile.team             # Team container image (Node.js + Python)
  │   ├── Dockerfile.master           # Master image (extends team + Go binary)
  │   └── docker-compose.yml
  ├── Makefile
  ├── go.mod
  └── openhive.yaml                   # Default master config

./data/                               # Runtime data (mounted volume)
  ├── openhive.yaml                   # Master config
  ├── openhive.db                     # SQLite database
  ├── assistant.role.md               # Main assistant role definition
  ├── assistant.prompt.md             # Main assistant system prompt
  ├── providers.yaml                  # Global AI provider presets
  ├── agents/                         # Top-level agent definition files (root team leads)
  │   ├── backend-manager.role.md
  │   ├── backend-manager.prompt.md
  │   ├── frontend-manager.role.md
  │   └── frontend-manager.prompt.md
  ├── archives/                       # Archived log files
  ├── whatsapp/                       # WhatsApp session store
  ├── workspaces/                     # Nested workspace tree (see above)
  │   └── main-assistant/
  │       ├── work/
  │       └── teams/
  │           ├── backend-team/
  │           └── ...
  └── teams/                          # Team configs
      ├── backend-team/
      │   ├── team.yaml               # Team config (agents, MCP servers, env vars)
      │   ├── agents/                  # Agent definition files (members only, lead is in parent)
      │   │   ├── backend-dev-1.role.md
      │   │   ├── backend-dev-1.prompt.md
      │   │   ├── backend-dev-2.role.md
      │   │   └── backend-dev-2.prompt.md
      │   ├── skills/                  # Team-specific skills
      │   │   ├── go_development.yaml
      │   │   └── code_review.yaml
      │   └── CLAUDE.md               # Team memory
      └── ...
```
