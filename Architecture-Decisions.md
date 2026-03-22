# Architecture Decisions

> **This document is the single source of truth for OpenHive architecture.** All architectural decisions, design rationale, and technical constraints are recorded here. Implementation code, comments, and other documentation should reference this document, not duplicate it. See the [repo's `CLAUDE.md`](https://github.com/owner/openhive/blob/main/CLAUDE.md) for developer conventions and code-level guidance.

This page is the Architecture Decision Record (ADR) log for OpenHive v2. Each entry documents a significant design choice, the context that motivated it, and the trade-offs it introduces. Decisions are numbered sequentially and carry a status.

For the design invariants and constraints that emerge from these decisions, see [[Design-Rules]]. For the overall architecture, see [[Architecture]].

---

## Format

Each decision follows this structure:

```
### D[N]: [Decision Title]

**Status:** Accepted | Superseded | Deprecated
**Context:** Why this decision was needed.
**Decision:** What was decided.
**Consequences:** What this means -- trade-offs, benefits, and risks.
```

---

## Decision Log

### D1: Skill-Centric Architecture

**Status:** Accepted

**Context:** The v1 design planned approximately 8,000-10,000 lines of TypeScript implementing coded state machines, DAG resolvers, and escalation chains. This created tight coupling between behavioral logic and infrastructure code, making the system difficult to modify. Every behavioral change required a code change, a build, and a deploy.

**Decision:** Invert the control relationship. The LLM decides (guided by skills), code provides I/O and guardrails. Skills are the primary abstraction for all behavioral decisions. Infrastructure code is reduced to approximately 4,000-5,000 lines of TypeScript that handles invariants only.

**Consequences:**
- Dramatically less code to maintain. The infrastructure layer shrinks by roughly half compared to v1 projections.
- Behavioral iteration is fast: editing a SKILL.md file takes effect on the next task without a code change or deployment.
- System quality depends heavily on skill authoring. Poorly written skills produce poor agent behavior, and there is no compiler to catch skill errors.
- See [[Skill-Standards]] for the skill format and authoring conventions that mitigate skill quality risks.

---

### D2: Agent-as-Feature Pattern

**Status:** Accepted

**Context:** Traditional software features require application code, CI/CD pipelines, and deployment infrastructure. Adding a capability means writing, testing, and shipping code. We want capabilities to emerge from agent collaboration rather than coded services.

**Decision:** A "feature" is defined as the composition of Teams + Agents + Skills + Triggers. There is no feature code and no deployment pipeline. Features are provisioned conversationally and become operational immediately.

**Consequences:**
- Zero-code feature creation. Users describe what they want; the system provisions it.
- Features are conversational to create, modify, and retire. No build artifacts, no release management.
- Feature "definitions" are distributed across config files (team.yaml, agent definitions, skill files, trigger configs), making them harder to version-control as a single unit compared to a traditional codebase.
- See [[Agent-as-Feature]] for the full treatment, worked examples, and lifecycle details.

---

### D3: Invariants in Code, Policies in Skills

**Status:** Accepted

**Context:** A clear framework is needed for deciding what logic belongs in TypeScript code versus what belongs in SKILL.md files. Without this framework, the boundary drifts over time and the system accumulates policy logic in code (making it rigid) or safety logic in skills (making it unreliable).

**Decision:** Code enforces invariants -- things that must always hold true regardless of context (security, isolation, data integrity, schema validation). Skills encode policies -- things that depend on judgment, context, and the specific situation (when to escalate, how to prioritize, what tone to use).

**Key Invariants Enforced in Code:**
- INV-01: RETIRED (team lead role eliminated)
- INV-02: All messages through root WS hub
- INV-03: No container-to-container communication
- INV-04: Single SQLite writer (root only)
- INV-05: Root spawns all containers
- INV-06: Same image everywhere
- INV-07: Per-agent memory (each agent has separate memory directory, `save_memory`/`recall_memory` tools enforce scope)
- INV-08: Team-scoped skill copies (workspace shadows common, no live references)
- INV-09: Invariants in code, policies in skills (this decision)
- INV-10: Root is a control plane

**Consequences:**
- Clear separation of concerns. Developers know where to put new logic without debate.
- Skills can be modified, replaced, or overridden without touching code and without risk to structural safety.
- Invariants are guaranteed regardless of what any skill says. A malformed or adversarial skill cannot bypass code-level enforcement.
- This split is codified as INV-09 in [[Design-Rules]].

---

### D4: Tool Reduction (26 to ~22)

**Status:** Accepted

**Context:** v1 defined 26 MCP tools including administrative tools (`get_config`, `update_config`, channel management), destructive tools (`delete_team`, `delete_agent`), and redundant tools (`dispatch_task` vs. `dispatch_task_and_wait`, separate `list_teams` and `list_tasks`). This created a large attack surface and complicated SDK configuration.

**Decision:** Reduce to approximately 22 tools. Administrative and destructive operations are moved to the config portal (a web UI for human administrators). Redundant tools are merged (e.g., `list_teams` folded into `inspect_topology`, `cancel_task` folded into `update_task_status`). Result consolidation moved from a tool to a skill (it is a judgment task, not an I/O operation).

**Consequences:**
- Smaller attack surface. Agents cannot delete teams or modify system configuration through tool calls.
- Simpler SDK configuration. Fewer tools means simpler `allowedTools` lists per role.
- Admin operations are separated from agent operations, enforcing a clear boundary between human governance and agent execution.
- Some operations that v1 agents could perform autonomously (like deleting a stale team) now require human intervention through the portal.
- See [[MCP-Tools]] for the full v2 tool catalog and the v1-to-v2 migration table.

---

### D5: Self-Developing Integrations with Staged Lifecycle

**Status:** Accepted

**Context:** Agents need to connect to external services (Slack, GitHub, email providers, APIs). Writing integration adapter code is slow, error-prone, and requires developer involvement for every new service. This bottleneck contradicts the Agent-as-Feature philosophy.

**Decision:** The LLM generates declarative integration configs (YAML) by reading external API documentation. Deterministic code validates the config against a constrained schema, sandboxes it for smoke testing, and executes it after user approval. The lifecycle is staged: propose, validate, smoke test, approve, activate, with rollback on failure.

**Consequences:**
- Agents can create integrations conversationally, without developer involvement.
- The human approval gate ensures safety. No integration goes live without explicit user confirmation.
- Expressiveness is limited to what declarative configs can describe (HTTP request/response patterns). Complex integration logic (multi-step OAuth flows, streaming protocols, binary data) may require helper scripts from `/app/common/scripts/`.
- See [[Self-Developing-Integrations]] for the full schema, lifecycle, and security model.

---

### D6: Two-Tier Routing

**Status:** Accepted

**Context:** Incoming requests must be routed to the correct team and agent. Some routes are predictable and recurring (e.g., GitHub webhooks always go to the code-review team). Others are novel or ambiguous (first-time requests, multi-team tasks, nuanced intent). A purely code-based router cannot handle novel requests; a purely LLM-based router wastes tokens on routine dispatches.

**Decision:** Use two routing tiers. Tier 1: code pattern-matches against configuration-defined mappings (team slug associations, webhook routes, keyword patterns). Tier 2: when no config mapping matches, the main assistant evaluates the request using its routing skill and makes a judgment call.

**Consequences:**
- Fast path for known patterns. Routine routing avoids LLM calls entirely.
- Graceful handling of unknown patterns. Novel requests receive full LLM reasoning.
- The boundary between tiers shifts over time. Agents can propose new slug mappings to move recurring patterns from Tier 2 to Tier 1, progressively reducing LLM overhead.
- See [[Architecture]] for the routing decision tree and flow diagrams.

---

### D7: Root as Control Plane

**Status:** Accepted

**Context:** In v1, root was evolving toward a pass-through message bus -- relaying messages without inspecting or validating them. This made it difficult to enforce security, maintain audit trails, and guarantee hierarchy invariants.

**Decision:** Root actively orchestrates, validates, and audits. Every tool call arriving via WebSocket is validated against the org chart before execution. Root is the single writer to SQLite (INV-04). Root manages all container lifecycle operations (INV-05). Root is the sole message router (INV-02).

**Implementation Details:**
- Docker socket mounted read-write for container lifecycle management (spawn, stop, restart)
- Root container is trusted and runs with standard permissions
- Non-root containers have no Docker socket access
- Sibling container pattern avoids Docker-in-Docker (DinD) complexity

**Consequences:**
- Centralized security enforcement. Authorization checks happen at one location, not distributed across containers.
- Single point of audit. Every dispatch, escalation, tool call, and state transition is logged through root.
- Potential bottleneck at scale. All traffic funnels through root. Mitigated by async message handling, batch log writes, and the fact that LLM inference (not routing) dominates latency.
- Root container is the trust anchor — compromise of root would affect the entire system. This is an accepted risk for a single-tenant deployment.
- This role is codified as INV-10 in [[Design-Rules]]. See [[Control-Plane]] for the full control plane internals.

---

### D8: Skill File Standards (500-Line Max, Supporting Files)

**Status:** Accepted

**Context:** Large skill files are problematic. They consume excessive LLM context window, are harder to maintain, and increase skill loading time. Without a size convention, skills tend to grow into monolithic documents covering multiple concerns.

**Decision:** Cap each SKILL.md file at approximately 500 lines. Supporting material (detailed API references, worked examples, helper scripts) lives in `docs/`, `examples/`, and `scripts/` subdirectories within the skill directory. The main SKILL.md references these files explicitly so the LLM loads them on demand (progressive disclosure).

**Consequences:**
- Faster skill loading. Smaller files fit more comfortably in context windows.
- Clearer organization. Each skill directory is a self-contained package with a clear entry point.
- Requires discipline in skill authoring. Authors must actively decompose large skills rather than letting them grow.
- This convention is codified as CON-12 in [[Design-Rules]]. See [[Skill-Standards]] for the full directory structure and authoring conventions.

---

### D9: Configurable Safety Nets

**Status:** Accepted

**Context:** v1 treated `max_depth` (team nesting limit) and `max_teams` (teams per parent) as hard architectural constraints baked into the codebase. Different deployments have different scale requirements, and changing these limits required code modification.

**Decision:** Safety limits are configurable constraints with sensible defaults. Defaults: `max_depth=3`, `max_teams=10`, `max_agents_per_team=5`. Each is tuneable per deployment via `openhive.yaml`. Changing a default requires a documented ADR entry.

**Consequences:**
- Flexibility for different use cases. A small personal deployment can run with tighter limits; an enterprise deployment can expand them.
- Prevents accidental runaway creation. Defaults are conservative enough to catch infinite loops without restricting normal use.
- Requires operators to understand the implications of raising limits (more containers, more memory, more WebSocket connections).
- These constraints are codified as CON-01 through CON-03 in [[Design-Rules]].

---

### D10: Main Assistant Creates Teams

**Status:** Accepted (updated -- supersedes chain-of-command model)

**Context:** Who should create teams? The original design had team leads creating sub-teams. With the elimination of the team lead role (D29), only the main assistant creates teams.

**Decision:** The main assistant creates all teams. Authority flows top-down: user to main assistant. Members cannot create teams. All creation requests route through root's container manager.

**Consequences:**
- Simpler hierarchy management. One entity (the main assistant) owns all team creation.
- Creation requests validate at root. Root checks depth limits (CON-01), team count limits (CON-02), and slug uniqueness before provisioning.
- See [[Architecture]] for the team creation flow diagram.

---

### D11: Nested Workspaces Mirror Team Hierarchy

**Status:** Accepted

**Context:** Team data (agent definitions, skills, work artifacts, memory) must be organized on disk. Options considered: flat directory with team prefixes, database-only storage, or physically nested directories mirroring the hierarchy.

**Decision:** Physical disk structure mirrors the team hierarchy. Each team's workspace is a subdirectory of its parent team's `teams/` directory. The root workspace lives at `.run/workspace/`. Every container mounts its workspace at the fixed path `/app/workspace`.

**Consequences:**
- Intuitive file organization. The directory tree directly represents the organizational tree.
- Easy to reason about isolation. A container's bind mount determines exactly what it can see.
- Easy to archive or delete entire team trees. Removing a directory cascades to all nested sub-teams.
- Parent teams can see child team files (subdirectories), but child teams cannot see parent workspaces (different bind mount). Sibling teams cannot see each other.
- See [[Control-Plane]] for the full workspace layout and container mount point table.

---

### D12: Declarative Integration Configs (Not Raw Code)

**Status:** Accepted

**Context:** Agents generating arbitrary code for integrations is a security risk. Arbitrary code execution inside containers could exfiltrate data, modify system state, or establish unauthorized network connections.

**Decision:** Integrations are defined as declarative YAML configs with a constrained schema. The schema supports HTTP method, URL, headers, body, auth, timeout, retry, rate limits, and an explicit domain allowlist. No raw code execution is permitted. Template interpolation is limited to direct property lookups (`{{auth.token}}`, `{{params.key}}`); no arbitrary expressions.

**Consequences:**
- Configs are sandboxable and auditable. The system knows exactly what network calls an integration will make.
- Limited expressiveness. Complex integrations requiring multi-step flows, stateful protocols, or binary data processing cannot be expressed in a single declarative config.
- Complex cases are handled by combining declarative configs with helper scripts from `/app/common/scripts/` (e.g., `http-client.ts` for multi-step request chains).
- This is a structural invariant enforced in code -- the integration executor only processes the declared schema fields. See [[Self-Developing-Integrations]] for the full schema.

---

### D13: Messaging-First UX

**Status:** Accepted

**Context:** Users need an interface to interact with the system. Options considered: custom web UI, CLI-first, messaging-first, or multi-modal.

**Decision:** Primary user interaction happens through messaging channels (Discord, Slack, email, WhatsApp). The system is messaging-first, not messaging-only: an admin config portal (React) exists for system administration, monitoring, and destructive operations that were removed from agent tools (D4). Users never need the portal for normal agent interaction.

**Consequences:**
- Users stay in familiar tools. No new application to install or learn.
- The frontend codebase is limited to the admin config portal (React). No operational UI exists for agent interaction -- users stay in their messaging platforms.
- Interaction is constrained by messaging platform limitations (message length, formatting, attachment types).
- The config portal handles admin use cases (team deletion, system configuration, log viewing) that do not fit the conversational model.

---

### D14: Single Unified Docker Image

**Status:** Accepted

**Context:** The system needs containers for root and for each team. Options considered: separate images per role (root image, team image), or a single unified image with role determined at runtime.

**Decision:** One Docker image (`openhive`) for all containers. The environment variable `OPENHIVE_IS_ROOT=true` activates root-only services (WebSocket hub server, SQLite database, REST API, Docker socket access, channel adapters). Non-root containers run the orchestrator, agent executors, and a WebSocket client.

**Implementation Details:**
- Base image: `node:22-bookworm-slim` (Debian bookworm-slim, ~150MB, glibc compatibility)
- Multi-stage build: builder stage compiles TypeScript; production stage contains compiled JS only
- Bun runs TypeScript directly at runtime for scripts; Node.js runs the compiled orchestrator
- `curl` installed via apt-get with `--no-install-recommends` for health checks (~1MB added)
- Image size ~15MB code + Node runtime + Bun runtime

**Consequences:**
- Simpler CI/CD. One image to build, test, tag, and push.
- Faster container spawning. The image is already pulled on the host; no additional download when creating new team containers.
- Larger image size. Every container carries the full codebase including root-only services, even though non-root containers do not activate them.
- This is codified as INV-06 in [[Design-Rules]].

---

### D15: Hub-and-Spoke WebSocket Topology

**Status:** Accepted

**Context:** Containers need to communicate with each other for task dispatch, escalation, and message relay. Options considered: mesh networking (every container connects to every other), pub/sub message broker, or hub-and-spoke through root.

**Decision:** All containers connect to root via a single WebSocket connection. There is no direct container-to-container communication. Root's WebSocket hub authenticates, authorizes, logs, and routes every message.

**Implementation Details:**
- Message rate limiting: 100 msg/s per connection with token bucket, burst capacity 100
- Write queue: 256 messages per connection before close
- ICC (inter-container communication) disabled at Docker network level
- All inter-container messages logged at root for audit

**Consequences:**
- Root sees all traffic, enabling centralized auditability and security enforcement.
- Single point of routing simplifies the communication model. No service discovery, no mesh management.
- Potential bottleneck at scale. All messages funnel through root's hub. Mitigated by async message handling and the fact that LLM inference dominates latency.
- ICC disabled at the Docker network level to enforce this invariant structurally, not just conventionally.
- This is codified as INV-02 and INV-03 in [[Design-Rules]]. See [[Control-Plane]] for the hub-and-spoke diagram.

---

### D16: Fixed Team Lead Placement

**Status:** Superseded by D29

**Context:** The team lead agent coordinates work between its parent context and its team's members. Where should it execute?

**Decision:** Originally, the lead always ran in the parent container. This decision has been superseded by D29 (Eliminate Team Lead Role). All agents now run in their team's own container. Only the main assistant runs in the root container.

**Consequences:**
- See D29 for the current architecture.

---

### D17: SQLite Single-Writer

**Status:** Accepted

**Context:** Multiple containers generate data that must be persisted (task states, messages, logs, memory entries). SQLite does not handle concurrent writers well -- write contention causes `SQLITE_BUSY` errors and can corrupt data without WAL mode.

**Decision:** Root is the only process that writes to SQLite (INV-04). Non-root containers send write requests to root via WebSocket. Root serializes all writes. The database runs in WAL (Write-Ahead Logging) mode to allow concurrent reads from multiple threads within the root process.

**Implementation Details:**
- Root queues writes in FIFO async queue to prevent `SQLITE_BUSY`
- Non-root containers have retry queue for writes during disconnection
- Heartbeat detection triggers reconnection and queue flush

**Consequences:**
- No write contention. All writes are serialized through a single process.
- WAL mode enables read concurrency. The web portal and query tools can read without blocking writes.
- All writes are centralized, creating a natural audit point. Every database mutation passes through root's validation layer.
- Write throughput is bounded by root's processing capacity. Mitigated by batch log writes (50-entry batches, 100ms flush interval) and the relatively low write volume of the system.
- Root is single point of failure for persistence; non-root writes are eventually consistent during reconnection.
- See [[Control-Plane]] for logging internals and batch writer details.

---

### D18: Claude Agent SDK (Not Claude Code CLI)

**Status:** Accepted

**Context:** OpenHive agents need a runtime to execute LLM-powered tasks. Two options from Anthropic: the Claude Code CLI (interactive, terminal-oriented, designed for human developers) or the Claude Agent SDK (programmatic, designed for headless agent systems with MCP tool support).

**Decision:** Use the Claude Agent SDK as the agent runtime. Each agent is an SDK instance configured with a system prompt, tool access, and skill files. The SDK provides built-in MCP server support, permission management via `settings.json`, and subagent execution via `context: fork`.

**Consequences:**
- Programmatic control. Agents are created, configured, and managed through code, not through a terminal interface.
- Native MCP support. The in-process MCP server (`openhive-tools`) runs without subprocess overhead.
- `permissionMode: bypassPermissions` is safe because agents operate in isolated containers with tool access controlled at the SDK and root hub levels.
- The SDK's `settingSources: ['project']` contract means all agent configuration comes from the workspace's `.claude/` directory, enabling the same orchestrator code to run identically in every container.
- See [[MCP-Tools]] for the SDK workspace contract and role-based configuration details.

---

### D19: Common Folder Baked into Image (Not Copied into Workspaces)

**Status:** Accepted

**Context:** All agents need access to shared skills, scripts, and templates. Options considered: copy the common folder into each workspace at team creation time, or bake it into the Docker image at a fixed path.

**Decision:** The `/app/common/` directory is baked into the Docker image via `COPY common/ /app/common/` in the Dockerfile. No volume mount is needed. Agents read from it directly at `/app/common/skills/`, `/app/common/scripts/`, `/app/common/templates/`. It is not copied into workspaces and not duplicated per agent.

**Implementation Details:**
- Dockerfile stage copies `common/` into the image at build time
- No runtime volume mount required — it's part of the image layers
- Workspace skills shadow common skills by name (D20)

**Consequences:**
- One copy per container (from image layer). No disk waste from duplication.
- No runtime configuration needed — common skills are always available at the fixed path.
- Updating common files requires building and deploying a new Docker image. This is intentional -- common files are infrastructure, not policy, and should change infrequently.
- Team-specific overrides use full file shadowing (D20) rather than modifying the common copy.
- See [[Control-Plane]] for the container filesystem layout.

---

### D20: Skill Override via Full File Shadow

**Status:** Accepted

**Context:** Teams need the ability to customize default behaviors provided by common skills. Options considered: merge-based override (team values override specific fields), inheritance chain (team skill extends common skill), or full file shadow (team file completely replaces common file).

**Decision:** When a team workspace contains a skill with the same directory name as a common skill, the team's version takes complete precedence. The common version is not loaded, not merged, and not consulted. This is full file shadowing.

**Implementation Details:**
- Skill loader resolves in order: team workspace first (`.claude/skills/<name>/`), then common (`/app/common/skills/<name>/`)
- Skills are team-scoped copies, not live references between teams
- Workspace skills shadow common skills by name (INV-08)

**Consequences:**
- Simple mental model. Either the team has the skill or the common version is used. No partial merging or field-level complexity.
- Teams have full control over any default behavior. A team's `escalation/SKILL.md` completely replaces the common `escalation/SKILL.md`.
- If the common skill is updated (via a new Docker image), teams with shadows do not inherit the update. Teams must manually review and update their shadows.
- Skill updates must be deployed to each team; storage overhead for skill copies.
- Mitigation: Common skills provide defaults; workspace skills are overrides.

---

### D21: File-First Integration Config Storage

**Status:** Accepted

**Context:** Activated integration configs need persistent storage. Options considered: database-only (store YAML in SQLite), file-only (store as workspace files), or hybrid (both).

**Decision:** Integration configs are stored as plain YAML files on disk at `workspace/integrations/<name>.yaml`. Previous versions are retained as `<name>.yaml.v<N>` for rollback. The database does not store integration config content.

**Consequences:**
- Configs are inspectable by both humans and agents. Standard file tools (Read, Edit) work directly on integration configs.
- Version history is visible in the filesystem. Rollback is a file rename operation.
- File storage inherits workspace isolation. Each team's integrations live in that team's workspace; cross-team access requires explicit sharing.
- No database schema needed for integration configs. Reduces schema complexity.
- See [[Self-Developing-Integrations]] for the storage layout and rollback mechanics.

---

### D22: Pluggable Log Sink Architecture

**Status:** Accepted

**Context:** The built-in logging targets (SQLite and stdout) are sufficient for single-node deployments but inadequate for production observability. Teams need to route logs to external services (Loggly, Elasticsearch, Datadog) without modifying infrastructure code. A fixed set of sinks cannot anticipate every deployment's monitoring stack.

**Decision:** The logging system uses a pluggable `LogSink` interface. Two sinks are built-in (SQLite and stdout/pino). Additional sinks are loaded at runtime from `workspace/plugins/sinks/` as JS modules paired with YAML config files. The main assistant creates these plugins on the fly -- end users do not fork the codebase.

**Consequences:**
- New log destinations are added conversationally ("send warn+ logs to Loggly") without code changes or container rebuilds.
- Plugin quality depends on the main assistant's code generation. Runtime shape validation catches malformed plugins, and one failing sink does not crash others (`Promise.allSettled` fan-out).
- Credentials can be stored directly in the plugin YAML (for simplicity) or resolved from the credential vault (for production security).
- See [[Control-Plane]] for the LogSink interface and plugin system details. See [[Configuration-Schemas]] for the plugin YAML schema.

---

### D23: SDK Hook-Based Logging Instrumentation

**Status:** Accepted

**Context:** Every tool call needs to be logged for auditability (D7). Manual `logger.log()` calls in each tool handler are error-prone (developers forget), inconsistent (different fields logged), and create coupling between tool logic and logging logic.

**Decision:** Use the Claude Agent SDK's `PreToolUse` and `PostToolUse` hooks to automatically instrument every tool call. Hooks are registered once per agent session at SDK init. `PreToolUse` logs the tool name, params, and agent AID. `PostToolUse` logs duration, result summary, and errors. No per-tool logging code is needed.

**Consequences:**
- Zero-effort tool logging. Adding a new MCP tool automatically gets logged without any logging code in the handler.
- Consistent log structure across all tools. Every tool call produces the same fields.
- Hook overhead is minimal (one function call per tool invocation) but adds to every tool call path.
- Hooks run in the agent container, so log entries are forwarded to root via WebSocket for SQLite persistence (INV-04).
- See [[Control-Plane]] for the hook implementation and log entry flow.

---

### D24: Hot-Reload Plugin System

**Status:** Accepted

**Context:** Log sink plugins need to be addable and updatable without restarting containers. Container restarts interrupt running agents and lose in-flight work. The main assistant needs to iterate on plugin code (fix bugs, adjust config) without disrupting operations.

**Decision:** The `PluginManager` watches `workspace/plugins/sinks/` with a filesystem watcher (500ms debounce). When files change, plugins are (re)loaded via dynamic `import()` with cache-busting query strings. New sinks are shape-validated and registered; removed sinks are closed gracefully.

**Consequences:**
- Zero-downtime plugin updates. The main assistant writes a file and it takes effect within 500ms.
- Dynamic `import()` with cache-busting (`?t=<timestamp>`) works in compiled JS (Node.js resolves the base path, ignores the query string for file loading but treats it as a different module for caching).
- No plugin versioning or rollback mechanism beyond filesystem operations (rename, delete).
- Security: plugins run in the same process as the agent. A malicious plugin could crash the process or exfiltrate data. Mitigated by the fact that only the main assistant writes plugins (not end users) and plugins are workspace-scoped (INV-08).
- See [[Control-Plane]] for the PluginManager implementation details.

---

### D25: Credentials in Plugin Config Files

**Status:** Accepted

**Context:** Log sink plugins need credentials (API tokens, endpoints) to connect to external services. The credential vault (`KeyManager`, AES-256-GCM encrypted) is the primary secret store, but requiring vault setup for every plugin adds friction -- especially during development or for simple deployments.

**Decision:** Plugin YAML configs support two credential patterns: direct values (`token: "abc123"`) and vault references (`token_env: LOGGLY_TOKEN`). Direct values are used as-is. Vault references (the `_env` suffix convention) are resolved from `KeyManager` at plugin load time. If both exist, the direct value takes precedence.

**Consequences:**
- Low friction for development. Drop a token in the YAML and the plugin works immediately.
- Production deployments use vault references for proper secret management.
- Direct credentials in YAML files are visible to anyone with workspace read access. This is acceptable because workspace access is already scoped per-team (INV-08) and the main assistant is the only entity writing these files.
- The `_env` suffix convention is consistent with integration config credential resolution (see [[Self-Developing-Integrations]]).
- See [[Configuration-Schemas]] for the plugin YAML schema and credential resolution rules.

---

### D26: Self-Evolution Lifecycle

**Status:** Accepted

**Context:** Agents need to detect problems, fix them, and learn from the outcomes without requiring human intervention for every step. The [[Self-Developing-Integrations]] pattern covers external connectivity, but the broader story -- agents that heal themselves, optimize their own workflows, and propose new capabilities -- had no documented framework.

**Decision:** Define a seven-stage self-evolution lifecycle (Detect, Analyze, Propose, Consult, Apply, Monitor, Learn) that governs all self-modification. Three distinct modes exist: self-healing (fix broken things), self-optimizing (improve working things), and self-extending (add new capabilities). The Consult stage is the mandatory user approval gate for high-risk changes. Low-risk actions (memory writes, follow-up tasks) can proceed autonomously. Every change must have a documented rollback path.

**Consequences:**
- Agents become proactive problem solvers, not just task executors. Issues are detected and addressed before users notice them.
- The Consult gate prevents autonomous runaway modification. No structural change (new teams, integrations, credentials) proceeds without explicit user approval.
- Self-evolution is a policy (encoded in skills), not an invariant (enforced in code), consistent with D3 (INV-09). This means agents with poorly written self-evolution skills may under-detect or over-propose.
- The PROPOSAL.md convention provides an audit trail of what agents wanted to change, why, and what the user decided.
- See [[Self-Evolution]] for the full lifecycle, worked examples, and consultation model.

---

### D27: Unified Extensibility Taxonomy

**Status:** Accepted

**Context:** The system has multiple extension mechanisms (skills, integrations, plugins, agent-as-feature, common overrides) documented across different pages. Without a unified view, it is unclear which mechanism to use for a given need, how they compose, or what boundaries separate extensible policy from fixed infrastructure.

**Decision:** Define five extension surfaces with explicit approval gates, authorship rules, and lifecycle models. Document the boundary between extensible policy (skills, integrations, plugins, teams, overrides) and fixed infrastructure (MCP tools, trigger types, channel adapters, common folder, Docker image). Provide a decision framework flowchart for choosing the right surface. Document how surfaces compose to form complete features.

**Consequences:**
- Clear guidance for when to use each extension mechanism. The decision flowchart eliminates guesswork.
- The explicit boundary between policy and infrastructure prevents scope creep in both directions (no one tries to add MCP tools at runtime; no one hardcodes behavioral policies in TypeScript).
- The composition model shows that non-trivial features span multiple surfaces, establishing the natural creation order (skills first, integrations second, agent-as-feature last).
- See [[Extensibility]] for the full taxonomy, decision framework, and composition examples.

---

### D28: Generalized Plugin Architecture

**Status:** Accepted

**Context:** Log sink plugins (D22) proved the pattern: JS module + YAML config + shape validation + hot-reload. The same pattern applies to other infrastructure extension points (channel adapters, trigger sources, metrics emitters) that need arbitrary code execution beyond what declarative configs can express.

**Decision:** Generalize the plugin system beyond log sinks. Define a `workspace/plugins/<type>/` directory convention with subdirectories per plugin type. Each type has a required interface (factory function returning a shape-checked object). The `PluginManager` watches all plugin directories with the same 500ms debounce and hot-reload lifecycle. Only log sinks are implemented in v2; future types (channel adapters, trigger sources, metrics emitters) follow the same pattern.

**Consequences:**
- One mental model for all plugins. The factory-function + YAML-config + shape-validation pattern is learned once and applies to every plugin type.
- Future plugin types can be added by defining a new interface and registering a new `PluginManager` watcher directory, without changing the core plugin architecture.
- All plugin types inherit the same security model: main-assistant-only authorship, workspace-scoped isolation, in-process execution.
- Implementing future types requires defining new interfaces and integrating with the corresponding infrastructure services (MessageRouter for channels, TriggerScheduler for triggers, etc.).
- See [[Plugin-System]] for the full plugin architecture, interface definitions, and future type specifications.

---

### D29: Eliminate Team Lead Role

**Status:** Accepted

**Context:** The team lead role added architectural complexity (INV-01 placement invariant, cross-container lead-member coordination, dual-role agents with `leads_team`) without proportional benefit. The lead's responsibilities -- task decomposition, result consolidation, escalation routing -- can be handled by the main assistant (for top-level coordination) and by members themselves (for subtask dispatch within their team). Removing the lead simplifies the container model, the escalation chain, the tool scope matrix, and the org chart.

**Decision:** Eliminate the `team_lead` role entirely. Two roles remain: `main_assistant` (runs in root, full tool access to all ~22 tools) and `member` (runs in a team container, access to 8 tools including `dispatch_subtask`). INV-01 is retired. The `leader_aid` field is removed from `team.yaml` and `create_team`. The `leads_team` field is removed from agent configs. Escalation is flat: member escalates to main assistant, main assistant escalates to user.

**Consequences:**
- Simpler container model. Root contains only the main assistant; all other agents run in team containers.
- Simpler escalation. No intermediate lead hop; members escalate directly to the main assistant.
- Fewer roles to configure and test. Tool scope matrix reduces from 3 columns to 2.
- The main assistant bears more coordination load. Mitigated by members having `dispatch_subtask` for intra-team work decomposition.
- D16 (Fixed Team Lead Placement) is superseded.
- INV-01 is retired in [[Design-Rules]].

---

## Decision Index

| ID | Title | Status | Primary Page |
|---|---|---|---|
| D1 | Skill-Centric Architecture | Accepted | [[Vision]], [[Skill-Standards]] |
| D2 | Agent-as-Feature Pattern | Accepted | [[Agent-as-Feature]] |
| D3 | Invariants in Code, Policies in Skills | Accepted | [[Design-Rules]] |
| D4 | Tool Reduction (26 to ~22) | Accepted | [[MCP-Tools]] |
| D5 | Self-Developing Integrations with Staged Lifecycle | Accepted | [[Self-Developing-Integrations]] |
| D6 | Two-Tier Routing | Accepted | [[Architecture]] |
| D7 | Root as Control Plane | Accepted | [[Control-Plane]] |
| D8 | Skill File Standards (500-Line Max) | Accepted | [[Skill-Standards]] |
| D9 | Configurable Safety Nets | Accepted | [[Design-Rules]] |
| D10 | Chain-of-Command Team Creation | Accepted | [[Architecture]] |
| D11 | Nested Workspaces Mirror Team Hierarchy | Accepted | [[Control-Plane]] |
| D12 | Declarative Integration Configs | Accepted | [[Self-Developing-Integrations]] |
| D13 | Messaging-First UX | Accepted | [[Architecture]] |
| D14 | Single Unified Docker Image | Accepted | [[Control-Plane]] |
| D15 | Hub-and-Spoke WebSocket Topology | Accepted | [[Control-Plane]] |
| D16 | Fixed Team Lead Placement | Superseded by D29 | [[Architecture]] |
| D17 | SQLite Single-Writer | Accepted | [[Control-Plane]] |
| D18 | Claude Agent SDK (Not CLI) | Accepted | [[MCP-Tools]] |
| D19 | Common Folder Baked into Image | Accepted | [[Control-Plane]] |
| D20 | Skill Override via Full File Shadow | Accepted | [[Skill-Standards]] |
| D21 | File-First Integration Config Storage | Accepted | [[Self-Developing-Integrations]] |
| D22 | Pluggable Log Sink Architecture | Accepted | [[Control-Plane]] |
| D23 | SDK Hook-Based Logging Instrumentation | Accepted | [[Control-Plane]] |
| D24 | Hot-Reload Plugin System | Accepted | [[Control-Plane]] |
| D25 | Credentials in Plugin Config Files | Accepted | [[Configuration-Schemas]] |
| D26 | Self-Evolution Lifecycle | Accepted | [[Self-Evolution]] |
| D27 | Unified Extensibility Taxonomy | Accepted | [[Extensibility]] |
| D28 | Generalized Plugin Architecture | Accepted | [[Plugin-System]] |
| D29 | Eliminate Team Lead Role | Accepted | [[Architecture]], [[Design-Rules]] |

---

## Cross-References

| Topic | Page |
|---|---|
| Design invariants and constraints | [[Design-Rules]] |
| System architecture and process flows | [[Architecture]] |
| Skill format and authoring conventions | [[Skill-Standards]] |
| MCP tool catalog and SDK contract | [[MCP-Tools]] |
| Control plane internals | [[Control-Plane]] |
| Self-developing integration pattern | [[Self-Developing-Integrations]] |
| Agent-as-Feature model | [[Agent-as-Feature]] |
| Framework philosophy | [[Vision]] |
