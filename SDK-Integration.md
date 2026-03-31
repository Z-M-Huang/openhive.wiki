# SDK Integration

## Session Engine

OpenHive uses the Vercel AI SDK 6 (`ai@^6`) as its session engine. Each team session is powered by `streamText()` with tool-loop support, MCP client connectivity, and per-step callbacks.

```typescript
const result = await streamText({
  model: registry.languageModel(`${providerName}:${modelId}`),
  system: buildRuleCascade(teamName, ancestors, runDir, dataDir, systemRulesDir)
           + "\n" + loadSkillsContent(runDir, teamName),  // skills/*.md appended
  messages: [{ role: 'user', content: task }],
  tools: { ...builtinTools, ...mcpTools, ...subagentTools },
  activeTools: resolveActiveTools(allToolNames, teamConfig.allowed_tools),
  maxSteps: teamConfig.maxTurns || 50,
  onStepFinish({ stepType, text, toolCalls }) {
    // Progress reporting: ack on first text, progress on tool calls
  },
});
```

**Key components explained:**

| Component | Purpose |
|---|---|
| `streamText()` | AI SDK 6 streaming text generation with automatic tool loop |
| `activeTools` | Deny-by-default enforcement. Only tools matching `config.yaml` `allowed_tools` are active. Replaces the old `canUseTool` callback. |
| Built-in tools | Read, Write, Edit, Glob, Grep, Bash — defined via `tool()` with inline guards (workspace boundary, governance, credential write protection, audit logging) |
| MCP tools | Discovered via `createMCPClient()` from `@ai-sdk/mcp`. org-MCP tools (spawn_team, delegate_task, etc.) are loaded dynamically. |
| Subagent tools | Created via AI SDK `tool()` wrapping `generateText()`. Each subagent runs with isolated context. |
| `maxSteps` | Replaces `maxTurns`. Controls the maximum number of tool-use steps before the session completes. |

## Provider Registry

Provider profiles from `providers.yaml` are resolved into an AI SDK provider registry:

```typescript
import { createProviderRegistry } from 'ai';
import { createAnthropic } from '@ai-sdk/anthropic';
import { createOpenAI } from '@ai-sdk/openai';

const registry = createProviderRegistry({
  anthropic: createAnthropic({ apiKey }),
  openai: createOpenAI({ apiKey, baseURL }),
});
const model = registry.languageModel(`${providerName}:${modelId}`);
```

Each profile in `providers.yaml` specifies a `provider` field (`anthropic` or `openai`) that determines which AI SDK provider is used. For OpenAI-compatible proxies, the `openai` provider uses `.chat()` to target the Chat Completions API.

## Directory Layout

Three separate root directories govern where configuration, data, and runtime state live:

| Variable | Default | Contents |
|---|---|---|
| `systemRulesDir` | baked into image | System-level rules (immutable, operator-managed) |
| `dataDir` | volume mount | Admin org rules (`rules/*.md`), `providers.yaml` |
| `runDir` | `.run/` | Per-team runtime dirs (`teams/{name}/`, `memory`, etc.) |

All team working directories are rooted under `{runDir}/teams/{teamName}/`.

## Function Signatures

### `handleMessage(msg, deps, opts?)`

```typescript
handleMessage(msg: ChannelMessage, deps: MessageHandlerDeps, opts?: HandleMessageOpts): Promise<MessageResult>
// Assembles session config inline: resolves provider, builds rule cascade + skills + memory,
// assembles tools (built-in + MCP + subagents), runs streamText(), returns result.
```

Session configuration is assembled directly within `message-handler.ts` — there is no separate config builder. The prompt is assembled by `prompt-builder.ts` from core instructions (including workspace path), tool availability, credentials, HTTP rules, rule cascade, skills, memory, and recent conversation history.

### `resolveProvider(profileName, providers)`

```typescript
resolveProvider(profileName: string, providers: ProvidersOutput): ResolvedProvider
// Returns: { providerName, modelId, secrets }
```

Reads provider profile from `providers.yaml`. Returns the provider name (for registry lookup), model ID, and secret values for credential scrubbing.

### `assembleTools(teamConfig, teamName, deps, ...)`

```typescript
assembleTools(teamConfig, teamName, deps, registry, profileName, modelId, ctx,
              providerSecrets, credValues, sourceChannelId?): Promise<ToolSet>
```

Builds the complete tool set: built-in tools (with guards and audit wrappers), MCP tools from org-MCP, and subagent tools.

## Built-in Tools

Six built-in tools replace the Claude Agent SDK's preset tools. Each is defined via AI SDK `tool()` with inline security guards:

| Tool | Guards |
|---|---|
| Read | Workspace boundary (path must be within team cwd or allowed dirs) |
| Write | Workspace boundary + governance (blocks system-rules, admin-rules, config.yaml) + credential write guard |
| Edit | Workspace boundary + governance + credential write guard |
| Glob | Workspace boundary |
| Grep | Workspace boundary |
| Bash | Credential protection (blocks file writes containing credential values) |

All tools are wrapped with `withAudit()` for structured logging with credential scrubbing.

## MCP Bridge

Org-MCP tools are discovered via `@ai-sdk/mcp`:

```typescript
import { createMCPClient } from '@ai-sdk/mcp';

const orgMcp = await createMCPClient({
  transport: { type: 'http', url: `http://localhost:${orgMcpPort}/mcp` },
});
const mcpTools = await orgMcp.tools();
```

MCP tools are decorated with audit wrappers and credential scrubbing before being passed to `streamText()`.

## Rule Cascade (4 Levels)

Rules are assembled from most general to most specific, then set as the `system` prompt:

```
1. System rules       {systemRulesDir}/*.md           — baked into image, immutable
2. Admin org rules    {dataDir}/rules/*.md             — operator-managed, shared across all teams
3. Ancestor org-rules {runDir}/teams/{ancestor}/org-rules/*.md  — root → parent chain
   + Team org-rules   {runDir}/teams/{teamName}/org-rules/*.md
4. Team-only rules    {runDir}/teams/{teamName}/team-rules/*.md — override everything above
```

Each level has a labelled section header in the assembled string. Later sections take precedence in conflict resolution.

After the rule cascade, skill content from `skills/*.md` is appended under a `--- Skills ---` header, and memory content from `memory/MEMORY.md` is appended under a `--- Memory ---` header.

### Workspace Path Injection

The system prompt includes the team's absolute workspace path (e.g., `/app/.run/teams/ops-team/`). This tells agents exactly where their files live, preventing them from guessing incorrect paths like `/workspace/`. The `cwd` value from `context-builder.ts` is passed to `buildCoreInstructions()` in `prompt-builder.ts`.

### Conversation Context Injection

Recent channel interactions are injected into the system prompt after memory. `message-handler.ts` uses BFS over `orgTree.getChildren()` to collect the team's ID and all descendant team IDs, then queries `InteractionStore.getRecentByChannel(channelId, teamIds, 10)` for the last 10 interactions on the originating channel. `buildConversationHistorySection()` in `prompt-builder.ts` formats these as timestamped entries showing who said what. This gives agents awareness of prior conversation on the same channel.

Interactions are stored in the `channel_interactions` SQLite table with 24-hour retention. Only inbound messages, final outbound replies, and async task notifications are logged — intermediate frames (ack/progress) are not.

### Tool Path Resolution

Built-in file tools (Read, Write, Edit) resolve `file_path` against the team's `cwd` using `resolve(cwd, file_path)` before any I/O operation. This ensures relative paths resolve against the team workspace directory, not `process.cwd()`. The resolved path is then validated by `assertInsideBoundary()` and `assertGovernanceAllowed()`.

## Subagents

Subagent definitions from `subagents/*.md` are converted into AI SDK `tool()` definitions. Each subagent tool wraps a `generateText()` call with isolated context:

```typescript
const subagentTool = tool({
  description: agentDef.description,
  parameters: z.object({ task: z.string() }),
  execute: async ({ task }) => {
    const result = await generateText({
      model, system: agentDef.instructions,
      messages: [{ role: 'user', content: task }],
      tools: subagentTools, maxSteps: 10,
    });
    return result.text;
  },
});
```

Subagents run with isolated context — the parent session sees only the final result text, not intermediate tool calls.

## On-Demand Team Spawning

Teams are spawned when work arrives:

1. `delegate_task` targets a team via the task queue
2. `TaskConsumer` dequeues the task and reads the team's `config.yaml`
3. `handleMessage()` creates a `streamText()` session with the resolved config
4. Session processes the task and returns a result
5. Result is routed back to the originating channel via `sourceChannelId`

Sessions are disposable. No attempt is made to resume or persist AI SDK sessions. Continuity comes from durable state (SQLite) and memory (filesystem).

---

## Scenario 3: On-Demand Team Spawning

Work arrives for a team that does not yet have an active session.

```mermaid
sequenceDiagram
    participant Main as Main Agent
    participant OrgMCP as Org MCP Server
    participant SQLite as SQLite
    participant QA as QA Team (new session)

    Main->>OrgMCP: delegate_task("qa", "Run integration tests")
    Note over OrgMCP: No active session for "qa"
    OrgMCP->>SQLite: Enqueue task with sourceChannelId
    Note over SQLite: TaskConsumer picks up task
    SQLite->>QA: spawn streamText() session
    QA->>QA: Execute (loads memory, runs tests)
    QA-->>Main: "Integration tests passed"
    Note over QA: Session ends after task completion
```
