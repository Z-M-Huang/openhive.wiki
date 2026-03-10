# Skill Standards

Skills are the primary abstraction in OpenHive's skill-centric v2 architecture. They encode the policies, behaviors, and playbooks that guide LLM decision-making at runtime. The core shift: **the LLM decides (guided by skills), code provides I/O + guardrails.** Skills encode policies; code enforces invariants. See [[Design-Rules]] INV-09 for the governing principle.

This page is the authoritative reference for skill format, authoring conventions, categories, memory support, and lifecycle.

---

## Skill Philosophy

In traditional agent platforms, behavior is hard-coded into application logic. OpenHive inverts this: behavioral decisions live in natural-language skill files that the LLM interprets at runtime, while deterministic TypeScript code handles I/O, validation, and safety boundaries.

This separation has three consequences:

1. **Evolving behavior does not require code changes.** Adding a capability means writing a SKILL.md file, not modifying TypeScript.
2. **The LLM applies judgment.** Skills describe *when* and *how* to act, but the LLM decides whether the current situation matches. This handles edge cases that rigid code cannot anticipate.
3. **Skills are portable.** A skill file works with any agent that has the right tools, regardless of team or container placement.

The boundary between skills and code follows a single rule: if it must *always* hold true regardless of context, it belongs in code (invariant). If it depends on judgment, context, or the specific situation, it belongs in a skill (policy). See [[Vision]] for the full decision framework.

---

## Skill Categories

Skills fall into five categories based on their purpose. An agent's effective behavior is the composition of all skills loaded into its context.

| Category | Purpose | Examples |
|----------|---------|----------|
| **Orchestration** | How to coordinate work across agents and teams | task-delegation, result-consolidation, workload-balancing |
| **Behavior** | How to act in specific situations | escalation, error-handling, tone, task-completion |
| **Self-Evolution** | How to improve over time | skill-authoring, memory-management, pattern-recognition |
| **Management** | How to manage teams and agents | team-creation, agent-onboarding, scope-definition |
| **Integration** | How to connect with external services | slack-notifications, github-webhooks, email-triage |

These categories are organizational guidance, not runtime enforcement. A single skill may span categories (e.g., an escalation skill involves both behavior and orchestration). The categories help authors place new skills and help agents discover relevant ones.

---

## Common Skills

Every container ships with a set of baseline skills at `/app/common/skills/`. These provide default behaviors available to all agents regardless of team membership.

### What Ships with Every Container

| Skill | Category | Purpose |
|-------|----------|---------|
| `escalation` | Behavior | When and how to escalate tasks up the chain of command |
| `memory-management` | Self-Evolution | How to create, update, and curate persistent memory |
| `health-report` | Behavior | How to report health status and respond to health checks |
| `task-completion` | Behavior | How to finalize tasks, report results, and handle cleanup |
| `integration-usage` | Integration | How to discover, configure, and invoke integrations |

### Loading and Isolation

Common skills are loaded from the Docker image at `/app/common/skills/`. They are read-only -- agents cannot modify them. They are not copied into workspaces; agents read them directly from the image path.

Team-specific skills override common skills through **full file shadowing**. If a team workspace contains a skill with the same directory name as a common skill, the team version takes complete precedence. There is no partial merge or field-level override.

#### Shadow Mechanics

The skill loader resolves skills in this order:

1. Check `<workspace>/.claude/skills/<name>/SKILL.md` (team-specific)
2. If not found, check `/app/common/skills/<name>/SKILL.md` (common)

A file at `<workspace>/.claude/skills/escalation/SKILL.md` shadows `/app/common/skills/escalation/SKILL.md` entirely. The common version is not loaded, not merged, not consulted. This gives teams full control over any default behavior while keeping the common baseline available for teams that do not need customization.

---

## Common Helper Scripts

The `/app/common/scripts/` directory contains small utility programs that skills reference for common I/O operations. These scripts handle recurring infrastructure tasks so that integration configs do not reinvent them.

| Script | Language | Purpose |
|--------|----------|---------|
| `send-email.py` | Python | Send email via SMTP with attachments |
| `http-client.ts` | TypeScript | Typed HTTP requests with timeout and retry |
| `parse-rss.py` | Python | Parse RSS/Atom feeds into structured data |
| `render-template.ts` | TypeScript | Render Mustache templates from data |
| `format-html-email.ts` | TypeScript | Convert markdown content to styled HTML email |

### How Skills Reference Scripts

Skills reference scripts by absolute path. The agent decides how to invoke them (typically via Bash tool). Example from an integration skill:

```markdown
## Sending Notifications

Use `/app/common/scripts/send-email.py` to send via SMTP:

```bash
python3 /app/common/scripts/send-email.py \
  --to "$RECIPIENT" \
  --subject "$SUBJECT" \
  --body "$BODY" \
  --html  # optional: format as HTML
```

The script reads SMTP credentials from environment variables
(SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS).
```

Scripts are read-only (part of the Docker image) and shared across all agents in a container. They contain no business logic -- they are pure I/O utilities.

---

## SKILL.md File Format

Each skill lives in its own subdirectory within a skills directory. The main file is always named `SKILL.md`.

### Directory Structure

```
my-skill/
+-- SKILL.md           # Main instructions (required, max ~500 lines)
+-- docs/
|   +-- api-reference.md
|   +-- architecture.md
+-- examples/
|   +-- sample-output.md
+-- scripts/
    +-- validate.sh
```

The `SKILL.md` file is the entry point. Supporting files in `docs/`, `examples/`, and `scripts/` subdirectories provide supplementary material that the LLM loads on demand. Always reference supporting files from the main `SKILL.md` so the LLM knows when and why to read them.

### Frontmatter Fields

SKILL.md uses YAML frontmatter between `---` delimiters. The frontmatter controls metadata, tool access, execution context, and invocation behavior.

```markdown
---
name: task-delegation
description: "How to decompose and delegate tasks to team members"
allowed-tools:
  - create_task
  - dispatch_subtask
  - get_task
  - send_message
model: sonnet
---

## When to Apply

Use this skill when you receive a task that requires multiple
distinct steps or involves work across different specializations.

## Steps

1. Analyze the task for independent sub-components.
2. Match each sub-component to the best-suited team member.
...
```

#### Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Skill identifier. Must match the directory name. Required. |
| `description` | string | When to trigger this skill. Recommended -- helps the LLM decide when to apply it. |
| `allowed-tools` | list | Tools the skill may use. Scopes the agent's tool access during skill execution. |
| `model` | string | Override the default model tier for this skill (haiku, sonnet, opus). |
| `context` | string | Set to `"fork"` for subagent execution (see Subagent Execution below). |
| `agent` | string | Agent name for subagent execution. Used with `context: fork`. |
| `disable-model-invocation` | boolean | Prevent the LLM from auto-triggering this skill. Only invocable via `/slash` command or explicit agent reference. |
| `user-invocable` | boolean | Allow the user to invoke this skill via `/command` syntax. |

#### String Substitutions

The following variables are available in SKILL.md content and are resolved at runtime:

| Variable | Resolves to |
|----------|-------------|
| `$ARGUMENTS` | Arguments passed when the skill is invoked |
| `${CLAUDE_SKILL_DIR}` | Absolute path to the skill's directory |
| `${CLAUDE_SESSION_ID}` | Current session identifier |

### Authoring Conventions

Follow these conventions when writing SKILL.md files:

1. **Max ~500 lines per SKILL.md.** Keep the main file focused and within LLM context window limits (see [[Design-Rules]] CON-12). Move detailed documentation to `docs/`, examples to `examples/`, and helper scripts to `scripts/`.

2. **Reference supporting files explicitly.** The LLM only knows about files you mention. Include lines like: "For API details, read `${CLAUDE_SKILL_DIR}/docs/api-reference.md`."

3. **Follow the Agent Skills open standard.** Align with Claude Code's skill conventions for compatibility and portability.

4. **Always reference official Claude Code skill documentation** before creating or modifying skills. The upstream format may evolve.

5. **One capability per skill.** A skill should cover a single domain. If a skill grows beyond 500 lines or covers two unrelated concerns, split it.

6. **Include trigger conditions.** The `description` field and the opening section of the body should make it clear *when* this skill applies.

7. **Show, do not just tell.** Include concrete examples of inputs, outputs, and decision points. The LLM performs better with examples than with abstract rules.

---

## Invocation Control

Skills support two mechanisms for controlling how they are triggered.

### Auto-Trigger (Default)

By default, the LLM reads all loaded skills and decides when each applies based on the current context. The `description` field guides this judgment. This is the normal mode for most skills.

### Disabling Auto-Trigger

Set `disable-model-invocation: true` to prevent the LLM from auto-triggering a skill. The skill is still loaded into context but will only execute when explicitly referenced by another agent or invoked via `/slash` command. Use this for skills that should only run on demand -- administrative tasks, destructive operations, or expensive multi-step processes.

### User-Invocable Skills

Set `user-invocable: true` to allow the user to invoke the skill directly via `/command` syntax (e.g., `/health-report`). This makes the skill behave like a CLI command. The `$ARGUMENTS` variable captures whatever the user types after the command name.

```markdown
---
name: health-report
description: "Generate a health status report for the current team"
user-invocable: true
allowed-tools:
  - get_health
  - inspect_topology
---

Generate a health report for the team.
Arguments: $ARGUMENTS (optional: "verbose" for detailed output)
```

---

## Subagent Execution

Skills can execute in an isolated subagent context by setting `context: fork`. This creates a separate Claude Agent SDK instance for the skill execution, preventing it from consuming the parent agent's context window or interfering with its state.

```markdown
---
name: deep-analysis
description: "Run deep code analysis in isolated context"
context: fork
agent: analyst
allowed-tools:
  - Read
  - Grep
  - Glob
---

Perform thorough analysis of the provided codebase section...
```

| Field | Effect |
|-------|--------|
| `context: fork` | Creates a new SDK instance. The skill runs in isolation. |
| `agent: <name>` | Specifies which agent definition (`.claude/agents/<name>.md`) the subagent uses. |

The subagent inherits the parent's workspace access but gets its own conversation context. Results are returned to the parent agent when the subagent completes.

---

## Skill Discovery and Registry

### Local Discovery

Skills are discovered from two locations:

1. **Workspace skills:** `<workspace>/.claude/skills/` -- team-specific skills, modifiable by agents with `self_evolve` capability.
2. **Common skills:** `/app/common/skills/` -- baseline skills shipped with every container, read-only.

The skill loader scans both directories at session start and builds a registry of available skills. Team-specific skills shadow common skills of the same name (see Shadow Mechanics above).

### External Registries

Skills can be installed from external registries or direct URLs. Supported sources:

| Source | Description |
|--------|-------------|
| **ClawHub** | `https://clawhub.ai/skills` |
| **skills.sh** | `https://skills.sh/registry` |
| **Custom URLs** | Any URL hosting a valid SKILL.md file |

Registry URLs are configured globally in `openhive.yaml`:

```yaml
skill_registries:
  - "https://clawhub.ai/skills"
  - "https://skills.sh/registry"
```

Each installation creates a **team-local copy**. The skill is downloaded and written to the team's `<workspace>/.claude/skills/<name>/SKILL.md`. Skills are never shared as live references between teams (see [[Design-Rules]] INV-08).

### Operations

| Operation | Description |
|-----------|-------------|
| `install` | Download a skill from a registry or URL into the team workspace |
| `search` | Query registries for skills matching a keyword or capability |
| `list` | List all skills available to the current agent (local + common) |

---

## Hot-Reload

Skills are re-read at session start and whenever a file change is detected. There is no agent or container restart required when a skill is added, modified, or removed.

The file watcher uses a 500ms debounce (see [[Design-Rules]] CON-04) to prevent race conditions from rapid successive writes. After the debounce window, the skill loader re-scans the affected directory and updates the in-memory registry.

This enables a tight feedback loop: an agent can author or modify a skill, and the change takes effect within seconds without any manual intervention.

---

## PROACTIVE.md Convention

Each agent can define proactive behaviors via a `PROACTIVE.md` file in its workspace. The control plane reads this file and dispatches `proactive_check` tasks at configurable intervals when the agent is idle.

### Format

```markdown
## Checks

### Check: Inbox Review
- **Condition:** Every 30 minutes
- **Action:** Review email inbox for new messages requiring triage
- **Skip-if-busy:** true

### Check: Stale Task Sweep
- **Condition:** Every 2 hours
- **Action:** Review assigned tasks for stale or blocked items
- **Skip-if-busy:** true
```

### How It Works

1. The control plane manages a per-agent timer based on the configured interval.
2. When the timer fires, it checks whether the agent is idle.
3. If idle, it reads the agent's `PROACTIVE.md` and dispatches a `proactive_check` task containing the check definitions.
4. The agent evaluates each check and creates follow-up tasks as needed.
5. If the agent is busy, the check is skipped (not queued) and logged as `proactive.skip`.

Each proactive task carries a `proactive_check_id` (date + agent AID) to prevent duplicate dispatches. Interval bounds: minimum 5 minutes, default 30 minutes, set to `0` to disable (see [[Design-Rules]] CON-07 and CON-08).

For the full proactive behavior flow, see [[Architecture]].

---

## Agent Memory as Skill Support

Agent memory complements the skill system by providing persistent context across tasks. Memory enables agents to learn from previous interactions, remember preferences, and build on past work.

### MEMORY.md Injection

On task start, the orchestrator reads the agent's `MEMORY.md` and prepends its content to the agent's system prompt. This gives the agent context from previous tasks without requiring explicit search.

```
Agent receives new task
  |
  v
Orchestrator reads <workspace>/memory/<agent-aid>/MEMORY.md
  |
  v
Content prepended to agent's system prompt
  |
  v
Agent begins task with full memory context
```

This injection is automatic. Agents do not need to call `recall_memory` to access curated memories. The curated memory serves as a persistent briefing at the start of every task.

### Two-Tier Storage

| Tier | Location | Purpose |
|------|----------|---------|
| **Workspace files** (source of truth) | `<workspace>/memory/<agent-aid>/` | Per-agent directories containing MEMORY.md and dated daily logs. Persist via bind-mount. |
| **SQLite index** (for search/analytics) | `agent_memories` table in root DB | Searchable index enabling cross-team queries. Root-only writes (see [[Design-Rules]] INV-04). |

Both tiers are written simultaneously when an agent calls `save_memory`.

### Memory Directory Structure

```
<workspace>/memory/
+-- aid-emailbot-abc12345/
|   +-- MEMORY.md            # Curated long-term memory (overwritten)
|   +-- 2026-03-09.md        # Daily log (append-only)
|   +-- 2026-03-08.md        # Previous daily log
+-- aid-socialbot-def67890/
    +-- MEMORY.md
    +-- 2026-03-09.md
```

| File | Mode | Description |
|------|------|-------------|
| `MEMORY.md` | Overwrite | Curated long-term memory. Overwritten when the agent calls `save_memory` with `memory_type: 'curated'`. |
| `YYYY-MM-DD.md` | Append | Daily log entries. New entries appended when the agent calls `save_memory` with `memory_type: 'daily'`. |

Memory is agent-scoped, not team-scoped (see [[Design-Rules]] INV-07). Multiple agents share a workspace but each has a separate memory directory.

### Memory Lifecycle

```
Agent executes task
  |
  v
Agent calls save_memory (pattern, preference, context)
  |
  v
Written to workspace file + SQLite index
  |
  v
Persists across container restarts (bind-mount)
  |
  v
Next task: orchestrator loads MEMORY.md into agent context
```

Over time, agents accumulate knowledge. Curated memories (MEMORY.md) represent distilled understanding. Daily logs provide chronological records of specific interactions. Agents manage their own memory through the `memory-management` common skill, which guides them on when to promote daily observations into curated memory and when to archive stale entries.

### Memory Operations

| Operation | Description |
|-----------|-------------|
| Create | Agent calls `save_memory` with new content |
| Update | Agent overwrites `MEMORY.md` with refined content |
| Archive | Agent moves outdated entries to daily logs or removes them from curated memory |
| Delete | Cascades with team/agent deletion (soft-delete in SQLite, filesystem removal in workspace) |

---

## Self-Evolving Behavior

Agents with self-evolution capability can author new skills or modify existing ones in their workspace. This enables the system to grow its capabilities organically based on observed patterns and needs.

### How It Works

1. **Pattern recognition.** During task execution, an agent identifies a repeating workflow or a gap in its skill set.
2. **Skill authoring.** The agent writes a new SKILL.md file to `<workspace>/.claude/skills/<name>/SKILL.md`.
3. **Hot-reload.** The file watcher detects the new file and loads it into the skill registry.
4. **Immediate availability.** The new skill is available for use in subsequent tasks without restart.

### Scope Isolation

Self-evolution is constrained by team-scoped isolation ([[Design-Rules]] INV-08). An agent can only modify skills within its own workspace. It cannot modify common skills (read-only, part of the Docker image) or skills in other teams' workspaces.

This means:

- A member agent in Team A can create skills in Team A's workspace.
- That skill is visible to all agents in Team A.
- Team B agents cannot see or modify Team A's skills.
- No agent can modify `/app/common/skills/`.

### External Registry Integration

Agents can search external registries for existing skills before authoring new ones. This prevents duplication and lets agents benefit from community-developed capabilities:

```
Agent identifies capability gap
  |
  v
Search registries (ClawHub, skills.sh)
  |
  v
Found? --> Install team-local copy
Not found? --> Author new SKILL.md
```

---

## Workspace Skill Layout

The complete skill layout within a team workspace:

```
<workspace>/
+-- .claude/
|   +-- skills/
|   |   +-- task-delegation/
|   |   |   +-- SKILL.md
|   |   +-- code-review/
|   |   |   +-- SKILL.md
|   |   |   +-- examples/
|   |   |       +-- review-checklist.md
|   |   +-- custom-escalation/        # Shadows common escalation skill
|   |       +-- SKILL.md
|   +-- agents/
|   |   +-- developer.md
|   |   +-- reviewer.md
|   +-- settings.json
+-- memory/
|   +-- aid-dev1-a1b2c3d4/
|   |   +-- MEMORY.md
|   |   +-- 2026-03-09.md
|   +-- aid-rev1-e5f6g7h8/
|       +-- MEMORY.md
+-- work/
    +-- tasks/
```

Agent definitions in `team.yaml` reference skills by name. The orchestrator resolves each name to the corresponding `SKILL.md` file within the team's workspace (or falls back to common skills):

```yaml
# In team.yaml
agents:
  - aid: "aid-dev1-a1b2c3d4"
    name: "developer-1"
    skills: ["task-delegation", "code-review", "custom-escalation"]
```

---

## Cross-References

| Topic | Page |
|---|---|
| Design philosophy and invariants-vs-policies framework | [[Vision]] |
| Agent-as-Feature composition model | [[Agent-as-Feature]] |
| Architecture overview and dispatch/escalation flows | [[Architecture]] |
| Design invariants and constraints | [[Design-Rules]] |
| MCP tool catalog (save_memory, recall_memory, etc.) | [[MCP-Tools]] |
| Self-developing integration pattern | [[Self-Developing-Integrations]] |
| Configuration file formats (team.yaml, openhive.yaml) | [[Configuration-Schemas]] |
