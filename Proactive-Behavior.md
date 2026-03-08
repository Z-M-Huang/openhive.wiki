# OpenHive - Proactive Behavior

## What Proactive Behavior Is

Agents don't just wait for instructions -- they can act autonomously on a schedule. Proactive behavior transforms OpenHive from reactive ("user asks, agents work") to proactive ("events happen, agents respond autonomously").

Each agent can have a [[Glossary#proactivemd]] file defining periodic checks. The [[Glossary#orchestrator]] reads this file on a configurable interval and dispatches a `proactive_check` task to the agent. The agent evaluates the checks and may create follow-up tasks using normal dispatch tools.

---

## Orchestrator-Driven Model

The proactive loop is **orchestrator-driven**, not agent-driven. The agent does not maintain its own timer or polling loop. Instead:

1. The orchestrator manages per-agent intervals
2. When the timer fires, the orchestrator reads the agent's `PROACTIVE.md` file
3. The orchestrator dispatches a `proactive_check` task to the agent
4. The agent receives it like any other task -- no special tools or timers needed

This design is fully compatible with the existing tool/role model where member agents receive tasks from above. The proactive loop is distinct from the health heartbeat (30-second status reports, see [[Design Rules#con-05]]). While heartbeats monitor container health, proactive loops give agents autonomous behavior on a configurable schedule.

---

## PROACTIVE.md Format

PROACTIVE.md is a plain Markdown file (no YAML frontmatter) describing the checks the agent should perform. It lives at `<workspace>/PROACTIVE.md`.

### Example

```markdown
## Checks

1. Check email inbox for unread messages. If any are urgent (from boss, contains "ASAP", or is a calendar invite), create a task to draft a reply.
2. Check if any scheduled social media posts failed to publish. If so, create a task to retry.
3. Review calendar for the next 24 hours. If there are conflicts, create a task to notify the user.
```

The content is free-form instructions that the agent interprets during its proactive check task. The agent decides which checks are actionable and may create follow-up tasks via normal `dispatch_task` or `dispatch_subtask` calls.

---

## Proactive Check Flow

```
Timer fires (per-agent interval, default 30 minutes)
  |
  v
Orchestrator checks agent status
  |
  +-- Agent busy? --> Skip check, log as proactive.skip
  |
  +-- Agent idle? --> Continue
      |
      v
Orchestrator reads <workspace>/PROACTIVE.md
  |
  v
Dispatches proactive_check task (with proactive_check_id for idempotency)
  |
  v
Agent evaluates checks
  |
  v
Agent may create follow-up tasks via normal dispatch
```

Each proactive task carries a `proactive_check_id` (date + agent [[Glossary#aid]]) to prevent duplicate dispatches if the timer fires while a previous check is still being processed.

---

## Skip-If-Busy

If the agent is busy when the timer fires, the proactive check is **skipped** -- not queued. The skip is logged with the event type `proactive.skip` for observability. This prevents a backlog of proactive checks from accumulating when an agent is handling long-running tasks.

The next check will fire at the next scheduled interval. No catch-up or retry is attempted for skipped checks.

---

## Configuration

Proactive behavior is configured per-agent via the `proactive_interval_minutes` field in the agent's entry in `team.yaml`:

```yaml
# In team.yaml agents list
agents:
  - aid: "aid-emailbot-abc12345"
    name: "email-monitor"
    provider: "default"
    model_tier: "sonnet"
    proactive_interval_minutes: 15    # check every 15 minutes
    skills: ["email-triage"]
```

### Interval Rules

| Setting | Value | Behavior |
|---------|-------|----------|
| Minimum interval | 5 minutes | Values below 5 are rejected (see [[Design Rules#con-07]]) |
| Default interval | 30 minutes | Used when `proactive_interval_minutes` is not set (see [[Design Rules#con-08]]) |
| Disabled | 0 | Set to `0` to disable proactive checks for this agent |

---

## See Also

- [[Configuration Schemas#agent-with-proactive-interval]] -- YAML configuration example
- [[Core Interfaces#proactiveloop]] -- `ProactiveLoop` interface (`start`, `stop`, `triggerNow`, `wasSkipped`)
- [[Architecture Decisions#decision-72]] -- proactive agent loop design decision
- [[Trigger System]] -- system-level triggers (complementary to agent-level proactive loops)
