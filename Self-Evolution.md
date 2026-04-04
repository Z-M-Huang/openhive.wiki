# Self-Evolution

Agents can propose changes to their own rules, skills, and subagent definitions. This is the mechanism by which the system improves over time without human intervention for every change.

> This page covers rule governance and the self-evolution protocol. For the overall rule system, see [[Rules-Architecture]]. For skill files, see [[Skills]]. For subagent definitions, see [[Subagents]].

---

## Rule Governance

Not all rules are equal. Different rule types have different modification policies.

### Modification Permissions

| Rule Type | Who Can Modify | Approval Required |
|---|---|---|
| `/app/system-rules/*.md` | Nobody (baked into Docker image) | Rebuild image required |
| `/data/rules/*.md` | Admin only (volume mount) | Admin approval (out-of-band) |
| `.run/teams/main/org-rules/*.md` | Main agent | Tool guards allow (own org-rules); audited |
| `.run/teams/{name}/org-rules/*.md` | Team orchestrator | Tool guards allow (own org-rules); audited; affects all descendants |
| `.run/teams/{name}/team-rules/*.md` | Team orchestrator | Tool guards allow (own team-rules); audited; team-scoped impact |
| `.run/teams/{name}/skills/*.md` | Team orchestrator | Tool guards allow (own directory); audited |
| `.run/teams/{name}/subagents/*.md` | Team orchestrator | Tool guards allow (own directory); audited |

### Governance Validation Layers

Rule governance is enforced by inline tool guards (tool-guards.ts, 229 lines) and audit wrappers (tool-audit.ts, 117 lines). When an agent attempts to write to a rule file, the guard:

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

---

## Bootstrap as Evolution Entry Point

Self-evolution begins at team creation. When a team is spawned, it runs a bootstrap task that creates its initial skills, memory, and configuration. This is the "seed" of the evolution cycle — the team starts with a baseline it creates itself, then refines those skills through the detect-propose-validate-apply-monitor cycle as it encounters real tasks.

---

## Evolution Flow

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

**3. Validate.** The tool guard checks:
- Is this agent authorized to modify this file type?
- Is the file within this agent's scope?
- Is the change logged for audit?

Org-rules changes (which affect descendants) are allowed for the team's own org-rules directory. Changes to other teams' directories are blocked by `assertGovernanceAllowed()`.

**4. Apply.** The agent writes the change using the standard Edit tool. The `withAudit()` wrapper logs the modification.

**5. Monitor.** After applying, the agent observes whether the change improves outcomes. If results degrade, the agent can revert the change and log what went wrong in its memory.

### Skill Revisions Follow the Same Flow

Skills evolve through the same detect-propose-validate-apply-monitor cycle. An agent using a skill notices a problem (step fails, output is wrong), proposes a fix to the skill file, and the tool guard validates the modification.

Because skills are separate from agent identity, a skill revision benefits all agents that reference it without requiring changes to their subagent definitions.

> When revising a skill, search the skill repository for updated or alternative patterns that may have been contributed to the Vercel skills ecosystem since the skill was last modified. See [[Skill-Repository]].

### Constraints on Self-Evolution

- Agents cannot bypass governance guards. The guards are code-enforced (TypeScript inline in each tool's execute()), not rule-enforced.
- System rules cannot be modified by anyone at runtime (baked into the Docker image). Admin org rules (`/data/rules/`) can only be changed by admins via the volume mount.
- Self-evolution changes are always logged. The audit trail shows who changed what, when, and why.
- If an agent's proposed change is rejected by the governance guard, the agent receives an error explaining why. It can escalate to its parent if it believes the change is necessary.

---

## SDK Capability Reference Rule

The following is an example of the `sdk-capabilities.md` global rule. Its purpose is to document what the session engine provides out of the box, so agents do not reinvent built-in features or request capabilities they already have.

This rule lives at `/app/system-rules/sdk-capabilities.md` (baked into image) and is loaded into every agent's `systemPrompt`.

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

## Tools

Your session has access to organization tools, trigger tools, browser tools,
and any external MCP servers listed in your team config. You can discover
available tools by examining your tool list at the start of a session.

Do NOT attempt to:
- Access tools not in your `allowed_tools` config
- Connect to servers or services not authorized for your team
- Use tools assigned to other teams

## File System

Your working directory (cwd) is set by the system. You can read and write files
within your directory. Attempting to access files outside your directory will
be blocked by enforcement hooks.

Key directories:
- Your team directory: where you do your work (cwd)
- Your memory: persistent entries in SQLite that survive session restarts (via memory_save/memory_search tools)
- Shared directory: .run/shared/ for cross-team file exchange

## Session Lifecycle

Your session is managed by the organization tools. You do not need to
manage your own lifecycle. Specifically:

- You are spawned when work arrives for your team
- You process tasks from your queue
- You are shut down after an idle timeout
- A fresh session is created for the next task

Do NOT attempt to:
- Prevent your own shutdown
- Spawn other team sessions directly (use delegate_task tool)
- Persist state in memory variables (use files -- your session is disposable)

## Communication

Use these organization tools for communication:
- delegate_task: Send work to a child team
- escalate: Send an issue to your parent
- send_message: Direct message to parent or child
- get_status: Check on your child teams

All communication goes through the org tree. You cannot message teams that are
not your direct parent or children.

## What You Do NOT Have

- No internet access unless an MCP server provides it
- No ability to install packages or modify the system
- No access to other teams' directories, secrets, or rules
- No ability to modify global rules
- No persistent memory between sessions except through SQLite memory entries
```
