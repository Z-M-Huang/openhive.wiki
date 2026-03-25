# OpenHive v3 Architecture

OpenHive v3 is a rules-first agentic system. Behavior lives in markdown rules; infrastructure is minimal TypeScript built on the Claude Agent SDK. A custom Organization MCP Server acts as the control plane, managing a uniform recursive hierarchy of agent teams running as `query()` sessions inside a single Docker container.

**Core principle:** If behavior can be expressed as a rule, it is a rule -- not code.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Uniform Recursive Design](#uniform-recursive-design)
- [[Organization-MCP]] -- Control plane: org tree, tools, scope admission, task queue, escalation scenarios
- [[Team-Configuration]] -- config.yaml, secrets, provider profiles, rule cascade, skills/subagents, memory
- [[SDK-Integration]] -- Session spawning, SDK options, on-demand team spawning
- [[Isolation-Model]] -- Cooperative isolation, mechanisms, defense in depth
- [[Triggers]] -- Trigger engine: types, config, execution flow, TypeScript interfaces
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
            channels["Channel Adapters<br/>Discord / CLI / Slack"]
            orgmcp["Organization MCP Server<br/>(Control Plane)"]
            hooks["SDK Hook Functions"]
            triggers["Trigger Engine"]
            sqlite["SQLite State Store"]
        end

        subgraph sessions["Agent Sessions (query() calls)"]
            main["Main Agent Session<br/>cwd: .run/teams/main/workspace<br/>MCP: org, channels, sqlite, fs, doc"]

            eng["Engineering Session<br/>cwd: .run/teams/engineering/workspace<br/>MCP: org, fs-scoped, doc"]

            ops["Operations Session<br/>cwd: .run/teams/operations/workspace<br/>MCP: org, loggly, fs-scoped, doc"]

            fe["Frontend Session<br/>cwd: .run/teams/frontend/workspace<br/>MCP: org, fs-scoped, doc"]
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
├── openhive.db                          # SQLite state store (task queues, org tree, dedup)
├── triggers.yaml                        # Trigger Engine configuration
├── shared/                              # Cross-team shared data (opt-in)
├── backups/                             # Automated backup snapshots
└── teams/
    ├── engineering/
    │   ├── config.yaml                  # Team manifest
    │   ├── workspace/                   # Team cwd (SDK-scoped)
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
    │   ├── workspace/
    │   ├── memory/
    │   ├── org-rules/
    │   ├── team-rules/
    │   ├── skills/
    │   └── subagents/
    └── frontend/
        ├── config.yaml
        ├── workspace/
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
| `.run/openhive.db` | Runtime | SQLite: task queues, org tree, trigger dedup |
| `.run/triggers.yaml` | Admin / Runtime | Trigger Engine configuration |
| `.run/teams/{name}/` | Individual team | All team-specific config, rules, skills, memory |
| `.run/teams/{name}/workspace/` | Team (cwd) | Working directory scoped by SDK; hooks enforce boundaries |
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
| Channel adapters (Discord, CLI, Slack) | ~500 | Receive messages from humans, relay to main agent |
| Organization MCP Server | ~500 | Org tree, messaging, escalation, scope admission, priority queue |
| Scope validator | ~100 | Validate scope keywords; provider-resolver reads `api_key` directly (no secret refs) |
| Trigger Engine | ~250 | Schedule/message/keyword/webhook handlers + dedup + rate limiting |
| SDK hook functions | ~200 | Workspace boundary enforcement, audit logging, credential scrubbing |
| Entry point (`entrypoint.ts` + `index.ts` + `bootstrap-helpers.ts`) | ~200 | Process setup, wire MCP servers, triggers, health checks, start main agent |
| `api/message-endpoint.ts` | ~100 | POST /api/message — inbound HTTP message handler |
| `sessions/skill-loader.ts` | ~100 | Load skills/*.md and subagents/*.md for a team session |
| State persistence (SQLite) | ~150 | Org tree, task queues, trigger dedup, backup routines |
| Shared utilities (types, errors, logging) | ~300 | Error handling, structured logging, TypeScript interfaces |

### Key source files

```
src/
├── entrypoint.ts                  # Process entry: uncaught-exception handler, then imports index.ts
├── index.ts                       # App bootstrap: wires MCP, triggers, health, starts main agent
├── bootstrap-helpers.ts           # Extracted bootstrap utilities
├── health.ts                      # GET /health endpoint
├── api/
│   └── message-endpoint.ts        # POST /api/message handler
├── sessions/
│   ├── team-registry.ts           # Team lifecycle: spawn, shutdown, query, config cache
│   ├── message-handler.ts         # WS/API message → SDK query() → response (with credential scrubbing)
│   ├── query-options.ts           # Builds SDK query() options (rules, skills, memory, hooks, MCP)
│   ├── skill-loader.ts            # Loads skills/*.md and subagents/*.md for a team session
│   └── can-use-tool.ts            # Deny-by-default tool allowlist from config.yaml
├── org-mcp/
│   ├── registry.ts                # Tool registry: schema extraction, tool definitions
│   ├── http-server.ts             # Stateless HTTP org-MCP server (Fastify)
│   └── tools/                     # spawn-team, delegate-task, query-team, shutdown-team, etc.
├── logging/
│   └── credential-scrubber.ts     # Scrubs secret values from logs and agent output
├── providers/
│   └── provider-resolver.ts       # Resolves provider from providers.yaml; reads api_key directly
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
| Hierarchy mechanism | Organization MCP Server | Custom MCP as control plane manages hierarchy, admission, audit. Unlimited depth. |
| Team config format | config.yaml per team | Declarative manifest: scope, tools, MCP servers, provider profile. |
| Tool restrictions | Deny-by-default allowlists | Teams get explicit tool allowlists. Unlisted tools are blocked. |
| Invariant enforcement | SDK hooks + tool handler validation + audit | Defense in depth. No single layer trusted alone. |
| Behavior definition | Markdown rules with cascade | systemPrompt + CLAUDE.md + Document MCP for on-demand loading. |
| Agent hierarchy | Uniform recursive design | Every node is the same: a `query()` session with Org MCP tools. Main differs only in channel MCP. |
| Isolation model | Cooperative within trust boundary | SDK cwd/env/hooks provide cooperative isolation. Not OS-level. Explicit trust model. |
| Secret management | api_key in providers.yaml | Providers declare `api_key` directly in `/data/config/providers.yaml`. No secret refs, no separate env files, no resolveSecrets step. |
| Provider governance | Central approved profiles | Teams select from `/data/config/providers.yaml`. Cannot specify raw URLs or keys. |
| Workflow durability | SQLite for state, filesystem for memory | Task queues, org tree, dedup state in SQLite. Memory on disk. SDK sessions are disposable. |
| Scheduling | Trigger Engine (not bare cron) | Formal system with schedule/message/keyword/webhook types, dedup, rate limiting. |
| Code budget | ~2,000-3,000 lines TypeScript (soft target) | Initial estimate. Will grow as features are added. Everything else is rules, config, and off-the-shelf MCP. |
| SDK abstraction | Committed to Claude Agent SDK | No abstraction layer for v3. Abstract later if provider switching is needed. |
