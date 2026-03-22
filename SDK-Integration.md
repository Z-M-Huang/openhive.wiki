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
      append: loadRules(teamConfig.name),             // append rule cascade to Claude Code's built-in prompt
    },
    settingSources: ["project"],                       // loads CLAUDE.md from workspace

    // --- Tools & Permissions ---
    tools: { type: "preset", preset: "claude_code" }, // provides Read/Write/Edit/Bash/Glob/Grep/etc.
    permissionMode: "bypassPermissions",              // autonomous sessions — no interactive prompts
    allowDangerouslySkipPermissions: true,            // required with bypassPermissions
    canUseTool: buildToolAllowlist(teamConfig),        // deny-by-default: only config.yaml allowed_tools pass

    // --- Environment ---
    mcpServers: buildMcpConfig(teamConfig),            // from config.yaml mcp_servers
    env: resolveSecretRefs(teamConfig.secret_refs),    // from /data/secrets/{team}.env
    cwd: `/data/teams/${teamConfig.name}/workspace`,
    model: resolveProviderProfile(teamConfig.provider_profile),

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
    agents: loadSubagents(teamConfig.name),            // from subagents/*.md
    maxTurns: teamConfig.maxTurns || 50,
  }
});
```

**Key SDK options explained:**

| Option | Purpose |
|---|---|
| `tools: { type: "preset", preset: "claude_code" }` | Gives agents access to built-in tools (Read, Write, Edit, Bash, Glob, Grep, etc.) |
| `systemPrompt: { type: "preset", preset: "claude_code", append: ... }` | Uses Claude Code's default tool instructions + appends our rule cascade |
| `permissionMode: "bypassPermissions"` | Autonomous sessions run without interactive permission prompts |
| `canUseTool: buildToolAllowlist(teamConfig)` | **Deny-by-default enforcement.** The SDK's `allowedTools` only auto-approves (doesn't restrict). For true deny-by-default, use `canUseTool` callback that checks against `config.yaml`'s `allowed_tools` list. |
| `stderr: credentialScrubbingStderr` | Intercepts SDK process output, scrubs secrets before forwarding to application logger |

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
| Session isolation | `cwd` + `env` options | Docker volume mounts |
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
    OrgMCP->>OrgMCP: Read /data/teams/qa/config.yaml
    OrgMCP->>OrgMCP: Resolve secrets, provider profile, rules
    OrgMCP->>QA: spawn query() session
    OrgMCP->>SQLite: Record team status: active
    OrgMCP->>QA: Deliver task: "Run integration tests"
    QA->>QA: Execute (loads memory, runs tests)
    QA-->>Main: "Integration tests passed"
    Note over QA: Idle timeout expires
    OrgMCP->>SQLite: Record team status: idle
    OrgMCP->>QA: Shutdown session
```
