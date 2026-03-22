# Architecture

This page is the technical reference for OpenHive's system architecture. It consolidates the structural design, process flows, state machines, and autonomy mechanisms into a single authoritative source. For the philosophy behind these decisions, see [[Vision]].

---

## Three-Layer Architecture

OpenHive separates into three layers with strict responsibility boundaries. This is the primary architectural diagram for the system.

```mermaid
graph TB
    subgraph Skills["Skills Layer (20-30 SKILL.md files)"]
        direction LR
        S1["Orchestration Skills<br/>task decomposition, routing,<br/>escalation policy, team creation"]
        S2["Agent Behavior Skills<br/>communication, error handling,<br/>memory, task completion"]
        S3["Integration Playbooks<br/>email, calendar, APIs,<br/>social media, webhooks"]
    end

    subgraph Tools["MCP Tools Layer (~22 tools)"]
        direction LR
        T1["Team Management<br/>create_team, create_agent,<br/>get_team, inspect_topology"]
        T2["Task Management<br/>create_task, dispatch_subtask,<br/>update_task_status, escalate"]
        T3["Communication<br/>send_message,<br/>register_webhook"]
        T4["Memory & Integration<br/>save_memory, recall_memory,<br/>create_integration"]
    end

    subgraph Infra["Infrastructure Layer (~4,000-5,000 lines TypeScript)"]
        direction LR
        I1["Control Plane<br/>orchestrator, router,<br/>event bus, org chart"]
        I2["Containers<br/>Docker lifecycle,<br/>workspace mounts,<br/>health checks"]
        I3["Channels<br/>Discord, WhatsApp,<br/>email adapters"]
        I4["Storage<br/>SQLite + Drizzle ORM,<br/>file workspaces"]
        I5["Security<br/>AES-256-GCM,<br/>scope enforcement,<br/>audit logging"]
    end

    Skills -- "LLM reads skills,<br/>calls tools" --> Tools
    Tools -- "tools execute against<br/>infrastructure" --> Infra

    style Skills fill:#e8eaf6,stroke:#283593
    style Tools fill:#e3f2fd,stroke:#1565c0
    style Infra fill:#fce4ec,stroke:#b71c1c
```

**Skills** define what agents do and when. **MCP Tools** provide validated, schema-checked I/O between the LLM and infrastructure. **Infrastructure** enforces invariants, manages lifecycle, and persists state. Behavioral decisions live in skills; structural guarantees live in code. See [[Vision]] for the invariants-vs-policies framework that governs this split.

---

## Control Plane Philosophy

The root container runs the control plane. It is not a message bus or pass-through proxy. It actively orchestrates, validates, and audits every operation that crosses a container boundary.

Responsibilities exclusive to the root container:

- Inter-container message routing via WebSocket hub
- Hierarchy enforcement and authorization (org chart)
- Global task state tracking (task DAG with dependencies)
- Container lifecycle management (create, start, stop, health, cleanup)
- Database persistence (SQLite, single writer)
- Channel adapters (Discord, WhatsApp, API, CLI)
- Event bus (pub/sub, relayed to web portal)
- Escalation and audit logging

Every non-root container connects to root via a single WebSocket. There is no direct container-to-container communication.

For full control plane internals -- workspace layout, container provisioning, WebSocket hub, org chart management -- see [[Control-Plane]].

---

## Two-Tier Routing

When a message arrives that needs to be dispatched to a team, the system uses a two-tier approach to determine the target.

**Tier 1 -- Known routes (code, deterministic).** The control plane checks the incoming message against configuration-defined mappings. These are explicit team slug associations defined in trigger configs or routing rules (e.g., `github.push` webhook routes to `code-review-team`). This tier is instant, requires no LLM call, and handles recurring patterns.

**Tier 2 -- Novel/ambiguous routes (LLM, judgment).** When no configuration mapping matches, the main assistant evaluates the message using its routing skill. It considers available teams (via `inspect_topology` / `get_team`), their scopes, and the message intent, then makes a judgment call. This tier handles first-time requests, multi-team tasks, and nuanced intent.

The two tiers form a decision tree:

```mermaid
flowchart TD
    MSG["Incoming message / event"]
    CHECK{"Config-defined<br/>route exists?"}
    KNOWN["Tier 1: Deterministic dispatch<br/>to mapped team"]
    LLM["Tier 2: Main assistant<br/>evaluates with routing skill"]
    MATCH{"Existing team<br/>fits scope?"}
    DISPATCH["Dispatch to<br/>existing team"]
    PARTIAL{"Partial fit?"}
    ASK["Ask user:<br/>extend team or<br/>create new?"]
    CREATE["Create new team"]

    MSG --> CHECK
    CHECK -- "Yes" --> KNOWN
    CHECK -- "No" --> LLM
    LLM --> MATCH
    MATCH -- "Yes" --> DISPATCH
    MATCH -- "No" --> PARTIAL
    PARTIAL -- "Yes" --> ASK
    PARTIAL -- "No" --> CREATE
```

Over time, agents can propose new slug mappings to shift more traffic from Tier 2 to Tier 1, reducing LLM overhead for recurring patterns.

---

## Dispatch Chain

Top-down task flow from user to executing agents. This is the authoritative sequence for how work moves through the hierarchy.

```mermaid
sequenceDiagram
    participant User as User
    participant CH as Channel Adapter
    participant MA as Main Assistant
    participant Root as Root WS Hub
    participant TM as Team Members

    User->>CH: Send message
    CH->>CH: Store in DB
    CH->>MA: Route to main assistant
    MA->>MA: Analyze intent, determine target team
    MA->>Root: create_task (team slug, prompt)
    Root->>Root: Validate authorization (org chart)
    Root->>TM: task_dispatch via WS
    TM->>TM: Execute work
    TM->>Root: dispatch_subtask (if needed)
    Root->>TM: task_dispatch via WS (subtask)
    TM-->>Root: task_result
    Root-->>MA: Return result
    MA-->>CH: Response
    CH-->>User: Reply via channel
```

Key properties:

- Every dispatch crosses the root WebSocket hub, where it is authorized and logged.
- The main assistant decomposes tasks and dispatches to team members; members execute leaf work and can dispatch subtasks within their team.
- Results flow back to the main assistant through root for consolidation and user response.

---

## Escalation Chain

Bottom-up escalation when an agent is blocked. This is the authoritative sequence -- it replaces three separate descriptions in v1.

**Escalation path:** member → coordinator (if team has one) → main assistant → user.

A **coordinator** is a regular team member designated to receive dispatch preference and serve as the first escalation hop within its team. The coordinator has no special role type -- it is a member with the `is_coordinator` flag. Coordinator behavior (how to triage, when to re-dispatch vs. escalate further) is defined by the `team-coordination` skill, not by code (INV-09). If a team has no coordinator, escalations go directly to the main assistant.

```mermaid
sequenceDiagram
    participant Agent as Member Agent
    participant Orch as Container Orchestrator
    participant Root as Root WS Hub
    participant Coord as Coordinator (if present)
    participant MA as Main Assistant
    participant User as User (Channel)

    Agent->>Orch: escalate (beyond scope)
    Note over Agent: Task paused → status: escalated
    Orch->>Root: escalation (correlationId, direction: up)
    Root->>Root: Log to DB (source, dest, level, context)

    alt Team has coordinator
        Root->>Coord: Route to coordinator
        alt Coordinator resolves
            Coord-->>Root: escalation_response (correlationId, direction: down)
            Root-->>Orch: Route answer
            Orch-->>Agent: Answer received
            Note over Agent: Task resumes → status: active
        else Coordinator re-escalates
            Coord->>Root: escalation (correlationId, direction: up)
            Root->>MA: Route to main assistant
        end
    else No coordinator
        Root->>MA: Route to main assistant
    end

    alt Assistant resolves
        MA-->>Root: escalation_response (correlationId, direction: down)
        Root-->>Orch: Route answer
        Orch-->>Agent: Answer received
        Note over Agent: Task resumes → status: active
    else Escalate to user
        MA->>User: Question via channel
        User-->>MA: Answer
        MA-->>Root: escalation_response (direction: down)
        Root-->>Orch: Route answer
        Orch-->>Agent: Task resumes
    end
```

### When Escalation Happens

| Trigger | Description |
|---|---|
| Task blocked | Agent lacks information, credentials, or access to proceed |
| Human input needed | Decision requires user confirmation or preference |
| Exceeds capability | Task is outside the agent's skill set or model capacity |
| Policy violation | Action would violate a configured safety boundary |
| Out-of-scope work | Agent determines the task does not fit the team's purpose (escalates with reason `out_of_scope`) |

### The `escalated` Task State

When an agent calls the `escalate` tool:

1. The agent's current task transitions to `escalated` status and is paused.
2. The control plane creates an escalation record with a correlation ID.
3. The escalation routes upward through the chain of command.
4. Each hop through root's WebSocket hub is logged with source AID, destination AID, correlation ID, direction, and timestamp.
5. When the answer arrives back, the task transitions back to `active` and the agent receives the response.
6. Follow-up questions within the same escalation reuse the same correlation ID.

---

## Task State Machine

Tasks follow a strict state machine. This is the authoritative definition -- see [[Database-Schema]] for the corresponding enum and storage details.

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> active : Orchestrator dispatches to agent
    pending --> cancelled : Parent cancels
    pending --> escalated : All blockers terminal (auto-escalate)
    active --> completed : Success
    active --> failed : Agent error or crash
    active --> cancelled : Parent cancels
    active --> escalated : Agent calls escalate tool
    failed --> pending : Retry (if retries remaining)
    failed --> escalated : No retries left → escalate to main assistant
    escalated --> pending : Main assistant resolves → re-queued
    completed --> [*]
    cancelled --> [*]
```

### States

| State | Description |
|---|---|
| `pending` | Task created, waiting for dispatch to an agent |
| `active` | Agent is actively working on the task |
| `completed` | Task finished successfully |
| `failed` | Agent encountered an error; may retry if retries remain |
| `escalated` | Agent called escalate; task paused, awaiting resolution from main assistant or user |
| `cancelled` | Task cancelled by parent or system |

### Task Dependency Tracking

Tasks can declare dependencies via the `blocked_by` field -- an array of task IDs that must reach a terminal state before this task can transition from `pending` to `active`. The control plane enforces this:

- When a blocking task completes, the control plane checks all tasks it blocks and dispatches any that are now unblocked.
- Cycle prevention uses depth-first search (DFS) at task creation time. If adding a dependency would create a cycle, the task creation is rejected.
- If all blocking tasks reach terminal failure states and the blocked task cannot proceed, it auto-escalates.

---

## Agent Autonomy

Agents operate autonomously through three complementary mechanisms: triggers, proactive behavior, and memory. Together these transform the system from purely reactive (user asks, agents work) to event-driven and self-directed.

### Triggers

Triggers are system-level automation that creates tasks based on schedules, external events, or internal signals. They feed into the normal `dispatchTask()` flow -- no special handling or bypass of orchestrator logic.

| Type | Source | Example |
|---|---|---|
| `cron` | Time-based schedule (node-cron) | `0 9 * * MON` -- weekly Monday 9 AM report |
| `webhook` | External HTTP POST to `/api/v1/hooks/<path>` | GitHub PR opened -- route to code-review-team |
| `channel_event` | Message pattern match in a channel | Support message matching regex -- route to support-team |
| `task_completion` | Another task finishes | Deploy after build completes |

Triggers can be defined at global scope (`openhive.yaml` under `triggers:`) or team scope (`team.yaml` under `triggers:`). For full configuration format, see [[Configuration-Schemas]].

```mermaid
graph LR
    Cron["node-cron<br/>(schedule)"]
    WH["Fastify<br/>(/api/v1/hooks/)"]
    EB["EventBus<br/>(channel_event,<br/>task_completion)"]
    TS["TriggerScheduler"]
    Disp["Orchestrator<br/>.dispatchTask()"]
    DAG["Task DAG"]

    Cron --> TS
    WH --> TS
    EB --> TS
    TS -->|"creates task"| Disp
    Disp --> DAG
```

Triggers connect to two-tier routing: a trigger with an explicit `target_team` bypasses the LLM (Tier 1 known route). A trigger without a target team falls through to the main assistant for Tier 2 judgment routing.

### Proactive Behavior

Proactive behavior is orchestrator-driven, not agent-driven. Agents do not maintain their own timers. Instead, the control plane manages per-agent intervals and dispatches `proactive_check` tasks when the timer fires and the agent is idle.

```mermaid
flowchart TD
    TIMER["Timer fires<br/>(per-agent interval)"]
    CHECK{"Agent idle?"}
    SKIP["Skip check<br/>log proactive.skip"]
    READ["Read agent's<br/>PROACTIVE.md"]
    DISPATCH["Dispatch proactive_check<br/>task (with check ID)"]
    EVAL["Agent evaluates checks"]
    ACT{"Actionable?"}
    FOLLOW["Create follow-up<br/>tasks via dispatch"]
    DONE["No action needed"]

    TIMER --> CHECK
    CHECK -- "No (busy)" --> SKIP
    CHECK -- "Yes" --> READ
    READ --> DISPATCH
    DISPATCH --> EVAL
    EVAL --> ACT
    ACT -- "Yes" --> FOLLOW
    ACT -- "No" --> DONE
```

Key rules:

- **Skip-if-busy.** If the agent is working when the timer fires, the check is skipped (not queued). Logged as `proactive.skip`.
- **Idempotency.** Each proactive task carries a `proactive_check_id` (date + agent AID) to prevent duplicate dispatches.
- **Interval bounds.** Minimum: 5 minutes. Default: 30 minutes. Set to `0` to disable.
- **Distinct from heartbeat.** Heartbeats are 30-second health pings. Proactive checks are configurable-interval behavioral loops.

### Memory

Agent memory uses a two-tier model:

- **Workspace files** -- `MEMORY.md` in the agent's workspace directory, loaded into the system prompt at task start.
- **SQLite index** -- structured memory entries indexed for search, stored in root's database.

When a task starts, the orchestrator reads `MEMORY.md` and prepends it to the agent's context. During execution, agents call `save_memory` to persist learned patterns, user preferences, or operational context. Memory persists across container restarts via bind-mounted workspaces.

For memory format, injection flow, and lifecycle details, see [[Skill-Standards]].

For how agents use these autonomy mechanisms to extend and heal themselves, see [[Self-Evolution]]. For the complete taxonomy of what can be extended at runtime, see [[Extensibility]].

---

## Team Hierarchy

### OrgChart

The control plane maintains an in-memory org chart -- a tree structure mapping every agent and team in the system. It provides constant-time lookups for:

- Agent-to-team membership
- Team-to-parent relationships
- Authorization scope checks (can agent X dispatch to agent Y?)

The org chart is derived from configuration files and updated via `org_chart_update` WebSocket messages whenever agents or teams are created, modified, or deleted. For provisioning and lifecycle details, see [[Control-Plane]].

### Container Layout

All team agents run in their team's own container. The main assistant runs in the root container. There is no team lead role. A team may designate one member as coordinator -- this is a dispatch and escalation preference, not a separate role (see [[#Escalation Chain]]).

```
Root Container:
  +-- Main Assistant       <-- only agent in root

Team-A Container:
  +-- Member-1
  +-- Member-2

Sub-Team-A1 Container:
  +-- Member-3
  +-- Member-4
```

The main assistant dispatches tasks to team members via root's WebSocket hub. Members can dispatch subtasks within their team.

### Team Creation Flow

Teams are created through a validated chain. The user requests through the main assistant, which provisions teams via root.

```mermaid
flowchart TD
    REQ["User requests team<br/>or assistant decides to create"]
    VALIDATE["Main assistant validates:<br/>purpose, slug, composition"]
    SCAFFOLD["Root scaffolds workspace<br/>under parent teams/ dir"]
    YAML["Root writes team.yaml"]
    DOCKER["Root creates + starts<br/>Docker container<br/>(mounts workspace)"]
    WS["New container connects<br/>via WebSocket"]
    INIT["Root sends container_init<br/>(agents, secrets, providers)"]
    SDK["Container starts<br/>agent SDK instances"]
    READY["Container reports ready"]
    ORG["Root updates org chart"]
    DONE["Team operational"]

    REQ --> VALIDATE
    VALIDATE --> SCAFFOLD
    SCAFFOLD --> YAML
    YAML --> DOCKER
    DOCKER --> WS
    WS --> INIT
    INIT --> SDK
    SDK --> READY
    READY --> ORG
    ORG --> DONE
```

The main assistant creates teams. All creation requests route through root's container manager, which validates depth limits (CON-01), team count (CON-02), and slug uniqueness.

---

## Common Folder

Every container ships with `/app/common/` baked into the Docker image. This folder provides baseline capabilities available to all agents regardless of team.

```
/app/common/
  +-- skills/          # Shared skill definitions (escalation, memory, health, etc.)
  +-- scripts/         # Utility helpers (send-email.py, http-client.ts, parse-rss.py)
  +-- templates/       # Standard formats (CLAUDE.md, agent definition, integration config)
```

Key properties:

- **Read-only.** Part of the Docker image. Agents read from it but cannot modify it.
- **One copy per container.** Not duplicated per agent or per workspace.
- **Team overrides.** A team skill with the same filename as a common skill takes precedence (full file shadow, not merge).
- **Scripts are I/O helpers.** Small utilities for common operations (HTTP, email, RSS) so integration configs do not reinvent these.

See [[Vision]] for how the common folder fits the three-layer architecture and [[Control-Plane]] for mount details.

---

## Loop Prevention and Rate Limiting

The control plane monitors agent behavior to detect and break runaway loops. This uses cheap, constant-time in-memory counters -- no LLM involvement for detection.

### Per-Agent Sliding Window Rate Limiter

Each agent has independent rate counters with configurable limits:

| Limit | Default | Scope |
|---|---|---|
| `max_team_creates_per_minute` | 5 | `create_team` calls per agent per minute |
| `max_task_dispatches_per_minute` | 30 | `create_task` / `dispatch_subtask` calls per agent per minute |
| `max_escalation_hops` | 10 | Hops per correlation ID before cycle is broken |

When a limit is exceeded, the action is rejected with a `RATE_LIMITED` error. The agent can retry after the window slides.

### Loop Detection

| Loop Type | Detection | Response |
|---|---|---|
| Retry loop | `max_retries` per task exceeded | Task fails terminal, escalated to main assistant |
| Team spawn loop | `create_team` rate exceeded | Rejected with `RATE_LIMITED` |
| Task flood | `create_task` / `dispatch_subtask` rate exceeded | Rejected with `RATE_LIMITED` |
| Circular escalation | Same correlation ID exceeds max hops | Cycle broken, escalated directly to user |
| Stuck agent | Heartbeat shows same task beyond timeout | SDK instance killed (SIGTERM then SIGKILL) |

### Anomaly Response Flow

When the orchestrator detects an anomaly, it pauses the offending agent or team, then notifies the main assistant via the normal dispatch mechanism. The main assistant decides whether to restart the agent, kill the team, or escalate to the user. The orchestrator does cheap monitoring; the main assistant does expensive reasoning only when needed.

---

## Event System

The control plane runs an in-memory pub/sub EventBus for internal system events. The EventBus decouples producers from consumers and enables the web portal to receive real-time updates.

Events are used for:

- **Heartbeat** -- 30-second agent status reports from all containers
- **Task state changes** -- transitions in the task state machine (pending, active, completed, etc.)
- **Container lifecycle** -- container created, ready, stopped, health check failed
- **Trigger firing** -- cron tick, webhook received, channel event matched, task completion detected
- **Org chart updates** -- agent or team created, modified, deleted

Events originate in any container but are relayed to root via WebSocket. Root's EventBus broadcasts to local subscribers (trigger scheduler, logging, web portal relay). The web portal receives events through a secondary WebSocket connection from the REST API server.

---

## Source Code Layout

```
src/
├── index.ts                    # Entry point (checks OPENHIVE_IS_ROOT)
├── control-plane/              # Root orchestration
│   ├── orchestrator.ts         # Unified orchestrator (runs in all containers)
│   ├── router.ts               # Two-tier routing (known routes + LLM fallback)
│   └── event-bus.ts            # In-memory pub/sub
├── containers/                 # Docker management (root-only)
│   ├── runtime.ts              # Container create/start/stop
│   ├── manager.ts              # Lifecycle coordination
│   └── health.ts               # Health checks, stuck agent detection
├── mcp/                        # MCP tool implementations
│   ├── tools/                  # ~22 tool handlers
│   ├── bridge.ts               # WebSocket <-> MCP bridge (call_id correlation)
│   └── registry.ts             # Tool registration and discovery
├── websocket/                  # WS server + hub
│   ├── server.ts               # WS hub server (root-only)
│   ├── hub.ts                  # Connection registry, message routing
│   └── connection.ts           # WS client (non-root containers)
├── storage/                    # SQLite + file storage (root-only)
│   ├── database.ts             # Drizzle ORM setup, WAL mode
│   ├── stores/                 # Per-entity stores (tasks, messages, logs, sessions)
│   └── migrations/             # Schema migrations
├── channels/                   # External messaging adapters (root-only)
│   ├── adapter.ts              # Channel adapter interface
│   ├── discord.ts              # Discord adapter
│   └── slack.ts                # Slack adapter
├── security/                   # Credentials, auth
│   └── key-manager.ts          # AES-256-GCM encryption, scope enforcement
└── types/                      # Shared TypeScript types
    └── index.ts                # Domain types, enums, interfaces
```

The same codebase ships in every container. The `OPENHIVE_IS_ROOT` environment variable controls which services start: root containers activate channels, database, REST API, WebSocket hub server, and Docker socket access. Non-root containers run only the orchestrator, agent executors, and WebSocket client.

---

## Cross-References

| Topic | Page |
|---|---|
| Design philosophy and three-layer rationale | [[Vision]] |
| Agent-as-Feature model | [[Agent-as-Feature]] |
| Control plane internals, workspace layout, provisioning | [[Control-Plane]] |
| Design invariants and structural rules | [[Design-Rules]] |
| Architecture decision log | [[Architecture-Decisions]] |
| Skill format, memory conventions, PROACTIVE.md | [[Skill-Standards]] |
| Full MCP tool catalog and schemas | [[MCP-Tools]] |
| Trigger and team YAML formats | [[Configuration-Schemas]] |
| Task status enum, database tables | [[Database-Schema]] |
| WebSocket message types, wire format | [[WebSocket-Protocol]] |
| Self-developing integration pattern | [[Self-Developing-Integrations]] |
| Runtime extension surfaces and taxonomy | [[Extensibility]] |
| Self-evolution stages and patterns | [[Self-Evolution]] |
