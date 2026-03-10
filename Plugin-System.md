# Plugin System

Plugins extend OpenHive at runtime -- no code changes, no container restarts.

---

## Overview

Plugins are JavaScript modules loaded dynamically into infrastructure services. They extend capabilities that declarative configs cannot express: arbitrary code execution against external backends, custom data transformations, and protocol-specific logic. The main assistant creates plugins conversationally; end users do not fork the codebase.

Core properties:

- **JS modules, not declarative configs.** Plugins are imperative code (ES modules) paired with YAML configuration. They run in-process.
- **Shape-validated at load time.** Each plugin type defines a required interface. The `PluginManager` validates that the loaded module implements the correct methods before activation.
- **Hot-reloaded on file change.** A filesystem watcher detects plugin file changes and reloads within 500ms, without container restart.
- **Workspace-scoped.** Plugins live in the team's workspace directory and are isolated by workspace boundaries (INV-08).

For the log sink implementation details (the only plugin type currently implemented), see [[Control-Plane]]. For how plugins fit in the broader extension taxonomy alongside skills and integrations, see the Relationship to Other Extension Points section below. For the architecture decisions behind the plugin system, see [[Architecture-Decisions]] (D22--D25, D28).

---

## Plugin Types

| Type | Interface | Directory | Status |
|---|---|---|---|
| Log Sink | `LogSink` | `workspace/plugins/sinks/` | Implemented |
| Channel Adapter | `ChannelAdapter` | `workspace/plugins/channels/` | Future |
| Trigger Source | `TriggerSource` | `workspace/plugins/triggers/` | Future |
| Metrics Emitter | `MetricsEmitter` | `workspace/plugins/metrics/` | Future |

Each type follows the same pattern: a JS module exporting a factory function, a YAML config file providing credentials and settings, and a type-specific interface contract that the factory's return value must satisfy.

---

## Plugin Directory Structure

```
workspace/
└── plugins/
    ├── sinks/                    # Log sink plugins (implemented)
    │   ├── loggly.js
    │   ├── loggly.yaml
    │   ├── elasticsearch.js
    │   └── elasticsearch.yaml
    ├── channels/                 # Future: channel adapter plugins
    ├── triggers/                 # Future: trigger source plugins
    └── metrics/                  # Future: metrics emitter plugins
```

Each plugin consists of two files with matching base names: a `.js` module implementing the interface and a `.yaml` file providing configuration and credentials. Both files must share the same base name (e.g., `loggly.js` + `loggly.yaml`).

---

## The LogSink Interface (Current Implementation)

The `LogSink` interface is the only plugin type implemented today. It receives batches of log entries and writes them to an external backend.

```typescript
interface LogSink {
  write(entries: LogEntry[]): Promise<void>;
  close(): Promise<void>;
}

// Optional interfaces for advanced sinks
interface LogQuery {
  query(filter: LogFilter): Promise<LogEntry[]>;
}

interface LogFormatter {
  format(entry: LogEntry): string;
}
```

- `write()` receives a batch of redacted log entries (typically up to 50 per flush). It must not throw for transient failures -- instead, it should handle retries internally or silently drop.
- `close()` is called when the plugin is unloaded (file deleted, disabled, or container shutdown). Use it to flush buffers and release connections.
- `LogQuery` and `LogFormatter` are optional. Sinks that implement `query()` can be used for log search. Sinks that implement `format()` override the default JSON serialization.

---

## Plugin Factory Contract

Each `.js` file exports a default factory function. The factory receives the parsed YAML config (with credentials already resolved) and returns an object implementing the required interface.

```javascript
// workspace/plugins/sinks/loggly.js
export default function createSink(config) {
  const token = config.token;
  const tag = config.tag || "openhive";
  const endpoint = `https://logs-01.loggly.com/bulk/${token}/tag/${tag}/`;
  return {
    async write(entries) {
      const body = entries.map(e => JSON.stringify({
        level: e.level, message: e.message, component: e.component,
        agent: e.agent_aid, task: e.task_id, timestamp: e.timestamp_ms,
      })).join("\n");
      await fetch(endpoint, { method: "POST", body,
        headers: { "Content-Type": "application/x-ndjson" } });
    },
    async close() {},
  };
}
```

The factory function:

1. Receives the `config` block from the parsed YAML (credentials already resolved from vault if using `_env` references).
2. Returns an object satisfying the required interface (`LogSink` for sinks, `ChannelAdapter` for channels, etc.).
3. May perform async initialization (the factory can be `async`).
4. Must not throw for recoverable errors -- the `PluginManager` catches factory errors but skips the plugin entirely if the factory throws.

---

## Plugin YAML Configuration

Each plugin has a YAML config file specifying its name, enabled status, and type-specific settings.

```yaml
# workspace/plugins/sinks/loggly.yaml
name: loggly
enabled: true
min_level: warn
config:
  token: "actual-token"          # Direct credential (option A)
  token_env: LOGGLY_TOKEN        # Vault reference (option B)
  tag: openhive-prod
  batch_size: 100
```

### Schema Fields

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Unique plugin name. Must match the file base name. |
| `enabled` | Yes | Set to `false` to disable without deleting files. |
| `min_level` | No | Minimum log level this sink receives (sinks only). Default: inherits system `log_level`. |
| `config` | Yes | Sink-specific configuration passed to the factory function. |

### Credential Resolution

Plugin configs support two credential patterns:

| Pattern | Example | Resolution |
|---|---|---|
| **Direct value** | `token: "abc123"` | Used as-is. Convenient for development. |
| **Vault reference** (`_env` suffix) | `token_env: LOGGLY_TOKEN` | Resolved from `KeyManager` at plugin load time. Preferred for production. |

Resolution rules:

- If both `token` and `token_env` exist, the direct value (`token`) takes precedence.
- The `_env` suffix is stripped and the resolved value is injected under the base key name before passing to the factory.
- Resolution happens once at plugin load time. Credential changes require a plugin reload (touch the file or restart).
- The `_env` suffix convention is consistent with integration config credential resolution (see [[Self-Developing-Integrations]]).

For the full YAML schema specification, see [[Configuration-Schemas]].

---

## Hot-Reload Lifecycle

Plugins follow a seven-state lifecycle managed by the `PluginManager`. File changes trigger state transitions automatically.

```mermaid
stateDiagram-v2
    [*] --> Discovered : file appears
    Discovered --> Loading : scan triggered
    Loading --> Validating : module imported
    Validating --> Active : shape check passes
    Validating --> Failed : shape check fails
    Active --> Reloading : file modified
    Reloading --> Validating : re-imported
    Active --> Closing : file deleted / disabled
    Closing --> [*] : close() complete
    Failed --> Discovered : file modified (retry)
```

### State Descriptions

| State | Description |
|---|---|
| **Discovered** | A `.js` file appears in the `plugins/<type>/` directory. The `PluginManager` has detected it but not yet loaded it. |
| **Loading** | The module is being imported via dynamic `import()` with a cache-busting query string (`?t=<timestamp>`) to bypass Node.js module cache. The YAML config is parsed and credentials are resolved. |
| **Validating** | The factory function has been called. The returned object is checked for required methods (shape check). For `LogSink`: `write` and `close` must be functions. |
| **Active** | Shape check passed. The plugin is registered with the infrastructure service (e.g., added to the Logger's sink list) and is receiving work. |
| **Reloading** | The `.js` or `.yaml` file was modified. The current instance is kept active until the new version loads successfully. Re-import uses a new cache-bust timestamp. |
| **Closing** | The file was deleted, or `enabled` was set to `false` in the YAML. `close()` is called on the active instance, and the plugin is unregistered from the infrastructure service. |
| **Failed** | The factory threw an error, or the returned object failed shape validation. The error is logged to built-in sinks (SQLite + stdout). The plugin is skipped. On next file modification, it re-enters `Discovered` for retry. |

---

## PluginManager Implementation

The `PluginManager` is the core runtime component that discovers, loads, validates, and manages plugin lifecycle.

```typescript
class PluginManager {
  private activeSinks = new Map<string, LogSink>();
  private debounceTimer: ReturnType<typeof setTimeout> | null = null;

  async start(): Promise<void> {
    await this.scanAndLoad();
    this.watch();
  }

  private watch(): void {
    watch(this.pluginDir, { recursive: false }, (_event, filename) => {
      if (this.debounceTimer) clearTimeout(this.debounceTimer);
      this.debounceTimer = setTimeout(() => this.scanAndLoad(), 500);
    });
  }

  private async loadPlugin(jsFile: string): Promise<void> {
    const mod = await import(`${jsPath}?t=${Date.now()}`);
    const sink = await mod.default(resolvedConfig);
    if (typeof sink.write !== "function" || typeof sink.close !== "function") {
      throw new Error("Plugin does not implement LogSink");
    }
    this.activeSinks.set(name, sink);
    this.logger.addSink(name, sink);
  }
}
```

Key implementation details:

- **Debounce.** File system events are debounced at 500ms (CON-04) to prevent rapid successive reloads when an editor writes multiple temp files during save.
- **Cache-busting.** `import()` with `?t=<timestamp>` forces Node.js to treat the module as a new import, bypassing the module cache. Node.js resolves the base file path and ignores the query string for file loading.
- **Graceful replacement.** During reload, the old sink continues receiving entries until the new version is validated and registered. If the new version fails, the old one remains active.
- **Scan-based reconciliation.** `scanAndLoad()` compares the current filesystem state against `activeSinks`. New files are loaded, missing files trigger `close()`, and modified files trigger reload.

---

## Security Model

Plugins execute arbitrary JavaScript in-process. The security model relies on authorship control and workspace isolation rather than sandboxing.

| Risk | Mitigation |
|---|---|
| Malicious plugin code | Only the main assistant writes plugins. End users and member agents do not create or modify plugins. |
| Cross-team access | Workspace isolation (INV-08). Each team's plugins live in its own workspace directory. A plugin cannot access another team's data. |
| Plugin crash cascade | `Promise.allSettled()` fan-out. One failing sink's `write()` rejection does not block or crash other sinks. The Logger never crashes the process. |
| Credential exposure | Direct credentials in YAML are visible to workspace readers. Use vault references (`_env`) for production deployments. |
| Resource exhaustion | No CPU or memory limits on plugins currently. Future hardening may add execution timeouts or isolate plugins in worker threads. |
| Module injection | Plugins are loaded from a fixed directory path within the workspace. The `PluginManager` only scans `workspace/plugins/<type>/`, not arbitrary paths. |

---

## Error Handling

The plugin system is designed to fail gracefully. A single plugin failure never disrupts the rest of the system.

| Scenario | Behavior |
|---|---|
| Factory function throws | Error logged to built-in sinks (SQLite + stdout). Plugin skipped. Other plugins unaffected. |
| Shape validation fails | Error logged with details (which methods are missing). Plugin skipped. |
| `write()` rejects | Failure logged. Dropped entry count incremented for that sink. Other sinks receive the same batch normally. |
| `close()` rejects | Error logged. Plugin removed from registry regardless. |
| Missing YAML config | Plugin skipped with a warning. The `.js` file alone is not loaded. |
| Invalid YAML syntax | Plugin skipped with a parse error. |
| Missing `.js` file | YAML-only files are ignored. No error unless a previously active plugin's `.js` is deleted (triggers `Closing`). |

All error logging flows through the built-in sinks (SQLite and stdout/pino), which are always active and cannot be disabled. This guarantees that plugin failures are always observable even if every plugin sink is broken.

---

## Future Plugin Types

The plugin architecture is designed to generalize beyond log sinks. Each future type follows the same pattern: factory function, YAML config, shape validation, hot-reload.

### Channel Adapter

Channel adapters bridge external messaging platforms (beyond the built-in ones) into the internal message routing system. They would allow the main assistant to add support for new platforms (e.g., Telegram, Matrix, IRC) without modifying infrastructure code.

```typescript
interface ChannelAdapter {
  connect(): Promise<void>;
  disconnect(): Promise<void>;
  sendMessage(msg: OutboundMessage): Promise<void>;
  onMessage(handler: (msg: InboundMessage) => void): void;
}
```

- `connect()` establishes the connection to the external platform (WebSocket, long-poll, etc.).
- `disconnect()` tears down the connection cleanly.
- `sendMessage()` sends an outbound message from an agent to the external channel.
- `onMessage()` registers a handler that fires when the platform delivers an inbound message.

A channel adapter plugin would register with the `MessageRouter` and participate in the two-tier routing system described in [[Architecture]]. Unlike built-in channel adapters (which run in root), plugin channel adapters would also run in root -- they require access to the message hub. See [[Control-Plane]] for the built-in `ChannelAdapter` interface that plugin adapters would match.

### Trigger Source

Trigger sources provide event-driven activation for agents. They listen for external events (cron schedules, webhook callbacks, queue messages) and emit trigger events into the orchestrator.

```typescript
interface TriggerSource {
  start(handler: (event: TriggerEvent) => void): Promise<void>;
  stop(): Promise<void>;
}
```

- `start()` begins listening for events and calls `handler` each time one arrives.
- `stop()` stops listening and releases any resources (timers, connections, subscriptions).

A trigger source plugin would call the provided `handler` when an event occurs. The handler routes the event through the standard task dispatch flow. Example use cases: listening to a Redis pub/sub channel, polling an S3 bucket for new files, or watching a blockchain for contract events.

### Metrics Emitter

Metrics emitters export runtime metrics (task counts, latencies, agent utilization) to external monitoring systems (Prometheus, Datadog, CloudWatch).

```typescript
interface MetricsEmitter {
  emit(metric: Metric): Promise<void>;
  close(): Promise<void>;
}
```

- `emit()` sends a single metric data point to the external system. Called by the infrastructure on state transitions, timer ticks, and batch flushes.
- `close()` flushes any buffered metrics and releases the connection.

The metrics emitter interface mirrors `LogSink` structurally. A future `MetricsCollector` service would fan out to all registered emitter plugins using `Promise.allSettled()`, analogous to how the Logger fans out to all registered log sinks. One failing emitter would not block others.

### Generalization Pattern

All future plugin types follow the same lifecycle and management pattern as log sinks:

1. Plugin files placed in `workspace/plugins/<type>/`.
2. `PluginManager` watches the directory with 500ms debounce.
3. Factory function called with resolved YAML config.
4. Returned object shape-validated against the type's interface.
5. Valid plugins registered with the corresponding infrastructure service.
6. File changes trigger reload; deletions trigger `close()`.

---

## Creating a Plugin (Step by Step)

The main assistant creates plugins conversationally. The typical flow:

1. **Write the JS module.** Create a `.js` file in `workspace/plugins/<type>/` that exports a default factory function implementing the required interface.

2. **Write the YAML config.** Create a matching `.yaml` file with `name`, `enabled: true`, and a `config` block containing credentials and settings.

3. **Place both files.** Both files go in the same `workspace/plugins/<type>/` directory with matching base names.

4. **Hot-reload activates.** The `PluginManager` detects the new files within 500ms, loads the module, validates the shape, and registers the plugin.

5. **Monitor for errors.** Check built-in logs (SQLite or stdout) for plugin load errors. Common issues: missing required methods, YAML parse errors, credential resolution failures.

6. **Iterate if needed.** Fix the `.js` or `.yaml` file and save. The `PluginManager` auto-reloads on file change. No restart required.

Example conversation:

> **User:** "Send warn-level and above logs to our Loggly account."
>
> **Main Assistant:** Creates `workspace/plugins/sinks/loggly.js` and `workspace/plugins/sinks/loggly.yaml`, sets `min_level: warn`, resolves the Loggly token from the credential vault.
>
> The plugin activates within 500ms. Future log entries at `warn`, `error`, and `audit` levels are forwarded to Loggly in addition to the built-in sinks.

---

## Relationship to Other Extension Points

OpenHive has five extension surfaces (see [[Extensibility]]). Three of them differ in their code execution model:

| Extension | Code Execution | Authored By | Runtime | Purpose |
|---|---|---|---|---|
| **Skills** | No | LLM (any agent with `self_evolve`) | LLM-interpreted markdown | Behavioral policies, playbooks, decision frameworks |
| **Integrations** | No (declarative HTTP only) | LLM (main assistant) | Infrastructure executes constrained schema | External service connectivity (API calls) |
| **Plugins** | Yes (arbitrary JS) | Main assistant only | Dynamic `import()`, in-process | Infrastructure extension (log sinks, adapters, triggers) |

Key distinctions:

- **Skills** are declarative markdown. The LLM reads them and applies judgment. No code runs. See [[Skill-Standards]].
- **Integrations** are declarative YAML. Infrastructure executes constrained HTTP calls (method, URL, headers, body). No arbitrary logic. See [[Self-Developing-Integrations]].
- **Plugins** are imperative JavaScript. They run arbitrary code in-process. This is the only extension point that permits code execution, which is why authorship is restricted to the main assistant.

Plugins fill the gap where declarative configs are insufficient. When a capability requires arbitrary logic, custom protocols, or stateful connections that cannot be expressed as an HTTP request/response pattern, it becomes a plugin.

---

## Cross-References

| Topic | Page |
|---|---|
| Log sink implementation, batch writer, and log entry flow | [[Control-Plane]] |
| Plugin YAML schema and credential resolution rules | [[Configuration-Schemas]] |
| Self-developing integrations (declarative extension point) | [[Self-Developing-Integrations]] |
| Skill format and authoring conventions (declarative extension point) | [[Skill-Standards]] |
| Architecture decisions D22--D25 (log sinks, SDK hooks, hot-reload, credentials) | [[Architecture-Decisions]] |
| Workspace isolation invariant (INV-08) | [[Design-Rules]] |
| Self-evolution and plugin creation by the main assistant | [[Self-Evolution]] |
