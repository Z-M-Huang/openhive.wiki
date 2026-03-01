# OpenHive - Vision & Core Concepts

## What Is OpenHive

OpenHive is a personal AI agent orchestration platform. Users interact with a **main assistant** via any messaging channel (Discord, WhatsApp, email, social media, etc.). The assistant dynamically creates hierarchical teams of AI agents that collaborate on tasks. Each team runs in an isolated Docker container with multiple Claude Agent SDK instances.

**Inspired by:**
- **NanoClaw** (`/app/nanoclaw`) - conversational agent creation, messaging platform integration, container isolation
- **dev-buddy** (`/app/vcp/plugins/dev-buddy`) - multi-AI provider configuration, pipeline orchestration, task-based enforcement

## Three Core Definitions

Everything in OpenHive reduces to three concepts:

### 1. User
- The person who installs and uses the application
- Interacts via any messaging channel (Discord, WhatsApp, email, social media — extensible)
- Effectively the "team lead" of the root level — the user gives work to the main assistant
- Highest privilege: can override anything
- NOT containerized — the user is external to the system

### 2. Agent
- A **Claude Agent SDK instance** — a standalone process
- Every AI entity is an agent: the main assistant, team leads, team members — all are SDK instances
- Each agent has:
  - **AID** (Agent ID) — globally unique identifier to prevent routing conflicts
  - **Role definition** — what this agent does (stored in a separate `.role.md` file, can be thousands of lines)
  - **System prompt** — behavioral instructions (stored in a separate `.prompt.md` file, can be thousands of lines)
  - **Provider config** — which AI provider/model/API key to use
  - **Model tier** — haiku, sonnet, or opus (mapped to actual model names by provider)
  - **Skills** — what tools and capabilities it has (team-specific, each skill specifies a model tier)
  - **Timeout** — max minutes per task (default 30, safety cap max_turns=200)
- An agent can be a **team lead** (decomposes work, dispatches to team, doesn't do actual work)
- An agent can be a **team member** (does actual work)
- An agent can be **both** — member of Team A and lead of Team B simultaneously
- When an agent is a team lead, it does NOT do the work itself — it dispatches to team members

### 3. Team
- A **group of agents** with a designated team lead
- Each team runs in its own isolated Docker container (members run here)
- Team lead ALWAYS runs in the **parent container** (fixed placement, not flexible)
- Inside the container: a **container orchestrator** (Node.js) manages multiple agent SDK instances
- Team scope = team lead's scope (no separate team role_definition)
- Each team has its own config dir (`data/teams/<name>/`: `team.yaml`, `agents/`, `skills/`) and workspace dir (`data/workspaces/.../teams/<name>/`)
- Teams can be nested (team leads can be members of other teams, creating hierarchy)

## Fixed Team Lead Placement

Team lead ALWAYS lives in the **parent container**:

```
Main Assistant Container:
  ├── Main Assistant (agent)
  ├── Team A Lead (agent)      ← leads Team A, runs here
  └── Team B Lead (agent)      ← leads Team B, runs here

Team A Container:
  ├── Agent-1 (member)
  ├── Agent-2 (member)
  └── Agent-3 (member, leads Team A1)  ← also leads a child team

Team A1 Container:
  ├── Agent-4 (member)
  └── Agent-5 (member)
```

## Hierarchical Communication & Escalation

Agents follow a strict chain-of-command. All inter-container communication goes through the Go orchestrator via **WebSocket**.

**Escalation chain (bottom-up):**
1. Team member encounters issue beyond its scope
2. Reports to container orchestrator → WebSocket → Go orchestrator
3. Go orchestrator routes to team lead (in parent container)
4. Team lead evaluates — if within knowledge, it decides
5. If out of scope, team lead escalates to ITS own team lead (via Go orchestrator)
6. Continues up the chain until resolved or reaches the user
7. Decision flows back down the same path

**Dispatch chain (top-down):**
1. User sends task to assistant (via Discord/WhatsApp/etc.)
2. Assistant determines which team(s) should handle it
3. Task dispatched to team lead via SDK custom tool → Go orchestrator
4. Team lead decomposes into subtasks
5. Subtasks assigned to members via WebSocket → team container
6. If a subtask belongs to a sub-team: routed through Go orchestrator to that container
7. Results flow back up through the same chain

**Communication rules:**
- No direct container-to-container communication — all messages go through Go orchestrator
- Agents only talk **up** — to their orchestrator/team lead, never sideways to peers
- The Go orchestrator enforces hierarchy scope — agents can only talk to authorized peers

## Two-Layer Orchestration

The system has a **recursive orchestration pattern** at two levels:

```
Go Orchestrator (Go backend)
  ├── Routes ALL inter-container messages via WebSocket
  ├── Enforces hierarchy and authorization
  ├── Tracks global task state (DAG)
  ├── Manages container lifecycle
  ├── Processes SDK tool calls from main assistant / team leads
  └── Monitors heartbeats, detects timeouts

Container Orchestrator (Node.js, inside each container)
  ├── WebSocket client (persistent connection to Go backend)
  ├── Manages multiple Claude Agent SDK instances
  ├── Routes task dispatches to correct agent
  ├── Forwards SDK tool calls to Go backend via WebSocket
  ├── Reports heartbeats every 30 seconds (full agent status)
  └── Collects results, sends back through WebSocket
```

The container orchestrator is **infrastructure code, NOT an agent**. It's the same structural pattern as the Go orchestrator but scoped to one container.

## Heartbeat & Monitoring

Every 30 seconds, each container reports full agent status:
- **idle** — waiting for work
- **busy** — executing a task (includes task ID, current SDK activity detail, elapsed time)
- **error** — agent encountered an error
- **starting** — SDK instance is initializing

The `detail` field shows what the agent is currently doing (e.g., "Using Edit tool on handler.go"). This provides real-time visibility into agent behavior for the web portal.

If no heartbeat received within 90 seconds (3 missed), the container is marked unhealthy.

## Task Flow

Tasks form a DAG (directed acyclic graph) with dependencies:

```
Task: "Build user authentication"
  │
  ├─► Subtask 1: "Design auth schema" (Agent-1)
  │     [must complete first]
  │
  ├─► Subtask 2: "Implement JWT middleware" (Agent-2) [blocked by 1]
  ├─► Subtask 3: "Write auth endpoints" (Agent-3) [blocked by 1]
  │     │
  │     └─► Dispatched to Team B (Agent-3 leads Team B)
  │           ├─► Sub-subtask 3a: "Login endpoint" (Agent-4) [parallel]
  │           └─► Sub-subtask 3b: "Register endpoint" (Agent-5) [parallel]
  │
  └─► Subtask 4: "Integration tests" (Agent-1) [blocked by 2, 3]
```

- Tasks can run in **parallel** when independent
- Tasks can be **blocked** by other tasks (dependencies)
- When blocked tasks unblock, they resume automatically
- Results consolidate back up the chain

## SDK Custom Tools (not MCP)

The main assistant and team leads have **SDK custom tools** registered with the Claude Agent SDK. When the agent calls a tool, the container orchestrator intercepts it, sends it via WebSocket to the Go backend, and returns the result.

Main assistant tools: create_team, delete_team, list_teams, create_agent, delete_agent, assign_agent_to_team, set_team_leader, dispatch_task, etc.

Team lead tools: dispatch_subtask, get_member_status, escalate, consolidate_results.

## Bi-directional Deletion

- **Delete team → deletes its lead agent** (lead is owned by the team)
- **Delete lead agent → deletes its team** (team can't exist without lead)
- Cascade warning: if a team has members who lead sub-teams, deleting cascades
- Reassignment feature: team lead can be reassigned before deletion to prevent cascade

## Skills

- Reusable capability definitions (name, description, allowed tools, model tier)
- **Team-specific** — stored in each team's `skills/` folder, no sharing between teams
- Each skill specifies a **model tier** (haiku, sonnet, opus) for cost optimization
- Can be loaded from URLs (user sends a link, assistant fetches and adds)
- Agent definitions reference skills by name

## Providers

- **Global provider presets** defined in `data/providers.yaml` (not per-team)
- Configurable from the React web portal
- **Anthropic-protocol compatible only** — must speak the Anthropic API protocol
- Each provider defines model mapping: `haiku`, `sonnet`, `opus` → actual model names
- Model env vars: `ANTHROPIC_DEFAULT_HAIKU_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL`
- Agents reference provider presets by name in their config
- Default preset: Claude Code subscription (`CLAUDE_CODE_OAUTH_TOKEN`)
- Supports non-Anthropic models via compatible API proxies (e.g., MiniMax-M2.5)
- API keys stored encrypted at rest or referenced via environment variables
- Startup validation: clear console error if no provider has valid credentials

## Channels

- Fully extensible via a `ChannelAdapter` interface
- Any messaging platform: Discord, WhatsApp, email, social media, SMS, Slack, Telegram, etc.
- No hard limit on channel types — implement the interface and it works
- Each channel has its own trigger pattern configuration

## Key Principles

1. **Conversational creation** — teams and agents are created by talking to the assistant, not through forms
2. **Container isolation** — each team runs in its own Docker container
3. **Agent-per-SDK-instance** — every agent is a separate Claude Agent SDK instance (standalone, trackable)
4. **Fixed team lead placement** — team lead always in parent container
5. **Hierarchical authority** — strict chain-of-command for task dispatch and escalation
6. **WebSocket communication** — single bidirectional channel per container, no stdout parsing
7. **Extensible channels** — any messaging platform via interface, no hard limits
8. **Team-scoped skills** — skills belong to teams, no cross-team sharing
9. **Recursive architecture** — the same orchestration pattern at every level
10. **100% test coverage** — all components behind interfaces, fully mockable
11. **Production ready from day 1** — no shortcuts, no TODO-later patterns
