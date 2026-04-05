# OpenHive v4

AI agent orchestration platform with a hierarchical team structure. User talks to an assistant via messaging channels. The assistant manages a tree of autonomous teams — each team is an AI SDK session with its own rules, skills, and capabilities.

## Architecture

OpenHive v4 is a rules-first system. Behavior is defined in markdown rule files. Code handles only what rules cannot: channel I/O, invariant enforcement, and session lifecycle.

- **Minimal TypeScript** — channels, control plane, tool guards, triggers (grows with features)
- **~50-100 rule files** (agent behavior, team policies, skills, escalation)
- **Vercel AI SDK 6** as the execution platform (multi-provider: Anthropic, OpenAI, etc.)

See [[Architecture]] for the full technical reference.

## Core Concepts

| Concept | Description |
|---|---|
| **Team** | An autonomous unit with its own rules, skills, secrets, and directory. Runs as an AI SDK `streamText()` session. |
| **Organization Tools** | The control plane. Inline AI SDK `tool()` definitions that manage team hierarchy, messaging, escalation, task queues, and routing metadata. |
| **Rules** | Markdown files that define behavior. Three types: global rules, `org-rules/` (cascade to sub-teams), and `team-rules/` (team-only). |
| **Skills** | Step-by-step procedures in markdown. Agents follow skills for known tasks. Skills evolve independently. |
| **Triggers** | Events that dispatch tasks: schedules, messages, keywords. Managed via inline tools, stored in SQLite. |

## Documentation

| Page | Description |
|---|---|
| [[Design-Principles]] | Core principles: Agent as a Feature, rules-first, uniform recursion |
| [[Architecture]] | System architecture, data layout, isolation model, SDK integration |
| [[Rules-Architecture]] | Rule format, cascade, governance, skills, self-evolution |
| [[Architecture-Decisions]] | ADR log — every design decision with rationale |
| [[Request-Processing]] | How user requests flow through multi-session orchestration |
| [[Skill-Repository]] | Online skill discovery via Vercel skills ecosystem |
| [[Conversation-Threading]] | Topic-based parallel conversations with server-side classification |
| [[Scenarios]] | End-to-end operational walkthroughs |
| [[Admin-Dashboard]] | Operator dashboard: health, org tree, tasks, logs, memory, triggers, conversations |
