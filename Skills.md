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

```
.run/teams/engineering/skills/
├── deploy.md               # Step-by-step deployment procedure
├── code-review.md          # How to review a pull request
└── incident-response.md    # How to respond to a production incident
```

## Who Can Use Skills

- **Orchestrators** can invoke skills directly when they handle a task themselves rather than delegating.
- **Subagents** reference skills in their definition. The skill content is loaded into the subagent's context.

This means a single `deploy.md` skill can be used by both the orchestrator (for simple deploys) and the `devops` subagent (for complex deploys requiring focused attention).

## Skill Definition Format

Each skill `.md` file follows this structure:

```markdown
# Skill: {name}
## Required Tools
- {tool_name} — {brief description of what this tool provides}
## Purpose
{When to use this skill}
## Steps
1. {Step 1 — specific, actionable}
2. {Step 2}
3. {Step 3}
## Inputs
- {What the skill needs to start}
## Outputs
- {What the skill produces}
## Error Handling
- If {condition}: {what to do}
```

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

**Tool declaration format:**
```markdown
## Required Tools
- deploy_service — Deploys services to production environment
- analyze_logs — Parses and analyzes application logs
```

Each line specifies:
- `{tool_name}` — matches a TypeScript file at `.run/teams/{name}/plugins/{tool_name}.ts` and a SQLite `plugin_tools` row keyed by `(team_name, tool_name)`
- `{description}` — brief explanation of what the tool provides

**Load behavior:**
- Skills without `## Required Tools` use built-in tools only
- Tools are loaded lazily when a skill is activated
- Tool names are namespaced: `{team_name}.{tool_name}`
- `allowed_tools` must allow the namespaced runtime key (`engineering.deploy_service` or `engineering.*`); bare `deploy_service` does not match
- Plugin files persist on disk; they're excluded from `activeTools` if no active skill declares them, if the allowlist does not match, or if the persisted metadata marks them deprecated/failed

Skill files remain in `.run/teams/{name}/skills/`. When a skill is activated, the loader appends that skill's markdown after the rule cascade; inactive skills are not injected into the prompt.

## Example Skill: Deploy

```markdown
# Deploy Skill

Step-by-step procedure for deploying a service to production.

## Prerequisites

Before starting, verify:
- All tests pass on the target branch
- The branch has been approved in a pull request
- No other deploy is currently in progress (check deploy lock)

## Steps

1. **Pull latest code.**
   ```bash
   git checkout main && git pull origin main
   ```

2. **Run the test suite.**
   ```bash
   npm test
   ```
   If any test fails, STOP. Report the failure and do not proceed.

3. **Build the production artifact.**
   ```bash
   npm run build
   ```

4. **Run the deploy script.**
   ```bash
   ./scripts/deploy.sh production
   ```

5. **Verify deployment.**
   - Check the health endpoint: `curl https://api.example.com/health`
   - Confirm the version matches the deployed commit
   - Monitor error rates for 5 minutes

## Rollback

If verification fails:
1. Run `./scripts/deploy.sh rollback`
2. Verify the health endpoint returns the previous version
3. Escalate to parent with a summary of what went wrong

## Post-Deploy

- Update the deploy log via memory_save (type: decision)
- Notify the parent team that the deploy is complete
```

## Example Skill: Code Review

```markdown
# Code Review Skill

Procedure for reviewing a pull request.

## Review Checklist

For each file changed:

1. **Correctness.** Does the code do what the PR description says?
2. **Edge cases.** Are boundary conditions handled? Null checks? Empty arrays?
3. **Tests.** Are there tests for new behavior? Do existing tests still pass?
4. **Security.** Any hardcoded secrets? SQL injection risks? Unvalidated input?
5. **Style.** Does the code follow the team's code standards (see org-rules)?

## Providing Feedback

- Be specific. Reference file names and line numbers.
- Distinguish between blocking issues and suggestions.
- If the PR is good, say so briefly. Do not invent problems.

## Decision

- **Approve** if no blocking issues.
- **Request changes** if there are blocking issues. List each one clearly.
- **Escalate** if the PR touches areas outside your team's scope.
```

## Initial Skill Creation (Bootstrap)

When a team is first spawned, its `skills/` directory is empty. The team creates its own initial skills during the bootstrap process:

1. The auto-queued bootstrap task instructs the team to read its init context and credentials
2. Based on its purpose and scope, the team creates skill files tailored to its tasks
3. For example, an operations team monitoring Loggly might create:
   - `skills/check-logs.md` — procedure for querying the Loggly API
   - `skills/generate-report.md` — procedure for creating status reports
   - `skills/alert-check.md` — procedure for detecting anomalies

Skills are NOT pre-provisioned — the team generates them based on its configuration and purpose. This ensures skills are specific and relevant to the team's actual work.

During bootstrap, teams can also use `search_skill_repository` to search the Vercel skills ecosystem for relevant patterns, using existing skills as starting points rather than generating everything from scratch. See [[Skill-Repository]].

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
