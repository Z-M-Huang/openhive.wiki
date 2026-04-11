# OpenHive v4 Architecture

OpenHive v4 is a rules-first agentic system. Behavior lives in markdown rules; infrastructure is minimal TypeScript built on the Vercel AI SDK 6 (`ai@^6`). Inline AI SDK organization tools act as the control plane, managing a uniform recursive hierarchy of agent teams running as `streamText()` sessions inside a single Docker container.

**Core principle:** If behavior can be expressed as a rule, it is a rule -- not code.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Uniform Recursive Design](#uniform-recursive-design)
- [[Organization-Tools]] -- Control plane: org tree, tools, routing metadata (list_teams), task queue, escalation scenarios
- [[Team-Configuration]] -- config.yaml, secrets, provider profiles, rule cascade, skills/subagents
- [[Memory-System]] -- Memory: search pipeline, embedding config, per-team isolation
- [[SDK-Integration]] -- Session spawning, SDK options, on-demand team spawning
- [[Isolation-Model]] -- Cooperative isolation, mechanisms, defense in depth
- [[Channel-Adapters]] -- WebSocket protocol, Discord adapters, notification routing
- [[Triggers]] -- Trigger engine: types, config, execution flow, circuit breaker, notification routing
- [[Logging]] -- Log levels, transports, credential scrubbing
- [[Durability-Recovery]] -- Durable state, restart recovery, crash handling, backups
- [Data Layout](#data-layout)
- [Code Inventory](#code-inventory)
- [Design Decisions Summary](#design-decisions-summary)

---

## Architecture Overview

```mermaid
graph TB
    subgraph container["Single Docker Container"]
        direction TB

        subgraph process["Main Process (TypeScript)"]
            bootstrap["Bootstrap"]
            channels["Channel Adapters<br/>WebSocket / Discord"]
            trustgate["TrustGate<br/>Sender trust evaluation"]
            classifier["TopicClassifier<br/>(0 topics: skip, 1: agent evaluates,<br/>2+: lightweight LLM)"]
            dashboard["Dashboard<br/>Read-only admin views"]
            orgtools["Organization Tools (Inline)<br/>(Control Plane)"]
            skillrepo["Skill Repo Tool<br/>search_skill_repository"]
            hooks["Tool Guards + withAudit() Wrappers"]
            triggers["Trigger Engine"]
            sqlite["SQLite State Store<br/>(15+ tables incl. topics)"]
            memoryIndex["Memory Index<br/>(embedding + keyword search)"]
        end

        subgraph sessions["Agent Sessions (streamText() calls)"]
            main1["Main Agent Session — Topic 1<br/>cwd: .run/teams/main"]
            main2["Main Agent Session — Topic 2<br/>cwd: .run/teams/main"]

            eng["Engineering Session<br/>cwd: .run/teams/engineering<br/>MCP: org"]

            ops["Operations Session<br/>cwd: .run/teams/operations<br/>MCP: org"]

            fe["Frontend Session<br/>cwd: .run/teams/frontend<br/>MCP: org"]
        end

        bootstrap --> orgtools
        bootstrap --> channels
        bootstrap --> triggers
        bootstrap --> hooks

        channels --> trustgate
        trustgate --> classifier
        classifier --> main1
        classifier --> main2
        orgtools --> main1
        orgtools --> main2
        orgtools --> eng
        orgtools --> ops
        orgtools --> fe
        triggers --> orgtools
        orgtools --> sqlite
        skillrepo --> orgtools
        memoryIndex --> sqlite
        dashboard --> sqlite

        main1 -->|"spawn_team / delegate_task"| eng
        main1 -->|"spawn_team / delegate_task"| ops
        eng -->|"spawn_team / delegate_task"| fe
        eng -->|"escalate"| main1
        fe -->|"escalate"| eng
        ops -->|"escalate"| main1
    end

    users["Users"] --> channels
    schedules["Schedules / Keywords"] --> triggers
```

Key points:

- **Single container** -- all teams run as AI SDK `streamText()` sessions in one process. No Docker-per-team.
- **Inline organization tools** -- the control plane. Manages hierarchy, messaging, escalation, task queues, routing metadata (list_teams). Defined as AI SDK `tool()` calls, no HTTP transport.
- **Channel adapters** -- the only component unique to the main agent. Everything else is uniform.
- **Trigger Engine** -- fires tasks into the task queue on schedule, message, or keyword events.
- **TrustGate** -- gates all inbound messages by sender trust level. Untrusted or unknown senders are rejected before reaching the classifier.
- **Dashboard** -- read-only operational views for admins. Queries SQLite directly; no write path. See [[Admin-Dashboard]].
- **SQLite** -- durable workflow state (task queues, org tree, dedup). Sessions are disposable.

---

## Uniform Recursive Design

Every team node in the hierarchy is structurally identical: a `streamText()` session with inline organization tools. The main agent differs from child teams in exactly one way -- it has channel adapters (WebSocket, Discord) attached.

```mermaid
graph TD
    main["Main Agent<br/>org-tools + channel adapters"]
    teamA["Team A<br/>org-tools"]
    teamB["Team B<br/>org-tools"]
    ops["Operations<br/>org-tools + loggly-mcp"]
    fe["Frontend<br/>org-tools"]
    be["Backend<br/>org-tools + db-mcp"]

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

### Session Lifecycle

Each session initialization follows a fixed order to assemble the AI SDK context:

**Tool Assembly Order:**

1. **Built-in tools** — Read, Write, Edit, Glob, Grep, Bash (always loaded)
2. **Org tools** — spawn_team, delegate_task, escalate, etc. (if allowed by `allowed_tools`)
3. **Trigger tools** — create_trigger, enable_trigger, etc. (if allowed)
4. **Browser tools** — browser_navigate, browser_screenshot, etc. (if allowed + Playwright available)
5. **Vault tools** — vault_set, vault_get, vault_list, vault_delete (if allowed)
6. **Plugin tools** — Loaded from `.run/teams/{name}/plugins/` only if active skill declares them in `## Required Tools`

**Plugin tool loading flow:**

```mermaid
flowchart TD
    A[Session creation] --> B[Load built-in tools]
    B --> C[Load org/trigger/vault tools per allowed_tools]
    C --> D{Active skill exists?}
    D -->|No| E[Generic task: no plugin tools]
    D -->|Yes| F[Parse skill's Required Tools section]
    F --> G["Load declared plugins from .run/teams/{name}/plugins/"]
    G --> H[Verify each tool: typecheck + security scan]
    H --> I{All pass?}
    I -->|Yes| J["Namespace tools: {team}.{tool_name}"]
    I -->|No| K[Reject with error guidance]
    J --> L[Merge into activeTools]
    E --> M[activeTools = built-ins + org tools only]
    L --> N[activeTools includes plugin tools]
```

**Namespace isolation (AC-9):**

- Plugin tools are namespaced: `{team_name}.{tool_name}`
- `loadPluginTools(teamName, requiredTools, allowedTools)` returns only tools from that team's plugin directory
- Cross-team tool shadowing is impossible

---

## Data Layout

The data model uses three tiers with distinct mutability and ownership profiles.

### Tier 1 — System rules (baked into Docker image, immutable at runtime)

```
/app/system-rules/                       # Read-only inside container
├── ethics.md
├── sdk-capabilities.md
├── escalation-policy.md
└── sender-trust.md
```

These rules are bundled at image build time. They cannot be changed without rebuilding the image.

### Tier 2 — Admin config (mounted volumes, read-only or seeded)

```
/data/config/                            # Docker volume: ./data/config:/data/config:ro
│   providers.yaml                       # Centrally approved AI provider profiles
│   channels.yaml                        # Channel adapter configuration (includes trust: section for sender trust policy)

/data/rules/                             # Docker volume: ./data/rules:/data/rules
│   *.md                                 # Admin org-level rules (seeded, editable by admin)
```

`/data/config` is mounted read-only; the container cannot modify it. `/data/rules` is writable by admin but not by agents.

### Tier 3 — Runtime workspace (named Docker volume, writable)

```
.run/                                    # Docker volume: openhive-run:/app/.run
├── openhive.db                          # SQLite state store (task queues, org tree, memory, dedup, trigger configs)
├── shared/                              # Cross-team shared data (opt-in)
├── backups/                             # Automated backup snapshots
└── teams/
    ├── engineering/
    │   ├── config.yaml                  # Team manifest
    │   ├── org-rules/                   # Cascades to engineering's children
    │   │   └── code-standards.md
    │   ├── team-rules/                  # Engineering only (no cascade)
    │   │   ├── review-process.md
    │   │   └── team-context.md          # Permanent team context from spawn
    │   ├── skills/                      # HOW: reusable procedures
    │   │   ├── deploy.md
    │   │   ├── code-review.md
    │   │   └── incident-response.md
    │   └── subagents/                   # WHO: agent definitions
    │       ├── devops.md
    │       └── reviewer.md
    ├── operations/
    │   ├── config.yaml
    │   ├── org-rules/
    │   ├── team-rules/
    │   ├── skills/
    │   └── subagents/
    └── frontend/
        ├── config.yaml
        ├── org-rules/
        ├── team-rules/
        ├── skills/
        └── subagents/
```

### Docker Volumes Summary

| Mount | Source | Target | Mode |
|---|---|---|---|
| Admin config | `./data/config` | `/data/config` | `:ro` |
| Admin rules | `./data/rules` | `/data/rules` | rw (admin only) |
| Runtime workspace | `openhive-run` (named volume) | `/app/.run` | rw |

### Directory Purposes

| Directory | Owner | Purpose |
|---|---|---|
| `/app/system-rules/` | Image build | Core ethics and capability rules; immutable at runtime |
| `/data/config/` | Admin | Provider profiles and channel config; mounted read-only |
| `/data/rules/` | Admin | Org-level rules seeded by admin; not writable by agents |
| `.run/openhive.db` | Runtime | SQLite: task queues, org tree, routing keywords, trigger dedup, trigger configs, channel interactions (24h retention, descendant-aware history for prompt injection), sender_trust, trust_audit_log, plugin_tools |
| `.run/teams/{name}/` | Team (cwd) | Team directory and working directory; contains config, rules, skills, memory; tool guards enforce boundaries |
| `.run/teams/{name}/org-rules/` | Team + descendants | Rules that cascade to this team's sub-teams |
| `.run/teams/{name}/team-rules/` | Team only | Rules for this team; do not cascade |
| `.run/teams/{name}/subagents/` | Team | Agent identity definitions (WHO) |
| `.run/teams/{name}/skills/` | Team | Reusable procedure definitions (HOW) |
| `.run/teams/{name}/plugins/` | Team | Team-local plugin tools (TypeScript tool() definitions) |
| `.run/openhive.db` (memories table) | Team | Persistent memory entries in SQLite; per-team isolation via data access layer. See [[Memory-System]]. |
| `.run/shared/` | Any team (opt-in) | Explicitly shared cross-team data |
| `.run/backups/` | Runtime | Automated backup snapshots |

### Plugin Tools Table Schema

```sql
CREATE TABLE plugin_tools (
  team_name     TEXT    NOT NULL,
  tool_name     TEXT    NOT NULL,
  status        TEXT    NOT NULL DEFAULT 'active',  -- active | deprecated | failed_verification | removed
  source_path   TEXT    NOT NULL,                   -- .run/teams/{name}/plugins/{tool_name}.ts
  source_hash   TEXT    NOT NULL,                   -- SHA-256 of source file at last verification
  verification  TEXT    NOT NULL DEFAULT '{}',      -- JSON: {typescript, interface, security} results
  created_at    TEXT    NOT NULL DEFAULT (datetime('now')),
  updated_at    TEXT    NOT NULL DEFAULT (datetime('now')),
  verified_at   TEXT,                               -- last successful verification timestamp
  PRIMARY KEY (team_name, tool_name)
);
```

---

## Code Inventory

Initial codebase is estimated at ~2,000-3,000 lines of TypeScript. This is a **soft target**, not a hard constraint — the codebase will grow as features are added. Everything else is rules (markdown), skills (markdown), config (YAML), and off-the-shelf MCP servers.

| Component | ~Lines | Purpose |
|---|---|---|
| Channel adapters (WebSocket, Discord) | ~500 | Receive messages, progressive response protocol, notification routing |
| `sessions/tools/org-tools.ts` | ~350 | 12 org tools as inline AI SDK `tool()` definitions (spawn_team, delegate_task, escalate, etc.) |
| `sessions/tools/vault-tools.ts` | ~100 | 4 vault tools (vault_set, vault_get, vault_list, vault_delete) with write-access separation |
| `sessions/tools/trigger-tools.ts` | ~180 | 6 trigger tools as inline `tool()` definitions |
| `sessions/tools/browser-tools.ts` | ~200 | 8 browser tools calling BrowserRelay directly |
| `sessions/tools/web-fetch-tool.ts` | ~80 | Lightweight HTTP fetch with SSRF guards |
| `sessions/tools/guards.ts` | ~60 | Shared guard functions (assertCallerIsParent, assertBrowserEnabled) |
| Trigger Engine | ~250 | Schedule/message/keyword handlers + dedup + rate limiting + circuit breaker |
| Built-in tool guards + audit | ~300 | Workspace boundary enforcement, governance, credential write protection, audit logging (inline in tool definitions) |
| Entry point (`entrypoint.ts` + `index.ts` + `bootstrap-helpers.ts`) | ~300 | Process setup, wire tools, triggers, health checks, start main agent |
| `sessions/task-consumer.ts` + `message-handler.ts` | ~250 | Poll task queue, spawn sessions, route notifications, credential redaction, stall detection |
| `sessions/ai-engine.ts` + `provider-registry.ts` | ~250 | AI SDK streamText() runner, multi-provider registry |
| `sessions/tools/` (6 tools + guards + audit) | ~400 | Built-in Read/Write/Edit/Glob/Grep/Bash tools with inline security guards |
| `sessions/skill-loader.ts` + `subagent-factory.ts` + `prompt-builder.ts` | ~250 | Load skills/*.md, create subagent tool definitions, assemble system prompt |
| State persistence (SQLite + Drizzle ORM) | ~400 | 15+ tables: org_tree, scope_keywords, task_queue, trigger_dedup, log_entries, escalation_correlations, trigger_configs, channel_interactions, topics, memories, memory_chunks, embedding_cache, sender_trust, trust_audit_log, team_vault (+ FTS5 virtual table) |
| `sessions/tools/skill-repo-tool.ts` | ~120 | `search_skill_repository` tool: queries Vercel skills ecosystem (skills.sh) for matching skills (see [[Skill-Repository]]) |
| `topic-classifier.ts` | ~100 | Server-side topic classification for conversation threading (see [[Conversation-Threading]]) |
| `topic-registry.ts` | ~80 | Topic lifecycle management, state transitions, SQLite persistence (see [[Conversation-Threading]]) |
| `channels/trust-gate.ts` | ~180 | TrustGate: evaluates sender trust level, rejects untrusted inbound messages before classification |
| `storage/stores/sender-trust-store.ts` | ~100 | CRUD operations for the sender_trust table |
| `storage/stores/trust-audit-store.ts` | ~80 | Append-only writes to the trust_audit_log table |
| `config/trust-policy.ts` | ~60 | Zod schema + loader for trust policy configuration from channels.yaml |
| Trust tool handlers (3 tools) | ~100 | get_sender_trust, set_sender_trust, list_trust_audit — inline tool definitions |
| System rules: `sender-trust.md` | ~30 | LLM decision framework for sender trust evaluation |
| Dashboard API routes (`api/routes.ts`) | ~300 | Read-only HTTP endpoints for admin dashboard views |
| Dashboard static files (`public/`) | — | Static HTML/CSS/JS assets for the dashboard UI |
| Credential scrubbing + secrets | ~150 | `scrubSecrets()` + `scrubCredentialsFromContent()` in credential-scrubber.ts, `SecretString` class |
| System rules: `tool-guidelines.md` | ~80 | LLM decision framework for tool selection (see [[Tool-Guidelines]]) |
| System rules: `task-workflow.md` | ~60 | Structured task lifecycle phases (see [[Task-Workflow]]) |
| Shared utilities (types, errors, logging, config) | ~300 | Error handling, structured logging, TypeScript interfaces, YAML config validation |

### Key source files

```
src/
├── entrypoint.ts                  # Process entry: uncaught-exception handler, then imports index.ts
├── index.ts                       # App bootstrap: wire tools, triggers, health, starts main agent
├── bootstrap-helpers.ts           # Extracted bootstrap utilities (storage, trigger engine, channels)
├── health.ts                      # GET /health endpoint
├── channels/
│   ├── router.ts                  # Routes messages/responses, tracks channelId → adapter ownership
│   ├── ws-adapter.ts              # WebSocket adapter: progressive protocol (ack/progress/response)
│   ├── discord-adapter.ts         # Discord.js adapter: message chunking, notification channels
│   └── trust-gate.ts              # TrustGate: sender trust evaluation + rejection
├── sessions/
│   ├── task-consumer.ts           # Polls task queue, spawns sessions, routes notifications
│   ├── message-handler.ts         # Channel message → AI SDK streamText() → response
│   ├── ai-engine.ts               # Core session runner: streamText() with tool loop + progress
│   ├── provider-registry.ts       # Multi-provider registry (Anthropic, OpenAI, etc.)
│   ├── subagent-factory.ts        # Converts subagent/*.md → AI SDK tool() definitions
│   ├── prompt-builder.ts          # Assembles system prompt from rules, skills, memory
│   ├── skill-loader.ts            # Loads skills/*.md and subagents/*.md for a team session
│   ├── team-registry.ts           # Tracks active team sessions
│   └── tools/                     # Built-in tools + inline organization tools
│       ├── read.ts, write.ts, edit.ts, glob.ts, grep.ts, bash.ts  # Built-in file/shell tools
│       ├── org-tools.ts           # 12 org tools as inline AI SDK tool() definitions
│       ├── vault-tools.ts         # 4 vault tools (vault_set, vault_get, vault_list, vault_delete)
│       ├── trigger-tools.ts       # 6 trigger tools as inline tool() definitions
│       ├── browser-tools.ts       # 8 browser tools calling BrowserRelay directly
│       ├── web-fetch-tool.ts      # Lightweight HTTP fetch with SSRF guards
│       ├── browser-proxy.ts       # BrowserRelay: manages @playwright/mcp lifecycle via stdio
│       ├── url-validator.ts       # SSRF protection + domain allowlist validation
│       ├── guards.ts              # Shared guard functions (assertCallerIsParent, assertBrowserEnabled)
│       ├── active-tools.ts        # Extracted resolveActiveTools() utility
│       └── plugin-loader.ts       # Loads team-local plugins from .run/teams/{name}/plugins/
├── handlers/
│   └── tools/                     # Handler logic (preserved): spawn-team, delegate-task,
│       │                          # query-team, shutdown-team, create-trigger,
│       │                          # enable-trigger, disable-trigger, list-triggers,
│       │                          # test-trigger, update-team,
│       │                          # update-trigger, etc.
│       ├── get-sender-trust.ts    # Handler: look up sender trust level
│       ├── set-sender-trust.ts    # Handler: update sender trust level
│       └── list-trust-audit.ts    # Handler: query trust audit log
├── triggers/
│   ├── engine.ts                  # TriggerEngine: per-team handler registry, circuit breaker
│   ├── dedup.ts                   # SQLite-backed event deduplication
│   ├── rate-limiter.ts            # Per-source rate limiting
│   └── handlers/                  # schedule.ts, keyword.ts, message.ts
├── storage/
│   ├── database.ts                # better-sqlite3 + Drizzle ORM setup
│   ├── schema.ts                  # SQLite table definitions (includes memory, topics, and search index tables)
│   └── stores/                    # OrgStore, TaskQueueStore, TriggerStore, TriggerConfigStore,
│                                  # LogStore, EscalationStore, MemoryStore, InteractionStore,
│                                  # SenderTrustStore, TrustAuditStore
│       ├── sender-trust-store.ts  # CRUD for sender_trust table
│       └── trust-audit-store.ts   # Append-only writes to trust_audit_log
├── config/
│   ├── loader.ts                  # YAML loaders with Zod validation
│   ├── validation.ts              # Zod schemas for all config files
│   └── trust-policy.ts            # Zod schema + loader for trust policy from channels.yaml
├── logging/
│   ├── logger.ts                  # AppLogger: structured logging with Pino + SQLite dual output
│   └── credential-scrubber.ts     # scrubSecrets() — scrubs secret values from logs and agent output
├── secrets/
│   └── secret-string.ts           # SecretString class: toString() returns [REDACTED]
├── domain/
│   ├── types.ts                   # Core types: TriggerConfig, TeamConfig, TriggerState, etc.
│   ├── interfaces.ts              # Store interfaces: ITriggerConfigStore, ITaskQueueStore, etc.
│   ├── org-tree.ts                # In-memory org tree with SQLite persistence
│   ├── errors.ts                  # ConfigError, domain error types, errorMessage() utility
│   ├── credential-utils.ts       # extractStringCredentials() — centralized credential extraction
│   └── safe-json.ts              # safeJsonParse<T>() — JSON.parse with error logging
├── recovery/
│   └── startup-recovery.ts        # Crash recovery: re-queue pending tasks, clean up orphans
├── api/
│   └── routes.ts                  # Dashboard read-only HTTP endpoints
└── public/                        # Dashboard static HTML/CSS/JS assets
```

Guards are implemented as inline wrappers inside each tool's `execute()` function -- both built-in tools (read, write, edit, glob, grep, bash) and organization tools (spawn_team, delegate_task, etc.). Shared guard functions in `guards.ts` (e.g., `assertCallerIsParent`, `assertBrowserEnabled`) enforce hierarchy and capability invariants. This replaces the previous SDK hook system with direct enforcement at the tool level.

---

## Design Decisions Summary

| Decision | Choice | Rationale |
|---|---|---|
| Container strategy | Single container | AI SDK provides per-session isolation (cwd, tool guards). No Docker-per-team overhead. |
| Hierarchy mechanism | Inline AI SDK organization tools | Inline `tool()` definitions as control plane manage hierarchy, routing, audit. No HTTP transport. Unlimited depth. |
| Team config format | config.yaml per team | Declarative manifest: scope, tools, MCP servers, provider profile. |
| Tool restrictions | Deny-by-default via `activeTools` | Teams get explicit tool allowlists. Unlisted tools are excluded from `activeTools`. |
| Invariant enforcement | Inline tool guards + tool handler validation + audit | Defense in depth. Guards are inside each tool's `execute()`. No single layer trusted alone. |
| Behavior definition | Markdown rules with cascade | `system` prompt assembled from rule cascade + skills + memory. |
| Agent hierarchy | Uniform recursive design | Every node is the same: a `streamText()` session with inline organization tools. Main differs only in channel adapters. |
| Isolation model | Cooperative within trust boundary | Tool guards enforce cwd boundaries, governance, credential protection. Not OS-level. Explicit trust model. |
| Secret management | api_key in providers.yaml | Providers declare `api_key` directly in `/data/config/providers.yaml`. No secret refs, no separate env files. |
| Provider governance | Central approved profiles | Teams select from `/data/config/providers.yaml`. Multi-provider support via AI SDK registry (Anthropic, OpenAI, etc.). |
| Workflow durability | SQLite for all durable state | Task queues, org tree, dedup state, memory — all in SQLite. AI SDK sessions are disposable. |
| Scheduling | Trigger Engine (not bare cron) | Formal system with schedule/message/keyword types, dedup, rate limiting, circuit breaker. SQLite-backed via `trigger_configs` table. |
| Session engine | Vercel AI SDK 6 (`ai@^6`) | Multi-provider support, explicit tool control via `tool()`, `@ai-sdk/mcp` for external MCP servers only, subagents via `generateText()`. |
| Skill discovery | Vercel skills ecosystem integration (ADR-26) | Search skills.sh → download SKILL.md → tailor to OpenHive format → test. See [[Skill-Repository]]. |
| Conversation threading | Topic-based parallel sessions (ADR-27) | Server-side classification, per-topic `streamText()`, WebSocket multiplexing. See [[Conversation-Threading]]. |
| Inbound trust model | TrustGate with per-sender policy (ADR-30) | All inbound messages gated by sender trust level before classification. Policy in channels.yaml, state in SQLite. Append-only audit log. |
| Admin dashboard | Read-only operational views (ADR-31) | Static + API dashboard for admins. Queries SQLite directly. No write path, no authentication bypass. |
| Autonomous learning | Scope-based discovery with session corroboration (ADR-33, ADR-35) | Learning topics derived from scope_keywords. Trigger-only control (nightly, active with readiness gates per ADR-35). Cross-domain corroboration replaces static trust tiers. See [[Self-Evolution]]. |
| Team data storage | SQLite team_vault with write-access separation | Single credential store, preserves read-only secret invariant, enables generic team state |
