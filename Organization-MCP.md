# Organization MCP Server (Control Plane)

The Org MCP Server is the sole authority for team orchestration. It owns the org tree, enforces parent-child communication boundaries, manages task routing, and provides audit trails.

## Tools

| Tool | Purpose | Who Can Call | Enforcement |
|---|---|---|---|
| `spawn_team(name, config?, init_context?, credentials?)` | Create a new `query()` session from config. Optionally passes user context and credentials to the team. Auto-queues a bootstrap task. | Any team (becomes parent) | Records parent-child in org tree. Validates config. Enforces `org` in mcp_servers. Bootstrap task inherits originating channel for notification routing. |
| `delegate_task(team, task, priority?)` | Send a task to a child team | Parent of target only | Validates caller is parent. Enqueues in priority queue. Threads originating channel for targeted notification routing. |
| `query_team(team, query)` | Synchronously query a child team and return its response | Parent of target only | Validates caller is parent. |
| `escalate(message)` | Send an issue to the caller's parent | Any team with a parent | Delivers to immediate parent only. Logged with correlation ID. |
| `send_message(target, msg)` | Direct message to parent or child | Any team | Validates target is caller's direct parent or child. |
| `get_status(team?)` | Query status of managed teams | Any team | Returns only the caller's own children. Shows queue depth, current task, pending tasks. |
| `list_teams(recursive?)` | List child teams with descriptions, scope keywords, and status for routing decisions | Any team | Returns only the caller's own children (and optionally their descendants). Provides team name, description, keywords, status, queue depth. |
| `get_credential(key)` | Retrieve a credential value at runtime | Any team with credentials | Returns the raw value from the team's `config.yaml` credentials section. Never logged or exposed in prompts. |
| `create_trigger(team, name, type, config, task, skill?, max_turns?, failure_threshold?, notify_policy?)` | Create a new trigger in `pending` state. `notify_policy`: `always` (default), `on_error`, or `never`. | Parent of target only | Validates caller is parent. Stores trigger config in SQLite `trigger_configs` table. |
| `enable_trigger(team, name)` | Activate a pending or disabled trigger | Parent of target only | Validates caller is parent. Sets state to `active`, registers handler in engine. |
| `disable_trigger(team, name)` | Deactivate a trigger | Parent of target only | Validates caller is parent. Sets state to `disabled`, unregisters handler. |
| `list_triggers(team)` | List all triggers and their states | Parent of target only | Returns trigger name, type, state, failure count for each trigger. |
| `test_trigger(team, name, max_turns?)` | Fire a trigger once for testing | Parent of target only | Enqueues task without changing trigger state. Supports `max_turns` override. |
| `update_team(team, scope_add?, scope_remove?)` | Add or remove scope keywords for a child team | Parent of target only | Validates caller is parent. Cannot leave team with zero scope. Returns resulting scope. |
| `update_trigger(team, trigger_name, config?, task?, max_turns?, failure_threshold?, notify_policy?)` | Update an existing trigger's config, task, or settings. `notify_policy`: `always`, `on_error`, or `never`. | Parent of target only | Validates caller is parent. If trigger is active, handlers are re-registered automatically. |
| `shutdown_team(name, cascade?)` | End a child team's session and clean up all team data | Parent of target only | Terminates session. Deletes all team-scoped DB rows (org_tree, scope_keywords, trigger_configs, task_queue, escalation_correlations, channel_interactions, team_status). Removes `.run/teams/{name}/` directory. With `cascade: true`, recursively shuts down all descendants depth-first. |
| **Browser Tools** (require `browser:` config) | | | |
| `browser_navigate(url)` | Navigate to a URL | Teams with `browser:` config | Gate 1: team must have `browser:` config. SSRF protection blocks private/reserved IPs. Domain allowlist enforced if `allowed_domains` specified. Proxied through BrowserRelay → @playwright/mcp. |
| `browser_snapshot()` | Take an accessibility snapshot of the current page | Teams with `browser:` config | Returns YAML accessibility tree with element refs. |
| `browser_screenshot()` | Take a visual screenshot | Teams with `browser:` config | Returns ImageContent (base64 PNG). |
| `browser_click(element?, ref?)` | Click an element on the page | Teams with `browser:` config | Uses element text or ref from snapshot. |
| `browser_type(text, element?, ref?)` | Type text into an element | Teams with `browser:` config | Targets element by text or ref. |
| `browser_go_back()` | Navigate back in browser history | Teams with `browser:` config | |
| `browser_go_forward()` | Navigate forward in browser history | Teams with `browser:` config | |
| `browser_close()` | Close the browser tab | Teams with `browser:` config | |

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
    Note over Eng: Matches keywords: "development"
    Eng->>Eng: Decide: delegate UI work to Frontend
    Eng->>FE: delegate_task("frontend", "Build login page UI")
    FE->>FE: Execute task with react-dev subagent
    FE-->>Eng: Result: "Login page UI complete"
    Eng-->>Main: Result: "Login page complete"
    Main-->>User: "Login page is ready"
```

## LLM-Driven Routing

Routing decisions are made by the LLM (parent agent), not by keyword-matching code. The `list_teams` tool provides the parent with all the information it needs to choose the right child team for a task.

### Workflow

1. Parent calls `list_teams(recursive: true)` to see its children (and optionally the full subtree)
2. Each entry includes: team name, description, scope keywords (as routing hints), status, and pending queue depth
3. The parent LLM reads the team descriptions and keywords, then decides which child best fits the task
4. Parent calls `delegate_task` or `query_team` targeting the chosen child

Scope keywords are stored in the `scope_keywords` SQLite table and serve as **routing hints** for the LLM — they help the parent agent understand what each team handles. There is no automated keyword-matching gate; the LLM makes the routing decision using the full context of the task and the available teams.

When creating teams without a `config_path`, providing `scope_accepts` keywords is recommended so that `list_teams` can surface useful routing metadata to parent agents.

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

### Scenario 2: LLM-Driven Re-routing

The parent agent uses `list_teams` to pick the right team. If the initial choice was wrong, the child team escalates back.

```mermaid
sequenceDiagram
    participant Main as Main Agent
    participant OrgMCP as Org MCP Server
    participant Eng as Engineering

    Main->>OrgMCP: list_teams(recursive: true)
    OrgMCP-->>Main: [{name: "operations", keywords: ["monitoring", "logs"]}, {name: "engineering", keywords: ["development", "refactor"]}]
    Note over Main: "Refactor" matches engineering's keywords. Route there.
    Main->>OrgMCP: delegate_task("engineering", "Refactor the auth module")
    OrgMCP->>Eng: Dispatch task
    Eng->>Eng: Execute refactoring task
    Eng-->>Main: "Auth module refactored"
```

Routing is an LLM decision. The parent inspects team descriptions and keywords from `list_teams`, then delegates to the best match. If a task reaches the wrong team, the child escalates back to its parent for re-routing.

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
    Note over OrgMCP: config = { description: "Q4 marketing campaign team",<br/>scope_accepts: ["marketing", "campaign", "content"],<br/>allowed_tools: ["Read", "Write", "Edit", "Glob", "Grep", "Bash"],<br/>provider_profile: "default-sonnet" }<br/>Scope keywords stored in SQLite scope_keywords table
    OrgMCP->>OrgMCP: Create .run/teams/marketing-q4/config.yaml + memory/
    OrgMCP->>MQ4: Spawn streamText() session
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
    OrgMCP->>OrgMCP: Terminate session, delete all team data
    OrgMCP-->>Main: Team "marketing-q4" shut down
```

Key points:

- `spawn_team` creates the config.yaml, writes credentials and init context to `memory/`, spawns the session, and auto-queues a bootstrap task.
- The new team inherits its parent's org-rules automatically (rule cascade applies).
- The new team's scope keywords (stored in SQLite) serve as routing hints visible via `list_teams`.
- All teams automatically get `org` in their `mcp_servers` list, ensuring they can escalate, delegate, and communicate.
- The bootstrap task triggers the team to create its own skills, memory, and configure itself based on the init context.
- When the initiative ends, `shutdown_team` fully removes the team: terminates the session, deletes all team-scoped DB rows (org_tree, scope_keywords, trigger_configs, task_queue, escalation_correlations, channel_interactions, team_status), and removes the `.run/teams/{name}/` directory.
- With `cascade: true`, all descendant teams are shut down depth-first before the parent is removed.
- Shutdown is a **destructive, permanent operation**. The team cannot be re-spawned after shutdown — it must be created fresh via `spawn_team`.
