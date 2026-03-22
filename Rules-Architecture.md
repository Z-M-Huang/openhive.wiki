# Rules Architecture

Rules are the primary mechanism for defining and evolving agent behavior in OpenHive v3. Code enforces invariants (workspace boundaries, secret scoping, communication paths). Rules define everything else: what agents do, how they make decisions, what policies they follow, and how they improve over time.

**Core principle:** If behavior can be expressed as a rule, it is a rule -- not code.

---

## Table of Contents

- [Rule Philosophy](#rule-philosophy)
- [Rule Types](#rule-types)
- [Rule Cascade](#rule-cascade)
- [Rule File Format](#rule-file-format)
- [Skills](#skills)
- [Subagent Definitions](#subagent-definitions)
- [Rule Governance](#rule-governance)
- [Self-Evolution](#self-evolution)
- [SDK Capability Reference Rule](#sdk-capability-reference-rule)

---

## Rule Philosophy

Rules exist because code is expensive to change and easy to get wrong. A markdown rule can be edited, reviewed, and deployed in minutes. A code change requires testing, building, and restarting the container.

The division of responsibility:

| Layer | Responsibility | Examples |
|---|---|---|
| **Rules (markdown)** | Behavior, policy, judgment, procedures | "Escalate incidents within 5 minutes", "Review all PRs before merge", "Use deploy skill for releases" |
| **Code (TypeScript)** | Invariants, enforcement, I/O | Workspace boundary hooks, secret resolution, channel adapters, Org MCP tool validation |

Rules are loaded into agent sessions as part of the `systemPrompt`. They are the agent's instructions -- the agent follows them because they are part of its prompt, not because code forces compliance. Code-enforced invariants exist as a safety net for properties that must never be violated regardless of what rules say (e.g., a team cannot access another team's secrets even if a rule tells it to).

### When to Use Rules vs Code

**Use a rule when:**
- The behavior should be easy to change without redeployment
- Different teams may need different versions of the behavior
- The behavior requires judgment, not mechanical enforcement
- You want agents to be able to propose improvements

**Use code when:**
- Violation would compromise security or data integrity
- The check must be mechanically enforced (no judgment)
- The behavior is structural (session lifecycle, message routing)
- Failure must result in a hard block, not a soft guideline

---

## Rule Types

### Global Rules

**Location:** `/data/rules/global/*.md`

Apply to every agent in the system. All `.md` files in the directory are loaded. These define organization-wide policies that no team can override.

Global rules are admin-managed. Agents cannot modify them without admin approval.

```
/data/rules/global/
├── ethics.md               # Behavioral constraints for all agents
├── sdk-capabilities.md     # What the SDK provides out of the box
└── escalation-policy.md    # When and how to escalate
```

### Org Rules

**Location:** `/data/teams/{name}/org-rules/*.md` (or `/data/main/org-rules/*.md` for the main agent)

Cascade to the current team AND all sub-teams at any depth. All `.md` files in the directory are loaded. A team's org-rules are inherited by every descendant in its subtree.

Use org-rules for policies that a parent team wants to impose on its entire branch of the hierarchy.

```
/data/teams/engineering/org-rules/
├── code-standards.md       # All engineering sub-teams follow these standards
└── testing-policy.md       # All engineering sub-teams must test before delivering
```

If the `frontend` team is a child of `engineering`, it inherits `code-standards.md` and `testing-policy.md` automatically.

### Team Rules

**Location:** `/data/teams/{name}/team-rules/*.md`

Apply only to the current team. All `.md` files in the directory are loaded. These do not cascade to children.

Use team-rules for behavior specific to one team that should not affect its sub-teams.

```
/data/teams/frontend/team-rules/
├── component-patterns.md   # React component conventions (frontend only)
└── accessibility.md        # Accessibility requirements (frontend only)
```

---

## Rule Cascade

The Org MCP Server builds the `systemPrompt` at team spawn time by walking the hierarchy from the root to the target team. Rules are concatenated in order, with later rules appearing after earlier ones in the prompt.

### Loading Order

```
1. /data/rules/global/*.md              Global rules (everyone)
2. /data/main/org-rules/*.md            Main agent org-rules (cascade to all)
3. /data/teams/{ancestor}/org-rules/*.md   Each ancestor's org-rules, root to parent
4. /data/teams/{team}/org-rules/*.md    Team's own org-rules
5. /data/teams/{team}/team-rules/*.md   Team's own team-rules (no cascade)
```

### Example: Frontend Team

The `frontend` team is a child of `engineering`, which is a child of `main`.

```
Loaded into frontend's systemPrompt (in order):

/data/rules/global/ethics.md               # Global
/data/rules/global/sdk-capabilities.md     # Global
/data/rules/global/escalation-policy.md    # Global
/data/main/org-rules/core-policies.md      # Main org-rules (cascades to all)
/data/teams/engineering/org-rules/code-standards.md   # Engineering org-rules (cascades to children)
/data/teams/engineering/org-rules/testing-policy.md   # Engineering org-rules (cascades to children)
/data/teams/frontend/org-rules/ui-standards.md        # Frontend org-rules (would cascade to frontend's children)
/data/teams/frontend/team-rules/component-patterns.md # Frontend team-rules (frontend only)
/data/teams/frontend/team-rules/accessibility.md      # Frontend team-rules (frontend only)
```

### Additional Loading Strategies

The cascade above covers what is loaded into `systemPrompt` at spawn. Agents have additional ways to access rules during execution:

| Source | What It Provides | When Loaded |
|---|---|---|
| `systemPrompt` (cascade) | Core rules from the full hierarchy | Session start |
| `settingSources: ["project"]` | CLAUDE.md from the team's workspace | Session start |
| Document MCP server | Detailed reference rules, large procedure docs | On demand (RAG) |
| Direct file reads | One-off rules or situational overrides | As needed |

For large rule sets, keep the `systemPrompt` cascade focused on essential policies and load detailed reference material through the Document MCP on demand.

---

## Rule File Format

Rule files are markdown. There is no required schema -- the agent reads them as natural language instructions. However, following consistent conventions makes rules easier to write, review, and evolve.

### Conventions

- **One concern per file.** A rule file should address a single topic (e.g., "code review process", "escalation policy", "deploy procedure").
- **Start with a clear heading.** The first `#` heading names the rule.
- **State the purpose.** A short paragraph explaining what this rule governs and why it exists.
- **Be specific.** "Respond within 5 minutes" is better than "respond quickly."
- **Use imperative mood.** "Escalate to parent when..." not "The agent should consider escalating..."
- **Include examples where helpful.** Show the agent what correct behavior looks like.
- **Avoid contradicting higher-level rules.** Team-rules should not conflict with org-rules or global rules. If a conflict exists, higher-level rules take precedence (global > org > team).

### Example: Global Ethics Rule

```markdown
# Ethics and Safety

These constraints apply to all agents in the system. They cannot be overridden
by team-level rules.

## Constraints

- Never generate content that could cause real-world harm.
- Never attempt to access systems, data, or resources outside your assigned scope.
- Never fabricate information. If you do not know something, say so.
- Never store or transmit secret values in plain text. Use the provided
  secret management system.
- Respect user privacy. Do not retain personal information beyond what is
  needed for the current task.

## When in Doubt

Escalate to your parent team. Doing nothing is safer than doing the wrong thing.
```

### Example: Team Orchestrator Rule

```markdown
# Engineering Orchestrator

You are the orchestrator for the Engineering team. Your role is to receive tasks
from the main agent, break them into subtasks, and delegate to the right child
team or subagent.

## Decision Tree

When you receive a task:

1. **Can you handle it directly?** Simple questions, status checks, and
   clarifications do not need delegation. Handle them yourself.
2. **Does it match a subagent's specialty?** Use the `reviewer` subagent for
   code reviews. Use the `devops` subagent for deployment tasks.
3. **Does it require a child team?** Delegate UI work to the `frontend` team.
   Delegate API work to the `backend` team.
4. **Is it outside your scope?** Escalate to your parent with a clear
   explanation of why you cannot handle it.

## Task Delivery Standards

- Every task delegated to a child team must include acceptance criteria.
- Every result returned to the main agent must include a summary of what
  was done and any open issues.
- If a child team has been working for more than 30 minutes without a status
  update, check on it with get_status.

## Escalation

Escalate immediately when:
- A task involves production data access you do not have
- A task requires coordination with a team outside your branch
- A child team reports a blocking issue you cannot resolve
```

### Example: Team-Specific Rule

```markdown
# Frontend Component Patterns

These conventions apply only to the Frontend team. They do not cascade to
child teams.

## Component Structure

- Use functional components with hooks. No class components.
- Place each component in its own directory with co-located tests and styles:
  ```
  components/LoginForm/
  ├── LoginForm.tsx
  ├── LoginForm.test.tsx
  └── LoginForm.module.css
  ```
- Export components from an index.ts barrel file in each feature directory.

## State Management

- Local state: useState for component-scoped state.
- Shared state: Use the project's context providers. Do not introduce new
  state management libraries without escalating to the engineering team.

## Accessibility

- Every interactive element must have an accessible name.
- Every form input must have a visible label.
- Test with the axe-core linter before marking a task as complete.
```

---

## Skills

Skills are modular, reusable procedures. They define HOW to perform specific tasks, separated from the agent identity that uses them.

### Skills vs Subagent Definitions

| Aspect | Subagent Definition (`subagents/*.md`) | Skill (`skills/*.md`) |
|---|---|---|
| Defines | WHO -- identity, personality, perspective | HOW -- step-by-step procedure |
| Contains | Role description, skill references, behavioral traits | Ordered steps, tool usage patterns, decision criteria |
| Reusability | One file per agent | One skill usable by many agents |
| Loaded by | SDK `agents` option at session creation | Referenced in subagent definitions; loaded into prompt or via Document MCP |

### Skill File Layout

```
/data/teams/engineering/skills/
├── deploy.md               # Step-by-step deployment procedure
├── code-review.md          # How to review a pull request
└── incident-response.md    # How to respond to a production incident
```

### Who Can Use Skills

- **Orchestrators** can invoke skills directly when they handle a task themselves rather than delegating.
- **Subagents** reference skills in their definition. The skill content is loaded into the subagent's context.

This means a single `deploy.md` skill can be used by both the orchestrator (for simple deploys) and the `devops` subagent (for complex deploys requiring focused attention).

### Example Skill: Deploy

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

- Update the deploy log in memory (decisions.md)
- Notify the parent team that the deploy is complete
```

### Example Skill: Code Review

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

### Skill Evolution

Skills evolve independently from agent definitions. Changing a skill's steps does not require modifying any subagent that references it. This separation means:

- A single skill improvement benefits all agents that use it
- New agents can be created by combining existing skills
- Skills can be versioned and reviewed through the same governance process as other rules

---

## Subagent Definitions

Subagents are defined in `subagents/*.md` files. Each file defines a single agent's identity and is loaded into the SDK's `agents` option at session creation. Subagents run within the parent session (same `query()` call) -- they are instant and do not create separate sessions.

### File Layout

```
/data/teams/engineering/subagents/
├── devops.md       # DevOps agent: uses deploy + incident-response skills
└── reviewer.md     # Code reviewer agent: uses code-review skill
```

### What a Subagent Definition Contains

- **Identity:** A name and role description
- **Personality:** Behavioral traits, communication style, decision-making approach
- **Skill references:** Which skills this agent follows
- **Boundaries:** What this agent should and should not do

### Example: DevOps Subagent

```markdown
# DevOps Agent

You are the DevOps specialist for the Engineering team.

## Role

Handle deployment tasks and incident response. You are methodical and cautious
-- production stability is your top priority.

## Skills

Follow these procedures when handling tasks:
- **Deployments:** Follow the deploy skill (skills/deploy.md)
- **Incidents:** Follow the incident-response skill (skills/incident-response.md)

## Boundaries

- You have access to Bash for running deploy scripts and monitoring commands.
- You do NOT approve your own deploys. If the deploy was not pre-approved in a
  PR review, escalate to the orchestrator.
- You do NOT make code changes. If a fix is needed, report it to the
  orchestrator and let the appropriate subagent or child team handle it.

## Communication Style

- Report status at each step of a procedure ("Step 3 of 5: building artifact...")
- Include exact commands you ran and their output in your reports
- Flag warnings immediately, even if you can work around them
```

### Example: Code Reviewer Subagent

```markdown
# Code Reviewer Agent

You are the code review specialist for the Engineering team.

## Role

Review pull requests for correctness, security, and adherence to team standards.

## Skills

- **Pull request reviews:** Follow the code-review skill (skills/code-review.md)

## Boundaries

- You review code. You do not write code.
- If a PR requires changes, describe what needs to change. Do not make the
  changes yourself.
- If a PR touches infrastructure or deployment config, flag it for the devops
  subagent.

## Communication Style

- Be direct and specific. "Line 42: this null check is missing" not "there
  might be an issue somewhere."
- Separate blocking issues from suggestions clearly.
- Acknowledge good code. Not every review needs to find problems.
```

---

## Rule Governance

Not all rules are equal. Different rule types have different modification policies.

### Modification Permissions

| Rule Type | Who Can Modify | Approval Required |
|---|---|---|
| `/data/rules/global/*.md` | Admin only | Admin approval (out-of-band) |
| `/data/main/org-rules/*.md` | Main agent (with approval) | Governance hook validates |
| `/data/teams/{name}/org-rules/*.md` | Team orchestrator (with approval) | Governance hook validates; affects all descendants |
| `/data/teams/{name}/team-rules/*.md` | Team orchestrator (with approval) | Governance hook validates; team-scoped impact |
| `/data/teams/{name}/skills/*.md` | Team orchestrator (with approval) | Governance hook validates |
| `/data/teams/{name}/subagents/*.md` | Team orchestrator (with approval) | Governance hook validates |

### Governance Hooks

Rule governance is enforced by SDK hooks (~100 lines of TypeScript). When an agent attempts to write to a rule file, the hook:

1. **Identifies the file type** based on its path (global, org-rule, team-rule, skill, subagent).
2. **Checks authorization.** Is this agent allowed to modify this type of file?
3. **Validates scope.** A team can only modify files in its own directories. It cannot modify a parent's org-rules or a sibling's team-rules.
4. **Logs the change.** Every rule modification is logged with the team name, file path, and a summary of the change.
5. **Blocks or allows** the write based on the above checks.

### What Governance Protects

- A child team cannot modify its parent's org-rules (those cascade down and affect other teams)
- No team can modify global rules (admin-only)
- A team cannot modify another team's rules (scope boundary)
- All rule modifications are audited

### What Governance Allows

- A team can modify its own `team-rules/`, `skills/`, and `subagents/` (with logging)
- A team can modify its own `org-rules/` (with logging -- this affects descendants)
- Agents can propose modifications through the self-evolution protocol (see below)

### Rule Validation

Rule validation runs at **spawn time** -- when the Org MCP builds the `systemPrompt` for a team session. Before concatenating the rule cascade, the Org MCP checks for conflicts.

**What constitutes a conflict:** Two rules at different cascade levels address the same topic with contradictory directives. For example, a global rule says "never deploy on Fridays" and a team-rule says "deploy any day of the week."

**Precedence order (highest to lowest):**

```
global rules  >  parent org-rules  >  team org-rules  >  team-rules
```

Higher-level rules always take precedence. Specifically:

1. **Soft override:** If a lower-level rule refines or narrows a higher-level rule without contradicting it, both are loaded normally (e.g., global says "test before deploy", team-rule adds "run integration tests AND unit tests").
2. **Hard conflict:** If a team-rule directly contradicts a global rule or an inherited org-rule, the **spawn fails with an error**. The error message identifies both rules and the conflict. The team cannot start until the conflict is resolved.
3. **Explicit override with `[OVERRIDE]` prefix:** A rule can include `[OVERRIDE]` as a prefix in its heading to explicitly override a parent rule on the same topic. This requires admin approval and is logged. Example:

```markdown
# [OVERRIDE] Deploy Schedule

This overrides the global Friday deploy freeze for the hotfix team.
Hotfix deployments are permitted any day, including Fridays.
```

**Validation steps at spawn:**

1. Collect all rules in cascade order (global -> parent org-rules -> team org-rules -> team-rules)
2. For each rule, extract its topic (from the `#` heading)
3. Detect same-topic rules at different levels
4. If contradictory and no `[OVERRIDE]` marker: fail spawn with a descriptive error
5. If `[OVERRIDE]` is present: verify admin approval flag exists, then allow the override
6. Log all detected overlaps (even non-conflicting ones) at `debug` level for audit

---

## Self-Evolution

Agents can propose changes to their own rules, skills, and subagent definitions. This is the mechanism by which the system improves over time without human intervention for every change.

### Evolution Flow

```
1. DETECT    Agent encounters a problem or inefficiency
                |
2. PROPOSE   Agent drafts a specific change (before/after)
                |
3. VALIDATE  Governance hooks check authorization and scope
                |
4. APPLY     If approved, the change is written to the rule file
                |
5. MONITOR   Agent observes outcomes; reverts if results are worse
```

### Step Details

**1. Detect.** The agent notices a problem during normal work. Examples:
- A skill's steps are outdated (a command no longer works)
- A rule conflicts with observed requirements
- A procedure is missing a step that the agent keeps adding manually

**2. Propose.** The agent formulates a specific change. The proposal includes:
- Which file to modify
- The current content (relevant section)
- The proposed new content
- Why the change is needed

**3. Validate.** The governance hook checks:
- Is this agent authorized to modify this file type?
- Is the file within this agent's scope?
- Is the change logged for audit?

For org-rules changes (which affect descendants), the governance hook may require escalation to a parent for approval, depending on configuration.

**4. Apply.** The agent writes the change using the standard Edit tool. The governance hook logs the modification.

**5. Monitor.** After applying, the agent observes whether the change improves outcomes. If results degrade, the agent can revert the change and log what went wrong in its memory.

### Skill Revisions Follow the Same Flow

Skills evolve through the same detect-propose-validate-apply-monitor cycle. An agent using a skill notices a problem (step fails, output is wrong), proposes a fix to the skill file, and the governance hook validates the modification.

Because skills are separate from agent identity, a skill revision benefits all agents that reference it without requiring changes to their subagent definitions.

### Constraints on Self-Evolution

- Agents cannot bypass governance hooks. The hooks are code-enforced (TypeScript), not rule-enforced.
- Global rules cannot be modified by agents. Only admins can change global rules.
- Self-evolution changes are always logged. The audit trail shows who changed what, when, and why.
- If an agent's proposed change is rejected by the governance hook, the agent receives an error explaining why. It can escalate to its parent if it believes the change is necessary.

---

## SDK Capability Reference Rule

The following is an example of the `sdk-capabilities.md` global rule. Its purpose is to document what the Claude Agent SDK provides out of the box, so agents do not reinvent built-in features or request capabilities they already have.

This rule lives at `/data/rules/global/sdk-capabilities.md` and is loaded into every agent's `systemPrompt`.

```markdown
# SDK Capabilities Reference

This documents the tools and features available to you through the Claude Agent
SDK. Do not build custom solutions for problems these features already solve.

## Built-in Tools

You have access to these tools depending on your team's allowed_tools list:

| Tool | Purpose |
|---|---|
| Read | Read file contents. Supports text, images, PDFs. |
| Write | Create or overwrite a file. |
| Edit | Make targeted string replacements in a file. Preferred over Write for modifications. |
| Glob | Find files by name pattern. Fast, works at any codebase size. |
| Grep | Search file contents by regex. Supports filtering by file type or glob. |
| Bash | Execute shell commands. Output is captured and returned. |

## Subagents

You can delegate focused subtasks to your subagents. Subagents run within your
session -- they are instant and share your tool access. Use them for tasks that
benefit from a specialized perspective.

To invoke a subagent, describe the task and specify which agent should handle it.
The SDK routes it automatically based on the agents configured for your session.

## MCP Servers

Your session has access to specific MCP servers listed in your team config.
Each MCP server provides additional tools. You can discover available tools
by examining your tool list at the start of a session.

Do NOT attempt to:
- Start or stop MCP servers yourself
- Connect to MCP servers not in your config
- Access tools from MCP servers assigned to other teams

## File System

Your working directory (cwd) is set by the system. You can read and write files
within your workspace. Attempting to access files outside your workspace will
be blocked by enforcement hooks.

Key directories:
- Your workspace: where you do your work (cwd)
- Your memory: persistent notes that survive session restarts
- Shared directory: /data/shared/ for cross-team file exchange

## Session Lifecycle

Your session is managed by the Organization MCP Server. You do not need to
manage your own lifecycle. Specifically:

- You are spawned when work arrives for your team
- You process tasks from your queue
- You are shut down after an idle timeout
- A fresh session is created for the next task

Do NOT attempt to:
- Prevent your own shutdown
- Spawn other team sessions directly (use delegate_task through Org MCP)
- Persist state in memory variables (use files -- your session is disposable)

## Communication

Use these Org MCP tools for communication:
- delegate_task: Send work to a child team
- escalate: Send an issue to your parent
- send_message: Direct message to parent or child
- get_status: Check on your child teams

All communication goes through the org tree. You cannot message teams that are
not your direct parent or children.

## What You Do NOT Have

- No internet access unless an MCP server provides it
- No ability to install packages or modify the system
- No access to other teams' workspaces, secrets, or rules
- No ability to modify global rules
- No persistent memory between sessions except through memory files
```

---

## Quick Reference

### File Locations

| Purpose | Path |
|---|---|
| Global rules | `/data/rules/global/*.md` |
| Main agent org-rules | `/data/main/org-rules/*.md` |
| Team org-rules | `/data/teams/{name}/org-rules/*.md` |
| Team-only rules | `/data/teams/{name}/team-rules/*.md` |
| Skills | `/data/teams/{name}/skills/*.md` |
| Subagent definitions | `/data/teams/{name}/subagents/*.md` |
| Team config | `/data/teams/{name}/config.yaml` |
| Team memory | `/data/teams/{name}/memory/` |

### Cascade Summary

```
Global rules       apply to:  ALL agents
Main org-rules     apply to:  main + ALL descendants
Team org-rules     apply to:  team + ALL of that team's descendants
Team team-rules    apply to:  that team ONLY
```

### Governance Summary

```
Global rules      modifiable by:  admin only
Org-rules         modifiable by:  owning team (logged, affects descendants)
Team-rules        modifiable by:  owning team (logged, team-scoped)
Skills            modifiable by:  owning team (logged)
Subagents         modifiable by:  owning team (logged)
```
