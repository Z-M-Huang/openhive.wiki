# OpenHive - Logging

## Overview

OpenHive uses DB-backed structured logging with dual output: every log entry is written to both SQLite (via Drizzle ORM) and stdout (via pino). This gives the web portal queryable structured data while keeping `docker logs` visibility for terminal debugging.

**Stack:** pino (stdout) + Drizzle ORM + better-sqlite3 (DB persistence) + gzip archival (rotation).

### Log Entry Lifecycle

The following diagram shows the complete lifecycle of a log entry from application code through to archived storage:

```mermaid
graph LR
    A["Application Code"] --> B["log()"]
    B --> C{"Level Filter"}
    C -- "Below minLevel" --> D["Discard"]
    C -- "At or above" --> E["Redact"]
    E --> F["pino stdout"]
    E --> G["Batch Array"]
    G --> H{"Flush Trigger"}
    H -- "50 entries or 100ms timer" --> I["LogStore.create()"]
    I --> J["SQLite DB"]
    J --> K{"Archive Check\n(every 5 min)"}
    K -- "count > max_entries" --> L[".json.gz File"]
    L --> M["Rotate Old Archives"]
    K -- "count <= max_entries" --> N["No Action"]
```

## LogEntry Type

All log entries use the `LogEntry` interface defined in `backend/src/domain/types.ts`:

```typescript
export interface LogEntry {
  id: number;
  level: LogLevel;        // 'debug' | 'info' | 'warn' | 'error'
  component: string;      // e.g., 'channel', 'container', 'orchestrator', 'api', 'ws'
  action: string;         // e.g., 'container.start', 'task.dispatch'
  message: string;        // Human-readable description
  params?: JsonValue;     // ALL action parameters (redacted), arbitrary JSON
  team_name?: string;
  task_id?: string;
  agent_name?: string;
  request_id?: string;    // API request correlation
  error?: string;         // Error message if applicable
  duration_ms?: number;   // Operation duration in milliseconds
  created_at: Date;
}
```

Supporting types:

```typescript
export type LogLevel = 'debug' | 'info' | 'warn' | 'error';

export type JsonValue =
  | string
  | number
  | boolean
  | null
  | JsonValue[]
  | { [key: string]: JsonValue };
```

## DBLogger Implementation

The core logger is `DBLogger` in `backend/src/logging/logger.ts`. It implements dual-output structured logging with non-blocking batch writes to the database.

### Construction

```typescript
import { newDBLogger } from './logging/logger.js';

const logger = newDBLogger(logStore, 'info');
```

The factory takes a `LogStore` interface and a minimum `LogLevel`. The batch writer timer starts immediately on construction.

### How Logging Works

The log entry flow from ingestion through dual output:

```mermaid
graph LR
    A["log(entry)"] --> B{"Level Filter\n(below minLevel?)"}
    B -- "Yes" --> C["Discard"]
    B -- "No" --> D["Redactor"]
    D -- "redactParams()" --> E["JSON key walk"]
    D -- "redactString()" --> F["Pattern scan"]
    E --> G["Redacted Entry"]
    F --> G
    G --> H["pino stdout"]
    G --> I["Batch Array"]
    I --> J{"Flush?"}
    J -- "Batch = 50 entries" --> K["Eager Flush\n→ LogStore.create()"]
    J -- "100ms timer fires" --> L["Periodic Flush\n→ LogStore.create()"]
    K --> M["SQLite DB"]
    L --> M
```

### Batch Writer

Entries are buffered in an internal batch array. Two mechanisms trigger a flush to the database:

1. **Eager flush** -- when the batch reaches `BATCH_SIZE` (50 entries), `flushBatch()` fires synchronously (swaps the batch array and writes asynchronously).
2. **Periodic flush** -- a `setInterval` timer fires every `FLUSH_INTERVAL_MS` (100ms) to flush any partial batches that have not yet reached `BATCH_SIZE`.

Flushing is non-blocking. The batch array is swapped to a new empty array synchronously, and the old batch is written to the `LogStore` asynchronously. If `store.create()` throws, the dropped count increments and a pino warning is emitted -- the logger never crashes the process.

```typescript
class DBLogger {
  private readonly store: LogStore;
  private readonly minLevelIndex: number;
  private readonly redactor: Redactor;
  private readonly pino: PinoLogger;
  private batch: LogEntry[];
  private timer: ReturnType<typeof setInterval> | null;
  private dropped: number;
  private stopped: boolean;

  log(entry: LogEntry): void {
    if (this.stopped) return;
    if (levelIndex(entry.level) < this.minLevelIndex) return;

    // Set timestamp if not already set
    if (entry.created_at.getTime() === 0) {
      entry.created_at = new Date();
    }

    // Redact sensitive fields
    const redactedEntry: LogEntry = {
      ...entry,
      params: entry.params !== undefined
        ? JSON.parse(this.redactor.redactParams(JSON.stringify(entry.params)))
        : undefined,
      message: this.redactor.redactString(entry.message),
    };

    // Emit to pino stdout
    this.pinoOutput(redactedEntry);

    // Non-blocking batch -- drop if full
    if (this.batch.length >= BATCH_SIZE) {
      this.dropped++;
      return;
    }

    this.batch.push(redactedEntry);

    // Eager flush when batch is exactly full
    if (this.batch.length >= BATCH_SIZE) {
      this.flushBatch();
    }
  }
}
```

### Convenience Methods

`DBLogger` provides convenience methods that extract well-known fields from a data record and build a `LogEntry`:

```typescript
const logger = newDBLogger(logStore, 'info');

logger.info('task dispatched', {
  component: 'orchestrator',
  action: 'task.dispatch',
  team_name: 'backend-team',
  task_id: 'task-abc-123',
  duration_ms: 42,
});

logger.error('container failed to start', {
  component: 'container',
  action: 'container.start',
  error: 'image not found',
  team_name: 'backend-team',
});
```

### Shutdown

`stop()` clears the flush timer, flushes any remaining batch entries to the DB, and returns a Promise that resolves after the final `store.create()` call completes. Idempotent -- calling `stop()` a second time is a no-op. After `stop()`, any further `log()` calls are silently ignored.

```typescript
await logger.stop();
```

### Dropped Count

`droppedCount()` returns the number of entries lost due to backpressure (batch overflow) or `store.create()` failures since construction. Reported in the `/health` endpoint.

## Pino Output

Every entry logged above `minLevel` is also emitted to stdout via pino. The domain `LogLevel` maps directly to pino methods:

| LogLevel | Pino Method |
|----------|-------------|
| `debug`  | `pino.debug()` |
| `info`   | `pino.info()` |
| `warn`   | `pino.warn()` |
| `error`  | `pino.error()` |

Pino output includes structured fields: `component`, `action`, `team`, `task_id`, `agent`, `request_id`, `error`, `duration_ms`.

### Log Levels Reference

| Level | Pino Method | Numeric Index | Usage |
|-------|-------------|---------------|-------|
| `debug` | `pino.debug()` | 0 | Detailed debugging, message content, internal state |
| `info` | `pino.info()` | 1 | Normal operations: task dispatch, container start, API requests |
| `warn` | `pino.warn()` | 2 | Batch overflow, deprecation, non-critical issues |
| `error` | `pino.error()` | 3 | Failures: DB write error, container crash, SDK error |

## What Gets Logged

### Operation Categories Summary

| Component | Actions | Example Params |
|-----------|---------|----------------|
| `container` | `container.start`, `container.stop`, `container.health_check`, `container.ensure_running`, `container.cleanup`, `container.restart` | `team_name`, `container_id`, `image` |
| `ws` | `ws.connect`, `ws.disconnect`, `ws.container_init`, `ws.task_dispatch`, `ws.task_result`, `ws.heartbeat`, `ws.escalation`, `ws.tool_call`, `ws.tool_result`, `ws.shutdown`, `ws.ready` | `tid`, `team_name`, `aid`, `task_id` |
| `channel` | `channel.connect`, `channel.disconnect`, `channel.message_received`, `channel.message_sent`, `channel.typing` | `channel`, `jid`, `sender`, `content_length` |
| `orchestrator` | `task.create`, `task.dispatch`, `task.assign`, `task.start`, `task.complete`, `task.fail`, `task.cancel` | `task_id`, `team_name`, `agent_name` |
| `config` | `config.load`, `config.save`, `config.validate`, `config.reload`, `config.team_create`, `config.team_delete` | `file`, `team_name` |
| `api` | `api.request`, `api.response` | `method`, `path`, `status`, `duration_ms` |
| `memory` | `memory.read`, `memory.write`, `memory.inject`, `memory.cleanup` | `agent_aid`, `memory_type`, `file_path` |
| `proactive` | `proactive.check`, `proactive.skip`, `proactive.dispatch` | `agent_aid`, `interval_minutes`, `reason` |
| `trigger` | `trigger.fire`, `trigger.reject`, `trigger.add`, `trigger.remove` | `trigger_name`, `type`, `target_team` |
| `skill_registry` | `skill.install`, `skill.search`, `skill.refine` | `skill_name`, `registry_url`, `workspace_path` |

### Container Operations

```
component: "container"
actions: "container.start", "container.stop", "container.health_check",
         "container.ensure_running", "container.cleanup", "container.restart"
params: {"team_name": "...", "container_id": "...", "image": "...", ...}
```

### WebSocket Operations

```
component: "ws"
actions: "ws.connect", "ws.disconnect", "ws.container_init",
         "ws.task_dispatch", "ws.task_result", "ws.heartbeat",
         "ws.escalation", "ws.tool_call", "ws.tool_result",
         "ws.shutdown", "ws.ready"
params: {"tid": "...", "team_name": "...", "aid": "...", "task_id": "...", ...}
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
         "task.complete", "task.fail", "task.cancel"
params: {"task_id": "...", "team_name": "...", "agent_name": "...", ...}
```

### Config Operations

```
component: "config"
actions: "config.load", "config.save", "config.validate", "config.reload",
         "config.team_create", "config.team_delete"
params: {"file": "...", "team_name": "...", ...}
```

### API Operations

```
component: "api"
actions: "api.request", "api.response"
params: {"method": "GET", "path": "/api/v1/...", "status": 200, "duration_ms": 45, ...}
```

## Sensitive Field Redaction

Redaction is handled by the `Redactor` class in `backend/src/logging/redaction.ts`. Every log entry is redacted before both pino output and DB storage. There are two redaction passes:

### 1. JSON Params Redaction (`redactParams`)

Parses the params JSON string, recursively walks the value tree, and replaces the values of sensitive keys with `[REDACTED]`. Key matching is case-insensitive.

**Sensitive fields:**

| Field Name | Example Input | Output |
|------------|--------------|--------|
| `api_key` | `"sk-abc123..."` | `"[REDACTED]"` |
| `master_key` | `"my-secret"` | `"[REDACTED]"` |
| `oauth_token` | `"tok-xyz"` | `"[REDACTED]"` |
| `token` | `"bearer-abc"` | `"[REDACTED]"` |
| `authorization` | `"Bearer ..."` | `"[REDACTED]"` |
| `secrets` | `{...}` | `"[REDACTED]"` |

### Redacted Fields Reference

Both JSON params redaction and string message redaction are applied. The table below covers all redaction rules:

| Field Name | Match | Redaction | Example Input --> Output |
|------------|-------|-----------|--------------------------|
| `api_key` | Case-insensitive JSON key | Value replaced with `[REDACTED]` | `"sk-abc..."` --> `"[REDACTED]"` |
| `master_key` | Case-insensitive JSON key | Value replaced with `[REDACTED]` | `"my-secret"` --> `"[REDACTED]"` |
| `oauth_token` | Case-insensitive JSON key | Value replaced with `[REDACTED]` | `"tok-xyz"` --> `"[REDACTED]"` |
| `token` | Case-insensitive JSON key | Value replaced with `[REDACTED]` | `"bearer-abc"` --> `"[REDACTED]"` |
| `authorization` | Case-insensitive JSON key | Value replaced with `[REDACTED]` | `"Bearer ..."` --> `"[REDACTED]"` |
| `secrets` | Case-insensitive JSON key | Value replaced with `[REDACTED]` | `{...}` --> `"[REDACTED]"` |
| `API_KEY=` | String pattern (`UPPER=value`) | Value to next space replaced | `"API_KEY=sk-xyz"` --> `"API_KEY=[REDACTED]"` |
| `TOKEN=` | String pattern (`UPPER=value`) | Value to next space replaced | `"TOKEN=abc123"` --> `"TOKEN=[REDACTED]"` |

Nested objects and arrays are walked recursively:

```typescript
// Input
{ "config": { "api_key": "sk-abc", "name": "alice" }, "items": [{ "token": "tok" }] }

// After redaction
{ "config": { "api_key": "[REDACTED]", "name": "alice" }, "items": [{ "token": "[REDACTED]" }] }
```

### 2. String Message Redaction (`redactString`)

Scans the message string for env-var-style patterns of the form `FIELD=value` (where `FIELD` is an uppercased sensitive field name) and replaces the value portion with `[REDACTED]`. Replacement stops at the next space or end of string.

```typescript
// Input
"TOKEN=abc123 user=alice API_KEY=sk-xyz"

// After redaction
"TOKEN=[REDACTED] user=alice API_KEY=[REDACTED]"
```

### Redactor Implementation

```typescript
export class Redactor {
  private readonly fields: ReadonlySet<string>;

  constructor(fields: ReadonlySet<string> = SENSITIVE_FIELDS) {
    this.fields = fields;
  }

  redactParams(raw: string): string {
    // Parse JSON, walk tree, replace sensitive values, re-serialize
  }

  redactString(s: string): string {
    // Scan for FIELD=value patterns, replace value with [REDACTED]
  }
}

const SENSITIVE_FIELDS: ReadonlySet<string> = new Set([
  'api_key', 'master_key', 'oauth_token', 'token', 'authorization', 'secrets',
]);

export function newRedactor(): Redactor {
  return new Redactor();
}
```

## Auto-Archive Strategy

Log archival is handled by the `Archiver` class in `backend/src/logging/archive.ts`. It exports oldest log entries to `.json.gz` files and rotates old archives.

### Configuration

Archive settings live in `openhive.yaml` under `system.log_archive`:

```yaml
system:
  log_level: info
  log_archive:
    enabled: true
    max_entries: 100000     # Trigger threshold (entry count)
    keep_copies: 5          # Max archive files to retain
    archive_dir: data/archives
```

The configuration maps to the `ArchiveConfig` type:

```typescript
export interface ArchiveConfig {
  enabled: boolean;
  max_entries: number;
  keep_copies: number;
  archive_dir: string;
}
```

Default values (from `backend/src/config/defaults.ts`):

| Field | Default |
|-------|---------|
| `enabled` | `true` |
| `max_entries` | `100000` |
| `keep_copies` | `5` |
| `archive_dir` | `data/archives` |

### Archive Flow

The archive process runs on a 5-minute timer and exports oldest entries to compressed files:

```mermaid
graph TB
    A["Archiver.start()"] --> B["setInterval\n(5 minutes)"]
    B --> C["archiveOnce()"]
    C --> D{"Archiving\ndisabled?"}
    D -- "Yes" --> E["Return"]
    D -- "No" --> F["store.count()"]
    F --> G{"count >\nmax_entries?"}
    G -- "No" --> H["Return\n(nothing to archive)"]
    G -- "Yes" --> I["Get oldest 1000\nentries"]
    I --> J["Write .json.gz\n(NDJSON, gzip)"]
    J --> K["Delete archived\nrows from DB"]
    K --> L["Rotate old archives\n(keep N copies)"]
    L --> M["Done"]
```

Step by step:

1. If `enabled` is `false`, return immediately.
2. Call `store.count()` to get the total number of log entries in the DB.
3. If `count <= max_entries`, return (nothing to archive).
4. Fetch the oldest `ARCHIVE_BATCH_SIZE` (1000) entries via `store.getOldest(1000)`.
5. Ensure the archive directory exists (`mkdirSync` with `0o700`).
6. Write entries to a gzip-compressed NDJSON file named `logs-YYYYMMDD-HHMMSS.json.gz` using UTC time. File permissions: `0o600`. Compression: `Z_BEST_SPEED` (level 1).
7. Delete archived entries from the DB using a cutoff timestamp (last entry's `created_at` + 1ms).
8. Rotate: list `logs-*.json.gz` files in the archive directory sorted alphabetically, remove oldest files until only `keep_copies` remain. If `keep_copies <= 0`, skip rotation.

### Archive File Format

Each archive file is gzip-compressed NDJSON (newline-delimited JSON). Each entry is a single JSON object followed by `\n`:

```json
{"id":1,"level":"info","component":"container","action":"container.start","message":"Started team container","params":{"team_name":"backend"},"created_at":"2026-03-01T12:00:00.000Z"}
{"id":2,"level":"debug","component":"ws","action":"ws.container_init","message":"Sent container_init","params":{"tid":"tid-backend-123","agent_count":3},"created_at":"2026-03-01T12:00:01.000Z"}
```

### Archiver Lifecycle

```typescript
import { newArchiver } from './logging/archive.js';

const archiver = newArchiver(logStore, config.system.log_archive);
archiver.start();       // Begins 5-minute periodic checks

// On shutdown:
await archiver.stop();  // Clears timer, waits for in-progress archive to complete
```

`stop()` is idempotent. It clears the interval timer and waits for any in-progress `archiveOnce()` call to complete before resolving.

## LogStore Interface

The `LogStore` interface (in `backend/src/domain/interfaces.ts`) defines the persistence contract used by both `DBLogger` and `Archiver`:

```typescript
export interface LogStore {
  create(entries: LogEntry[]): Promise<void>;       // Batch insert
  query(opts: LogQueryOpts): Promise<LogEntry[]>;   // Filtered query
  deleteBefore(before: Date): Promise<number>;      // Delete + return count
  count(): Promise<number>;                         // Total entry count
  getOldest(limit: number): Promise<LogEntry[]>;    // For archive export
}
```

Query options for the web portal log viewer:

```typescript
export interface LogQueryOpts {
  level?: LogLevel;
  component?: string;
  team_name?: string;
  agent_name?: string;
  task_id?: string;
  since?: Date | null;
  until?: Date | null;
  limit?: number;
  offset?: number;
}
```

## Dual Output Summary

Every log entry is written to two destinations:

| Destination | Technology | Purpose |
|------------|------------|---------|
| **Database** | Drizzle ORM + better-sqlite3 (WAL mode) | Web portal querying, structured search, archive |
| **Stdout** | pino (JSON) | `docker logs` visibility, terminal debugging |

Both outputs receive redacted entries -- sensitive fields are never stored in plaintext.
