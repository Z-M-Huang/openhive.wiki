# Workflow Durability and Recovery

## What Is Durable (SQLite at `.run/openhive.db`)

| State | Persisted In | Purpose |
|---|---|---|
| Org tree (parent-child relationships) | SQLite `org_tree` | Rebuild hierarchy on restart |
| Task queues (status, priority, correlation IDs) | SQLite `task_queue` | Resume pending work |
| Team status (active/idle/shutdown) | SQLite `team_status` | Know which teams to re-spawn. Cleaned up on `shutdown_team`. |
| Trigger dedup state (event IDs, TTLs) | SQLite `trigger_dedup` | Prevent duplicate processing |
| Trigger configurations (state, circuit breaker) | SQLite `trigger_configs` | Restore active triggers on restart |
| Escalation correlation IDs | SQLite `escalation_correlations` | Track cross-team workflows |
| Channel interactions (message log) | SQLite `channel_interactions` | Audit trail of channel I/O. Stores direction, channelId, userId/teamId, contentSnippet (2000 char cap), contentLength, createdAt. 24-hour retention enforced by periodic cleanup via `cleanOlderThan()`. |

## What Is Removed on `shutdown_team`

When a team is shut down, **all** its team-scoped data is permanently deleted:
- `org_tree`, `scope_keywords`, `team_status` rows
- `trigger_configs` rows (and in-memory trigger handlers)
- `task_queue` rows (pending, running, and completed)
- `escalation_correlations` rows (both source and target directions)
- `channel_interactions` rows
- `.run/teams/{name}/` directory (config, memory, skills, rules)

System-global tables (`trigger_dedup`, `log_entries`) are **not** affected by team shutdown.

With `cascade: true`, all descendant teams are cleaned depth-first before the parent.

## What Is Disposable

- Session state (AI SDK sessions are ephemeral)
- In-flight conversation context (rebuilt from memory + rules + recent channel interactions at re-spawn)

## Restart Recovery

```mermaid
flowchart TD
    A[Container starts] --> B[Bootstrap loads config]
    B --> C[Load org tree from SQLite]
    C --> D{Pending tasks in queue?}
    D -->|Yes| E[Re-spawn team sessions from config.yaml]
    D -->|No| F[Start main agent only]
    E --> G[Feed pending tasks to re-spawned sessions]
    G --> H[Resume trigger engine]
    F --> H
    H --> I[Load triggers from SQLite trigger_configs]
    I --> J[System operational]
```

On restart:
1. Load org tree from SQLite (who are the teams, what are the parent-child relationships)
2. Re-spawn sessions from `.run/teams/{name}/config.yaml` for teams with pending tasks (sessions are never resumed -- always fresh)
3. Re-queue pending tasks from SQLite state
4. Memory files provide context continuity across the fresh sessions
5. Load active triggers from SQLite `trigger_configs` table via `triggerEngine.loadFromStore()`
6. Resume the Trigger Engine (schedule handlers start firing)

## Crash During Task Execution

If a session dies mid-task (container restart, OOM kill, unexpected exception, etc.), the system recovers automatically:

1. **Session is lost.** The SDK `query()` session is disposable -- there is nothing to resume.
2. **Org MCP detects the loss.** Either a periodic health check discovers the session is gone, or the next `delegate_task` / `get_status` call targeting that team fails.
3. **Task marked as failed.** The Org MCP updates the task's status in SQLite to `failed` with reason `session_lost`.
4. **Task re-queued.** The failed task is re-inserted into the team's priority queue with its original priority.
5. **Fresh session spawned.** The Org MCP reads the team's `.run/teams/{name}/config.yaml` and creates a new `query()` session (same process as on-demand spawning).
6. **Re-queued task dispatched.** The new session picks up the re-queued task from the priority queue.
7. **Memory provides continuity.** The team's per-team memory files (`MEMORY.md`, `decisions.md`, `lessons.md`) give the fresh session context from before the crash.

```
Task executing in session
        |
    Session dies (OOM, restart, etc.)
        |
    Org MCP detects session_lost
        |
    Task status -> "failed" (reason: session_lost)
        |
    Task re-queued with original priority
        |
    Fresh session spawned from .run/teams/{name}/config.yaml
        |
    Task dispatched to new session
        |
    Memory files provide pre-crash context
```

**No manual intervention is required.** The only observable effect is that the task takes longer (it restarts from the beginning, not from a mid-task checkpoint). If the same task fails repeatedly (configurable threshold, default: 3), it is marked as `permanently_failed` and escalated to the parent team.

## Automated Backups

Nightly SQLite backup. Database file: `.run/openhive.db`. Backups written to `.run/backups/`. Backup encryption key stored separately from backup data.

---

## Scenario 5: Restart Recovery

See also [[Durability-Recovery]] restart flow above. The recovery sequence applies identically whether the container was stopped gracefully or crashed unexpectedly. The key guarantee: **no pending task is lost** as long as it was enqueued in SQLite before the crash.
