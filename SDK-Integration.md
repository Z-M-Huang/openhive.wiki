# SDK Integration

## Session Spawning

The Org MCP creates each team session using the Claude Agent SDK's `query()` function:

```typescript
const teamSession = query({
  prompt: initialTask,
  options: {
    // --- Prompt & Rules ---
    systemPrompt: {
      type: "preset",
      preset: "claude_code",
      append: buildRuleCascade(teamName, ancestors, runDir, dataDir, systemRulesDir)
               + "\n" + loadSkillsContent(runDir, teamName),  // skills/*.md appended here
    },

    // --- Tools & Permissions ---
    tools: { type: "preset", preset: "claude_code" }, // provides Read/Write/Edit/Bash/Glob/Grep/etc.
    permissionMode: "bypassPermissions",              // autonomous sessions — no interactive prompts
    allowDangerouslySkipPermissions: true,            // required with bypassPermissions
    canUseTool: buildToolAllowlist(teamConfig),        // deny-by-default: only config.yaml allowed_tools pass

    // --- Environment ---
    mcpServers: buildMcpConfig(teamConfig),            // from config.yaml mcp_servers
    env: resolveProvider(teamConfig.provider_profile, providers).env,  // API key from providers.yaml
    cwd: `{runDir}/teams/{teamName}/workspace`,
    additionalDirectories: [                           // other dirs agents may access
      `{runDir}/teams/{teamName}/memory`,
      `{runDir}/teams/{teamName}/org-rules`,
      `{runDir}/teams/{teamName}/team-rules`,
      `{runDir}/teams/{teamName}/skills`,
      `{runDir}/teams/{teamName}/subagents`,
    ],
    model: resolveProvider(teamConfig.provider_profile, providers).model,

    // --- Hooks (invariant enforcement) ---
    hooks: {
      PreToolUse: [
        { matcher: "Read|Write|Edit", hooks: [enforceWorkspaceBoundary] },
        { matcher: "Bash", hooks: [enforceWorkspaceBoundary] },
        { matcher: ".*", hooks: [auditLoggerStart] }
      ],
      PostToolUse: [
        { matcher: ".*", hooks: [auditLoggerEnd] }
      ]
    },

    // --- Logging & Output ---
    stderr: credentialScrubbingStderr,                 // scrubs secrets from SDK stderr output

    // --- Subagents ---
    agents: loadSubagents(runDir, teamName),           // SubagentDef[] from subagents/*.md
    maxTurns: teamConfig.maxTurns || 50,
  }
});
```

**Key SDK options explained:**

| Option | Purpose |
|---|---|
| `tools: { type: "preset", preset: "claude_code" }` | Gives agents access to built-in tools (Read, Write, Edit, Bash, Glob, Grep, etc.) |
| `systemPrompt: { type: "preset", preset: "claude_code", append: ... }` | Uses Claude Code's default tool instructions + appends the 4-level rule cascade and skills content |
| `permissionMode: "bypassPermissions"` | Autonomous sessions run without interactive permission prompts |
| `canUseTool: buildToolAllowlist(teamConfig)` | **Deny-by-default enforcement.** The SDK's `allowedTools` only auto-approves (doesn't restrict). For true deny-by-default, use `canUseTool` callback that checks against `config.yaml`'s `allowed_tools` list. |
| `stderr: credentialScrubbingStderr` | Intercepts SDK process output, scrubs secrets before forwarding to application logger |

## Directory Layout

Three separate root directories govern where configuration, data, and runtime state live:

| Variable | Default | Contents |
|---|---|---|
| `systemRulesDir` | baked into image | System-level rules (immutable, operator-managed) |
| `dataDir` | volume mount | Admin org rules (`rules/*.md`), `providers.yaml` |
| `runDir` | `.run/` | Per-team runtime dirs (`teams/{name}/workspace`, `memory`, etc.) |

All team working directories are rooted under `{runDir}/teams/{teamName}/`.

## Function Signatures

### `buildSessionContext(teamName, runDir)`

```typescript
buildSessionContext(teamName: string, runDir: string): SessionContext
// Returns: { cwd, additionalDirectories }
```

No secrets parameter. Constructs paths only. API credentials come from `resolveProvider`.

### `resolveProvider(profileName, providers)`

```typescript
resolveProvider(profileName: string, providers: ProvidersOutput): ResolvedProvider
// Returns: { model, env, secrets }
```

No secrets `Map` parameter. Reads API keys inline from the parsed `providers.yaml` config object
(`ProvidersOutput`). Supports `api` profiles (ANTHROPIC_API_KEY) and `oauth` profiles
(CLAUDE_CODE_OAUTH_TOKEN via env var reference).

### `buildQueryOptions(opts)`

```typescript
buildQueryOptions(opts: BuildQueryOptionsInput): QueryOptions
// opts includes: teamName, teamConfig, runDir, dataDir, systemRulesDir,
//                providers, orgMcpServer, availableMcpServers, ancestors, logger
// Returns: full SDK query() options, including agents: SubagentDef[]
```

The `agents` field is populated by `loadSubagents(runDir, teamName)`, which reads every
`subagents/*.md` file in the team directory and parses it into a `SubagentDef`.

## Rule Cascade (4 Levels)

Rules are assembled from most general to most specific, then appended to `systemPrompt`:

```
1. System rules       {systemRulesDir}/*.md           — baked into image, immutable
2. Admin org rules    {dataDir}/rules/*.md             — operator-managed, shared across all teams
3. Ancestor org-rules {runDir}/teams/{ancestor}/org-rules/*.md  — root → parent chain
   + Team org-rules   {runDir}/teams/{teamName}/org-rules/*.md
4. Team-only rules    {runDir}/teams/{teamName}/team-rules/*.md — override everything above
```

Each level has a labelled section header in the assembled string. Later sections take
precedence in conflict resolution (the validator warns on detected conflicts but never throws).

After the rule cascade, skill content from `skills/*.md` is appended under a `--- Skills ---`
header. Skill files describe step-by-step procedures the agent can follow.

## What the SDK Provides (No Custom Code Needed)

The Claude Agent SDK replaces most of v2's infrastructure:

| Capability | SDK Feature | Replaces |
|---|---|---|
| Agent execution | `query()` | Custom agent loop |
| Tool use | Built-in tool handling | Tool dispatch framework |
| Subagents | `agents` option | Custom subagent spawning |
| File operations | Read/Write/Edit/Glob/Grep | Custom file tools |
| Shell execution | Bash tool | Custom exec wrapper |
| MCP integration | `mcpServers` option | Custom MCP client |
| Session isolation | `cwd` + `additionalDirectories` options | Docker volume mounts |
| Invariant hooks | `hooks` option | Custom middleware |
| Project settings | `settingSources` | Custom config loading |

## On-Demand Team Spawning

Teams are spawned when work arrives and shut down on idle:

1. `delegate_task` targets a team that has no active session
2. Org MCP reads the team's `config.yaml`
3. Org MCP spawns a new `query()` session with the resolved config
4. Session processes the task queue
5. After configurable idle timeout with no new tasks, session shuts down
6. Next `delegate_task` spawns a fresh session

Sessions are disposable. No attempt is made to resume or persist SDK sessions. Continuity comes from durable state (SQLite) and memory (filesystem).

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
    OrgMCP->>OrgMCP: Read {runDir}/teams/qa/config.yaml
    OrgMCP->>OrgMCP: Resolve provider profile from providers.yaml, load rule cascade
    OrgMCP->>QA: spawn query() session
    OrgMCP->>SQLite: Record team status: active
    OrgMCP->>QA: Deliver task: "Run integration tests"
    QA->>QA: Execute (loads memory, runs tests)
    QA-->>Main: "Integration tests passed"
    Note over QA: Idle timeout expires
    OrgMCP->>SQLite: Record team status: idle
    OrgMCP->>QA: Shutdown session
```
