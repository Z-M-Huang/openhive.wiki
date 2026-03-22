# Trigger Engine

The Trigger Engine (~250 lines) replaces ad-hoc cron with a formal system supporting multiple trigger types.

## Trigger Types

| Type | Fires When | Example |
|---|---|---|
| `schedule` | Cron expression matches | `"0 9 * * *"` (daily at 9am) |
| `message` | Message matches pattern in a channel | Regex on incoming Discord/Slack messages |
| `keyword` | Specific keyword detected | `"deploy"`, `"incident"` |
| `webhook` | HTTP POST received at endpoint | GitHub push event, PagerDuty alert |

## Configuration

```yaml
# /data/rules/triggers.yaml
triggers:
  - name: daily-standup
    type: schedule
    config:
      cron: "0 9 * * 1-5"       # weekdays at 9am
    team: operations
    task: "Run daily standup: check system health, report status"

  - name: deploy-keyword
    type: keyword
    config:
      pattern: "^!deploy\\s+"
      channels: ["engineering"]
    team: engineering
    skill: deploy
    task: "Deploy as requested"

  - name: github-push
    type: webhook
    config:
      path: "/hooks/github"
      secret_ref: GITHUB_WEBHOOK_SECRET
    team: engineering
    task: "Process push event: run tests and report"
```

## Execution Flow

1. Trigger Engine loads configs from `/data/rules/triggers.yaml` at bootstrap
2. Registers handlers per trigger type (node-cron for schedules, pattern matchers for messages, HTTP listeners for webhooks)
3. When a trigger fires, the engine calls `orgMcp.delegateTask(team, task)`
4. Deduplication is enforced via SQLite -- event IDs with TTLs prevent duplicate processing
5. Rate limiting per trigger source prevents runaway execution

## TypeScript Interface

```typescript
interface Trigger {
  type: 'schedule' | 'message' | 'keyword' | 'webhook';
  config: TriggerConfig;
}

interface TriggeredTask {
  name: string;
  triggers: Trigger[];
  team: string;
  skill?: string;
  task: string;
}
```
