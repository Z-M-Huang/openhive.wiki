# OpenHive - Vision

## What Is OpenHive

OpenHive is a personal AI agent orchestration platform. Users interact with a **main assistant** via any messaging channel (Discord, WhatsApp, email, social media, etc.). The assistant dynamically creates hierarchical teams of AI agents that collaborate on tasks. Each team runs in an isolated Docker container with multiple Claude Agent SDK instances. A unified orchestrator runs identically in every container. The root container (`OPENHIVE_IS_ROOT=true`) additionally manages messaging channels, database, REST API, and web portal.

**The entire system is recursive and nested.** The same orchestration pattern applies at every level -- any team can create child teams, which can create their own child teams, to arbitrary depth. There is no special handling at any level; the root team and the deepest nested team follow identical patterns.

**Inspired by:**
- **NanoClaw** (`/app/nanoclaw`) - conversational agent creation, messaging platform integration, container isolation
- **dev-buddy** (`/app/vcp/plugins/dev-buddy`) - multi-AI provider configuration, pipeline orchestration, task-based enforcement

## Three Core Definitions

Everything in OpenHive reduces to three concepts:

The following diagram shows how the three core concepts relate to each other:

```mermaid
graph TB
    User["User\n(external, highest privilege)"]
    MA["Main Assistant\n(Agent)"]
    TLA["Team A Lead\n(Agent)"]
    TLB["Team B Lead\n(Agent)"]
    M1["Member 1\n(Agent)"]
    M2["Member 2\n(Agent)"]
    M3["Member 3\n(Agent)"]
    M4["Member 4\n(Agent)"]

    TeamA["Team A\n(Docker Container)"]
    TeamB["Team B\n(Docker Container)"]

    User -- "gives work via\nmessaging channel" --> MA
    MA -- "dispatches tasks" --> TLA
    MA -- "dispatches tasks" --> TLB
    TLA -. "leads" .-> TeamA
    TLB -. "leads" .-> TeamB
    TeamA --- M1
    TeamA --- M2
    TeamB --- M3
    TeamB --- M4

    style User fill:#e8f5e9,stroke:#2e7d32
    style MA fill:#e3f2fd,stroke:#1565c0
    style TLA fill:#e3f2fd,stroke:#1565c0
    style TLB fill:#e3f2fd,stroke:#1565c0
    style M1 fill:#e3f2fd,stroke:#1565c0
    style M2 fill:#e3f2fd,stroke:#1565c0
    style M3 fill:#e3f2fd,stroke:#1565c0
    style M4 fill:#e3f2fd,stroke:#1565c0
    style TeamA fill:#fff3e0,stroke:#e65100
    style TeamB fill:#fff3e0,stroke:#e65100
```

### 1. User
- The person who installs and uses the application
- Interacts via any messaging channel (Discord, WhatsApp, email, social media -- extensible)
- Effectively the "team lead" of the root level -- the user gives work to the main assistant
- Highest privilege: can override anything
- NOT containerized -- the user is external to the system

### 2. Agent
- A **Claude Agent SDK instance** -- a standalone process
- Every AI entity is an agent: the main assistant, team leads, team members -- all are SDK instances
- Each agent has:
  - **AID** (Agent ID) -- globally unique identifier (e.g. `aid-weatherbot-abc12345`)
  - **Definition file** -- a single `.claude/agents/<name>.md` file with YAML frontmatter (`name`, `description`, optional `model`, `tools`) plus free-form content
  - **Provider config** -- which AI provider/model/API key to use
  - **Model tier** -- haiku, sonnet, or opus (mapped to actual model names by provider)
  - **Skills** -- what tools and capabilities it has (team-specific, each skill specifies a model tier)
  - **Timeout** -- max minutes per task (default 30, safety cap max_turns=200)
- An agent can be a **team lead** (decomposes work, dispatches to team, doesn't do actual work)
- An agent can be a **team member** (does actual work)
- An agent can be **both** -- member of Team A and lead of Team B simultaneously
- When an agent is a team lead, it does NOT do the work itself -- it dispatches to team members

### 3. Team
- A **group of agents** with a designated team lead
- Each team runs in its own isolated Docker container (members run here)
- Team lead ALWAYS runs in the **parent container** (fixed placement, not flexible)
- Inside the container: an **orchestrator** (same code as root, minus root-only services) manages multiple agent SDK instances
- Team identity is the **slug** (directory name within its parent's `teams/` subdirectory); display name auto-derived (hyphens to spaces, title case)
- Team scope = team lead's scope (no separate team role_definition)
- Each team's config and workspace live together in the team's recursively nested workspace directory (e.g., `.run/workspace/teams/backend-team/team.yaml`)
- **Teams are recursively nested** -- any team can create child teams, which can create their own children, to arbitrary depth. The same orchestration pattern applies at every level.

#### Team Creation Lifecycle

The `create_team` SDK tool is a blocking call. When invoked:
1. Workspace scaffolded (team.yaml, .claude/ directories)
2. Container spawned by root
3. Team lead receives the team's purpose
4. Team lead analyzes the purpose and creates member agents (writing `.claude/agents/<name>.md` files with detailed, task-specific definitions)
5. Container orchestrator starts each agent's SDK instance
6. `create_team` returns — team is fully staffed and operational

The team lead is the architect of its own team. It decides:
- What agents to create (researcher, planner, developer, tester, etc. — tailored to the task)
- What each agent's definition contains (scope, constraints, focus areas, expected outputs)
- When to add more agents dynamically (if a new capability is needed mid-flight)
- When to reject work as out-of-scope (escalates to supervisor for re-routing)

Every agent change (add/remove) is reported to root as an `org_chart_update` for real-time org chart tracking.

## Recursive Nested Architecture

The system is recursive at every level. The `main` workspace is the root, and every team's workspace is physically nested inside its parent's workspace under a `teams/` subdirectory:

```
.run/workspace/                                            # root workspace
  +-- teams/
      +-- backend-team/                                   # child of main
      |   +-- team.yaml
      |   +-- .claude/agents/...
      |   +-- teams/
      |       +-- database-team/                          # child of backend-team
      |           +-- team.yaml
      |           +-- .claude/agents/...
      +-- frontend-team/                                  # child of main
          +-- team.yaml
          +-- .claude/agents/...
          +-- teams/
              +-- ui-components/                          # child of frontend-team
                  +-- team.yaml
                  +-- .claude/agents/...
```

Any team can request child team creation via SDK custom tool -> WebSocket -> root. Root creates the child workspace inside the parent's `teams/` subdirectory, writes `team.yaml`, and launches a new container with the child workspace mounted at `/app/workspace`.

**All containers connect to root's WS hub via a single WebSocket connection.** Root routes messages based on the org chart hierarchy. No direct container-to-container communication regardless of nesting depth.

**File visibility** is natural: because workspaces are physically nested, a parent container can see all descendant workspaces under its `teams/` directory. No special file-sharing mechanism is needed.

**Deletion cascade** is physical: `rm -rf` on a workspace removes all descendant workspaces. When a team is deleted, all its children are cleaned up automatically.

See [[Docker and Containers]] for detailed workspace layout.

## Fixed Team Lead Placement

Team lead ALWAYS lives in the **parent container** (see [[Design Rules#inv-01]]):

```
Root Container (OPENHIVE_IS_ROOT=true, workspace: .run/workspace/):
  |-- Main Assistant (agent)
  |-- Team A Lead (agent)      <-- leads Team A, runs here
  +-- Team B Lead (agent)      <-- leads Team B, runs here

Team A Container (workspace: .run/workspace/teams/team-a/):
  |-- Agent-1 (member)
  |-- Agent-2 (member)
  +-- Agent-3 (member, leads Team A1)  <-- also leads a child team

Team A1 Container (workspace: .run/workspace/teams/team-a/teams/team-a1/):
  |-- Agent-4 (member)
  +-- Agent-5 (member)
```

Inside every container, the workspace is mounted at the fixed path `/app/workspace`. Containers run as the `node` user with `sudo` NOPASSWD.

## Hierarchical Communication & Escalation

Agents follow a strict chain-of-command. All inter-container communication goes through root's WS hub. All containers connect to root via a single WebSocket connection -- no parent-to-child WebSocket chains. Every escalation hop is logged to SQLite and stdout for debugging.

See [[Communication Patterns]] for detailed message routing flows.

The following diagram shows the dispatch (top-down) and escalation (bottom-up) flows, all routed through the root WS hub:

```mermaid
graph TB
    User["User\n(Discord / WhatsApp / ...)"]
    MA["Main Assistant"]
    Hub["Root WS Hub\n(routes all messages)"]
    TLA["Team A Lead\n(in root container)"]
    TLB["Team B Lead\n(in root container)"]
    A1["Team A Member 1"]
    A2["Team A Member 2"]
    B1["Team B Member 1"]
    B2["Team B Member 2"]

    User <-- "channel messages" --> MA
    MA <-- "SDK tool calls" --> Hub
    Hub <-- "dispatch / escalation" --> TLA
    Hub <-- "dispatch / escalation" --> TLB
    TLA <-- "task assign / results" --> A1
    TLA <-- "task assign / results" --> A2
    TLB <-- "task assign / results" --> B1
    TLB <-- "task assign / results" --> B2

    subgraph RootContainer["Root Container"]
        MA
        TLA
        TLB
        Hub
    end

    subgraph ContainerA["Team A Container"]
        A1
        A2
    end

    subgraph ContainerB["Team B Container"]
        B1
        B2
    end

    style Hub fill:#ffebee,stroke:#c62828
    style RootContainer fill:#f5f5f5,stroke:#616161
    style ContainerA fill:#e8f5e9,stroke:#2e7d32
    style ContainerB fill:#e3f2fd,stroke:#1565c0
```

**Escalation chain (bottom-up, with task pausing and correlation):**
1. Team member encounters issue beyond its scope
2. Member's current task is **paused** (status: `escalated`) -- the agent does not continue work while waiting
3. Escalation message (with a **correlation ID**) sent to container orchestrator -> WebSocket -> root's WS hub
4. Root routes to team lead (in parent container)
5. Team lead evaluates -- if within knowledge, it decides
6. If out of scope, team lead escalates to ITS own team lead (via root's WS hub, same correlation ID)
7. Continues up the chain until resolved or reaches the user
8. Answer flows back **layer-by-layer** through the same escalation chain -- each team lead in the chain forwards the response down (and can raise follow-up questions using the same correlation ID)
9. When the final answer reaches the originating agent, the task **resumes** (status: `running`)

**Dispatch chain (top-down):**
1. User sends task to assistant (via Discord/WhatsApp/etc.)
2. Assistant determines which team(s) should handle it
3. Task dispatched to team lead via SDK custom tool -> root's WS hub
4. Team lead decomposes into subtasks
5. Subtasks assigned to members via WebSocket -> root routes to team container
6. If a subtask belongs to a sub-team: routed through root's WS hub to that container
7. Results flow back up through the same chain

**Communication rules:**
- No direct container-to-container communication -- all messages go through root's WS hub
- Agents only talk **up** -- to their orchestrator/team lead, never sideways to peers
- Root's WS hub enforces hierarchy scope -- agents can only talk to authorized peers

## Unified Orchestrator

The same orchestrator code runs in every container. The root container additionally runs root-only services. See [[Architecture]] for the full orchestrator component diagram.

```
Every Container (unified orchestrator):
  |-- Manages multiple Claude Agent SDK instances
  |-- Routes task dispatches to correct agent
  |-- Forwards SDK tool calls via WebSocket to root
  |-- Reports heartbeats every 30 seconds (full agent status)
  +-- Collects results, sends back through WebSocket

Root Container additionally runs (OPENHIVE_IS_ROOT=true):
  |-- Channels (Discord, WhatsApp, etc.)
  |-- DB (SQLite via Drizzle ORM)
  |-- REST API (Fastify)
  |-- Web portal (embedded React SPA)
  |-- WS hub server (routes all inter-container messages)
  |-- Docker socket management (spawns/stops containers)
  |-- Enforces hierarchy and authorization
  |-- Tracks global task state (DAG)
  +-- Monitors heartbeats, detects timeouts
```

The orchestrator is **infrastructure code, NOT an agent**. No separate "Backend Orchestrator" vs "Container Orchestrator" -- same code everywhere, root flag determines which services start.

## Heartbeat & Monitoring

Every 30 seconds, each container reports full agent status (see [[Design Rules#con-05]]):
- **idle** -- waiting for work
- **busy** -- executing a task (includes task ID, current SDK activity detail, elapsed time, memory usage)
- **error** -- agent encountered an error
- **starting** -- SDK instance is initializing

The `detail` field shows what the agent is currently doing (e.g., "Using Edit tool on handler.ts"). This provides real-time visibility into agent behavior for the web portal.

If no heartbeat received within 90 seconds (3 missed), the container is marked unhealthy.

## Proactive Behavior

Agents act autonomously on a schedule via PROACTIVE.md files and system-level triggers. See [[Proactive Behavior]] and [[Trigger System]] for details.

## Task Flow

Tasks form a DAG (directed acyclic graph) with dependencies:

```
Task: "Build user authentication"
  |
  |--> Subtask 1: "Design auth schema" (Agent-1)
  |     [must complete first]
  |
  |--> Subtask 2: "Implement JWT middleware" (Agent-2) [blocked by 1]
  |--> Subtask 3: "Write auth endpoints" (Agent-3) [blocked by 1]
  |     |
  |     +--> Dispatched to Team B (Agent-3 leads Team B)
  |           |--> Sub-subtask 3a: "Login endpoint" (Agent-4) [parallel]
  |           +--> Sub-subtask 3b: "Register endpoint" (Agent-5) [parallel]
  |
  +--> Subtask 4: "Integration tests" (Agent-1) [blocked by 2, 3]
```

The same example as a DAG showing task dependencies and parallel execution:

```mermaid
graph TB
    T["Build user authentication\n(Root Task)"]
    S1["Subtask 1\nDesign auth schema\n(Agent-1)"]
    S2["Subtask 2\nJWT middleware\n(Agent-2)"]
    S3["Subtask 3\nAuth endpoints\n(Agent-3, leads Team B)"]
    S3a["Sub-subtask 3a\nLogin endpoint\n(Agent-4)"]
    S3b["Sub-subtask 3b\nRegister endpoint\n(Agent-5)"]
    S4["Subtask 4\nIntegration tests\n(Agent-1)"]

    T --> S1
    S1 --> S2
    S1 --> S3
    S3 --> S3a
    S3 --> S3b
    S2 --> S4
    S3a --> S4
    S3b --> S4

    style T fill:#e8eaf6,stroke:#283593
    style S1 fill:#e3f2fd,stroke:#1565c0
    style S2 fill:#e3f2fd,stroke:#1565c0
    style S3 fill:#fff3e0,stroke:#e65100
    style S3a fill:#fff3e0,stroke:#e65100
    style S3b fill:#fff3e0,stroke:#e65100
    style S4 fill:#e3f2fd,stroke:#1565c0
```

Each dependency edge in the diagram above corresponds to an entry in the task's `blocked_by` field (a comma-separated list of task IDs). The orchestrator auto-starts blocked tasks when all their dependencies complete.

- Tasks can run in **parallel** when independent
- Tasks can be **blocked** by other tasks (dependencies)
- When blocked tasks unblock, they resume automatically
- Results consolidate back up the chain

See [[Process Flows]] for all step-by-step flow diagrams.

### Task States

Tasks follow a formal state machine (see [Architecture Decisions — Decision 60](Architecture-Decisions#decision-60-task-state-machine) for full transition rules):

| State | Description |
|-------|-------------|
| **pending** | Created, possibly waiting on dependencies (`blocked_by` tasks to complete) or waiting for an available agent |
| **assigned** | An agent has been assigned to the task but has not yet started execution |
| **running** | Agent is actively executing the task |
| **completed** | Agent finished successfully (result stored) — terminal state |
| **failed** | Agent reported an error — terminal state (unless retries remain; see `max_retries`) |
| **cancelled** | The task has been cancelled by a user or parent agent. The specific agent SDK session executing this task is terminated; the container and other agents/tasks continue running. Subtasks of the cancelled task are also cancelled (cascade). This is distinct from team deletion, which shuts down the entire container — terminal state |

**Task Priority:** Each task has an integer `priority` field (default: 0). Higher values indicate greater urgency. Priority influences scheduling order when multiple tasks are ready to run — the orchestrator prefers higher-priority tasks. Priority does **not** override `blocked_by` dependencies — a high-priority task still waits for its dependencies to complete. Priority is set at dispatch time and can be updated by the dispatching agent or team lead.

## Built-in Tools

28 built-in tools via in-process MCP server. See [[Built-in Tools]] for the full catalog.

## Bi-directional Deletion

- **Delete team -> deletes its lead agent** (lead is owned by the team)
- **Delete lead agent -> deletes its team** (team can't exist without lead)
- Cascade warning: if a team has members who lead sub-teams, deleting cascades
- Reassignment feature: team lead can be reassigned before deletion to prevent cascade
- **Physical cascade**: deleting a team's workspace (`rm -rf`) removes all descendant team workspaces

## Skills

Reusable capability definitions with model tier selection, team-scoped isolation, and self-evolution. See [[Skills]] for the full skill system documentation.

## Providers

- **Global provider presets** defined in `data/providers.yaml` (not per-team)
- Configurable from the React web portal
- **Anthropic-protocol compatible only** -- must speak the Anthropic API protocol
- Each provider defines model mapping: `haiku`, `sonnet`, `opus` -> actual model names
- Model env vars: `ANTHROPIC_DEFAULT_HAIKU_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL`
- Agents reference provider presets by name in their config
- Default preset: Claude Code subscription (`CLAUDE_CODE_OAUTH_TOKEN`)
- Supports non-Anthropic models via compatible API proxies (e.g., MiniMax-M2.5)
- API keys stored encrypted at rest or referenced via environment variables
- Startup validation: clear console error if no provider has valid credentials

## Channels

- Fully extensible via a `ChannelAdapter` interface
- Any messaging platform: Discord, WhatsApp, email, social media, SMS, Slack, Telegram, etc.
- No hard limit on channel types -- implement the interface and it works
- Channel events can serve as trigger sources for the formal `channel_event` trigger type (see [[Trigger System]])

## Key Principles

1. **Conversational creation** -- teams and agents are created by talking to the assistant, not through forms
2. **Container isolation** -- each team runs in its own Docker container
3. **Agent-per-SDK-instance** -- every agent is a separate Claude Agent SDK instance (standalone, trackable)
4. **Fixed team lead placement** -- team lead always in parent container
5. **Hierarchical authority** -- strict chain-of-command for task dispatch and escalation
6. **WebSocket communication** -- single bidirectional channel per container, no stdout parsing
7. **Extensible channels** -- any messaging platform via interface, no hard limits
8. **Team-scoped skills** -- skills belong to teams as local copies. Can be sourced from external registries but are never shared live references between teams.
9. **Recursive and nested** -- the same orchestration pattern at every level, workspaces physically nested, any team can create child teams to arbitrary depth
10. **95% minimum test coverage** -- all components behind interfaces, fully mockable
11. **Production ready from day 1** -- no shortcuts, no TODO-later patterns
12. **Proactive and autonomous** -- agents monitor, evaluate, and act on their own schedule via PROACTIVE.md and triggers
13. **Persistent memory** -- agents remember across tasks via per-agent workspace files and SQLite
14. **Self-evolving** -- agents create and refine their own skills based on learned patterns
