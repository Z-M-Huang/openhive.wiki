# Team Configuration

Teams are created at runtime via the `spawn_team` Org MCP tool — they are not pre-configured on disk. When a team is spawned, its directory structure is scaffolded under `.run/teams/{name}/` and its `config.yaml` is written there.

```yaml
# .run/teams/operations/config.yaml  (written by spawn_team at runtime)
name: operations
parent: main
description: "Monitors logs and system health"

# Scope keywords are stored in the SQLite scope_keywords table.
# spawn_team writes initial scope_accepts; update_team can add/remove keywords later.

allowed_tools:                     # deny-by-default allowlist
  - Read
  - Glob
  - Grep
  - Bash
  - mcp__loggly-mcp__*             # all tools from loggly MCP server

mcp_servers:
  - loggly-mcp

provider_profile: default-sonnet   # selects from providers.yaml

maxTurns: 50                       # optional, defaults to 50
```

**Key constraints:**

- `allowed_tools` defines what the team can use. Enforcement is via the AI SDK's `activeTools` array — only tools matching this list are included. Unlisted tools are invisible to the model. Glob patterns (e.g., `mcp__loggly-mcp__*`) are supported.
- `provider_profile` selects from centrally approved profiles. Teams cannot specify raw API URLs or keys.
- Scope keywords are stored in the SQLite `scope_keywords` table and serve as routing hints for `list_teams`. Parent agents call `list_teams` to see each child's keywords, description, and status, then make routing decisions based on the full context.

---

## Runtime Directory Structure

Each team's full directory is scaffolded under `.run/teams/{name}/` when spawned:

```
.run/teams/operations/              # Team cwd — where the team does its work
├── config.yaml        # Team manifest (written by spawn_team; write-protected by governance hook)
├── memory/            # Persistent memory (survives session restarts)
├── org-rules/         # Rules that cascade to all child teams
├── team-rules/        # Rules that apply only to this team (like CLAUDE.md)
├── skills/            # HOW to do things — step-by-step procedure files
└── subagents/         # WHO does things — personality and skill references
```

The team directory itself is the agent's `cwd`. `additionalDirectories` is empty (`[]`) — the team operates entirely within its own directory tree. The exact workspace path (e.g., `/app/.run/teams/operations/`) is injected into the system prompt so agents know their absolute working directory.

---

## Provider Profiles

AI provider configuration is centrally managed. Teams select from approved profiles — they cannot specify raw API URLs or keys.

```yaml
# /data/config/providers.yaml (admin-managed)
profiles:
  default-sonnet:
    type: api
    api_url: "https://api.anthropic.com"
    api_key: "sk-ant-..."              # inline value; use a secrets manager or env substitution
    model: "claude-sonnet-4-6-20250514"

  default-haiku:
    type: api
    api_url: "https://api.anthropic.com"
    api_key: "sk-ant-..."
    model: "claude-haiku-4-5-20251001"

  oauth:
    type: oauth
    oauth_token_env: "CLAUDE_CODE_OAUTH_TOKEN"
```

The session engine resolves the selected profile at spawn time via the AI SDK provider registry. Each profile's `provider` field determines which SDK provider is used (`@ai-sdk/anthropic` or `@ai-sdk/openai`). For OpenAI-compatible proxies, the `openai` provider uses `.chat()` to target the Chat Completions API.

---

## Rule Cascade

Rules are markdown files organized in a cascade that flows from global to team-specific. The Org MCP Server concatenates them into the `systemPrompt` at spawn time.

### Loading Order

```
{systemRulesDir}/*.md                       System rules (baked into image, immutable)
    |
    v
/data/rules/*.md                            Admin org rules (shared, volume-mounted)
    |
    v
.run/teams/{ancestor}/org-rules/*.md        Ancestor org-rules (root → parent)
    |
    v
.run/teams/{team}/org-rules/*.md            Team org-rules (cascades to this team's children)
    |
    v
.run/teams/{team}/team-rules/*.md           Team-only rules (no cascade)
```

### Rule Directories

Each team has exactly two rule directories:

| Directory | Scope | Cascades? |
|---|---|---|
| `org-rules/` | This team and all descendants | Yes — inherited by all sub-teams at any depth |
| `team-rules/` | This team only | No |

`team-rules/` functions like a `CLAUDE.md` for the team — it defines the team's specific identity, persona, and behavioral constraints that should not propagate to children.

### Loading Strategies

| Source | What It Provides | When Loaded |
|---|---|---|
| `systemPrompt` (concatenated cascade) | Core rules from the full cascade | Session start |
| Team directory CLAUDE.md | CLAUDE.md from the team's directory (if present) | Session start |
| Document MCP server | Detailed reference rules, historical memory | On demand (RAG) |
| Direct file reads | Team-specific overrides or one-off rules | As needed during execution |

---

## Skills and Subagents

Agent identity and capabilities are deliberately separated:

- **Subagents** (`subagents/*.md`) define **WHO** — personality, perspective, skill references
- **Skills** (`skills/*.md`) define **HOW** — step-by-step procedures for specific tasks

```
.run/teams/engineering/
├── subagents/                      # WHO does things
│   ├── devops.md                   # uses: [deploy, incident-response]
│   └── reviewer.md                 # uses: [code-review]
├── skills/                         # HOW to do things
│   ├── deploy.md
│   ├── code-review.md
│   └── incident-response.md
```

**Design rationale:**

- Change HOW something is done — edit a single skill file
- Add a new agent — create a subagent.md and reference existing skills
- Same skill reusable across multiple agents
- Skills evolve independently with governance controls
- The orchestrator (team session) can also invoke skills directly, not only through subagents

Subagent definitions are converted into AI SDK `tool()` definitions by `subagent-factory.ts`. Each invocation runs a `generateText()` call with isolated context — the parent sees only the final result.

---

## Team Initialization

When a team is spawned via `spawn_team`, it goes through an automatic bootstrap process:

1. **Scaffolding** — directories are created, config.yaml is written
2. **Credentials** — if provided, stored in `config.yaml` under the `credentials` section
3. **Init context** — if provided, written to `memory/init-context.md` (user's full instructions)
4. **Bootstrap task** — auto-queued at critical priority
5. **Self-bootstrap** — the team reads its init context and credentials, then creates its own skills, memory, and subagent definitions

The bootstrap task includes instructions for the team to:
- Read `memory/init-context.md` and use `get_credential` tool for secrets
- Create skill files in `skills/` for its core tasks
- Write `memory/context.md` with its identity and configuration
- Create `memory/.bootstrapped` as an idempotency marker

If bootstrap fails, crash recovery resets it to pending for retry.

### Credentials

Credentials are stored in `config.yaml` under the `credentials` section. They are **not** injected into the agent's prompt — instead, teams access credentials at runtime via the `get_credential` MCP tool. This ensures secrets never appear in system prompts or logs. Teams cannot modify their own credentials — `config.yaml` is write-protected by the governance guard (`assertGovernanceAllowed()` blocks writes to `own-config`).

```yaml
# .run/teams/operations/config.yaml
name: operations
description: Monitors Loggly
credentials:
  loggly_subdomain: Z-M-Huang
  loggly_token: <token>
# Scope keywords (loggly, logs) are in SQLite — routing hints for list_teams
mcp_servers:
  - org
allowed_tools: ['*']
provider_profile: default
maxTurns: 100
```

Credential values are automatically:
- Retrieved on demand via `get_credential(key)` — never injected into the system prompt
- Redacted from logs and agent output by the credential scrubber
- Protected from agent modification (config.yaml is write-protected by governance hook)

---

## Browser Configuration

Teams can be granted browser automation capabilities by adding a `browser:` section to their config.yaml. Browser tools are proxied through the org-MCP BrowserRelay, which manages a shared @playwright/mcp child process.

```yaml
# .run/teams/web-scraper/config.yaml
name: web-scraper
description: Web scraping and browser automation
browser:
  allowed_domains:         # optional — if omitted, all URLs allowed
    - "*.example.com"
    - "example.com"
  timeout_ms: 30000        # optional, default 30000
mcp_servers:
  - org
allowed_tools: ['*']
provider_profile: default
maxTurns: 100
```

### Gating

Browser tools are gated at two levels:

1. **Gate 1 (MCP registration):** Browser tools only appear in org-MCP when the BrowserRelay is available (i.e., @playwright/mcp is installed). Each tool call additionally checks that the calling team has a `browser:` config — teams without it receive `"browser tools not enabled for this team"`.

2. **Gate 2 (allowed_tools):** The AI SDK's `activeTools` array enforces the team's `allowed_tools` list. Even if a team has `browser:` config, browser tools are excluded from the session unless `allowed_tools` includes them (or uses `*`).

### Domain Allowlist

When `allowed_domains` is specified, `browser_navigate` validates the target URL's hostname against the list before forwarding to the relay:

- Exact match: `example.com` matches `example.com`
- Glob match: `*.example.com` matches `sub.example.com` (but not `example.com` itself)
- Private/reserved IPs are always blocked (SSRF protection) regardless of allowlist
- If `allowed_domains` is omitted or empty, all public URLs are allowed

### BrowserRelay Architecture

```
org-MCP (localhost:3001)
  ┌──────────────────────────────┐
  │ browser_navigate handler     │
  │  1. Gate 1: browser: config? │
  │  2. Domain allowlist check   │
  │  3. relay.callTool(...)      │
  └──────────┬───────────────────┘
             │
  ┌──────────▼───────────────────┐
  │ BrowserRelay                 │
  │  - @playwright/mcp via stdio │
  │  - Lazy connect on first use │
  │  - Idle TTL auto-cleanup     │
  │  - Reconnect on demand       │
  └──────────────────────────────┘
```

The relay is initialized at startup as a background task (non-blocking). It spawns the @playwright/mcp CLI as a child process with `--headless --no-sandbox` and communicates via the MCP stdio transport. After 5 minutes of inactivity, the browser process is automatically closed. The next tool call triggers a reconnect.

---

## Memory System

Each team has persistent memory stored on disk. Memory survives session restarts because it is filesystem-based, not tied to AI SDK sessions.

### Storage Layout

```
.run/teams/{name}/memory/
├── MEMORY.md           # Auto-injected into prompt (the only auto-injected file)
├── init-context.md     # Setup instructions (written by spawn_team, read during bootstrap)
├── .bootstrapped       # Idempotency marker (written by team after bootstrap)
└── ...                 # Any other files the team creates (read on demand)
```

### How Memory Works

Memory files are **automatically injected** into the system prompt at every session start. The injection follows a priority system:

| File | Injection | When |
|---|---|---|
| `MEMORY.md` | **Auto-injected** into system prompt | Every interaction |
| `init-context.md` | Read tool (on demand) | During bootstrap |
| Other `.md` files | Read tool (on demand) | As needed |

**Only `MEMORY.md` is auto-injected.** No fallbacks. The team writes and maintains this single file as its persistent memory — like a CLAUDE.md for the team. It should contain identity, current state, key decisions, and references.

**Key constraints:**

- Memory is assembled into the system prompt by `prompt-builder.ts` alongside rules, skills, and recent conversation history
- Recent channel interactions (last 10 messages) are also injected into the prompt — this is channel-scoped and descendant-aware (each team sees its own and its descendants' interactions)
- Teams manage their own memory size — no hard cap, but a warning is logged if memory exceeds 12000 chars
- Credential values are scrubbed from logs by the credential redaction system
- The `memory/.bootstrapped` marker prevents re-initialization on recovery
- Corrupt memory files are silently skipped (fail-open, not fail-closed)
