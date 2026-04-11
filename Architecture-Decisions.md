# Architecture Decisions

This is a living document. New ADRs are added as the system evolves. Superseded decisions are marked as **Superseded** — they are never deleted, because the reasoning still has value.

---

### ADR-1: Single Container over Docker-per-Team

**Status:** Accepted

**Context:** Early designs considered spinning up a separate Docker container per team to achieve process-level isolation. This would mirror how some multi-agent systems partition workloads by process boundary.

**Decision:** Run the entire system in a single Docker container. The AI SDK session engine provides per-session isolation via scoped `cwd`, tool guards, and MCP server configuration. No OS-level container boundary is needed between teams.

**Consequences:**
- Simpler deployment: one image, one container, one restart policy.
- Lower resource overhead: no per-team container lifecycle management.
- Isolation is cooperative (tool-guard-level), not enforced by the OS kernel. This is an explicit trust-model trade-off — see ADR-12.
- A bug that escapes tool-guard isolation has no container boundary to stop it. Mitigated by defense-in-depth guards and tool allowlists.

---

### ADR-2: Organization MCP Server over Agent Teams (SDK Feature)

**Status:** Superseded by ADR-22

**Context:** The AI SDK supports tool definitions that can wrap `generateText()` calls as subagents. An alternative was to use this feature exclusively to represent the full org hierarchy.

**Decision:** Implement a custom Organization MCP Server (~500 lines) as the control plane for the agent hierarchy. The Org MCP owns session spawning (`spawn_team`), delegation (`delegate_task`), escalation (`escalate`), messaging (`send_message`), status (`get_status`), and shutdown (`shutdown_team`). Subagent tool definitions are used for lightweight subagents within a single team session only.

**Consequences:**
- The Org MCP supports unlimited tree depth. Subagent tools are flat (one session, one level).
- All cross-team communication is mediated by the Org MCP, enabling audit logging and scope enforcement at a single point.
- The control plane is explicit code, not implicit SDK behavior. This makes escalation path enforcement, routing, and task queuing deterministic.
- Adds ~500 lines of code that must be maintained. The trade-off is accepted: this is the system's core invariant enforcer.

---

### ADR-3: Rules-First over Code-First Architecture

**Status:** Accepted

**Context:** v2 encoded agent behavior in ~4,000–5,000 lines of TypeScript. Behavior changes required code changes, test runs, and deployments.

**Decision:** Agent behavior is defined in markdown rule files. System prompts are assembled from rule files at session spawn time. Code handles only structural concerns: session lifecycle, routing, enforcement, and persistence. Rules define what agents do, how they behave, and what they prioritize.

**Consequences:**
- Behavior changes are file edits, not deployments. Non-engineers can modify agent behavior.
- Rules can conflict. Conflict detection must happen at load time, not runtime (see rule validation requirement).
- The rule cascade (org-rules/ → team-rules/) is a code-enforced contract. Agents cannot unilaterally override it.
- The codebase shrinks dramatically. The rule corpus grows over time.

---

### ADR-4: Tool Wrapper Pattern and Governance Guards for Invariant Enforcement (Defense in Depth)

**Status:** Accepted (updated — SDK hooks replaced by inline guards + withAudit() wrappers)

**Context:** The system must prevent agents from reading files outside their workspace, logging secrets, or taking actions outside their tool allowlist.

**Decision:** Enforce invariants at two layers: (1) inline guards in each tool's `execute()` function (`assertInsideBoundary()`, `assertGovernanceAllowed()`, `assertBashSafe()` from tool-guards.ts) that block prohibited operations before execution, and (2) `withAudit()` wrappers (tool-audit.ts) that log all tool calls with credential scrubbing. No single layer is trusted alone.

**Consequences:**
- Guard functions are called directly inside each tool — no separate interception layer that can be bypassed.
- ~350 lines of guard + audit code (tool-guards.ts: 229 lines, tool-audit.ts: 117 lines).
- Audit log becomes the authoritative record. Anomalies in audit output are detectable even if a guard is bypassed.
- Never rely on a single enforcement point. This is a hard design rule.

---

### ADR-5: config.yaml for Team Manifest with Inline API Keys via Provider Profiles

**Status:** Accepted (updated — `.env` files replaced by provider-resolver; credentials section superseded by ADR-32)

**Context:** Team configuration needs to specify scope, allowed tools, MCP servers, provider profile, and credentials. Storing secrets inline in config.yaml would risk accidental exposure in version control or log output. An earlier iteration stored actual secret values in per-team `/data/secrets/{team}.env` files; this was replaced in the three-tier data model (see ADR-17).

**Decision:** `config.yaml` is the team manifest. It contains tool allowlists, MCP server references, and a `provider_profile` name. Scope keywords have moved to the SQLite `scope_keywords` table (see ADR-20). Actual API keys are stored inline in the admin-managed provider config (`/data/config/providers.yaml`) and resolved by the provider-resolver at spawn time into `SecretString[]` values. There are no per-team `.env` files. The Org MCP injects resolved credentials as session `env`, wrapped in `SecretString` so they are scrubbed from all log output.

**Consequences:**
- config.yaml is safe to version-control and inspect. No secrets in it.
- API keys are centrally managed by admins in `/data/config/providers.yaml` (config volume), not scattered in per-team files.
- The Org MCP and provider-resolver own resolution — teams never see raw secret values directly.
- Credential scrubbing targets the `SecretString[]` set built at spawn time; no pattern registry needed beyond that set.
- Removing per-team `.env` files simplifies the filesystem layout: `.run/` is pure runtime state, `/data/` is admin config.

---

### ADR-6: Deny-by-Default Tool Allowlists per Team

**Status:** Accepted

**Context:** An earlier design gave all teams access to all SDK tools and restricted behavior through rules alone. GPT-5.4 review flagged this as insufficient: a rule violation could grant a team access to tools it should never have.

**Decision:** Each team's `config.yaml` specifies an explicit `allowed_tools` list. Any tool not on the list is blocked by the Org MCP and tool-guard layer. The default is deny. Teams must explicitly opt in to each tool (e.g., `Bash`, `Write`, MCP tool patterns like `mcp__loggly-mcp__*`).

**Consequences:**
- Tool access is code-enforced, not rule-enforced. Rules alone cannot grant tool access.
- New MCP server tools must be explicitly added to allowlists before a team can use them.
- Reduces blast radius of compromised or misbehaving agents significantly.
- Config management overhead: allowlists must be updated when teams legitimately need new tools.

---

### ADR-7: Trigger Engine over SDK Scheduling (SDK Has No Built-in Cron)

**Status:** Accepted

**Context:** Several team workflows require scheduled execution (e.g., nightly health checks, periodic log reviews). The AI SDK provides no built-in scheduling or cron capability.

**Decision:** Implement a Trigger Engine (~250 lines) in the bootstrap layer. It supports three trigger types via a formal TypeScript interface: `schedule` (cron), `message`, and `keyword`. Trigger configs are stored in the SQLite `trigger_configs` table and managed via 6 MCP tools (`create_trigger`, `enable_trigger`, `disable_trigger`, `list_triggers`, `test_trigger`, `update_trigger`). At startup, `loadFromStore()` loads all active triggers from SQLite. When a trigger fires, it calls `delegateTask(team, task)` to enqueue in the task queue. SQLite-backed deduplication and per-source rate limiting prevent duplicate task injection. A circuit breaker automatically disables triggers after consecutive failures.

**Consequences:**
- Scheduling is a first-class system feature, not an afterthought.
- The formal `Trigger` interface makes adding new trigger types straightforward.
- Deduplication state persists across restarts (SQLite). Trigger events are idempotent.
- The Trigger Engine is custom code that must be tested. Failure modes: missed triggers (cron drift), duplicate tasks (dedup failure), runaway schedule execution.

---

### ADR-8: Credential Scrubbing in Logs as Hard Requirement

**Status:** Accepted

**Context:** Structured logs record every tool call, session spawn, and audit wrapper execution. Secret values (API keys, tokens, passwords) could appear in log output if passed as arguments or returned in tool results.

**Decision:** Credential scrubbing is a non-negotiable hard requirement. All secrets are wrapped in a `SecretString` class whose `toString()` method returns `[REDACTED]`. The `withAudit()` wrapper (tool-audit.ts) and `credential-scrubber.ts` intercept log output and scrub known secret patterns before any transport (stdout, file, external). Credential extraction is centralized via `extractStringCredentials()` in `domain/credential-utils.ts`. Raw secret values must never appear in any log.

**Consequences:**
- Audit logs are safe to share and ship to external log aggregators.
- `SecretString` must be used everywhere secrets are handled. Bypassing it (e.g., string interpolation) creates a gap. Code review must enforce this.
- Scrubbing adds minor processing overhead per log line. Acceptable at expected log volumes.
- If a secret pattern is not registered, it will not be scrubbed. Secret registration must be part of the secret injection process.

---

### ADR-9: Priority Admission-Order Task Queue (No Mid-Task Preemption)

**Status:** Accepted

**Context:** Each team runs one session. Multiple callers may delegate tasks to the same team concurrently. A naive FIFO queue ignores urgency. Preemption (interrupting a running task for a higher-priority one) was considered but creates complex rollback and consistency problems.

**Decision:** Each team has a priority admission-order queue managed by the Org MCP in SQLite. Tasks are ordered by priority level, then FIFO within the same priority. Once a task starts executing, it runs to completion — no preemption. Only _pending_ tasks can be reordered. Queue depth and current task are visible via `get_status`.

**Carve-out (ADR-34):** The trigger engine may abort a trigger's own stale session when the overlap policy requires replacement. This is not cross-task preemption — it is the engine reclaiming a stuck resource of the same trigger. The no-preemption guarantee for cross-task priority ordering is unaffected. See [[Triggers#Cancellation Mechanism]].

**Consequences:**
- High-priority tasks jump the queue, but never interrupt a running task. Callers must account for this.
- No rollback logic needed. Task state machine is simple: pending → running → done/failed/cancelled (cancelled added by ADR-34 for overlap policy).
- A long-running low-priority task blocks all queued tasks until it finishes. This is a known trade-off.
- Queue state persists in SQLite. On restart, pending tasks are re-queued.

---

### ADR-10: Disposable Sessions with Durable Workflow State in SQLite

**Status:** Accepted

**Context:** AI SDK `streamText()` sessions are ephemeral by design. Depending on session continuity for workflow state creates fragility: a crash loses all in-flight state.

**Decision:** Sessions are explicitly treated as disposable. No workflow state lives only in a session. All durable state — org tree (parent/child relationships), task queues, team status, trigger dedup state, escalation correlation IDs, memory entries — is persisted to SQLite. On restart, the org tree is loaded from SQLite, sessions are re-spawned fresh from `config.yaml`, and pending tasks are re-queued from durable state. Memory (context continuity) is in SQLite per-team, not in sessions.

**Consequences:**
- Restarts are clean and deterministic. No partial session state to reconcile.
- Re-spawning sessions on restart means agents re-read their rules and memory fresh. This is a feature, not a bug.
- SQLite is a single point of failure. Nightly automated backups are required (see pre-mortem requirement). Key stored separately from data.
- Session IDs are never persisted. If a session dies mid-task, the task is marked failed and re-queued.

---

### ADR-11: Central Approved Provider Profiles (Not Per-Team Raw Config)

**Status:** Accepted

**Context:** Teams need to select an AI provider and model. Allowing teams to specify raw API URLs and keys in config.yaml creates security and governance risk: a team could point at an unapproved model or leak keys.

**Decision:** Provider configuration is centrally managed in `/data/config/providers.yaml` (admin-managed, not team-managed). This file defines named profiles (e.g., `default-sonnet`, `default-haiku`, `oauth`) with provider URL, API key reference, and model. Teams select a profile by name in config.yaml: `provider_profile: default-sonnet`. Teams cannot specify raw URLs or inline keys. The Org MCP resolves the profile and sets the appropriate session environment variables.

**Consequences:**
- Admins control which models and providers are approved. Teams cannot circumvent this.
- Switching all teams to a new model version is a one-line change in providers.yaml.
- Teams have no visibility into raw API keys. Keys are resolved by the Org MCP at spawn time.
- Adds an admin-managed file that must be kept in sync with available provider credentials.

---

### ADR-12: Cooperative Isolation Model (SDK-Level, Not OS-Level)

**Status:** Accepted

**Context:** Isolation between teams could be enforced at the OS level (separate containers, separate processes, mandatory access controls) or at the SDK/application level (scoped `cwd`, `env`, hook-enforced boundaries, deny-by-default tool allowlists).

**Decision:** v3 uses cooperative isolation at the SDK level. Each team session gets a scoped `cwd`, scoped `env` (only its own resolved secrets), scoped MCP servers (only tools it is allowed), and guard-enforced file path boundaries. This is an explicit trust-model choice: teams are expected to operate within their boundaries, and the tool guards + audit wrappers enforce the contract.

**Consequences:**
- A sufficiently motivated or buggy agent that finds an SDK escape path has no OS boundary to stop it. This risk is accepted for v3. The mitigation is defense-in-depth (tool guards + tool allowlists + audit wrappers) and the assumption that the Claude model is cooperative.
- Single-container deployment is simple and cheap to operate.
- If the cooperative model proves insufficient in practice, OS-level isolation can be added in a future version without changing the application architecture.
- This decision must be documented clearly in operational runbooks so operators understand the trust assumptions.

---

### ADR-13: Uniform Recursive Team Design (All Nodes Identical, Rules Define Scope)

**Status:** Accepted

**Context:** Some hierarchical agent systems use distinct node types: a special "orchestrator" type at the top, "worker" types at the leaves, and "manager" types in between. This requires different code paths for each type.

**Decision:** All team nodes are structurally identical. Every team is a `query()` session with a `config.yaml`, a rule set, a `cwd` (the team directory), an optional task queue, and optional child teams. What a node _does_ (orchestrate, execute, monitor) is defined entirely by its rules, not by its type. The Org MCP applies the same spawn, delegate, escalate, and shutdown logic to every node regardless of depth.

**Consequences:**
- No special-casing in code for orchestrator vs. worker vs. manager nodes.
- The hierarchy can grow to arbitrary depth without code changes.
- A team's behavior can be changed entirely by swapping its rules. The structure is inert.
- Risk: rules must be carefully authored to prevent a leaf node from trying to act as an orchestrator. Rule validation at load time mitigates this.

---

### ADR-14: Skills Separate from Agent Identity (Modular HOW vs. WHO)

**Status:** Accepted

**Context:** Initial designs bundled agent personality, scope, and procedural knowledge into a single file. This made it hard to reuse procedures across agents or evolve HOW something is done without touching agent identity.

**Decision:** Agent definitions (`subagents/*.md`) define WHO: personality, perspective, and a list of skill references. Skills (`skills/*.md`) define HOW: step-by-step procedures for specific tasks. They are stored and managed separately. An agent references skills; it does not contain them. Multiple agents can reference the same skill. Skills can be evolved independently. The orchestrator can also invoke skills directly, without going through a subagent.

**Consequences:**
- HOW-level changes (procedure updates) do not touch agent identity files.
- New agents are assembled from existing skills with minimal new authoring.
- The skill library grows as a reusable corpus across the org.
- Skills must be written to be agent-agnostic (no assumptions about caller identity).
- Skill loading at spawn time adds to system prompt size. Large skill sets may need lazy loading via Document MCP.

---

### ADR-15: Rule Cascade with org-rules/ and team-rules/ Directories

**Status:** Accepted

**Context:** Some rules should apply to an entire subtree of the org (e.g., "all teams under Engineering follow this coding standard"). Others should apply only to the specific team. A flat rule file per team cannot express this distinction.

**Decision:** Each team has two rule directories: `org-rules/` (cascades to the current team and all its descendants) and `team-rules/` (applies only to the current team). Both live under `.run/teams/{name}/` (runtime workspace volume). Admin org-rules live in `/data/rules/` (config volume) and apply to all agents. System rules are baked into the image. The Org MCP builds the `systemPrompt` at spawn by concatenating: system rules (baked in) → admin org-rules (`/data/rules/`) → ancestor `org-rules/` (root to parent, in `.run/teams/`) → team's own `org-rules/` → team's `team-rules/`. All `.md` files in each directory are included.

**Consequences:**
- Org-wide policies are defined once and automatically inherited. No duplication.
- A team can override or supplement inherited behavior via `team-rules/` without affecting siblings.
- Rule conflicts are possible (ancestor rule vs. team rule). Load-time conflict detection and explicit precedence markers are required.
- System prompts grow with tree depth. Deep hierarchies may hit context length limits. Mitigated by keeping rule files concise and using Document MCP for large reference material.

---

### ADR-16: On-Demand Team Spawning (Spawn When Needed, Shutdown on Idle)

**Status:** Accepted

**Context:** Teams could be spawned at system startup and kept alive indefinitely, or spawned on first use and shut down when idle. Persistent sessions consume resources and accumulate context that may drift from desired behavior.

**Decision:** Teams are spawned on demand — when the first `delegate_task` call targets them and no session is already running. A configurable idle timeout triggers automatic shutdown via `shutdown_team`. On restart or re-activation, a fresh session is spawned from `config.yaml` and memory. Sessions are intentionally disposable (see ADR-10). This is the "spawn when needed, shutdown on idle" model.

**Consequences:**
- System resources scale with actual work being done, not with the number of configured teams.
- Each fresh spawn re-reads rules and memory, ensuring agents start with current configuration.
- First-task latency includes session spawn time. For latency-sensitive use cases, a warm-up spawn can be triggered explicitly.
- Idle timeout must be tuned per deployment. Too short: excessive spawn churn. Too long: stale sessions consuming resources.
- Session warmup state (tool caches, MCP handshakes) is lost on shutdown. This is accepted.

---

### ADR-17: Three-Tier Data Model (Image + Config Volume + Runtime Workspace)

**Status:** Accepted

**Context:** Early versions stored team configurations, rules, and runtime state in a mixed layout under `/data/`. This made it hard to distinguish what was immutable system behavior, what was admin-managed configuration, and what was runtime state that teams generate during operation. Teams were treated as pre-configured entities rather than runtime entities spawned on demand.

**Decision:** The system uses a strict three-tier data model:

1. **System rules (baked into image):** Invariants compiled into the container image at build time. Workspace boundary enforcement, secret handling, communication path rules. Cannot be changed without a new image build. Invisible to agents — enforced entirely in code.
2. **Config volume (`/data/`):** Admin-managed configuration mounted at container start. Includes provider profiles (`/data/config/providers.yaml`), admin org-rules (`/data/rules/`), trigger definitions, and logging config. Admins edit these files; agents cannot modify them. Survives container restarts; updated by redeploying config.
3. **Runtime workspace volume (`.run/`):** All runtime state generated during operation. Team directories (`.run/teams/{name}/`), SQLite database (`.run/openhive.db`), and backups (`.run/backups/`). Teams are runtime entities: they do not exist in config until spawned. Team config, rules, memory, and credentials live here.

**Motivation:** Teams are runtime entities, not pre-configured fixtures. Separating immutable system behavior (image) from admin configuration (`/data/`) from runtime state (`.run/`) makes each tier independently replaceable: upgrade the image without touching config or state; update admin rules without restarting; wipe `.run/` to reset all runtime state without affecting system behavior or admin config.

**Consequences:**
- The three tiers have different operational lifecycles: image = redeploy, `/data/` = remount/edit, `.run/` = runtime mutations.
- Admins control the config volume; teams control their `.run/teams/{name}/` subtree within the guard-enforced boundary.
- There are no per-team `.env` files. API keys live in `/data/config/providers.yaml` (admin-managed), not in `.run/`.
- A clean recovery is possible by restoring `.run/openhive.db` from `.run/backups/` without touching image or config.
- Deep hierarchies store all rule files in `.run/`; this volume must be sized appropriately for the org tree depth.

---

### ADR-18: No Environment Variables for Configuration

**Status:** Accepted

**Context:** Early iterations used environment variables (`OPENHIVE_DATA_DIR`, `OPENHIVE_RUN_DIR`, `OPENHIVE_SYSTEM_RULES_DIR`, `OPENHIVE_LISTEN_ADDRESS`, `OPENHIVE_LOG_LEVEL`, `OPENHIVE_ENABLE_API_MESSAGE`) to configure the system. This created configuration sprawl across docker-compose.yml, Dockerfile, and code.

**Decision:** All configuration lives in files under `/data/config/`. No environment variables for system behavior. Paths are hardcoded to the Docker image layout (`/data`, `/app/.run`, `/app/system-rules`). The only exception is `OPENHIVE_LISTEN_PORT` which defaults to `8080`.

Configuration files:
- `/data/config/config.yaml` — System settings (log level)
- `/data/config/providers.yaml` — API keys, model selection, provider profiles
- `/data/config/channels.yaml` — Channel adapters (Discord, WebSocket)
- `.run/teams/{name}/config.yaml` — Per-team config (generated at runtime)

**Consequences:**
- Single source of truth: all config is in `/data/config/` (mounted as a volume).
- No env var sprawl in docker-compose.yml.
- **Narrow exception: `TZ` environment variable.** Standard Linux `TZ` (e.g., `America/New_York`) is permitted for cron schedule evaluation. Default: `America/New_York`. Cron expressions in `trigger_configs` are evaluated in the configured TZ. All log timestamps remain UTC regardless of `TZ` setting. This does not reopen general app configuration through environment variables. See [[Triggers#Timezone Handling]].
- `BootstrapDeps` still accepts path overrides for testing (`deps?.dataDir`, etc.) but production uses hardcoded defaults.
- Log level is configured in `config.yaml` as `log_level: info|debug|warn|error|trace`.

---

### ADR-19: Full Tool Permission Inside Container

**Status:** Accepted

**Context:** Early designs used deny-by-default tool allowlists (`allowed_tools: [Read, Write, Edit, ...]`) and a `tool-safety.md` rule that told agents "Bash is denied by default." This made sense for a multi-tenant system but is unnecessary when the entire system runs inside a single Docker container that IS the security boundary.

**Decision:** Agents inside the container get full tool access by default. `allowed_tools: ['*']` is a wildcard that means "allow all tools." The `activeTools` resolver recognizes `'*'` as "include all tools" without filtering. The `tool-safety.md` seed rule was removed.

**Consequences:**
- Agents can use Bash, Read, Write, Edit, Glob, Grep, and all MCP tools without restriction.
- The Docker container boundary IS the security boundary, not the tool allowlist.
- Per-team tool restrictions are still possible by setting `allowed_tools` to a specific list in the team's `config.yaml`. This is opt-in, not the default.
- Governance guards (workspace boundary, cross-team write blocking) still apply — they prevent agents from writing to other teams' directories regardless of tool permissions.

---

### ADR-20: Scope Keywords in SQLite with Effective Scope via Recursive CTE

**Status:** Superseded by ADR-21

**Context:** Scope keywords were originally stored in each team's `config.yaml` under a `scope` section with `accepts` and `rejects` lists. This had two problems: (1) a parent team had no automatic visibility into what its descendants could handle, requiring manual duplication of keywords up the tree; (2) the `rejects` list added complexity without clear value — a task not in `accepts` is already out-of-scope.

**Decision:** Move scope keywords from config.yaml to a `scope_keywords` SQLite table. Remove the `rejects` concept entirely (accepts-only model). Compute **effective scope** at query time as the union of a team's own keywords and all its descendants' keywords, using a recursive CTE on the org tree. `spawn_team` writes scope keywords to SQLite at creation time.

**Consequences:**
- Parent scope automatically expands when a child team is created with new keywords, and contracts when a child is removed. No manual propagation.
- The accepts-only model simplifies admission logic: if a task keyword is in the effective scope, admit; otherwise reject.
- Scope queries require a recursive CTE join, but the org tree is small (tens to hundreds of nodes) so performance is not a concern.
- Scope keywords are no longer visible in config.yaml. Operators must query SQLite or use `get_status` to inspect a team's effective scope.

---

### ADR-21: LLM-Driven Routing with list_teams (Supersedes ADR-20)

**Status:** Accepted

**Context:** ADR-20 introduced keyword-gated scope admission: a recursive CTE computed each team's "effective scope" (own keywords UNION descendants' keywords), and `delegate_task`/`query_team` rejected tasks whose description did not match any keyword. In practice, this created several problems: (1) keyword extraction from natural-language task descriptions was brittle and produced false rejections; (2) maintaining keyword lists added operator burden without proportional safety benefit; (3) the LLM already has the context to make better routing decisions than a keyword matcher.

**Decision:** Remove the automated scope admission gate from `delegate_task` and `query_team`. Add a new `list_teams` tool that returns child teams with their descriptions, scope keywords, status, and queue depth. The parent LLM calls `list_teams` to inspect available teams, then makes the routing decision itself. Scope keywords remain in the `scope_keywords` SQLite table but serve as **routing hints** for the LLM and **learning domain signal** for autonomous learning, not as an automated gate. The effective scope recursive CTE is removed.

**Consequences:**
- No more false rejections from keyword mismatches. The LLM routes based on full task context, team descriptions, and keywords together.
- `delegate_task` and `query_team` no longer run scope validation — they only validate parent-child relationships. This simplifies the code path.
- Routing quality depends on the LLM's judgment. A poorly prompted parent agent could route tasks to the wrong team. Mitigated by clear team descriptions and scope keywords as hints.
- The `list_teams` tool adds a round-trip before delegation, but the cost is negligible compared to the task execution itself.
- Scope keywords are still useful: they appear in `list_teams` output, help the LLM understand each team's domain without reading full configs, and define the learning domain for autonomous learning.

---

### ADR-22: Inline AI SDK Tools Replace Organization MCP Server

**Status:** Accepted (Supersedes ADR-2)

**Context:** ADR-2 introduced a custom Organization MCP Server (~700 lines: http-server.ts 132, registry.ts 289, registry-types.ts 57, plus mcp-bridge.ts 119) served over HTTP/JSON-RPC. Both the MCP server and AI SDK sessions run in the same Node.js process. HTTP transport serializes/deserializes tool calls that never leave the process boundary. Built-in tools (Read, Write, Edit, Glob, Grep, Bash) already use the inline tool() pattern — the Org MCP was the sole outlier.

**Decision:** Replace the Organization MCP Server with inline AI SDK tool() definitions. Org tools become org-tools.ts, trigger tools become trigger-tools.ts, browser tools become browser-tools.ts. A new web_fetch tool is added (web-fetch-tool.ts). Guard logic extracted to guards.ts. MCP protocol retained only for @playwright/mcp (child process over stdio) and future external MCP servers. The handlers/ transport layer (http-server.ts, registry.ts, registry-types.ts) and sessions/mcp-bridge.ts are removed. Tool handler files (handlers/tools/*.ts) are preserved unchanged.

**Consequences:**
- ~597 lines of HTTP/JSON-RPC transport code removed. Tool calls are direct function invocations.
- All tools share the same inline guard and audit patterns.
- Tool names change from mcp__org__spawn_team to spawn_team (config migration required for allowed_tools).
- mcp_servers: ['org'] becomes a no-op.
- ensureOrgMcp() removed.

---

### ADR-23: Prompt Cache Boundary for Rule Cascade

**Status:** Accepted

**Context:** The rule cascade produces a system prompt that is largely static for a given deployment. Only the trailing portion changes between turns. AI providers (Anthropic) support prompt caching that avoids re-processing a static prefix, reducing latency and cost.

**Decision:** The prompt builder returns {staticPrefix, dynamicSuffix} instead of a flat string. Static prefix: system rules + admin org-rules + tool usage guide + HTTP rules. Dynamic suffix: core instructions (contains cwd), tool availability, credentials, ancestor org-rules, team rules, skills, memory, conversation history. The AI engine passes cache control hints to the provider. Tool definitions sorted per-partition before merging for stable checksums. Inspired by Claude Code's SYSTEM_PROMPT_DYNAMIC_BOUNDARY.

**Consequences:**
- Prompt cache hit rates increase for teams with stable rule sets. Cost/latency reduction scales with prompt size.
- Rule file edits invalidate cache for affected teams.
- The boundary marker is provider-agnostic; AI engine translates to provider-specific cache control.
- Requires interface changes in prompt-builder.ts, message-handler.ts, and ai-engine.ts.

---

### ADR-24: Typed Task Queue

**Status:** Accepted

**Context:** The task queue treats all tasks as undifferentiated work items. In practice, tasks have distinct origins and lifecycle needs. The isInternalTask() function parsed options JSON for {internal: true}. The correlationId prefix 'trigger:' was used for type detection. These are ad-hoc hacks that don't scale.

**Decision:** Add a type field to the task queue with four values: delegate, trigger, escalation, bootstrap. Each type carries type-specific defaults for notification, redaction, and circuit breaker behavior. The isInternalTask() hack is removed. query_team remains synchronous (no task type needed). Migration backfills existing bootstrap and trigger rows using options JSON and correlationId patterns, with dual-read fallback during transition.

**Consequences:**
- Task processing becomes a type switch instead of scattered boolean checks.
- New types can be added by extending the union.
- Migration is backward-compatible (DEFAULT 'delegate').
- Existing bootstrap/trigger rows require backfill SQL.
- correlationId is NOT removed — still used by circuit breaker for trigger naming.

---

### ADR-25: Structured Task Workflow (Discover, Plan, Act, Verify, Done)

**Status:** Accepted

**Context:** Agents receiving tasks tend to jump directly to implementation without adequate discovery or verification. Structured workflows improve completion quality, but code-orchestrated pipelines add complexity and rigidity.

**Decision:** Implement as a system rule only (task-workflow.md), not a code-orchestrated pipeline. Five phases: Discover, Plan, Act, Verify, Done. The rule instructs agents to be especially thorough with discover/plan for structural changes (team spawn/shutdown, trigger create/update) — presenting the plan to the user and waiting for confirmation. No code-level phase enforcement. Rules-first approach (ADR-3). Inspired by Claude Code's Ralph Loop plugin.

**Consequences:**
- Zero code added. Compliance depends on model instruction-following.
- The workflow can be customized per team via team-rules overrides.
- No phase state stored in SQLite.
- If compliance proves insufficient, code enforcement can be added later.

---

### ADR-26: Online Skill Repository via Vercel Skills Ecosystem

**Status:** Accepted

**Context:** Teams bootstrap skills from scratch with no cross-team or cross-deployment reuse. Common patterns are reimplemented repeatedly. Meanwhile, the Vercel Skills ecosystem (skills.sh) has 269+ reusable skills with 91K+ installs across 40+ coding agents, including contributions from Vercel Labs, Anthropic, and the community.

**Decision:** Integrate with the Vercel skills ecosystem as OpenHive's primary skill repository. Add `search_skill_repository` as an inline AI SDK tool that queries skills.sh for matching skills. Flow: understand user intent → search → if match ≥60% similarity, download the Vercel SKILL.md → tailor to OpenHive's skill format and user's specific needs → write locally → pre-assume works → test. Repository sources (skills.sh endpoint, curated GitHub repos) are pre-defined in the container, not user-configurable. Trust signals derived from ecosystem data: install counts, source reputation, GitHub stars.

**Consequences:**
- Leverages existing 269+ skills without building a custom registry
- Cross-agent compatibility: skills contributed to the ecosystem benefit all 40+ supported agents
- Format conversion needed: Vercel SKILL.md (simple name+description+markdown) → OpenHive skill format (Purpose, Steps, Inputs, Outputs, Error Handling). LLM handles this during tailoring.
- Online dependency with graceful degradation (fall back to create from scratch)
- No custom manifest schema to maintain — we consume the existing format
- Vercel skills are coding-agent-focused; many may not be directly applicable to orchestration tasks. The 60% threshold and LLM judgment filter these.

---

### ADR-27: Topic-Based Conversation Threading

**Status:** Accepted

**Context:** Current architecture processes one message at a time per WebSocket (per-socket serialization). Second messages are rejected. Users cannot work on multiple topics concurrently or reply to specific ongoing conversations.

**Decision:** Introduce topic-based threading:
- **Classification**: Server-side only. At 0 active topics, the message always starts a new topic (no LLM needed). At 1 active topic, the main agent evaluates during normal processing whether the message continues the current topic or starts a new one (no separate classification step). At 2+ active topics, a lightweight LLM call classifies the message to an existing topic or creates a new one.
- **Parallel sessions**: Each topic gets its own main agent `streamText()` session. Child teams are unaware of topics — tasks queue normally.
- **Storage**: New `topics` SQLite table (id, channel_id, name, description, state, created_at, last_activity). `task_queue` and `channel_interactions` gain `topic_id` column.
- **Protocol**: WebSocket carries interleaved responses with `topic_name` as informational context. New `topic_list` message type.
- **Adapters**: All adapters send flat messages. Topics are internal — no external threading features (e.g. Discord threads). Multi-topic classifier can route a single message to multiple topics.
- **Recovery**: Topics in SQLite; restart marks all sessions as `idle`; rehydrated on next message from `channel_interactions` history.

**Consequences:**
- Users can work on multiple topics without waiting
- No latency added in common case (0-1 topics)
- SQLite schema: +1 table, +2 columns
- WebSocket clients must handle multiplexed responses
- Child teams unaware of topics — tasks queue normally

---

### ADR-28: Filesystem Memory with Embedding Search Index

**Status:** Superseded by ADR-29

**Context:** Teams need persistent memory that survives session restarts. The AI SDK's conversation history is disposable (sessions are recreated per task). Memory must be searchable beyond simple file reads as teams accumulate knowledge over time. OpenClaw's production memory system was evaluated as a reference architecture.

**Decision:** Implement a two-tier memory system: (1) Filesystem storage under `.run/teams/{name}/memory/` with `MEMORY.md` auto-injected into prompts via `memory-loader.ts`. (2) Optional embedding-based search via `memory_search` tool using an OpenAI-compatible provider profile configured as `memory.embedding_provider_profile`. Keyword fallback via FTS5 BM25 when embeddings are unavailable. Anthropic providers do not support embeddings (`textEmbeddingModel(): never`). Per-team isolation enforced by `MemoryStore` path validation. See [[Memory-System]].

**Consequences:**
- Memory survives session restarts without additional infrastructure beyond the filesystem
- Embedding search requires an OpenAI-compatible provider; Anthropic-only deployments get keyword search only
- Filesystem storage means no transactional guarantees — last-write-wins on concurrent updates
- Path traversal protection via slug validation prevents cross-team memory access
- Documenting target architecture (embedding search) before full implementation follows the wiki's established precedent (see Conversation-Threading.md topics table)

### ADR-29: SQLite-Only Memory System (Supersedes ADR-28)

**Status:** Accepted

**Context:** The two-tier memory system from ADR-28 (filesystem source of truth + SQLite search index) created unnecessary complexity. The SQLite index had to stay in sync with filesystem files, the `memory_files` table existed solely to track sync state, and the `IMemoryStore` interface wrapped simple file I/O. Filesystem storage also lacked transactional guarantees — concurrent writes used last-write-wins semantics. A multi-AI design review (11 participants, 2 rounds) reached near-unanimous consensus that SQLite should be the sole store.

**Decision:** Remove the filesystem memory directory (`.run/teams/{name}/memory/`) entirely. Make the SQLite `memories` table the sole source of truth. Key design elements:

- **6 memory types** with mandatory aliases: `identity`, `lesson`, `decision`, `context` (auto-injected, budget-capped at ~50 entries), `reference`, `historical` (search only). Type is never auto-changed by the system.
- **Supersede mechanism**: memories cannot be silently overwritten. Agent must provide `supersede_reason` to replace an existing entry. Old entries remain searchable for audit trail.
- **Search tables** (`memory_chunks`, `memory_chunks_fts`, `embedding_cache`) are derived from `memories.content` via application-triggered re-indexing on INSERT/UPDATE.
- **Data access layer** enforces `WHERE team_name = ?` on all queries — no raw SQL access.
- **`init-context.md`** replaced by `team-rules/team-context.md` (permanent team context, auto-injected via rule cascade).
- **`.bootstrapped`** marker replaced by `org_tree.bootstrapped` column.

See [[Memory-System]] for full schema, tool specifications, and search pipeline.

**Consequences:**
- Single source of truth eliminates sync bugs between filesystem and SQLite
- ACID transactions replace last-write-wins — no more race conditions on concurrent writes
- Supersede audit trail provides traceable knowledge evolution that filesystem overwrites lacked
- Per-team isolation shifts from path validation to data access layer enforcement — consistent with existing cooperative isolation model (ADR-12)
- `memory_files` sync tracking table is eliminated
- `IMemoryStore` filesystem interface is replaced by SQLite store operations
- Embedding search is unchanged in capability — still requires OpenAI-compatible provider
- Team shutdown must now include `memories` and `memory_chunks` cleanup

---

### ADR-30: Inbound Sender Trust Model

**Status:** Accepted

**Context:** Currently all inbound messages are processed without sender validation. Any user who can reach a channel adapter (Discord, WebSocket) can inject messages that the main agent processes as legitimate input. This creates a prompt injection risk from untrusted sources — a malicious sender on a public Discord server could craft messages that manipulate agent behavior, exfiltrate data via tool calls, or trigger unintended delegations. There is no mechanism to distinguish trusted operators from unknown or explicitly denied senders.

**Decision:** Introduce a code-enforced TrustGate between ChannelRouter and TopicClassifier that evaluates every inbound message before it reaches the LLM. The trust policy is configured in `channels.yaml` under a `trust:` section:

```yaml
trust:
  default_policy: deny
  channels:
    discord:
      policy: deny
      sender_allowlist: ["112233445566"]
      sender_denylist: ["666666666666"]
      channel_overrides:
        "123456789":
          policy: allow
```

Trust evaluation follows a strict 6-step order: (1) sender denylist check, (2) `sender_trust` database lookup, (3) sender allowlist check, (4) channel-specific overrides, (5) channel-level policy, (6) default policy. The first match wins.

Implementation adds ~550 lines of new TypeScript. Two new SQLite tables are created: `sender_trust` (columns: `channel_type`, `channel_id`, `sender_id`, `trust_level`, `granted_by`) for persistent per-sender trust grants, and `trust_audit_log` (append-only, no automatic retention) for recording all trust evaluation decisions. A `trust_decision` column is added to the existing `channel_interactions` table to record the outcome for each message. Three new org tools are provided: `add_trusted_sender`, `revoke_sender_trust`, and `list_trusted_senders`. A new system rule file `/app/system-rules/sender-trust.md` documents the trust model for agents.

**Consequences:**
- Backward compatible: if no `trust:` section is present in `channels.yaml`, all senders are allowed and a startup warning is logged advising the operator to configure trust policy
- Two distinct rejection behaviors: unknown senders (no match in any allowlist or trust DB) receive a static "Not authorized" response; explicitly denied senders (matched in denylist) get silent deny (no response sent), preventing sender enumeration
- All rejection responses are static templates from TrustGate code — rejected messages are never routed through the LLM, eliminating prompt injection risk from untrusted sources
- WebSocket X-Sender-Id limitation: sender identity is assertion-based (the client declares its own ID via header), suitable for internal/trusted networks only — not a substitute for authentication
- Failure modes: if SQLite is inaccessible, channels with `deny` policy fail closed (all messages rejected). Operators can use Discord with an allowlisted sender or direct DB access as fallback

---

### ADR-31: Admin Dashboard

**Status:** Accepted

**Context:** Operators currently have no visual interface for inspecting system state. Diagnosing issues requires direct SQLite queries and log file inspection. As the system grows in complexity (org trees, task queues, triggers, memory entries, conversation threads), operators need a consolidated view of system health and runtime state without requiring database access.

**Decision:** Add an admin dashboard served as vanilla HTML/CSS/JS by Fastify via `@fastify/static` from `/app/public/`. The dashboard communicates with the backend through a REST API mounted under `/api/v1`. The API is read-only with one exception: trigger enable/disable toggling. No authentication is implemented — the dashboard is designed for local-only access, with operators expected to use a reverse proxy for remote access scenarios. The dashboard runs in the same Docker container as the rest of the system, requiring no additional infrastructure.

**Consequences:**
- No build step: vanilla HTML/CSS/JS means no bundler, no transpiler, no node_modules for the frontend — files are served as-is from `/app/public/`
- 7 views planned for v1: health overview, org-tree visualization, task queue inspection, log viewer, memory browser, trigger management, and conversation history
- Excluded from v1: rule editing, raw SQL access, team CRUD operations, and authentication — these are deferred to avoid scope creep and security surface area in the initial release
- Local-only access model means no auth code to maintain, but operators exposing the dashboard remotely without a reverse proxy will have an unauthenticated admin interface — this risk is accepted with clear documentation
- `@fastify/static` adds one production dependency; the REST API reuses existing SQLite queries from the data access layer

---

### ADR-32: Team Vault

**Status:** Accepted (Supersedes credentials section of ADR-5)

**Context:** Teams need to persist two classes of data beyond the memory system: secrets (API keys, tokens) currently stored in config.yaml and accessed via the legacy credential accessor (now removed), and team state (operational config, cached data, learning progress) for which no storage mechanism exists. The memory system (ADR-29) is designed for knowledge that gets injected into prompts or searched semantically, not for machine-consumed operational state. Credentials in config.yaml are a filesystem artifact inconsistent with the SQLite-only direction (ADR-29). Simply moving them to a team-writable table would regress the security model — currently teams can only READ credentials via the legacy accessor, never write or delete them. The architecture also has three durable mediums (memory, files, and now vault), and teams need clear guidance on when to use which.

**Decision:** Add a `team_vault` SQLite table with enforced write-access separation between secrets and team state.

#### Schema

```sql
CREATE TABLE team_vault (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  team_name     TEXT NOT NULL,
  key           TEXT NOT NULL,
  value         TEXT NOT NULL,           -- JSON-encoded (handles strings, objects, arrays, numbers)
  is_secret     INTEGER NOT NULL DEFAULT 0,  -- 1 = system-managed secret (team read-only)
  updated_by    TEXT,                    -- 'system', 'migration', or session/correlation ID
  created_at    TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at    TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE UNIQUE INDEX idx_vault_entry ON team_vault(team_name, key);
CREATE INDEX idx_vault_team ON team_vault(team_name);
```

#### Write-Access Separation

| `is_secret` | Who can write | Who can read | Who can delete |
|-------------|--------------|-------------|----------------|
| `1` (secret) | System only: `spawn_team`, migration, admin API | Team via `vault_get` | System only: `shutdown_team` |
| `0` (state) | Team via `vault_set` | Team via `vault_get` | Team via `vault_delete` |

**Enforcement:** `vault_set` and `vault_delete` reject operations on `is_secret = 1` rows with a clear error: `"Secret entries are system-managed. Use spawn_team to update credentials."` This preserves the existing invariant that teams cannot modify their own credentials (identical to the config.yaml governance guard).

#### Vault Tools (vault-tools.ts)

| Tool | Purpose | Secret behavior |
|------|---------|-----------------|
| `vault_set(key, value)` | Store a team-state value. JSON-encoded. | Rejects if key exists with `is_secret = 1`. |
| `vault_get(key)` | Retrieve a value. | Works for both secrets and state. Secret values scrubbed from audit logs. |
| `vault_list()` | List all keys for the team. | Values omitted for `is_secret = 1` entries (keys shown). |
| `vault_delete(key)` | Delete a team-state entry. | Rejects if key has `is_secret = 1`. |

The legacy credential accessor is removed entirely. Teams use `vault_get(key)` to access both secrets and state. The implementation must scan `.run/teams/*/{skills,subagents,team-rules,org-rules}/*.md` for legacy credential accessor references and replace them with `vault_get` during the bootstrap migration step.

#### Lifecycle Semantics

| Event | Vault data | Notes |
|-------|-----------|-------|
| Session idle timeout | **Preserved** | Session stops, data stays in SQLite. Follows same model as ADR-16. |
| Container restart | **Preserved** | SQLite survives restarts. Vault data recovered alongside memory, triggers, org tree. |
| Explicit `shutdown_team` | **Deleted** | All team-scoped rows removed, same as memories, triggers, task queue. |
| `shutdown_team(cascade: true)` | **Deleted recursively** | Same as above, depth-first for all descendants. |

#### Credential Migration Procedure

- **When**: At bootstrap, before any team sessions start
- **How**: For each team with a `credentials:` section in config.yaml:
  1. For each credential key-value pair:
     - If key already exists in `team_vault`: **config.yaml wins** (operator may have updated it since last migration). UPDATE the vault row.
     - If key does not exist: INSERT into `team_vault` with `is_secret = 1`, `updated_by = 'migration'`
  2. Scan `.run/teams/{name}/{skills,subagents,team-rules,org-rules}/*.md` — replace legacy credential accessor calls with `vault_get`
  3. Remove `credentials:` section from config.yaml
  4. Write updated config.yaml
- **Idempotent**: Safe to run multiple times. Config.yaml-wins rule prevents stale vault data.
- **No fallback**: config.yaml is never checked for credentials post-migration.
- **Fail-loud per team**: If migration fails for a team, log error and quarantine that team (skip it, let others start). Do NOT halt the entire bootstrap.
- **Dry-run mode**: Implementation must support `--dry-run` flag that reports what would change without modifying anything. Operators run this before upgrading.

`spawn_team` changes: When `spawn_team` receives `credentials` parameter, write to `team_vault` with `is_secret = 1`, `updated_by = 'system'` (instead of config.yaml). Bootstrap task instructions reference `vault_get` (the legacy credential accessor is no longer available).

Credential scrubber integration: On `spawn_team`, credential values from `team_vault WHERE is_secret = 1` are extracted and registered with `SecretString[]` for the session. On session re-spawn after idle, re-read secrets from vault and rebuild `SecretString[]` set.

#### Data Store Decision Tree

Teams have three durable stores. Use this to decide:

```
Is this data a secret (API key, token, password)?
  → YES: Vault (is_secret=1). Set by spawn_team or admin. Read via vault_get.
  → NO: Continue...

Should this appear in the agent's reasoning context (system prompt or search)?
  → YES: Memory. Use lesson/decision/context (auto-injected) or reference/historical (search-only).
  → NO: Continue...

Is this machine-consumed operational state (config, progress tracking, cached data)?
  → YES: Vault (is_secret=0). Read/write via vault_set/vault_get.
  → NO: Continue...

Is this a file artifact (generated code, reports, exports)?
  → YES: Files in team workspace (.run/teams/{name}/).
  → NO: Re-evaluate — it probably fits one of the above.
```

| Use Case | Store | Why |
|----------|-------|-----|
| API keys, tokens | Vault (`is_secret=1`) | Never in prompts, scrubbed, team read-only |
| Service config, endpoints | Vault (`is_secret=0`) | Operational data, not knowledge |
| Learning progression journal | Vault (`is_secret=0`) | Machine-consumed tracking state |
| Learned best practices | Memory (`lesson`) | Auto-injected into prompts |
| Team decisions with rationale | Memory (`decision`) | Auto-injected into prompts |
| External doc URLs | Memory (`reference`) | Searchable knowledge |
| Generated reports, exports | Files | Artifacts, not key-value state |

**Consequences:**
- Single source of truth for credentials (SQLite) replaces filesystem artifact (config.yaml)
- Write-access separation preserves the existing invariant: teams cannot modify their own secrets
- Generic team state storage enables structured operational data without misusing the memory system
- Legacy credential accessor removal is a breaking change — mitigated by automated runtime artifact scanning during migration
- Admin dashboard vault browser: show keys and metadata only, never show values for `is_secret = 1` entries (even masked)

---

### ADR-33: Autonomous Learning System

**Status:** Accepted [Bootstrap section Superseded by [[Architecture-Decisions#ADR-35]]]

**Context:** Teams start with only bootstrap context and accumulate knowledge only through assigned tasks. Relevant external knowledge (best practices, tool updates, security advisories) goes undiscovered. Manual knowledge curation doesn't scale. The existing trigger engine (ADR-7) provides scheduling, the memory system (ADR-29) provides knowledge storage, and the self-evolution model provides a precedent for agents improving themselves.

**Decision:** Add a system skill (`/app/system-rules/skills/learning-cycle.md`) that defines a structured learning workflow. A learning trigger is created for every team at bootstrap (active with readiness gates — see ADR-35). The readiness gates are evaluated at runtime before each learning cycle executes. The skill composes existing tools (`web_fetch`, browser tools, memory tools, vault tools) — no new tools or tables.

#### Session-Based Source Validation

Confidence is determined by **cross-domain corroboration** — how many different root domains independently confirm a finding.

| Independent Root Domains | Confidence | Storage Type |
|--------------------------|------------|--------------|
| 3+ different root domains | high | lesson |
| 2 different root domains | medium | lesson (if meets `min_confidence`) |
| 1 source only | low | reference only |

**Key rules:**

- **Different root domains required.** `docs.loggly.com` and `community.loggly.com` are subdomains of the same root (`loggly.com`) and count as ONE domain. `loggly.com` and `stackoverflow.com` are two different root domains.
- **ccTLD handling.** Country-code domains like `bbc.co.uk` count as a single root domain (`bbc.co.uk`), not two.
- **Near-duplicate content is one source.** If two different domains serve >90% similar content (mirrors, syndication, scraped copies), they count as ONE source regardless of domain. This is an LLM judgment call based on content independence — not a mechanical similarity metric. An agent judging 85% textual similarity but substantively mirrored content should still count it as one source.
- **Cold-start path.** A well-corroborated finding (3+ independent domains) can become a lesson within a single learning session — no multi-session requirement.

##### Deprioritized Sources

Sources that repeatedly provide contradicted information are tracked in the vault journal under `deprioritized_sources`. This prevents the learning cycle from wasting time on unreliable sources.

**Constraints:**

1. **canonical URL key** — URLs are normalized: lowercase, trailing slash stripped, query parameters removed. Only scheme + host + path are kept (`https://example.com/path`).
2. **3+ contradictions trigger deprioritization** — contradiction count accumulates across sessions via the journal. A source is deprioritized only after 3 or more findings from it are contradicted by better-corroborated sources.
3. **Capped at 50 entries** — when the list exceeds 50, prune expired entries first, then remove the oldest remaining entries.
4. **90-day expiry** — deprioritized entries expire after 90 days. Sources can be re-evaluated after expiry (sites improve, content changes).
5. **Oldest expire first** — when pruning, entries closest to expiry are removed first.

##### Mirror Detection

Near-duplicate content from different domains counts as ONE source for corroboration purposes. The agent uses LLM judgment to assess content independence — not a mechanical word-overlap metric. The >90% similarity threshold is a design guideline; the agent should count substantively mirrored content as one source even if measured similarity is slightly below 90%.

Examples of mirrors: syndicated articles republished verbatim, scraped documentation mirrors, content farms re-hosting official docs. Examples of independent sources: a blog post that references official docs but adds original analysis, a Stack Overflow answer that confirms the same claim with different reasoning.

#### Learning Configuration

Learning requires no per-team config. Bootstrap creates an active `learning-cycle` trigger for every team (readiness gates evaluated at runtime; see ADR-35).

**System defaults** (not configurable per team):

| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_learnings_per_session` | 5 | Cap on new memory entries per learning cycle |
| `min_confidence` | medium | Minimum confidence level to store a finding |
| `max_duration_minutes` | 30 | Session duration budget; checked before each topic iteration and URL fetch |


#### Learning Progression Journal

Each learning session reads and writes a **learning journal** stored in the vault. This journal tracks what's been covered, when, and what to focus on next.

Journal structure (stored as `vault_set("learning:journal", <JSON>)`):

```json
{
  "last_run": "2026-04-07T02:00:00Z",
  "sessions_completed": 5,
  "topic_coverage": {
    "Loggly monitoring best practices": {
      "last_searched": "2026-04-07",
      "last_finding_at": "2026-04-07",
      "searches_completed": 3,
      "findings_stored": 2,
      "findings_discarded": 1,
      "consecutive_no_findings": 0,
      "next_focus": "alert configuration patterns",
      "sources_visited": [
        { "url": "https://docs.loggly.com/docs/pattern-detection", "last_fetched": "2026-04-07", "yielded_finding": true },
        { "url": "https://community.loggly.com/t/best-practices-2026", "last_fetched": "2026-04-07", "yielded_finding": true },
        { "url": "https://blog.example.com/loggly-tips", "last_fetched": "2026-03-31", "yielded_finding": false }
      ]
    }
  },
  "deprioritized_sources": [
    { "url": "https://example.com/unreliable-page", "reason": "3 contradicted findings", "since": "2026-04-07", "expires": "2026-07-07" }
  ]
}
```

**Source cache with TTL** (not permanent bans): URLs in `sources_visited` expire after a configurable TTL (default: 30 days). After expiry, the URL can be re-visited — pages change, docs get updated. `yielded_finding: true` URLs are re-checked on freshness rotation. `yielded_finding: false` URLs are only re-visited after TTL expiry.

**Journal size management**: When a topic's `sources_visited` exceeds 50 entries, prune expired entries first, then oldest `yielded_finding: false` entries.

**Progression rules:**

1. **Start of session**: Read journal via `vault_get("learning:journal")`. If no journal or journal corrupted (non-fatal — treat as first run).
2. **Skip recently covered**: If a topic was searched within the current schedule period, skip it unless `next_focus` is set (deeper material to explore).
3. **Skip cached URLs**: When processing search results, skip URLs in `sources_visited` that haven't expired (< TTL age).
4. **Depth progression**: Each session picks up from `next_focus`. After 2 consecutive low-yield follow-ups on the same `next_focus`, clear it and return to breadth-first for that topic.
5. **Freshness rotation**: Topics not searched in >2x schedule interval get priority for update checks. During freshness, re-fetch previously useful sources (`yielded_finding: true`) to check for updates.
6. **Exhaustion marking**: When `consecutive_no_findings >= 3` (configurable), deprioritize the topic. Exhausted topics are only re-checked on freshness rotation. `consecutive_no_findings` resets to 0 when a finding is stored.
7. **End of session**: Update journal via `vault_set("learning:journal", <updated JSON>)`.

#### Learning Cycle (6 Phases)

The system skill defines these phases:

```
1. JOURNAL READ
   - vault_get("learning:journal") to load progression state
   - If first run or corrupted: initialize empty journal
   - Determine which topics to explore this session based on progression rules

2. TOPIC ANALYSIS
   - Scope defines DOMAIN: learning topics are derived from the team's scope_keywords
   - Task-history gap analysis ranks PRIORITY within that domain: recent task failures, repeated
     questions, and knowledge gaps surfaced during task execution inform which topics to explore first
   - Read existing memories (memory_list type:lesson, memory_search) to understand current knowledge
   - For each non-skipped topic: use journal.next_focus if set, otherwise derive search queries
   - Prioritize: topics with next_focus > topics needing freshness update > gap-analysis hits > new topics

3. WEB DISCOVERY
   - Use web_fetch to retrieve known/direct URLs (official docs, API references)
   - Use browser tools to search interactively (navigate to search engines, follow links)
   - Skip URLs in source cache that haven't expired
   - Collect candidate findings (raw facts, techniques, patterns)
   - Run memory_search to skip findings that overlap with existing knowledge

4. VALIDATION (per finding)
   - Cross-reference finding against sources from different root domains
   - Check deprioritized_sources list — skip sources that are currently deprioritized
   - Confidence from corroboration count: 3+ different root domains → high, 2 → medium, 1 → low
   - Mirror detection: near-duplicate content from different domains counts as ONE source
   - Recency check: prefer recent information, flag outdated content
   - Contradiction check: memory_search for existing knowledge that conflicts

5. STORAGE
   - Storage type from corroboration: 2+ independent root domains → lesson, single-source → reference
   - Validated findings (>= min_confidence) stored via memory_save:
     - Key format: "learn:{topic_slug}:{claim_hash}" for deterministic dedup + revalidation
     - Dedup checks use claim_hash globally (not scoped to topic_slug) — the same claim discovered via different topics is stored once
     - Content includes source URLs, corroboration count, domains list, confidence level, validation notes
   - Findings below min_confidence → discarded with log entry
   - Contradictions with existing memories → flagged for review, NOT auto-superseded
   - Respect max_learnings_per_session cap

6. JOURNAL UPDATE + SUMMARY
   - Update journal: last_run, searches_completed, findings counts, next_focus, consecutive_no_findings, source cache
   - Update deprioritized_sources if contradictions found (increment contradiction count; deprioritize at 3+)
   - Prune expired entries from deprioritized_sources (90-day expiry, oldest first)
   - vault_set("learning:journal", updated journal)
   - Learning is NON-NOTIFYING by default (no source channel for schedule triggers)
   - Results stored in memory + journal. If findings are significant, escalate to parent via escalate() tool
```

#### Bootstrap Integration

During bootstrap, the system creates an active learning trigger for **every** team (including the main team), with readiness gates per ADR-35:

```
create_trigger(team, "learning-cycle", "schedule",
  { cron: "0 2 * * *", jitter_minutes: hash(team_name) % 31 },
  "Execute the learning-cycle skill for this team",
  "learning-cycle")
```

The trigger is created in **active** state. Key details:

- **Nightly cron** (`0 2 * * *`) — runs every night at 2am base time, not weekly.
- **Per-team jitter** — 0–30 minute offset, deterministic from a hash of the team name. This prevents all teams from firing simultaneously and creating a burst of web requests.
- **Re-bootstrap safe** — if the trigger already exists, bootstrap skips creation (no duplicates).
- **Active with readiness gates (ADR-35)** — the trigger is active but readiness gates (bootstrapped=1, scope_keywords, 6 tools) are checked at runtime before each cycle executes.

Trigger management is parent-only (per Triggers.md). The parent handles:
- **Enable**: `enable_trigger(team, "learning-cycle")` when the team is ready to learn
- **Disable**: `disable_trigger(team, "learning-cycle")` — current session completes, next firing skipped
- **Manual test**: `test_trigger(team, "learning-cycle")` — teams cannot self-trigger

#### Required Tools (Runtime Bundle Check)

When the learning-cycle trigger fires, the skill checks that all 6 required tools are available in the team's `allowed_tools` before proceeding:

1. `web_fetch` (primary web access)
2. `vault_set` (learning journal writes)
3. `vault_get` (learning journal reads)
4. `memory_save` (store findings)
5. `memory_search` (dedup check)
6. `memory_list` (memory budget check)

If any of the 6 tools are missing, the skill logs a warning naming the missing tool(s) and exits without error. The trigger remains enabled — tools may be added to the team later, and the next firing will re-check. This is a runtime gate, not a bootstrap-time gate: triggers are created regardless of tool availability.

Browser tools are optional but recommended for interactive search (requires `browser:` config).

#### Notification Policy

Schedule triggers have no source channel (per Triggers.md). Learning is non-notifying by default:
- Results stored in memory (searchable) and vault journal (progression tracking)
- If findings are significant enough to report, the learning skill uses `escalate(message, reason)` to notify the parent team
- The parent decides whether to surface the findings to operators
- This avoids the "tasks without sourceChannelId are an error" path documented in Triggers.md

#### Confidence Tagging Convention

Stored learnings include a structured confidence tag in content:

```
[confidence: high | corroborated: 3 | domains: docs.loggly.com, community.loggly.com, stackoverflow.com | verified: 2026-04-06]
Loggly's new Pattern Detection feature automatically groups similar log entries...
Source: https://docs.loggly.com/..., https://community.loggly.com/..., https://stackoverflow.com/...
```

#### Safety Rails

- **Cross-domain corroboration**: Single-source findings are reference-only. Lessons require 2+ independent root domains confirming the same claim.
- **Mirror detection**: Near-duplicate content from different domains counts as one source, preventing inflated corroboration from syndicated or scraped copies.
- **Deprioritized sources**: Sources with 3+ contradicted findings are deprioritized for 90 days, preventing repeated time spent on unreliable sources.
- **Memory budget awareness**: `max_learnings_per_session` prevents flooding the ~50 injection budget
- **No auto-supersede**: Contradictions flagged, not auto-resolved (human or team decision needed)
- **Session duration budget**: `max_duration_minutes` (default 30) prevents runaway learning sessions. Checked before each topic iteration (Phase 2) and URL fetch (Phase 3). If exceeded, the in-progress operation completes, the journal is written, and the session exits gracefully
- **Circuit breaker**: If learning trigger fails 3 consecutive times, auto-disabled (existing trigger mechanism)
- **Topic containment**: Searches derived from the team's `scope_keywords`, not open-ended
- **Duplicate prevention**: Deterministic key format `learn:{topic_slug}:{claim_hash}` + `memory_search` check
- **Progression tracking**: Vault journal with TTL-based source cache prevents redundant work
- **Exhaustion detection**: Topics with 3+ consecutive no-finding sessions deprioritized automatically
- **Non-notifying default**: Results stored, not pushed — avoids notification spam from scheduled tasks

**Consequences:**
- Teams gain autonomous knowledge acquisition without new infrastructure (reuses triggers, memory, web tools, vault)
- Cross-domain corroboration prevents single-source misinformation from becoming lessons — only well-corroborated findings earn lesson status
- Deprioritized source tracking reduces wasted cycles on unreliable sources while allowing recovery after 90-day expiry
- Mirror detection prevents inflated confidence from syndicated content, requiring genuinely independent sources
- Learning progression state in vault (not memory) keeps operational data out of prompts
- TTL-based source cache balances freshness vs. redundancy without permanent URL bans
- Parent-only trigger management preserves existing authorization model
- Non-notifying default aligns with schedule trigger semantics (no source channel)
- Journal loss is non-fatal (treated as first run; existing memories prevent re-storing duplicates)
- The three-store model (vault/memory/files) needs explicit documentation to prevent inconsistent team behavior

---

### ADR-34: Trigger Instance Overlap Policy (Skip-Then-Replace)

**Status:** Accepted

**Context:** Under the one-session-per-team model (ADR-9), a trigger can fire while a previous task from the same trigger is still pending or running — for example, a nightly cron task that takes longer than 24 hours, or a keyword trigger that matches twice before the first task starts. Without overlap detection, the engine unconditionally enqueues a new task via `delegateTask`, leading to duplicate work and resource waste. Existing deduplication (event IDs with TTLs) prevents the same event from firing twice, but does not prevent a new firing while a previous instance is still in the pipeline. Always-skip would miss real work if the old instance is stuck. Always-replace would discard partial work from the old instance prematurely.

**Decision:** The trigger engine applies a graduated overlap policy when a trigger fires while its previous instance is still active (pending or running). The default policy is `skip-then-replace`:

1. **First overlap** — skip this firing, alert the user. The old instance continues.
2. **Second consecutive overlap** — cancel the old instance (mark task as `cancelled`), start a new instance, alert the user.

This is configurable per trigger via the `overlap_policy` field in `trigger_configs`:

| Policy | Behavior |
|--------|----------|
| `skip-then-replace` | Default. First overlap skips + alerts. Second consecutive overlap cancels old + starts new + alerts. |
| `always-skip` | Every overlap is skipped. Old instance always runs to completion. |
| `always-replace` | Every overlap immediately cancels old + starts new. |
| `allow` | No overlap detection. `active_task_id` is not tracked (stays NULL). Pre-ADR-34 behavior. |

Three new columns in `trigger_configs`:
- `overlap_policy` (TEXT, default `'skip-then-replace'`) — the policy
- `overlap_count` (INTEGER, default 0) — consecutive overlap counter
- `active_task_id` (INTEGER, nullable) — soft reference to the current task (pending or running) in `task_queue`. Not used under the `allow` policy.

The overlap check runs after deduplication and rate limiting but before `delegateTask`. Non-replacement paths (skip, normal fire) execute within a single SQLite transaction. Replacement is a multi-step sequence with defined failure ordering. A skipped overlap consumes the firing event — it is not replayed later.

**Cancellation mechanism.** When replacement occurs, the engine: (1) marks the old task as `cancelled` in `task_queue`, (2) calls `session.abort()` to terminate the AI SDK session (in-memory, not transactional), (3) enqueues the replacement task. Steps 1 and 3 are SQLite transactions; step 2 is a best-effort in-memory abort. Failure ordering is defined: if abort fails, the DB state is already correct and cleanup happens on idle timeout or restart. A stale-outcome guard coerces any late `done`/`failed` from the old session to `cancelled`, preventing status overwrites and circuit breaker corruption. See [[Triggers#Cancellation Mechanism]] for the full sequence.

A new terminal task status `cancelled` is introduced (`pending → running → done | failed | cancelled`). This is distinct from `failed` because cancellation is not a failure of the trigger's logic — it must not increment the circuit breaker's `consecutive_failures` counter. `cancelled` tasks are not reset to `pending` on restart (they are terminal).

**Relation to ADR-9 (no preemption):** ADR-9 prohibits priority-based preemption of different tasks in the queue. Overlap cancellation is a narrow carve-out: the trigger engine may abort its own trigger's stale session when the overlap policy requires replacement. This is not one task preempting another — it is the engine reclaiming a stuck resource of the same trigger. ADR-9's no-preemption guarantee for cross-task priority ordering remains intact. A corresponding carve-out is noted in ADR-9.

**Consequences:**
- Default `skip-then-replace` balances patience (first overlap waits) with pragmatism (second overlap replaces). Operators can tune per trigger.
- `cancelled` task status prevents overlap policy from corrupting the circuit breaker's failure tracking.
- `overlap_count` is reset on trigger disable/re-enable (no stale skip count carries over). `active_task_id` is **not** cleared on disable — a running task completes normally, and the stale reference check handles it at next fire. Both are reset on restart (consistent with ADR-10: disposable sessions).
- The `allow` policy preserves pre-ADR-34 behavior. Under `allow`, `active_task_id` is never set, so no single-slot tracking limitation applies. Switching from `allow` to a tracking policy takes effect on the next firing — no migration of existing state is needed since there is none.
- Stale `active_task_id` references (task in terminal state but reference not yet cleared) are handled defensively — the engine verifies the task is still active (`pending` or `running`) before applying the overlap policy. Only terminal states (`done`, `failed`, `cancelled`) are treated as stale.
- `test_trigger` does not participate in overlap tracking — it neither sets `active_task_id` nor triggers overlap detection.

---

### ADR-35: Bootstrap Learning Triggers as Active

**Status:** Accepted

**Context:** ADR-33 bootstraps learning triggers as disabled, requiring the parent to call `enable_trigger` before learning can begin. In practice, every parent enables the trigger immediately after spawn, making the disabled-by-default state a ceremony step that delays learning without adding safety. Three of six production teams never had learning enabled because no parent remembered to call `enable_trigger`.

**Decision:** Bootstrap creates the learning trigger with `state='active'` and the existing daily cron (`0 2 * * *` + per-team jitter). Three readiness gates are evaluated at runtime when the trigger fires:

1. `bootstrapped=1` — team has completed its bootstrap task
2. `scope_keywords` present — at least one scope keyword exists for topic derivation
3. All 6 required tools present — `web_fetch`, `vault_set`, `vault_get`, `memory_save`, `memory_search`, `memory_list`

If any gate fails, the skill logs a warning naming the failing gate(s) and skips execution. The trigger remains active — the next scheduled firing re-evaluates gates. The parent retains full authority to disable or update the trigger via `disable_trigger` / `update_trigger`.

**Supersedes ADR-33 bootstrap section.** ADR-33's "disabled by default" bootstrap behavior is replaced by "active with readiness gates." All other ADR-33 decisions (session validation, corroboration, journal, deprioritized sources) remain unchanged.

See [[Triggers#Learning Trigger]], [[Self-Evolution#Autonomous Learning]], [[Team-Configuration#Autonomous Learning]].

**Consequences:**
- Teams begin learning as soon as readiness gates pass — no parent ceremony step.
- Gate-skip-and-log means a trigger created before tools are provisioned is harmless; it simply skips until ready.
- Parents can still disable learning at any time — the authorization model is unchanged.
- Existing trigger management tools (enable/disable/update/test) work identically.
- The readiness gate check adds negligible overhead (3 SQLite reads per firing).

---

### ADR-36: Main Team Task Processing and Dead-Letter Detection

**Status:** Accepted

**Superseded:** Dead-Letter Detection section superseded by [[Architecture-Decisions#ADR-38]]. Main Team Bootstrap and Root-Team Escalation sections remain active.

**Context:** The main team runs a task consumer like any other team, but its operational role is unique: it handles user-facing interactions, delegates to children, and runs maintenance. There is no mechanism to detect tasks stuck in `pending` or `running` for abnormally long periods — a crashed child or blocked session leaves tasks silently unprocessed. The current docs describe root escalation as an error (Scenarios.md:303-306). In production, 5 escalations sat pending for 1-4 days because main never dequeued them.

**Decision:**

#### Main Team Bootstrap

Main bootstraps with `bootstrapped=1` and a task consumer enabled. Maintenance operations (rule updates, org-tree changes) run in dedicated topic sessions per [[Conversation-Threading]]. The main team processes its own task queue like any child team — escalations, trigger adjustments, and governance tasks all flow through the standard workflow (see [[Task-Workflow]]).

#### Dead-Letter Detection

*Superseded — see [[Architecture-Decisions#ADR-38]].*

#### Root-Team Escalation

The root team (main) has no parent. The escalation chain is: child → parent → main → user. Main escalates directly to the user when it cannot address an issue. Root-team owns its own maintenance triggers (learning, reflection). See [[Triggers#Reflection Trigger]] and [[Durability-Recovery#Stall Detection]].

**Consequences:**
- Alert routing reuses existing escalation chain; no new notification infrastructure.
- Root-team special case avoids infinite escalation loop.

---

### ADR-37: Self-Reflection Sessions

**Status:** Accepted

**Context:** Teams improve reactively through the evolution flow (detect problem → propose fix) and proactively through learning (discover external knowledge). Neither mechanism provides structured introspection: reviewing recent task outcomes to identify systematic inefficiencies or recurring failures. In production, every fix has been user-initiated — zero autonomous self-improvement occurred.

**Decision:** Add a reflection-cycle skill (`/app/system-rules/skills/reflection-cycle.md`) that runs a 6-phase introspective cycle:

1. **JOURNAL READ** — Load reflection journal from vault (`vault_get("reflection:journal")`)
2. **EVIDENCE GATHER** — Query completed tasks via `list_completed_tasks` for outcome patterns (failures, duration outliers, user corrections)
3. **DIAGNOSE** — Identify the single highest-impact inefficiency or failure pattern
4. **PROPOSE** — Draft ONE skill/rule change targeting accuracy or efficiency only. No scope expansion, no new capabilities.
5. **APPLY** — Apply through the standard evolution flow (governance guards enforced). Cooldown: same skill cannot be modified in consecutive cycles.
6. **JOURNAL UPDATE** — Record diagnosis, proposal, outcome, and next focus in vault

**Constraints:**
- ONE change per cycle. Multiple diagnoses are journaled for future cycles.
- Changes target accuracy (fewer failures) or efficiency (faster completion) only — no scope expansion, no new capabilities.
- Teams can only modify their own team-owned skills and plugins (governance enforced).
- Max duration: 15 minutes per session.

**Schedule:** 1 hour after the learning trigger (3 AM base + per-team jitter). All teams including main. Same readiness gates as learning ([[Architecture-Decisions#ADR-35]]): `bootstrapped=1`, `scope_keywords` present, required tools present.

**Required tools:** `vault_get`, `vault_set`, `memory_save`, `memory_search`, `memory_list`, `list_completed_tasks`

See [[Self-Evolution#Self-Reflection]], [[Triggers#Reflection Trigger]], [[Organization-Tools]].

**Consequences:**
- Teams gain a structured mechanism for self-improvement based on their own task outcomes.
- ONE-change-per-cycle + cooldown prevents cascading self-modifications.
- Governance guards prevent scope creep — reflection cannot grant new capabilities.
- Journal provides audit trail of all reflection decisions and their outcomes.
- 15-minute budget limits resource consumption per reflection session.

---

### ADR-38: Task Queue Stall Detection (Engine-Level Infrastructure)

**Status:** Accepted

**Supersedes:** Dead-Letter Detection section of [[Architecture-Decisions#ADR-36]]

**Context:** ADR-36 introduced dead-letter detection as a scheduled trigger on the main team, consuming an LLM session every 10 minutes to run a SQL scan. This is unnecessary overhead — the detection logic requires no LLM judgment. It also couples a system-level concern to the main team's trigger/task pipeline. The existing codebase has precedent for infrastructure-level periodic checks: `cleanOlderThan()` for channel interaction cleanup, BrowserRelay idle cleanup.

**Decision:** Stall detection is a periodic infrastructure check in `task-consumer.ts`, not a trigger.

#### Execution Model

A `startStallDetector()` function runs a `setInterval` every 10 minutes inside the task-consumer module. Called from bootstrap after trigger engine init. No LLM session, no task queue entry, no trigger row. Stopped via `stopStallDetector()` on graceful shutdown.

Always-on, non-configurable. Not visible in the Trigger Manager panel — it is infrastructure, not a managed trigger. The Stall Detection Monitor panel on the Admin Dashboard queries `task_queue` directly (unchanged from ADR-36).

#### Detection Rules

Query `task_queue` for non-terminal tasks exceeding thresholds:

- `pending` > 1 hour → warning
- `pending` or `running` > 24 hours → error + escalation

Exclusions:

- `cancelled` tasks (terminal, not stalled)
- Tasks with status `done` or `failed` (terminal)

Re-alert behavior: each scan re-alerts for tasks still exceeding thresholds. Repeated warnings on successive scans are intentional — keeps stalled tasks visible until resolved.

#### Alert Routing

Follows the same routing semantics as the former trigger-based scan:

- `sourceChannelId` present on stalled task → route alert to originating channel
- `sourceChannelId` absent (schedule-triggered tasks, escalations) → route via `escalate()` to the stalled task's parent team, following the standard escalation chain (child → parent → main → user)

Stall alerts are engine-level system notifications (like overlap alerts per [[Triggers#Overlap Alerts]]), not task-completion notifications. They bypass the task-notification pipeline in Channel-Adapters. This is consistent with how overlap alerts already work.

#### Migration / Cleanup

Bootstrap sequence:

1. `DELETE FROM trigger_configs WHERE team = 'main' AND name = 'dead-letter-scan'`
2. `initTriggerEngine()` / `loadFromStore()` — old trigger no longer loaded
3. `startStallDetector()` — new infrastructure detector begins

Order matters: cleanup BEFORE trigger load prevents the old trigger from registering and firing alongside the new detector.

No schema changes — detection queries existing `task_queue` fields (`status`, `created_at`, `team`, `options→sourceChannelId`).

#### Operator Visibility

- **Admin Dashboard:** Stall Detection Monitor panel (renamed from Dead-Letter Monitor) queries `task_queue` directly. Panel is unchanged — it reads task_queue, not trigger state.
- **Trigger Manager:** the `dead-letter-scan` trigger no longer appears. Stall detection is not a trigger and is not managed through Trigger Manager.
- **Logging:** same structured log entries (warn/error/debug levels), attributed to "stall detector" instead of "dead-letter-scan trigger". See [[Logging#Stall Detection Events]].

**Consequences:**
- Stalled tasks surfaced within 10 minutes of threshold breach (unchanged).
- No LLM sessions consumed for stall checks.
- One fewer trigger on the main team.
- No schema changes.
- Detection applies to all tasks regardless of source.
- Always-on — no admin toggle to accidentally disable.
