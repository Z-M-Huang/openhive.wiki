# OpenHive - Configuration Schemas

## Overview

| File | Scope | Purpose | TypeScript Type |
|------|-------|---------|-----------------|
| `data/openhive.yaml` | Global | System settings, assistant, channels | `MasterConfig` |
| `data/providers.yaml` | Global | AI provider presets | `Record<string, Provider>` |
| `<workspace>/team.yaml` | Per-team | Team config (agents, MCP servers) | `Team` |
| `<workspace>/.claude/agents/<name>.md` | Per-agent | Agent definition (YAML frontmatter + content) | `AgentFileDefinition` |
| `<workspace>/.claude/skills/<name>/SKILL.md` | Per-skill | Skill definition (YAML frontmatter + body) | `Skill` |
| `<workspace>/.claude/settings.json` | Per-team | Allowed tools (scaffolded on team creation) | -- |

The `data/` directory contains **only** two files: `openhive.yaml` and `providers.yaml`. These are checked into version control.

All team configs, agent definitions, skill definitions, and workspace files live under `.run/workspace/` in a recursively nested directory structure (gitignored, scaffolded at runtime). See [Workspace Path Resolution](#workspace-path-resolution) for how paths are constructed.

---

## Config Resolution Flow

The following diagram shows how configuration is resolved from compiled defaults through to running containers. The root orchestrator merges all config sources, then distributes resolved config to each team container via WebSocket.

```mermaid
graph LR
    Defaults["Compiled Defaults\n(defaultMasterConfig)"]
    YAML["openhive.yaml +\nproviders.yaml"]
    Env["OPENHIVE_*\nenv vars"]
    Root["Root Orchestrator\nreads merged config"]
    Init["container_init\nWS message"]
    Container["Container receives:\n- team_config\n- agents\n- secrets\n- MCP servers"]
    Local["Container reads local:\n/app/workspace/team.yaml\n.claude/agents/*.md\n.claude/skills/*/SKILL.md"]

    Defaults -->|"overridden by"| YAML
    YAML -->|"overridden by"| Env
    Env --> Root
    Root -->|"on team creation"| Init
    Init --> Container
    Container --> Local
```

---

## Master Config (data/openhive.yaml)

This is the main process config. Contains system settings, assistant definition, top-level team lead agents, and channel configuration.

### TypeScript Types

```typescript
/** Holds the top-level system configuration. */
interface MasterConfig {
  system: SystemConfig;
  assistant: AssistantConfig;
  agents?: Agent[];
  channels: ChannelsConfig;
  triggers?: Trigger[];           // Global triggers (cron, webhooks, events)
  skill_registries?: string[];    // External skill registry URLs
}

/** Holds system-wide settings. */
interface SystemConfig {
  listen_address: string;
  data_dir: string;
  log_level: string;
  log_archive: ArchiveConfig;
  max_message_length: number;
  default_idle_timeout: string;
  event_bus_workers: number;
  portal_ws_max_connections: number;
  message_archive: ArchiveConfig;
}

/** Holds log / message archive settings. */
interface ArchiveConfig {
  enabled: boolean;
  max_entries: number;
  keep_copies: number;
  archive_dir: string;
}

/** Holds main assistant settings. */
interface AssistantConfig {
  name: string;
  aid: string;
  provider: string;
  model_tier: string;
  max_turns: number;
  timeout_minutes: number;
}

/** Holds messaging channel settings. */
interface ChannelsConfig {
  discord: ChannelConfig;
  whatsapp: ChannelConfig;
}

/** Holds settings for a single messaging channel. */
interface ChannelConfig {
  enabled: boolean;
  token?: string;
  channel_id?: string;
  store_path?: string;
}

/** Defines a trigger that creates tasks automatically. */
interface Trigger {
  name: string;
  type: 'cron' | 'webhook' | 'channel_event' | 'task_completion';
  enabled?: boolean;              // default true
  schedule?: string;              // cron expression (for type: cron)
  path?: string;                  // webhook URL path (for type: webhook)
  channel?: string;               // channel name (for type: channel_event)
  pattern?: string;               // message pattern (for type: channel_event)
  source_task_team?: string;      // team slug (for type: task_completion)
  target_team: string;            // team to dispatch task to
  task: TriggerTask;
}

/** Defines the task payload created by a trigger. */
interface TriggerTask {
  title: string;
  prompt: string;                 // supports {{payload}} template for webhooks
  priority?: number;
}
```

### YAML Example

```yaml
# data/openhive.yaml

system:
  listen_address: "0.0.0.0:8080"
  data_dir: data
  log_level: debug                           # debug | info | warn | error
  log_archive:
    enabled: true
    max_entries: 100000
    keep_copies: 5
    archive_dir: /app/workspace/archives
  max_message_length: 0                      # 0 = no limit
  default_idle_timeout: ""                   # e.g. "30m"
  event_bus_workers: 0                       # 0 = default
  portal_ws_max_connections: 0               # 0 = default
  message_archive:
    enabled: false
    max_entries: 0
    keep_copies: 0
    archive_dir: ""

assistant:
  name: "OpenHive Assistant"                 # assistant display name
  aid: "aid-main-001"                        # Agent ID (globally unique)
  provider: "default"                        # references a provider preset in providers.yaml
  model_tier: "opus"                         # haiku | sonnet | opus
  max_turns: 50                              # safety cap
  timeout_minutes: 10                        # default timeout per task

# Top-level agents run in the master container alongside the assistant.
# These are team leads for root-level teams. Created dynamically by the assistant.
# Starts empty -- populated as the assistant creates teams.
agents:
  - aid: "aid-weatherbot-21d753e6"
    name: "WeatherBot"
    leads_team: "weather-team"               # team slug this agent leads

channels:
  discord:
    enabled: true
    token: "<discord-bot-token>"             # auto-encrypted with enc: prefix when KeyManager is unlocked
    channel_id: "1477311706873987184"
  whatsapp:
    enabled: false
    store_path: data/whatsapp
```

### Compiled Defaults

The `defaultMasterConfig()` function provides built-in defaults that are overridden by the YAML file:

```typescript
{
  system: {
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
    whatsapp: { enabled: false },
  },
}
```

### Validation Rules (validateMasterConfig)

- `system.listen_address` -- cannot be empty
- `system.data_dir` -- cannot be empty
- `system.log_level` -- must be a valid `LogLevel` (`debug | info | warn | error`)
- `assistant.name` -- cannot be empty
- `assistant.aid` -- must match `aid-xxx-xxx` format (if non-empty)
- `assistant.provider` -- cannot be empty
- `assistant.model_tier` -- must be a valid `ModelTier` (`haiku | sonnet | opus`) (if non-empty)
- Each agent in `agents` -- passes `validateAgent` (AID format, name non-empty)
- Channel tokens -- auto-encrypted when KeyManager is unlocked, warned when plaintext

---

## Provider Presets (data/providers.yaml)

Global AI provider presets. Agents reference presets by name. The file contains a map keyed by provider name.

### TypeScript Type

```typescript
/** Represents an AI provider configuration. */
interface Provider {
  name: string;
  type: string;                  // "oauth" | "anthropic_direct"
  base_url?: string;
  api_key?: string;
  oauth_token?: string;
  models?: Record<string, string>;
}
```

### YAML Example

```yaml
# data/providers.yaml

providers:
  default:
    type: oauth
    oauth_token: "<claude-code-oauth-token>"
    models:
      haiku: claude-haiku-4-5-20251001
      sonnet: claude-sonnet-4-6
      opus: claude-opus-4-6

  anthropic-api:
    type: anthropic_direct
    api_key: "<anthropic-api-key>"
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

### File Format

The YAML file has a top-level `providers` key containing a map. Each key in the map is the provider name. On load, the backend sets `provider.name = key` and validates via `validateProvider`.

### Validation Rules (validateProviders)

- At least one provider must be defined
- Each provider:
  - `name` -- cannot be empty (set from map key)
  - `type` -- must be `oauth` or `anthropic_direct`
  - If `type: oauth` -- `oauth_token` is required
  - If `type: anthropic_direct` -- `api_key` is required

### OAuth Runtime Mapping

The container orchestrator sets environment variables based on provider type:

| Provider Type | Environment Variables Set |
|---------------|--------------------------|
| `oauth` | `CLAUDE_CODE_OAUTH_TOKEN=<oauth_token>` |
| `anthropic_direct` | `ANTHROPIC_API_KEY=<api_key>`, `ANTHROPIC_BASE_URL=<base_url>` |

---

## Team Config (\<workspace\>/team.yaml)

Each team has its own config file stored in the team's workspace directory. The team's **leader is NOT in this team's agents list** -- the leader lives in the parent container and is defined in the parent's config.

**Location:**
- On the host: `<team-workspace>/team.yaml` (e.g., `.run/workspace/teams/backend-team/team.yaml`)
- Inside the container: `/app/workspace/team.yaml` (fixed path, every container)

### TypeScript Type

```typescript
/** Represents a team of agents running in a Docker container. */
interface Team {
  tid: string;
  slug: string;
  parent_slug?: string;
  leader_aid: string;
  children?: string[];
  agents?: Agent[];
  mcp_servers?: MCPServer[];
  env_vars?: Record<string, string>;
  container_config?: ContainerConfig;
  triggers?: Trigger[];           // Team-scoped triggers
}

/** Represents a Claude Agent SDK instance. */
interface Agent {
  aid: string;
  name: string;
  provider?: string;
  model_tier?: string;
  skills?: string[];
  max_turns?: number;
  timeout_minutes?: number;
  leads_team?: string;
  proactive_interval_minutes?: number;  // Proactive check interval (0=disabled, default 30)
}

/** Represents an MCP server configuration. */
interface MCPServer {
  name: string;
  command: string;
  args?: string[];
  env?: Record<string, string>;
}

/** Holds per-container Docker configuration. */
interface ContainerConfig {
  max_memory?: string;
  max_old_space?: number;
  idle_timeout?: string;
  env?: Record<string, string>;
  name?: string;           // set at runtime
  image_name?: string;     // set at runtime
}
```

### YAML Example

```yaml
# .run/workspace/teams/backend-team/team.yaml
# Inside the container: /app/workspace/team.yaml

tid: "tid-backend-a1b2c3d4"                 # system-generated unique Team ID
slug: backend-team                           # matches directory name (canonical identity)
parent_slug: ""                              # parent team slug (empty for root teams)
leader_aid: "aid-backendmgr-f8e7d6c5"        # AID of lead agent (lives in PARENT container)

# ONLY member agents listed here. Leader is NOT in this list.
agents:
  - aid: "aid-backenddev1-a1b2c3d4"
    name: "backend-dev-1"
    provider: "default"                      # references a provider preset in providers.yaml
    model_tier: "sonnet"                     # haiku | sonnet | opus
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
    leads_team: "database-team"              # this member ALSO leads a child team

# Skills are defined exclusively as .claude/skills/<name>/SKILL.md files
# in the team workspace (per Decision 51). No inline skills in team.yaml.

mcp_servers:                                 # 3rd-party MCP servers (started in container)
  - name: "github"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_TOKEN: "{secrets.GITHUB_TOKEN}" # template syntax -- resolved at runtime

children:
  - "database-team"

env_vars:
  PROJECT_ROOT: "/workspace/project"

container_config:
  max_memory: "1024m"
  idle_timeout: "30m"
```

### Team Naming Model

Teams have three identifiers:

| Identifier | Source | Example | Used In |
|-----------|--------|---------|---------|
| **Slug** | Directory name | `backend-team` | Config files (`parent_slug`, `leads_team`, `children`), file paths, Docker container name |
| **Display name** | Auto-derived from slug | `Backend Team` | UI, heartbeat messages, user-facing messages |
| **TID** | System-generated | `tid-backend-a1b2c3d4` | Wire protocol, database records, internal routing |

- The **slug** is the canonical identifier -- it's the directory name within the parent's `teams/` subdirectory
- The **display name** is auto-derived: replace hyphens with spaces, title case (e.g., `backend-team` -> `Backend Team`)
- No separate `name` field in `team.yaml` -- display name is always derived from slug
- Config files reference teams by slug: `parent_slug: "engineering"`, `leads_team: "backend-team"`, `children: ["api-team"]`
- Wire protocol uses TID: `tid` field in WebSocket messages
- Reserved slugs that cannot be used: `main`, `admin`, `system`, `root`, `openhive`

### Slug Validation Rules

- Cannot be empty
- Maximum 63 characters
- Must not contain `..` (path traversal)
- Must not contain `/` or `\` (path separators)
- Must match `^[a-z0-9]+(-[a-z0-9]+)*$` (lowercase kebab-case)

### Team Lead Model

The team lead is **always a member of the parent team**, not the child team. Workspaces are recursively nested -- each team's workspace contains its children's workspaces under `teams/`:

```
openhive.yaml:
  assistant: OpenHive Assistant (aid: aid-main-001)
  agents:
    - aid-backendmgr-f8e7d6c5 (backend-manager, leads_team: "backend-team")
    - aid-frontendmgr-a2b3c4d5 (frontend-manager, leads_team: "frontend-team")

.run/workspace/teams/backend-team/team.yaml:
  leader_aid: "aid-backendmgr-f8e7d6c5"     <-- references the parent agent
  agents:
    - aid-backenddev1-a1b2c3d4 (backend-dev-1)             <-- member only
    - aid-backenddev2-e5f6g7h8 (backend-dev-2)             <-- member only
    - aid-backenddev3-i9j0k1l2 (backend-dev-3, leads_team: "database-team")

.run/workspace/teams/backend-team/teams/database-team/team.yaml:
  leader_aid: "aid-backenddev3-i9j0k1l2"    <-- references the backend-team agent
  agents:
    - aid-dbdev1-m3n4o5p6 (db-dev-1)                      <-- member only
    - aid-dbdev2-q7r8s9t0 (db-dev-2)                      <-- member only
```

At runtime:
- **Master container**: Main Assistant + aid-backendmgr + aid-frontendmgr
- **Backend Team container**: aid-backenddev1 + aid-backenddev2 + aid-backenddev3
- **Database Team container**: aid-dbdev1 + aid-dbdev2

Each `container_init` includes exactly the agents from that team's `agents` list. Leaders are never sent to the child container.

### Skills (Not in team.yaml)

Skills are defined exclusively as `.claude/skills/<name>/SKILL.md` files in the team workspace (per Decision 51). The `skills` field was removed from `team.yaml` to prevent drift between inline definitions and filesystem files. See [Skill Definition Files](#skill-definition-files-workspaceclaudeskillsnameskillmd) for the file format.

### Validation Rules (validateTeam)

- `slug` -- must pass `validateSlug` (see rules above)
- `leader_aid` -- cannot be empty, must match `aid-xxx-xxx` format
- `tid` -- must match `tid-xxx-xxx` format (if non-empty)
- Agent AIDs must match `aid-xxx-xxx` format
- Agent names must be non-empty

---

## Workspace Path Resolution

Workspaces are **recursively nested** under `.run/workspace/`. Every team's workspace lives inside its parent's workspace under a `teams/` subdirectory. `.run/workspace/` is the root of the hierarchy.

### Path Construction

To find a team's workspace on the host, resolve its parent chain and build the nested path:

```
.run/workspace/                                               # root workspace
.run/workspace/teams/backend-team/                            # root-level team
.run/workspace/teams/backend-team/teams/database-team/        # child of backend-team
.run/workspace/teams/frontend-team/                           # another root-level team
.run/workspace/teams/frontend-team/teams/ui-components/       # child of frontend-team
```

See [[Docker and Containers#full-workspace-structure]] for the complete workspace layout.

### Inside a Container

Every container mounts its workspace at the fixed path `/app/workspace`. The container has no knowledge of the host path hierarchy. Child team workspaces are visible under `/app/workspace/teams/`:

```
/app/workspace/                        # this team's workspace root
/app/workspace/team.yaml               # this team's config
/app/workspace/.claude/                 # agent defs, skills, settings
/app/workspace/teams/                   # child team workspaces
/app/workspace/teams/database-team/    # child team workspace (if any)
/app/workspace/work/tasks/             # task-scoped working directories
```

### Container User

Containers run as the `node` user (UID 1000) with `sudo` NOPASSWD configured. The Claude Agent SDK requires non-root execution.

### File Visibility

Because workspaces are physically nested, a parent workspace contains all descendant workspaces. A parent container (with `/app/workspace` mounted to its host workspace) can see all child team files under `teams/`. This provides natural file visibility without any special file-sharing mechanism.

### Deletion Cascade

Deleting a team workspace is physical: `rm -rf` on the parent workspace removes all descendant workspaces. This is intentional -- when a team is deleted, all its children are cleaned up automatically.

See [[Agent Memory]] for the memory system architecture.

### Full Workspace Structure

```
.run/workspace/
  +-- team.yaml                            # root team config (if applicable)
  +-- memory/                              # agent memory (per-agent subdirectories)
  |   +-- aid-backenddev1-a1b2c3d4/
  |   |   +-- MEMORY.md                   # curated long-term memory
  |   |   +-- 2026-03-07.md               # daily log
  |   +-- aid-backenddev2-e5f6g7h8/
  |       +-- MEMORY.md
  +-- .claude/
  |   +-- settings.json                    # allowed tools
  |   +-- agents/
  |   |   +-- backend-manager.md           # agent definition (team lead for backend-team)
  |   |   +-- frontend-manager.md          # agent definition (team lead for frontend-team)
  |   +-- skills/
  |       +-- planning/
  |           +-- SKILL.md
  +-- teams/
  |   +-- backend-team/
  |   |   +-- team.yaml                    # backend team config
  |   |   +-- .claude/
  |   |   |   +-- settings.json
  |   |   |   +-- agents/
  |   |   |   |   +-- backend-dev-1.md
  |   |   |   |   +-- backend-dev-2.md
  |   |   |   |   +-- backend-dev-3.md     # also leads database-team
  |   |   |   +-- skills/
  |   |   |       +-- typescript-development/
  |   |   |       |   +-- SKILL.md
  |   |   |       +-- code-review/
  |   |   |           +-- SKILL.md
  |   |   +-- teams/
  |   |   |   +-- database-team/
  |   |   |       +-- team.yaml            # database team config
  |   |   |       +-- .claude/
  |   |   |           +-- settings.json
  |   |   |           +-- agents/
  |   |   |               +-- db-dev-1.md
  |   |   |               +-- db-dev-2.md
  |   |   +-- work/
  |   |       +-- tasks/
  |   +-- frontend-team/
  |       +-- team.yaml
  |       +-- .claude/
  |       +-- teams/
  |       +-- work/
  +-- work/
      +-- tasks/
```

---

## Agent Definition Files (\<workspace\>/.claude/agents/\<name\>.md)

Each agent is defined by a single Markdown file with YAML frontmatter in the team workspace. Agent definitions live in the team's workspace under `.claude/agents/`.

### TypeScript Type

```typescript
/** Parsed representation of a .claude/agents/<name>.md file. */
interface AgentFileDefinition {
  /** Agent display name (required, non-empty). */
  name: string;
  /** Role description for the agent (required, non-empty). */
  description: string;
  /** Model tier or model name (optional). */
  model?: string;
  /** List of allowed tool names (optional). */
  tools?: string[];
  /** Encourage autonomous skill creation and refinement (optional). */
  self_evolve?: boolean;
}
```

### File Format

```markdown
---
name: backend-dev-1
description: "Backend TypeScript developer specializing in Fastify APIs and Drizzle ORM"
model: sonnet
tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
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

### Parsing Rules

1. File must start with `---` (YAML frontmatter delimiter)
2. Frontmatter must be terminated by a second `---` on its own line
3. YAML is parsed with `{ schema: 'core' }` to prevent code execution via custom tags (`!!js/function`, etc.)
4. Any unresolved-tag warnings are treated as errors
5. Required fields: `name` (non-empty string), `description` (non-empty string)
6. Optional fields: `model` (string), `tools` (array of strings)
7. Free-form content after the closing `---` is optional

### Directory Structure

```
<workspace>/
  +-- .claude/
      +-- agents/
          +-- backend-dev-1.md       # agent definition
          +-- backend-dev-2.md       # agent definition
          +-- backend-dev-3.md       # agent definition
```

---

## Skill Definition Files (\<workspace\>/.claude/skills/\<name\>/SKILL.md)

See [[Skills]] for the skill system overview.

Each skill lives in its own subdirectory within the team workspace. Skills specify a model tier that determines which model the agent uses for that skill.

### TypeScript Type

```typescript
/** Represents a skill assigned to an agent. */
interface Skill {
  name: string;
  description?: string;
  model_tier?: string;               // "haiku" | "sonnet" | "opus"
  tools?: string[];
  system_prompt_addition?: string;
}
```

### File Format

```markdown
---
name: typescript-development
description: TypeScript code development, testing, and debugging
model: sonnet
allowed_tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
---

Follow TypeScript strict mode conventions. Use vitest for testing.
Always run `npx vitest run` after making changes.
When writing tests, use interface-based test doubles -- no mocking libraries.
```

### Directory Structure

```
<workspace>/
  +-- .claude/
      +-- skills/
          +-- typescript-development/
          |   +-- SKILL.md
          +-- code-review/
              +-- SKILL.md
```

### Parsing Rules

1. SKILL.md uses YAML frontmatter between `---` delimiters (same as agent files)
2. `name` must be a non-empty string
3. `model` / `model_tier` must be a valid tier: `haiku`, `sonnet`, or `opus`
4. Content after the closing `---` is the skill body (instructions for the agent)

---

## Trigger Configuration Examples

See [[Trigger System]] for trigger architecture and behavior.

### Global Triggers (openhive.yaml)

```yaml
# Global triggers (in openhive.yaml)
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

# External skill registries
skill_registries:
  - "https://clawhub.ai/skills"
  - "https://skills.sh/registry"
```

### Agent with Proactive Interval (team.yaml)

See [[Proactive Behavior]] for the proactive check system.

```yaml
# In team.yaml agents list
agents:
  - aid: "aid-emailbot-abc12345"
    name: "email-monitor"
    provider: "default"
    model_tier: "sonnet"
    proactive_interval_minutes: 15    # check every 15 minutes
    skills: ["email-triage"]
```

### Agent File with Self-Evolve (.claude/agents/email-monitor.md)

```markdown
---
name: email-monitor
description: "Monitors email inbox and triages messages"
model: sonnet
self_evolve: true
tools:
  - Read
  - Write
  - Bash
---
```

---

## Provider Model Tier Mapping

Provider presets define a model mapping for each tier. The container orchestrator sets the correct environment variables per agent SDK instance based on the resolved provider config:

```
Provider preset (from providers.yaml):
  models:
    haiku: "claude-haiku-4-5-20251001"
    sonnet: "claude-sonnet-4-6"
    opus: "claude-opus-4-6"

-> Sets per SDK instance:
  ANTHROPIC_DEFAULT_HAIKU_MODEL=claude-haiku-4-5-20251001
  ANTHROPIC_DEFAULT_SONNET_MODEL=claude-sonnet-4-6
  ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-6

-> Agent's model_tier selects which becomes the default:
  model_tier: "sonnet"  ->  ANTHROPIC_DEFAULT_MODEL=claude-sonnet-4-6
```

This allows non-Anthropic models via compatible API proxies (e.g., MiniMax-M2.5 served at an Anthropic-compatible endpoint).

---

## MCP Env Template Syntax

Config files use template syntax for secret references in MCP server environment variables:

```yaml
mcp_servers:
  - name: "github"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_TOKEN: "{secrets.GITHUB_TOKEN}"      # resolved at runtime from container_init secrets
```

The `{secrets.KEY}` pattern is resolved by the backend when preparing the `container_init` message.

---

## Settings File (\<workspace\>/.claude/settings.json)

Scaffolded on team creation. Contains allowed tools configuration for the Claude Agent SDK:

```json
{
  "allowedTools": []
}
```

---

## Config Precedence

```
Compiled defaults (defaultMasterConfig)
    | overridden by
openhive.yaml / providers.yaml values
    | overridden by
OPENHIVE_* environment variables
```

Environment variable mapping:
- `OPENHIVE_SYSTEM_LISTEN_ADDRESS` -> `system.listen_address`
- `OPENHIVE_DATA_DIR` -> `system.data_dir`
- `OPENHIVE_RUN_DIR` -> runtime state directory
- `OPENHIVE_MASTER_KEY` -> master encryption key
- `OPENHIVE_LOG_LEVEL` -> `system.log_level`

---

See [[Design Rules]] for system limits.

## Validation Summary

### Startup Validation
- `providers.yaml` must exist and have at least one provider with valid credentials
- `openhive.yaml` must be a valid MasterConfig
- If validation fails: clear error message telling user what to configure

### Master Config (validateMasterConfig)
- `system.listen_address` required, non-empty
- `system.data_dir` required, non-empty
- `system.log_level` must be a valid LogLevel
- `assistant.name` required, non-empty
- `assistant.aid` must match `aid-xxx-xxx` format
- `assistant.provider` required, non-empty
- `assistant.model_tier` must be a valid ModelTier
- Each agent passes `validateAgent`

### Provider Presets (validateProviders)
- At least one provider must be defined
- `type` must be `oauth` or `anthropic_direct`
- `oauth` requires `oauth_token`
- `anthropic_direct` requires `api_key`

### Team Config (validateTeam)
- `slug` must pass validateSlug (kebab-case, max 63 chars, no traversal)
- `leader_aid` must be a valid AID
- `tid` must match `tid-xxx-xxx` format (if set)

### Agent (validateAgent)
- `aid` must match `aid-xxx-xxx` format
- `name` must be non-empty

### Agent Files (loadAgentFile)
- Must have YAML frontmatter (between `---` delimiters)
- `name` and `description` are required non-empty strings
- YAML parsed with core schema (no dangerous tags)
