# Self-Evolution

**Agents that observe, adapt, and improve -- with user consent.**

---

## Overview

Self-evolution is how OpenHive agents detect problems, propose fixes, consult the user, apply changes, and learn from outcomes. It is a **policy** (encoded in skills), not an **invariant** (enforced in code). Per [[Design-Rules]] INV-09, the LLM decides when and how to self-evolve; code provides the I/O surface and guardrails that make it safe.

Three distinct modes of self-evolution exist:

| Mode | Purpose | Trigger |
|---|---|---|
| **Self-Healing** | Fix broken things | Error spikes, integration failures, repeated task failures |
| **Self-Optimizing** | Improve working things | Inefficiency detected, recurring manual patterns |
| **Self-Extending** | Add new capabilities | Capability gap, unsupported user request |

Each mode follows the same seven-stage lifecycle but differs in what triggers it and what kind of change it produces.

---

## The Seven-Stage Lifecycle

Every self-evolution action -- whether healing, optimizing, or extending -- passes through seven stages. The cycle is continuous: outcomes from one pass feed detection in the next.

```mermaid
flowchart TD
    D["1. Detect<br/>Anomaly, inefficiency,<br/>or capability gap"]
    A["2. Analyze<br/>Root cause investigation"]
    P["3. Propose<br/>Generate fix options<br/>with trade-offs"]
    C["4. Consult<br/>Present to user for<br/>approval / rejection"]
    AP["5. Apply<br/>Execute approved change"]
    M["6. Monitor<br/>Observe outcomes,<br/>verify fix worked"]
    L["7. Learn<br/>Update memory,<br/>refine skills"]

    D --> A
    A --> P
    P --> C
    C -- "Approved" --> AP
    C -- "Rejected" --> A
    AP --> M
    M -- "Success" --> L
    M -- "Failed" --> A
    L --> D

    style D fill:#fff3e0,stroke:#e65100
    style C fill:#e8f5e9,stroke:#2e7d32
    style L fill:#e3f2fd,stroke:#1565c0
```

### Stage Details

| Stage | What Happens | Key Constraint |
|---|---|---|
| **1. Detect** | Agent notices an anomaly via proactive check, error pattern, health report, or user report | Detection uses existing mechanisms -- no new infrastructure |
| **2. Analyze** | Root cause investigation using logs, memory, configs, and available context | Agent reads, does not modify, during analysis |
| **3. Propose** | Generate structured fix options: what, why, impact, risk, rollback plan | Multiple options presented when trade-offs exist |
| **4. Consult** | Present proposal to user for approval, rejection, or modification | User must explicitly approve; timeout = wait, not auto-apply |
| **5. Apply** | Execute the approved fix: file write, tool call, config update, skill creation | Only the approved option is executed |
| **6. Monitor** | Observe outcomes over a defined window; verify fix worked | Auto-rollback if the fix introduces new failures |
| **7. Learn** | Update MEMORY.md with lessons; optionally refine skills for future cases | Memory write does not require approval (see Consultation Model) |

---

## Detection Mechanisms

Agents detect self-evolution opportunities through five channels. All five use existing infrastructure -- no dedicated "self-evolution detector" exists.

### 1. Proactive Checks (PROACTIVE.md)

Timer-driven checks dispatched by the control plane when an agent is idle. The agent's `PROACTIVE.md` defines what to look for: stale integrations, error log patterns, configuration drift, resource usage anomalies. See [[Skill-Standards]] for the PROACTIVE.md convention.

### 2. Task Failure Patterns

Repeated failures of the same task type indicate a systemic issue rather than a one-off error. The agent correlates failure reasons from memory and recent task history. Three failures of the same type within a sliding window triggers analysis.

### 3. Escalation Analysis

Patterns in what agents escalate reveal skill gaps. If team members repeatedly escalate the same category of question, the main assistant detects this pattern and proposes a skill or configuration change to handle it directly.

### 4. Health Monitoring

Heartbeat and health state changes trigger investigation. When a container transitions from `healthy` to `unhealthy` (three missed heartbeats per [[Design-Rules]] CON-06), the main assistant investigates root cause before the control plane kills the container.

### 5. Log Pattern Recognition

SDK hooks capture tool call errors, response latency spikes, and integration failure rates. An agent reviewing its daily logs during a proactive check can spot trends -- rising error rates, new error categories, or degrading response times -- that are invisible at the individual-task level.

---

## Three Self-Evolution Patterns

### Pattern 1: Self-Healing (Fix Broken Things)

**Trigger:** Error rate spike, integration failure, repeated task failures.

Self-healing addresses things that were working and have stopped. The agent's goal is to restore previous functionality, not improve it.

#### Worked Example: Slack Integration Token Expiry

A Slack integration begins returning `401 Unauthorized` on every `post_message` call. The sequence:

```mermaid
sequenceDiagram
    participant Agent as Main Assistant
    participant Logs as Daily Logs
    participant Int as Integration Config
    participant User as User
    participant WS as Workspace

    Agent->>Logs: 1. DETECT: Proactive check finds<br/>repeated 401 errors in Slack calls
    Agent->>Int: 2. ANALYZE: Read slack-notifications.yaml,<br/>check auth config, correlate with error timing
    Note over Agent: Root cause: SLACK_BOT_TOKEN expired
    Agent->>Agent: 3. PROPOSE: Generate fix options<br/>a) Rotate token via set_credential<br/>b) Disable integration until manual fix
    Agent->>User: 4. CONSULT: "Slack integration is failing<br/>due to expired token. I recommend<br/>rotating the credential. Approve?"
    User-->>Agent: "Yes, here is the new token"
    Agent->>WS: 5. APPLY: Call set_credential with new token
    Agent->>Int: 6. MONITOR: Test post_message,<br/>verify 200 OK response
    Agent->>WS: 7. LEARN: Write to MEMORY.md:<br/>"Slack tokens expire quarterly,<br/>schedule proactive check"
```

Key properties of self-healing:

- The fix restores previous behavior, not new behavior.
- Credential changes always require user approval (see Consultation Model).
- The agent adds a proactive check entry to catch the same issue earlier next time.

---

### Pattern 2: Self-Optimizing (Improve Working Things)

**Trigger:** Proactive check finds inefficiency, memory shows recurring manual pattern.

Self-optimizing addresses things that work but could work better. The agent identifies waste or repetition and proposes a structural improvement.

#### Worked Example: Recurring Three-Step Pattern

An agent notices (via memory review during a proactive check) that it dispatches the same three-step sequence -- fetch RSS, filter duplicates, format digest -- for every newsletter run. The sequence:

1. **Detect:** Proactive check reviews daily logs, finds the 3-step pattern executed 14 times in 14 days.
2. **Analyze:** Pattern is identical each time. No variation in steps, only in data.
3. **Propose:** Create a new `newsletter-digest` skill that encapsulates the three steps into a single skill execution. Estimated improvement: fewer tool calls, simpler task decomposition.
4. **Consult:** Present proposal to user. "I run the same 3-step newsletter pipeline every day. I can create a skill to encapsulate it. Approve?"
5. **Apply:** Write `newsletter-digest/SKILL.md` to workspace skills directory. Hot-reload picks it up.
6. **Monitor:** Next newsletter run uses the new skill. Verify output matches previous quality.
7. **Learn:** Write to MEMORY.md: "Created newsletter-digest skill to replace manual 3-step pipeline."

Key properties of self-optimizing:

- The system was already working; the change reduces friction.
- Skill creation within existing scope may proceed with user approval.
- The agent verifies output quality has not degraded after the change.

---

### Pattern 3: Self-Extending (Add New Capabilities)

**Trigger:** User request for unsupported feature, agent encounters a capability gap.

Self-extending addresses capabilities that do not exist yet. The agent proposes new teams, integrations, or skills to handle a request that falls outside current scope. This is where self-evolution meets the [[Agent-as-Feature]] pattern.

#### Worked Example: API Uptime Monitoring

A user asks: "Can you monitor our API endpoints and alert me if they go down?" No monitoring team or integration exists.

1. **Detect:** User request has no matching team (Tier 2 routing finds no scope match).
2. **Analyze:** Required capabilities: HTTP health checks (periodic), alerting (Slack or email). No existing team covers this. Common scripts include `http-client.ts` which handles HTTP requests.
3. **Propose:** Create an `api-monitor-team` with two agents (`health-checker`, `alerter`), a cron trigger (every 5 minutes), and a Slack integration for alerts. Present full blueprint with trade-offs.
4. **Consult:** Present the team blueprint. "I recommend creating a monitoring team. Here is the structure. Approve?"
5. **Apply:** Create team via `create_team`, bootstrap agents, load skills, configure trigger, develop Slack integration via the staged lifecycle (see [[Self-Developing-Integrations]]).
6. **Monitor:** Observe first few check cycles. Verify health checks execute and alerts fire correctly on simulated failure.
7. **Learn:** Write to MEMORY.md: "Created api-monitor-team for uptime monitoring. User prefers Slack alerts over email."

Key properties of self-extending:

- Requires the most user involvement -- new teams and integrations are high-impact changes.
- Uses [[Agent-as-Feature]] composition: Feature = Team + Agents + Skills + Triggers.
- New integrations follow the full staged lifecycle with sandbox testing.

---

## User Consultation Model

The Consult stage is the critical safety gate. The following table defines when user approval is required versus when agents may act autonomously.

### Approval Requirements

| Action | Approval Required? | Rationale |
|---|---|---|
| Create new integration | Yes (staged lifecycle) | External API access is high-risk |
| Create new team or agent | Yes | Structural change to the system |
| Change credentials | Yes | Security-critical |
| Create log sink plugin | No | Main assistant authorship only; restricted authorship replaces approval gate (see [[Plugin-System]]) |
| Modify integration config | Yes | Changes external API behavior |
| Write to MEMORY.md | No | Low-risk, agent-scoped, append-oriented |
| Update skills within existing scope | No (if `self_evolve` capability) | Team-scoped, hot-reloadable, revertible |
| Change log level | No | Operational, non-destructive |
| Create follow-up tasks | No | Normal task decomposition |

### Consultation Rules

1. **Same channel.** Consultation happens on the same channel the user communicates through (Discord, Slack, email, CLI). No side-channel surprises.
2. **Timeout behavior.** If the user does not respond, the agent **waits**. It does not auto-apply. The proposal remains pending indefinitely until the user acts.
3. **Rejection feedback.** When the user rejects a proposal, the agent loops back to the Analyze stage with the user's feedback as additional context. This avoids repeating the same rejected proposal.
4. **Modification.** The user can modify a proposal before approving. The agent applies the modified version, not its original.

---

## The PROPOSAL.md Convention

Agents can create `PROPOSAL.md` files in their workspace to document pending self-evolution changes. This convention parallels `PROACTIVE.md` (for periodic checks) and `MEMORY.md` (for learned context).

### Format

```markdown
## Proposal: Rotate Slack Bot Token

**Status:** pending

### Problem
Slack integration returning 401 Unauthorized on all post_message calls
since 2026-03-09T14:22Z. 47 consecutive failures logged.

### Options
1. **Rotate token** -- User provides new SLACK_BOT_TOKEN, agent updates
   via set_credential. Risk: low. Rollback: restore previous token.
2. **Disable integration** -- Deactivate slack-notifications until manual
   fix. Risk: none. Cost: no Slack alerts until resolved.

### Recommendation
Option 1. Token rotation is the standard fix for expired OAuth tokens.

### Risk Assessment
- Impact if applied: Slack integration restored within minutes.
- Impact if not applied: All Slack-dependent features remain broken.

### Rollback Plan
Previous token value is retained in credential store history.
Revert via set_credential with the previous version.
```

### Lifecycle

| Phase | PROPOSAL.md State |
|---|---|
| Propose | File created with `Status: pending` |
| Consult | User reviews (via conversation or directly in workspace) |
| Apply | Status updated to `approved`, changes executed |
| Reject | Status updated to `rejected`, feedback appended |
| Learn | Status updated to `archived`, lessons written to MEMORY.md |

Users can review proposal files directly in the workspace filesystem. This provides an audit trail of what the agent wanted to do, why, and what the user decided.

---

## Guardrails

Self-evolution operates within strict boundaries. The following table defines what agents can and cannot self-modify.

### Modification Boundaries

| Can Self-Modify (with appropriate approval) | Cannot Self-Modify (ever) |
|---|---|
| Skills in own workspace | MCP tool implementations |
| MEMORY.md (no approval needed) | Common folder (`/app/common/`) |
| Workspace files (work/, integrations/) | Docker image or container config |
| Integration configs (requires approval + staged lifecycle) | Other team workspaces |
| PROACTIVE.md check definitions | SQLite database directly |
| Log sink plugins (main assistant only) | Control plane code |

### Rate Limiting

Self-evolution actions are subject to the same rate limiting as all agent actions (see [[Architecture]]):

| Limit | Purpose |
|---|---|
| `max_team_creates_per_minute: 5` | Prevents runaway team spawning from self-extending |
| `max_task_dispatches_per_minute: 30` | Prevents task flooding during self-healing |
| Max proposals per hour (skill-defined) | Prevents proposal spam; configurable in self-evolution skill |

If an agent hits a rate limit during self-evolution, the action is rejected with `RATE_LIMITED`. The agent must wait for the window to slide before retrying.

### Rollback Guarantee

Every self-evolution action produces a revertible artifact:

| Action | Rollback Artifact |
|---|---|
| Skill creation | Delete the skill file; hot-reload removes it from registry |
| Skill modification | Previous version retained as `SKILL.md.bak` |
| Integration config change | Previous version retained as `<name>.yaml.v<N>` |
| Credential rotation | Previous credential in store history |
| Team creation | Team deletion via admin config portal; cascades workspace cleanup |

The agent records the rollback path in PROPOSAL.md before applying any change. If the Monitor stage detects that a fix introduced new failures, the agent executes the rollback automatically and re-enters the Analyze stage.

See [[Extensibility]] for the full boundary map governing what agents can and cannot modify across the system.

---

## Learning: Memory as Experience

The Learn stage closes the loop. Without it, agents fix the same problems repeatedly. Memory transforms point-in-time fixes into persistent knowledge.

### How Agents Store Lessons

Agents use the two-tier memory model described in [[Skill-Standards]]:

| Tier | File | Purpose in Self-Evolution |
|---|---|---|
| **Curated** | `MEMORY.md` | Distilled lessons: "X failed because Y; correct approach is Z" |
| **Daily log** | `YYYY-MM-DD.md` | Chronological record of detection, analysis, fix, outcome |

The pattern for a self-evolution memory entry:

```
## Lesson: Slack Token Expiry (2026-03-09)

- **Detected:** 401 errors on Slack post_message (47 consecutive failures)
- **Root cause:** SLACK_BOT_TOKEN expired after 90-day OAuth rotation window
- **Fix applied:** Rotated token via set_credential
- **Outcome:** Integration restored, verified with test message
- **Prevention:** Added quarterly proactive check for token expiry dates
```

### Propagation

The main assistant can propagate lessons downward to team member agents. When the main assistant learns a pattern that applies to a team, it updates the team-level context or creates a skill that encodes the lesson. Members pick up the change via hot-reload.

Propagation flows downward only -- consistent with the chain of command. Members do not push lessons upward directly; they escalate observations, and the main assistant decides whether to codify them.

### From Lessons to Skills

Repeated lessons indicate a pattern worth encoding as a skill. The progression:

```
Individual fix → MEMORY.md entry → Pattern recognized across multiple entries
→ Propose new skill → User approves → Skill created → Hot-reload
→ Future occurrences handled automatically
```

This is how self-evolution compounds: each cycle makes the next cycle faster and more autonomous (within the boundaries defined by the Consultation Model).

---

## Self-Evolution in Context

### Relationship to Agent-as-Feature

Self-extending is the self-evolution mode that creates new features. When an agent detects a capability gap and proposes a new team, it is applying the [[Agent-as-Feature]] pattern: Feature = Team + Agents + Skills + Triggers. Self-evolution provides the *detection and proposal* mechanism; Agent-as-Feature provides the *composition* model.

### Relationship to Self-Developing Integrations

When self-evolution requires connecting to a new external service, it delegates to the [[Self-Developing-Integrations]] pattern. The agent generates a declarative YAML config, which passes through the staged lifecycle (validate, smoke test, approve, activate). Self-evolution decides *that* a new integration is needed; the integration lifecycle handles *how* it is created safely.

### Relationship to the Plugin System

Log sink plugins in `workspace/plugins/sinks/` are another target for self-evolution. An agent that detects a gap in observability (e.g., no structured logging to an external service) can propose a new sink plugin. Plugin creation operates within the plugin security model (main-assistant-only authorship, workspace isolation). See [[Plugin-System]] for plugin architecture.

---

## State Diagram: Self-Evolution Modes

The following diagram shows how the three modes relate to system state:

```mermaid
stateDiagram-v2
    [*] --> Nominal : System operating normally

    Nominal --> Detect_Healing : Error spike / failure
    Nominal --> Detect_Optimizing : Inefficiency found
    Nominal --> Detect_Extending : Capability gap

    state "Self-Healing" as Healing {
        Detect_Healing --> Analyze_H : Investigate failure
        Analyze_H --> Propose_H : Generate fix
        Propose_H --> Consult_H : Ask user
        Consult_H --> Apply_H : Approved
        Consult_H --> Analyze_H : Rejected
        Apply_H --> Monitor_H : Observe
        Monitor_H --> Learn_H : Success
        Monitor_H --> Analyze_H : Rollback
    }

    state "Self-Optimizing" as Optimizing {
        Detect_Optimizing --> Analyze_O : Review patterns
        Analyze_O --> Propose_O : Suggest improvement
        Propose_O --> Consult_O : Ask user
        Consult_O --> Apply_O : Approved
        Consult_O --> Analyze_O : Rejected
        Apply_O --> Monitor_O : Verify quality
        Monitor_O --> Learn_O : Success
        Monitor_O --> Analyze_O : Rollback
    }

    state "Self-Extending" as Extending {
        Detect_Extending --> Analyze_E : Assess gap
        Analyze_E --> Propose_E : Design feature
        Propose_E --> Consult_E : Ask user
        Consult_E --> Apply_E : Approved
        Consult_E --> Analyze_E : Rejected
        Apply_E --> Monitor_E : Validate feature
        Monitor_E --> Learn_E : Success
        Monitor_E --> Analyze_E : Rollback
    }

    Learn_H --> Nominal
    Learn_O --> Nominal
    Learn_E --> Nominal
```

---

## Cross-References

| Topic | Page |
|---|---|
| System architecture and control plane | [[Architecture]] |
| Feature composition model (Team + Agents + Skills + Triggers) | [[Agent-as-Feature]] |
| Declarative integration creation and staged lifecycle | [[Self-Developing-Integrations]] |
| Modification boundaries and extensibility model | [[Extensibility]] |
| Log sink plugin architecture | [[Plugin-System]] |
| Design invariants (INV-09: invariants in code, policies in skills) | [[Design-Rules]] |
| Skill format, memory architecture, PROACTIVE.md convention | [[Skill-Standards]] |
