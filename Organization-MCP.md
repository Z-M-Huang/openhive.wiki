# Organization MCP Server (Control Plane)

The Org MCP Server is the sole authority for team orchestration. It owns the org tree, enforces parent-child communication boundaries, manages task admission, and provides audit trails.

## Tools

| Tool | Purpose | Who Can Call | Enforcement |
|---|---|---|---|
| `spawn_team(name, config?, init_context?, credentials?)` | Create a new `query()` session from config. Optionally passes user context and credentials to the team. Auto-queues a bootstrap task. | Any team (becomes parent) | Records parent-child in org tree. Validates config. Enforces `org` in mcp_servers. |
| `delegate_task(team, task, priority?)` | Send a task to a child team | Parent of target only | Validates caller is parent. Runs scope admission. Enqueues in priority queue. |
| `query_team(team, query)` | Synchronously query a child team and return its response | Parent of target only | Validates caller is parent. Runs scope admission. |
| `escalate(message)` | Send an issue to the caller's parent | Any team with a parent | Delivers to immediate parent only. Logged with correlation ID. |
| `send_message(target, msg)` | Direct message to parent or child | Any team | Validates target is caller's direct parent or child. |
| `get_status(team?)` | Query status of managed teams | Any team | Returns only the caller's own children. Shows queue depth, current task, pending tasks. |
| `shutdown_team(name)` | End a child team's session | Parent of target only | Persists pending tasks to SQLite. Marks team as idle. |

## Communication Flow

```mermaid
sequenceDiagram
    participant User
    participant Main as Main Agent
    participant Eng as Engineering
    participant FE as Frontend

    User->>Main: "Build a login page"
    Main->>Main: Decide: delegate to Engineering
    Main->>Eng: delegate_task("engineering", "Build login page")
    Note over Eng: Scope check passes (accepts: "development")
    Eng->>Eng: Decide: delegate UI work to Frontend
    Eng->>FE: delegate_task("frontend", "Build login page UI")
    FE->>FE: Execute task with react-dev subagent
    FE-->>Eng: Result: "Login page UI complete"
    Eng-->>Main: Result: "Login page complete"
    Main-->>User: "Login page is ready"
```

## Scope Admission Control

When `delegate_task` or `query_team` is called, the Org MCP runs scope validation **before** dispatching:

1. Load the target team's config — if config is missing or corrupt, **reject immediately** (fail-closed)
2. Extract keywords from the task/query description
3. Check against the target team's `scope.accepts` (must match at least one)
4. Check against `scope.rejects` (must match none)
5. If no keyword matches either list, the task is admitted (the agent decides)
6. If rejected, return an error to the caller immediately — the parent must re-route

When creating teams without a `config_path`, `scope_accepts` with at least one keyword is required. Without scope keywords, the team would reject all delegated tasks.

---

## Task Queue

Each team has a **priority admission-order queue** managed by the Org MCP in SQLite.

### Behavior

- One active session per team (no duplicate sessions for the same team)
- `delegate_task` adds tasks to the queue with an optional priority (default: `normal`)
- Tasks are ordered by priority level, then FIFO within the same priority
- **No mid-task preemption** -- only pending tasks can be reordered
- `get_status` returns queue depth, current task, and pending tasks
- Queue state is durable in SQLite -- survives container restarts

### Priority Levels

| Priority | Use Case |
|---|---|
| `critical` | Incidents, security alerts |
| `high` | User-facing requests, escalations |
| `normal` | Standard delegated work (default) |
| `low` | Background maintenance, cleanup |

---

## Escalation Scenarios

### Scenario 1: Cross-Branch Resource Access

Team B1 needs a log from Loggly, which only the Operations team (under Team A) has access to.

```mermaid
sequenceDiagram
    participant B1 as Team B1
    participant B as Team B (parent)
    participant Main as Main Agent
    participant A as Team A
    participant Ops as Operations

    B1->>B: escalate("Need Loggly log for incident #42")
    Note over B: No access to Operations (different branch)
    B->>Main: escalate("Team B1 needs Loggly log, outside our branch")
    Note over Main: Operations is under Team A
    Main->>A: delegate_task("Get Loggly log for incident #42")
    A->>Ops: delegate_task("Fetch log for incident #42")
    Note over Ops: Has loggly-mcp, fetches log
    Ops-->>A: Log data
    A-->>Main: Log data
    Main-->>B: Log data for Team B1
    B-->>B1: Log data
```

Cross-branch communication always traverses through the nearest common ancestor. No shortcuts -- unless rules define explicit shortcuts for common patterns.

### Scenario 2: Scope Rejection and Re-routing

A task is delegated to the wrong team.

```mermaid
sequenceDiagram
    participant Main as Main Agent
    participant OrgMCP as Org MCP Server
    participant Eng as Engineering

    Main->>OrgMCP: delegate_task("operations", "Refactor the auth module")
    Note over OrgMCP: Scope check: "refactor" matches operations rejects list
    OrgMCP-->>Main: REJECTED: "development" tasks outside operations scope
    Note over Main: Task never reached Operations. Re-route to Engineering.
    Main->>OrgMCP: delegate_task("engineering", "Refactor the auth module")
    Note over OrgMCP: Scope check passes (engineering accepts: "development")
    OrgMCP->>Eng: Dispatch task
    Eng->>Eng: Execute refactoring task
    Eng-->>Main: "Auth module refactored"
```

Scope rejection happens inside the Org MCP's `delegate_task` handler (code-enforced), **before** the task is dispatched to the target team. The target team never sees the rejected task. The parent receives the rejection error and must re-route.

### Scenario 4: Priority Queue Ordering

Multiple tasks arrive for the same team. Higher-priority tasks are processed first among pending tasks, but the currently executing task is never preempted.

```
Queue state for Engineering:

  [EXECUTING] Normal: "Add pagination to user list"     <-- not interrupted
  [PENDING]   Critical: "Fix production auth bug"        <-- next (highest priority)
  [PENDING]   High: "Review PR #42"                      <-- after critical
  [PENDING]   Normal: "Update README"                    <-- FIFO among normals
  [PENDING]   Normal: "Add logging to API routes"        <-- FIFO among normals
  [PENDING]   Low: "Clean up dead code"                  <-- last
```

### Scenario 5: Dynamic Team Creation

A new team is created on demand for a time-bound initiative, then shut down when no longer needed.

```mermaid
sequenceDiagram
    participant User
    participant Main as Main Agent
    participant OrgMCP as Org MCP Server
    participant MQ4 as marketing-q4 (new team)

    User->>Main: "We need a dedicated team for the Q4 marketing campaign"
    Main->>OrgMCP: spawn_team("marketing-q4", config)
    Note over OrgMCP: config = { description: "Q4 marketing campaign team",<br/>scope: { accepts: ["marketing", "campaign", "content"] },<br/>allowed_tools: ["Read", "Write", "Edit", "Glob", "Grep", "Bash"],<br/>provider_profile: "default-sonnet" }
    OrgMCP->>OrgMCP: Create .run/teams/marketing-q4/config.yaml + memory/
    OrgMCP->>MQ4: Spawn query() session
    OrgMCP->>OrgMCP: Auto-queue bootstrap task (critical priority)
    OrgMCP-->>Main: Team "marketing-q4" created
    Note over MQ4: Bootstrap task runs: team creates skills, memory, configures itself

    Main->>OrgMCP: delegate_task("marketing-q4", "Draft Q4 campaign brief")
    OrgMCP->>MQ4: Dispatch task
    MQ4->>MQ4: Execute campaign work
    MQ4-->>Main: "Q4 campaign brief complete"

    Note over Main: Campaign ends
    User->>Main: "Q4 campaign is over, shut down the marketing team"
    Main->>OrgMCP: shutdown_team("marketing-q4")
    OrgMCP->>OrgMCP: Persist pending tasks, archive memory
    OrgMCP-->>Main: Team "marketing-q4" shut down
```

Key points:

- `spawn_team` creates the config.yaml, writes credentials and init context to `memory/`, spawns the session, and auto-queues a bootstrap task.
- The new team inherits its parent's org-rules automatically (rule cascade applies).
- The new team's `scope.accepts` controls what tasks it will admit.
- All teams automatically get `org` in their `mcp_servers` list, ensuring they can escalate, delegate, and communicate.
- The bootstrap task triggers the team to create its own skills, memory, and configure itself based on the init context.
- When the initiative ends, `shutdown_team` persists any pending work and archives the team's memory for future reference.
- The team's config.yaml and memory remain on disk after shutdown. The team can be re-spawned later if needed.
