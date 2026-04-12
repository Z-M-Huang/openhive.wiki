# Skills

Skills are modular, reusable procedures. They define HOW to perform specific tasks, separated from the agent identity that uses them.

> This page covers skill files in detail. For the overall rule system, see [[Rules-Architecture]]. For agent identity definitions, see [[Subagents]].

---

## Skills vs Subagent Definitions

| Aspect | Subagent Definition (`subagents/*.md`) | Skill (`skills/*.md`) |
|---|---|---|
| Defines | WHO -- identity, personality, perspective | HOW -- step-by-step procedure |
| Contains | Role description, skill references, behavioral traits | Ordered steps, tool usage patterns, decision criteria |
| Reusability | One file per agent | One skill usable by many agents |
| Loaded by | Converted to AI SDK `tool()` definition at session creation | Discovered from disk continuously; the activated skill's markdown is loaded into the system prompt on demand |

## Skill File Layout

Skill files live in `.run/teams/{name}/skills/`, one markdown file per skill (e.g., `deploy.md`, `code-review.md`, `incident-response.md`).

## Who Can Use Skills

- **Orchestrators** can invoke skills directly when they handle a task themselves rather than delegating.
- **Subagents** reference skills in their definition. The skill content is loaded into the subagent's context.

This means a single `deploy.md` skill can be used by both the orchestrator (for simple deploys) and the `devops` subagent (for complex deploys requiring focused attention).

## Skill Definition Format

Each skill file starts with a heading `# Skill: {name}` and contains these sections:

| Section | Purpose |
|---|---|
| **Required Tools** | Plugin tools the skill needs (drives plugin loading) |
| **Purpose** | When to use this skill |
| **Steps** | Ordered, specific, actionable instructions |
| **Inputs** | What the skill needs to start |
| **Outputs** | What the skill produces |
| **Error Handling** | Recovery actions for failure conditions |

The `## Required Tools` section declares which plugin tools a skill needs. Only tools listed here are candidates for loading into the session's `activeTools`.

Final exposure is the intersection of:
- The skill's `## Required Tools` entries
- The team's `allowed_tools` rules, matched against the namespaced runtime key `{team_name}.{tool_name}`

Generic tasks (no active skill) still receive the normal non-plugin tool set permitted by `allowed_tools`; they simply omit plugin tools.

**Ad-hoc skill and tool loading:**
- Skills are loaded ad-hoc; inactive skills stay on disk and are not appended to the prompt
- When a skill is activated, its `## Required Tools` section drives plugin tool loading
- Plugin source files exist on disk regardless of skill references; lifecycle state and verification results persist separately in the SQLite `plugin_tools` table
- Deprecated or failed-verification tools remain on disk but are excluded from `activeTools`

**Tool declaration format:** The Required Tools section lists one tool per line: `{tool_name} — {description}`. Each tool name maps to a TypeScript file at `.run/teams/{name}/plugins/{tool_name}.ts` and a row in the SQLite `plugin_tools` table.

**Load behavior:**
- Skills without `## Required Tools` use built-in tools only
- Tools are loaded lazily when a skill is activated
- Tool names are namespaced: `{team_name}.{tool_name}`
- `allowed_tools` must allow the namespaced runtime key (`engineering.deploy_service` or `engineering.*`); bare `deploy_service` does not match
- Plugin files persist on disk; they're excluded from `activeTools` if no active skill declares them, if the allowlist does not match, or if the persisted metadata marks them deprecated/failed

Skill files remain in `.run/teams/{name}/skills/`. When a skill is activated, the loader appends that skill's markdown after the rule cascade; inactive skills are not injected into the prompt.

## Example Skills

**Deploy skill** — A deployment procedure that verifies prerequisites (tests passing, PR approved, no active deploys), executes the build and deploy steps in order, verifies the deployment via health checks, and includes rollback instructions if verification fails. Post-deploy, it logs the deployment via memory and notifies the parent team.

**Code review skill** — A pull request review procedure covering correctness, edge cases, test coverage, security, and style adherence. Distinguishes between blocking issues and suggestions. Outcomes are approve, request changes (with specific blockers listed), or escalate (for out-of-scope changes).

## System Skills

System-level skills ship in `system-rules/skills/` and are baked into the Docker image alongside system rules. They provide baseline procedures that every team can use without creating team-local copies.

Current system skills:
- `learning-cycle.md` — autonomous learning procedure (nightly discovery cycle)
- `reflection-cycle.md` — self-reflection procedure (evidence-based self-assessment)

### Skill Resolution Order

When a skill is activated, the loader resolves it using a two-step fallback:

1. **Team path** — `.run/teams/{name}/skills/{skill}.md`
2. **System path** — `system-rules/skills/{skill}.md`
3. If neither exists, the skill is not loaded (returns null)

A team can override a system skill by creating a file with the same name in its own `skills/` directory. The team-level copy takes precedence.

## Initial Skill Creation (Bootstrap)

When a team is first spawned, system skills are already available via the fallback resolution described above. The team can also create its own skills during the bootstrap process:

1. The auto-queued bootstrap task instructs the team to read its init context and credentials
2. Based on its purpose and scope, the team creates skill files tailored to its tasks
3. For example, an operations team monitoring Loggly might create:
   - `skills/check-logs.md` — procedure for querying the Loggly API
   - `skills/generate-report.md` — procedure for creating status reports
   - `skills/alert-check.md` — procedure for detecting anomalies

During bootstrap, teams can also use `search_skill_repository` to search the Vercel skills ecosystem for relevant patterns, using existing skills as starting points rather than generating everything from scratch. See [[Skill-Repository]].

---

## Skill + Plugin Workflow

Skills and plugin tools serve complementary roles:

| Layer | Role | Examples |
|---|---|---|
| **Plugin tools** | Executable logic — API calls, data parsing, transformations | `fetch_logs`, `classify_entries`, `parse_metrics` |
| **Skills** | Orchestration — wire plugins together, interpret output, decide next actions | `monitoring-check.md`, `incident-response.md` |

Plugin tools do the mechanical work. Skills provide the judgment and sequencing that ties the mechanical work into a coherent procedure.

### 3-Step Creation Workflow

1. **Search skills.sh** — call `search_skill_repository` to find existing skills matching the desired capability. Use matches >=60% as starting points.
2. **Extract/create plugins** — identify the executable operations the skill needs (API calls, parsers, classifiers). Register each as a plugin tool via `register_plugin_tool({ tool_name, source_code })`.
3. **Create skill** — write the skill markdown to `skills/{name}.md`, listing the plugin tools in `## Required Tools` and defining the orchestration steps.

### Example: Monitoring Skill

A monitoring skill declares its required plugin tools (e.g., log fetcher and entry classifier), then orchestrates them in sequence — fetching logs, checking for the empty case (early exit), classifying entries, escalating critical findings, and saving results to memory. The skill provides the judgment and sequencing; the plugins handle the mechanical API calls.

---

## Skill Evolution

Skills evolve independently from agent definitions. Changing a skill's steps does not require modifying any subagent that references it. This separation means:

- A single skill improvement benefits all agents that use it
- New agents can be created by combining existing skills
- Skills can be versioned and reviewed through the same governance process as other rules

## Skill Import Flow

When importing skills from skills.sh, the system follows a match-based decision flow:

### Match Scenarios

| Confidence | Scenario | Action |
|------------|----------|--------|
| ≥ 80% single | Exact match | Proceed to tool generation (AC-1) |
| ≥ 80% multiple | Multiple exact matches | Present all, require user selection (AC-4) |
| 60-79% | Partial match | Present with confidence %, offer "create from scratch" (AC-3) |
| < 60% | No match | Create from scratch using team context (AC-2) |

### Tool Generation

Imported skills generate TypeScript plugin tools from their scripts (or from the H1 action verb for scriptless skills). Generated tools are verified, written to `plugins/`, and declared in the skill's `## Required Tools` section.

For the complete tool generation flow, match decision tree, and scriptless skill handling, see [[Skill-Repository#Skill Adoption Flow]].

When creating skills, agents first search the Vercel skills ecosystem (skills.sh) for existing matches. Skills scoring ≥60% similarity to the desired capability are downloaded in Vercel SKILL.md format, then tailored by the LLM to OpenHive's skill format (Purpose, Steps, Inputs, Outputs, Error Handling) and the user's specific needs. The adapted skill is written to `skills/` like any locally created skill.

This leverages an ecosystem of 269+ reusable skills across 40+ coding agents without requiring a custom registry. When no match is found or skills.sh is unreachable, skills are created from scratch as described above.

For the full adoption flow, format conversion, trust signals, and the `search_skill_repository` tool, see [[Skill-Repository]].

---

## Performance Guidance

### Early-Exit Monitoring

Monitoring skills that run on schedule triggers should implement early-exit when no actionable data is found. When the external source returns zero warnings or errors, the skill should report a clean status without performing full LLM analysis — reducing execution time from ~72s to <5s for clean checks. Self-reflection cycles (see [[Self-Evolution#Self-Reflection]]) can detect consecutive clean checks and propose this optimization.

### Parallel Query Patterns

When a skill needs multiple independent data sources, prefer parallel queries over sequential chains:

- `memory_search` + `vault_get` can run concurrently (different stores)
- Multiple `query_team` calls for independent data should be issued simultaneously (e.g., "Query financial-news and stock-data simultaneously for independent data")
- `list_completed_tasks` + `memory_list` are independent reads

Include explicit parallel instructions in skill definitions when the data sources have no dependency between them.
