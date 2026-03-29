# Logging

**Requirement:** Verbose structured logging for everything. All operations, at all levels, with full context. Logs are the primary debugging tool for an AI-driven system where behavior is non-deterministic.

## Log Levels

| Level | Purpose | Examples |
|---|---|---|
| `trace` | Fine-grained execution detail | Tool input/output, rule loading, prompt assembly, MCP message payloads |
| `debug` | Internal system decisions | Scope matching results, queue operations, session lifecycle events |
| `info` | Operational events | Team spawns/shutdowns, task delegation, escalation, trigger fires |
| `warn` | Recoverable problems | Task retry, session re-spawn, dedup collision, scope ambiguity |
| `error` | Failures requiring attention | Task permanently failed, session crash, config validation error, hook failure |

Default level: `info`. Configurable globally (`/data/config/logging.yaml`) and per-team (`config.yaml`).

## What Is Logged (Verbose by Default)

Every operation produces structured log entries:

- **Team lifecycle:** spawn, idle, shutdown, crash, re-spawn (with session duration, task count)
- **Task flow:** delegation, queue insertion, dispatch, completion, failure, re-queue (with correlation IDs)
- **Escalation:** escalation sent, received, resolved, timeout (with full escalation chain)
- **Tool calls:** tool name, input summary, duration, result summary, hook decisions (via PreToolUse/PostToolUse)
- **Routing:** list_teams queries, delegation target selection
- **Triggers:** fire, dedup hit, dedup miss, rate limit, dispatch target
- **Rule loading:** which rules loaded, cascade order, any conflicts detected
- **MCP operations:** MCP tool calls, MCP server connections/disconnections
- **Errors:** full stack traces, context, affected team/task/agent

## Transports (Dual Output)

Logs go to **two destinations** simultaneously:

1. **stdout** -- Structured JSON via Pino. Default sink. Always active. Enables `docker logs`, log aggregation, and piping to external services.
2. **SQLite** -- All log entries at `info` level and above persisted to `.run/openhive.db` `log_entries` table. Schema: `(id, level, message, context, duration_ms, created_at)`. Context is a JSON string containing structured metadata (team, taskId, tool name, etc.).

Users can add additional transports (Loggly, file rotation, etc.) via `/data/config/logging.yaml`:

```yaml
# /data/config/logging.yaml
level: info                    # global default
transports:
  stdout: { enabled: true }    # always on
  sqlite: { enabled: true, retention_days: 30 }
  # loggly: { enabled: true, token_ref: LOGGLY_TOKEN, subdomain: mycompany }
teams:
  operations: { level: debug } # per-team override
```

## Credential Scrubbing (Hard Requirement)

All log output is scrubbed before reaching ANY transport. Secret values are inline API keys resolved by the provider-resolver at spawn time; they are never read from `.env` files.

1. **`SecretString` class** -- wraps all secret values (including inline API keys from provider-resolver); `toString()` returns `[REDACTED]`. The `SecretString[]` array of active credentials is registered at spawn time as the scrub list. First line of defense.
2. **Team credential scrubbing** -- `PreToolUse` and `PostToolUse` audit hooks receive team credential values (from `config.yaml`) as `rawSecrets` and pass them to `scrubSecrets()`. This ensures team API keys are redacted from tool input/output logged by audit hooks. Values shorter than 8 characters are excluded to prevent over-redaction (aligned with `credential-scrubber.ts` threshold).
3. **Dynamic credential extraction** -- The audit hooks also inspect `tool_input.credentials` at call time and augment the scrub list with any credential values found. This catches credentials passed dynamically (e.g., via `spawn_team` with new credentials) that weren't in the pre-built `rawSecrets` list. Extraction is tool-agnostic — any tool passing a `credentials` object benefits.
4. **SDK `stderr` callback** -- intercepts SDK process output, scrubs all registered `SecretString` values before forwarding to Pino.
5. **Inline scrubbing layers** -- `scrubSecrets()` utility applied at multiple points: hooks, handlers, task consumer. Scrubs all registered secret values before any output reaches log sinks.
6. **PostToolUse hooks** -- scrub tool results before they enter the conversation context. Scrubbing happens **before** truncation to prevent partial secret leakage at the 200-character cutoff boundary.
7. **Agent response scrubbing** -- `handleMessage` and `TaskConsumer` scrub team credential values from SDK responses before returning or storing results.

No secret value ever appears in any log transport.
