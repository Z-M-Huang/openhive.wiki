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
| Loaded by | Converted to AI SDK `tool()` definition at session creation | Loaded into the system prompt at session start via `skill-loader.ts` |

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

Skill content is loaded into the team's `systemPrompt` at session creation (via `skill-loader.ts`). The loader reads all `*.md` files from `.run/teams/{name}/skills/` and appends them after the rule cascade.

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

## Skill Repository

When creating skills, agents first search the Vercel skills ecosystem (skills.sh) for existing matches. Skills scoring ≥60% similarity to the desired capability are downloaded in Vercel SKILL.md format, then tailored by the LLM to OpenHive's skill format (Purpose, Steps, Inputs, Outputs, Error Handling) and the user's specific needs. The adapted skill is written to `skills/` like any locally created skill.

This leverages an ecosystem of 269+ reusable skills across 40+ coding agents without requiring a custom registry. When no match is found or skills.sh is unreachable, skills are created from scratch as described above.

For the full adoption flow, format conversion, trust signals, and the `search_skill_repository` tool, see [[Skill-Repository]].
