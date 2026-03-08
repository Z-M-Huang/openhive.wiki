# OpenHive - Core Interfaces

All external dependencies are accessed through TypeScript interfaces defined in a single file (`src/domain/interfaces.ts`) in the unified codebase. This enables 100% test coverage via manual test doubles -- no mocking library required. Every concrete implementation satisfies one or more of these contracts.

Methods that perform I/O return `Promise<T>` and throw on error. Synchronous methods are documented as such.

**ID Convention:** Methods accepting `teamID` expect a TID (`tid-xxx-xxx`) on the wire protocol. Methods accepting `slug` expect the filesystem directory name (`backend-team`). Methods accepting `workspacePath` expect the full path to the team's workspace directory (e.g., `.run/workspace/teams/backend-team/`). Team configs (`team.yaml`) live in workspace directories, not in `data/`. The WebSocket protocol uses TIDs. The root orchestrator resolves slug to TID at config load time.

**Type safety:** `Record<string, unknown>` is never used. All dynamic maps use `Record<string, JsonValue>` with type guard validation at the boundary.

---

## Config Management

### ConfigLoader

Handles config file I/O and live-reload watching. Master config (`openhive.yaml`) and provider presets (`providers.yaml`) live in `data/`. Team configs (`team.yaml`) live in each team's workspace directory (e.g., `.run/workspace/teams/backend-team/team.yaml`). Watch methods register callbacks and return a Promise that resolves once the watcher is established.

```typescript
// src/domain/interfaces.ts

interface ConfigLoader {
  loadMaster(): Promise<MasterConfig>;
  saveMaster(cfg: MasterConfig): Promise<void>;
  getMaster(): MasterConfig;
  loadProviders(): Promise<Record<string, Provider>>;
  saveProviders(providers: Record<string, Provider>): Promise<void>;
  loadTeam(workspacePath: string): Promise<Team>;
  saveTeam(workspacePath: string, team: Team): Promise<void>;
  watchMaster(callback: (cfg: MasterConfig) => void): Promise<void>;
  watchProviders(callback: (providers: Record<string, Provider>) => void): Promise<void>;
  watchTeam(workspacePath: string, callback: (team: Team) => void): Promise<void>;
  stopWatching(): void;
}
```

### OrgChart

Provides hierarchy query operations on the agent/team structure. All methods are synchronous (in-memory index queries after initial build). `rebuildFromConfig` throws on structural inconsistency.

```typescript
// src/domain/interfaces.ts

interface OrgChart {
  getOrgChart(): Record<string, Team>;
  getAgentByAID(aid: string): Agent;
  getTeamBySlug(slug: string): Team;
  getTeamForAgent(aid: string): Team;
  getLeadTeams(aid: string): string[];
  getSubordinates(aid: string): Agent[];
  getSupervisor(aid: string): Agent | null;
  rebuildFromConfig(master: MasterConfig, teams: Record<string, Team>): void;
}
```

---

## Container Management

### ContainerRuntime

Low-level Docker container operations. `stopContainer` timeout is in milliseconds. Backed by `dockerode`.

```typescript
// src/domain/interfaces.ts

interface ContainerRuntime {
  createContainer(config: ContainerConfig): Promise<string>;
  startContainer(containerID: string): Promise<void>;
  stopContainer(containerID: string, timeoutMs: number): Promise<void>;
  removeContainer(containerID: string): Promise<void>;
  inspectContainer(containerID: string): Promise<ContainerInfo>;
  listContainers(): Promise<ContainerInfo[]>;
}
```

### ContainerManager

Higher-level container lifecycle management. `getStatus` and `getContainerID` are synchronous (in-memory lookups). Only the root container has Docker socket access and spawns all containers. Non-root containers request child team creation via SDK tool -> WebSocket -> root orchestrator. Root sends `container_init` to children after spawning. The team's workspace directory is mounted at `/app/workspace` inside the container (fixed path).

```typescript
// src/domain/interfaces.ts

interface ContainerManager {
  ensureRunning(teamSlug: string): Promise<void>;
  provisionTeam(teamSlug: string, secrets: Record<string, string>): Promise<void>;
  removeTeam(teamSlug: string): Promise<void>;
  restartTeam(teamSlug: string): Promise<void>;
  stopTeam(teamSlug: string): Promise<void>;
  cleanup(): Promise<void>;
  getStatus(teamSlug: string): ContainerState;
  getContainerID(teamSlug: string): string;
}
```

---

## WebSocket

### WSConnection

Represents a single WebSocket connection to a team container.

```typescript
// src/domain/interfaces.ts

interface WSConnection {
  send(msg: Buffer | string): Promise<void>;
  close(): Promise<void>;
  teamID(): string;
}
```

### WSHub

Manages all WebSocket connections from the root container to non-root containers (hub-and-spoke). Routes messages between containers based on org chart hierarchy. Logs escalation hops to SQLite and stdout. `getUpgradeHandler` returns a `FastifyUpgradeHandler` -- a function registered as a Fastify WebSocket route handler via `@fastify/websocket`. Routes are registered at startup rather than per-request.

```typescript
// src/domain/interfaces.ts

type FastifyUpgradeHandler = (socket: unknown, request: unknown) => void | Promise<void>;

interface WSHub {
  registerConnection(teamID: string, conn: WSConnection): void;
  unregisterConnection(teamID: string): void;
  sendToTeam(teamID: string, msg: Buffer | string): Promise<void>;
  broadcastAll(msg: Buffer | string): Promise<void>;
  generateToken(teamID: string): string;
  getUpgradeHandler(): FastifyUpgradeHandler;
  getConnectedTeams(): string[];
  setOnMessage(handler: (teamID: string, msg: Buffer) => void): void;
  setOnConnect(handler: (teamID: string) => void): void;
  close(): Promise<void>;
}
```

> Protocol version validation occurs during the WebSocket handshake. The `WSHub` validates `protocol_version` from the `ready` message against its own version. Major version mismatches cause connection rejection.

---

## Messaging / Channels

### ChannelAdapter

Interface for any messaging platform (Discord, WhatsApp, etc.). `onMessage` and `onMetadata` register callbacks synchronously. `connect`, `disconnect`, and `sendMessage` are async I/O operations.

```typescript
// src/domain/interfaces.ts

interface ChannelAdapter {
  connect(): Promise<void>;
  disconnect(): Promise<void>;
  sendMessage(jid: string, content: string): Promise<void>;
  getJIDPrefix(): string;
  isConnected(): boolean;
  onMessage(callback: (jid: string, content: string) => void): void;
  onMetadata(callback: (jid: string, metadata: Record<string, string>) => void): void;
}
```

### MessageRouter

Connects messaging channels to the orchestrator. `getChannels` returns a map of prefix to `isConnected` boolean.

```typescript
// src/domain/interfaces.ts

interface MessageRouter {
  registerChannel(adapter: ChannelAdapter): Promise<void>;
  unregisterChannel(prefix: string): Promise<void>;
  routeInbound(jid: string, content: string): Promise<void>;
  routeOutbound(jid: string, content: string): Promise<void>;
  getChannels(): Record<string, boolean>;
}
```

---

## Persistence (Stores)

All store interfaces use Drizzle ORM with SQLite (WAL mode). Methods throw on database error.

### TaskStore

```typescript
// src/domain/interfaces.ts

interface TaskStore {
  create(task: Task): Promise<void>;
  get(id: string): Promise<Task>;
  update(task: Task): Promise<void>;
  delete(id: string): Promise<void>;
  listByTeam(teamSlug: string): Promise<Task[]>;
  listByStatus(status: TaskStatus): Promise<Task[]>;
  getSubtree(rootID: string): Promise<Task[]>;

  /** Get the list of task IDs that block the given task */
  getBlockedBy(taskId: string): Promise<string[]>;

  /** Remove a completed dependency from a task's blocked_by list. Returns true if the task is now fully unblocked. */
  unblockTask(taskId: string, completedDependencyId: string): Promise<boolean>;

  /** Increment retry count for a failed task and reset status to pending if retries remain. Returns true if retried. */
  retryTask(taskId: string): Promise<boolean>;

  /** Validate that adding dependencies would not create a cycle in the task DAG. Throws CycleDetectedError if a cycle would result. Uses depth-first traversal from each dependency back through blocked_by chains. */
  validateDependencies(taskId: string, blockedByIds: string[]): Promise<void>;
}
```

### MessageStore

`deleteBefore` returns the count of deleted rows.

```typescript
// src/domain/interfaces.ts

interface MessageStore {
  create(msg: Message): Promise<void>;
  getByChat(chatJID: string, since: Date, limit: number): Promise<Message[]>;
  getLatest(chatJID: string, n: number): Promise<Message[]>;
  deleteByChat(chatJID: string): Promise<void>;
  deleteBefore(before: Date): Promise<number>;
}
```

### LogStore

`deleteBefore` returns the count of deleted rows. `create` accepts an array (batch insert).

```typescript
// src/domain/interfaces.ts

interface LogStore {
  create(entries: LogEntry[]): Promise<void>;
  query(opts: LogQueryOpts): Promise<LogEntry[]>;
  deleteBefore(before: Date): Promise<number>;
  count(): Promise<number>;
  getOldest(limit: number): Promise<LogEntry[]>;
}
```

### SessionStore

`get` throws `NotFoundError` when the session does not exist.

```typescript
// src/domain/interfaces.ts

interface SessionStore {
  get(chatJID: string): Promise<ChatSession>;
  upsert(session: ChatSession): Promise<void>;
  delete(chatJID: string): Promise<void>;
  listAll(): Promise<ChatSession[]>;
}
```

### Transactor

Database transaction support. The concrete implementation supplies the real Drizzle transaction object as `TxHandle`. Callers cast `TxHandle` to the actual Drizzle transaction type inside the callback. If the callback throws, the transaction is rolled back and the error propagates.

```typescript
// src/domain/interfaces.ts

type TxHandle = unknown;
type TransactionCallback<T = void> = (tx: TxHandle) => Promise<T>;

interface Transactor {
  withTransaction<T = void>(fn: TransactionCallback<T>): Promise<T>;
}
```

---

## Orchestration

### HeartbeatMonitor

Tracks container health via heartbeat messages (30-second intervals, 90-second unhealthy threshold). `getStatus` throws `NotFoundError` if the teamID has never sent a heartbeat. `clearAll` is used during startup recovery.

```typescript
// src/domain/interfaces.ts

interface HeartbeatMonitor {
  processHeartbeat(teamID: string, agents: AgentHeartbeatStatus[]): void;
  getStatus(teamID: string): HeartbeatStatus;
  getAllStatuses(): Record<string, HeartbeatStatus>;
  setOnUnhealthy(callback: (teamID: string) => void): void;
  startMonitoring(): void;
  stopMonitoring(): void;
  clearAll(): void;
}
```

### SDKToolHandler

Handles SDK custom tool calls forwarded from containers via WebSocket. All tool args and results are validated as structured JSON at the WebSocket boundary. `handleToolCallWithContext` carries team/agent context for authorization.

```typescript
// src/domain/interfaces.ts

interface SDKToolHandler {
  handleToolCall(
    callID: string,
    toolName: string,
    args: Record<string, JsonValue>,
  ): Promise<JsonValue>;
  handleToolCallWithContext(
    teamID: string,
    callID: string,
    toolName: string,
    agentAID: string,
    args: Record<string, JsonValue>,
  ): Promise<JsonValue>;
}
```

### ToolRegistry

Registration side of the tool handler -- accepts named handler functions. Separated from `SDKToolHandler` so registration functions don't depend on the concrete `ToolHandler` class.

```typescript
// src/domain/interfaces.ts

interface ToolRegistry {
  register(name: string, fn: (args: Record<string, JsonValue>) => Promise<JsonValue>): void;
}
```

### EventBus

Publish/subscribe for system events. `subscribe` and `filteredSubscribe` return a subscription ID string that can be passed to `unsubscribe`. `publish` is synchronous (fire-and-forget dispatch). `close` shuts down all workers and drains pending events.

```typescript
// src/domain/interfaces.ts

interface EventBus {
  publish(event: Event): void;
  subscribe(eventType: EventType, handler: (event: Event) => void): string;
  filteredSubscribe(
    eventType: EventType,
    filter: (event: Event) => boolean,
    handler: (event: Event) => void,
  ): string;
  unsubscribe(id: string): void;
  close(): void;
}
```

### EscalationRouter

Routes escalation messages through the team hierarchy. The `Orchestrator` delegates escalation handling to this interface (composition, not inheritance). `routeEscalation` looks up the org chart to find the supervisor and routes the message up. `routeResponse` routes the resolution back down to the originating team/agent. `getEscalationChain` returns all messages in a chain for debugging and logging.

```typescript
// src/domain/interfaces.ts

interface EscalationRouter {
  /** Route an escalation message up the team hierarchy */
  routeEscalation(msg: EscalationMsg): Promise<void>;

  /** Route an escalation response down to the originating team */
  routeResponse(msg: EscalationResponseMsg): Promise<void>;

  /** Retrieve the full escalation chain by correlation ID for debugging/logging */
  getEscalationChain(correlationId: string): Promise<EscalationMsg[]>;
}
```

### TeamProvisioner

Handles team lifecycle operations. `createTeam` creates the workspace directory under the parent team (recursively nested) and writes `team.yaml`. `deleteTeam` removes the workspace directory (physical cascade -- child workspaces are removed too). Update values are `Record<string, JsonValue>` -- all must be JSON-serializable.

```typescript
// src/domain/interfaces.ts

interface TeamProvisioner {
  createTeam(slug: string, leaderAID: string): Promise<Team>;
  deleteTeam(slug: string): Promise<void>;
  getTeam(slug: string): Promise<Team>;
  listTeams(): Promise<Team[]>;
  updateTeam(slug: string, updates: Record<string, JsonValue>): Promise<Team>;
}
```

### TaskCoordinator

Handles task dispatch, result tracking, cancellation, and dependency resolution. `handleTaskResult` receives both `result` and `errMsg` strings -- exactly one should be non-empty depending on the outcome. `cancelTask` with `cascade: true` recursively cancels all subtasks. `handleTaskCompletion` checks blocked tasks and auto-dispatches any that become fully unblocked.

```typescript
// src/domain/interfaces.ts

interface TaskCoordinator {
  dispatchTask(task: Task): Promise<void>;
  handleTaskResult(taskID: string, result: string, errMsg: string): Promise<void>;

  /** Cancel a specific task and optionally cascade to subtasks. Stops the agent's SDK session without affecting the container. */
  cancelTask(taskID: string, cascade: boolean): Promise<void>;

  getTaskStatus(taskID: string): Promise<Task>;
  createSubtasks(parentID: string, prompts: string[], teamSlug: string): Promise<Task[]>;

  /** Called when a task completes. Checks all tasks that depend on it and auto-starts any that become fully unblocked. */
  handleTaskCompletion(taskID: string): Promise<void>;
}
```

### WorkspaceLock

Controls concurrent access to workspace directories. Multiple agents in the same container share a filesystem — without locking, concurrent writes to the same file could corrupt data. Uses `async-mutex` internally. Hot-reload file watchers use a 500ms debounce to avoid race conditions with agent writes.

```typescript
// src/domain/interfaces.ts

interface WorkspaceLock {
  /** Acquire an exclusive lock on a workspace subtree. Returns a release function. Throws TimeoutError if the lock cannot be acquired within timeoutMs. */
  acquire(workspacePath: string, agentAID: string, timeoutMs: number): Promise<() => void>;

  /** Check if a workspace subtree is currently locked. Synchronous (in-memory check). */
  isLocked(workspacePath: string): boolean;
}
```

### RateLimiter

Orchestrator-level behavioral rate limiting to prevent agent loops (see [Decision 69](Architecture-Decisions#decision-69-loop-prevention-via-orchestrator-level-rate-limiting)). Tracks per-agent action rates using in-memory sliding window counters. Also handles provider-level circuit breaking for API 429 responses.

```typescript
// src/domain/interfaces.ts

interface RateLimiter {
  /** Check if an action is allowed for the given agent. Returns true if within rate limits. Synchronous (in-memory check). */
  checkRate(agentAID: string, action: 'create_team' | 'dispatch_task' | 'escalate'): boolean;

  /** Record an action for rate tracking. Synchronous. */
  recordAction(agentAID: string, action: 'create_team' | 'dispatch_task' | 'escalate'): void;

  /** Handle provider 429 responses. Applies circuit breaker backoff for the given provider. */
  handleProviderRateLimit(providerName: string, retryAfterMs: number): void;

  /** Check if a provider is currently in backoff. Synchronous. */
  isProviderBackedOff(providerName: string): boolean;
}
```

### TriggerScheduler

See [[Trigger System]] for trigger types, configuration, and behavior.

Manages scheduled triggers (cron, webhooks, event listeners). `start` initializes all configured triggers and `stop` tears them down. `addTrigger` and `removeTrigger` support runtime modifications (e.g., when a team is created or deleted). `listActive` returns current trigger state including next fire time for cron triggers.

```typescript
// src/domain/interfaces.ts

/** Manages scheduled triggers (cron, webhooks, event listeners). */
interface TriggerScheduler {
  /** Start all configured triggers. Called on orchestrator startup. */
  start(triggers: Trigger[]): Promise<void>;
  /** Stop all running triggers. Called on orchestrator shutdown. */
  stop(): Promise<void>;
  /** Add a trigger at runtime (e.g., from team creation). */
  addTrigger(trigger: Trigger): Promise<void>;
  /** Remove a trigger at runtime (e.g., from team deletion). */
  removeTrigger(name: string): Promise<void>;
  /** List active triggers with their next fire time. */
  listActive(): TriggerStatus[];
}

interface TriggerStatus {
  name: string;
  type: Trigger['type'];
  target_team: string;
  next_fire?: Date;               // null for event-based triggers
  last_fired?: Date;
  fire_count: number;
}
```

### MemoryStore

See [[Agent Memory]] for the memory system architecture and lifecycle.

Persists and retrieves agent memory entries in SQLite. Agent memory is scoped per-agent (not per-team) because multiple agents share a team workspace. `softDeleteByAgent` and `softDeleteByTeam` set `deleted_at` rather than removing rows — `purgeDeleted` permanently removes soft-deleted entries after a retention period.

```typescript
// src/domain/interfaces.ts

/** Persists and retrieves agent memory entries in SQLite. */
interface MemoryStore {
  /** Save a memory entry for an agent. */
  save(entry: MemoryEntry): Promise<void>;
  /** Search memories by agent, team, or keyword. */
  search(query: MemoryQuery): Promise<MemoryEntry[]>;
  /** Get all memories for a specific agent. */
  getByAgent(agentAID: string): Promise<MemoryEntry[]>;
  /** Delete memories older than a given date. */
  deleteBefore(date: Date): Promise<number>;
  /** Soft-delete all memories for an agent (sets deleted_at). */
  softDeleteByAgent(agentAID: string): Promise<number>;
  /** Soft-delete all memories for a team (sets deleted_at). */
  softDeleteByTeam(teamSlug: string): Promise<number>;
  /** Purge soft-deleted entries older than retention period. */
  purgeDeleted(olderThanDays: number): Promise<number>;
}

interface MemoryEntry {
  id: number;
  agent_aid: string;
  team_slug: string;
  content: string;
  memory_type: 'curated' | 'daily';
  created_at: Date;
  deleted_at?: Date;
}

interface MemoryQuery {
  agent_aid?: string;
  team_slug?: string;
  keyword?: string;
  since?: Date;
  limit?: number;
}
```

### SkillRegistry

See [[Skills]] for the skill system, file format, and registries.

Loads skills from external registries or direct URLs. `install` downloads a skill and copies it into the team's workspace as a local file. `search` queries configured registries for available skills. Skills are Markdown files with YAML frontmatter — no executable code.

```typescript
// src/domain/interfaces.ts

/** Loads skills from external registries or direct URLs. */
interface SkillRegistry {
  /** Install a skill from a registry or direct URL into a team workspace. */
  install(params: { name?: string; registryUrl?: string; url?: string }, workspacePath: string): Promise<string>;
  /** Search available skills across configured registries. */
  search(query: string): Promise<SkillInfo[]>;
  /** List configured registry URLs. */
  listRegistries(): string[];
}

interface SkillInfo {
  name: string;
  description: string;
  registry_url: string;
  source_url: string;
}
```

### ProactiveLoop

See [[Proactive Behavior]] for the proactive check system and PROACTIVE.md format.

Manages per-agent proactive check intervals. Orchestrator-driven: reads PROACTIVE.md and dispatches tasks to agents on their configured interval. `triggerNow` allows manual triggering for debugging. `wasSkipped` checks if the last scheduled check was skipped because the agent was busy.

```typescript
// src/domain/interfaces.ts

/** Manages per-agent proactive check intervals. Orchestrator-driven: reads PROACTIVE.md
 *  and dispatches tasks to agents on their configured interval. */
interface ProactiveLoop {
  /** Start proactive loops for all agents that have PROACTIVE.md files. */
  start(agents: Agent[]): Promise<void>;
  /** Stop all proactive loops. */
  stop(): Promise<void>;
  /** Trigger an immediate proactive check for a specific agent. */
  triggerNow(agentAID: string): Promise<void>;
  /** Check if an agent's proactive check was skipped (agent busy). */
  wasSkipped(agentAID: string): boolean;
}
```

### HealthManager

Container health monitoring. `getHealthStatus` throws `NotFoundError` if the teamSlug is unknown. `handleUnhealthy` is async (may trigger container restart). `getAllStatuses` is synchronous (in-memory snapshot).

```typescript
// src/domain/interfaces.ts

interface HealthManager {
  getHealthStatus(teamSlug: string): HeartbeatStatus;
  handleUnhealthy(teamID: string): Promise<void>;
  getAllStatuses(): Record<string, HeartbeatStatus>;
}
```

### Orchestrator

The composite orchestrator interface combining `TeamProvisioner`, `TaskCoordinator`, and `HealthManager`. The same interface runs in every container. The root implementation additionally manages DB, channels, and web portal. Non-root implementations forward events and logs to root via WebSocket. `start` begins the orchestrator's background loops. `stop` gracefully shuts down all background loops.

```typescript
// src/domain/interfaces.ts

interface Orchestrator extends TeamProvisioner, TaskCoordinator, HealthManager {
  start(): Promise<void>;
  stop(): Promise<void>;
}
```

---

## Security / Crypto

### KeyManager

Handles API key encryption and decryption (AES-256-GCM). `encrypt` and `decrypt` throw `EncryptionLockedError` when the key manager is locked. `unlock` throws if the master key is incorrect. `isLocked` and `lock` are synchronous.

```typescript
// src/domain/interfaces.ts

interface KeyManager {
  encrypt(plaintext: string): Promise<string>;
  decrypt(ciphertext: string): Promise<string>;
  isLocked(): boolean;
  unlock(masterKey: string): Promise<void>;
  lock(): void;
}
```

---

## Test Pattern

All interfaces use manual test doubles (no mocking library). Tests construct stub implementations that satisfy the interface contract:

```typescript
// Example test double pattern
import type { TaskStore } from '../domain/interfaces.js';

class StubTaskStore implements TaskStore {
  private tasks = new Map<string, Task>();

  async create(task: Task): Promise<void> {
    this.tasks.set(task.id, task);
  }

  async get(id: string): Promise<Task> {
    const task = this.tasks.get(id);
    if (!task) throw new NotFoundError('task', id);
    return task;
  }

  // ... remaining methods
}
```

This approach validates real logic rather than mocked behavior, and the TypeScript compiler enforces that every stub satisfies the full interface contract.
