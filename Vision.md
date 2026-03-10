# Vision

## The v2 Philosophy

> **LLM decides (guided by skills), code provides I/O + guardrails.**

Traditional agent platforms hard-code control flow into application logic: the code decides what happens, when, and why. OpenHive inverts this relationship. The LLM is the decision-maker. It reads declarative skill definitions that describe *what* to do and *when*, then acts through a thin layer of deterministic MCP tools that provide safe, validated access to infrastructure.

The code does not orchestrate. It *serves*. It handles I/O, enforces invariants, validates schemas, and provides safety boundaries. Every behavioral decision -- task decomposition, routing, escalation judgment, team composition -- lives in natural-language skill files that the LLM interprets at runtime.

### Decision Framework: Invariants vs. Policies

The line between code and skills follows a single rule:

| Category | Where it lives | Examples |
|---|---|---|
| **Invariants** | Code (TypeScript) | Schema validation, auth checks, container lifecycle, WebSocket protocol, database writes |
| **Policies** | Skills (SKILL.md) | When to escalate, how to decompose tasks, what tone to use, which integration to pick, when to create a sub-team |

Invariants are things that must *always* hold true regardless of context. Policies are things that depend on judgment, context, and the specific situation. Mixing them -- putting policies in code or invariants in prompts -- is the root cause of brittle, hard-to-evolve agent systems.

---

## Three-Layer Architecture

OpenHive is structured as three distinct layers. Each layer has a clear responsibility boundary.

```mermaid
graph TB
    subgraph Skills["Skills Layer"]
        direction LR
        S1["Orchestration Skills"]
        S2["Agent Behavior Skills"]
        S3["Integration Playbooks"]
    end

    subgraph Tools["MCP Tools Layer"]
        direction LR
        T1["Team Management"]
        T2["Task Management"]
        T3["Communication"]
        T4["Configuration"]
        T5["Integration I/O"]
    end

    subgraph Infra["Infrastructure Layer"]
        direction LR
        I1["Control Plane"]
        I2["Containers"]
        I3["Channels"]
        I4["Storage"]
        I5["Security"]
    end

    Skills -- "LLM reads skills,\ncalls tools" --> Tools
    Tools -- "tools execute against\ninfrastructure" --> Infra

    style Skills fill:#e8eaf6,stroke:#283593
    style Tools fill:#e3f2fd,stroke:#1565c0
    style Infra fill:#fce4ec,stroke:#b71c1c
```

### Skills Layer (20-30 SKILL.md files)

Declarative natural-language definitions that guide LLM behavior. Each skill file is a self-contained document (max ~500 lines) covering one capability domain. Skills define *what* the LLM should do, *when* it applies, *how* to execute it, and *what success looks like*.

Three categories:

- **Orchestration skills** -- task decomposition, team creation strategy, routing decisions, escalation policy, workload balancing
- **Agent behavior skills** -- how agents communicate, report progress, handle errors, manage memory, complete tasks
- **Integration playbooks** -- step-by-step guides for interacting with external services (email, calendars, APIs, social media)

Skills are the primary mechanism for evolving system behavior. Adding a new capability means writing a new SKILL.md file, not modifying TypeScript. See [[Skill-Standards]] for format conventions and [[Self-Developing-Integrations]] for how agents create their own declarative integration configs.

### MCP Tools Layer (~22 tools)

The I/O surface between the LLM and infrastructure. Each tool is a well-typed function exposed through the Model Context Protocol (MCP) standard. Tools accept validated input, perform a single infrastructure operation, and return structured output. They contain no business logic and make no decisions.

Tools cover five domains: team management, task management, communication, memory and secrets, and integration I/O. See [[MCP-Tools]] for the full catalog.

### Infrastructure Layer (~4,000-5,000 lines TypeScript)

Deterministic code that runs the platform. This layer handles concerns that must never be left to LLM judgment:

- **Control plane** -- container lifecycle, org chart tracking, WebSocket hub, request routing (see [[Control-Plane]])
- **Containers** -- Docker image management, workspace mounting, health monitoring
- **Channels** -- messaging platform adapters (Discord, WhatsApp, email, etc.)
- **Storage** -- SQLite via Drizzle ORM, file-based workspaces, agent memory
- **Security** -- auth validation, scope enforcement, secret management, audit logging

The infrastructure layer is intentionally small. Keeping it under 5,000 lines of TypeScript is a design target, not an accident. Every line of code in this layer is a line that must be tested, maintained, and kept correct across every possible LLM interaction. The less code, the smaller the attack surface.

---

## Core Definitions

Everything in OpenHive reduces to three runtime entities. In v2, these are defined by their role in serving the skill layer -- they exist to give skills a surface to execute on.

### User

The external human who interacts with the system through messaging channels. The user is the ultimate authority: they can override any policy, cancel any task, and reshape any team. The user is *not* containerized -- they exist outside the system boundary.

From the skill layer's perspective, the user is the top of the chain of command and the final escalation target when no skill or agent can resolve an issue.

### Agent

A Claude Agent SDK instance -- a standalone process with its own identity, model configuration, and skill set. Every AI entity in the system is an agent: the main assistant, team leads, team members. There is no type hierarchy; the distinction between "lead" and "member" is a role assignment, not a different kind of entity.

Each agent has:

- **AID** -- globally unique identifier (e.g., `aid-weatherbot-abc12345`)
- **Definition file** -- `.claude/agents/<name>.md` with YAML frontmatter and behavioral instructions
- **Model tier** -- haiku, sonnet, or opus (mapped to provider-specific model names)
- **Skills** -- the set of SKILL.md files visible to this agent (team-scoped)
- **Timeout** -- max minutes per task (default 30)

An agent's behavior is shaped almost entirely by its skill set and definition file. The same SDK instance running with different skills produces fundamentally different behavior. This is the mechanism by which skills drive the system.

### Team

A group of agents with a designated lead, running in an isolated Docker container. The team is the unit of isolation, deployment, and capability scoping.

- **Slug** -- directory name within parent's `teams/` subdirectory; display name auto-derived
- **Scope** -- defined by the team lead's skills and definition
- **Container** -- each team runs in its own Docker container; members execute inside it
- **Team lead placement** -- the lead always runs in the *parent* container, not the team's own container (see [[Design-Rules]] for invariant details)

Teams are recursively nested. Any team can create child teams, which can create their own children, to arbitrary depth. The same orchestration pattern applies at every level. Safety limits (`max_depth`, `max_teams`) are configurable to prevent runaway nesting.

---

## Common Folder

Every container ships with a shared set of skills, scripts, and templates baked into the Docker image at `/app/common/`. This folder provides baseline capabilities that all agents can access regardless of which team they belong to.

```
/app/common/
  +-- skills/
  |   +-- escalation/SKILL.md
  |   +-- memory-management/SKILL.md
  |   +-- health-report/SKILL.md
  |   +-- task-completion/SKILL.md
  |   +-- integration-usage/SKILL.md
  +-- scripts/
  |   +-- send-email.py
  |   +-- http-client.ts
  |   +-- parse-rss.py
  |   +-- render-template.ts
  |   +-- format-html-email.ts
  +-- templates/
      +-- team-claude-md.tmpl
      +-- agent-definition.tmpl
      +-- integration-config.tmpl
```

**Key properties:**

- **Loaded from image, read-only.** The common folder is part of the Docker image, not copied into workspaces. Agents read from it; they cannot modify it.
- **Not duplicated.** There is one copy per container at `/app/common/`, not a copy per agent or per workspace.
- **Team-specific overrides.** When a team defines a skill with the same filename as a common skill, the team's version takes precedence (full file shadow, not merge). This lets teams customize default behaviors without modifying the shared baseline.
- **Scripts are utility helpers.** The scripts in `common/scripts/` are small, focused utilities that agents invoke via absolute path references (e.g., `/app/common/scripts/send-email.py`). They handle common I/O tasks (sending email, making HTTP requests, parsing feeds) so that every integration skill does not need to reinvent these operations.
- **Templates drive consistency.** The templates in `common/templates/` provide standard formats for generated files (CLAUDE.md files, agent definitions, integration configs). Agents use the `render-template.ts` script to produce these files from template + data.

---

## Nested Workspaces

The workspace structure physically mirrors the team hierarchy on disk. The root workspace lives at `.run/workspace/`, and each team's workspace is a subdirectory under its parent's `teams/` folder. Every container mounts its workspace at the fixed path `/app/workspace`.

This physical nesting provides natural properties: parent containers can see all descendant workspaces, deletion cascades via filesystem removal, and no special file-sharing mechanism is needed.

See [[Control-Plane]] for the full workspace layout, mounting strategy, and container lifecycle details.

---

## Team Lead Placement

The team lead always runs in the parent container, not the team's own container. This is a structural invariant, not a policy.

```
Root Container:
  +-- Main Assistant (agent)
  +-- Team-A Lead (agent)       <-- leads Team A, runs HERE
  +-- Team-B Lead (agent)       <-- leads Team B, runs HERE

Team-A Container:
  +-- Member-1 (agent)
  +-- Member-2 (agent)
  +-- Sub-Team-A1 Lead (agent)  <-- leads Sub-Team-A1, runs HERE

Sub-Team-A1 Container:
  +-- Member-3 (agent)
  +-- Member-4 (agent)
```

This placement ensures that the lead has direct access to both its parent's context (the container it runs in) and its team's workspace (visible as a subdirectory). The lead acts as a bridge between layers of the hierarchy.

---

## Agent-as-Feature

OpenHive's central design thesis: features are not coded services. A "feature" is the combination of:

- **Teams** -- the organizational unit that owns the capability
- **Agents** -- the AI instances that execute it
- **Skills** -- the behavioral definitions that guide execution
- **Triggers** -- the events that activate it

To add a new capability (weather monitoring, email triage, code review, social media management), you create a team with appropriately skilled agents and define triggers for when it should activate. No TypeScript is written. No deployment pipeline runs. The infrastructure layer is unchanged.

This is a fundamental shift from "build features in code" to "describe features in skills and let agents execute them." See [[Agent-as-Feature]] for the full treatment.

---

## Two-Tier Routing

When a user message arrives, the system must decide which team handles it. OpenHive uses a two-tier approach:

1. **Code-level pattern matching (fast path).** The control plane checks the message against configuration-defined team slug mappings. These are simple keyword-to-team routes (e.g., messages containing "weather" route to the `weather-team` slug). This tier is deterministic, instant, and handles the common cases.

2. **LLM-based routing (judgment path).** When no pattern matches, or the message is ambiguous, the main assistant uses its routing skill to evaluate the message, consider available teams and their scopes, and make a judgment call. This tier handles novel requests, multi-team tasks, and nuanced intent.

The two tiers complement each other. The fast path avoids unnecessary LLM calls for routine routing. The judgment path handles everything the fast path cannot. As the system learns common patterns, agents can propose new slug mappings to shift more traffic to the fast path over time.

---

## System Topology

The following diagram shows the high-level topology of a running OpenHive instance.

```mermaid
graph TB
    User["User"]

    subgraph Channels["Channels"]
        Discord["Discord"]
        WhatsApp["WhatsApp"]
        Email["Email"]
        Other["..."]
    end

    subgraph Root["Root Container (Control Plane)"]
        MA["Main Assistant"]
        WS["WebSocket Hub"]
        API["REST API"]
        DB["SQLite"]
        TLA["Team-A Lead"]
        TLB["Team-B Lead"]
    end

    subgraph TeamA["Team-A Container"]
        A1["Member 1"]
        A2["Member 2"]
        TLA1["Sub-Team-A1 Lead"]
    end

    subgraph TeamB["Team-B Container"]
        B1["Member 1"]
        B2["Member 2"]
    end

    subgraph SubTeamA1["Sub-Team-A1 Container"]
        SA1["Member 3"]
        SA2["Member 4"]
    end

    User --> Channels
    Channels --> MA
    MA --> WS
    WS --> TLA
    WS --> TLB
    TLA --> A1
    TLA --> A2
    TLA --> TLA1
    TLA1 --> SA1
    TLA1 --> SA2
    TLB --> B1
    TLB --> B2

    style Root fill:#f5f5f5,stroke:#616161
    style TeamA fill:#e8f5e9,stroke:#2e7d32
    style TeamB fill:#e3f2fd,stroke:#1565c0
    style SubTeamA1 fill:#fff3e0,stroke:#e65100
    style Channels fill:#fce4ec,stroke:#b71c1c
```

All inter-container communication flows through the root's WebSocket hub. There is no direct container-to-container communication. The root container runs the control plane services (API, database, WebSocket hub, channel adapters) in addition to hosting the main assistant and team lead agents.

---

## Key Principles

These principles guide every design decision in OpenHive.

### 1. Agent-as-Feature

Features are compositions of Teams + Agents + Skills + Triggers. Not coded services. Adding capability means writing skill files and creating teams, not shipping code. See [[Agent-as-Feature]].

### 2. Root = Control Plane

The root container orchestrates, validates, and audits. It is not a message bus or pass-through proxy. It enforces hierarchy, tracks the org chart, manages container lifecycle, and maintains the global task DAG. See [[Control-Plane]].

### 3. Two-Tier Routing

Code handles known patterns fast. LLM handles novel and ambiguous requests with judgment. The boundary between tiers shifts over time as agents identify recurring patterns.

### 4. Self-Developing Integrations

Agents create their own declarative integration configs by exploring APIs, generating YAML configs, and testing them. No human developer writes integration code. See [[Self-Developing-Integrations]].

### 5. Nested Workspaces

Physical disk mirrors team hierarchy. Parent containers see descendant workspaces. Deletion cascades naturally. No special file-sharing mechanisms needed.

### 6. Chain of Command

Each team lead creates its own sub-teams and defines their composition. Authority flows top-down: user to main assistant to team leads to members. Escalation flows bottom-up through the same chain. Agents never communicate laterally.

### 7. Safety Nets

Configurable limits prevent runaway behavior: `max_depth` caps nesting levels, `max_teams` caps teams per parent, agent timeouts cap execution duration, and heartbeat monitoring detects unresponsive containers. These are invariants enforced in code, not policies in skills.

### 8. Skill Conventions

Each SKILL.md file is capped at ~500 lines to keep skills focused and digestible for the LLM context window. Skills follow a standard format with metadata, trigger conditions, execution steps, and success criteria. See [[Skill-Standards]].

---

## Cross-References

| Topic | Page |
|---|---|
| Agent-as-Feature deep dive | [[Agent-as-Feature]] |
| Full architecture and component diagram | [[Architecture]] |
| Design invariants and rules | [[Design-Rules]] |
| Control plane internals | [[Control-Plane]] |
| Skill format and conventions | [[Skill-Standards]] |
| MCP tool catalog | [[MCP-Tools]] |
| Self-developing integrations | [[Self-Developing-Integrations]] |
| WebSocket protocol | [[WebSocket-Protocol]] |
| Architecture decision log | [[Architecture-Decisions]] |
