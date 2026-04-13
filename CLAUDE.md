# OpenHive Wiki

Documentation for the OpenHive AI agent orchestration platform. Version 0.5.0.

## Core Architecture Invariant

Main → Orchestrator → Subagents → Skills → Plugins.

- **Main agent** routes user requests and delegates to child teams. No subagents, no skills, no direct execution.
- **Team orchestrator** manages subagents. Never invokes skills directly (ADR-40).
- **Subagents** follow skills and own learning/reflection cycles. Each brings a different perspective (ADR-40).
- **Skills** orchestrate plugins via `## Required Tools`. Pure orchestration — no raw API calls (ADR-39).
- **Plugins** are executable TypeScript tools for single external operations.

## Version

0.5.0. Do not reference v4, v3, or prior versions in page content.
Version references inside ADR historical text (Context/Decision sections) are preserved as-is.

## Canonical Ownership Rule

Every concept has exactly one canonical page. Other pages use 1-2 line cross-references
with `[[PageName#Section]]` syntax. Never duplicate explanatory content.

## Canonical Ownership Map

| Concept | Canonical Page |
|---------|---------------|
| Skill adoption flow (12-step) | [[Skill-Repository]] |
| Skill format, plugin/skill roles | [[Skills]] |
| Subagent format, wiring, hierarchy | [[Subagents]] |
| Memory schema, search, injection | [[Memory-System]] |
| Isolation mechanisms | [[Isolation-Model]] |
| Rule cascade, format | [[Rules-Architecture]] |
| Three-tier data model, code inventory | [[Architecture]] |
| Learning cycle, reflection, governance | [[Self-Evolution]] |
| Trigger engine, overlap, circuit breaker | [[Triggers]] |
| config.yaml, vault, data store tree | [[Team-Configuration]] |
| Session lifecycle, tool assembly | [[SDK-Integration]] |
| Message flow, trust gate | [[Request-Processing]] |
| Topic classification | [[Conversation-Threading]] |
| Dashboard views | [[Admin-Dashboard]] |
| Browser sessions, SSRF | [[Browser-Proxy]] |
| Organization tools, task queue | [[Organization-Tools]] |
| Tool selection decision framework | [[Tool-Guidelines]] |
| End-to-end walkthroughs | [[Scenarios]] |
| Design principles | [[Design-Principles]] |
| ADR decisions & rationale | [[Architecture-Decisions]] |
| Log levels, credential scrubbing | [[Logging]] |
| Durable state, recovery | [[Durability-Recovery]] |
| Channel adapters, WebSocket protocol | [[Channel-Adapters]] |

## ADR Conventions

- Fully superseded ADRs are deleted entirely (0.5.0 clean start).
- Partially superseded ADRs use a `**Superseded:**` line after Status.
- When deleting an ADR, update the intro text and any back-references in replacement ADRs.

## Formatting

- Mermaid diagrams for all visualizations. No ASCII art.
- Wiki links: `[[PageName]]` or `[[PageName#Section]]`.
- Tables: GitHub-flavored markdown pipe syntax.
- No code snippets from actual codebase — reference source file names.
