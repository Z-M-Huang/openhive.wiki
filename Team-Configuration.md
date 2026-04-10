# Team Configuration

Teams are created at runtime via the `spawn_team` tool — they are not pre-configured on disk. When a team is spawned, its directory structure is scaffolded under `.run/teams/{name}/` and its `config.yaml` is written there.

```yaml
# .run/teams/operations/config.yaml  (written by spawn_team at runtime)
name: operations
parent: main
description: "Monitors logs and system health"

# Scope keywords are stored in the SQLite scope_keywords table.
# They serve as routing hints for list_teams AND learning domain signal for autonomous learning.
# spawn_team writes initial scope_accepts; update_team can add/remove keywords later.

allowed_tools:                     # deny-by-default allowlist
  - read
  - glob
  - grep
  - bash
  - mcp__loggly-mcp__*             # all tools from loggly MCP server
  - operations.*                   # this team's namespaced plugin tools (still require active skill)

mcp_servers:
  - loggly-mcp

provider_profile: default-sonnet   # selects from providers.yaml

maxTurns: 50                       # optional, defaults to 50
```

**Key constraints:**

- `allowed_tools` defines what the team can use. Enforcement is via the AI SDK's `activeTools` array — only tools matching this list are included. Unlisted tools are invisible to the model. Matching is case-sensitive against the real tool key: built-ins use lowercase (`read`, `bash`), MCP tools use their `mcp__server__tool` names, and plugin tools use namespaced keys such as `operations.deploy_service` or `operations.*`. Bare plugin names like `deploy_service` do not match. Glob patterns (e.g., `mcp__loggly-mcp__*`) are supported.
- Plugin tool exposure is the intersection of `allowed_tools` and the active skill's `## Required Tools`. A namespaced allowlist entry alone does not load a plugin unless a skill activates it.
- `provider_profile` selects from centrally approved profiles. Teams cannot specify raw API URLs or keys.
- Scope keywords are stored in the SQLite `scope_keywords` table and serve dual purpose: **routing hints** for `list_teams` AND **learning domain signal** for autonomous learning. Parent agents call `list_teams` to see each child's keywords, description, and status, then make routing decisions based on the full context. The learning system derives its search topics from these same keywords.

---

## Runtime Directory Structure

Each team's full directory is scaffolded under `.run/teams/{name}/` when spawned:

```
.run/teams/operations/              # Team cwd — where the team does its work
├── config.yaml        # Team manifest (written by spawn_team; write-protected by governance hook)
├── org-rules/         # Rules that cascade to all child teams
├── team-rules/        # Rules that apply only to this team (like CLAUDE.md)
│   └── team-context.md  # Permanent team context from spawn (who you are, what you do)
├── skills/            # HOW to do things — step-by-step procedure files
├── plugins/           # Team-local plugin tools — TypeScript tool() definitions
│   └── {tool_name}.ts # Namespaced as {team_name}.{tool_name}
└── subagents/         # WHO does things — personality and skill references
```

The team directory itself is the agent's `cwd`. `additionalDirectories` is empty (`[]`) — the team operates entirely within its own directory tree. The exact workspace path (e.g., `/app/.run/teams/operations/`) is injected into the system prompt so agents know their absolute working directory.

## Plugin Tool State

Plugin tool source and plugin tool lifecycle state are stored separately so deprecation and verification survive restarts:

| Artifact | Location | Purpose |
|---|---|---|
| Source code | `.run/teams/{name}/plugins/{tool_name}.ts` | TypeScript `tool()` implementation imported at runtime |
| Metadata | `.run/openhive.db` `plugin_tools` table | Persistent lifecycle state (`active`, `deprecated`, `failed_verification`), verification summary, timestamps, source path/hash |

The session loader consults the `plugin_tools` row before importing the file. Deprecating a tool updates the SQLite row to `deprecated` but leaves the file on disk for audit and rollback. Removing a tool deletes the file and archives its metadata row (status set to `removed`, row preserved for audit trail).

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

Rules are markdown files organized in a cascade that flows from global to team-specific. The system concatenates them into the `systemPrompt` at spawn time. For the full loading order, cascade examples, and rule file format, see [[Rules-Architecture#Rule Cascade]].

Each team has exactly two rule directories:

| Directory | Scope | Cascades? |
|---|---|---|
| `org-rules/` | This team and all descendants | Yes — inherited by all sub-teams at any depth |
| `team-rules/` | This team only | No |

`team-rules/` defines the team's specific identity, persona, and behavioral constraints that should not propagate to children.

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
2. **Credentials** — if provided, stored in `team_vault` with `is_secret = 1`
3. **Team context** — if provided, written to `team-rules/team-context.md` (permanent team context: who you are, what you do, what you monitor)
4. **Bootstrap task** — auto-queued at critical priority
5. **Self-bootstrap** — the team reads its team context (already in prompt via rule cascade) and credentials, then creates its own skills and subagent definitions

The bootstrap task includes instructions for the team to:
- Use `vault_get` tool for secrets (team context is already injected via rule cascade)
- Create skill files in `skills/` for its core tasks
- Save initial memory entries via `memory_save` (e.g., identity discoveries, initial decisions)
- Bootstrap completion is recorded by setting `org_tree.bootstrapped = 1` in SQLite

If bootstrap fails, crash recovery resets it to pending for retry. The `bootstrapped` column on `org_tree` is checked before re-queuing bootstrap — if already 1, bootstrap is skipped.

### Credentials

Credentials are stored in the `team_vault` SQLite table with `is_secret = 1`. They are **not** injected into the agent's prompt — instead, teams access credentials at runtime via the `vault_get` tool. This ensures secrets never appear in system prompts or logs. Teams cannot modify their own credentials — rows with `is_secret = 1` are system-managed (teams have read-only access via `vault_get`).

Credential values are automatically:
- Retrieved on demand via `vault_get(key)` — never injected into the system prompt
- Redacted from logs and agent output by the credential scrubber
- Protected from agent modification (`is_secret = 1` rows are system-managed; teams cannot write or delete them)

---

## Browser Configuration

Teams can be granted browser automation capabilities by adding a `browser:` section to their config.yaml. Browser tools are proxied through the BrowserRelay, which manages a shared @playwright/mcp child process.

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

1. **Gate 1 (MCP registration):** Browser tools only appear when the BrowserRelay is available (i.e., @playwright/mcp is installed). Each tool call additionally checks that the calling team has a `browser:` config — teams without it receive `"browser tools not enabled for this team"`.

2. **Gate 2 (allowed_tools):** The AI SDK's `activeTools` array enforces the team's `allowed_tools` list. Even if a team has `browser:` config, browser tools are excluded from the session unless `allowed_tools` includes them (or uses `*`).

### Domain Allowlist

When `allowed_domains` is specified, `browser_navigate` validates the target URL's hostname against the list before forwarding to the relay:

- Exact match: `example.com` matches `example.com`
- Glob match: `*.example.com` matches `sub.example.com` (but not `example.com` itself)
- Private/reserved IPs are always blocked (SSRF protection) regardless of allowlist
- If `allowed_domains` is omitted or empty, all public URLs are allowed

### BrowserRelay Architecture

```mermaid
flowchart TD
    A["browser_navigate handler"] -->|"1. Gate: browser config?<br/>2. Domain allowlist check<br/>3. relay.callTool(...)"| B["BrowserRelay"]
    B -->|"@playwright/mcp via stdio<br/>Lazy connect on first use<br/>Idle TTL auto-cleanup<br/>Reconnect on demand"| C["Chromium"]
```

The relay is initialized at startup as a background task (non-blocking). It spawns the @playwright/mcp CLI as a child process with `--headless --no-sandbox` and communicates via the MCP stdio transport. After 5 minutes of inactivity, the browser process is automatically closed. The next tool call triggers a reconnect.

---

## Memory System

Each team has persistent memory stored in the SQLite `memories` table. Memory entries of type `identity`, `lesson`, `decision`, and `context` are auto-injected into the system prompt (budget-capped at ~50 entries). Other types (`reference`, `historical`) are accessible on demand via the `memory_search` tool. Memory is per-team isolated via a data access layer and survives session restarts.

For the full memory architecture — search pipeline, embedding configuration, schema, security boundaries, and degradation behavior — see [[Memory-System]].

---

## Data Store Decision Tree

Teams have three durable stores: **vault**, **memory**, and **files**. Use the following flowchart to decide which store is appropriate for a given piece of data:

```
Is this data a secret (API key, token, password)?
  → YES: Vault (is_secret=1). Set by spawn_team or admin. Read via vault_get.
  → NO: Continue...

Should this appear in the agent's reasoning context (system prompt or search)?
  → YES: Memory. Use lesson/decision/context (auto-injected) or reference/historical (search-only).
  → NO: Continue...

Is this machine-consumed operational state (config, progress tracking, cached data)?
  → YES: Vault (is_secret=0). Read/write via vault_set/vault_get.
  → NO: Continue...

Is this a file artifact (generated code, reports, exports)?
  → YES: Files in team workspace (.run/teams/{name}/).
  → NO: Re-evaluate — it probably fits one of the above.
```

| Use Case | Store | Why |
|----------|-------|-----|
| API keys, tokens | Vault (`is_secret=1`) | Never in prompts, scrubbed, team read-only |
| Service config, endpoints | Vault (`is_secret=0`) | Operational data, not knowledge |
| Learning progression journal | Vault (`is_secret=0`) | Machine-consumed tracking state |
| Learned best practices | Memory (`lesson`) | Auto-injected into prompts |
| Team decisions with rationale | Memory (`decision`) | Auto-injected into prompts |
| External doc URLs | Memory (`reference`) | Searchable knowledge |
| Generated reports, exports | Files | Artifacts, not key-value state |

---

## Autonomous Learning

Learning is controlled entirely through triggers — there is no `autonomous_learning` config section in config.yaml.

**Bootstrap creates an active learning trigger for every team** (readiness gates per [[Architecture-Decisions#ADR-35]]), including the main team. The trigger is a schedule trigger named `learning-cycle` with a nightly cron (`0 2 * * *`) and per-team jitter (0–30 minute offset, deterministic from a hash of the team name, preventing burst when many teams exist). Re-bootstrap does not duplicate the trigger if it already exists.

**Parents enable or disable learning** by calling `enable_trigger(team, "learning-cycle")` or `disable_trigger(team, "learning-cycle")`. There is no `learning_enabled` column on the org tree — the trigger's active/disabled state is the single source of truth. Disabling while a learning session is in progress allows the current session to complete; the next scheduled firing does not occur.

**No per-team config fields are needed.** System defaults apply to all teams:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_learnings_per_session` | 5 | Cap on new memory entries per cycle |
| `min_confidence` | medium | Minimum confidence to store a finding |
| `max_duration_minutes` | 30 | Session duration budget; checked before each topic iteration and URL fetch |

Learning topics are derived from the team's `scope_keywords` — changes to scope keywords automatically affect the next learning cycle without any config update.

**Readiness gates.** Trigger execution is gated at runtime. A team must have `bootstrapped=1`, at least one `scope_keywords` entry, and all required tools in its `allowed_tools` before a learning or reflection trigger will execute. If any gate fails, the trigger fires but the skill exits with a warning. This allows triggers to be created at bootstrap time before the team is fully provisioned. See [[Architecture-Decisions#ADR-35]].

**Timezone.** All schedule triggers (learning, reflection, dead-letter) use the server's local timezone, defaulting to `America/New_York`. Set the `TZ` environment variable to change. Jitter offsets are applied on top of the timezone-adjusted cron time. See [[Architecture-Decisions#ADR-18]].
