# OpenHive - Docker & Containers

## Overview

OpenHive uses a single Docker image (`openhive`) for all containers. The root container (`OPENHIVE_IS_ROOT=true`) has access to the Docker socket and is the single authority for all container lifecycle operations. Non-root containers run the same unified orchestrator code but without Docker, DB, REST API, or channel capabilities. All containers connect to root via WebSocket.

## Container Spawning Flow

Only the root container has access to the Docker socket. Any team's leader can create child teams, but the spawning flow always goes through root:

1. Team lead (in any container) calls SDK tool: `create_team({name: "sub-team", ...})`
2. Orchestrator forwards `tool_call` via WebSocket to root
3. Root's orchestrator:
   a. Creates team config (`team.yaml`) in nested workspace
   b. Scaffolds workspace directory under parent: `.run/workspace/teams/<parent>/teams/<new-team>/`
   c. Spawns Docker container via dockerode
   d. Mounts nested workspace path -> `/app/workspace` (fixed path inside container)
   e. Updates org chart (TID, lead AID, parent team)
4. New container connects to root via WS (`?team=<tid>&token=<token>`), authenticated at upgrade handshake
5. Root sends `container_init` with agent configs, secrets, providers

Root's orchestrator is the single authority for all Docker API calls. No other container calls Docker directly. This ensures the org chart stays consistent and all container creation is logged.

```mermaid
sequenceDiagram
    participant TL as Team Lead (any container)
    participant WS as WebSocket
    participant Root as Root Orchestrator
    participant Docker as Docker API
    participant NC as New Container

    TL->>WS: tool_call: create_team(slug, leaderAID, purpose)
    WS->>Root: Forward tool_call
    Root->>Root: Scaffold workspace under parent teams/ dir
    Root->>Root: Write team.yaml
    Root->>Docker: Create + start container (mount workspace)
    Docker-->>Root: Container ID
    NC->>Root: WS connect (?team=tid&token=token)
    Root->>NC: container_init (agents, secrets, providers, MCP servers)
    NC->>NC: Start agent SDK instances
    NC-->>Root: ready
    Root->>Root: Update org chart
    Root-->>WS: tool_result: {teamSlug, status: operational}
    WS-->>TL: Tool result returned
```

## `create_team` Blocking Flow

The `create_team` tool is a **blocking call** that returns only when the team is fully staffed and operational. The team lead -- not the caller -- decides what agents the team needs based on the `purpose` parameter:

```
Caller (main assistant or team lead)
  |
  +-- create_agent(lead-name, scope) -> AID returned
  |
  +-- create_team(slug, leaderAID, purpose)  <- BLOCKING
  |     |
  |     |  1. Root scaffolds workspace under parent's teams/ dir
  |     |  2. Root spawns container, mounts workspace at /app/workspace
  |     |  3. Team lead receives purpose via task dispatch
  |     |  4. Team lead creates member agents:
  |     |     +-- create_agent(researcher) -> .claude/agents/researcher.md
  |     |     +-- create_agent(planner)    -> .claude/agents/planner.md
  |     |     +-- create_agent(developer)  -> .claude/agents/developer.md
  |     |     +-- create_agent(tester)     -> .claude/agents/tester.md
  |     |  5. Each agent -> org_chart_update -> root
  |     |  6. Container starts all agent SDK instances
  |     |  7. Returns: team ready
  |     |
  |     -> { teamSlug, members: [...], status: "operational" }
  |
  +-- dispatch_task(slug, prompt) -> team already staffed, work begins immediately
```

The team lead is the **architect of its own team**. It analyzes the purpose and creates purpose-built agents with detailed definition files (scope, constraints, focus areas, expected outputs). This call may take 30-60 seconds as agents are created and started.

> **Timeout:** The `create_team` tool blocks for up to `team_creation_timeout_ms` (default: 120 seconds, configurable in `openhive.yaml`). This covers container startup, workspace scaffolding, agent initialization, and MCP server connections.

```mermaid
sequenceDiagram
    participant Caller as Caller (Assistant / Lead)
    participant Root as Root Orchestrator
    participant Docker as Docker API
    participant Cont as Team Container
    participant Lead as Team Lead (in Caller's container)

    Caller->>Root: create_agent(lead-name, scope)
    Root-->>Caller: AID returned

    Caller->>Root: create_team(slug, leaderAID, purpose) [BLOCKING]
    Root->>Root: Scaffold workspace
    Root->>Docker: Spawn container (mount workspace)
    Docker-->>Root: Container started
    Cont->>Root: WS connect
    Root->>Cont: container_init
    Root->>Lead: task_dispatch (purpose)

    Lead->>Root: create_agent(researcher)
    Root->>Root: Write .claude/agents/researcher.md
    Lead->>Root: create_agent(planner)
    Root->>Root: Write .claude/agents/planner.md
    Lead->>Root: create_agent(developer)
    Root->>Root: Write .claude/agents/developer.md

    Root->>Cont: agent_added (for each)
    Cont->>Cont: Start SDK instances
    Cont->>Root: org_chart_update (agent_added, x3)
    Root->>Root: Update org chart + log to DB

    Root-->>Caller: {teamSlug, members: [...], status: operational}
    Caller->>Root: dispatch_task(slug, prompt)
```

## Container Path Contracts

Every container (root and non-root) uses fixed internal paths -- no path-awareness needed in orchestrator code:

| Path | Purpose |
|------|---------|
| `/app/workspace` | Team's workspace root (bind-mounted from host) |
| `/app/workspace/team.yaml` | Team config |
| `/app/workspace/.claude/` | Agent defs, skills, settings |
| `/app/workspace/teams/` | Child team workspaces |
| `/app/workspace/work/tasks/` | Task-scoped working directories |
| `/app/data` | Root only -- data directory |

Mount mapping by container type:

| Container | Host Path | Container Path |
|-----------|-----------|----------------|
| Root | `.run/workspace/` | `/app/workspace` |
| Root | `data/` | `/app/data` |
| Child of root | `.run/workspace/teams/<slug>/` | `/app/workspace` |
| Deeper child | parent's workspace `teams/<slug>/` (host-resolved) | `/app/workspace` |

- `/app/workspace` is the team workspace in every container
- `/app/data` is the config data directory -- root mounts host `data/` here; non-root containers receive config via `container_init` WS message (not volume mount)
- SQLite DB lives at `/app/workspace/openhive.db` (root container only)
- The fixed path contract means the same orchestrator code works identically in every container without path resolution logic

See [[Configuration Schemas#workspace-path-resolution]] for details on how paths are resolved.

## Workspace Persistence

Host-side workspace directories (`.run/workspace/teams/<slug>/`) persist across container stop, restart, and removal because they are bind-mounted from the host filesystem. When a container is removed and recreated (e.g., during team restart), it receives a fresh filesystem but the same workspace data via the bind mount.

Container-internal state -- process logs, temporary files, SDK caches outside `/app/workspace` -- is ephemeral and lost on container removal. All durable state (task work directories, agent definitions, skill files, team config) lives within `/app/workspace` and is therefore persistent.

## Docker Network

Hub-and-spoke topology with ICC disabled (see [[Design Rules#inv-03]]):

```
openhive-network (bridge, ICC disabled)
  |
  +-- openhive (root container: OPENHIVE_IS_ROOT=true, host port 8080)
  +-- team-a (non-root container, WS -> root)
  +-- team-b (non-root container, WS -> root)
  +-- team-a1 (non-root container, WS -> root)
  +-- ...
```

All non-root containers connect to the root container via WebSocket (`?team=<tid>&token=<token>`).
No direct container-to-container communication (ICC disabled on the bridge network).
Root's orchestrator is the single point of message routing, hierarchy enforcement, and container spawning.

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

## Workspace Layout

Workspaces are recursively nested under `.run/workspace/`. Each team's workspace lives inside its parent team's workspace, creating a tree that mirrors the team hierarchy:

```
.run/
+-- workspace/                           # Root workspace (-> /app/workspace in root container)
    +-- openhive.db                      # SQLite DB (root only)
    +-- archives/                        # Log archives (root only)
    +-- CLAUDE.md
    +-- .claude/
    |   +-- settings.json
    |   +-- agents/
    +-- work/tasks/
    +-- teams/
        +-- team-a/                      # Team A workspace
        |   +-- team.yaml
        |   +-- CLAUDE.md
        |   +-- .claude/agents/
        |   +-- work/tasks/
        |   +-- teams/
        |       +-- team-a1/             # Team A1 workspace (child of A)
        |           +-- team.yaml
        |           +-- CLAUDE.md
        |           +-- .claude/agents/
        |           +-- work/tasks/
        +-- team-b/                      # Team B workspace (sibling of A)
            +-- team.yaml
            +-- CLAUDE.md
            +-- .claude/agents/
            +-- work/tasks/
```

## Container Mount Points

- **Root container**: `.run/workspace/` -> `/app/workspace`, `data/` -> `/app/data`
- **Non-root container**: `<nested-workspace-path>` -> `/app/workspace` (fixed path inside every container)
  - Team A: `.run/workspace/teams/team-a/` -> `/app/workspace`
  - Team A1: `.run/workspace/teams/team-a/teams/team-a1/` -> `/app/workspace`
  - Team B: `.run/workspace/teams/team-b/` -> `/app/workspace`
- Parent teams can see child team files: Team A's container sees Team A1's workspace at `/app/workspace/teams/team-a1/`
- Sibling team files are NOT visible to each other (Team A cannot see Team B's workspace)

### Deletion Behavior (Cascading)

Workspace nesting makes deletion cascading and physical:

- **Delete team -> deletes its lead agent** (lead is owned by the team)
- **Delete lead agent -> deletes its team** (team can't exist without lead)
- **Physical cascade:** Deleting a team workspace directory physically removes all nested child team workspaces
- **Cascade warning:** User MUST be warned before deleting a team that has nested child teams
- **Reassignment feature:** Before deletion, team lead can be reassigned to another team to prevent cascade

---

See also: [[Architecture]], [[Configuration Schemas#workspace-path-resolution]], [[Design Rules#inv-05]], [[Design Rules#inv-03]]
