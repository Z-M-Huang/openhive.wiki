# Extensibility

> **OpenHive extends itself through LLM-guided evolution, not code deployments.**

All five extension surfaces share a single pattern: the LLM generates an artifact (skill file, YAML config, JS module, team definition), deterministic code validates it against a schema or contract, and the system loads it without restart. No code deployment. No image rebuild. No CI/CD pipeline.

This page is the unified view that ties the five surfaces together. It documents what can be extended, by whom, with what approval, and how the surfaces connect to form complete features. It also explicitly documents what **cannot** be extended at runtime and why.

The five surfaces evolved from the same philosophy but have different mechanisms, different approval gates, and different lifecycle models. Understanding when to use each -- and how they compose -- is essential for working with OpenHive effectively.

For how agents use these extension points to evolve their own capabilities, see [[Self-Evolution]].

---

## The Five Extension Surfaces

| Surface | Location | Format | Hot-Reload | Approval | Who Can Extend |
|---|---|---|---|---|---|
| Skills | `.claude/skills/` | Markdown + YAML frontmatter | Yes (500ms debounce) | Optional (if `self_evolve`) | Any agent with capability |
| Integrations | `integrations/` | Declarative YAML | Staged lifecycle | Yes (user approval) | Any agent |
| Log Sink Plugins | `plugins/sinks/` | JS module + YAML | Yes (500ms debounce) | No (main assistant only) | Main assistant |
| Agent-as-Feature | `teams/`, `.claude/agents/` | team.yaml, agent .md, trigger config | Container lifecycle | Yes (user approval) | Main assistant, leads |
| Common Overrides | `.claude/skills/` (shadows `/app/common/`) | Markdown | Yes (file watcher) | Optional | Any agent with `self_evolve` |

Each surface is described in detail below. The table is sorted by typical creation frequency: skills are the most commonly created extension, integrations and teams are less frequent, and plugins are rare.

---

### Skills

Skills are the primary extension mechanism. A skill is a Markdown file with YAML frontmatter that encodes a behavioral policy the LLM interprets at runtime. Writing a new `SKILL.md` file into `<workspace>/.claude/skills/<name>/` grants agents a new capability without modifying any TypeScript.

- **What it extends:** Agent behavior -- when to escalate, how to decompose tasks, what tone to use, how to interact with an external service.
- **When to use it:** Whenever the desired change is a behavioral policy, not an infrastructure invariant.
- **Key constraint:** Team-scoped isolation (INV-08). A skill written by Team A is invisible to Team B. Skills are local copies, never shared live references.
- **Detailed reference:** [[Skill-Standards]]

### Integrations

Integrations are declarative YAML configs that describe how to communicate with an external HTTP service. The LLM reads API documentation, generates the config, and the system validates, smoke-tests, and activates it through a staged lifecycle.

- **What it extends:** External connectivity -- adding new third-party service connections without writing adapter code.
- **When to use it:** When agents need to call an external API (Slack, GitHub, SendGrid, etc.).
- **Key constraint:** Every integration passes through a six-stage lifecycle including user approval. No integration activates without explicit human confirmation.
- **Detailed reference:** [[Self-Developing-Integrations]]

### Log Sink Plugins

Log sink plugins are JS modules paired with YAML config files placed in `plugins/sinks/`. They extend the logging system by adding new output backends (Loggly, Elasticsearch, custom endpoints) without modifying core code.

- **What it extends:** Log output destinations -- where log entries are sent beyond the built-in SQLite and stdout sinks.
- **When to use it:** When logs need to flow to an external observability platform.
- **Key constraint:** Only the main assistant can create plugins. The JS module must export a factory function returning a valid `LogSink` (shape-checked at load time).
- **Detailed reference:** [[Plugin-System]], [[Control-Plane]] (Logging section)

### Agent-as-Feature

A feature is the composition of `Team + Agents + Skills + Triggers`. Creating a new feature means provisioning a team, bootstrapping agents with role definitions, loading skills, and configuring triggers. The entire flow is conversational -- the user describes what they want, the assistant orchestrates creation.

- **What it extends:** System capabilities -- adding an entirely new functional domain (API monitoring, newsletter, code review).
- **When to use it:** When the desired capability requires dedicated agents collaborating on a recurring workflow.
- **Key constraint:** Team creation requires user approval. Container provisioning goes through root's lifecycle management (INV-05).
- **Detailed reference:** [[Agent-as-Feature]]

### Common Overrides

Any common skill shipped in `/app/common/skills/` can be overridden by placing a skill with the same directory name in `<workspace>/.claude/skills/`. The team version shadows the common version entirely (full file replacement, no merge).

- **What it extends:** Default behaviors -- customizing escalation policy, memory management, health reporting, or any other common skill for a specific team.
- **When to use it:** When a team needs behavior that diverges from the system-wide default.
- **Key constraint:** The common folder itself is read-only (baked into the Docker image, D19). Overrides are team-scoped; they do not propagate to other teams.
- **Detailed reference:** [[Skill-Standards]] (Shadow Mechanics section)

---

## Extension Surfaces Diagram

```mermaid
graph TB
    subgraph UserApproval["User Approval Required"]
        INT["Integrations<br/>(declarative YAML)"]
        AAF["Agent-as-Feature<br/>(team + agents + skills + triggers)"]
    end

    subgraph AgentAuto["Agent Autonomous (team-scoped)"]
        SK["Skills<br/>(SKILL.md files)"]
        CO["Common Overrides<br/>(shadow /app/common/)"]
    end

    subgraph MainOnly["Main Assistant Exclusive"]
        LSP["Log Sink Plugins<br/>(JS module + YAML)"]
    end

    SK -.->|"skills power"| AAF
    INT -.->|"connectivity for"| AAF
    CO -.->|"customizes defaults for"| SK

    style UserApproval fill:#fff3e0,stroke:#e65100
    style AgentAuto fill:#e8f5e9,stroke:#2e7d32
    style MainOnly fill:#e3f2fd,stroke:#1565c0
```

---

## What Cannot Be Extended at Runtime

These components are fixed at image build time. They are infrastructure invariants, not policies, and follow INV-09: invariants live in code.

| Component | Count / Scope | Why It Is Fixed |
|---|---|---|
| MCP tools | ~22 tools, compiled into image | Tools are the I/O boundary between LLM and infrastructure. They enforce schemas, authorization, and audit logging. Allowing runtime tool creation would bypass validation invariants (INV-09). |
| Trigger types | 4 fixed: `cron`, `webhook`, `channel_event`, `task_completion` | The trigger scheduler is code-level infrastructure that manages timers, HTTP endpoints, and event subscriptions. Adding a trigger type requires new scheduler logic. Future plugin-based trigger sources may relax this constraint (see D28, [[Plugin-System]]). |
| Channel adapters | Discord, Slack, email, CLI, etc. | Adapters require platform SDKs, OAuth flows, and persistent connections. They are not declarative and cannot be described in YAML. Future plugin-based channel adapters may relax this constraint (see D28, [[Plugin-System]]). |
| Common folder | `/app/common/` (read-only) | Part of the Docker image. Contains baseline skills, scripts, and templates. This is infrastructure, not policy (D19). Teams override via shadowing, not modification. |
| Docker image contents | Single `openhive` image (INV-06) | Immutable infrastructure. The same image runs in every container. Changes require a new image build and redeployment. |

The boundary is deliberate: everything above the line (skills, integrations, plugins, teams) encodes **policy** -- how agents should behave, what services to connect to, how to organize work. Everything below the line (tools, triggers, adapters, common folder, image) encodes **infrastructure** -- the I/O primitives and safety mechanisms that policy depends on. Allowing runtime changes to infrastructure would undermine the guarantees that make runtime policy changes safe. D28 accepted the principle of generalizing plugins beyond log sinks; future plugin types (channel adapters, trigger sources) may shift some items from the fixed column to the extensible column. Until those plugin types are implemented, the boundary above holds.

Note the asymmetry: there are more things that **cannot** be extended than things that can. This is intentional. A small, fixed infrastructure surface makes the extensible policy surface safe to change freely. If the tools themselves could be redefined at runtime, no amount of skill validation would guarantee correct behavior.

### The Extension Boundary Visualized

```
  Extensible at runtime (policy)          Fixed at build time (infrastructure)
  --------------------------------        -----------------------------------
  Skills (.claude/skills/)                MCP tools (~22, compiled)
  Integrations (integrations/)            Trigger types (4 fixed)
  Log Sink Plugins (plugins/sinks/)       Channel adapters (platform SDKs)
  Agent-as-Feature (teams/, agents/)      Common folder (/app/common/)
  Common Overrides (shadowing)            Docker image contents
```

---

## Why Approval Gates Differ

The approval model is risk-based. Each surface carries different risk characteristics, and the approval requirement matches the risk level.

| Surface | Risk Level | Risk Factors | Approval |
|---|---|---|---|
| Integrations | HIGH | External network calls, credential use, third-party data exposure, domain allowlist implications | User approval required |
| Agent-as-Feature | MEDIUM | Organizational impact, container resource consumption, persistent infrastructure changes | User approval required |
| Log Sink Plugins | MEDIUM | External network calls (log data leaves the system), but author is trusted (main assistant only) | No gate (trusted author) |
| Skills | LOW | Local behavioral policies, team-scoped, reversible (delete the file), no external calls | Optional gate |
| Common Overrides | LOW | Same as skills; additionally scoped to a single team, does not affect other teams | Optional gate |

The pattern: anything that opens an external network connection or consumes infrastructure resources generally requires user approval. The exception is log sink plugins, where restricted authorship (main assistant only) replaces the approval gate. Anything that only changes local behavioral policy within a team boundary does not require approval.

This model is designed to maximize agent autonomy within safe boundaries. Skills and overrides -- the most frequently created extensions -- require no human intervention by default. This keeps the self-evolution loop tight (see [[Self-Evolution]]). Integrations and teams -- less frequent but higher impact -- require a human checkpoint. Plugins sit in between: restricted to the main assistant (trusted author) but no per-creation gate.

---

## Extension Decision Framework

Use this flowchart to determine which extension surface fits your need. Start at the top and follow the branches based on what you are trying to achieve.

```mermaid
flowchart TD
    START["Need to extend OpenHive"]
    WHAT{"Changing behavior<br/>or adding connectivity?"}
    BEHAV{"External service<br/>involved?"}
    CONN{"Infrastructure<br/>concern?"}
    SCOPE{"Team-specific<br/>or global?"}

    SKILL["Use a Skill<br/>(.claude/skills/)"]
    INTEG["Use an Integration<br/>(integrations/)"]
    PLUGIN["Use a Plugin<br/>(plugins/sinks/)"]
    FEAT["Use Agent-as-Feature<br/>(teams/ + agents/)"]
    OVERRIDE["Use a Common Override<br/>(.claude/skills/ shadowing)"]

    START --> WHAT
    WHAT -- "Behavior" --> BEHAV
    WHAT -- "Connectivity /<br/>new capability" --> CONN
    BEHAV -- "Yes" --> INTEG
    BEHAV -- "No" --> SCOPE
    SCOPE -- "Team-specific" --> SKILL
    SCOPE -- "Override a<br/>system default" --> OVERRIDE
    CONN -- "Yes (logging,<br/>observability)" --> PLUGIN
    CONN -- "No (new feature<br/>domain)" --> FEAT
```

---

## How Extensions Compose

A real feature typically combines multiple extension surfaces. Here is the API Monitoring example from [[Agent-as-Feature]], annotated with the surface each component uses.

```
Feature: API Monitoring
  +-- Team: api-monitor-team              (Agent-as-Feature)
  +-- Agents: health-checker, alerter     (Agent-as-Feature)
  +-- Skills: http-monitoring             (Skill -- custom, team-scoped)
  +-- Triggers: cron */5 * * * *          (Built-in trigger type, configured in team.yaml)
  +-- Integration: slack-alerts           (Integration -- declarative YAML)
  +-- Log Sink: loggly                    (Plugin -- JS module for warn+ routing)
```

Each surface contributes one layer:

| Layer | Surface Used | What It Provides |
|---|---|---|
| Organizational structure | Agent-as-Feature | Team boundary, agent roles, trigger wiring |
| Behavioral policy | Skill | How health-checker evaluates endpoints, when alerter fires |
| External connectivity | Integration | Slack API access for posting alert messages |
| Observability | Log Sink Plugin | Routing warn+ logs to Loggly for external dashboarding |
| Scheduling | Built-in trigger | Cron infrastructure fires the check every 5 minutes |

No single surface is sufficient for a non-trivial feature. The surfaces compose because they operate at different abstraction levels: organizational (teams), behavioral (skills), connectivity (integrations), and infrastructure (plugins, triggers).

### Composition Order

When building a feature that spans multiple surfaces, the natural creation order follows dependency:

1. **Skills first.** Write the behavioral policies agents will need. These have no external dependencies and activate via hot-reload.
2. **Integrations second.** Create the external connectivity configs. These require the staged lifecycle (validate, smoke test, approve) and may take several minutes.
3. **Agent-as-Feature last.** Provision the team, bootstrap agents that reference the skills, configure triggers that activate the workflow, and wire integrations into the agent definitions.

This order ensures that by the time agents start, every capability they reference is already active. Reversing the order (creating the team first) works but means agents will lack skills or integrations until those are provisioned, requiring a second pass.

In practice, the conversational lifecycle (Agent-as-Feature) handles this ordering automatically. When the main assistant provisions a feature, it writes skills first, creates integrations next, and scaffolds the team last. The user does not need to manage the ordering -- the assistant follows the dependency chain.

### Second Example: Newsletter

```
Feature: Daily Newsletter
  +-- Team: newsletter-team                (Agent-as-Feature)
  +-- Agents: news-gatherer, summarizer,
      email-sender                         (Agent-as-Feature)
  +-- Skills: rss-parsing, summarization,
      email-composition                    (Skill -- team-scoped)
  +-- Triggers: cron 0 8 * * *            (Built-in trigger type)
  +-- Integration: sendgrid               (Integration -- SMTP delivery)
  +-- Common Override: custom-escalation   (Override -- team-specific escalation policy)
```

Here, all five extension surfaces participate. The `custom-escalation` override shadows the common escalation skill so that newsletter agents escalate to the team lead immediately on any external API failure, rather than retrying per the default policy. This demonstrates the layering: infrastructure primitives (triggers, tools) are fixed, while everything above them -- behavior, connectivity, organization, defaults -- is customizable per team.

---

## Extension Lifecycle Comparison

The five surfaces follow three distinct lifecycle models.

### 1. Hot-Reload (Skills, Log Sink Plugins, Common Overrides)

```
Write file --> File watcher (500ms debounce) --> Validate --> Active
```

The simplest lifecycle. An agent writes a file to the workspace. The file watcher detects the change after a 500ms debounce window (CON-04), the system validates the artifact (YAML frontmatter for skills, `LogSink` shape check for plugins), and the new capability is active within seconds. No approval gate in the default configuration. Reversal is equally simple: delete the file.

Hot-reload is designed for tight feedback loops. An agent can author a skill, test it in the next task, refine it, and iterate -- all within a single session. The debounce prevents partial writes from triggering validation on incomplete files.

### 2. Staged (Integrations)

```
Propose --> Validate --> Smoke Test --> Approve --> Activate --> [Rollback]
```

The most rigorous lifecycle. Six stages, none skippable. The LLM generates a declarative YAML config (`create_integration`), code validates schema conformance and domain allowlists, a sandbox smoke test confirms the external service responds (`test_integration`), the user reviews and approves, and the config is written to the workspace and registered with the control plane (`activate_integration`). If the integration fails in production, automatic rollback to the previous version (stored as `<name>.yaml.v<N>`) is available.

The staged lifecycle exists because integrations open external network connections and use credentials. Each stage adds a layer of confidence: schema validation catches structural errors, domain allowlists prevent unintended network access, smoke testing catches runtime failures, and user approval catches intent mismatches. See [[Self-Developing-Integrations]] for full stage details.

### 3. Conversational (Agent-as-Feature)

```
User describes --> Agent creates team/agents/skills/triggers --> Operational
```

The most complex lifecycle, but the simplest from the user's perspective. The user describes what they want in natural language. The main assistant proposes a team structure, the user approves or adjusts, and the system provisions the team: scaffolds workspace, writes config files, spawns Docker container, starts agents, loads skills, arms triggers. The feature is operational immediately with no deployment pipeline.

Under the hood, conversational provisioning orchestrates all three layers: it writes skill files (hot-reload), may create integration configs (staged), and scaffolds the team infrastructure (container lifecycle). The conversational model is a composition of the other two lifecycles, coordinated by the main assistant.

Modification follows the same conversational pattern -- the user describes the desired change, the assistant determines which surfaces need updating, and applies the changes. Adding an agent to an existing team is a hot-reload operation (write agent definition, update team.yaml). Adding external connectivity is a staged operation (new integration config through the full lifecycle). The assistant selects the appropriate lifecycle automatically. See [[Agent-as-Feature]] for the full provisioning flow.

---

## Lifecycle Comparison Table

| Property | Hot-Reload | Staged | Conversational |
|---|---|---|---|
| Surfaces | Skills, Plugins, Overrides | Integrations | Agent-as-Feature |
| Time to active | Seconds | Minutes (includes smoke test + approval) | Minutes (includes container provisioning) |
| Approval required | Optional | Always (user) | Always (user) |
| Rollback mechanism | Delete file | Version files (`.yaml.v<N>`) | Delete team (cascade) |
| Validation | Schema/shape check | Schema + domain allowlist + sandbox test | Org chart limits (CON-01, CON-02, CON-03) |
| Restart required | No | No | No (new container, existing containers unaffected) |

All three models share one property: **zero-downtime extension**. No existing agent, team, or container is interrupted when a new extension is loaded. Hot-reloaded skills become available at the next task. Staged integrations activate alongside existing ones. New teams run in new containers without affecting existing teams. This is a consequence of the container-per-team architecture (see [[Architecture]]) and the file-first storage model.

---

## The Unified Pattern

Despite their differences, all five surfaces follow the same fundamental pattern. This is the core extensibility contract of OpenHive.

```
1. LLM generates artifact    (skill file, YAML config, JS module, team blueprint)
2. Code validates artifact    (schema check, shape check, domain allowlist, org chart limits)
3. System loads artifact      (file watcher, staged activation, container provisioning)
4. No restart required        (hot-reload, staged rollout, or new container)
```

This pattern is a direct consequence of INV-09 (invariants in code, policies in skills). The LLM handles the judgment-heavy work of deciding *what* to create. Code handles the safety-critical work of deciding *whether it is valid*. The system handles the operational work of making it active. At no point does a human need to write code, build an image, or run a deployment pipeline.

---

## Security Implications of Extensibility

Each extension surface introduces a specific risk vector. The security model addresses each one.

| Surface | Risk Vector | Mitigation |
|---|---|---|
| Skills | Prompt injection via skill content | Team-scoped isolation (INV-08); skills only affect agents in the authoring team's workspace |
| Integrations | Credential exposure, unauthorized external calls | Credential vault (AES-256-GCM), domain allowlist enforcement, sandbox smoke testing, user approval gate |
| Log Sink Plugins | Data exfiltration via log content | Main-assistant-only authorship, redaction pipeline strips sensitive fields before entries reach any sink |
| Agent-as-Feature | Resource exhaustion from unbounded team/agent creation | Rate limiting (max 5 team creates/min), org chart limits (CON-01, CON-02, CON-03), user approval |
| Common Overrides | Degraded safety behavior (e.g., weakened escalation) | Optional approval gate when `self_evolve` is enabled; override is team-scoped and does not affect other teams |

Two principles govern the overall security model:

1. **Defense in depth.** No single mechanism is relied upon exclusively. Validation in code, isolation by container, and approval by human form independent layers. Compromising one layer does not grant access to the others.
2. **Least privilege by default.** Extensions operate within the narrowest scope possible. Skills affect only their team. Plugins are restricted to a single trusted author. Integrations require explicit domain allowlists that cannot change without repeating the full staged lifecycle.

The layered approach ensures that no single extension surface can compromise the system without bypassing multiple independent safeguards. The fixed infrastructure boundary (MCP tools, trigger types, channel adapters) provides the foundation: because the I/O primitives themselves cannot be redefined at runtime, the validation they perform is always trustworthy.

See [[Control-Plane]] for the credential vault and redaction details, and [[Design-Rules]] for the full invariant list.

---

## Cross-References

| Topic | Page |
|---|---|
| How agents use extension points to evolve | [[Self-Evolution]] |
| Integration lifecycle, schema, security model | [[Self-Developing-Integrations]] |
| Control plane logging and plugin system | [[Control-Plane]] |
| Skill format, hot-reload, shadow mechanics | [[Skill-Standards]] |
| Feature composition model | [[Agent-as-Feature]] |
| Log sink plugin interface and hot-reload | [[Plugin-System]] |
| Design invariants (INV-09, INV-05, INV-06, INV-08) | [[Design-Rules]] |
| Architecture decision log | [[Architecture-Decisions]] |
