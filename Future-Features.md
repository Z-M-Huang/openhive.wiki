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
```
Team Container                    Browser Service Container
  Agent SDK                         (openhive-browser)
    ↓ MCP call                      ┌──────────────────┐
    ↓                               │  MCP Server      │
  Container Orch ──── network ────► │  (stdio bridge)  │
    (MCP client)                    │       ↓          │
                                    │  Playwright      │
                                    │  (Chromium)      │
                                    └──────────────────┘
```

**Impact on current design:** None. New container, new MCP server config pattern (network-routed instead of local process). Existing WebSocket protocol, team config, and container management unchanged.

**Open questions:**
- Connection pooling (multiple teams sharing one browser instance)
- Resource limits for Chromium (memory, CPU, max concurrent pages)
- Security: sandboxing browser sessions per team (no cookie/state leakage)

---

## Trigger System (Cron + Webhooks + Events)

**Status:** Decided (approach), Conceptual (detailed config)
**Decision:** Triggers are "task sources" alongside user messages. They plug into the existing dispatch pipeline — a trigger creates a Task and dispatches it normally.

**Why:** Transforms OpenHive from reactive ("user asks → agents work") to proactive ("events happen → agents respond autonomously"). Critical for business automation.

**Trigger types:**

| Type | Source | Example |
|------|--------|---------|
| Cron | Time-based schedule | "Every Monday 9am, summarize metrics" |
| Webhook | External HTTP POST | GitHub PR opened → code review team |
| Channel event | Message pattern in a channel | New #support message → support team |
| Task completion | Another task finishes | Task A done → start Task B |

**Proposed config:**
```yaml
# in openhive.yaml (global triggers) or team.yaml (team-scoped)
triggers:
  - name: "weekly-report"
    type: "cron"
    schedule: "0 9 * * MON"
    target_team: "analytics-team"
    task:
      title: "Weekly metrics summary"
      prompt: "Summarize last week's key metrics..."

  - name: "pr-review"
    type: "webhook"
    path: "/hooks/github-pr"
    target_team: "code-review-team"
    task:
      title: "Review PR"
      prompt: "Review the following pull request: {{payload}}"
```

**Impact on current design:** None. New Go components (cron scheduler goroutine, webhook HTTP handler). Feeds into existing `GoOrchestrator.DispatchTask()`. No WebSocket, container, or protocol changes.

**Go implementation approach:**
- Cron: `github.com/robfig/cron/v3` — well-established, cron expression support
- Webhooks: new route group under `/api/v1/hooks/` in existing REST API
- Task completion triggers: EventBus subscriber that watches for `task.completed` events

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
- Policy resolution logic in Go ConfigManager
- Enforcement checks before task dispatch in GoOrchestrator
- No WebSocket, container, or protocol changes

**Open questions:**
- What policy fields beyond budget, rate limit, and approval?
- How does the user see effective policies per team? (web portal feature)
- How are policy violations reported? (block task? escalate to user? log warning?)

---

## Approval Gates

**Status:** Conceptual
**Why:** Human-in-the-loop for high-stakes actions. Agents propose, user approves, agents execute.

**Concept:** When a task exceeds a policy threshold (e.g., cost > $10, or task involves "deploy" or "send email"), the Go orchestrator pauses execution and sends an approval request to the user via their messaging channel.

**Flow:**
```
Agent completes work → task_result to Go
  ↓
Go checks policies → approval required
  ↓
Go sends approval request to user via channel
  (e.g., Discord message: "Backend Team wants to deploy v2.1. Approve? [Yes/No]")
  ↓
User responds → Go resumes or cancels task
```

**Impact:** New WebSocket message type (`approval_request` / `approval_response`). New state in task lifecycle (`awaiting_approval`). Policy enforcement in GoOrchestrator.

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

**Impact:** Go backend sends messages via existing channel adapters. Notification preferences in config. No protocol changes.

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

**Concept:** Periodic reports generated by querying TaskStore and LogStore. Could be: (a) a built-in Go report generator, (b) a dedicated "reporting team" that queries the database, or (c) web portal dashboards.

**Impact:** Read-only queries on existing data stores. Web portal UI additions. No protocol changes.

---

## Priority Queuing

**Status:** Conceptual
**Why:** Some tasks are urgent, some are background. When teams are busy, high-priority tasks should preempt.

**Impact:** Priority field on Task model (already has `Priority int` in schema). Queue ordering in GoOrchestrator. No protocol changes.

---

## Rate Limiting / Quotas

**Status:** Conceptual
**Why:** Prevent runaway costs from misconfigured or stuck agents.

**Concept:** Part of the policy inheritance system. Enforced in Go orchestrator before forwarding API calls (or tracked via cost estimation per task dispatch).

**Impact:** Integrated with policy system. Counter tracking in Go. No protocol changes.

---

## Architectural Impact Summary

Every feature above is **additive** to the current foundation:

```
Current Foundation (stable, no changes needed):
├── Two-layer orchestration (Go + Container)     ← untouched
├── WebSocket protocol                           ← untouched (minor additions only)
├── Container isolation (Docker)                 ← untouched
├── Team hierarchy (TIDs, AIDs, parent/child)    ← untouched
├── Config schemas (YAML)                        ← extended (new optional sections)
├── Task DAG                                     ← untouched (new fields only)
├── Heartbeat / monitoring                       ← untouched
├── Channel adapters                             ← untouched (reused for notifications)
└── GORM / SQLite stores                         ← untouched (new queries only)

New Components (all additive):
├── Browser service container                    ← new container, MCP bridge
├── Trigger scheduler                            ← new Go goroutine
├── Webhook handler                              ← new HTTP routes
├── Policy resolver                              ← new Go service
├── Policy enforcer                              ← checks in GoOrchestrator
├── Approval flow                                ← new task state + channel messages
├── Notification dispatcher                      ← uses existing channel adapters
└── Template loader                              ← new SDK tool + config copy
```
