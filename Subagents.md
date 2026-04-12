# Subagent Definitions

Subagents are defined in `subagents/*.md` files. Each file defines a single agent's identity and is converted into an AI SDK `tool()` definition at session creation. When invoked, each subagent runs via `ToolLoopAgent.generate()` with isolated context -- the parent session sees only the final result text, not intermediate tool calls.

> This page covers subagent definition files in detail. For the overall rule system, see [[Rules-Architecture]]. For reusable procedures that subagents follow, see [[Skills]].

---

## File Layout

Subagent definitions live in `.run/teams/{name}/subagents/`, one markdown file per agent (e.g., `devops.md`, `reviewer.md`).

## Subagent Definition Format

Each subagent definition file contains four sections:

| Section | Purpose |
|---|---|
| **Role** | What the agent specializes in |
| **Skills** | Which skills this agent follows, each with its purpose |
| **Boundaries** | Scope limits and escalation conditions |
| **Communication Style** (optional) | How the agent reports progress and findings |

The file heading names the agent (e.g., `# DevOps Agent`).

Subagent definitions are loaded by `skill-loader.ts` from `.run/teams/{name}/subagents/` and converted into AI SDK `tool()` definitions by `subagent-factory.ts`. Each subagent tool wraps a `generateText()` call, giving the parent session a way to delegate focused subtasks with isolated context.

## What a Subagent Definition Contains

- **Identity:** A name and role description
- **Personality:** Behavioral traits, communication style, decision-making approach
- **Skill references:** Which skills this agent follows
- **Boundaries:** What this agent should and should not do

## Example: DevOps Subagent

A DevOps subagent typically defines a methodical, stability-focused personality that follows deployment and incident-response skills. Its boundaries restrict it from approving its own deploys or making code changes — instead escalating to the orchestrator when those actions are needed.

## Example: Code Reviewer Subagent

A code reviewer subagent defines a direct, review-focused personality that follows code-review skills. Its boundaries restrict it to reviewing code (not writing it), with clear separation between blocking issues and suggestions. PRs touching infrastructure are flagged for the DevOps subagent.
