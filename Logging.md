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
- **Scope admission:** accept/reject with matching keywords and scores
- **Triggers:** fire, dedup hit, dedup miss, rate limit, dispatch target
- **Rule loading:** which rules loaded, cascade order, any conflicts detected
- **MCP operations:** MCP tool calls, MCP server connections/disconnections
- **Errors:** full stack traces, context, affected team/task/agent

## Transports (Dual Output)

Logs go to **two destinations** simultaneously:

1. **stdout** -- Structured JSON via Pino. Default sink. Always active. Enables `docker logs`, log aggregation, and piping to external services.
2. **SQLite** -- All log entries at `info` level and above persisted to `/data/logs.db` for querying, retention, and replay. Schema: `(timestamp, level, team, task_id, correlation_id, event_type, message, context_json)`.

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
2. **SDK `stderr` callback** -- intercepts SDK process output, scrubs all registered `SecretString` values before forwarding to Pino.
3. **Pino scrubbing transport** -- final layer: regex-based scrubbing of any remaining registered secret patterns in serialized log output before writing to stdout or SQLite.
4. **PostToolUse hooks** -- can scrub tool results before they enter the conversation context.

No secret value ever appears in any log transport.
