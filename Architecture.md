# OpenHive v3 Architecture

OpenHive v3 is a rules-first agentic system. Behavior lives in markdown rules; infrastructure is minimal TypeScript built on the Claude Agent SDK. A custom Organization MCP Server acts as the control plane, managing a uniform recursive hierarchy of agent teams running as `query()` sessions inside a single Docker container.

**Core principle:** If behavior can be expressed as a rule, it is a rule -- not code.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Uniform Recursive Design](#uniform-recursive-design)
- [[Organization-MCP]] -- Control plane: org tree, tools, routing metadata (list_teams), task queue, escalation scenarios
- [[Team-Configuration]] -- config.yaml, secrets, provider profiles, rule cascade, skills/subagents, memory
- [[SDK-Integration]] -- Session spawning, SDK options, on-demand team spawning
- [[Isolation-Model]] -- Cooperative isolation, mechanisms, defense in depth
- [[Channel-Adapters]] -- WebSocket protocol, Discord, CLI adapters, notification routing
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
            channels["Channel Adapters<br/>WebSocket / Discord / CLI"]
            orgmcp["Organization MCP Server<br/>(Control Plane)"]
            hooks["SDK Hook Functions"]
            triggers["Trigger Engine"]
            sqlite["SQLite State Store"]
        end

        subgraph sessions["Agent Sessions (query() calls)"]
            main["Main Agent Session<br/>cwd: .run/teams/main<br/>MCP: org, channels, sqlite, fs, doc"]

            eng["Engineering Session<br/>cwd: .run/teams/engineering<br/>MCP: org, fs-scoped, doc"]

            ops["Operations Session<br/>cwd: .run/teams/operations<br/>MCP: org, loggly, fs-scoped, doc"]

            fe["Frontend Session<br/>cwd: .run/teams/frontend<br/>MCP: org, fs-scoped, doc"]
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
    schedules["Schedules / Keywords"] --> triggers
```

Key points:

- **Single container** -- all teams run as SDK `query()` sessions in one process. No Docker-per-team.
- **Organization MCP Server** -- the control plane. Manages hierarchy, messaging, escalation, task queues, routing metadata (list_teams).
- **Channel adapters** -- the only component unique to the main agent. Everything else is uniform.
- **Trigger Engine** -- fires tasks into teams via the Org MCP on schedule, message, or keyword events.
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

## Data Layout

The data model uses three tiers with distinct mutability and ownership profiles.

### Tier 1 — System rules (baked into Docker image, immutable at runtime)

```
/app/system-rules/                       # Read-only inside container
├── ethics.md
├── sdk-capabilities.md
└── escalation-policy.md
```

These rules are bundled at image build time. They cannot be changed without rebuilding the image.

### Tier 2 — Admin config (mounted volumes, read-only or seeded)

```
/data/config/                            # Docker volume: ./data/config:/data/config:ro
│   providers.yaml                       # Centrally approved AI provider profiles
│   channels.yaml                        # Channel adapter configuration

/data/rules/                             # Docker volume: ./data/rules:/data/rules
│   *.md                                 # Admin org-level rules (seeded, editable by admin)
```

`/data/config` is mounted read-only; the container cannot modify it. `/data/rules` is writable by admin but not by agents.

### Tier 3 — Runtime workspace (named Docker volume, writable)

```
.run/                                    # Docker volume: openhive-run:/app/.run
├── openhive.db                          # SQLite state store (task queues, org tree, dedup, trigger configs)
├── shared/                              # Cross-team shared data (opt-in)
├── backups/                             # Automated backup snapshots
└── teams/
    ├── engineering/
    │   ├── config.yaml                  # Team manifest
    │   ├── memory/                      # Persistent team memory
    │   │   ├── MEMORY.md
    │   │   ├── decisions.md
    │   │   └── lessons.md
    │   ├── org-rules/                   # Cascades to engineering's children
    │   │   └── code-standards.md
    │   ├── team-rules/                  # Engineering only (no cascade)
    │   │   └── review-process.md
    │   ├── skills/                      # HOW: reusable procedures
    │   │   ├── deploy.md
    │   │   ├── code-review.md
    │   │   └── incident-response.md
    │   └── subagents/                   # WHO: agent definitions
    │       ├── devops.md
    │       └── reviewer.md
    ├── operations/
    │   ├── config.yaml
    │   ├── memory/
    │   ├── org-rules/
    │   ├── team-rules/
    │   ├── skills/
    │   └── subagents/
    └── frontend/
        ├── config.yaml
        ├── memory/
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
| `.run/openhive.db` | Runtime | SQLite: task queues, org tree, routing keywords, trigger dedup, trigger configs, channel interactions |
| `.run/teams/{name}/` | Team (cwd) | Team directory and working directory; contains config, rules, skills, memory; hooks enforce boundaries |
| `.run/teams/{name}/org-rules/` | Team + descendants | Rules that cascade to this team's sub-teams |
| `.run/teams/{name}/team-rules/` | Team only | Rules for this team; do not cascade |
| `.run/teams/{name}/subagents/` | Team | Agent identity definitions (WHO) |
| `.run/teams/{name}/skills/` | Team | Reusable procedure definitions (HOW) |
| `.run/teams/{name}/memory/` | Team | Persistent memory files; parent has read-only access |
| `.run/shared/` | Any team (opt-in) | Explicitly shared cross-team data |
| `.run/backups/` | Runtime | Automated backup snapshots |

---

## Code Inventory

Initial codebase is estimated at ~2,000-3,000 lines of TypeScript. This is a **soft target**, not a hard constraint — the codebase will grow as features are added. Everything else is rules (markdown), skills (markdown), config (YAML), and off-the-shelf MCP servers.

| Component | ~Lines | Purpose |
|---|---|---|
| Channel adapters (WebSocket, Discord, CLI) | ~500 | Receive messages, progressive response protocol, notification routing |
| Organization MCP Server (registry + 14 tools) | ~700 | Org tree, messaging, escalation, routing metadata (list_teams), priority queue, trigger management (create/enable/disable/list/test_trigger), credential retrieval |
| Trigger Engine | ~250 | Schedule/message/keyword handlers + dedup + rate limiting + circuit breaker |
| SDK hook functions | ~200 | Workspace boundary enforcement, audit logging, credential scrubbing (provider + team) |
| Entry point (`entrypoint.ts` + `index.ts` + `bootstrap-helpers.ts`) | ~300 | Process setup, wire MCP servers, triggers, health checks, start main agent |
| `sessions/task-consumer.ts` + `message-handler.ts` | ~250 | Poll task queue, spawn sessions, route notifications, credential redaction |
| `sessions/query-options.ts` + `skill-loader.ts` | ~200 | Build SDK query() options (rules, skills, memory, hooks, MCP), load skills/*.md and subagents/*.md |
| State persistence (SQLite + Drizzle ORM) | ~300 | 9 tables: org_tree, scope_keywords, task_queue, trigger_dedup, team_status, log_entries, escalation_correlations, trigger_configs, channel_interactions |
| Credential scrubbing + secrets | ~150 | `scrubSecrets()` utility, `SecretString` class, inline scrubbing in hooks/handlers |
| Shared utilities (types, errors, logging, config) | ~300 | Error handling, structured logging, TypeScript interfaces, YAML config validation |

### Key source files

```
src/
├── entrypoint.ts                  # Process entry: uncaught-exception handler, then imports index.ts
├── index.ts                       # App bootstrap: wires MCP, triggers, health, starts main agent
├── bootstrap-helpers.ts           # Extracted bootstrap utilities (storage, trigger engine, channels)
├── health.ts                      # GET /health endpoint
├── channels/
│   ├── router.ts                  # Routes messages/responses, tracks channelId → adapter ownership
│   ├── ws-adapter.ts              # WebSocket adapter: progressive protocol (ack/progress/response)
│   ├── discord-adapter.ts         # Discord.js adapter: message chunking, notification channels
│   └── cli-adapter.ts             # stdin/stdout adapter for local development
├── sessions/
│   ├── task-consumer.ts           # Polls task queue, spawns sessions, routes notifications
│   ├── message-handler.ts         # Channel message → SDK query() → response (with credential scrubbing)
│   ├── query-options.ts           # Builds SDK query() options (rules, skills, memory, hooks, MCP)
│   ├── skill-loader.ts            # Loads skills/*.md and subagents/*.md for a team session
│   ├── team-registry.ts           # Tracks active team sessions
│   ├── spawner.ts                 # SDK query() session spawning
│   └── can-use-tool.ts            # Deny-by-default tool allowlist from config.yaml
├── org-mcp/
│   ├── registry.ts                # Tool registry: 14 tools, schema extraction, tool definitions
│   ├── http-server.ts             # Stateless HTTP org-MCP server (Fastify)
│   └── tools/                     # spawn-team, delegate-task, query-team, shutdown-team,
│       │                          # create-trigger, enable-trigger, disable-trigger,
│       │                          # list-triggers, test-trigger, get-credential, etc.
├── triggers/
│   ├── engine.ts                  # TriggerEngine: per-team handler registry, circuit breaker
│   ├── dedup.ts                   # SQLite-backed event deduplication
│   ├── rate-limiter.ts            # Per-source rate limiting
│   └── handlers/                  # schedule.ts, keyword.ts, message.ts
├── storage/
│   ├── database.ts                # better-sqlite3 + Drizzle ORM setup
│   ├── schema.ts                  # 9 SQLite table definitions
│   └── stores/                    # OrgStore, TaskQueueStore, TriggerStore, TriggerConfigStore,
│                                  # LogStore, EscalationStore, MemoryStore, InteractionStore
├── config/
│   ├── loader.ts                  # YAML loaders with Zod validation
│   └── validation.ts              # Zod schemas for all config files
├── logging/
│   ├── logger.ts                  # AppLogger: structured logging with Pino + SQLite dual output
│   └── credential-scrubber.ts     # scrubSecrets() — scrubs secret values from logs and agent output
├── secrets/
│   └── secret-string.ts           # SecretString class: toString() returns [REDACTED]
├── domain/
│   ├── types.ts                   # Core types: TriggerConfig, TeamConfig, TriggerState, etc.
│   ├── interfaces.ts              # Store interfaces: ITriggerConfigStore, ITaskQueueStore, etc.
│   ├── org-tree.ts                # In-memory org tree with SQLite persistence
│   └── errors.ts                  # ConfigError and domain error types
├── recovery/
│   └── startup-recovery.ts        # Crash recovery: re-queue pending tasks, clean up orphans
└── hooks/
    ├── workspace-boundary.ts      # PreToolUse: block file access outside team's dirs
    ├── audit-logger.ts            # PreToolUse/PostToolUse: log tool usage + timing
    └── index.ts                   # Exports all hooks by name
```

Hooks are TypeScript code in the codebase, referenced by name in config. They cascade like rules: global hooks apply to all teams, parent hooks cascade to children.

---

## Design Decisions Summary

| Decision | Choice | Rationale |
|---|---|---|
| Container strategy | Single container | SDK provides per-session isolation (cwd, env, hooks, scoped MCP). No Docker-per-team overhead. |
| Hierarchy mechanism | Organization MCP Server | Custom MCP as control plane manages hierarchy, routing, audit. Unlimited depth. |
| Team config format | config.yaml per team | Declarative manifest: scope, tools, MCP servers, provider profile. |
| Tool restrictions | Deny-by-default allowlists | Teams get explicit tool allowlists. Unlisted tools are blocked. |
| Invariant enforcement | SDK hooks + tool handler validation + audit | Defense in depth. No single layer trusted alone. |
| Behavior definition | Markdown rules with cascade | systemPrompt + CLAUDE.md + Document MCP for on-demand loading. |
| Agent hierarchy | Uniform recursive design | Every node is the same: a `query()` session with Org MCP tools. Main differs only in channel MCP. |
| Isolation model | Cooperative within trust boundary | SDK cwd/env/hooks provide cooperative isolation. Not OS-level. Explicit trust model. |
| Secret management | api_key in providers.yaml | Providers declare `api_key` directly in `/data/config/providers.yaml`. No secret refs, no separate env files, no resolveSecrets step. |
| Provider governance | Central approved profiles | Teams select from `/data/config/providers.yaml`. Cannot specify raw URLs or keys. |
| Workflow durability | SQLite for state, filesystem for memory | Task queues, org tree, dedup state in SQLite. Memory on disk. SDK sessions are disposable. |
| Scheduling | Trigger Engine (not bare cron) | Formal system with schedule/message/keyword types, dedup, rate limiting, circuit breaker. SQLite-backed via `trigger_configs` table. |
| Code budget | ~2,000-3,000 lines TypeScript (soft target) | Initial estimate. Will grow as features are added. Everything else is rules, config, and off-the-shelf MCP. |
| SDK abstraction | Committed to Claude Agent SDK | No abstraction layer for v3. Abstract later if provider switching is needed. |
