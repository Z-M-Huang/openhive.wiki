# Configuration Schemas

This page is the single reference for every configuration file in OpenHive: their schemas, resolution order, validation rules, and runtime behavior. For the architecture these configs drive, see [[Architecture]]. For the invariants that config values must respect, see [[Design-Rules]].

---

## Config Resolution Flow

Configuration is resolved through a three-layer priority chain. Later sources override earlier ones.

```mermaid
flowchart LR
    Defaults["Compiled Defaults<br/>(defaultMasterConfig)"]
    YAML["openhive.yaml +<br/>providers.yaml"]
    Env["OPENHIVE_*<br/>environment variables"]
    Root["Root Orchestrator<br/>merges all sources"]
    Init["container_init<br/>WebSocket message"]
    Container["Container receives:<br/>- team_config<br/>- agents<br/>- secrets<br/>- MCP servers"]
    Local["Container reads local:<br/>/app/workspace/team.yaml<br/>.claude/agents/*.md<br/>.claude/skills/*/SKILL.md"]

    Defaults -->|"overridden by"| YAML
    YAML -->|"overridden by"| Env
    Env --> Root
    Root -->|"on team creation"| Init
    Init --> Container
    Container --> Local
```

### Priority Order

1. **Compiled defaults.** Hard-coded in `defaultMasterConfig()`. Provides safe starting values so the system can boot with a minimal config file.
2. **YAML files.** `data/openhive.yaml` and `data/providers.yaml` override compiled defaults field-by-field.
3. **Environment variables.** `OPENHIVE_*` variables override YAML values. Useful for container deployments, CI, and secrets that should not appear in files.

### Environment Variable Mapping

| Variable | Overrides |
|---|---|
| `OPENHIVE_SYSTEM_LISTEN_ADDRESS` | `server.listen_address` |
| `OPENHIVE_DATA_DIR` | `server.data_dir` |
| `OPENHIVE_RUN_DIR` | Runtime state directory (`.run/`) |
| `OPENHIVE_MASTER_KEY` | Master encryption key for KeyManager |
| `OPENHIVE_LOG_LEVEL` | `server.log_level` |

### Config Distribution to Containers

The root orchestrator reads the merged config and distributes resolved configuration to each team container via a `container_init` WebSocket message at spawn time. The container then reads its local files (`team.yaml`, agent definitions, skill files) for team-specific configuration. See [[Control-Plane]] for container spawning details.

---

## File Overview

| File | Scope | Location | Purpose |
|---|---|---|---|
| `openhive.yaml` | Global | `data/openhive.yaml` | System settings, assistant, channels, limits, triggers |
| `providers.yaml` | Global | `data/providers.yaml` | AI provider presets |
| `team.yaml` | Per-team | `<workspace>/team.yaml` | Team config (agents, MCP servers, triggers) |
| Agent `.md` files | Per-agent | `<workspace>/.claude/agents/<name>.md` | Agent definition (YAML frontmatter + system prompt) |
| Integration YAML | Per-team | `<workspace>/integrations/<name>.yaml` | Declarative integration configs |
| `CLAUDE.md` | Per-team | `<workspace>/.claude/CLAUDE.md` | Team instructions for agents |
| `settings.json` | Per-team | `<workspace>/.claude/settings.json` | Allowed tools for Claude Agent SDK |

The `data/` directory contains only `openhive.yaml` and `providers.yaml`. These are version-controlled. All team configs, agent definitions, and workspace files live under `.run/workspace/` in a recursively nested directory structure (gitignored, scaffolded at runtime).

---

## 1. Root Config (data/openhive.yaml)

The main process configuration file. Contains system settings, assistant definition, channel configuration, system limits, and global triggers.

### Full YAML Schema

```yaml
# data/openhive.yaml

# ──────────────────────────────────────────────
# Server settings
# ──────────────────────────────────────────────
server:
  listen_address: "0.0.0.0:8080"       # Host:port for the HTTP/WS server
  port: 8080                            # Port (alternative to listen_address)
  host: "0.0.0.0"                       # Bind address
  data_dir: data                        # Directory for persistent data files
  log_level: info                       # debug | info | warn | error
  log_archive:
    enabled: true                       # Archive old log entries
    max_entries: 100000                  # Max entries before archiving
    keep_copies: 5                      # Number of archive copies to retain
    archive_dir: /app/workspace/archives
  max_message_length: 0                 # 0 = no limit
  default_idle_timeout: ""              # Container idle timeout, e.g. "30m"
  event_bus_workers: 0                  # 0 = use default worker count
  portal_ws_max_connections: 0          # 0 = no limit on portal WebSocket connections
  message_archive:
    enabled: false
    max_entries: 0
    keep_copies: 0
    archive_dir: ""

# ──────────────────────────────────────────────
# Database settings
# ──────────────────────────────────────────────
database:
  path: "data/openhive.db"             # SQLite database file path
  wal_mode: true                        # Enable WAL mode for concurrent reads
  pragma:
    journal_size_limit: 67108864        # 64 MB journal size limit
    cache_size: -2000                   # Negative = KiB; -2000 = 2 MB cache
    busy_timeout: 5000                  # Wait 5s before returning SQLITE_BUSY

# ──────────────────────────────────────────────
# Docker container settings
# ──────────────────────────────────────────────
docker:
  image: "openhive:latest"             # Docker image for all containers (INV-06)
  network: "openhive-network"              # Docker bridge network name
  resource_limits:
    max_memory: "1024m"                 # Default memory limit per container
    max_cpus: 1.0                       # CPU limit per container
    max_old_space: 768                  # Node.js --max-old-space-size (MB)

# ──────────────────────────────────────────────
# Security settings
# ──────────────────────────────────────────────
security:
  encryption_key_path: "data/master.key"  # Path to AES-256-GCM master key file
  token_ttl: "24h"                        # Long-lived config token TTL; the protocol derives short-lived one-time connection tokens (5-min TTL) from this
  allowed_origins:                        # CORS origins for the web portal
    - "http://localhost:3000"
    - "http://localhost:8080"

# ──────────────────────────────────────────────
# System limits (configurable safety nets)
# See Design-Rules CON-01 through CON-12
# ──────────────────────────────────────────────
limits:
  max_depth: 3                          # Max team nesting depth (CON-01)
  max_teams: 10                         # Max teams per parent (CON-02)
  max_agents_per_team: 5                # Max agents in a single team (CON-03)
  max_concurrent_tasks: 50              # Max tasks in active state system-wide

# ──────────────────────────────────────────────
# Main assistant configuration
# ──────────────────────────────────────────────
assistant:
  name: "OpenHive Assistant"            # Assistant display name
  aid: "aid-main-001"                   # Agent ID (globally unique)
  provider: "default"                   # References a preset in providers.yaml
  model_tier: "opus"                    # haiku | sonnet | opus
  max_turns: 50                         # Safety cap on conversation turns
  timeout_minutes: 10                   # Default timeout per task

# ──────────────────────────────────────────────
# Top-level agents (team leads for root-level teams)
# Populated dynamically as the assistant creates teams.
# ──────────────────────────────────────────────
agents:
  - aid: "aid-weatherbot-21d753e6"
    name: "WeatherBot"
    leads_team: "weather-team"          # Team slug this agent leads

# ──────────────────────────────────────────────
# Messaging channels
# ──────────────────────────────────────────────
channels:
  discord:
    enabled: true
    token_env: DISCORD_BOT_TOKEN        # Env var referencing the token
    prefix: "!"                         # Command prefix for channel messages
    channel_id: "1477311706873987184"
  slack:
    enabled: false
    token_env: SLACK_BOT_TOKEN
    prefix: "/"

# ──────────────────────────────────────────────
# Provider config reference
# ──────────────────────────────────────────────
providers: "data/providers.yaml"        # Path to provider presets file

# ──────────────────────────────────────────────
# Global triggers (see Section 5 for schema)
# ──────────────────────────────────────────────
triggers:
  - name: "weekly-report"
    type: "cron"
    schedule: "0 9 * * MON"
    target_team: "analytics-team"
    task:
      title: "Weekly metrics summary"
      prompt: "Summarize last week's key metrics..."

  - name: "pr-review"
    type: "webhook"
    path: "/hooks/github-pr"
    target_team: "code-review-team"
    task:
      title: "Review PR"
      prompt: "Review the following pull request: {{payload}}"

# ──────────────────────────────────────────────
# External skill registries
# ──────────────────────────────────────────────
skill_registries:
  - "https://clawhub.ai/skills"
  - "https://skills.sh/registry"
```

### Compiled Defaults

The `defaultMasterConfig()` function provides built-in defaults. Any field not specified in `openhive.yaml` falls back to these values:

```typescript
{
  server: {
    listen_address: '127.0.0.1:8080',
    data_dir: 'data',
    log_level: 'info',
    log_archive: { enabled: true, max_entries: 100000, keep_copies: 5, archive_dir: 'data/archives' },
    max_message_length: 0,
    default_idle_timeout: '',
    event_bus_workers: 0,
    portal_ws_max_connections: 0,
    message_archive: { enabled: false, max_entries: 0, keep_copies: 0, archive_dir: '' },
  },
  database: {
    path: 'data/openhive.db',
    wal_mode: true,
    pragma: { journal_size_limit: 67108864, cache_size: -2000, busy_timeout: 5000 },
  },
  docker: {
    image: 'openhive:latest',
    network: 'openhive-network',
    resource_limits: { max_memory: '1024m', max_cpus: 1.0, max_old_space: 768 },
  },
  security: {
    encryption_key_path: 'data/master.key',
    token_ttl: '24h',
    allowed_origins: ['http://localhost:8080'],
  },
  limits: {
    max_depth: 3,
    max_teams: 10,
    max_agents_per_team: 5,
    max_concurrent_tasks: 50,
  },
  assistant: {
    name: 'OpenHive Assistant',
    aid: 'aid-main-001',
    provider: 'default',
    model_tier: 'sonnet',
    max_turns: 50,
    timeout_minutes: 10,
  },
  channels: {
    discord: { enabled: false },
    slack: { enabled: false },
  },
}
```

### Validation Rules (validateMasterConfig)

| Field | Rule |
|---|---|
| `server.listen_address` | Required, non-empty |
| `server.data_dir` | Required, non-empty |
| `server.log_level` | Must be a valid `LogLevel` (`debug`, `info`, `warn`, `error`) |
| `assistant.name` | Required, non-empty |
| `assistant.aid` | Must match `aid-xxx-xxx` format |
| `assistant.provider` | Required, non-empty |
| `assistant.model_tier` | Must be a valid `ModelTier` (`haiku`, `sonnet`, `opus`) |
| `agents[*]` | Each passes `validateAgent` (AID format, name non-empty) |
| `limits.max_depth` | Positive integer, max 10 |
| `limits.max_teams` | Positive integer |
| `limits.max_agents_per_team` | Positive integer |
| Channel tokens | Auto-encrypted when KeyManager is unlocked; warning logged when plaintext |

---

## 2. Provider Presets (data/providers.yaml)

AI provider presets referenced by name from agent and assistant configs. The file contains a map keyed by provider name.

### YAML Schema

```yaml
# data/providers.yaml

providers:
  # OAuth-based provider (Claude Code OAuth flow)
  default:
    type: oauth                                  # "oauth" | "anthropic_direct"
    oauth_token: "<claude-code-oauth-token>"     # Auto-encrypted at rest
    models:
      haiku: claude-haiku-4-5-20251001
      sonnet: claude-sonnet-4-6
      opus: claude-opus-4-6

  # Direct API key provider
  anthropic-api:
    type: anthropic_direct
    api_key: "<anthropic-api-key>"               # Auto-encrypted at rest
    base_url: https://api.anthropic.com
    models:
      haiku: claude-haiku-4-5-20251001
      sonnet: claude-sonnet-4-6
      opus: claude-opus-4-6

  # Non-Anthropic model via compatible API proxy
  # minimax-proxy:
  #   type: anthropic_direct
  #   api_key: "<minimax-api-key>"
  #   base_url: https://api.minimax.io/anthropic
  #   models:
  #     haiku: MiniMax-M2.5
  #     sonnet: MiniMax-M2.5
  #     opus: MiniMax-M2.5
```

### TypeScript Type

```typescript
interface Provider {
  name: string;                    // Set from map key at load time
  type: 'oauth' | 'anthropic_direct';
  base_url?: string;
  api_key?: string;
  oauth_token?: string;
  models?: Record<string, string>; // Tier name -> model ID
}
```

### OAuth Runtime Mapping

The container orchestrator sets environment variables based on provider type when spawning containers:

| Provider Type | Environment Variables Set |
|---|---|
| `oauth` | `CLAUDE_CODE_OAUTH_TOKEN=<oauth_token>` |
| `anthropic_direct` | `ANTHROPIC_API_KEY=<api_key>`, `ANTHROPIC_BASE_URL=<base_url>` |

### Model Tier Resolution

Provider presets define a model mapping for each tier. The orchestrator resolves the agent's `model_tier` to a concrete model ID:

```
Provider preset:
  models:
    haiku: "claude-haiku-4-5-20251001"
    sonnet: "claude-sonnet-4-6"
    opus: "claude-opus-4-6"

Agent config:
  model_tier: "sonnet"

Resolved environment:
  ANTHROPIC_DEFAULT_MODEL=claude-sonnet-4-6
  ANTHROPIC_DEFAULT_HAIKU_MODEL=claude-haiku-4-5-20251001
  ANTHROPIC_DEFAULT_SONNET_MODEL=claude-sonnet-4-6
  ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-6
```

This enables non-Anthropic models via compatible API proxies (e.g., MiniMax-M2.5 served at an Anthropic-compatible endpoint).

### Validation Rules (validateProviders)

| Rule | Description |
|---|---|
| At least one provider | The providers map cannot be empty |
| `name` non-empty | Set from map key; validated on load |
| `type` valid | Must be `oauth` or `anthropic_direct` |
| `oauth` requires `oauth_token` | Token field required for OAuth providers |
| `anthropic_direct` requires `api_key` | API key required for direct providers |

---

## 3. Team Config (team.yaml)

Each team has its own config file in its workspace directory. The team lead is NOT in this file's agents list -- the lead lives in the parent container.

**Host path:** `<team-workspace>/team.yaml` (e.g., `.run/workspace/teams/backend-team/team.yaml`)
**Container path:** `/app/workspace/team.yaml` (fixed path inside every container)

### YAML Schema

```yaml
# .run/workspace/teams/backend-team/team.yaml
# Inside the container: /app/workspace/team.yaml

tid: "tid-backend-a1b2c3d4"                  # System-generated unique Team ID
slug: backend-team                            # Directory name; canonical identity
parent_slug: ""                               # Parent team slug (empty for root teams)
leader_aid: "aid-backendmgr-f8e7d6c5"         # AID of lead agent (in PARENT container)
description: "Backend development team"       # Human-readable team purpose

# ── Member agents (leader NOT included) ─────
agents:
  - aid: "aid-backenddev1-a1b2c3d4"
    name: "backend-dev-1"
    provider: "default"                       # References preset in providers.yaml
    model_tier: "sonnet"                      # haiku | sonnet | opus
    max_turns: 200
    timeout_minutes: 30
    skills: ["typescript-development", "code-review"]

  - aid: "aid-backenddev2-e5f6g7h8"
    name: "backend-dev-2"
    provider: "default"
    model_tier: "sonnet"
    max_turns: 200
    timeout_minutes: 30
    skills: ["typescript-development"]

  - aid: "aid-backenddev3-i9j0k1l2"
    name: "backend-dev-3"
    provider: "default"
    model_tier: "sonnet"
    max_turns: 200
    timeout_minutes: 30
    skills: ["typescript-development"]
    leads_team: "database-team"               # This member also leads a child team

# ── MCP servers (third-party, started in container) ──
mcp_servers:
  - name: "github"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_TOKEN: "{secrets.GITHUB_TOKEN}"  # Resolved at runtime from container_init

# ── Team-scoped triggers ────────────────────
triggers:
  - name: "nightly-tests"
    type: "cron"
    schedule: "0 2 * * *"
    agent: "aid-backenddev1-a1b2c3d4"
    task_template:
      title: "Run nightly test suite"
      prompt: "Execute the full test suite and report results."

  - name: "on-pr-merge"
    type: "task_completion"
    source_task: "code-review"
    agent: "aid-backenddev2-e5f6g7h8"
    task_template:
      title: "Post-merge deployment check"
      prompt: "Verify the latest merge deployed correctly."

# ── Proactive behavior ──────────────────────
proactive_interval_minutes: 30                # Default proactive check interval for agents

# ── Per-team resource limits (override global) ──
resource_limits:
  max_memory: "2048m"                         # Override global docker.resource_limits
  max_cpus: 2.0
  idle_timeout: "45m"

# ── Child teams ──────────────────────────────
children:
  - "database-team"

# ── Environment variables for this container ─
env_vars:
  PROJECT_ROOT: "/workspace/project"
```

### TypeScript Type

```typescript
interface Team {
  tid: string;
  slug: string;
  parent_slug?: string;
  leader_aid: string;
  description?: string;
  children?: string[];
  agents?: Agent[];
  mcp_servers?: MCPServer[];
  env_vars?: Record<string, string>;
  triggers?: Trigger[];
  proactive_interval_minutes?: number;
  resource_limits?: ResourceLimits;
}

interface Agent {
  aid: string;
  name: string;
  provider?: string;
  model_tier?: string;
  skills?: string[];
  max_turns?: number;
  timeout_minutes?: number;
  leads_team?: string;
  proactive_interval_minutes?: number;
}

interface MCPServer {
  name: string;
  command: string;
  args?: string[];
  env?: Record<string, string>;
}

interface ResourceLimits {
  max_memory?: string;
  max_cpus?: number;
  max_old_space?: number;
  idle_timeout?: string;
}
```

### Team Naming Model

Teams have three identifiers:

| Identifier | Source | Example | Used In |
|---|---|---|---|
| **Slug** | Directory name | `backend-team` | Config files, file paths, Docker container name |
| **Display name** | Auto-derived from slug | `Backend Team` | UI, heartbeat messages, user-facing output |
| **TID** | System-generated | `tid-backend-a1b2c3d4` | Wire protocol, database records, internal routing |

The slug is the canonical identifier. Display name is auto-derived: replace hyphens with spaces, title case. No separate `name` field in `team.yaml`.

### Slug Validation Rules

| Rule | Constraint |
|---|---|
| Non-empty | Cannot be empty string |
| Max length | 63 characters |
| No path traversal | Must not contain `..` |
| No path separators | Must not contain `/` or `\` |
| Format | Must match `^[a-z0-9]+(-[a-z0-9]+)*$` (lowercase kebab-case) |
| Reserved slugs | Cannot be `main`, `admin`, `system`, `root`, `openhive` |

### Team Lead Model

The team lead executes in the parent container, not the team's own container. Workspaces are recursively nested:

```
openhive.yaml:
  assistant: OpenHive Assistant (aid-main-001)
  agents:
    - aid-backendmgr-f8e7d6c5 (leads_team: "backend-team")

.run/workspace/teams/backend-team/team.yaml:
  leader_aid: "aid-backendmgr-f8e7d6c5"     <-- lives in parent (root)
  agents:
    - aid-backenddev1-a1b2c3d4               <-- member only
    - aid-backenddev3-i9j0k1l2 (leads_team: "database-team")

.run/workspace/teams/backend-team/teams/database-team/team.yaml:
  leader_aid: "aid-backenddev3-i9j0k1l2"     <-- lives in backend-team container
  agents:
    - aid-dbdev1-m3n4o5p6                    <-- member only
```

At runtime:
- **Root container:** Main Assistant + aid-backendmgr
- **Backend Team container:** aid-backenddev1 + aid-backenddev2 + aid-backenddev3
- **Database Team container:** aid-dbdev1 + aid-dbdev2

### MCP Env Template Syntax

Secret references in MCP server environment variables use template syntax:

```yaml
env:
  GITHUB_TOKEN: "{secrets.GITHUB_TOKEN}"
```

The `{secrets.KEY}` pattern is resolved by the root orchestrator when preparing the `container_init` message. The raw secret value is injected into the container's environment at startup -- it never appears in config files.

### Validation Rules (validateTeam)

| Field | Rule |
|---|---|
| `slug` | Must pass `validateSlug` (see rules above) |
| `leader_aid` | Required, must match `aid-xxx-xxx` format |
| `tid` | Must match `tid-xxx-xxx` format (if set) |
| `agents[*].aid` | Must match `aid-xxx-xxx` format |
| `agents[*].name` | Must be non-empty |

---

## 4. Agent Definitions (.claude/agents/<name>.md)

Each agent is defined by a Markdown file with YAML frontmatter. Agent definitions live in the team's workspace under `.claude/agents/`.

### File Format

```markdown
---
name: backend-dev-1
role: member
description: "Backend TypeScript developer specializing in Fastify APIs and Drizzle ORM"
model: sonnet
tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
skills:
  - typescript-development
  - code-review
self_evolve: true
---

You are a backend developer for the OpenHive project.
Your focus areas are:
- TypeScript/Bun backend development
- Fastify REST API handlers
- Drizzle ORM database operations
- Vitest unit and integration tests

Follow TypeScript strict mode. No `any` or `unknown` types.
Use table-driven tests. Run `npx vitest run` after changes.
```

### Frontmatter Fields

| Field | Required | Type | Description |
|---|---|---|---|
| `name` | Yes | `string` | Agent display name (non-empty) |
| `role` | No | `'lead' \| 'member'` | Agent role; defaults to `member` |
| `description` | Yes | `string` | Role description (non-empty) |
| `model` | No | `string` | Model tier (`haiku`, `sonnet`, `opus`) or specific model ID |
| `tools` | No | `string[]` | List of allowed tool names |
| `skills` | No | `string[]` | List of skill names (references `.claude/skills/<name>/SKILL.md`) |
| `self_evolve` | No | `boolean` | Encourage autonomous skill creation and refinement |

The Markdown body after the closing `---` is the agent's system prompt. It is injected into the Claude Agent SDK session as additional instructions.

### TypeScript Type

```typescript
interface AgentFileDefinition {
  name: string;
  role?: 'lead' | 'member';
  description: string;
  model?: string;
  tools?: string[];
  skills?: string[];
  self_evolve?: boolean;
}
```

### Discovery and Loading

1. On team container startup, the orchestrator scans `<workspace>/.claude/agents/` for `*.md` files.
2. Each file must start with `---` (YAML frontmatter delimiter) and have a closing `---`.
3. YAML is parsed with `{ schema: 'core' }` to prevent code execution via custom tags (`!!js/function`, etc.).
4. Unresolved-tag warnings are treated as parse errors.
5. Required fields (`name`, `description`) are validated; missing fields cause the agent file to be rejected with a descriptive error.
6. The parsed definition is merged with the agent entry from `team.yaml` (if present). `team.yaml` fields take precedence for `provider`, `model_tier`, `max_turns`, and `timeout_minutes`.

### Directory Structure

```
<workspace>/
  +-- .claude/
      +-- agents/
          +-- backend-dev-1.md
          +-- backend-dev-2.md
          +-- backend-dev-3.md
```

---

## 5. Trigger Configuration

Triggers automate task creation in response to scheduled times, external events, or internal state changes. They can be defined globally in `openhive.yaml` or per-team in `team.yaml`.

### TypeScript Type Definitions

```typescript
/** Base trigger fields shared by all trigger types. */
interface TriggerBase {
  name: string;
  enabled?: boolean;              // Default: true
  target_team: string;            // Team slug to dispatch the task to
  task: TriggerTask;
}

/** Cron-scheduled trigger. */
interface CronTrigger extends TriggerBase {
  type: 'cron';
  schedule: string;               // Cron expression (e.g., "0 9 * * MON")
  agent: string;                  // Agent AID to assign the task to
}

/** Webhook-based trigger. Fires when an HTTP POST hits the registered path. */
interface WebhookTrigger extends TriggerBase {
  type: 'webhook';
  event: string;                  // Event type label (e.g., "pull_request")
  source: string;                 // Source system (e.g., "github")
  path: string;                   // URL path (e.g., "/hooks/github-pr")
  agent: string;                  // Agent AID to assign the task to
}

/** Channel event trigger. Fires when a message matching a pattern appears. */
interface ChannelEventTrigger extends TriggerBase {
  type: 'channel_event';
  channel: string;                // Channel name (e.g., "discord", "slack")
  pattern: string;                // Regex or glob pattern to match messages
  agent: string;                  // Agent AID to assign the task to
}

/** Task completion trigger. Fires when a specific task type completes. */
interface TaskCompletionTrigger extends TriggerBase {
  type: 'task_completion';
  source_task: string;            // Task name or team slug that must complete
  agent: string;                  // Agent AID to assign the follow-up task to
}

/** Union type for all trigger variants. */
type Trigger = CronTrigger | WebhookTrigger | ChannelEventTrigger | TaskCompletionTrigger;

/** Task payload created by a trigger. */
interface TriggerTask {
  title: string;
  prompt: string;                 // Supports {{payload}} template for webhooks
  priority?: number;              // 1 (lowest) to 5 (highest), default 3
}
```

### Global Triggers (in openhive.yaml)

Global triggers are defined at the root level and can target any team in the system.

```yaml
# In openhive.yaml
triggers:
  - name: "weekly-report"
    type: "cron"
    schedule: "0 9 * * MON"               # Every Monday at 9 AM
    agent: "aid-analyst-abc12345"
    target_team: "analytics-team"
    task:
      title: "Weekly metrics summary"
      prompt: "Generate and distribute the weekly metrics report."
      priority: 3

  - name: "pr-review"
    type: "webhook"
    event: "pull_request"
    source: "github"
    path: "/hooks/github-pr"
    agent: "aid-reviewer-def67890"
    target_team: "code-review-team"
    task:
      title: "Review PR"
      prompt: "Review the following pull request: {{payload}}"
      priority: 4

  - name: "urgent-keyword"
    type: "channel_event"
    channel: "discord"
    pattern: "(?i)\\bURGENT\\b"
    agent: "aid-triage-ghi11111"
    target_team: "support-team"
    task:
      title: "Urgent message triage"
      prompt: "Triage the urgent message: {{payload}}"
      priority: 5
```

### Team-Scoped Triggers (in team.yaml)

Team-scoped triggers are defined within `team.yaml` and can only target agents within that team.

```yaml
# In team.yaml
triggers:
  - name: "nightly-tests"
    type: "cron"
    schedule: "0 2 * * *"                  # Every night at 2 AM
    agent: "aid-backenddev1-a1b2c3d4"
    target_team: "backend-team"
    task:
      title: "Run nightly test suite"
      prompt: "Execute the full test suite and report failures."

  - name: "post-deploy-check"
    type: "task_completion"
    source_task: "deploy-to-staging"
    agent: "aid-backenddev2-e5f6g7h8"
    target_team: "backend-team"
    task:
      title: "Post-deploy verification"
      prompt: "Verify the staging deployment is healthy."
```

---

## 6. Integration Config

Declarative integration configs describe how to communicate with external services. The LLM generates these configs; the system validates, sandboxes, and executes them. For the full lifecycle, see [[Self-Developing-Integrations]].

### Storage Location

Activated integration configs are stored as workspace files:

```
<workspace>/
  +-- integrations/
        +-- slack-notifications.yaml        # Active version
        +-- slack-notifications.yaml.v1     # Previous version (for rollback)
        +-- github-webhooks.yaml
```

Each team's integrations live in that team's workspace. Cross-team access requires explicit sharing.

### YAML Schema

```yaml
# workspace/integrations/slack-notifications.yaml

name: slack-notifications                    # Unique identifier (kebab-case)
version: "1.0"                               # Semver; used for rollback tracking
auth:
  type: oauth2                               # oauth2 | api_key | basic | bearer
  token_env: SLACK_BOT_TOKEN                 # Env var name (never a literal token)
endpoints:
  post_message:
    method: POST
    url: "https://slack.com/api/chat.postMessage"
    headers:
      Authorization: "Bearer {{auth.token}}"
      Content-Type: application/json
    body:
      channel: "{{params.channel}}"
      text: "{{params.text}}"
    timeout: 10s
    retry:
      max_attempts: 3
      backoff: exponential                   # exponential | linear | fixed
  list_channels:
    method: GET
    url: "https://slack.com/api/conversations.list"
    headers:
      Authorization: "Bearer {{auth.token}}"
    timeout: 10s
rate_limit:
  requests_per_minute: 30                    # Default: 60
allowed_domains:                             # Requests to unlisted domains are blocked
  - "slack.com"
  - "api.slack.com"
```

### Schema Fields

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Unique identifier (kebab-case) |
| `version` | Yes | Semver string for rollback tracking |
| `auth` | Yes | Authentication configuration |
| `auth.type` | Yes | One of: `oauth2`, `api_key`, `basic`, `bearer` |
| `auth.token_env` | Yes | Environment variable name referencing the credential |
| `endpoints` | Yes | Map of named endpoint definitions |
| `endpoints.<name>.method` | Yes | HTTP method: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| `endpoints.<name>.url` | Yes | URL template; supports `{{auth.*}}` and `{{params.*}}` |
| `endpoints.<name>.headers` | No | Header map with template interpolation |
| `endpoints.<name>.body` | No | Request body template |
| `endpoints.<name>.timeout` | No | Per-request timeout (default: `10s`) |
| `endpoints.<name>.retry` | No | Retry policy: `max_attempts` and `backoff` strategy |
| `rate_limit` | No | Per-integration rate limit (default: 60 req/min) |
| `allowed_domains` | Yes | Explicit domain allowlist |

Template interpolation supports only direct property lookups: `{{auth.token}}` for credentials, `{{params.<key>}}` for caller-supplied parameters. No arbitrary expressions.

### TypeScript Type

```typescript
interface IntegrationConfig {
  name: string;
  version: string;
  auth: IntegrationAuth;
  endpoints: Record<string, IntegrationEndpoint>;
  rate_limit?: { requests_per_minute: number };
  allowed_domains: string[];
}

interface IntegrationAuth {
  type: 'oauth2' | 'api_key' | 'basic' | 'bearer';
  token_env: string;
}

interface IntegrationEndpoint {
  method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';
  url: string;
  headers?: Record<string, string>;
  body?: Record<string, unknown>;
  timeout?: string;
  retry?: {
    max_attempts: number;
    backoff: 'exponential' | 'linear' | 'fixed';
  };
}
```

### Lifecycle Integration

Integration configs pass through a staged lifecycle before serving production traffic. The MCP tools `create_integration`, `test_integration`, and `activate_integration` manage this process. See [[Self-Developing-Integrations]] for the full lifecycle and [[MCP-Tools]] for tool details.

---

## 7. Team Instructions (CLAUDE.md)

Each team workspace contains a `CLAUDE.md` file that provides team-level instructions to all agents in that container. This file is generated from a template at team creation time and can be customized afterward.

### Template Source

The template lives at `/app/common/templates/team-claude-md.tmpl`. The orchestrator renders it with team-specific variables when scaffolding a new workspace.

### Template Variables

| Variable | Source | Example |
|---|---|---|
| `{{team_name}}` | Derived from slug | `Backend Team` |
| `{{team_slug}}` | From `team.yaml` | `backend-team` |
| `{{team_description}}` | From `team.yaml` | `Backend development team` |
| `{{leader_aid}}` | From `team.yaml` | `aid-backendmgr-f8e7d6c5` |
| `{{agent_list}}` | From `team.yaml` agents | Formatted agent names and roles |
| `{{tool_list}}` | From `.claude/settings.json` | Allowed tool names |
| `{{skill_list}}` | From `.claude/skills/` | Available skill names |

### Generated Content Structure

A generated `CLAUDE.md` contains:

```markdown
# {{team_name}}

## Team Identity
You are part of **{{team_name}}** (slug: `{{team_slug}}`).
{{team_description}}

## Role
Your team lead is `{{leader_aid}}`. You report to them for escalations
and task updates. Use the `escalate` tool when you encounter problems
beyond your scope.

## Available Tools
{{tool_list}}

## Available Skills
{{skill_list}}

## Working Conventions
- All work products go in the workspace under `/app/workspace/work/tasks/`.
- Use `save_memory` to persist learnings across sessions.
- Use `recall_memory` before starting tasks to check for relevant context.
- Update task status promptly via `update_task_status`.
```

The file is read by the Claude Agent SDK as project-level instructions. Agents can modify their team's `CLAUDE.md` (e.g., to refine conventions), but the core identity section should remain intact.

---

## Workspace Path Resolution

Workspaces are recursively nested under `.run/workspace/`. Every team's workspace lives inside its parent's workspace under a `teams/` subdirectory.

### Path Construction

```
.run/workspace/                                            # Root workspace
.run/workspace/teams/backend-team/                         # Root-level team
.run/workspace/teams/backend-team/teams/database-team/     # Child of backend-team
.run/workspace/teams/frontend-team/                        # Another root-level team
```

### Inside a Container

Every container mounts its workspace at `/app/workspace`. The container has no knowledge of the host path hierarchy.

```
/app/workspace/                        # This team's workspace root
/app/workspace/team.yaml               # This team's config
/app/workspace/.claude/                # Agent defs, skills, settings, CLAUDE.md
/app/workspace/teams/                  # Child team workspaces
/app/workspace/integrations/           # Integration configs
/app/workspace/work/tasks/             # Task-scoped working directories
/app/workspace/memory/                 # Agent memory directories
```

### Full Workspace Structure

```
.run/workspace/
  +-- team.yaml
  +-- memory/
  |   +-- aid-backenddev1-a1b2c3d4/
  |   |   +-- MEMORY.md
  |   |   +-- 2026-03-07.md
  |   +-- aid-backenddev2-e5f6g7h8/
  |       +-- MEMORY.md
  +-- .claude/
  |   +-- CLAUDE.md
  |   +-- settings.json
  |   +-- agents/
  |   |   +-- backend-dev-1.md
  |   |   +-- backend-dev-2.md
  |   +-- skills/
  |       +-- typescript-development/
  |       |   +-- SKILL.md
  |       +-- code-review/
  |           +-- SKILL.md
  +-- integrations/
  |   +-- slack-notifications.yaml
  |   +-- github-webhooks.yaml
  +-- teams/
  |   +-- database-team/
  |       +-- team.yaml
  |       +-- .claude/
  |       +-- integrations/
  |       +-- work/
  +-- work/
      +-- tasks/
```

---

## Settings File (.claude/settings.json)

Scaffolded on team creation. Controls which tools the Claude Agent SDK allows for agents in this workspace.

```json
{
  "allowedTools": [
    "Read",
    "Write",
    "Edit",
    "Bash",
    "Glob",
    "Grep",
    "openhive-tools:create_task",
    "openhive-tools:update_task_status",
    "openhive-tools:send_message",
    "openhive-tools:escalate",
    "openhive-tools:save_memory",
    "openhive-tools:recall_memory",
    "openhive-tools:get_task"
  ]
}
```

The allowed tools list varies by agent role. See [[MCP-Tools#tool-scope-by-role]] for the full role-based access matrix.

---

## Config Loading

The `ConfigLoader` interface handles all config file I/O and live-reload watching.

### Interface

```typescript
interface ConfigLoader {
  /** Load and validate the master config from data/openhive.yaml. */
  loadMaster(): Promise<MasterConfig>;

  /** Persist master config changes back to openhive.yaml. */
  saveMaster(cfg: MasterConfig): Promise<void>;

  /** Return the currently cached master config (synchronous). */
  getMaster(): MasterConfig;

  /** Load provider presets from data/providers.yaml. */
  loadProviders(): Promise<Record<string, Provider>>;

  /** Persist provider changes back to providers.yaml. */
  saveProviders(providers: Record<string, Provider>): Promise<void>;

  /** Load a team config from its workspace directory. */
  loadTeam(workspacePath: string): Promise<Team>;

  /** Persist team config changes to team.yaml. */
  saveTeam(workspacePath: string, team: Team): Promise<void>;

  /** Watch master config for changes; invoke callback on change. */
  watchMaster(callback: (cfg: MasterConfig) => void): Promise<void>;

  /** Watch provider config for changes. */
  watchProviders(callback: (providers: Record<string, Provider>) => void): Promise<void>;

  /** Watch a specific team config for changes. */
  watchTeam(workspacePath: string, callback: (team: Team) => void): Promise<void>;

  /** Stop all file watchers. */
  stopWatching(): void;
}
```

### Validation Behavior

All `load*` methods perform schema validation before returning. If validation fails, the method throws with a descriptive error identifying the invalid field and expected format. The system refuses to start with an invalid config -- there is no silent fallback to defaults when a config file exists but is malformed.

### Hot-Reload

Config changes are detected via filesystem watchers and applied without restarting the process.

- **File watcher debounce:** 500 ms (CON-04) to avoid race conditions with concurrent agent writes.
- **Master config reload:** Updates system settings, channel adapters, and limit enforcement.
- **Provider reload:** Updates model mappings and credential injection for new agent sessions.
- **Team config reload:** Updates agent roster, trigger schedules, and MCP server configuration.

The `WorkspaceLock` interface (see [[Control-Plane]]) coordinates between agent file writes and watcher reads to prevent partial-read corruption.

### OrgChart Integration

After config loads, the `OrgChart` interface builds an in-memory index of the agent/team hierarchy:

```typescript
interface OrgChart {
  getOrgChart(): Record<string, Team>;
  getAgentByAID(aid: string): Agent;
  getTeamBySlug(slug: string): Team;
  getTeamForAgent(aid: string): Team;
  getLeadTeams(aid: string): string[];
  getSubordinates(aid: string): Agent[];
  getSupervisor(aid: string): Agent | null;
  rebuildFromConfig(master: MasterConfig, teams: Record<string, Team>): void;
}
```

All `OrgChart` methods are synchronous (in-memory lookups). The index is rebuilt on config reload via `rebuildFromConfig`, which throws on structural inconsistency (e.g., orphaned agents, circular parent references).

---

## Startup Validation Sequence

On startup, the root orchestrator validates all configuration in a defined order. If any step fails, the process exits with a clear error message.

```mermaid
flowchart TD
    S1["1. Load providers.yaml"] --> V1{"Valid?"}
    V1 -- No --> E1["Exit: provider config error"]
    V1 -- Yes --> S2["2. Load openhive.yaml"]
    S2 --> V2{"Valid?"}
    V2 -- No --> E2["Exit: master config error"]
    V2 -- Yes --> S3["3. Merge env overrides"]
    S3 --> S4["4. Unlock KeyManager"]
    S4 --> V4{"Master key valid?"}
    V4 -- No --> E4["Exit: encryption key error"]
    V4 -- Yes --> S5["5. Scan team workspaces"]
    S5 --> V5{"All team.yaml valid?"}
    V5 -- No --> E5["Exit: team config error"]
    V5 -- Yes --> S6["6. Build OrgChart index"]
    S6 --> V6{"Consistent hierarchy?"}
    V6 -- No --> E6["Exit: org chart inconsistency"]
    V6 -- Yes --> S7["7. Start file watchers"]
    S7 --> S8["8. System ready"]
```

### Validation Checks Summary

| Stage | What is Checked |
|---|---|
| Providers | At least one provider defined; credentials present per type |
| Master config | Required fields present; valid enum values; agent AIDs valid |
| Env overrides | Override values match expected types |
| KeyManager | Master key file exists and is valid AES-256-GCM key |
| Team configs | All `team.yaml` files parse and validate; slugs unique |
| OrgChart | No orphaned agents; no circular parent references; leader AIDs resolve |

---

## Type Reference Summary

This section collects the key TypeScript interfaces for configuration types. For the full interface catalog including runtime interfaces (stores, orchestration, WebSocket), see [[Database-Schema]] (store interfaces) and [[WebSocket-Protocol]] (wire types).

### TeamConfig

```typescript
interface TeamConfig {
  tid: string;
  slug: string;
  parent_slug?: string;
  leader_aid: string;
  description?: string;
  children?: string[];
  agents?: AgentConfig[];
  mcp_servers?: MCPServer[];
  env_vars?: Record<string, string>;
  triggers?: TriggerConfig[];
  proactive_interval_minutes?: number;
  resource_limits?: ResourceLimits;
}
```

### AgentConfig

```typescript
interface AgentConfig {
  aid: string;
  name: string;
  provider?: string;
  model_tier?: 'haiku' | 'sonnet' | 'opus';
  skills?: string[];
  max_turns?: number;
  timeout_minutes?: number;
  leads_team?: string;
  proactive_interval_minutes?: number;
}
```

### TriggerConfig

```typescript
type TriggerConfig =
  | { type: 'cron'; name: string; schedule: string; agent: string; target_team: string; task: TriggerTask; enabled?: boolean }
  | { type: 'webhook'; name: string; event: string; source: string; path: string; agent: string; target_team: string; task: TriggerTask; enabled?: boolean }
  | { type: 'channel_event'; name: string; channel: string; pattern: string; agent: string; target_team: string; task: TriggerTask; enabled?: boolean }
  | { type: 'task_completion'; name: string; source_task: string; agent: string; target_team: string; task: TriggerTask; enabled?: boolean };
```

### IntegrationConfig

```typescript
interface IntegrationConfig {
  name: string;
  version: string;
  auth: { type: 'oauth2' | 'api_key' | 'basic' | 'bearer'; token_env: string };
  endpoints: Record<string, IntegrationEndpoint>;
  rate_limit?: { requests_per_minute: number };
  allowed_domains: string[];
}
```

---

## Log Sink Plugin Configuration

Log sink plugins extend the logging system with additional output backends. Plugins live in `workspace/plugins/sinks/` and are loaded at runtime by the `PluginManager`. See [[Control-Plane]] for the full logging architecture.

### Plugin File Convention

Each plugin consists of two files with matching base names:

| File | Purpose |
|---|---|
| `<name>.js` | ES module exporting a `default` factory function that returns a `LogSink` |
| `<name>.yaml` | Configuration and credentials for the sink |

### Plugin YAML Schema

```yaml
# Required
name: string              # unique sink name (must match filename)
enabled: boolean          # false to disable without deleting

# Optional
min_level: string         # minimum level this sink receives (trace|debug|info|warn|error|audit)
                          # default: inherits system log_level

# Sink-specific config — passed to the factory function
config:
  # Direct credentials (stored in the YAML file itself)
  token: "actual-secret-value"

  # Vault-resolved credentials (resolved from KeyManager at load time)
  token_env: LOGGLY_TOKEN          # _env suffix = resolve from credential vault

  # Arbitrary sink-specific fields
  endpoint: "https://..."
  tag: "openhive-prod"
  batch_size: 100
  timeout_ms: 5000
```

### Credential Resolution

Plugin configs support two credential patterns:

| Pattern | Example | Resolution |
|---|---|---|
| **Direct value** | `token: "abc123"` | Used as-is. Convenient for development. |
| **Vault reference** (`_env` suffix) | `token_env: LOGGLY_TOKEN` | Resolved from `KeyManager` at plugin load time. Preferred for production. |

If both `<field>` and `<field>_env` exist (e.g., `token` and `token_env`), the direct value takes precedence. The `_env` suffix is stripped and the resolved value is injected under the base key name before passing to the factory.

### Example: Loggly Sink

```yaml
# workspace/plugins/sinks/loggly.yaml
name: loggly
enabled: true
min_level: warn
config:
  token: "your-loggly-customer-token"
  tag: openhive-prod
  batch_size: 100
```

### Example: Elasticsearch Sink

```yaml
# workspace/plugins/sinks/elasticsearch.yaml
name: elasticsearch
enabled: true
min_level: info
config:
  endpoint_env: ES_ENDPOINT         # vault-resolved
  api_key_env: ES_API_KEY           # vault-resolved
  index_prefix: openhive
  timeout_ms: 10000
```

### Hot-Reload Behavior

The `PluginManager` watches the `workspace/plugins/sinks/` directory:

- **File created/modified:** Plugin is (re)loaded with a 500ms debounce. The factory is called with the parsed YAML config. The returned `LogSink` is shape-validated (`write` and `close` must be functions) and registered with the Logger.
- **File deleted:** `close()` is called on the active sink and it is removed from the Logger.
- **`enabled: false` in YAML:** Treated as deletion (sink closed and removed).
- **Factory errors:** Logged to built-in sinks (SQLite + stdout). The plugin is skipped; other sinks are unaffected.

---

## Cross-References

| Topic | Page |
|---|---|
| System architecture and three-layer design | [[Architecture]] |
| Container infrastructure and config injection | [[Control-Plane]] |
| Logging architecture and sink system | [[Control-Plane]] |
| Self-developing integration lifecycle | [[Self-Developing-Integrations]] |
| Configurable safety nets (CON-01 through CON-12) | [[Design-Rules]] |
| MCP tool catalog and role-based access | [[MCP-Tools]] |
| Skill file format and authoring conventions | [[Skill-Standards]] |
