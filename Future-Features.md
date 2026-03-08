# OpenHive - Future Features

Features identified during architecture planning. All are **additive** — they extend the current foundation without restructuring it. Each requires a design spike before implementation.

## Status Legend

| Status | Meaning |
|--------|---------|
| Decided | Design direction chosen, ready for detailed spec when needed |
| Conceptual | High-level idea, needs design spike |

---

## Browser Service (Shared Sidecar + MCP Bridge)

**Status:** Decided
**Decision:** Option C — dedicated `openhive-browser` container running Playwright, exposed as an MCP-compatible server over the Docker network. Teams configure it like any MCP server but traffic routes to the shared container.

**Why:** Many websites block AI-specific user agents. A headless browser (Playwright/Chromium) renders pages like a real browser, handling JavaScript-heavy sites and basic bot detection. Running it as a shared service avoids bloating every team container with ~400MB of Chromium.

**Architecture:**

```mermaid
graph LR
    SDK["Agent SDK"]
    MCP["MCP Call"]
    Orch["Container\nOrchestrator"]
    Net["Docker Network"]
    Server["MCP Server"]
    PW["Playwright"]
    Chrome["Chromium"]
    Web["Web"]

    subgraph Team Container
        SDK --> MCP --> Orch
    end

    Orch -->|network| Net

    subgraph Browser Service Container
        Net --> Server --> PW --> Chrome
    end

    Chrome --> Web
```

**Impact on current design:** None. New container, new MCP server config pattern (network-routed instead of local process). Existing WebSocket protocol, team config, and container management unchanged.

**Open questions:**
- Connection pooling (multiple teams sharing one browser instance)
- Resource limits for Chromium (memory, CPU, max concurrent pages)
- Security: sandboxing browser sessions per team (no cookie/state leakage)

---

## ~~Trigger System (Cron + Webhooks + Events)~~

**Status:** Promoted to Core Architecture (Decision 76)

The Trigger System has been promoted from a future feature to a core architectural component. See:
- [[Trigger System]]
- [[Configuration Schemas#trigger-configuration-examples]]
- [[Core Interfaces#triggerscheduler]]
- [[Architecture Decisions#decision-76-trigger-system-promoted-to-core-architecture]]

---

## Policy Inheritance (Metadata + Rules)

**Status:** Conceptual
**Decision direction:** Cascading policy system where root-level policies are inherited by all teams, with rule-based overrides and a "narrow only" default (child teams can restrict but not widen parent limits).

**Why:** Business-critical for cost control, approval workflows, rate limiting, and compliance. Without inherited policies, each team's limits must be configured manually and independently.

**Concept:**
```yaml
# openhive.yaml — root-level policies (inherited by all teams)
policies:
  budget:
    max_usd_per_task: 5.00
    max_usd_per_day: 100.00
  rate_limit:
    max_api_calls_per_hour: 500
  approval:
    require_approval_above_usd: 10.00

# Rules that modify policies for specific teams/patterns
policy_rules:
  - match: { team: "research-*" }       # glob pattern on team slug
    override:
      budget:
        max_usd_per_task: 20.00          # research gets more budget
  - match: { model_tier: "opus" }
    override:
      approval:
        require_approval_above_usd: 5.00 # opus tasks need approval sooner
```

**Inheritance model:**
```
Root policies (openhive.yaml)
  ↓ inherited by all teams (default)
  ↓ policy_rules can override per team/pattern
Team A (inherits root, may have rule overrides)
  ↓ inherited by child teams
  Team A1 (gets Team A's effective policies)
```

**Resolution at runtime:**
1. Start with root policies
2. Apply matching `policy_rules` top-to-bottom (last match wins per field)
3. Walk down parent chain — each level can narrow (not widen) unless `allow_override: true`

**Enforcement model (narrow only by default):**

| Model | Behavior | Config |
|-------|----------|--------|
| Narrow only (default) | Child can set $50/day but not $200/day if parent says $100/day | Default |
| Widen with flag | Specific fields can be widened by child teams | `allow_override: true` per policy field |

**Impact on current design:** Minimal. Requires:
- `policies` and `policy_rules` sections in config schemas (can be added as empty/optional)
- Policy resolution logic in ConfigManager
- Enforcement checks before task dispatch in Orchestrator
- No WebSocket, container, or protocol changes

**Open questions:**
- What policy fields beyond budget, rate limit, and approval?
- How does the user see effective policies per team? (web portal feature)
- How are policy violations reported? (block task? escalate to user? log warning?)

---

## Approval Gates

**Status:** Conceptual
**Why:** Human-in-the-loop for high-stakes actions. Agents propose, user approves, agents execute.

**Concept:** When a task exceeds a policy threshold (e.g., cost > $10, or task involves "deploy" or "send email"), the backend orchestrator pauses execution and sends an approval request to the user via their messaging channel.

**Flow:**
```
Agent completes work → task_result to backend
  ↓
Backend checks policies → approval required
  ↓
Backend sends approval request to user via channel
  (e.g., Discord message: "Backend Team wants to deploy v2.1. Approve? [Yes/No]")
  ↓
User responds → backend resumes or cancels task
```

**Impact:** New WebSocket message type (`approval_request` / `approval_response`). New state in task lifecycle (`awaiting_approval`). Policy enforcement in Orchestrator.

---

## Notifications & Alerts

**Status:** Conceptual
**Why:** User shouldn't have to watch the web portal. Push results to their messaging channels.

**Types:**
- Task completed (success or failure)
- Escalation reached user level
- Budget threshold approaching
- Container unhealthy
- Approval needed (see above)

**Impact:** Backend sends messages via existing channel adapters. Notification preferences in config. No protocol changes.

---

## Templates (Team Blueprints)

**Status:** Conceptual
**Why:** Reduces friction for common team setups. "Create a dev team" from a template instead of configuring from scratch.

**Concept:** Pre-defined team configurations (team.yaml + agent files + skills) stored in a `data/templates/` directory or loaded from URLs. Assistant uses `create_team_from_template` SDK tool.

**Impact:** New SDK custom tool, template storage, config copying. No protocol changes.

---

## Reporting & Analytics

**Status:** Conceptual
**Why:** Business needs visibility into what teams accomplished, costs, performance.

**Concept:** Periodic reports generated by querying TaskStore and LogStore. Could be: (a) a built-in backend report generator, (b) a dedicated "reporting team" that queries the database, or (c) web portal dashboards.

**Impact:** Read-only queries on existing data stores. Web portal UI additions. No protocol changes.

---

## Priority Queuing

**Status:** Conceptual
**Why:** Some tasks are urgent, some are background. When teams are busy, high-priority tasks should preempt.

**Impact:** Priority field on Task model (already has `priority` in schema). Queue ordering in Orchestrator. No protocol changes.

---

## Rate Limiting / Quotas

**Status:** Conceptual
**Why:** Prevent runaway costs from misconfigured or stuck agents.

**Concept:** Part of the policy inheritance system. Enforced in the backend orchestrator before forwarding API calls (or tracked via cost estimation per task dispatch).

**Impact:** Integrated with policy system. Counter tracking in backend. No protocol changes.

---

## Container Resource Limits

**Status:** Conceptual
**Why:** Prevent a single team container from exhausting host resources (memory, CPU). Important for stability when multiple teams run concurrently on the same host.

**Concept:**
```yaml
# in openhive.yaml — default resource limits for all team containers
container_defaults:
  resources:
    memory: "512m"
    cpus: "1.0"
    pids_limit: 100

# in team.yaml — per-team override (can narrow, not widen, unless allowed)
resources:
  memory: "2g"
  cpus: "2.0"
```

Mapped to Docker `--memory`, `--cpus`, `--pids-limit` flags in `ContainerRuntime.createContainer()`. OOM-killed containers are detected via Docker events and reported as container failure (existing health monitoring handles recovery).

**Impact:** Extension to `ContainerConfig` type and `ContainerRuntime` implementation. New fields in `openhive.yaml` (`container_defaults`) and `team.yaml` (`resources`). No protocol changes.

**Open questions:**
- Should resource limits be part of the policy inheritance system?
- What's the default behavior when a container is OOM-killed — automatic restart or escalate to user?

---

## SDK Session Persistence

**Status:** Conceptual
**Why:** If a container restarts mid-task, can the agent resume its Claude Agent SDK session or must it restart from scratch? Currently, a container restart means all in-flight agent work is lost and tasks are reset to `pending`.

**Concept:** Persist SDK session IDs in SQLite (via `SessionStore`). On container restart, pass previous session ID to the SDK for resume attempt. Falls back to a fresh session if resume fails. This would allow agents to pick up where they left off after transient container failures.

**Dependencies:** Requires Claude Agent SDK to support session resume (SDK v0.2 capabilities need validation via spike).

**Impact:** New field in `SessionStore` (`sdk_session_id`), extension to `container_init` message (optional `resume_sessions` field). Minor protocol addition. No changes to orchestrator, task DAG, or WebSocket hub.

---

## Architectural Impact Summary

Every feature above is **additive** to the current foundation:

The diagram below shows how the stable foundation components support all planned new features without restructuring:

```mermaid
graph TB
    subgraph foundation["Current Foundation (stable, no changes needed)"]
        Orch["Unified Orchestrator\n← untouched"]
        WS["WebSocket Protocol\n← untouched"]
        Docker["Container Isolation\n(Docker) ← untouched"]
        Hierarchy["Team Hierarchy\n(TIDs/AIDs) ← untouched"]
        Config["Config Schemas\n(YAML) ← extended"]
        DAG["Task DAG\n← untouched"]
        HB["Heartbeat /\nMonitoring ← untouched"]
        Channels["Channel Adapters\n← untouched"]
        DB["Drizzle ORM /\nSQLite ← untouched"]
    end

    subgraph new["New Components (all additive)"]
        Browser["Browser Service"]
        PolicyR["Policy Resolver"]
        PolicyE["Policy Enforcer"]
        Approval["Approval Flow"]
        Notify["Notification\nDispatcher"]
        Template["Template Loader"]
        ResLimits["Resource Limits"]
        SessResume["Session Resume"]
    end

    Browser -->|"MCP bridge"| Docker
    PolicyR -->|"reads"| Config
    PolicyE -->|"checks in"| Orch
    Approval -->|"new task state"| Channels
    Notify -->|"reuses"| Channels
    Template -->|"SDK tool"| Config
    ResLimits -->|"Docker flags"| Docker
    SessResume -->|"persists to"| DB
```
