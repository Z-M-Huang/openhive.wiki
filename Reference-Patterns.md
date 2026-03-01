# OpenHive - Reference Implementation Patterns

## NanoClaw Patterns to Replicate (in Go)

Source: `/app/nanoclaw/`

### 1. Channel Adapter Pattern
**File:** `src/channels/whatsapp.ts`, `src/channels/discord.ts`
**Pattern:** Unified `Channel` interface with `connect()`, `sendMessage()`, `ownsJid()`, `setTyping()`
**Go equivalent:** `ChannelAdapter` interface — same methods, but fully extensible (any channel, not just Discord/WhatsApp)

### 2. Message Routing Loop
**File:** `src/index.ts` (startMessageLoop, lines 328-423)
**Pattern:** Poll DB every 2s for new messages, group by JID, check trigger, enqueue
**Go equivalent:** goroutine with ticker, same cursor-based approach

### 3. Per-Group Queue with Concurrency Control
**File:** `src/group-queue.ts`
**Pattern:** Per-group work queue, global `MAX_CONCURRENT_CONTAINERS`, IPC piping to active containers
**Go equivalent:** Channel-based queue per team, semaphore for global limit

### 4. Container Spawn
**File:** `src/container-runner.ts` (runContainerAgent, lines 254-400)
**Pattern:** Build volume mounts, spawn container, write JSON to stdin, parse stdout markers
**Go equivalent:** Docker SDK create+start. Volume mounts for workspace, config, skills.
**Key difference:** NanoClaw uses stdin/stdout markers. OpenHive uses **WebSocket** — container connects to Go backend on startup, receives init config as first WS message. No stdin piping or stdout parsing.

### 5. Secrets via WebSocket Init (Never Disk)
**File:** `src/container-runner.ts` (readSecrets, lines 206-208)
**Pattern:** Read from .env, pass in ContainerInput.secrets, sanitize from Bash
**Go equivalent:** Read from env vars, include in WebSocket `container_init` message. Never written to disk or container env vars.
**Key difference:** NanoClaw passes secrets via stdin. OpenHive passes via WebSocket init message.

### 6. ~~Stdout Marker Parsing~~ → Replaced by WebSocket
**File:** `src/container-runner.ts` (lines 308-358)
**Pattern:** Buffer stdout, scan for `OUTPUT_START`/`OUTPUT_END`, parse JSON between
**OpenHive:** **Not replicated.** WebSocket replaces stdout markers entirely. Results sent as `task_result` JSON messages over WebSocket. No stdout parsing fragility.

### 7. ~~File-Based IPC for Follow-up Messages~~ → Replaced by WebSocket
**File:** `container/agent-runner/src/index.ts` (IPC polling, lines 371-386)
**Pattern:** Write JSON files to `/workspace/ipc/input/`, poll every 500ms, `_close` sentinel
**OpenHive:** **Not replicated.** WebSocket provides instant bidirectional messaging. `task_dispatch` messages sent over WS for follow-ups. `shutdown` message replaces `_close` sentinel. No file polling, no `/workspace/ipc/` directory.

### 8. Agent Runner SDK Integration
**File:** `container/agent-runner/src/index.ts` (lines 417-456)
**Pattern:** `query()` with cwd, resume, allowedTools, permissionMode, env (secrets)
**Key difference:** NanoClaw has one `query()` per container. OpenHive's container orchestrator manages multiple `query()` calls — one per agent, potentially concurrent.
```typescript
// NanoClaw: single agent
query({ cwd: '/workspace', resume: sessionId, ... })

// OpenHive: per-agent, managed by container orchestrator
for (const agent of agents) {
  // Each is a separate SDK instance
  // cwd is /workspace; container orchestrator sets per-task working dir
  // within that (e.g., /workspace/work/tasks/<task-id>/) before invoking query()
  query({
    cwd: '/workspace/work/tasks/' + task.id,
    prompt: taskPrompt,
    resume: agent.sessionId,
    model: agent.model,
    systemPrompt: agent.systemPrompt,
    allowedTools: agent.allowedTools,
    permissionMode: 'bypassPermissions',
    maxTurns: agent.maxTurns,
    env: { ...providerEnvVars, ANTHROPIC_DEFAULT_MODEL: agent.model },
  })
}
```

### 9. Bash Sanitization Hook
**File:** `container/agent-runner/src/index.ts` (createSanitizeBashHook, lines 193-210)
**Pattern:** PreToolUse hook that prepends `unset ANTHROPIC_API_KEY ...` to Bash commands
**Node.js equivalent:** Same pattern in our agent executor, applied per SDK instance

### 10. Crash Recovery via Cursor Rollback
**File:** `src/index.ts` (processGroupMessages, lines 133-245)
**Pattern:** Advance cursor BEFORE processing; if error before output sent, rollback cursor
**Go equivalent:** Same pattern with DB cursor storage

## dev-buddy Patterns to Replicate

Source: `/app/vcp/plugins/dev-buddy/`

### 1. Multi-Provider Configuration
**File:** `types/presets.ts`
**Pattern:** Discriminated union: ApiPreset (base_url + api_key), SubscriptionPreset, CliPreset
**Our equivalent:** Provider config in YAML with `type` field (`anthropic_direct` or `oauth` only — no OpenAI)

### 2. Provider Environment Setup
**File:** `scripts/session-manager.ts` (buildSessionEnv, lines 49-68)
**Pattern:** Set ANTHROPIC_BASE_URL, ANTHROPIC_API_KEY, model override env vars
**Our equivalent:** Container orchestrator sets these per-agent SDK instance from provider config
**Correct env vars:** `ANTHROPIC_DEFAULT_HAIKU_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL` (not the deprecated `ANTHROPIC_SMALL_FAST_MODEL`)
**Critical:** This is how we support per-agent model selection. Each agent's SDK instance gets its own env.

### 3. Task-Based Dependency Enforcement
**File:** `skills/dev-buddy-feature-implement/SKILL.md`
**Pattern:** Tasks created with `blockedBy` dependencies, only unblocked tasks can start
**Our equivalent:** Task DAG with dependency edges. Tasks can be blocked, run in parallel when independent, continue when dependencies complete.

### 4. API Key Masking
**File:** `scripts/preset-utils.ts` (maskApiKey, lines 44-47)
**Pattern:** Show only last 4 characters: `***...abc1`
**Our equivalent:** Same pattern in API responses and logs

### 5. Validation Patterns
**File:** `scripts/preset-utils.ts` (validatePreset, lines 157-268)
**Pattern:** Runtime validation of config objects with detailed error messages
**Our equivalent:** Go validation functions for master + team configs, including AID uniqueness checks

## Key Differences from NanoClaw

| Aspect | NanoClaw | OpenHive |
|--------|----------|----------|
| Main process | Node.js | Go |
| Agents per container | 1 | Multiple (managed by container orchestrator) |
| Container orchestrator | None (single agent runner) | Node.js process managing multiple SDK instances |
| Team structure | Flat (per-group) | Hierarchical (tree) with escalation chain |
| Agent identity | Name-based | AID (globally unique Agent ID) |
| Inter-container comms | N/A (flat) | Go Orchestrator routes all messages via WebSocket |
| Communication protocol | stdin/stdout markers + file IPC | **WebSocket** (persistent, bidirectional, JSON) |
| Communication scope | Any group can message | Hierarchy-enforced (agents talk to authorized peers only) |
| Config | .env + DB (registered_groups) | YAML files (master + per-team) |
| Task flow | Direct message → agent | Task → leader → decompose → members → consolidate → report up |
| Task dependencies | None | DAG with blocking, parallel execution, continuation |
| Web UI | None | React portal (monitoring + config) |
| Agent creation | User talks to main group | User talks to assistant, assistant uses SDK custom tools |
| Skill management | .claude/skills/ directory | Per-team skills/ folder + URL loading |
| Skills sharing | Shared across groups | Team-specific, no sharing |
| Channels | Discord + WhatsApp only | Extensible interface (any channel) |
| Provider support | Single provider | Multiple providers, per-agent config |
| Provider protocol | Anthropic only | Anthropic-protocol only (same, but explicit) |
| Heartbeat | None | 30-second full agent status reports |
| Agent tools | MCP server | SDK custom tools (no MCP) |

## Key Differences from dev-buddy

| Aspect | dev-buddy | OpenHive |
|--------|-----------|----------|
| Runtime | Claude Code plugin (Bun) | Standalone application (Go + Docker) |
| Interaction | CLI / Claude Code | Any messaging channel (Discord, WhatsApp, email, etc.) |
| Pipeline | Fixed stages (plan, review, implement) | Dynamic (leader decides decomposition) |
| Provider config | ~/.vcp/ai-presets.json | Global `data/providers.yaml` presets (agents reference by name) |
| Provider support | Anthropic + OpenAI + CLI | Anthropic-protocol only |
| Agent types | Fixed roles (planner, reviewer, implementer) | User-defined via team config |
| Agent identity | Role-based | AID-based (globally unique) |
| Container model | Session managers (HTTP wrappers) | Full containers with multi-agent orchestrator |
| Hierarchy | Flat (leader + reviewers + implementers) | Unlimited nesting (teams within teams) |
| Escalation | Not supported | Layer-by-layer up to user and back down |
| Communication | HTTP between session managers | WebSocket between Go backend and containers |
