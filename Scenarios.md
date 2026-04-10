# Scenarios

End-to-end operational walkthroughs. Each scenario shows the complete flow from user action to final result, including failure modes and system behavior. For component details, see the linked pages.

> **Convention:** Scenarios show the _flow_ (who calls what, in what order). They do not duplicate component documentation -- they link to the canonical pages for details.

---

## 1. User Creates a Team (spawn_team)

### Happy Path

1. User messages: "Create a QA team"
2. Main agent decides to spawn a child team -- calls `spawn_team(name: "qa", description: "...", scope_accepts: ["testing and QA automation", "end-to-end test strategy"], init_context: "...")`
3. `spawn_team` handler (see [[Organization-Tools#org-tools.ts]]):
   - a. Validates: name not already in org tree (spawn-team.ts:92 -- duplicate check **before** scaffolding)
   - b. Scaffolds directory: `.run/teams/qa/` with `config.yaml`, `org-rules/`, `team-rules/` (including `team-context.md`), `skills/`, `subagents/`
   - c. Registers in org tree (SQLite `org_tree` table)
   - d. Stores scope keywords (SQLite `scope_keywords` table)
   - e. Auto-queues bootstrap task (type: `bootstrap`, priority: critical)
4. TaskConsumer picks up bootstrap task -- fresh `handleMessage()` call processes `init_context`
5. Bootstrap completes -- summary notification: `[qa] Team bootstrapped and ready`
6. Parent sees via `get_status`: `(initializing)` while bootstrap runs, then active after

### Failure: Duplicate Team Name

`spawn_team` rejects at step 3a (before any scaffolding occurs)
- --> Returns error: `Team 'qa' already exists`
- --> No filesystem or SQLite changes made

### Failure: Scaffolding Fails (disk full, permission error)

Step 3a passes, 3b fails mid-way
- --> Rollback: removes partially scaffolded directory, returns error to parent
- --> No partial state left in SQLite or filesystem (spawn-team.ts rollback logic)

### Failure: Bootstrap Task Fails

Steps 3a-3e succeed, but bootstrap session hits `max_turns` or errors in step 4
- --> Task marked `failed`; parent sees "Bootstrap failed" via `get_status`
- --> Team exists in org tree but may need manual intervention or `shutdown_team`

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Main as Main Agent
    participant Handler as spawn_team handler
    participant FS as Filesystem
    participant DB as SQLite
    participant TC as TaskConsumer
    participant QA as QA Session

    User->>Main: "Create a QA team"
    Main->>Handler: spawn_team(name:"qa", ...)
    Handler->>DB: Check org_tree for "qa"
    alt Duplicate name
        DB-->>Handler: exists
        Handler-->>Main: Error: "Team 'qa' already exists"
    else Name available
        DB-->>Handler: not found
        Handler->>FS: Scaffold .run/teams/qa/
        Handler->>DB: Insert org_tree + scope_keywords
        Handler->>DB: Enqueue bootstrap task (critical)
        Handler-->>Main: Success: team created
        TC->>DB: Dequeue bootstrap task
        TC->>QA: handleMessage(init_context)
        QA-->>TC: Bootstrap complete
        TC->>Main: Notification: "[qa] bootstrapped"
    end
```

---

## 2. User Delegates a Task (delegate_task)

### Happy Path

1. User messages: "Review the PR on the auth module"
2. Main agent calls `list_teams()` to see available children (see [[Organization-Tools#LLM-Driven Routing]])
3. Main agent picks "engineering" based on description/keywords -- calls `delegate_task("engineering", "Review PR on auth module", priority: "high")`
4. `delegate_task` handler validates: "engineering" is a **direct child** of caller (delegate-task.ts:51)
5. Task enqueued in SQLite `task_queue` (type: `delegate`, priority: high, `sourceChannelId` from caller)
6. TaskConsumer dequeues task -- fresh `handleMessage()` call creates new session for engineering
7. Engineering session processes task (may use subagents, delegate further to own children)
8. Result stored in `task_queue` -- notification routed to `sourceChannelId`

### Failure: Target Not a Direct Child

`delegate_task` validates parent-child, not just ancestry -- caller must be **direct** parent
- --> Returns error: `Team 'engineering' is not a child of 'main'`
- --> Must traverse through intermediate teams (escalate or re-route)

### Failure: Wrong Team Selected (runtime)

Steps 1-7 proceed, but engineering team cannot handle the task
- --> Engineering calls `escalate({message: "This is a frontend issue, not backend"})`
- --> Escalation creates type: `escalation` task for parent (Main)
- --> Main receives escalation, re-routes to correct team

### Failure: Target Team Does Not Exist

Steps 1-3 proceed, but "engineering" not in org tree
- --> `delegate_task` returns error: `Team 'engineering' not found`
- --> Main agent may spawn the team first, then delegate

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Main as Main Agent
    participant Handler as delegate_task handler
    participant DB as SQLite
    participant TC as TaskConsumer
    participant Eng as Engineering Session

    User->>Main: "Review the PR on auth module"
    Main->>Main: list_teams() → picks "engineering"
    Main->>Handler: delegate_task("engineering", task, "high")
    Handler->>DB: Validate direct parent-child
    alt Not direct child
        DB-->>Handler: validation fails
        Handler-->>Main: Error: not a child
    else Valid
        Handler->>DB: Enqueue task (type:delegate, priority:high)
        Handler-->>Main: Task queued
        TC->>DB: Dequeue task
        TC->>Eng: handleMessage(task)
        Eng->>Eng: Process task
        alt Task succeeds
            Eng-->>TC: Result
            TC->>DB: Store result
            TC->>Main: Notification via sourceChannelId
        else Cannot handle
            Eng->>Handler: escalate({message:"frontend issue"})
            Handler->>DB: Enqueue escalation for Main
            TC->>Main: Escalation notification
            Main->>Main: Re-route to correct team
        end
    end
```

---

## 3. Team Queries a Child (query_team -- synchronous)

### Happy Path

1. Parent team needs quick info -- calls `query_team("ops", "What's the current deployment status?")`
2. `query_team` handler validates caller is direct parent of target (query-team.ts:58 checks parent-child, not ancestry)
3. Calls `queryRunnerRef()` -- `handleMessage()` creates fresh session for ops with the query
4. Ops session processes query synchronously (runs to completion within the parent's tool call)
5. Response returned directly to parent as tool result (no task queue, no notification)

### Failure: No Providers Configured / queryRunner Not Wired

`queryRunnerRef` is undefined or providers not configured (query-team.ts:63)
- --> Returns error: `providers not configured` (same error message for both cases)
- --> Parent sees error, can retry after providers are configured and bootstrap completes

### Failure: Empty Response

Query completes but LLM produces no text (hits `max_turns` with only tool calls)
- --> `queryRunner` returns empty string or throws
- --> Parent receives error, can rephrase query or use `delegate_task` instead

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Parent as Parent Agent
    participant Handler as query_team handler
    participant DB as SQLite
    participant Runner as queryRunnerRef
    participant Ops as Ops Session

    Parent->>Handler: query_team("ops", "deployment status?")
    Handler->>DB: Validate direct parent-child
    alt Not direct parent
        Handler-->>Parent: Error: not authorized
    else Valid
        Handler->>Runner: queryRunnerRef()
        alt Runner unavailable or no providers
            Runner-->>Handler: undefined / error
            Handler-->>Parent: Error: "providers not configured"
        else Runner available
            Runner->>Ops: handleMessage(query)
            Ops->>Ops: Process query synchronously
            Ops-->>Runner: Response text
            Runner-->>Handler: Response
            Handler-->>Parent: Direct tool result
        end
    end
```

---

## 4. Trigger Fires a Task

### Happy Path (keyword/message trigger)

1. Keyword trigger "deploy-monitor" fires on keyword match in a channel (see [[Triggers#Execution Flow]])
2. Engine checks: trigger is active, not rate-limited, event not deduplicated, overlap policy allows firing
3. Trigger engine calls `delegateTask(team, task)` -- enqueues in `task_queue` (type: `trigger`, correlationId: `trigger:deploy-monitor:<uuid>`)
4. `TRIGGER_NOTIFY_INSTRUCTION` appended to task content by `task-consumer.ts`
5. TaskConsumer dequeues -- fresh `handleMessage()` call processes task
6. LLM includes `{"notify": true/false}` in response
7. `parseLlmNotifyDecision()` extracts decision, `stripNotifyBlock()` cleans response
8. If `notify: true` -- response routed to `sourceChannelId` (channel where keyword was detected)
9. If `notify: false` -- result stored in `task_queue` only (no channel notification)

### Happy Path (schedule trigger)

1. Schedule trigger "daily-report" fires at 9:00 AM (see [[Triggers#Execution Flow]])
2. Engine checks: trigger is active, not rate-limited, event not deduplicated, overlap policy allows firing
3. Trigger engine calls `delegateTask(team, task)` -- enqueues in `task_queue` (type: `trigger`, correlationId: `trigger:daily-report:<uuid>`)
4. `TRIGGER_NOTIFY_INSTRUCTION` appended to task content by `task-consumer.ts`
5. TaskConsumer dequeues -- fresh `handleMessage()` call processes task
6. Schedule triggers have no `sourceChannelId` -- results are stored in `task_queue` but not pushed to any channel
7. If the LLM determines the result warrants attention, it calls `escalate()` to notify the parent team

### Failure: Dedup Skip

Event ID already processed within TTL window
- --> Trigger does not fire; silently skipped (see [[Triggers#Execution Flow]])

### Failure: Rate-Limit Skip

Trigger source exceeded rate limit
- --> Trigger does not fire; logged as rate-limited

### Failure: Inactive Trigger

Trigger is in `pending` or `disabled` state
- --> Trigger does not fire; handler not registered in engine

### Failure: Task Fails Consecutively

Task fails -- trigger engine increments failure counter (see [[Triggers#Circuit Breaker]])
- --> After N consecutive failures (`failure_threshold`, default 3) -- trigger auto-disabled
- --> Logged as warning, can be re-enabled via `enable_trigger`

### Failure: LLM Does Not Include Notify Decision

Response has no `{"notify": ...}` block
- --> Fail-safe: default to `notify: true` (never silently suppress)

### Failure: No sourceChannelId (non-schedule triggers)

Keyword or message trigger has no `sourceChannelId` (unexpected — these should always have one)
- --> Logged as error: `Task notification has no sourceChannelId -- cannot route` (index.ts:241)
- --> Result stored but no notification sent

Note: Schedule triggers are inherently non-notifying — missing `sourceChannelId` on a schedule trigger is expected, not an error. See [[Triggers#Notification Routing & Policy]].

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Cron as Cron / Event Source
    participant Engine as Trigger Engine
    participant DB as SQLite
    participant TC as TaskConsumer
    participant Team as Team Session
    participant Ch as Channel Adapter

    Cron->>Engine: Timer/event fires trigger
    Engine->>Engine: Check: active? dedup? rate-limit? overlap?
    alt Dedup/rate-limit/inactive/overlap-skip
        Engine-->>Engine: Skip (no task created)
    else Passes checks
        Engine->>DB: Enqueue task (type:trigger, correlationId)
        TC->>DB: Dequeue task
        Note over TC: Appends TRIGGER_NOTIFY_INSTRUCTION
        TC->>Team: handleMessage(task + notify instruction)
        Team->>Team: Process task
        Team-->>TC: Response with {"notify": true/false}
        TC->>TC: parseLlmNotifyDecision()
        alt keyword/message trigger + notify: true
            TC->>Ch: Route response to sourceChannelId + topicId
        else notify: false OR schedule trigger
            TC->>DB: Store result only
            Note over Team: Schedule: escalate() if significant
        end
    end
```

---

## 5. Team Escalates to Parent

### Happy Path

1. Child team encounters issue outside its scope
2. Calls `escalate({message: "Need database access for migration", reason: "no DB credentials"})`
   (schema is `{message, reason?}` -- there is **no** `severity` field; see escalate.ts:14)
3. `escalate` handler validates parent exists, generates escalation correlation ID
4. Task enqueued for parent (type: `escalation`, priority: high)
5. Parent session processes escalation, takes action (e.g., delegates to DB team)

### Root Team Escalation

`escalate` called by main (root) team -- valid per escalate.ts:51. Root escalations are delivered to the user directly via the originating channel adapter, since the root team has no parent. This is the expected path for governance alerts (dead-letter detection, reflection findings) that originate on the main team.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Child as Child Team
    participant Handler as escalate handler
    participant DB as SQLite
    participant TC as TaskConsumer
    participant Parent as Parent Team

    Child->>Handler: escalate({message, reason?})
    Handler->>DB: Look up parent of child
    alt Root team (no parent)
        DB-->>Handler: no parent found
        Handler-->>Child: Error: root team cannot escalate
    else Has parent
        Handler->>DB: Enqueue escalation task (type:escalation, priority:high)
        Handler-->>Child: Escalation sent
        TC->>DB: Dequeue escalation
        TC->>Parent: handleMessage(escalation)
        Parent->>Parent: Decide action
        Parent->>Parent: delegate_task to appropriate team
    end
```

---

## 6. Team Shuts Down (shutdown_team)

### Happy Path

1. Parent decides child team's work is done
2. Calls `shutdown_team(name: "marketing-q4", cascade: false)`
3. `shutdown_team` handler (see [[Organization-Tools#org-tools.ts]]):
   - a. **Deletes** all `task_queue` rows for team (shutdown-team.ts:87 -- rows are DELETED via `removeByTeam`, not marked failed)
   - b. **Deletes** all `memories` and `memory_chunks` rows for team
   - c. Removes triggers for team (see [[Triggers#Per-Team Registry]])
   - d. Removes team from org tree
   - e. Terminates session
   - f. Deletes team directory (`.run/teams/marketing-q4/`)
4. Team data is gone. **The team name can be re-used** -- a fresh `spawn_team` with the same name creates a new team.

### Failure: Cascade Shutdown with Active Children

`cascade: true` -- shuts down team AND all descendants
- --> Each descendant goes through the same shutdown sequence
- --> Order: leaves first (deepest children), then upward

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Parent as Parent Agent
    participant Handler as shutdown_team handler
    participant DB as SQLite
    participant FS as Filesystem
    participant Session as Team Session

    Parent->>Handler: shutdown_team("marketing-q4", cascade:false)
    Handler->>DB: Delete task_queue rows (removeByTeam)
    Handler->>DB: Delete memories + memory_chunks rows
    Handler->>DB: Remove triggers
    Handler->>DB: Remove from org_tree
    Handler->>Session: Terminate session
    Handler->>FS: Delete .run/teams/marketing-q4/
    Handler-->>Parent: Team shut down

    Note over Parent: Name "marketing-q4" is now available for re-use
```

---

## 7. Browser Automation (browser_navigate)

### Happy Path

1. Team calls `browser_navigate(url: "https://example.com/api/docs")`
2. **Gate 1:** Check team has `browser:` config (browser-tools.ts:18)
3. **Gate 2:** `validateBrowserUrl()` checks SSRF + domain allowlist (see [[Browser-Proxy#SSRF Protection]])
4. `BrowserRelay.callTool()` forwards to `@playwright/mcp` child process
5. `@playwright/mcp` navigates Chromium, returns result
6. Result returned to team session

### Failure: No browser: Config

Team's `config.yaml` has no `browser:` section
- --> Gate 1 fails (browser-tools.ts:18): returns `{success: false, error: "browser tools not enabled for this team"}`

### Failure: BrowserRelay Unavailable

`@playwright/mcp` not installed or init failed at startup
- --> Browser tools not registered in tool set at all (conditional registration)
- --> Model cannot invoke browser tools (they do not appear in `activeTools`)

### Failure: SSRF Blocked

URL points to private IP (e.g., `169.254.169.254` AWS metadata)
- --> `validateBrowserUrl()` rejects immediately
- --> Error: `URL blocked: private/reserved address`

### Failure: Domain Not in Allowlist

Team has `browser.allowed_domains`, URL hostname does not match
- --> `validateBrowserUrl()` rejects
- --> Error: `URL hostname not in allowed domains`

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Team as Team Session
    participant BT as browser_navigate handler
    participant Val as validateBrowserUrl
    participant Relay as BrowserRelay
    participant PW as @playwright/mcp

    Team->>BT: browser_navigate("https://example.com/...")
    BT->>BT: Gate 1: browser: config exists?
    alt No browser config
        BT-->>Team: Error: "browser tools not enabled"
    else Config present
        BT->>Val: validateBrowserUrl(url)
        alt SSRF blocked
            Val-->>BT: Rejected: private/reserved IP
            BT-->>Team: Error: "URL blocked"
        else Domain not in allowlist
            Val-->>BT: Rejected: hostname not allowed
            BT-->>Team: Error: "URL hostname not in allowed domains"
        else URL valid
            Val-->>BT: OK
            BT->>Relay: callTool("browser_navigate", url)
            alt Relay unavailable
                Relay-->>BT: Error
                BT-->>Team: Error: "BrowserRelay unavailable"
            else Relay OK
                Relay->>PW: Navigate Chromium
                PW-->>Relay: Page result
                Relay-->>BT: Result
                BT-->>Team: Navigation result
            end
        end
    end
```

---

## 8. Trigger Lifecycle (create, enable, test, update)

### Happy Path

1. Parent agent calls `create_trigger(team: "ops", name: "daily-health", type: "schedule", config: {cron: "0 9 * * *"}, task: "Run health check")`
2. Trigger created in `pending` state (see [[Triggers#Trigger State Machine]])
3. Parent calls `test_trigger(team: "ops", trigger_name: "daily-health")` -- enqueues a one-shot task; returns `taskId` for tracking (does NOT return the task result directly)
4. Parent checks task result via `get_status` -- then calls `enable_trigger(team: "ops", trigger_name: "daily-health")`
5. Trigger moves to `active` state; handler registered in engine

**Note:** `create_trigger` does NOT validate cron expressions at creation time (create-trigger.ts:31). Invalid cron expressions will fail at runtime when the trigger engine attempts to schedule the handler.

### Failure: Trigger Name Not Slugified

Name must match `/^[a-z0-9]+(-[a-z0-9]+)*$/` (create-trigger.ts:11)
- --> Returns validation error with expected format

### Failure: Invalid Cron at Runtime

Cron expression is syntactically invalid -- `enable_trigger` sets state to `active` in SQLite before attempting handler registration (enable-trigger.ts:40). If `node-cron` rejects the expression at `schedule()` time (schedule.ts:18), the trigger is left in `active` state but without a running handler.
- --> No automatic rollback to `pending` -- the trigger appears active but does not fire
- --> Caller can use `disable_trigger` then fix the cron expression via `update_trigger`

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Parent as Parent Agent
    participant CT as create_trigger
    participant TT as test_trigger
    participant ET as enable_trigger
    participant DB as SQLite
    participant Engine as Trigger Engine

    Parent->>CT: create_trigger("ops", "daily-health", schedule, ...)
    CT->>CT: Validate slug format
    alt Invalid name
        CT-->>Parent: Error: invalid trigger name
    else Valid name
        CT->>DB: Insert trigger (state: pending)
        CT-->>Parent: Trigger created (pending)
    end

    Parent->>TT: test_trigger("ops", trigger_name: "daily-health")
    TT->>DB: Enqueue one-shot task (type: trigger)
    TT-->>Parent: {taskId} (track via get_status)

    Parent->>ET: enable_trigger("ops", trigger_name: "daily-health")
    ET->>DB: Set state: active
    ET->>Engine: Register handler
    ET-->>Parent: Trigger enabled
```

---

## 9. Web Fetch (new in v4)

### Happy Path

1. Team calls `web_fetch(url: "https://api.example.com/status", method: "GET")`
2. SSRF check via `validateBrowserUrl()` (same protection as browser tools; see [[Browser-Proxy#SSRF Protection]])
3. Domain allowlist check against team's `browser.allowed_domains` (if configured)
4. HTTP request made with configurable timeout
5. Returns `{status, headers, body}` (body truncated at limit)

### Failure: SSRF Blocked

Same as `browser_navigate` -- private/reserved IPs blocked
- --> `validateBrowserUrl()` rejects immediately
- --> Error: `URL blocked: private/reserved address`

### Failure: Timeout

HTTP request exceeds timeout
- --> Returns error with timeout information

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Team as Team Session
    participant WF as web_fetch handler
    participant Val as validateBrowserUrl
    participant HTTP as HTTP Client

    Team->>WF: web_fetch("https://api.example.com/status", "GET")
    WF->>Val: validateBrowserUrl(url)
    alt SSRF blocked
        Val-->>WF: Rejected: private/reserved IP
        WF-->>Team: Error: "URL blocked"
    else Domain not in allowlist
        Val-->>WF: Rejected: hostname not allowed
        WF-->>Team: Error: "URL hostname not in allowed domains"
    else URL valid
        Val-->>WF: OK
        WF->>HTTP: GET https://api.example.com/status
        alt Timeout
            HTTP-->>WF: Timeout error
            WF-->>Team: Error: request timed out
        else Success
            HTTP-->>WF: {status, headers, body}
            WF-->>Team: {status, headers, body}
        end
    end
```

---

## 10. User Creates a Skill via Repository Search (`search_skill_repository`)

### Happy Path

1. User messages: "Create a skill for frontend code review"
2. Main agent understands the intent: a reusable code review procedure for the engineering team
3. Agent calls `search_skill_repository("frontend code review best practices")`
4. Repository returns two matches:
   - "frontend-design" from anthropics/skills (222K installs, 78% match)
   - "code-review-guidelines" from community (12K installs, 85% match)
5. Agent presents both to user with install counts, sources, and match scores
6. User picks "code-review-guidelines" (higher match score)
7. Agent downloads the SKILL.md content from the GitHub source
8. Agent tailors: reads the Vercel SKILL.md, converts to OpenHive format (Purpose, Steps, Inputs, Outputs, Error Handling), adds team-specific review checklist, adapts to team's tech stack
9. Agent writes the adapted skill to `.run/teams/engineering/skills/code-review.md`
10. Agent reports: "Created code-review skill for engineering team, adapted from community/code-review-guidelines (85% match, 12K installs)"

### Failure: No Match Above 60%

`search_skill_repository` returns no results ≥60%. Agent creates the skill from scratch per [[Skills#Initial Skill Creation]] — analyzes the team's purpose and generates a custom skill file.

### Failure: skills.sh Unreachable

Network error when querying skills.sh. Agent logs warning and creates the skill from scratch. Never blocks.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Main as Main Agent
    participant Repo as skills.sh
    participant FS as Filesystem

    User->>Main: "Create a skill for frontend code review"
    Main->>Main: Understand intent
    Main->>Repo: search_skill_repository("frontend code review")
    Repo-->>Main: [{name: "code-review-guidelines", match: 85%, installs: 12K}]
    Main->>User: "Found 'code-review-guidelines' (85% match, 12K installs). Use this?"
    User->>Main: "Yes"
    Main->>Repo: Download SKILL.md content
    Repo-->>Main: Raw SKILL.md markdown
    Main->>Main: Tailor to OpenHive format + team context
    Main->>FS: Write .run/teams/engineering/skills/code-review.md
    Main->>User: "Created code-review skill, adapted from community source"
```

---

## 11. User Starts a New Topic While Assistant is Busy (Conversation Threading)

### Happy Path

1. User sends: "Add 2FA to the login page"
   - 0 active topics → new topic-1 ("Add 2FA") created automatically, no classification needed
   - Main agent begins working: researching auth libraries, delegating to engineering team
2. While topic-1 is processing, user sends: "What's the deploy status?"
   - 1 active topic → main agent evaluates during processing and recognizes this is unrelated to 2FA
   - New topic-2 ("Deploy status") created automatically
   - Topic-2 session starts in parallel
3. Topic-2 responds quickly: "Last deploy was 2 hours ago, all green"
   - Response arrives with `topic_id: "t-def456"`, `topic_name: "Deploy status"`
4. Topic-1 continues working in the background
5. User sends: "Use WebAuthn instead of TOTP"
   - 2 active topics → lightweight LLM classification call
   - Classified to topic-1 ("Add 2FA") based on semantic match
   - Topic-1 session receives the message and adjusts approach

### Failure: Misclassification

User's message is routed to the wrong topic. The response doesn't match context. User clarifies: "@Add 2FA: I meant WebAuthn for the 2FA feature" — explicit topic targeting overrides classification.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant TC as TopicClassifier
    participant T1 as Topic-1: Add 2FA
    participant T2 as Topic-2: Deploy Status

    User->>TC: "Add 2FA to the login page"
    Note over TC: 0 topics → new
    TC->>T1: Create topic, handleMessage()
    T1->>T1: Researching, delegating...

    User->>TC: "What's the deploy status?"
    Note over TC: 1 topic → agent evaluates → unrelated → new
    TC->>T2: Create topic, handleMessage()
    T2-->>User: "Last deploy 2h ago, all green" [topic: Deploy Status]

    User->>TC: "Use WebAuthn instead of TOTP"
    Note over TC: 2 topics → LLM call → matches "Add 2FA"
    TC->>T1: Route to existing topic
    T1-->>User: "Switching to WebAuthn..." [topic: Add 2FA]
```

---

## 12. Memory Save, Search, and Supersede

### Happy Path

1. Operations team completes an incident response. During the session, it saves a lesson:
   - Calls `memory_save(key: "redis-timeout", content: "Redis connections timeout after 30s under load. Increase pool size to 20.", type: "lesson")`
   - New row inserted in `memories` table with `team_name: "operations"`, `is_active: 1`
   - Content is chunked and indexed in `memory_chunks` + `memory_chunks_fts`

2. Three days later, a new session starts. The lesson is auto-injected into the system prompt:
   ```
   --- Memory ---
   [IDENTITY]
     ...
   [LESSON]
     [redis-timeout]: Redis connections timeout after 30s under load. Increase pool size to 20.
   ```

3. During this session, the agent investigates a new Redis issue and discovers the original lesson was wrong:
   - Calls `memory_search(query: "redis connection pool")` → returns the `redis-timeout` entry with score 0.92
   - Agent realizes the root cause was actually connection leak, not pool size
   - Agent asks user: "I have a memory that says Redis timeouts are fixed by increasing pool size to 20, but I'm seeing a connection leak pattern. Which is correct?"
   - User confirms: "It was a connection leak. The pool size change masked it temporarily."

4. Agent supersedes the old memory with the correction:
   - Calls `memory_save(key: "redis-timeout", content: "Redis timeouts were caused by a connection leak in the retry handler, not pool exhaustion. Fix: close connections in the finally block.", type: "lesson", supersede_reason: "User confirmed original diagnosis was wrong. Pool size increase masked the real issue (connection leak in retry handler).")`
   - Old entry: `is_active` set to `0`
   - New entry: `is_active: 1`, `supersedes_id` points to old entry, `supersede_reason` recorded

5. Later, `memory_search(query: "redis timeout")` returns both entries:
   - Active entry (score 0.95): the corrected lesson
   - Superseded entry (score 0.72, marked `[SUPERSEDED]`): the original wrong diagnosis — still searchable for audit trail

### Failure: Overwrite Without Reason

Agent tries to save a new entry with a key that already exists but forgets the reason:
- Calls `memory_save(key: "redis-timeout", content: "New content...", type: "lesson")`
- Tool rejects: `"Active memory 'redis-timeout' already exists. Provide supersede_reason to replace it, or use a different key."`
- Agent must either provide a reason or choose a different key

### Soft Supersede (Typo Fix)

Agent notices a typo in an existing memory:
- Calls `memory_save(key: "redis-timeout", content: "...corrected typo...", type: "lesson", supersede_reason: "minor correction")`
- Same mechanics, no user verification needed

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Agent as Operations Agent
    participant MT as memory_save
    participant DB as SQLite (memories)
    participant Search as memory_search
    participant User

    Note over Agent: Session 1: Incident response
    Agent->>MT: memory_save("redis-timeout", "Increase pool to 20", type:"lesson")
    MT->>DB: INSERT (is_active=1)

    Note over Agent: Session 2: New investigation
    Agent->>Search: memory_search("redis connection pool")
    Search->>DB: FTS5 + vector query
    DB-->>Search: redis-timeout (score: 0.92)
    Search-->>Agent: [{key: "redis-timeout", snippet: "...pool size to 20...", score: 0.92}]

    Agent->>User: "Memory says pool size fix, but I see connection leak. Which is correct?"
    User-->>Agent: "Connection leak. Pool size masked it."

    Agent->>MT: memory_save("redis-timeout", "Connection leak in retry handler", type:"lesson", supersede_reason:"Pool size was wrong diagnosis")
    MT->>DB: UPDATE old row (is_active=0)
    MT->>DB: INSERT new row (supersedes_id=old.id, is_active=1)

    Note over Agent: Session 3: Future search
    Agent->>Search: memory_search("redis timeout")
    Search-->>Agent: Active: corrected lesson (0.95)<br/>Superseded: original diagnosis (0.72, marked)
```

---

## 13. Sender Trust Evaluation (`TrustGate`)

### Happy Path

1. Discord user (ID in sender_trust DB with trust_level="trusted") sends a message
2. ChannelRouter forwards to TrustGate with channelType="discord", senderId="112233445566"
3. TrustGate evaluates: denylist (not found) → DB (found, trusted) → allow
4. Message proceeds to TopicClassifier → normal processing
5. Admin later grants trust to a new sender via `add_trusted_sender` tool
6. New sender's next message succeeds

### Failure: Unknown Sender

Unknown sender (not in allowlist or DB) sends a message on a deny-policy channel.
- --> TrustGate returns static "Not authorized." response
- --> Message never reaches TopicClassifier or LLM
- --> Decision logged to trust_audit_log with reason="default_policy_deny"

### Failure: Explicitly Denied Sender

Sender in denylist or with trust_level="denied" sends a message.
- --> TrustGate issues silent deny — no response at all
- --> Prevents enumeration (sender cannot determine if the system exists)
- --> Decision logged to trust_audit_log with reason="sender_denylist"

### Failure: Trust Database Unavailable

SQLite becomes inaccessible during operation.
- --> Deny-policy channels: TrustGate fails closed (all messages denied)
- --> Startup warning logged if no trust: section in channels.yaml

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Adapter as Channel Adapter
    participant Router as ChannelRouter
    participant TG as TrustGate
    participant TC as TopicClassifier
    participant Main as Main Agent

    User->>Adapter: Send message
    Adapter->>Router: Forward (channelType, senderId, message)
    Router->>TG: Evaluate trust (channelType, senderId)

    Note over TG: 6-step evaluation order:<br/>1. Sender denylist check<br/>2. DB lookup (sender_trust)<br/>3. Sender allowlist check<br/>4. Channel-specific overrides<br/>5. Channel-level policy<br/>6. Default policy

    alt Denylist match (trust_level="denied")
        TG-->>Router: DENY (silent)
        Note over Router: No response sent to user<br/>Logged: reason="sender_denylist"
    else Unknown sender + deny-policy channel
        TG-->>Router: DENY (static message)
        Router-->>Adapter: "Not authorized."
        Adapter-->>User: "Not authorized."
        Note over Router: Logged: reason="default_policy_deny"
    else Trusted (allowlist or DB)
        TG-->>Router: ALLOW
        Router->>TC: Forward message
        TC->>Main: Route to topic
        Main-->>TC: Response
        TC-->>Router: Response
        Router-->>Adapter: Response
        Adapter-->>User: Response
    end
```

---

## 14. Admin Dashboard Access

### Happy Path

1. Operator opens browser to container port (e.g., http://localhost:8080)
2. Dashboard loads — SPA shell with navigation
3. System Health Overview displays: uptime, SQLite size, team count, queue backlogs
4. Operator navigates to Live Org Tree — sees team hierarchy with status and queue depth
5. Operator checks Task Queue Dashboard — filters by team, sees pending/running/done/failed/cancelled
6. Operator browses Log Viewer — searches by level, team, time range
7. Operator opens Memory Browser — views memories by team/type, supersede chains
8. Operator opens Trigger Manager — enables a disabled trigger via toggle (only write operation)
9. Operator checks Conversation History — sees message flow and topic states

### Failure: Dashboard Unreachable

Dashboard port not accessible (firewall, container not running).
- --> Operator can use Discord or direct DB access as fallback

Note: No authentication. Operator manages network access. For remote access, use Traefik, Cloudflare Tunnel, or similar reverse proxy with their own auth.

---

## 15. Credential Migration

### Happy Path

1. Operator runs bootstrap with `--dry-run` flag to preview what credential migration would change
2. Dry-run output shows: which teams have `credentials:` in config.yaml, which vault entries would be created, which runtime artifacts contain legacy credential accessor references
3. Operator reviews output and confirms migration is safe to proceed
4. Bootstrap runs migration: for each team with `credentials:` in config.yaml, insert each key-value pair into `team_vault` with `is_secret=1`, `updated_by='migration'`. Config.yaml-wins rule: if a key exists in both config.yaml and vault, the config.yaml value overwrites the vault entry
5. Runtime artifact scan: search `.run/teams/{name}/{skills,subagents,team-rules,org-rules}/*.md` for legacy credential accessor references, replace each occurrence with `vault_get`
6. Remove `credentials:` section from each team's config.yaml
7. Team sessions start with vault-based credential access — no behavioral change from the team's perspective

### Failure: Migration Fails for One Team

Migration encounters an error for a specific team (e.g., malformed credentials block, write failure).
- --> Team is quarantined (skipped); migration continues for remaining teams
- --> Other teams start normally with vault-based credentials
- --> Error logged with team name and failure reason
- --> Operator fixes the issue and re-runs migration for the quarantined team

### Failure: Stale Vault After Partial Migration

Operator re-runs migration after a partial failure or after updating config.yaml credentials.
- --> Config.yaml-wins rule ensures re-running migration overwrites stale vault data with current config.yaml values
- --> Vault entries created by a previous run are overwritten, not duplicated
- --> Safe to re-run migration any number of times (idempotent)

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Boot as Bootstrap
    participant Cfg as Config Scanner
    participant Vault as team_vault (SQLite)
    participant FS as Filesystem (.run/teams/)
    participant Team as Team Session

    Op->>Boot: --dry-run
    Boot->>Cfg: Scan all config.yaml files
    Cfg-->>Boot: Teams with credentials: [ops, eng, qa]
    Boot->>FS: Scan .run/teams/*/skills,subagents,team-rules,org-rules/*.md
    FS-->>Boot: Files with legacy credential accessor refs: [3 files]
    Boot-->>Op: Dry-run report (teams, vault entries, artifact refs)

    Op->>Boot: Run migration
    Boot->>Cfg: Scan config.yaml for each team

    loop For each team with credentials:
        alt Migration succeeds
            Boot->>Vault: INSERT/UPDATE team_vault (is_secret=1, updated_by='migration')
            Note over Vault: Config.yaml-wins: overwrites existing vault entries
            Boot->>FS: Replace legacy credential accessor → vault_get in artifacts
            Boot->>Cfg: Remove credentials: section from config.yaml
        else Migration fails for team
            Boot-->>Boot: Quarantine team, log error
            Note over Boot: Continue with remaining teams
        end
    end

    Boot-->>Op: Migration complete (N migrated, M quarantined)
    Boot->>Team: Start team sessions
    Team->>Vault: vault_get(key) for credential access
    Vault-->>Team: Credential value
```

---

## 16. Autonomous Learning Cycle

Bootstrap creates an **active** `learning-cycle` trigger for every team with readiness gates checked at runtime (see [[Architecture-Decisions#ADR-35]]). The trigger fires nightly; if readiness gates fail, the skill exits with a warning and retries on the next firing.

### Happy Path (3-Session Progression)

**Session 1 -- Initial Discovery via Scope Keywords**

1. Schedule trigger fires `learning-cycle` skill for the operations team (see [[Triggers#Execution Flow]])
2. **READINESS GATES:** Skill checks `bootstrapped=1`, `scope_keywords` present, and required tool bundle. All gates pass -- proceed
3. **TOOL CHECK:** Skill verifies the 6-tool bundle is available (`web_fetch`, `vault_set`, `vault_get`, `memory_save`, `memory_search`, `memory_list`). All present -- proceed
4. **JOURNAL READ:** `vault_get("learning:journal")` returns empty (first run) -- initialize empty journal
5. **SCOPE-DERIVED TOPICS:** Read `scope_keywords` from SQLite (`scope_keywords` table via `list_teams` internal query). Team scope includes `["monitoring", "loggly", "incident-response"]`. Derive search topics from scope keywords: "Loggly monitoring best practices", "incident response automation patterns"
6. **BASELINE CHECK:** `memory_list(type: "lesson")` and `memory_search` per topic -- no existing lessons found
7. **WEB DISCOVERY:** For topic "Loggly monitoring best practices":
   - `web_fetch("https://docs.loggly.com/docs/pattern-detection")` -- fetched
   - Browser tools search for "Loggly monitoring best practices 2026" -- discovers results from `community.loggly.com`, `blog.example.com/loggly-tips`, and `dev.to/loggly-patterns`
   - `memory_search("Loggly pattern detection")` -- no existing overlap
8. **CROSS-DOMAIN CORROBORATION:**
   - Finding "Loggly Pattern Detection groups similar log entries": corroborated by 3 independent root domains (`docs.loggly.com`, `community.loggly.com`, `dev.to`) -- confidence: **high**
   - Finding "Custom parsing rules improve detection by 40%": single source (`blog.example.com`) only -- confidence: **low**
9. **STORAGE:**
   - High-confidence finding (3 corroborating domains): `memory_save(key: "learn:loggly-monitoring:a1b2c3", content: "[confidence: high | corroborated: 3 | domains: docs.loggly.com, community.loggly.com, dev.to | verified: 2026-04-07] Loggly Pattern Detection groups similar log entries...", type: "lesson")`
   - Low-confidence finding (1 source): `memory_save(key: "learn:loggly-monitoring:d4e5f6", content: "[confidence: low | corroborated: 1 | domains: blog.example.com | verified: 2026-04-07] Custom parsing rules improve detection by 40%...", type: "reference")` -- reference type, not auto-injected into prompts
10. **JOURNAL UPDATE:** `vault_set("learning:journal", ...)` -- creates journal with `sessions_completed: 1`, topic_coverage for "Loggly monitoring best practices" (`searches_completed: 1`, `findings_stored: 2`, `sources_visited` with 4 URLs and their root domains)

**Session 2 -- Topic Discovery + Source Contradiction**

1. Schedule trigger fires again (next night). Trigger is enabled (operator can disable via `disable_trigger` if needed)
2. **JOURNAL READ:** `vault_get("learning:journal")` returns existing journal from Session 1
3. **SCOPE-DERIVED TOPICS:** Re-read `scope_keywords` from SQLite. Scope still includes `["monitoring", "loggly", "incident-response"]`. Journal shows "Loggly monitoring best practices" partially explored -- discover new sub-topic "Loggly alert endpoint configuration" within scope domain
4. **WEB DISCOVERY:** Searches for "Loggly alert endpoint configuration":
   - `web_fetch("https://docs.loggly.com/docs/alert-endpoints")` -- new URL, fetched
   - Browser search discovers `dev.to/loggly-alert-patterns` -- new URL, fetched
   - Browser search discovers `blog.example.com/loggly-tips` -- URL in `sources_visited`, TTL not expired (< 30 days) -- **skipped**
   - `web_fetch("https://stackoverflow.com/questions/loggly-alerts")` -- new URL, fetched
5. **CROSS-DOMAIN CORROBORATION:** Finding "Alert endpoints support webhook + email": corroborated by `docs.loggly.com` and `stackoverflow.com` -- confidence: **medium** (2 domains)
6. **SOURCE CONTRADICTION:** `blog.example.com` (from Session 1 cache) claimed "Custom parsing rules improve detection by 40%". Two independent sources (`docs.loggly.com/benchmarks`, `community.loggly.com/thread/perf-tests`) contradict this claim with measured data showing 15%. This is the 3rd contradiction from `blog.example.com` across sessions
   - Contradiction count >= 3 -- `blog.example.com` added to **deprioritized sources** list (canonical URL: `blog.example.com`, 90-day expiry: `2026-07-06`)
   - Mirror detection: `blog-example.mirror.io` identified as mirror of `blog.example.com` via content fingerprint -- also deprioritized
7. **STORAGE:** Medium-confidence finding stored as lesson. Previous low-confidence reference from `blog.example.com` unchanged (already stored as reference)
8. **JOURNAL UPDATE:** `vault_set("learning:journal", ...)` -- `searches_completed` incremented, new sources added, deprioritized sources list updated with `blog.example.com` entry

**Session 3 -- Duration Timeout + Graceful Exit**

1. Schedule trigger fires (next night). `max_duration_minutes: 30` budget starts
2. **JOURNAL READ:** `vault_get("learning:journal")` returns journal from Session 2 with deprioritized sources list
3. **SCOPE-DERIVED TOPICS:** Re-read `scope_keywords`. Two topics to explore this session: "incident response automation patterns" (new) and "Loggly log parsing custom rules" (continuation)
4. **TOPIC 1 -- "incident response automation patterns":**
   - `web_fetch("https://www.pagerduty.com/resources/learn/incident-response/")` -- fetched
   - Browser search returns results from `atlassian.com/incident-management` and `blog.example.com/incident-tips` -- `blog.example.com` is in deprioritized sources list, **skipped**
   - Finding corroborated by 2 domains (`pagerduty.com`, `atlassian.com`) -- confidence: **medium**
   - Stored as lesson
5. **TOPIC 2 -- "Loggly log parsing custom rules" (partial):**
   - `web_fetch("https://docs.loggly.com/docs/custom-parsing")` -- fetched
   - **DURATION CHECK:** `max_duration_minutes` (30 min) checkpoint exceeded
   - In-progress fetch completes (no mid-request abort), result processed and stored
   - Remaining searches for this topic abandoned -- journal records partial progress
6. **GRACEFUL EXIT:** Session ends cleanly. No data loss -- all completed fetches are stored, journal reflects actual progress
7. **JOURNAL UPDATE:** `vault_set("learning:journal", ...)` -- `sessions_completed: 3`, partial progress for "Loggly log parsing custom rules" recorded, deprioritized source `blog.example.com` was skipped (confirmed in journal)

### Corroboration Confidence

| Corroborating domains | Confidence | Stored as | Auto-injected? |
|---|---|---|---|
| 3+ independent root domains | `high` | `lesson` | Yes |
| 2 independent root domains | `medium` | `lesson` | Yes |
| 1 source only | `low` | `reference` | No -- search-only, never auto-injected |

Confidence is determined solely by cross-domain corroboration count. A finding from any domain can become a `lesson` if independently corroborated by 2+ other root domains. Single-source findings are always stored as `reference` regardless of domain. Sources with repeated contradictions (>= 3) are deprioritized with a 90-day expiry.

### Failure: Web Tools Unavailable

`web_fetch` and browser tools fail (network outage, service down).
- --> Learning trigger fails -- task marked failed
- --> Circuit breaker increments failure counter (see [[Triggers#Circuit Breaker]])
- --> After 3 consecutive failures: trigger auto-disabled
- --> Operator re-enables via `enable_trigger` once web tools are restored
- --> No partial state corruption -- journal not updated on failed runs

### Failure: Journal Corrupted

`vault_get("learning:journal")` returns unparseable data (corrupted JSON, schema mismatch).
- --> Non-fatal: treated as first run -- initialize empty journal
- --> Existing memories in SQLite prevent duplicate storage (deterministic key format `learn:{topic_slug}:{claim_hash}` + `memory_search` dedup check)
- --> Topic coverage and progression history lost, but no incorrect data injected
- --> Next successful session creates a fresh journal

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Cron as Schedule Trigger
    participant Skill as learning-cycle skill
    participant DB as SQLite (scope_keywords)
    participant Vault as vault_get / vault_set
    participant Web as web_fetch / browser
    participant Mem as memory_save / memory_search

    Note over Cron,Mem: Session 1: Scope-Derived Discovery
    Cron->>Skill: Trigger fires
    Skill->>Skill: Verify 6-tool bundle available
    Skill->>Vault: vault_get("learning:journal")
    Vault-->>Skill: empty (first run)
    Skill->>DB: Read scope_keywords
    DB-->>Skill: ["monitoring", "loggly", "incident-response"]
    Skill->>Mem: memory_list(type:lesson) + memory_search per topic
    Mem-->>Skill: No existing knowledge
    Skill->>Web: web_fetch + browser search across multiple domains
    Web-->>Skill: Candidate findings from 4 sources
    Skill->>Skill: Cross-domain corroboration: 3 domains → high, 1 domain → low
    Skill->>Mem: memory_save(type:lesson) for high-confidence (3+ domains)
    Skill->>Mem: memory_save(type:reference) for low-confidence (1 domain)
    Skill->>Vault: vault_set("learning:journal", {sessions:1, sources_visited:...})

    Note over Cron,Mem: Session 2: Contradiction → Deprioritized Source
    Cron->>Skill: Trigger fires
    Skill->>Vault: vault_get("learning:journal")
    Vault-->>Skill: Journal from Session 1
    Skill->>DB: Read scope_keywords
    Skill->>Web: Search new sub-topic, skip cached URLs
    Web-->>Skill: Findings from 3 new sources
    Skill->>Skill: Corroborate: 2 domains → medium
    Skill->>Skill: Detect contradiction: blog.example.com claims contradicted 3x
    Skill->>Skill: Mirror detection: blog-example.mirror.io → same content
    Skill->>Mem: memory_save(type:lesson) for medium-confidence
    Skill->>Vault: vault_set("learning:journal", {deprioritized: blog.example.com, expiry: 90d})

    Note over Cron,Mem: Session 3: Duration Timeout + Graceful Exit
    Cron->>Skill: Trigger fires (max_duration: 30 min)
    Skill->>Vault: vault_get("learning:journal")
    Vault-->>Skill: Journal with deprioritized sources
    Skill->>DB: Read scope_keywords
    Skill->>Web: Fetch topic 1 (blog.example.com skipped — deprioritized)
    Web-->>Skill: Findings from 2 non-deprioritized sources
    Skill->>Mem: memory_save(type:lesson) for corroborated finding
    Skill->>Web: Fetch topic 2 (partial)
    Skill->>Skill: Duration checkpoint exceeded (30 min)
    Web-->>Skill: In-progress fetch completes (no mid-request abort)
    Skill->>Mem: memory_save for completed fetch
    Skill->>Vault: vault_set("learning:journal", {sessions:3, partial_progress:...})
    Note over Skill: Graceful exit — remaining searches abandoned
```

---

## Cross-References

- [[Organization-Tools]] -- Tool definitions and guardrails
- [[SDK-Integration]] -- Session engine and tool assembly
- [[Triggers]] -- Trigger engine, circuit breaker, management tools
- [[Memory-System]] -- Memory types, schema, search pipeline, supersede mechanism
- [[Browser-Proxy]] -- Browser automation, SSRF protection, web fetch
- [[Durability-Recovery]] -- Crash recovery scenarios (recovery-specific, not operational)
- [[Skill-Repository]] -- Online skill discovery via Vercel skills ecosystem
- [[Conversation-Threading]] -- Topic-based parallel conversations
- [[Architecture-Decisions#ADR-30]] -- Sender trust gate architecture decision
- [[Architecture-Decisions#ADR-33]] -- Autonomous learning system architecture decision
- [[Request-Processing]] -- Request processing pipeline
- [[Channel-Adapters]] -- Channel adapter configuration and trust policies
- [[Admin-Dashboard]] -- Dashboard panels, API, and deployment
- [[Architecture-Decisions#ADR-35]] -- Readiness gates for trigger execution
- [[Architecture-Decisions#ADR-36]] -- Dead-letter detection architecture decision
- [[Architecture-Decisions#ADR-37]] -- Self-reflection architecture decision

---

## 17. Self-Reflection Cycle

### Happy Path

1. Schedule trigger fires `reflection-cycle` skill for the operations team at 3 AM (see [[Triggers#Reflection Trigger]])
2. **READINESS GATES:** Skill checks `bootstrapped=1`, `scope_keywords` present, and required tool bundle (`vault_get`, `vault_set`, `memory_save`, `memory_search`, `memory_list`, `list_completed_tasks`). All gates pass -- proceed
3. **JOURNAL READ:** `vault_get("reflection:journal")` returns previous journal with `next_focus: "task completion time"`
4. **EVIDENCE GATHER:** `list_completed_tasks` retrieves last 50 completed tasks. Pattern analysis identifies 12 tasks with >10 min completion time for simple queries
5. **DIAGNOSE:** Highest-impact issue: slow response template loading adds ~3 min per task. Evidence: 12/50 tasks affected
6. **PROPOSE:** Draft change: add early-exit to response template skill when input matches a known pattern. Before/after comparison shows expected 60% reduction in affected task completion time
7. **APPLY:** Change submitted through evolution flow (governance enforced). Parent approves via standard evolution guardrails
8. **JOURNAL UPDATE:** `vault_set("reflection:journal", ...)` records diagnosis, proposal, outcome (applied), next focus ("error rate patterns")

### Edge Case: No Actionable Issue

1. Trigger fires, readiness gates pass
2. Evidence gathered -- all tasks within normal parameters
3. Diagnosis: no significant inefficiency detected
4. Change skipped -- journal updated with "no action taken", next focus unchanged

### Edge Case: Tool Missing

1. Trigger fires
2. Readiness gate check: `list_completed_tasks` not in team's `allowed_tools`
3. Skill logs warning: `"Reflection skipped: missing tool list_completed_tasks"`
4. Exit without error. Trigger remains active for next firing

---

## 18. Dead-Letter Detection

### Happy Path: Stalled Task Detected

1. Schedule trigger fires `dead-letter-scan` on the main team every 10 minutes (see [[Triggers#Dead-Letter Detection Trigger]])
2. Scan queries `task_queue` for `pending` tasks older than 1 hour and `pending`/`running` tasks older than 24 hours
3. One task found: `task_id=42`, team `ops-team`, status `pending`, age 2 hours 15 minutes
4. **Warning-level alert:** logged at `warn` level. Alert routed to originating channel (if available) or escalated
5. Next scan (10 min later): same task still pending, age 2 hours 25 minutes -- warning repeated
6. Team processes the task before the 24-hour threshold -- task transitions to `done`, no further alerts

### Edge Case: 24-Hour Escalation

1. Task `task_id=99`, team `research-team`, status `running`, age 25 hours
2. **Error-level alert:** logged at `error` level. Alert escalated through hierarchy
3. Main team delivers escalation to user via channel adapter (root team escalation path)
4. Operator investigates -- blocked session due to missing API credentials. Credentials added, task resumes

### Edge Case: Clean Scan

1. Trigger fires, scans `task_queue`
2. No tasks exceed either threshold
3. Logged at `debug` level: "Dead-letter scan clean"
4. No alerts generated
