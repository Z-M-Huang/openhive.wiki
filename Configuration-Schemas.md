# OpenHive - Configuration Schemas

## Master Config (openhive.yaml)

This is the ONLY config for the main process. Contains system settings, assistant definition, top-level agents, and channel tokens.

```yaml
# openhive.yaml

system:
  server:
    host: "0.0.0.0"
    port: 8080
    cors_origins: ["http://localhost:5173"]
  docker:
    host: "unix:///var/run/docker.sock"
    network: "openhive-network"
    team_image: "openhive-team:latest"
  containers:
    default_memory_mb: 512
    default_cpu_quota: 50000           # 0.5 CPU
    idle_timeout_minutes: 30
    max_concurrent: 5
  workspaces:
    base_path: "./data/workspaces"     # nested workspace tree (see [[Architecture]])
  database:
    path: "./data/openhive.db"
  security:
    master_key_env: "OPENHIVE_MASTER_KEY"
  logging:
    level: "info"                      # debug | info | warn | error
    verbose_params: true               # log ALL action parameters
    archive:
      max_size_mb: 100                 # trigger archive when logs exceed
      keep_copies: 5                   # number of archive files to keep
      archive_path: "./data/archives"

assistant:
  name: "Hive"                         # assistant name / trigger word
  aid: "assistant-hive"                # Agent ID (globally unique)
  role_file: "assistant.role.md"       # role definition file (in data/ root)
  prompt_file: "assistant.prompt.md"   # system prompt file (in data/ root)
  provider: "default"                  # references a provider preset in providers.yaml
  model_tier: "sonnet"                 # haiku | sonnet | opus
  max_turns: 200                       # safety cap
  timeout_minutes: 30                  # default timeout per task

# Top-level agents run in the master container alongside the assistant.
# These are team leads for root-level teams. Created dynamically by the assistant.
# Starts empty — populated as the assistant creates teams.
agents:
  - aid: "agt-root-1"
    name: "backend-manager"
    role_file: "agents/backend-manager.role.md"
    prompt_file: "agents/backend-manager.prompt.md"
    provider: "default"                # references provider preset
    model_tier: "sonnet"
    max_turns: 200
    timeout_minutes: 30
    leads_team: "backend-team"         # team name this agent leads (resolved to TID at runtime)

  - aid: "agt-root-2"
    name: "frontend-manager"
    role_file: "agents/frontend-manager.role.md"
    prompt_file: "agents/frontend-manager.prompt.md"
    provider: "default"
    model_tier: "sonnet"
    max_turns: 200
    timeout_minutes: 30
    leads_team: "frontend-team"

channels:
  discord:
    enabled: false
    token_env: "DISCORD_BOT_TOKEN"
    trigger_pattern: "@Hive"
  whatsapp:
    enabled: false
    store_path: "./data/whatsapp"
    trigger_pattern: "@Hive"
    has_own_number: false
  # Extensible — add any channel adapter:
  # email:
  #   enabled: false
  #   imap_server: "imap.example.com"
  #   smtp_server: "smtp.example.com"
  #   trigger_pattern: "subject:Hive"
  # telegram:
  #   enabled: false
  #   bot_token_env: "TELEGRAM_BOT_TOKEN"
  #   trigger_pattern: "/hive"
```

## Provider Presets (data/providers.yaml)

Global AI provider presets, configurable from the React UI. Agents reference presets by name.

```yaml
# data/providers.yaml

providers:
  - name: "default"
    type: "oauth"                        # uses Claude Code subscription
    oauth_token_env: "CLAUDE_CODE_OAUTH_TOKEN"
    models:
      haiku: "claude-haiku-4-5-20251001"
      sonnet: "claude-sonnet-4-20250514"
      opus: "claude-opus-4-20250514"

  - name: "anthropic-api"
    type: "anthropic_direct"
    base_url: "https://api.anthropic.com"
    api_key_env: "ANTHROPIC_API_KEY"     # env var reference (preferred)
    api_key: ""                          # inline encrypted key (enc:base64...)
    models:
      haiku: "claude-haiku-4-5-20251001"
      sonnet: "claude-sonnet-4-20250514"
      opus: "claude-opus-4-20250514"

  # Example: non-Anthropic model via compatible proxy
  # - name: "minimax-proxy"
  #   type: "anthropic_direct"
  #   base_url: "https://minimax-proxy.example.com"
  #   api_key_env: "MINIMAX_API_KEY"
  #   models:
  #     haiku: "MiniMax-M2.5"
  #     sonnet: "MiniMax-M2.5"
  #     opus: "MiniMax-M2.5"
```

On first startup, Go validates that `providers.yaml` exists and has at least one provider with valid credentials. If validation fails, a clear console error tells the user what to configure.

## Team Config (team.yaml)

Each team has its own config file at `data/teams/<team-name>/team.yaml`. The team's **leader is NOT in this team's agents list** — the leader lives in the parent container and is defined in the parent's config.

```yaml
# data/teams/backend-team/team.yaml

tid: "tid-backend-123"                   # system-generated unique Team ID
parent: ""                               # parent team slug (empty for root teams under main assistant)
leader_aid: "agt-root-1"                # AID of the lead agent (lives in PARENT container)

skills:
  - "go_development"                     # references files in skills/ folder
  - "code_review"

# ONLY member agents listed here. Leader is NOT in this list.
# Leader is defined in the parent team's config (or openhive.yaml for root teams).
agents:
  - aid: "agt-001"                       # globally unique Agent ID
    name: "backend-dev-1"
    role_file: "agents/backend-dev-1.role.md"
    prompt_file: "agents/backend-dev-1.prompt.md"
    provider: "default"                  # references a provider preset in providers.yaml
    model_tier: "sonnet"                 # haiku | sonnet | opus (default: sonnet)
    max_turns: 200                       # safety cap
    timeout_minutes: 30                  # per-task timeout
    skills: ["go_development", "code_review"]

  - aid: "agt-002"
    name: "backend-dev-2"
    role_file: "agents/backend-dev-2.role.md"
    prompt_file: "agents/backend-dev-2.prompt.md"
    provider: "default"
    model_tier: "sonnet"
    max_turns: 200
    timeout_minutes: 30
    skills: ["go_development"]

  - aid: "agt-003"
    name: "backend-dev-3"
    role_file: "agents/backend-dev-3.role.md"
    prompt_file: "agents/backend-dev-3.prompt.md"
    provider: "default"
    model_tier: "sonnet"
    max_turns: 200
    timeout_minutes: 30
    skills: ["go_development"]
    leads_team: "database-team"          # this member ALSO leads the database team

mcp_servers:                             # 3rd-party MCP servers (started in container)
  - name: "github"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_TOKEN: "{secrets.GITHUB_TOKEN}"    # template syntax — resolved at runtime from container_init secrets
  - name: "postgres"
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-postgres"]
    env:
      DATABASE_URL: "{secrets.TEAM_DB_URL}"     # same template syntax as wire protocol

children:                                # child team names (reference other team dirs)
  - "api-team"
  - "database-team"

env_vars:                                # per-team environment variables
  PROJECT_ROOT: "/workspace/project"
  GO_VERSION: "1.22"

container:                               # optional per-team container overrides
  memory_mb: 1024
  cpu_quota: 100000
  additional_mounts:
    - host_path: "/path/to/project"
      container_path: "/workspace/project"
      readonly: true
```

### Team Naming Model

Teams have three identifiers:

| Identifier | Source | Example | Used In |
|-----------|--------|---------|---------|
| **Slug** | Directory name | `backend-team` | Config files (`parent`, `leads_team`, `children`), file paths, Docker container name |
| **Display name** | Auto-derived from slug | `Backend Team` | UI, heartbeat `team_name`, user-facing messages |
| **TID** | System-generated | `tid-backend-123` | Wire protocol, database records, internal routing |

- The **slug** is the canonical identifier — it's the directory name under `data/teams/`
- The **display name** is auto-derived: replace hyphens with spaces, title case (e.g., `backend-team` → `Backend Team`)
- No separate `name` field in `team.yaml` — display name is always derived from slug
- Config files reference teams by slug: `parent: "engineering"`, `leads_team: "backend-team"`, `children: ["api-team"]`
- Wire protocol uses TID: `tid` field in WebSocket messages

### Team Lead Model

The team lead is **always a member of the parent team**, not the child team:

```
openhive.yaml:
  assistant: Hive (aid: assistant-hive)
  agents:
    - agt-root-1 (backend-manager, leads_team: "backend-team")  ← LEADS backend-team
    - agt-root-2 (frontend-manager, leads_team: "frontend-team")

data/teams/backend-team/team.yaml:
  leader_aid: "agt-root-1"              ← references the parent agent
  agents:
    - agt-001 (backend-dev-1)           ← member only
    - agt-002 (backend-dev-2)           ← member only
    - agt-003 (backend-dev-3, leads_team: "database-team")  ← member + leads child team

data/teams/database-team/team.yaml:
  leader_aid: "agt-003"                 ← references the backend-team agent
  agents:
    - agt-004 (db-dev-1)               ← member only
    - agt-005 (db-dev-2)               ← member only
```

At runtime:
- **Master container**: Hive + agt-root-1 + agt-root-2
- **Backend Team container**: agt-001 + agt-002 + agt-003
- **Database Team container**: agt-004 + agt-005

Each `container_init` includes exactly the agents from that team's `agents` list. Leaders are never sent to the child container.

## Agent Definition Files

Agent role definitions and system prompts are stored in separate files because they can be thousands of lines long. File names include the agent name for readability.

**Team directory** (config only, NO workspace):
```
data/teams/backend-team/
├── team.yaml
├── agents/
│   ├── backend-dev-1.role.md      # role definition (scope, responsibilities, expertise)
│   ├── backend-dev-1.prompt.md    # system prompt (behavioral instructions)
│   ├── backend-dev-2.role.md
│   ├── backend-dev-2.prompt.md
│   ├── backend-dev-3.role.md
│   └── backend-dev-3.prompt.md
├── skills/
│   ├── go_development.yaml
│   └── code_review.yaml
└── CLAUDE.md                      # team memory
```

**Top-level agent files** (for root team leads, in data/ root):
```
data/
├── assistant.role.md              # main assistant role
├── assistant.prompt.md            # main assistant prompt
├── agents/                        # top-level team lead agent files
│   ├── backend-manager.role.md
│   ├── backend-manager.prompt.md
│   ├── frontend-manager.role.md
│   └── frontend-manager.prompt.md
├── providers.yaml                 # global provider presets
└── teams/                         # team configs (no workspace here)
    ├── backend-team/
    └── ...
```

**Workspaces** are separate (see [[Architecture]] Workspace Layout section):
```
data/workspaces/
└── main-assistant/                # nested workspace tree
    ├── work/tasks/...
    └── teams/
        ├── backend-team/work/tasks/...
        └── ...
```

The `role_file` and `prompt_file` fields in config are paths relative to their respective directory (team dir for team agents, `data/` root for top-level agents).

## Skills (per-team, in skills/ folder)

Skills are team-specific and stored in each team's `skills/` directory. Skills specify a **model tier** (haiku, sonnet, opus) that determines which model the agent uses for that skill.

```yaml
# data/teams/backend-team/skills/go_development.yaml

name: "go_development"
description: "Go code development, testing, and debugging"
model_tier: "sonnet"                   # haiku | sonnet | opus
tools: ["Read", "Write", "Edit", "Bash", "Glob", "Grep"]
system_prompt_addition: |
  Follow Go conventions. Use table-driven tests.
  Always run `go vet` and `golangci-lint` after changes.
```

```yaml
# data/teams/backend-team/skills/code_review.yaml

name: "code_review"
description: "Code analysis, review, and quality assessment"
model_tier: "haiku"                    # lighter model for review tasks
tools: ["Read", "Glob", "Grep"]
system_prompt_addition: |
  Review for correctness, security, performance, and maintainability.
  Provide specific file:line references.
```

### Skill Definition Format (for URL loading)

When loading skills from URLs, the expected format:

```yaml
# YAML format
name: "go-testing"
description: "Go test writing with TDD methodology"
model_tier: "sonnet"
tools: ["Read", "Write", "Edit", "Bash", "Glob", "Grep"]
system_prompt_addition: |
  When writing tests, always follow TDD: write the test first,
  verify it fails, then implement the minimum code to pass.
```

```json
{
  "name": "go-testing",
  "description": "Go test writing with TDD methodology",
  "model_tier": "sonnet",
  "tools": ["Read", "Write", "Edit", "Bash", "Glob", "Grep"],
  "system_prompt_addition": "When writing tests..."
}
```

Claude Code SKILL.md format is also supported (parsed from markdown).

## Provider Model Tier Mapping

Provider presets define a model mapping for each tier. The container orchestrator sets the correct environment variables per agent SDK instance based on the resolved provider config:

```
Provider preset (from providers.yaml):
  models:
    haiku: "claude-haiku-4-5-20251001"
    sonnet: "claude-sonnet-4-20250514"
    opus: "claude-opus-4-20250514"

→ Sets per SDK instance:
  ANTHROPIC_DEFAULT_HAIKU_MODEL=claude-haiku-4-5-20251001
  ANTHROPIC_DEFAULT_SONNET_MODEL=claude-sonnet-4-20250514
  ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-20250514

→ Agent's model_tier selects which becomes the default:
  model_tier: "sonnet"  →  ANTHROPIC_DEFAULT_MODEL=claude-sonnet-4-20250514
```

This allows non-Anthropic models via compatible API proxies (e.g., MiniMax-M2.5 served at an Anthropic-compatible endpoint).

## Validation Rules

### Startup Validation
- `providers.yaml` must exist and have at least one provider with valid credentials
- If credential validation fails: clear console error message telling user what to configure
- Required files: `openhive.yaml`, `data/providers.yaml`, `assistant.role.md`, `assistant.prompt.md`

### Master Config
- `system.server.port` must be 1-65535
- `system.containers.max_concurrent` must be >= 1
- `assistant.name` required, non-empty
- `assistant.aid` required, globally unique
- `assistant.role_file` and `assistant.prompt_file` must exist in `data/`
- `assistant.provider` must reference a valid provider preset name in `providers.yaml`
- Agent AIDs must be globally unique
- Agent `role_file` and `prompt_file` must exist in `data/`
- Agent `provider` must reference a valid provider preset
- Agent `leads_team` must reference an existing team name (if set)
- Channel tokens required only if channel is enabled

### Provider Presets
- Each provider `name` must be unique
- `type` must be one of: `anthropic_direct`, `oauth`
- If oauth: `oauth_token_env` required
- If not oauth: `api_key_env` or `api_key` required, `base_url` required
- `models` must define at least one tier

### Team Config
- `tid` required, globally unique
- Slug (directory name) must be unique across all teams, lowercase, hyphen-separated
- `leader_aid` must be a valid AID of an agent in the PARENT team's config (not this team's agents)
- Agent AIDs must be globally unique (checked against org chart)
- Agent names must be unique within the team
- Agent `role_file` and `prompt_file` must exist in the team directory
- Agent `provider` must reference a valid provider preset in `providers.yaml`
- Agent `skills` must reference skill file names in the team's `skills/` folder
- Agent `model_tier` must be one of: `haiku`, `sonnet`, `opus`
- Agent `timeout_minutes` must be > 0
- `parent` must reference an existing team name (or be empty for root)
- `children` entries must reference existing team directories
- No circular parent-child references
- If agent has `leads_team`, that team must exist and its `leader_aid` must match this agent's AID

## Config Precedence

```
Compiled defaults
    ↓ overridden by
openhive.yaml / providers.yaml values
    ↓ overridden by
OPENHIVE_* environment variables
```

Environment variable mapping:
- `OPENHIVE_PORT` → `system.server.port`
- `OPENHIVE_DB_PATH` → `system.database.path`
- `OPENHIVE_MASTER_KEY` → master encryption key
- `OPENHIVE_LOG_LEVEL` → `system.logging.level`
- `OPENHIVE_DOCKER_HOST` → `system.docker.host`
