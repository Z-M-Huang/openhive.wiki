# OpenHive - Trigger System

## What Triggers Are

Triggers are system-level automation that creates tasks automatically based on schedules, external events, or internal signals. They are "task sources" alongside user messages -- they plug into the existing dispatch pipeline. Triggers create tasks through the normal `dispatchTask()` flow with no special handling or bypass of existing [[Glossary#orchestrator]] logic.

Triggers complement agent-level [[Proactive Behavior]] (PROACTIVE.md). While proactive loops are per-agent and agent-driven, triggers are system-level and event-driven.

---

## Four Trigger Types

| Type | Source | Example | Implementation |
|------|--------|---------|----------------|
| `cron` | Time-based schedule | `0 9 * * MON` -- weekly Monday 9am | `node-cron` library |
| `webhook` | External HTTP POST | GitHub PR opened --> code review team | Fastify routes under `/api/v1/hooks/` |
| `channel_event` | Message pattern match in a channel | New #support message matching pattern --> support team | EventBus subscriber |
| `task_completion` | Another task finishes | Analytics task after data collection completes | EventBus subscriber |

> **Note on `channel_event`:** This trigger type replaces the informal "trigger pattern" concept previously used in channel configuration. It operates at a higher architectural level -- channel adapters emit events, and the [[Core Interfaces#triggerscheduler]] subscribes to them.

---

## Trigger Configuration

Triggers can be defined at two levels:

| Scope | Location | Use Case |
|-------|----------|----------|
| **Global** | `openhive.yaml` under `triggers:` | System-wide triggers (weekly reports, global webhooks) |
| **Team-scoped** | `team.yaml` under `triggers:` | Triggers specific to a team's domain |

### Global Triggers (openhive.yaml)

```yaml
# data/openhive.yaml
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

### Team-Scoped Triggers (team.yaml)

```yaml
# <workspace>/team.yaml
triggers:
  - name: "deploy-check"
    type: "task_completion"
    source_task_team: "build-team"
    target_team: "deploy-team"
    task:
      title: "Deploy latest build"
      prompt: "Deploy the completed build artifacts..."

  - name: "support-triage"
    type: "channel_event"
    channel: "discord"
    pattern: "help|support|issue"
    target_team: "support-team"
    task:
      title: "Triage support request"
      prompt: "Review and triage the incoming support message..."
```

### Trigger TypeScript Type

```typescript
interface Trigger {
  name: string;
  type: 'cron' | 'webhook' | 'channel_event' | 'task_completion';
  enabled?: boolean;              // default true
  schedule?: string;              // cron expression (for type: cron)
  path?: string;                  // webhook URL path (for type: webhook)
  channel?: string;               // channel name (for type: channel_event)
  pattern?: string;               // message pattern (for type: channel_event)
  source_task_team?: string;      // team slug (for type: task_completion)
  target_team: string;            // team to dispatch task to
  task: TriggerTask;
}

interface TriggerTask {
  title: string;
  prompt: string;                 // supports {{payload}} template for webhooks
  priority?: number;
}
```

---

## Architecture

The following diagram shows how each trigger type feeds into the TriggerScheduler, which creates tasks through the normal dispatch pipeline:

```mermaid
graph LR
    Cron["node-cron\n(schedule)"]
    WH["Fastify\n(/api/v1/hooks/)"]
    EB["EventBus\n(channel_event,\ntask_completion)"]
    TS["TriggerScheduler"]
    Disp["Orchestrator\n.dispatchTask()"]
    DAG["Task DAG"]

    Cron --> TS
    WH --> TS
    EB --> TS
    TS -->|"creates Task"| Disp
    Disp --> DAG
```

### Trigger Type Details

| Type | How It Works |
|------|-------------|
| `cron` | `node-cron` schedules a callback. On fire, TriggerScheduler creates a task and dispatches to `target_team`. |
| `webhook` | Fastify registers a route at `/api/v1/hooks/<path>`. On HTTP POST, the payload is injected into the task prompt via `{{payload}}` template syntax. |
| `channel_event` | TriggerScheduler subscribes to the EventBus for channel message events. When a message matches the `pattern` regex in the specified `channel`, a task is created. |
| `task_completion` | TriggerScheduler subscribes to the EventBus for task completion events. When a task in `source_task_team` completes, the configured follow-up task is dispatched. |

### Runtime Management

The [[Core Interfaces#triggerscheduler]] supports runtime modification of triggers:

- `start(triggers)` -- initializes all configured triggers on orchestrator startup
- `stop()` -- tears down all running triggers on shutdown
- `addTrigger(trigger)` -- adds a trigger at runtime (e.g., when a team is created)
- `removeTrigger(name)` -- removes a trigger at runtime (e.g., when a team is deleted)
- `listActive()` -- returns current trigger state including next fire time for cron triggers

---

## See Also

- [[Configuration Schemas#trigger-configuration-examples]] -- full YAML configuration examples
- [[Core Interfaces#triggerscheduler]] -- `TriggerScheduler` interface and `TriggerStatus` type
- [[Architecture Decisions#decision-76]] -- trigger system promoted to core architecture
- [[Proactive Behavior]] -- complementary agent-level autonomous behavior
