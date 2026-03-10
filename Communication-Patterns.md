# OpenHive - Communication Patterns

## Overview

All communication in OpenHive flows through root's WebSocket hub. The message router enforces hierarchy-based routing -- agents can only communicate with their direct supervisor or subordinates, never sideways to peers in other teams. This hub-and-spoke model ensures every message is logged, authorized, and auditable.

## Message Flow Patterns

### User to Main Assistant

Via messaging channel (Discord, WhatsApp, API, CLI):

```
1. User sends message via Discord/WhatsApp/API/CLI
2. Channel adapter stores message in DB
3. Channel router checks message routing rules
   (note: formal channel_event triggers operate at a higher level --
    see Architecture trigger system)
4. Root's orchestrator sends task_dispatch to main assistant agent executor (local)
5. Main assistant agent processes, produces response
6. Response sent as task_result to root's orchestrator
7. Root sends response to user via same channel
```

### Main Assistant to Team

Task dispatch via SDK tool:

```
1. Main assistant agent calls SDK tool: dispatch_task({team: "Team A", task: "..."})
2. Orchestrator intercepts tool call
3. Sends tool_call message via WebSocket to root's message router
4. Root's orchestrator validates authorization
5. Root ensures Team A container is running
6. Root sends task_dispatch via WebSocket to Team A container
7. Team A's orchestrator routes to team member agents
8. Members execute work as separate SDK instances
9. Results flow back via WebSocket: container -> root -> main assistant
10. SDK tool returns result to main assistant agent
```

### Team Member to Team Lead

Escalation with correlation ID (see [[Glossary#correlation-id]]):

```
Team A lead lives in root container (alongside main assistant).

1. Team A lead receives task from main assistant (same container, routed locally)
2. Team A lead decomposes into subtasks
3. Team A lead calls SDK tool: dispatch_subtask({aid: "agt-002", task: "..."})
4. Orchestrator -> WebSocket -> root's message router
5. Root validates: Team A lead is authorized to dispatch to agt-002 (Team A member)
6. Root -> WebSocket -> Team A container
7. Team A's orchestrator spawns agt-002 SDK instance
8. agt-002 completes work -> result via WebSocket -> root -> root container -> Team A lead
```

### Team Lead to Root (Cross-Team Routing)

All cross-team communication is routed through root's WebSocket hub. There is no direct container-to-container messaging.

## Escalation Chain

Bottom-up escalation with task pausing and correlation ID tracking:

1. Team A Agent-2 encounters an issue beyond its scope
2. Agent-2's task is paused (status: `escalated`)
3. Agent-2 -> local orchestrator -> WebSocket -> root's message router
   Escalation carries a correlation ID (e.g., `esc-abc-123`)
4. Root logs escalation (source AID, destination AID, correlationId, direction, level, context) to SQLite + stdout
5. Root routes escalation to Team A lead (in root container)
6. Team A lead evaluates -- if within knowledge, decides
7. If not: Team A lead -> escalation -> root logs again -> Main Assistant agent
   (same correlationId, direction: up)
8. If main assistant can't resolve: -> channel -> User
9. Answer flows back layer-by-layer through the same escalation chain:
   User -> Main Assistant -> root routes to Team A lead -> root routes to Agent-2
   (same correlationId, direction: down)
10. Each lead in the chain can add context or raise follow-up questions
    (follow-up questions use the same correlationId)
11. When the final answer reaches Agent-2, its task resumes (status: `running`)
    Each hop through root's WS hub is logged with source, destination, correlationId, direction

```mermaid
sequenceDiagram
    participant A2 as Agent-2 (Team A)
    participant OA as Team A Orchestrator
    participant Root as Root (WS Hub + Logger)
    participant TLA as Team A Lead (root container)
    participant MA as Main Assistant (root container)
    participant User as User (Channel)

    A2->>OA: Escalation (issue beyond scope)
    Note over A2: Task paused (status: escalated)
    OA->>Root: escalation (correlationId: esc-abc-123, direction: up)
    Root->>Root: Log escalation to DB
    Root->>TLA: Route escalation to Team A Lead

    alt Team A Lead can resolve
        TLA-->>Root: escalation_response (esc-abc-123, direction: down)
        Root->>Root: Log response
        Root-->>OA: Route answer to Team A container
        OA-->>A2: Answer received
        Note over A2: Task resumes (status: running)
    else Team A Lead cannot resolve
        TLA->>Root: escalation (esc-abc-123, direction: up)
        Root->>Root: Log escalation
        Root->>MA: Route to Main Assistant
        alt Main Assistant can resolve
            MA-->>Root: escalation_response (esc-abc-123, direction: down)
            Root-->>TLA: Route answer
            TLA-->>Root: escalation_response (esc-abc-123, direction: down)
            Root-->>OA: Route answer
            OA-->>A2: Answer received
            Note over A2: Task resumes (status: running)
        else Escalate to User
            MA->>User: Question via channel
            User-->>MA: Answer
            MA-->>Root: escalation_response (esc-abc-123, direction: down)
            Root-->>TLA: Route answer
            TLA-->>Root: escalation_response (esc-abc-123, direction: down)
            Root-->>OA: Route answer
            OA-->>A2: Answer received
            Note over A2: Task resumes (status: running)
        end
    end
```

## Dispatch Chain

Top-down task dispatch from user to executing agents:

1. User sends message via channel adapter
2. Channel adapter stores message, routes to main assistant
3. Main assistant determines which team should handle the work
4. Main assistant calls `dispatch_task` via SDK tool -> WebSocket -> root hub
5. Root validates authorization and routes `task_dispatch` to target team container
6. Team lead decomposes the task into subtasks
7. Team lead dispatches subtasks to member agents via `dispatch_subtask`
8. Members execute work in parallel as separate SDK instances
9. For sub-teams: team member calls `create_team` or `dispatch_task` for deeper routing through root hub
10. Results consolidate back up: members -> team lead -> main assistant -> user

### Cross-Team File Transfer

Workspaces are nested, so parent teams can see child team files directly. For sibling teams, the parent workspace contains both, enabling file transfer via the root:

```
1. Main assistant dispatches to News Team: "Summarize AI news"
   Root creates task-002
   News Team works in /app/workspace/work/tasks/task-002/ (inside its container)
   On host: .run/workspace/teams/news-team/work/tasks/task-002/

2. News Team creates newsletter-2026-03-01.md in its task folder

3. task_result returns with files_created: ["work/tasks/task-002/newsletter-2026-03-01.md"]

4. Main assistant dispatches to Email Team: "Send this newsletter"
   Root creates task-003

5. Root locates source file via nested workspace paths:
   FROM: .run/workspace/teams/news-team/work/tasks/task-002/newsletter-2026-03-01.md
   TO:   .run/workspace/teams/email-team/work/tasks/task-003/newsletter-2026-03-01.md
   (copy action logged verbosely)

6. Email Team reads file from its own workspace, sends email
```

## Result Aggregation

The `consolidate_results` tool allows team leads to aggregate results from multiple subtasks into a single coherent response. This is used when a team lead decomposes a task into parallel subtasks and needs to combine the outputs before reporting back to its supervisor.

## Dynamic Agent Creation (Mid-Flight)

Team leads can add agents dynamically while the team is already running — not just during initial `create_team` setup. The flow follows the same path as initial creation (see [[Architecture Decisions#decision-64-team-lead-owns-agent-definitions]]):

```
1. Team lead decides a new capability is needed mid-flight
2. Team lead calls create_agent tool via SDK
3. Container orchestrator writes agent definition file to workspace
4. File watcher detects new file (500ms debounce)
5. Orchestrator starts new agent executor (SDK instance)
6. Container sends org_chart_update message via WebSocket to root
7. Root updates in-memory org chart and logs change to SQLite
8. New agent is now available for task dispatch
9. Team lead dispatches subtask to new agent
```

Every agent creation or deletion (initial or mid-flight) is reported to root via `org_chart_update` so root always has an accurate org chart. See [[WebSocket Protocol#org_chart_update]] for wire format.

## Team Routing and Scope Evolution

When a user request overlaps with an existing team's domain, the main assistant must decide whether to route to the existing team, extend it, or create a new team. This mirrors a real organization -- you don't spin up a new department for every request; you route work to the right team or grow an existing one.

### Routing Decision Flow

```
1. User sends request (e.g., "Should I turn on the irrigation system given the weather?")
2. Main assistant calls list_teams + get_team to evaluate existing teams
3. Decision:
   a. Clear fit     → dispatch_task to existing team (no changes needed)
   b. Partial fit   → ask user: extend existing team or create new one?
   c. No fit        → create new team (two-step: create_agent + create_team)
4. If extending → dispatch task to team lead: "Add capability for X"
5. Team lead handles scope expansion autonomously (see below)
```

The main assistant uses `list_teams` and `get_team` to discover existing teams and evaluate whether the request falls within a team's current scope. If the fit is ambiguous (e.g., "irrigation" is related to but distinct from "weather"), the main assistant asks the user rather than deciding unilaterally.

### Scope Evolution (Team Lead Responsibility)

When a team's scope needs to expand, the **team lead** owns the entire process. This follows [[Architecture Decisions#decision-63-team-lead-as-team-architect]] -- the team lead is solely responsible for its team's composition and scope.

```
1. Team lead receives task requiring new capability
2. Team lead creates new worker agent:
   create_agent(name, description, team_slug)
3. Team lead updates its own definition file:
   .claude/agents/<lead-name>.md  →  broader description + scope
4. Team lead updates the team's CLAUDE.md:
   teams/<slug>/CLAUDE.md  →  new delegation instructions for the added capability
5. Org chart auto-updates via org_chart_update WS message
6. Team lead dispatches subtask to the new agent
```

The team lead updates **two files** when scope expands:

| File | What changes | Why |
|------|-------------|-----|
| `.claude/agents/<lead-name>.md` | Lead's description and content reflect broader scope | Team scope = lead's definition ([[Architecture Decisions#decision-25]]) |
| `teams/<slug>/CLAUDE.md` | Delegation instructions include the new agent's capability | Agents read CLAUDE.md for team context and routing guidance |

This is autonomous -- the team lead does not need permission from the main assistant or user to restructure its own team. It creates agents, updates its own definition, and updates the team charter as part of fulfilling the dispatched task.

### Example: Weather Team Scope Expansion

```
Initial state:
  weather-team: "Fetch current weather data for any city"
  └── weather-fetcher agent

User says: "Should I turn on the irrigation system given the weather in Miami?"

Main assistant:
  1. list_teams → finds weather-team
  2. get_team("weather") → scope is "weather data retrieval"
  3. Irrigation is related but not covered → asks user:
     "The weather team handles weather data. Should I extend it
      to cover irrigation decisions, or create a new irrigation team?"
  4. User says: "Extend the weather team"

Main assistant dispatches to weather-team lead:
  "Add capability for irrigation system recommendations based on weather data"

Weather-team lead:
  1. create_agent("irrigation-advisor", "Analyzes weather conditions to recommend
     irrigation scheduling decisions", "weather")
  2. Updates own definition: "Coordinates weather data retrieval AND irrigation
     advisory tasks by delegating to specialized worker agents"
  3. Updates CLAUDE.md: adds delegation instructions for irrigation queries
  4. dispatch_subtask to irrigation-advisor: original user question
```

## Communication Rules

1. **No direct container-to-container communication** -- all messages route through root's WebSocket hub (see [[Design Rules#inv-03]])
2. **Agents only talk UP** to their orchestrator/team lead, never sideways to peers in other teams
3. **Root's WS hub enforces hierarchy scope** -- an agent can only dispatch tasks to agents within its authorized scope (see [[Design Rules#inv-02]])
4. **Every message is logged** -- source AID, destination AID, message type, correlation ID, timestamp
5. **Escalations use correlation IDs** -- enabling full round-trip tracking through the hierarchy
6. **Out-of-scope rejection** -- team leads can reject work that falls outside their team's purpose, escalating back to their supervisor with reason `out_of_scope`

### Out-of-Scope Rejection

Team leads can reject work that falls outside their team's purpose. If a dispatched task is out of scope, the team lead escalates back to its supervisor with reason `out_of_scope`:

- The escalation uses the standard `escalation` message with reason `out_of_scope`
- The supervisor (parent team lead or main assistant) receives the rejection and re-routes the work to an appropriate team
- This is a normal escalation with a specific reason code, not a failure -- the task is not marked as failed
- The team lead's judgment about scope is based on the team's purpose (set during `create_team`)

---

See also: [[WebSocket Protocol]], [[Architecture]], [[Design Rules#inv-02]], [[Design Rules#inv-03]]
