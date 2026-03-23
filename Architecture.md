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

Initial codebase is estimated at ~2,000-3,000 lines of TypeScript. This is a **soft target**, not a hard constraint — the codebase will grow as features are added. Everything else is rules (markdown), skills (markdown), config (YAML), and off-the-shelf MCP servers.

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
| Code budget | ~2,000-3,000 lines TypeScript (soft target) | Initial estimate. Will grow as features are added. Everything else is rules, config, and off-the-shelf MCP. |
| SDK abstraction | Committed to Claude Agent SDK | No abstraction layer for v3. Abstract later if provider switching is needed. |
