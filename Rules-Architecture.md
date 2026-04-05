# Rules Architecture

Rules are the primary mechanism for defining and evolving agent behavior in OpenHive v4. Code enforces invariants (workspace boundaries, secret scoping, communication paths). Rules define everything else: what agents do, how they make decisions, what policies they follow, and how they improve over time.

**Core principle:** If behavior can be expressed as a rule, it is a rule -- not code.

---

## Table of Contents

- [Rule Philosophy](#rule-philosophy)
- [Rule Types](#rule-types)
- [Rule Cascade](#rule-cascade)
- [Rule File Format](#rule-file-format)
- [Rule Validation](#rule-validation)
- [Quick Reference](#quick-reference)

**Sub-pages:**

- [[Skills]] -- Modular, reusable procedures (HOW to perform tasks)
- [[Skill-Repository]] -- Online skill discovery via Vercel skills ecosystem
- [[Subagents]] -- Agent identity definitions (WHO does the work)
- [[Self-Evolution]] -- Rule governance, modification permissions, and self-improvement protocol

---

## Rule Philosophy

Rules exist because code is expensive to change and easy to get wrong. A markdown rule can be edited, reviewed, and deployed in minutes. A code change requires testing, building, and restarting the container.

The division of responsibility:

| Layer | Responsibility | Examples |
|---|---|---|
| **Rules (markdown)** | Behavior, policy, judgment, procedures | "Escalate incidents within 5 minutes", "Review all PRs before merge", "Use deploy skill for releases" |
| **Code (TypeScript)** | Invariants, enforcement, I/O | Workspace boundary guards (tool-guards.ts), secret resolution, channel adapters, organization tool validation |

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

### System Rules

**Location:** baked into the container image

Apply to every agent in the system unconditionally. These rules are compiled into the image at build time and cannot be changed without a new image build. They serve two purposes: (1) code-enforced invariants (workspace boundaries, secret handling, communication path enforcement) that agents cannot bypass, and (2) behavioral guidance (tool selection framework, task workflow) loaded into the `systemPrompt` via `cascade.ts` so agents follow them as highest-priority instructions.

Agents cannot modify or override system rules. The behavioral guidance rules are loaded into the prompt at cascade Tier 1 (highest precedence). The code-enforced invariants operate independently of the prompt.

```
/app/system-rules/
├── tool-guidelines.md      # LLM decision framework for tool selection (see [[Tool-Guidelines]])
├── task-workflow.md         # Structured discover→plan→act→verify→done lifecycle (see [[Task-Workflow]])
├── sender-trust.md         # Trust system: tools, policy, code-enforced invariants
├── ...                      # Other system rules (ethics, sdk-capabilities, escalation-policy, etc.)
```

### Admin Org Rules

**Location:** `/data/rules/*.md`

Apply to every agent in the system. All `.md` files in the directory are loaded. These define organization-wide policies that no team can override at runtime.

Admin org-rules are written by human administrators and stored in the config volume (`/data/`). Agents cannot modify them without admin approval.

```
/data/rules/
├── ethics.md               # Behavioral constraints for all agents
├── sdk-capabilities.md     # What the SDK provides out of the box
└── escalation-policy.md    # When and how to escalate
```

### Ancestor Org Rules

**Location:** `.run/teams/{name}/org-rules/*.md`

Cascade to the current team AND all sub-teams at any depth. All `.md` files in the directory are loaded. A team's org-rules are inherited by every descendant in its subtree.

Teams are runtime entities stored in the runtime workspace volume (`.run/`). Use ancestor org-rules for policies that a parent team wants to impose on its entire branch of the hierarchy.

```
.run/teams/engineering/org-rules/
├── code-standards.md       # All engineering sub-teams follow these standards
└── testing-policy.md       # All engineering sub-teams must test before delivering
```

If the `frontend` team is a child of `engineering`, it inherits `code-standards.md` and `testing-policy.md` automatically.

### Team Rules

**Location:** `.run/teams/{name}/team-rules/*.md`

Apply only to the current team. All `.md` files in the directory are loaded. These do not cascade to children.

Use team-rules for behavior specific to one team that should not affect its sub-teams.

```
.run/teams/frontend/team-rules/
├── component-patterns.md   # React component conventions (frontend only)
└── accessibility.md        # Accessibility requirements (frontend only)
```

---

## Rule Cascade

The rule cascade is assembled per-message in `message-handler.ts` via `cascade.ts` by walking the hierarchy from the root to the target team. Rules are concatenated in order, with later rules appearing after earlier ones in the prompt.

### Loading Order

```
1. [baked in]                                     System rules (everyone, enforced in code)
2. /data/rules/*.md                               Admin org-rules (everyone, config volume)
3. .run/teams/{ancestor}/org-rules/*.md           Each ancestor's org-rules, root to parent
4. .run/teams/{team}/org-rules/*.md               Team's own org-rules (cascades to descendants)
5. .run/teams/{team}/team-rules/*.md              Team's own team-rules (no cascade)
```

### Example: Frontend Team

The `frontend` team is a child of `engineering`, which is a child of `main`.

```
Loaded into frontend's systemPrompt (in order):

[baked in]                                              # System rules (code-enforced invariants)
/data/rules/ethics.md                                   # Admin org-rules (config volume)
/data/rules/sdk-capabilities.md                         # Admin org-rules (config volume)
/data/rules/escalation-policy.md                        # Admin org-rules (config volume)
.run/teams/engineering/org-rules/code-standards.md      # Engineering org-rules (cascades to children)
.run/teams/engineering/org-rules/testing-policy.md      # Engineering org-rules (cascades to children)
.run/teams/frontend/org-rules/ui-standards.md           # Frontend org-rules (would cascade to frontend's children)
.run/teams/frontend/team-rules/component-patterns.md    # Frontend team-rules (frontend only)
.run/teams/frontend/team-rules/accessibility.md         # Frontend team-rules (frontend only)
```

### Additional Loading Strategies

The cascade above covers what is loaded into `systemPrompt` at spawn. Agents have additional ways to access rules during execution:

| Source | What It Provides | When Loaded |
|---|---|---|
| `systemPrompt` (cascade) | Core rules from the full hierarchy | Session start |
| Skills (`skills/*.md`) | Step-by-step procedures loaded into prompt | Session start |
| Memory (SQLite `memories` table) | Persistent team context, lessons, decisions | Session start |
| Direct file reads | One-off rules or situational overrides | As needed |

For large rule sets, keep the `systemPrompt` cascade focused on essential policies and load detailed reference material through direct file reads on demand.

### Prompt Cache Boundary

The rule cascade is divided into a static prefix and a dynamic suffix to maximize prompt cache hit rates (ADR-23).

| Segment | Contents | Cache Behavior |
|---|---|---|
| Static prefix | System rules + admin org-rules (/data/rules/*.md) + tool usage guide + HTTP rules | Identical across all teams and sessions. Cached once, reused globally. |
| Dynamic suffix | Core instructions (cwd), tool availability, credentials, ancestor org-rules, team org-rules, team-rules, skills, memory, conversation history | Varies per team and per message. Not cached. |

The boundary is the transition from admin org-rules to ancestor org-rules. Everything before is shared; everything after is team-specific.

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

## Rule Validation

Rule validation runs at **message time** -- when `message-handler.ts` assembles the `systemPrompt` for a team session via `cascade.ts`. Before concatenating the rule cascade, the validator checks for conflicts.

**What constitutes a conflict:** Two rules at different cascade levels address the same topic with contradictory directives. For example, a global rule says "never deploy on Fridays" and a team-rule says "deploy any day of the week."

**Precedence order (highest to lowest):**

```
system rules (baked in)  >  admin org-rules (/data/rules/)  >  ancestor org-rules (.run/teams/)  >  team-rules (.run/teams/)
```

Higher-level rules always take precedence. Specifically:

1. **Soft override:** If a lower-level rule refines or narrows a higher-level rule without contradicting it, both are loaded normally (e.g., admin org-rules say "test before deploy", team-rule adds "run integration tests AND unit tests").
2. **Hard conflict:** If a team-rule directly contradicts an admin org-rule or an inherited ancestor org-rule, the validator **logs a warning** identifying both rules and the conflict (validator.ts:34). The session still starts — current implementation warns rather than blocks. Future iterations may enforce hard blocks for critical conflicts.
3. **Explicit override with `[OVERRIDE]` prefix:** A rule can include `[OVERRIDE]` as a prefix in its heading to explicitly override a parent rule on the same topic. This requires admin approval and is logged. Example:

```markdown
# [OVERRIDE] Deploy Schedule

This overrides the admin org-rule Friday deploy freeze for the hotfix team.
Hotfix deployments are permitted any day, including Fridays.
```

**Validation steps at spawn:**

1. Collect all rules in cascade order (system rules -> admin org-rules -> ancestor org-rules -> team-rules)
2. For each rule, extract its topic (from the `#` heading)
3. Detect same-topic rules at different levels
4. If contradictory and no `[OVERRIDE]` marker: log warning with both rules identified (current behavior; future: may block spawn)
5. If `[OVERRIDE]` is present: verify admin approval flag exists, then allow the override
6. Log all detected overlaps (even non-conflicting ones) at `debug` level for audit

For details on who can modify rules and the governance process, see [[Self-Evolution]].

---

## Quick Reference

### File Locations

| Purpose | Path | Volume |
|---|---|---|
| System rules | baked into image | image |
| Sender trust rules | `/app/system-rules/sender-trust.md` (baked into image) | image |
| Admin org-rules | `/data/rules/*.md` | config volume |
| Ancestor org-rules | `.run/teams/{name}/org-rules/*.md` | runtime workspace |
| Team-only rules | `.run/teams/{name}/team-rules/*.md` | runtime workspace |
| Skills | `.run/teams/{name}/skills/*.md` | runtime workspace |
| Subagent definitions | `.run/teams/{name}/subagents/*.md` | runtime workspace |
| Team config | `.run/teams/{name}/config.yaml` | runtime workspace |
| Team memory | SQLite `memories` table (per-team isolation) | runtime workspace |

### Cascade Summary

```
System rules (baked in)     apply to:  ALL agents (code-enforced, cannot be overridden)
Admin org-rules (/data/)    apply to:  ALL agents (admin-managed config volume)
Ancestor org-rules (.run/)  apply to:  team + ALL of that team's descendants
Team team-rules (.run/)     apply to:  that team ONLY
```

### Governance Summary

```
System rules      modifiable by:  image rebuild only
Admin org-rules   modifiable by:  admin only
Org-rules         modifiable by:  owning team (logged, affects descendants)
Team-rules        modifiable by:  owning team (logged, team-scoped)
Skills            modifiable by:  owning team (logged)
Subagents         modifiable by:  owning team (logged)
```
