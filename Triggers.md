# Trigger Engine

The Trigger Engine manages automated task dispatch via schedules, keyword detection, and message pattern matching. It uses a per-team keyed registry for dynamic add/replace/remove at runtime. Trigger configurations are stored in the SQLite `trigger_configs` table and managed exclusively via MCP tools.

## Trigger Types

| Type | Fires When | Example |
|---|---|---|
| `schedule` | Cron expression matches | `"0 9 * * *"` (daily at 9am) |
| `message` | Message matches regex pattern in a channel | Regex on incoming Discord/CLI messages |
| `keyword` | Specific keyword detected | `"deploy"`, `"incident"` |

## Trigger Management Tools

Triggers are created and managed via 6 MCP tools in the Organization MCP Server. There is no file-based trigger configuration.

| Tool | Purpose | Who Can Call |
|---|---|---|
| `create_trigger(team, name, type, config, task)` | Create a new trigger in `pending` state | Parent of target team |
| `enable_trigger(team, name)` | Activate a pending or disabled trigger and register its handler | Parent of target team |
| `disable_trigger(team, name)` | Deactivate a trigger and unregister its handler | Parent of target team |
| `list_triggers(team)` | List all triggers and their states for a team | Parent of target team |
| `test_trigger(team, name)` | Fire a trigger once for testing without changing its state | Parent of target team |
| `update_trigger(team, name, config?, task?)` | Update trigger config, task, or settings without recreating | Parent of target team |

### Trigger State Machine

Triggers follow a three-state lifecycle:

```
create_trigger       enable_trigger
    ┌──────┐       ┌──────────┐
    │pending│──────>│  active  │
    └──────┘       └──────────┘
                     │       ^
       disable_trigger│       │enable_trigger
                     v       │
                   ┌──────────┐
                   │ disabled  │
                   └──────────┘
                     ^
                     │ circuit breaker (auto)
                     │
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

On `shutdown_team`, triggers for that team are automatically removed.

## Circuit Breaker

Each trigger has a configurable `failure_threshold` (default: 3). When a triggered task fails consecutively, the circuit breaker trips:

1. `reportTaskOutcome(team, triggerName, false)` increments the failure counter in `trigger_configs`
2. When `consecutive_failures >= failure_threshold`, the trigger is set to `disabled` state
3. The trigger is unregistered from the engine (stops firing)
4. `onTriggerDeactivated` callback notifies the system (logged as a warning)
5. A success resets the failure counter to 0

Disabled triggers can be re-enabled via the `enable_trigger` MCP tool.

## Notification Routing

When a trigger fires from an inbound message (keyword or message type), the originating channel ID is threaded through to the task queue. When the task completes, the notification is sent only to that channel — not broadcast to all connected channels.

- **Keyword/message triggers**: notification goes to the channel where the triggering message was received
- **Schedule triggers**: no originating channel; notifications use fallback broadcast
- **Tasks without a source channel**: notifications broadcast to all connected channels (backward compatible)
