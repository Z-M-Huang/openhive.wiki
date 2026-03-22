# Team Configuration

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
