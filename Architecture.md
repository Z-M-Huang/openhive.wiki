# OpenHive v3 Architecture

OpenHive v3 is a rules-first agentic system. Behavior lives in markdown rules; infrastructure is minimal TypeScript (~2,000-3,000 lines) built on the Claude Agent SDK. A custom Organization MCP Server acts as the control plane, managing a uniform recursive hierarchy of agent teams running as `query()` sessions inside a single Docker container.

**Core principle:** If behavior can be expressed as a rule, it is a rule -- not code.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Uniform Recursive Design](#uniform-recursive-design)
- [Organization MCP Server (Control Plane)](#organization-mcp-server-control-plane)
- [Team Configuration](#team-configuration)
- [Secrets Management](#secrets-management)
- [Provider Profiles](#provider-profiles)
- [Rule Cascade](#rule-cascade)
- [Skills and Subagents](#skills-and-subagents)
- [Trigger Engine](#trigger-engine)
- [Isolation Model](#isolation-model)
- [Task Queue](#task-queue)
- [Memory System](#memory-system)
- [SDK Integration](#sdk-integration)
- [Workflow Durability and Recovery](#workflow-durability-and-recovery)
- [Logging](#logging)
- [Data Layout](#data-layout)
- [Code Inventory](#code-inventory)
- [Escalation Scenarios](#escalation-scenarios)

---

## Architecture Overview

```mermaid
graph TB
    subgraph container["Single Docker Container"]
        direction TB

        subgraph process["Main Process (~2,000-3,000 lines TypeScript)"]
            bootstrap["Bootstrap"]
            channels["Channel Adapters<br/>Discord / CLI / Slack"]
            orgmcp["Organization MCP Server<br/>(Control Plane)"]
            hooks["SDK Hook Functions"]
            triggers["Trigger Engine"]
            sqlite["SQLite State Store"]
        end

        subgraph sessions["Agent Sessions (query() calls)"]
            main["Main Agent Session<br/>cwd: /data/main/workspace<br/>MCP: org, channels, sqlite, fs, doc"]

            eng["Engineering Session<br/>cwd: /data/teams/engineering/workspace<br/>MCP: org, fs-scoped, doc"]

            ops["Operations Session<br/>cwd: /data/teams/operations/workspace<br/>MCP: org, loggly, fs-scoped, doc"]

            fe["Frontend Session<br/>cwd: /data/teams/frontend/workspace<br/>MCP: org, fs-scoped, doc"]
        end

        bootstrap --> orgmcp
        bootstrap --> channels
        bootstrap --> triggers
        bootstrap --> hooks

        channels --> main
        orgmcp --> main
        orgmcp --> eng
        orgmcp --> ops
        orgmcp --> fe
        triggers --> orgmcp
        orgmcp --> sqlite

        main -->|"spawn_team / delegate_task"| eng
        main -->|"spawn_team / delegate_task"| ops
        eng -->|"spawn_team / delegate_task"| fe
        eng -->|"escalate"| main
        fe -->|"escalate"| eng
        ops -->|"escalate"| main
    end

    users["Users"] --> channels
    webhooks["Webhooks / Schedules"] --> triggers
```

Key points:

- **Single container** -- all teams run as SDK `query()` sessions in one process. No Docker-per-team.
- **Organization MCP Server** -- the control plane. Manages hierarchy, messaging, escalation, task queues, scope admission.
- **Channel adapters** -- the only component unique to the main agent. Everything else is uniform.
- **Trigger Engine** -- fires tasks into teams via the Org MCP on schedule, message, keyword, or webhook events.
- **SQLite** -- durable workflow state (task queues, org tree, dedup). Sessions are disposable.

---

## Uniform Recursive Design

Every team node in the hierarchy is structurally identical: a `query()` session with Org MCP tools. The main agent differs from child teams in exactly one way -- it has channel MCP servers (Discord, CLI, Slack) attached.

```mermaid
graph TD
    main["Main Agent<br/>org-mcp + channel-mcp"]
    teamA["Team A<br/>org-mcp"]
    teamB["Team B<br/>org-mcp"]
    ops["Operations<br/>org-mcp + loggly-mcp"]
    fe["Frontend<br/>org-mcp"]
    be["Backend<br/>org-mcp + db-mcp"]

    main --> teamA
    main --> teamB
    teamA --> ops
    teamB --> fe
    teamB --> be
```

Each node can:

- **Delegate down** -- send tasks to child teams
- **Escalate up** -- send issues to its parent
- **Spawn children** -- create new child teams on demand
- **Use subagents** -- run focused subtasks within its own session

Depth is unlimited. A one-layer deployment (main + workers) and a five-layer deployment use the same code paths.

---

## Organization MCP Server (Control Plane)

The Org MCP Server (~500 lines) is the sole authority for team orchestration. It owns the org tree, enforces parent-child communication boundaries, manages task admission, and provides audit trails.

### Tools

| Tool | Purpose | Who Can Call | Enforcement |
|---|---|---|---|
| `spawn_team(name, config)` | Create a new `query()` session from config.yaml | Any team (becomes parent) | Records parent-child in org tree. Validates config. |
| `delegate_task(team, task, priority?)` | Send a task to a child team | Parent of target only | Validates caller is parent. Runs scope admission. Enqueues in priority queue. |
| `escalate(message)` | Send an issue to the caller's parent | Any team with a parent | Delivers to immediate parent only. Logged with correlation ID. |
| `send_message(target, msg)` | Direct message to parent or child | Any team | Validates target is caller's direct parent or child. |
| `get_status(team?)` | Query status of managed teams | Any team | Returns only the caller's own children. Shows queue depth, current task, pending tasks. |
| `shutdown_team(name)` | End a child team's session | Parent of target only | Persists pending tasks to SQLite. Marks team as idle. |

### Communication Flow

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

### Scope Admission Control

When `delegate_task` is called, the Org MCP runs scope validation **before** dispatching:

1. Extract keywords from the task description
2. Check against the target team's `scope.accepts` (must match at least one)
3. Check against `scope.rejects` (must match none)
4. If no keyword matches either list, the task is admitted (the agent decides)
5. If rejected, return an error to the caller immediately -- the parent must re-route

---

## Team Configuration

Each team has a `config.yaml` manifest that defines its identity, scope, capabilities, and constraints.

```yaml
# /data/teams/operations/config.yaml
name: operations
parent: main
description: "Monitors logs and system health"

scope:
  accepts: ["monitoring", "logging", "alerting", "incident-response", "health-check"]
  rejects: ["development", "marketing", "finance"]

allowed_tools:                     # deny-by-default allowlist
  - Read
  - Glob
  - Grep
  - Bash
  - mcp__loggly-mcp__*             # all tools from loggly MCP server

secret_refs:                       # reference names only -- never inline values
  - LOGGLY_TOKEN
  - LOGGLY_SUBDOMAIN

mcp_servers:
  - loggly-mcp

provider_profile: default-sonnet   # selects from /data/config/providers.yaml

maxTurns: 50                       # optional, defaults to 50
```

**Key constraints:**

- `allowed_tools` defines what the team can use. Enforcement is via the SDK's `canUseTool` callback (not `allowedTools`, which only auto-approves). The callback checks each tool call against this list and denies unlisted tools. Glob patterns (e.g., `mcp__loggly-mcp__*`) are supported.
- `secret_refs` are **names**, not values. The Org MCP resolves them from `/data/secrets/{team}.env` at spawn time.
- `provider_profile` selects from centrally approved profiles. Teams cannot specify raw API URLs or keys.
- `scope` drives automated admission control in the Org MCP before the task reaches the agent.

---

## Secrets Management

Secrets are strictly separated from team manifests.

```
config.yaml (checked in)          /data/secrets/ (git-ignored)
─────────────────────────         ────────────────────────────
secret_refs:                      # /data/secrets/operations.env
  - LOGGLY_TOKEN          ──────► LOGGLY_TOKEN=abc123
  - LOGGLY_SUBDOMAIN       ────► LOGGLY_SUBDOMAIN=mycompany
```

**Resolution flow:**

1. Team's `config.yaml` lists secret reference names in `secret_refs`
2. At spawn, Org MCP reads `/data/secrets/{team}.env` (plus `/data/secrets/global.env` for shared secrets)
3. Resolved values are injected into the session's `env` parameter
4. A `SecretString` class wraps all secret values -- `toString()` returns `[REDACTED]`
5. The credential-scrubbing log transport middleware strips any leaked secret values from all output before it reaches log sinks

**No secret value ever appears in config.yaml, rule files, or logs.**

---

## Provider Profiles

AI provider configuration is centrally managed. Teams select from approved profiles -- they cannot specify raw API URLs or keys.

```yaml
# /data/config/providers.yaml (admin-managed)
profiles:
  default-sonnet:
    type: api
    api_url: "https://api.anthropic.com"
    api_key_ref: ANTHROPIC_API_KEY    # resolved from /data/secrets/global.env
    model: "claude-sonnet-4-6-20250514"

  default-haiku:
    type: api
    api_url: "https://api.anthropic.com"
    api_key_ref: ANTHROPIC_API_KEY
    model: "claude-haiku-4-5-20251001"

  oauth:
    type: oauth
    oauth_token_env: "CLAUDE_CODE_OAUTH_TOKEN"
```

The Org MCP resolves the selected profile at spawn time and sets the appropriate environment variables (`ANTHROPIC_BASE_URL`, `ANTHROPIC_API_KEY`, `ANTHROPIC_DEFAULT_*_MODELS`) on the session.

---

## Rule Cascade

Rules are markdown files organized in a cascade that flows from global to team-specific. The Org MCP Server concatenates them into the `systemPrompt` at spawn time.

### Loading Order

```
/data/rules/global/*.md           Global rules (all agents)
    |
    v
/data/main/org-rules/*.md         Main agent org-rules (cascades to all children)
    |
    v
/data/teams/{parent}/org-rules/*.md   Parent org-rules (cascades to children)
    |
    v
/data/teams/{team}/org-rules/*.md     Team org-rules (cascades to this team's children)
    |
    v
/data/teams/{team}/team-rules/*.md    Team-only rules (no cascade)
```

### Rule Directories

Each team has exactly two rule directories:

| Directory | Scope | Cascades? |
|---|---|---|
| `org-rules/` | This team and all descendants | Yes -- inherited by all sub-teams at any depth |
| `team-rules/` | This team only | No |

Global rules in `/data/rules/global/` apply to every agent in the system.

### Loading Strategies

| Source | What It Provides | When Loaded |
|---|---|---|
| `systemPrompt` (concatenated cascade) | Core rules from the full cascade | Session start |
| `settingSources: ["project"]` | CLAUDE.md from workspace directory | Session start |
| Document MCP server | Detailed reference rules, historical memory | On demand (RAG) |
| Direct file reads | Team-specific overrides or one-off rules | As needed during execution |

### Example Global Rules

```
/data/rules/global/
├── ethics.md               # Behavioral constraints for all agents
├── sdk-capabilities.md     # What the SDK can and cannot do
└── escalation-policy.md    # When and how to escalate
```

---

## Skills and Subagents

Agent identity and capabilities are deliberately separated:

- **Subagents** (`subagents/*.md`) define **WHO** -- personality, perspective, skill references
- **Skills** (`skills/*.md`) define **HOW** -- step-by-step procedures for specific tasks

```
/data/teams/engineering/
├── subagents/                      # WHO does things
│   ├── devops.md                   # uses: [deploy, incident-response]
│   └── reviewer.md                 # uses: [code-review]
├── skills/                         # HOW to do things
│   ├── deploy.md
│   ├── code-review.md
│   └── incident-response.md
```

**Design rationale:**

- Change HOW something is done -- edit a single skill file
- Add a new agent -- create a subagent.md and reference existing skills
- Same skill reusable across multiple agents
- Skills evolve independently with governance controls
- The orchestrator (team session) can also invoke skills directly, not only through subagents

Subagent definitions are loaded into the SDK's `agents` option at session creation. They run within the parent session (same `query()` call) -- instant, no separate session overhead.

---

## Trigger Engine

The Trigger Engine (~250 lines) replaces ad-hoc cron with a formal system supporting multiple trigger types.

### Trigger Types

| Type | Fires When | Example |
|---|---|---|
| `schedule` | Cron expression matches | `"0 9 * * *"` (daily at 9am) |
| `message` | Message matches pattern in a channel | Regex on incoming Discord/Slack messages |
| `keyword` | Specific keyword detected | `"deploy"`, `"incident"` |
| `webhook` | HTTP POST received at endpoint | GitHub push event, PagerDuty alert |

### Configuration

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

### Execution Flow

1. Trigger Engine loads configs from `/data/rules/triggers.yaml` at bootstrap
2. Registers handlers per trigger type (node-cron for schedules, pattern matchers for messages, HTTP listeners for webhooks)
3. When a trigger fires, the engine calls `orgMcp.delegateTask(team, task)`
4. Deduplication is enforced via SQLite -- event IDs with TTLs prevent duplicate processing
5. Rate limiting per trigger source prevents runaway execution

### TypeScript Interface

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

---

## Isolation Model

OpenHive v3 uses **cooperative isolation within a trust boundary**. All teams run in the same process -- isolation is enforced by the SDK and Org MCP, not by OS-level mechanisms.

This is an explicit design choice: the trust boundary is the container. Within it, isolation is cooperative and audited, not adversarial.

### Isolation Mechanisms

| Concern | Mechanism | Enforcement Point |
|---|---|---|
| File system boundaries | `cwd` per session | SDK `cwd` option + PreToolUse hook blocks path traversal |
| Secret scoping | Secret refs resolved per team | Org MCP resolves from `/data/secrets/{team}.env` at spawn |
| Tool access | Deny-by-default via `canUseTool` callback | SDK `canUseTool` checks each tool call against config.yaml `allowed_tools`; unlisted tools denied |
| MCP server access | Scoped MCP servers per team | Only servers listed in team's config.yaml are attached |
| Communication boundaries | Org tree validation | Org MCP enforces parent/child only for all messaging tools |
| Behavioral constraints | Rules (systemPrompt per team) | Rule cascade loaded at spawn |
| Shared data | Explicit `/data/shared/` directory | Teams must explicitly place files there; not in any team's cwd |
| Credential protection | SecretString class + log transport scrubber | Defense in depth: class wrapping + transport-layer scrubbing + audit |

### Defense in Depth

Invariant enforcement uses three layers:

1. **SDK hooks (PreToolUse / PostToolUse)** -- intercept tool calls before and after execution; block workspace escapes, audit timing
2. **Tool handler validation** -- Org MCP tools validate caller identity, parent-child relationships, scope admission
3. **Credential scrubbing** -- SDK `stderr` callback + Pino transport strip secret values from all output before it reaches any log sink
4. **Post-execution audit** -- structured logging of all operations for review

No single layer is trusted alone.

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

## Memory System

Each team has persistent memory stored on disk. Memory survives session restarts because it is filesystem-based, not tied to SDK sessions.

### Storage Layout

```
/data/teams/{name}/memory/
├── MEMORY.md           # Index and recent summary
├── decisions.md        # Key decisions made by this team
├── lessons.md          # Lessons learned from past tasks
```

### Loading Strategy

| Memory Type | Storage | How Loaded | When |
|---|---|---|---|
| Recent memories | `MEMORY.md` summary | Appended to `systemPrompt` at spawn | Session start |
| Historical memories | `decisions.md`, `lessons.md`, etc. | Retrieved via Document MCP (RAG) | On demand during execution |
| Parent context | Parent team's memory directory | Read-only access | On demand |

**Key constraints:**

- Memory is managed by the Org MCP, not by SDK conventions (`settingSources` is not used for memory)
- Teams can read (but not write) their parent team's memory for organizational context
- Retention policy: auto-archive after configurable N days, summarize old memories, lazy RAG loading
- Memory files are NOT loaded via `settingSources` -- the Org MCP controls what goes into `systemPrompt`

---

## SDK Integration

### Session Spawning

The Org MCP creates each team session using the Claude Agent SDK's `query()` function:

```typescript
const teamSession = query({
  prompt: initialTask,
  options: {
    // --- Prompt & Rules ---
    systemPrompt: {
      type: "preset",
      preset: "claude_code",
      append: loadRules(teamConfig.name),             // append rule cascade to Claude Code's built-in prompt
    },
    settingSources: ["project"],                       // loads CLAUDE.md from workspace

    // --- Tools & Permissions ---
    tools: { type: "preset", preset: "claude_code" }, // provides Read/Write/Edit/Bash/Glob/Grep/etc.
    permissionMode: "bypassPermissions",              // autonomous sessions — no interactive prompts
    allowDangerouslySkipPermissions: true,            // required with bypassPermissions
    canUseTool: buildToolAllowlist(teamConfig),        // deny-by-default: only config.yaml allowed_tools pass

    // --- Environment ---
    mcpServers: buildMcpConfig(teamConfig),            // from config.yaml mcp_servers
    env: resolveSecretRefs(teamConfig.secret_refs),    // from /data/secrets/{team}.env
    cwd: `/data/teams/${teamConfig.name}/workspace`,
    model: resolveProviderProfile(teamConfig.provider_profile),

    // --- Hooks (invariant enforcement) ---
    hooks: {
      PreToolUse: [
        { matcher: "Read|Write|Edit", hooks: [enforceWorkspaceBoundary] },
        { matcher: "Bash", hooks: [enforceWorkspaceBoundary] },
        { matcher: ".*", hooks: [auditLoggerStart] }
      ],
      PostToolUse: [
        { matcher: ".*", hooks: [auditLoggerEnd] }
      ]
    },

    // --- Logging & Output ---
    stderr: credentialScrubbingStderr,                 // scrubs secrets from SDK stderr output

    // --- Subagents ---
    agents: loadSubagents(teamConfig.name),            // from subagents/*.md
    maxTurns: teamConfig.maxTurns || 50,
  }
});
```

**Key SDK options explained:**

| Option | Purpose |
|---|---|
| `tools: { type: "preset", preset: "claude_code" }` | Gives agents access to built-in tools (Read, Write, Edit, Bash, Glob, Grep, etc.) |
| `systemPrompt: { type: "preset", preset: "claude_code", append: ... }` | Uses Claude Code's default tool instructions + appends our rule cascade |
| `permissionMode: "bypassPermissions"` | Autonomous sessions run without interactive permission prompts |
| `canUseTool: buildToolAllowlist(teamConfig)` | **Deny-by-default enforcement.** The SDK's `allowedTools` only auto-approves (doesn't restrict). For true deny-by-default, use `canUseTool` callback that checks against `config.yaml`'s `allowed_tools` list. |
| `stderr: credentialScrubbingStderr` | Intercepts SDK process output, scrubs secrets before forwarding to application logger |

### What the SDK Provides (No Custom Code Needed)

The Claude Agent SDK replaces most of v2's infrastructure:

| Capability | SDK Feature | Replaces |
|---|---|---|
| Agent execution | `query()` | Custom agent loop |
| Tool use | Built-in tool handling | Tool dispatch framework |
| Subagents | `agents` option | Custom subagent spawning |
| File operations | Read/Write/Edit/Glob/Grep | Custom file tools |
| Shell execution | Bash tool | Custom exec wrapper |
| MCP integration | `mcpServers` option | Custom MCP client |
| Session isolation | `cwd` + `env` options | Docker volume mounts |
| Invariant hooks | `hooks` option | Custom middleware |
| Project settings | `settingSources` | Custom config loading |

### On-Demand Team Spawning

Teams are spawned when work arrives and shut down on idle:

1. `delegate_task` targets a team that has no active session
2. Org MCP reads the team's `config.yaml`
3. Org MCP spawns a new `query()` session with the resolved config
4. Session processes the task queue
5. After configurable idle timeout with no new tasks, session shuts down
6. Next `delegate_task` spawns a fresh session

Sessions are disposable. No attempt is made to resume or persist SDK sessions. Continuity comes from durable state (SQLite) and memory (filesystem).

---

## Workflow Durability and Recovery

### What Is Durable (SQLite)

| State | Persisted In | Purpose |
|---|---|---|
| Org tree (parent-child relationships) | SQLite | Rebuild hierarchy on restart |
| Task queues (status, priority, correlation IDs) | SQLite | Resume pending work |
| Team status (active/idle/shutdown) | SQLite | Know which teams to re-spawn |
| Trigger dedup state (event IDs, TTLs) | SQLite | Prevent duplicate processing |
| Escalation correlation IDs | SQLite | Track cross-team workflows |

### What Is Disposable

- SDK session IDs
- In-flight conversation context (rebuilt from memory + rules at re-spawn)

### Restart Recovery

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
    H --> I[System operational]
```

On restart:
1. Load org tree from SQLite (who are the teams, what are the parent-child relationships)
2. Re-spawn sessions from `config.yaml` for teams with pending tasks (sessions are never resumed -- always fresh)
3. Re-queue pending tasks from SQLite state
4. Memory files provide context continuity across the fresh sessions
5. Resume the Trigger Engine

### Crash During Task Execution

If a session dies mid-task (container restart, OOM kill, unexpected exception, etc.), the system recovers automatically:

1. **Session is lost.** The SDK `query()` session is disposable -- there is nothing to resume.
2. **Org MCP detects the loss.** Either a periodic health check discovers the session is gone, or the next `delegate_task` / `get_status` call targeting that team fails.
3. **Task marked as failed.** The Org MCP updates the task's status in SQLite to `failed` with reason `session_lost`.
4. **Task re-queued.** The failed task is re-inserted into the team's priority queue with its original priority.
5. **Fresh session spawned.** The Org MCP reads the team's `config.yaml` and creates a new `query()` session (same process as on-demand spawning).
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
    Fresh session spawned from config.yaml
        |
    Task dispatched to new session
        |
    Memory files provide pre-crash context
```

**No manual intervention is required.** The only observable effect is that the task takes longer (it restarts from the beginning, not from a mid-task checkpoint). If the same task fails repeatedly (configurable threshold, default: 3), it is marked as `permanently_failed` and escalated to the parent team.

### Automated Backups

Nightly SQLite backup. Backup encryption key stored separately from backup data.

---

## Logging

**Requirement:** Verbose structured logging for everything. All operations, at all levels, with full context. Logs are the primary debugging tool for an AI-driven system where behavior is non-deterministic.

### Log Levels

| Level | Purpose | Examples |
|---|---|---|
| `trace` | Fine-grained execution detail | Tool input/output, rule loading, prompt assembly, MCP message payloads |
| `debug` | Internal system decisions | Scope matching results, queue operations, session lifecycle events |
| `info` | Operational events | Team spawns/shutdowns, task delegation, escalation, trigger fires |
| `warn` | Recoverable problems | Task retry, session re-spawn, dedup collision, scope ambiguity |
| `error` | Failures requiring attention | Task permanently failed, session crash, config validation error, hook failure |

Default level: `info`. Configurable globally (`/data/config/logging.yaml`) and per-team (`config.yaml`).

### What Is Logged (Verbose by Default)

Every operation produces structured log entries:

- **Team lifecycle:** spawn, idle, shutdown, crash, re-spawn (with session duration, task count)
- **Task flow:** delegation, queue insertion, dispatch, completion, failure, re-queue (with correlation IDs)
- **Escalation:** escalation sent, received, resolved, timeout (with full escalation chain)
- **Tool calls:** tool name, input summary, duration, result summary, hook decisions (via PreToolUse/PostToolUse)
- **Scope admission:** accept/reject with matching keywords and scores
- **Triggers:** fire, dedup hit, dedup miss, rate limit, dispatch target
- **Rule loading:** which rules loaded, cascade order, any conflicts detected
- **MCP operations:** MCP tool calls, MCP server connections/disconnections
- **Errors:** full stack traces, context, affected team/task/agent

### Transports (Dual Output)

Logs go to **two destinations** simultaneously:

1. **stdout** -- Structured JSON via Pino. Default sink. Always active. Enables `docker logs`, log aggregation, and piping to external services.
2. **SQLite** -- All log entries at `info` level and above persisted to `/data/logs.db` for querying, retention, and replay. Schema: `(timestamp, level, team, task_id, correlation_id, event_type, message, context_json)`.

Users can add additional transports (Loggly, file rotation, etc.) via `/data/config/logging.yaml`:

```yaml
# /data/config/logging.yaml
level: info                    # global default
transports:
  stdout: { enabled: true }    # always on
  sqlite: { enabled: true, retention_days: 30 }
  # loggly: { enabled: true, token_ref: LOGGLY_TOKEN, subdomain: mycompany }
teams:
  operations: { level: debug } # per-team override
```

### Credential Scrubbing (Hard Requirement)

All log output is scrubbed before reaching ANY transport:

1. **`SecretString` class** -- wraps all secret values; `toString()` returns `[REDACTED]`. First line of defense.
2. **SDK `stderr` callback** -- intercepts SDK process output, scrubs known secret patterns before forwarding to Pino.
3. **Pino scrubbing transport** -- final layer: regex-based scrubbing of any remaining secret patterns in serialized log output before writing to stdout or SQLite.
4. **PostToolUse hooks** -- can scrub tool results before they enter the conversation context.

No secret value ever appears in any log transport.

---

## Data Layout

```
/data/
├── shared/                              # Cross-team shared data (opt-in)
├── main/
│   ├── workspace/                       # Main agent working directory (cwd)
│   └── org-rules/                       # Rules that cascade to ALL teams
│       └── core-policies.md
├── teams/
│   ├── engineering/
│   │   ├── config.yaml                  # Team manifest
│   │   ├── workspace/                   # Team cwd
│   │   ├── org-rules/                   # Cascades to engineering's children
│   │   │   └── code-standards.md
│   │   ├── team-rules/                  # Engineering only (no cascade)
│   │   │   └── review-process.md
│   │   ├── subagents/                   # WHO: agent definitions
│   │   │   ├── devops.md
│   │   │   └── reviewer.md
│   │   ├── skills/                      # HOW: reusable procedures
│   │   │   ├── deploy.md
│   │   │   ├── code-review.md
│   │   │   └── incident-response.md
│   │   └── memory/                      # Persistent team memory
│   │       ├── MEMORY.md
│   │       ├── decisions.md
│   │       └── lessons.md
│   ├── operations/
│   │   ├── config.yaml
│   │   ├── workspace/
│   │   ├── org-rules/
│   │   ├── team-rules/
│   │   ├── subagents/
│   │   ├── skills/
│   │   └── memory/
│   └── frontend/
│       ├── config.yaml
│       ├── workspace/
│       ├── org-rules/
│       ├── team-rules/
│       ├── subagents/
│       ├── skills/
│       └── memory/
├── secrets/                             # Git-ignored, user-editable
│   ├── global.env                       # Shared secrets (API keys, etc.)
│   ├── operations.env                   # Operations team secrets
│   └── engineering.env                  # Engineering team secrets
├── config/
│   └── providers.yaml                   # Centrally approved AI provider profiles
└── rules/
    ├── global/                          # Rules loaded by ALL agents
    │   ├── ethics.md
    │   ├── sdk-capabilities.md
    │   └── escalation-policy.md
    └── triggers.yaml                    # Trigger Engine configuration
```

### Directory Purposes

| Directory | Owner | Purpose |
|---|---|---|
| `/data/main/` | Main agent | Workspace and org-rules that cascade to all teams |
| `/data/teams/{name}/` | Individual team | All team-specific config, rules, skills, memory |
| `/data/teams/{name}/workspace/` | Team (cwd) | Working directory scoped by SDK; hooks enforce boundaries |
| `/data/teams/{name}/org-rules/` | Team + descendants | Rules that cascade to this team's sub-teams |
| `/data/teams/{name}/team-rules/` | Team only | Rules for this team; do not cascade |
| `/data/teams/{name}/subagents/` | Team | Agent identity definitions (WHO) |
| `/data/teams/{name}/skills/` | Team | Reusable procedure definitions (HOW) |
| `/data/teams/{name}/memory/` | Team | Persistent memory files; parent has read-only access |
| `/data/secrets/` | Admin | Secret env files, git-ignored, one per team + global |
| `/data/config/` | Admin | Centrally managed provider profiles |
| `/data/rules/global/` | Admin | Rules applied to every agent in the system |
| `/data/shared/` | Any team (opt-in) | Explicitly shared cross-team data |

---

## Code Inventory

Total codebase: ~2,000-3,000 lines of TypeScript. Everything else is rules (markdown), skills (markdown), config (YAML), and off-the-shelf MCP servers.

| Component | ~Lines | Purpose |
|---|---|---|
| Channel adapters (Discord, CLI, Slack) | ~500 | Receive messages from humans, relay to main agent |
| Organization MCP Server | ~500 | Org tree, messaging, escalation, scope admission, priority queue |
| Secret resolver + scope validator | ~200 | Resolve secret refs from env files, validate scope keywords |
| Trigger Engine | ~250 | Schedule/message/keyword/webhook handlers + dedup + rate limiting |
| SDK hook functions | ~200 | Workspace boundary enforcement, audit logging, credential scrubbing |
| Bootstrap / entry point | ~150 | Wire MCP servers, triggers, health checks, start main agent |
| State persistence (SQLite) | ~150 | Org tree, task queues, trigger dedup, backup routines |
| Shared utilities (types, errors, logging) | ~300 | SecretString, error handling, structured logging, TypeScript interfaces |

### Hook Functions

```
src/hooks/
├── workspace-boundary.ts    # PreToolUse: block file access outside team's cwd
├── audit-logger.ts          # PreToolUse: log task start; PostToolUse: log completion + timing
├── credential-scrubber.ts   # stderr callback + Pino transport: strip secret values from all output
└── index.ts                 # Exports all hooks and scrubbing utilities by name
```

Hooks are TypeScript code in the codebase, referenced by name in config. They cascade like rules: global hooks apply to all teams, parent hooks cascade to children.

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

### Scenario 3: On-Demand Team Spawning

Work arrives for a team that does not yet have an active session.

```mermaid
sequenceDiagram
    participant Main as Main Agent
    participant OrgMCP as Org MCP Server
    participant SQLite as SQLite
    participant QA as QA Team (new session)

    Main->>OrgMCP: delegate_task("qa", "Run integration tests")
    Note over OrgMCP: No active session for "qa"
    OrgMCP->>OrgMCP: Read /data/teams/qa/config.yaml
    OrgMCP->>OrgMCP: Resolve secrets, provider profile, rules
    OrgMCP->>QA: spawn query() session
    OrgMCP->>SQLite: Record team status: active
    OrgMCP->>QA: Deliver task: "Run integration tests"
    QA->>QA: Execute (loads memory, runs tests)
    QA-->>Main: "Integration tests passed"
    Note over QA: Idle timeout expires
    OrgMCP->>SQLite: Record team status: idle
    OrgMCP->>QA: Shutdown session
```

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
    OrgMCP->>OrgMCP: Create /data/teams/marketing-q4/config.yaml
    OrgMCP->>OrgMCP: Generate initial rules from parent org-rules
    OrgMCP->>MQ4: Spawn query() session
    OrgMCP-->>Main: Team "marketing-q4" created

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

- `spawn_team` creates the config.yaml, resolves secrets and provider profile, and spawns the session in one call.
- The new team inherits its parent's org-rules automatically (rule cascade applies).
- The new team's `scope.accepts` controls what tasks it will admit.
- When the initiative ends, `shutdown_team` persists any pending work and archives the team's memory for future reference.
- The team's config.yaml and memory remain on disk after shutdown. The team can be re-spawned later if needed.

---

## Design Decisions Summary

| Decision | Choice | Rationale |
|---|---|---|
| Container strategy | Single container | SDK provides per-session isolation (cwd, env, hooks, scoped MCP). No Docker-per-team overhead. |
| Hierarchy mechanism | Organization MCP Server | Custom MCP as control plane manages hierarchy, admission, audit. Unlimited depth. |
| Team config format | config.yaml per team | Declarative manifest: scope, tools, MCP servers, provider profile. Secret references only. |
| Tool restrictions | Deny-by-default allowlists | Teams get explicit tool allowlists. Unlisted tools are blocked. |
| Invariant enforcement | SDK hooks + tool handler validation + audit | Defense in depth. No single layer trusted alone. |
| Behavior definition | Markdown rules with cascade | systemPrompt + CLAUDE.md + Document MCP for on-demand loading. |
| Agent hierarchy | Uniform recursive design | Every node is the same: a `query()` session with Org MCP tools. Main differs only in channel MCP. |
| Isolation model | Cooperative within trust boundary | SDK cwd/env/hooks provide cooperative isolation. Not OS-level. Explicit trust model. |
| Secret management | Separate from manifest | config.yaml has reference names. Values in `/data/secrets/{team}.env`. SecretString class for runtime. |
| Provider governance | Central approved profiles | Teams select from `/data/config/providers.yaml`. Cannot specify raw URLs or keys. |
| Workflow durability | SQLite for state, filesystem for memory | Task queues, org tree, dedup state in SQLite. Memory on disk. SDK sessions are disposable. |
| Scheduling | Trigger Engine (not bare cron) | Formal system with schedule/message/keyword/webhook types, dedup, rate limiting. |
| Code budget | ~2,000-3,000 lines TypeScript | Includes error handling, types, logging. Everything else is rules, config, and off-the-shelf MCP. |
| SDK abstraction | Committed to Claude Agent SDK | No abstraction layer for v3. Abstract later if provider switching is needed. |
