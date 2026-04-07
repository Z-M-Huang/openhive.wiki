# Trigger Engine

The Trigger Engine manages automated task dispatch via schedules, keyword detection, and message pattern matching. It uses a per-team keyed registry for dynamic add/replace/remove at runtime. Trigger configurations are stored in the SQLite `trigger_configs` table and managed via inline AI SDK tools.

## Trigger Types

| Type | Fires When | Example |
|---|---|---|
| `schedule` | Cron expression matches | `"0 9 * * *"` (daily at 9am) |
| `message` | Message matches regex pattern in a channel | Regex on incoming Discord messages |
| `keyword` | Specific keyword detected | `"deploy"`, `"incident"` |

## Trigger Management Tools

Triggers are created and managed via 6 inline AI SDK tools (defined in trigger-tools.ts). There is no file-based trigger configuration.

| Tool | Purpose | Who Can Call |
|---|---|---|
| `create_trigger(team, name, type, config, task, skill?, max_turns?, failure_threshold?)` | Create a new trigger in `pending` state | Parent of target team |
| `enable_trigger(team, trigger_name)` | Activate a pending or disabled trigger and register its handler | Parent of target team |
| `disable_trigger(team, trigger_name)` | Deactivate a trigger and unregister its handler | Parent of target team |
| `list_triggers(team)` | List all triggers and their states for a team | Parent of target team |
| `test_trigger(team, trigger_name, max_turns?)` | Fire a trigger once for testing without changing its state. Returns `taskId`. | Parent of target team |
| `update_trigger(team, trigger_name, config?, task?, max_turns?, failure_threshold?)` | Update trigger config, task, or settings without recreating | Parent of target team |

### Trigger State Machine

Triggers follow a three-state lifecycle:

```mermaid
stateDiagram-v2
    [*] --> pending : create_trigger
    pending --> active : enable_trigger
    active --> disabled : disable_trigger
    disabled --> active : enable_trigger
    active --> disabled : circuit breaker (auto)
```

- **pending** — created but not yet firing. Must be explicitly enabled.
- **active** — registered in the engine and firing on its configured schedule/pattern.
- **disabled** — deactivated. Can be re-enabled with `enable_trigger`.

### Updating Active Triggers

Use `update_trigger` to modify a trigger's config (e.g., cron expression), task text, `max_turns`, or `failure_threshold` without disabling and recreating it.

- If the trigger is **active**, handlers are atomically re-registered via `replaceTeamTriggers`
- If the trigger is **pending** or **disabled**, the update is stored and takes effect on next `enable_trigger`
- State and failure counters are NOT affected by updates

## Trigger Storage

Triggers are persisted in the SQLite `trigger_configs` table:

| Column | Type | Purpose |
|---|---|---|
| `id` | INTEGER PK | Auto-increment row ID |
| `team` | TEXT | Owning team name |
| `name` | TEXT | Trigger name (unique per team) |
| `type` | TEXT | `schedule`, `keyword`, or `message` |
| `config` | TEXT (JSON) | Type-specific config (e.g., `{"cron": "0 9 * * *"}`) |
| `task` | TEXT | Task to enqueue when trigger fires |
| `skill` | TEXT | Optional skill reference |
| `state` | TEXT | `pending`, `active`, or `disabled` |
| `max_turns` | INTEGER | Max SDK turns for the triggered task (default: 100) |
| `failure_threshold` | INTEGER | Consecutive failures before circuit breaker trips (default: 3) |
| `consecutive_failures` | INTEGER | Current failure count |
| `disabled_reason` | TEXT | Why the trigger was disabled (if applicable) |
| `created_at` | TEXT | ISO timestamp |
| `updated_at` | TEXT | ISO timestamp |

## Startup & Recovery

At bootstrap, the engine loads active triggers from SQLite:

1. `initTriggerEngine()` in `bootstrap-helpers.ts` creates the engine and calls `loadFromStore()`
2. `loadFromStore()` reads all rows from `trigger_configs` where `state = 'active'`
3. Active triggers are grouped by team and registered with their handlers (cron jobs, pattern matchers)
4. The engine starts — schedule handlers begin firing

There is no file scanning at startup. All trigger state lives in SQLite and survives restarts automatically.

## Execution Flow

1. Engine loads active triggers from SQLite at startup via `loadFromStore()`
2. Registers handlers per trigger type: `node-cron` for schedules, pattern matchers for keywords/messages
3. When a trigger fires, the engine calls `delegateTask(team, task)` to enqueue in SQLite task queue
4. Deduplication is enforced via SQLite — event IDs with TTLs prevent duplicate processing
5. Rate limiting per trigger source prevents runaway execution

## Per-Team Registry

The engine uses a `Map<string, TeamHandlerSet>` keyed by team name. This enables:

- **`replaceTeamTriggers(team, triggers)`** — atomically replace all triggers for a team (stops old schedule handlers, installs new ones, starts them if engine is running)
- **`removeTeamTriggers(team)`** — stop and remove all triggers for a team
- **`getTeamTriggerCount(team)`** — count triggers for a specific team
- **Team isolation** — removing one team's triggers does not affect another

On `shutdown_team`, triggers for that team are automatically removed — both the in-memory handlers (via `removeTeamTriggers`) and the persistent `trigger_configs` rows in SQLite (via `triggerConfigStore.removeByTeam`).

## Circuit Breaker

Each trigger has a configurable `failure_threshold` (default: 3). When a triggered task fails consecutively, the circuit breaker trips:

1. `reportTaskOutcome(team, triggerName, false)` increments the failure counter in `trigger_configs`
2. When `consecutive_failures >= failure_threshold`, the trigger is set to `disabled` state
3. The trigger is unregistered from the engine (stops firing)
4. `onTriggerDeactivated` callback notifies the system (logged as a warning)
5. A success resets the failure counter to 0

Disabled triggers can be re-enabled via the `enable_trigger` tool.

## Notification Routing & Policy

When a trigger fires, the originating channel ID is threaded through to the task queue via `sourceChannelId`. When conversation threading is active, a `topic_id` is also carried through for routing notifications to the correct topic (see [[Conversation-Threading]]). When the task completes, the notification is sent to the originating channel and topic.

- **Keyword/message triggers**: notification goes to the channel (and topic, if available) where the triggering message was received
- **Schedule triggers**: no originating channel or topic; `topic_id` is null. Notification routing depends on how the trigger was enabled
- **Tasks without a source channel**: logged as an error — every task should have a `sourceChannelId`

### LLM-Based Notification Decisions

When a triggered task completes, the LLM decides whether to notify the originating channel. The task prompt includes a notification instruction asking the agent to evaluate whether the result is worth reporting. The agent includes a JSON block in its response:

- `{"notify": true}` — the result is sent to the channel
- `{"notify": false}` — the result is stored in the task queue but not pushed to any channel

**Fail-safe:** If the LLM response does not contain a valid `{"notify": ...}` JSON block, the system defaults to delivering the notification. This ensures that malformed or unexpected responses never silently suppress important results.

The JSON block is **extracted and stripped** from the stored result text, so channel notifications and the task queue contain only the substantive content.

### Learning Trigger

A learning trigger drives the autonomous learning cycle for a team. Bootstrap creates a **disabled** learning trigger for every team (including the main team).

```
create_trigger(team, "learning-cycle", "schedule",
  { cron: "0 2 * * *", jitter_minutes: hash(team_name) % 31 },
  "Execute the learning-cycle skill",
  "learning-cycle")
```

This creates a nightly trigger (every day at 2am base time) with per-team jitter. The jitter is a 0–30 minute offset derived deterministically from a hash of the team name, so each team fires at a stable but slightly different time. This prevents all teams from firing simultaneously and creating a burst of web requests.

**Parent-only management.** The parent enables, disables, and updates the learning trigger. The team itself cannot modify its own learning schedule.

- `enable_trigger(team, "learning-cycle")` — activates the trigger so it fires on the next scheduled time
- `disable_trigger(team, "learning-cycle")` — stops future firings; if a learning session is currently in progress, it completes, but the next scheduled firing does not occur

If the team determines it needs a schedule change or different focus areas, it uses `escalate()` to request the adjustment from its parent.

**Non-notifying by default.** Schedule triggers have no `sourceChannelId`, so learning cycle results are not pushed to any channel. Results are stored in the task queue and the vault journal. This prevents routine learning activity from generating noise in communication channels.

**Escalation for significant findings.** When the learning cycle discovers something that warrants attention (a critical update to a dependency, a security advisory, a significant change in the team's domain), the agent calls `escalate()` to notify its parent. The parent then decides whether to propagate the finding further or take action. Routine findings are stored silently — only significant discoveries trigger escalation.
