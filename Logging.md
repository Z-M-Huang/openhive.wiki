# OpenHive - Logging System

## Requirements

1. **ALL actions logged verbosely** with ALL parameters
2. Configurable log levels (debug, info, warn, error)
3. Logs saved to database (GORM/SQLite)
4. Web portal can view and filter logs
5. Auto-archive when DB logs exceed size threshold
6. Keep configurable number of archive copies
7. Also output to stdout/stderr for container environments

## Log Entry Schema

```go
type LogEntry struct {
    ID         uint      `gorm:"primaryKey;autoIncrement"`
    Level      string    `gorm:"index;not null"`     // debug, info, warn, error
    Component  string    `gorm:"index;not null"`     // channel, container, orchestrator, api, config, ws, crypto
    Action     string    `gorm:"not null"`           // e.g., "container.start", "task.dispatch", "channel.message_received"
    Message    string    `gorm:"type:text;not null"` // human-readable description
    Params     string    `gorm:"type:text"`          // JSON - ALL action parameters (redacted)
    TeamName   *string   `gorm:"index"`
    TaskID     *string   `gorm:"index"`
    AgentName  *string
    ChatJID    *string
    RequestID  *string                               // API request correlation
    Error      *string   `gorm:"type:text"`          // error message if applicable
    DurationMS *int                                   // operation duration
    CreatedAt  time.Time `gorm:"index"`
}
```

## What Gets Logged

### Container Operations
```
component: "container"
actions: "container.start", "container.stop", "container.health_check",
         "container.ensure_running", "container.cleanup", "container.restart"
params: {"team_name": "...", "container_id": "...", "image": "...", "memory_mb": 512, ...}
```

### WebSocket Operations
```
component: "ws"
actions: "ws.connect", "ws.disconnect", "ws.container_init",
         "ws.task_dispatch", "ws.task_result", "ws.heartbeat",
         "ws.escalation", "ws.tool_call", "ws.tool_result",
         "ws.shutdown", "ws.ready"
params: {"tid": "...", "team_name": "...", "aid": "...", "task_id": "...", ...}
Note: secrets/api_keys NEVER logged, even with verbose_params=true
```

### Channel Operations
```
component: "channel"
actions: "channel.connect", "channel.disconnect", "channel.message_received",
         "channel.message_sent", "channel.typing"
params: {"channel": "discord", "jid": "...", "sender": "...", "content_length": 100, ...}
Note: message content logged at debug level only
```

### Task Operations
```
component: "orchestrator"
actions: "task.create", "task.dispatch", "task.assign", "task.start",
         "task.complete", "task.fail", "task.cancel", "task.decompose",
         "task.consolidate", "task.callback"
params: {"task_id": "...", "team_name": "...", "agent_name": "...", "title": "...", ...}
```

### Config Operations
```
component: "config"
actions: "config.load", "config.save", "config.validate", "config.reload",
         "config.team_create", "config.team_delete"
params: {"file": "...", "team_name": "...", "changes": [...], ...}
```

### API Operations
```
component: "api"
actions: "api.request", "api.response"
params: {"method": "GET", "path": "/api/v1/...", "status": 200, "duration_ms": 45, ...}
```

## Sensitive Field Redaction

Even with `verbose_params: true`, these fields are ALWAYS redacted:
- `api_key` -> `"***redacted***"`
- `master_key` -> `"***redacted***"`
- `oauth_token` -> `"***redacted***"`
- `token` -> `"***redacted***"`
- `authorization` header -> `"***redacted***"`
- `secrets` object -> `"***redacted***"`

## Auto-Archive Strategy

```
Configuration:
  system.logging.archive.max_size_mb: 100     # trigger threshold
  system.logging.archive.keep_copies: 5       # max archive files
  system.logging.archive.archive_path: "./data/archives"

Archive Flow:
1. Background goroutine runs every 5 minutes
2. Calls LogStore.EstimateSize()
3. If size > max_size_mb * 1024 * 1024:
   a. Get oldest 10,000 logs via LogStore.GetOldestLogs(10000)
   b. Write to archives/openhive-logs-{YYYYMMDD-HHmmss}.json.gz
   c. Delete archived logs from DB via LogStore.DeleteLogs(ids)
   d. Repeat until under threshold
4. Count archive files in archive_path
5. If count > keep_copies: delete oldest files
6. Log the archival action itself
```

Archive file format (gzipped JSON lines):
```json
{"id":1,"level":"info","component":"container","action":"container.start","message":"Started team container","params":"{\"team_name\":\"backend\"}","created_at":"2026-02-28T12:00:00Z"}
{"id":2,"level":"debug","component":"ws","action":"ws.container_init","message":"Sent container_init to backend team","params":"{\"tid\":\"tid-backend-123\",\"agent_count\":3}","created_at":"2026-02-28T12:00:01Z"}
```

## Dual Output

Every log entry is written to:
1. **Database** (via GORM LogStore) - for web portal querying
2. **Stdout/stderr** (via Go slog) - for `docker logs` and terminal visibility

```go
func (l *DBLogger) Log(ctx context.Context, level LogLevel, component, action, message string, params map[string]interface{}) {
    // Redact sensitive fields
    redacted := redactSensitive(params)

    // Write to database
    entry := &LogEntry{
        Level:     string(level),
        Component: component,
        Action:    action,
        Message:   message,
        Params:    toJSON(redacted),
        // ... other fields from context
    }
    l.store.CreateLog(ctx, entry)

    // Write to slog (stdout)
    slog.Log(ctx, toSlogLevel(level), message,
        "component", component,
        "action", action,
        "params", redacted,
    )
}
```
