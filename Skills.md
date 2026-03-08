# OpenHive - Skills

## What Skills Are

Skills are reusable capability definitions that teach agents how to perform specific tasks. Each skill is a [[Glossary#skillmd]] file containing YAML frontmatter (metadata) and a Markdown body (instructions). Skills specify which tools an agent can use and which model tier should be used for cost optimization.

Skills are **team-scoped** -- each team gets its own independent copies. Skills can be sourced from external registries but are never shared as live references between teams (see [[Design Rules#inv-08]]).

---

## Skill File Format

Each skill lives in its own subdirectory within the team workspace at `<workspace>/.claude/skills/<name>/SKILL.md`.

### Example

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

### Frontmatter Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Skill name (must be non-empty, matches directory name) |
| `description` | string | No | Short description of the skill's purpose |
| `model` | string | No | Model tier: `haiku`, `sonnet`, or `opus` |
| `allowed_tools` | string[] | No | List of tool names the agent can use with this skill |

### Parsing Rules

1. SKILL.md uses YAML frontmatter between `---` delimiters (same as agent files)
2. `name` must be a non-empty string
3. `model` / `model_tier` must be a valid tier: `haiku`, `sonnet`, or `opus`
4. YAML is parsed with `{ schema: 'core' }` to prevent code execution via custom tags
5. Content after the closing `---` is the skill body (instructions for the agent)

---

## Team-Scoped Isolation

Skills are stored as local copies per team (see [[Design Rules#inv-08]]). Each team's workspace contains its own skill files:

```
<workspace>/
  +-- .claude/
      +-- skills/
          +-- typescript-development/
          |   +-- SKILL.md
          +-- code-review/
          |   +-- SKILL.md
          +-- planning/
              +-- SKILL.md
```

Agent definitions in `team.yaml` reference skills by name. The orchestrator resolves the name to the corresponding `SKILL.md` file within the team's workspace:

```yaml
# In team.yaml
agents:
  - aid: "aid-dev1-a1b2c3d4"
    name: "developer-1"
    skills: ["typescript-development", "code-review"]
```

---

## Self-Evolving Behavior

Agents with `self_evolve: true` in their definition file proactively create and refine skills based on learned workflows:

1. **Creating skills:** Agent calls the `create_skill` built-in tool to write a new SKILL.md file
2. **Refining skills:** Agent calls the `refine_skill` built-in tool to read and update an existing skill definition
3. **Hot-reload:** The file watcher (chokidar) detects changes to skill files and reloads them without restart. A 500ms debounce prevents race conditions (see [[Design Rules#con-04]])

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

When `self_evolve` is enabled, the agent is encouraged to identify repeating patterns in its work and codify them as reusable skills. New skills are picked up immediately via [[Glossary#hot-reload]].

---

## External Registries

Skills can be installed from external registries or direct URLs via the `install_skill` built-in tool. Supported sources:

| Source | Description |
|--------|-------------|
| **ClawHub** | `https://clawhub.ai/skills` |
| **skills.sh** | `https://skills.sh/registry` |
| **Custom URLs** | Any URL hosting a SKILL.md file |
| **Direct URL** | Direct link to a specific skill definition |

Registry URLs are configured globally in `openhive.yaml`:

```yaml
skill_registries:
  - "https://clawhub.ai/skills"
  - "https://skills.sh/registry"
```

Each installation creates a **team-local copy** -- the skill is downloaded and written to the team's `<workspace>/.claude/skills/<name>/SKILL.md`. Skills are never shared live references between teams.

---

## Built-in Skills Scaffolding

The `main-assistant/` directory is a git-tracked static template baked into the Docker image. It contains the 28 built-in management tools as SKILL.md files under `main-assistant/.claude/skills/`. During team creation, these files are copied into the new team's workspace:

```
main-assistant/
  +-- CLAUDE.md                    # Main assistant system prompt
  +-- .claude/
      +-- settings.json
      +-- skills/
          +-- create-team/
          |   +-- SKILL.md
          +-- dispatch-task/
          |   +-- SKILL.md
          +-- ...                  # (28 skill directories total)
```

This ensures every team workspace starts with documentation for all available built-in tools. Teams can add additional skills via `create_skill` or `install_skill`.

---

## Directory Structure Summary

```
<workspace>/
  +-- .claude/
      +-- skills/
          +-- <skill-name>/
              +-- SKILL.md         # Skill definition (frontmatter + body)
```

---

## See Also

- [[Configuration Schemas#skill-definition-files]] -- TypeScript types and validation rules
- [[Core Interfaces#skillregistry]] -- interface for loading skills from external registries
- [[Built-in Tools]] -- the 28 built-in management tools (each documented as a SKILL.md)
- [[Architecture Decisions#decision-74]] -- self-evolving skills design
- [[Architecture Decisions#decision-75]] -- external skill registries
