# Testing Standards

## Principles

1. **Interface-first development** -- every external dependency and cross-package boundary sits behind an interface. Tests use manual mock objects implementing the interface, not real implementations.
2. **Tiered coverage** -- 95% minimum for core domain code, 80% minimum for API/WS handlers and web portal. Measured per file, not as a project-wide average.
3. **Phase gate tests** -- each development phase ends with an integration test proving the phase works end-to-end with all prior phases.
4. **No testing debt** -- a phase is not complete until its tests pass. Do not move to the next phase with failing or missing tests.
5. **Test real logic, not mocks** -- tests must validate actual behavior. A test that only verifies a mock was called correctly is a tautological test and has no value.

---

## Coverage Requirements

Core domain code (orchestrator, executor, stores) contains the business logic and must meet 95%. API/WS handlers and web portal are structural routing/rendering code where 80% is sufficient.

| Layer | Tool | Minimum | Measured By |
|-------|------|---------|-------------|
| Core domain (`src/domain/`, `src/orchestrator/`, `src/executor/`, `src/store/`) | vitest + v8 | 95% per file | `npx vitest run --coverage` |
| API/WS handlers (`src/api/`, `src/ws/`) | vitest + v8 | 80% per file | `npx vitest run --coverage` |
| React web portal (`web/`) | vitest + React Testing Library | 80% per file | `npx vitest run --coverage` |
| Web portal E2E | Playwright | All critical user flows | Pass/fail |

### vitest.config.ts (backend)

```typescript
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "node",
    testTimeout: 15000,
    hookTimeout: 15000,
    coverage: {
      provider: "v8",
      reporter: ["text", "json", "html"],
      thresholds: {
        // Default: 80% for API/WS handlers
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80,
        perFile: true,
        // Core domain code: 95%
        "src/domain/**": {
          lines: 95,
          functions: 95,
          branches: 95,
          statements: 95,
        },
        "src/orchestrator/**": {
          lines: 95,
          functions: 95,
          branches: 95,
          statements: 95,
        },
        "src/executor/**": {
          lines: 95,
          functions: 95,
          branches: 95,
          statements: 95,
        },
        "src/store/**": {
          lines: 95,
          functions: 95,
          branches: 95,
          statements: 95,
        },
      },
      exclude: [
        "node_modules/**",
        "dist/**",
        "**/*.test.ts",
        "vitest.config.ts",
      ],
    },
  },
});
```

---

## Test File Naming and Location

Test files are **co-located** next to their source files with the suffix `.test.ts`:

```
src/
  api/
    handlers.ts
    handlers.test.ts
    middleware.ts
    middleware.test.ts
  store/
    task-store.ts
    task-store.test.ts
  orchestrator/
    tools-team.ts
    tools-team.test.ts
  logging/
    logger.ts
    logger.test.ts
    redaction.ts
    redaction.test.ts
```

---

## Interface-First Design

Every external dependency and every cross-package boundary must be behind an interface. All interfaces live in `src/domain/interfaces.ts`. Tests create manual mock objects that implement these interfaces using `vi.fn()`:

```typescript
// --- Interface (domain/interfaces.ts) ---
export interface ContainerRuntime {
  createContainer(config: ContainerConfig): Promise<string>;
  startContainer(containerID: string): Promise<void>;
  stopContainer(containerID: string, timeoutMs: number): Promise<void>;
  removeContainer(containerID: string): Promise<void>;
  inspectContainer(containerID: string): Promise<ContainerInfo>;
  listContainers(): Promise<ContainerInfo[]>;
}

// --- Mock in test file ---
function makeMockRuntime(): ContainerRuntime {
  return {
    createContainer: vi.fn().mockResolvedValue('container-id'),
    startContainer: vi.fn().mockResolvedValue(undefined),
    stopContainer: vi.fn().mockResolvedValue(undefined),
    removeContainer: vi.fn().mockResolvedValue(undefined),
    inspectContainer: vi.fn().mockResolvedValue({ id: 'cid', name: 'n', state: 'running' }),
    listContainers: vi.fn().mockResolvedValue([]),
  };
}
```

**Where interfaces live:** `src/domain/interfaces.ts` -- all interfaces for the backend in one file.

**Mock generation:** Manual factory functions using `vi.fn()`. No mock-generation libraries (no mockery, no automock). Every test file defines its own `makeMock*()` helpers.

---

## Test Patterns

### Manual mock objects implementing interfaces

Factory functions create mock objects with `vi.fn()` on every method. Some mocks carry mutable state to simulate real behavior:

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import type { ConfigLoader, OrgChart, EventBus, KeyManager } from '../domain/interfaces.js';
import type { MasterConfig, Team, Agent } from '../domain/types.js';
import { NotFoundError } from '../domain/errors.js';

function makeMockConfigLoader(
  masterCfg: MasterConfig,
  teams: Record<string, Team> = {},
): ConfigLoader {
  const teamStore = { ...teams };

  return {
    loadMaster: vi.fn().mockImplementation(() => Promise.resolve(masterCfg)),
    saveMaster: vi.fn().mockImplementation((cfg: MasterConfig) => {
      Object.assign(masterCfg, cfg);
      return Promise.resolve();
    }),
    getMaster: vi.fn().mockReturnValue(masterCfg),
    loadProviders: vi.fn().mockResolvedValue({}),
    saveProviders: vi.fn().mockResolvedValue(undefined),
    loadTeam: vi.fn().mockImplementation((slug: string) => {
      const t = teamStore[slug];
      if (t === undefined) {
        return Promise.reject(new NotFoundError('team', slug));
      }
      return Promise.resolve(t);
    }),
    saveTeam: vi.fn().mockImplementation((slug: string, team: Team) => {
      teamStore[slug] = team;
      return Promise.resolve();
    }),
    createTeamDir: vi.fn().mockResolvedValue(undefined),
    deleteTeamDir: vi.fn().mockResolvedValue(undefined),
    listTeams: vi.fn().mockImplementation(() => Promise.resolve(Object.keys(teamStore))),
    watchMaster: vi.fn().mockResolvedValue(undefined),
    watchProviders: vi.fn().mockResolvedValue(undefined),
    watchTeam: vi.fn().mockResolvedValue(undefined),
    stopWatching: vi.fn(),
  };
}

function makeMockEventBus(): EventBus {
  return {
    publish: vi.fn(),
    subscribe: vi.fn().mockReturnValue('sub-id'),
    filteredSubscribe: vi.fn().mockReturnValue('sub-id'),
    unsubscribe: vi.fn(),
    close: vi.fn(),
  };
}
```

### Fastify inject() for HTTP handler tests

Handler tests use `Fastify({ logger: false })` and `app.inject()` to test routes without a running HTTP server:

```typescript
import Fastify from 'fastify';
import { healthHandler, unlockHandler } from './handlers.js';
import type { KeyManager } from '../domain/interfaces.js';

function makeKM(opts?: { unlockErr?: Error | null }): KeyManager {
  return {
    unlock: vi.fn().mockResolvedValue(undefined),
    ...((opts?.unlockErr != null)
      ? { unlock: vi.fn().mockRejectedValue(opts.unlockErr) }
      : {}),
    lock: vi.fn().mockResolvedValue(undefined),
    rekey: vi.fn().mockResolvedValue(undefined),
    encrypt: vi.fn().mockResolvedValue(''),
    decrypt: vi.fn().mockResolvedValue(new Uint8Array()),
    isUnlocked: vi.fn().mockReturnValue(true),
  } as unknown as KeyManager;
}

describe('healthHandler', () => {
  it('returns ok status with uptime', async () => {
    const startTime = new Date(Date.now() - 5000);
    const app = Fastify({ logger: false });
    app.get('/health', healthHandler(startTime));
    await app.ready();

    const res = await app.inject({ method: 'GET', url: '/health' });
    expect(res.statusCode).toBe(200);
    const body = JSON.parse(res.body) as { data: { status: string } };
    expect(body.data.status).toBe('ok');
  });
});

describe('unlockHandler', () => {
  it('unlocks key manager with valid key', async () => {
    const km = makeKM();
    const app = Fastify({ logger: false });
    app.post('/unlock', unlockHandler(km));
    await app.ready();

    const res = await app.inject({
      method: 'POST',
      url: '/unlock',
      payload: { master_key: 'correct-key' },
    });
    expect(res.statusCode).toBe(200);
    expect(km.unlock).toHaveBeenCalledWith('correct-key');
  });
});
```

### Real SQLite for store tests (in-memory)

Store tests use `newInMemoryDB()` to create a clean, isolated in-memory SQLite database per test. The DB runs migrations on initialization, so tests exercise real SQL:

```typescript
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { newInMemoryDB } from './db.js';
import { newTaskStore } from './task-store.js';
import { NotFoundError } from '../domain/errors.js';
import type { DB } from './db.js';
import type { TaskStoreImpl } from './task-store.js';
import type { Task } from '../domain/types.js';

let db: DB;
let store: TaskStoreImpl;

beforeEach(() => {
  db = newInMemoryDB();
  store = newTaskStore(db);
});

afterEach(() => {
  db.close();
});

function makeTask(overrides: Partial<Task> & { id: string }): Task {
  return {
    id: overrides.id,
    team_slug: overrides.team_slug ?? 'test-team',
    status: overrides.status ?? 'pending',
    prompt: overrides.prompt ?? 'do the thing',
    created_at: overrides.created_at ?? new Date(1_000_000),
    updated_at: overrides.updated_at ?? new Date(1_000_000),
    completed_at: overrides.completed_at ?? null,
    parent_id: overrides.parent_id,
    agent_aid: overrides.agent_aid,
    jid: overrides.jid,
    result: overrides.result,
    error: overrides.error,
  };
}

describe('create and get', () => {
  it('creates a task and retrieves it by ID', async () => {
    const task = makeTask({ id: 'task-1' });
    await store.create(task);

    const retrieved = await store.get('task-1');
    expect(retrieved.id).toBe('task-1');
    expect(retrieved.team_slug).toBe('test-team');
    expect(retrieved.status).toBe('pending');
  });
});

describe('get -- not found', () => {
  it('throws NotFoundError when the task does not exist', async () => {
    await expect(store.get('does-not-exist')).rejects.toThrow(NotFoundError);
  });
});
```

### vi.fn() for function mocks

Use `vi.fn()` for all mock functions. Use `.mockResolvedValue()` for async methods, `.mockReturnValue()` for sync methods, and `.mockImplementation()` when the mock needs logic:

```typescript
import type { MockedObject } from 'vitest';
import type { LogStore } from '../domain/interfaces.js';

function makeMockLogStore(): MockedObject<LogStore> {
  return {
    create: vi.fn().mockResolvedValue(undefined),
    query: vi.fn().mockResolvedValue([]),
    deleteBefore: vi.fn().mockResolvedValue(0),
    count: vi.fn().mockResolvedValue(0),
    getOldest: vi.fn().mockResolvedValue([]),
  };
}
```

### vi.mock() for module-level mocks

When a module performs side effects (filesystem, child processes), use `vi.mock()` at the top of the test file. Vitest hoists `vi.mock()` calls above all imports:

```typescript
// Hoisted -- mock is in place before any imports run
vi.mock('./orchestrator.js', () => ({
  scaffoldTeamWorkspace: vi.fn().mockResolvedValue(undefined),
  validateWorkspacePath: vi.fn().mockImplementation((_runDir: string, slug: string) => {
    return `/run/openhive/teams/${slug}`;
  }),
}));

vi.mock('node:fs/promises', () => ({
  mkdir: vi.fn().mockResolvedValue(undefined),
  writeFile: vi.fn().mockResolvedValue(undefined),
  rm: vi.fn().mockResolvedValue(undefined),
  unlink: vi.fn().mockResolvedValue(undefined),
}));

// Imports AFTER vi.mock() declarations
import { scaffoldTeamWorkspace } from './orchestrator.js';
import { mkdir as fsMkdir, writeFile as fsWriteFile } from 'node:fs/promises';
```

### beforeEach / afterEach patterns

Use `beforeEach` to set up clean state. Use `afterEach` for cleanup (timers, DB connections). For fake timers:

```typescript
describe('DBLogger -- batch flush after 100ms timer', () => {
  beforeEach(() => {
    vi.useFakeTimers();
  });

  afterEach(() => {
    vi.useRealTimers();
  });

  it('flushes entries after 100ms interval', async () => {
    const store = makeMockLogStore();
    const logger = new DBLogger(store, 'debug');

    logger.log(makeEntry({ message: 'first' }));
    vi.advanceTimersByTime(150);
    await flushPromises();

    expect(store.create).toHaveBeenCalledTimes(1);
    await logger.stop();
  });
});
```

### Helper functions for test data

Tests define `make*()` factory functions to build minimal valid domain objects with sensible defaults and optional overrides:

```typescript
function makeEntry(overrides: Partial<LogEntry> = {}): LogEntry {
  return {
    id: 0,
    level: 'info',
    component: 'test',
    action: 'test.action',
    message: 'hello',
    created_at: new Date(0),
    ...overrides,
  };
}
```

---

## Testing Integration Configs

Integration configurations created via the [[Self-Developing-Integrations]] pattern require their own test discipline. These tests validate the staged lifecycle: propose, validate, smoke test, approve, activate.

### Schema validation tests

Every integration config must pass Zod schema validation before it reaches the smoke test stage. Test the schema layer independently:

```typescript
import { integrationConfigSchema } from '../domain/schemas.js';

describe('integration config schema', () => {
  it('rejects config missing required fields', () => {
    const result = integrationConfigSchema.safeParse({ name: 'slack' });
    expect(result.success).toBe(false);
  });

  it('accepts a valid config matching the canonical schema', () => {
    const result = integrationConfigSchema.safeParse({
      name: 'slack-notifications',
      version: '1.0',
      auth: { type: 'bearer', token_env: 'SLACK_BOT_TOKEN' },
      endpoints: {
        post_message: {
          method: 'POST',
          url: 'https://slack.com/api/chat.postMessage',
          headers: {
            Authorization: 'Bearer {{auth.token}}',
            'Content-Type': 'application/json',
          },
          body: {
            channel: '{{params.channel}}',
            text: '{{params.text}}',
          },
          timeout: '10s',
          retry: { max_attempts: 3, backoff: 'exponential' },
        },
      },
      rate_limit: { requests_per_minute: 30 },
      allowed_domains: ['slack.com', 'api.slack.com'],
    });
    expect(result.success).toBe(true);
  });

  it('rejects config missing required fields (version, endpoints, allowed_domains)', () => {
    const result = integrationConfigSchema.safeParse({
      name: 'slack-notifications',
      auth: { type: 'bearer', token_env: 'SLACK_BOT_TOKEN' },
    });
    expect(result.success).toBe(false);
  });

  it('rejects unknown auth types', () => {
    const result = integrationConfigSchema.safeParse({
      name: 'slack-notifications',
      version: '1.0',
      auth: { type: 'magic', token_env: 'SLACK_BOT_TOKEN' },
      endpoints: {
        post_message: {
          method: 'POST',
          url: 'https://slack.com/api/chat.postMessage',
        },
      },
      allowed_domains: ['slack.com'],
    });
    expect(result.success).toBe(false);
  });
});
```

### Smoke tests in sandbox

Integration smoke tests run inside an isolated container to prevent credential leakage or network access beyond the target endpoint. Test that the smoke test harness enforces isolation:

```typescript
describe('integration smoke test runner', () => {
  it('runs test in sandboxed container', async () => {
    const runtime = makeMockRuntime();
    const runner = new IntegrationTestRunner(runtime);

    await runner.smokeTest('integration-123', validConfig);

    expect(runtime.createContainer).toHaveBeenCalledWith(
      expect.objectContaining({
        networkMode: 'none', // No network except explicit allowlist
      }),
    );
  });

  it('returns failure on timeout', async () => {
    const runtime = makeMockRuntime();
    runtime.inspectContainer.mockResolvedValue({
      id: 'cid', name: 'test', state: 'exited', exitCode: 1,
    });
    const runner = new IntegrationTestRunner(runtime);

    const result = await runner.smokeTest('integration-123', validConfig);
    expect(result.success).toBe(false);
  });
});
```

### Staged lifecycle tests

Test that integration state transitions follow the full lifecycle (propose, validate, smoke test, approve, activate) and reject invalid transitions. The approval gate is a human-in-the-loop step that must occur between smoke test and activation (see [[Self-Developing-Integrations]]):

```typescript
describe('integration lifecycle', () => {
  it('follows propose -> validate -> smoke test -> approve -> activate', async () => {
    // 1. Propose: LLM generates config, submitted via create_integration
    const integration = await createIntegration(validConfig);
    expect(integration.status).toBe('proposed');

    // 2. Validate: deterministic schema + allowed-domains + auth checks
    await validateIntegration(integration.id);
    expect((await getIntegration(integration.id)).status).toBe('validated');

    // 3. Smoke Test: sandboxed execution via test_integration
    await smokeTestIntegration(integration.id);
    expect((await getIntegration(integration.id)).status).toBe('tested');

    // 4. Approve: human-in-the-loop gate -- user reviews config and test results
    await approveIntegration(integration.id);
    expect((await getIntegration(integration.id)).status).toBe('approved');

    // 5. Activate: config written to workspace, registered with control plane
    await activateIntegration(integration.id);
    expect((await getIntegration(integration.id)).status).toBe('active');
  });

  it('rejects activation without approval (skipping the approval gate)', async () => {
    const integration = await createIntegration(validConfig);
    await validateIntegration(integration.id);
    await smokeTestIntegration(integration.id);

    // Attempting to activate without approval must fail
    await expect(activateIntegration(integration.id)).rejects.toThrow(
      /must be approved before activation/,
    );
  });

  it('rejects approval of untested integration', async () => {
    const integration = await createIntegration(validConfig);
    await validateIntegration(integration.id);

    // Attempting to approve without a smoke test must fail
    await expect(approveIntegration(integration.id)).rejects.toThrow(
      /must be tested before approval/,
    );
  });

  it('returns to proposed status when approval is rejected', async () => {
    const integration = await createIntegration(validConfig);
    await validateIntegration(integration.id);
    await smokeTestIntegration(integration.id);

    await rejectIntegration(integration.id, 'Endpoint URL needs fixing');
    expect((await getIntegration(integration.id)).status).toBe('proposed');
  });
});
```

---

## Testing Built-In Tools

The ~22 built-in [[MCP-Tools]] are tested through the interface boundary. Each tool handler is a function that receives validated parameters and returns a result. Tool tests exercise the handler directly without going through the MCP protocol layer.

The v2 tool set:

| Category | Tools |
|----------|-------|
| Container | `spawn_container`, `stop_container`, `list_containers` |
| Team | `create_team`, `create_agent` |
| Task | `create_task`, `dispatch_subtask`, `update_task_status` |
| Messaging | `send_message` |
| Orchestration | `escalate` |
| Memory | `save_memory`, `recall_memory` |
| Integration | `create_integration`, `test_integration`, `activate_integration` |
| Secrets | `get_credential`, `set_credential` |
| Query | `get_team`, `get_task`, `get_health`, `inspect_topology` |
| Events | `register_webhook` |

Tool handler tests follow the same interface-first pattern: inject mock stores and runtimes, call the handler, assert the result and side effects.

```typescript
describe('create_team tool handler', () => {
  it('creates team and returns slug', async () => {
    const configLoader = makeMockConfigLoader(defaultConfig);
    const handler = createTeamHandler(configLoader);

    const result = await handler({
      slug: 'backend',
      leader_aid: 'aid-lead-abc123',
      purpose: 'Backend services',
    });

    expect(result.slug).toBe('backend');
    expect(configLoader.saveTeam).toHaveBeenCalledWith(
      'backend',
      expect.objectContaining({ slug: 'backend' }),
    );
  });
});
```

---

## Running Tests

```bash
# Run all tests across all packages (from repo root)
bun run test

# Run tests for a single package (from within the package directory)
npx vitest run

# Run tests with coverage
bun run test:coverage

# Run a specific test file
npx vitest run src/store/task-store.test.ts

# Run tests matching a pattern
npx vitest run -t "creates a task"
```

**Important:** Use `npx vitest run`, not `bun test`. The vitest runner handles TypeScript compilation, module mocking, and coverage collection.

---

## React Testing Patterns

### Component tests with React Testing Library

```typescript
describe('LogViewer', () => {
  it('should filter logs by level', async () => {
    const { user } = render(<LogViewer />, {
      wrapper: createTestWrapper({ queryClient }),
    });

    await user.click(screen.getByRole('combobox', { name: /level/i }));
    await user.click(screen.getByRole('option', { name: /error/i }));

    expect(screen.getAllByRole('row')).toHaveLength(2);
  });
});
```

### Playwright E2E tests (web portal)

```typescript
test('navigate to teams page and see org chart', async ({ page }) => {
  await page.goto('/');
  await page.click('text=Teams');
  await expect(page.locator('[data-testid="org-chart"]')).toBeVisible();
  await expect(page.locator('[data-testid="team-node"]')).toHaveCount(3);
});
```

---

## Phase Gate Tests

Each phase must have an integration test that proves the entire phase works end-to-end with all prior phases. Phase gates are the minimum bar -- they do not replace unit tests.

| Phase | Gate Test | What It Proves |
|-------|-----------|---------------|
| 1: Foundation | Load openhive.yaml + providers.yaml, validate, write log to DB, read back, API health check returns 200 | Config, DB, API, logging all wired together |
| 2: Channels | Mock channel adapter, receive message, router stores in DB, cursor advances, response sent back | Channel -> router -> store pipeline works |
| 3: Containers | Start Docker container, WebSocket connects with auth, container_init sent, heartbeat received, shutdown signal, container stops | Full container lifecycle via WebSocket |
| 4: Orchestration | Mock message, assistant creates team (two-step), dispatches task, container receives, result returned, stored in DB | End-to-end task flow through unified orchestrator |
| 5: Web Portal | Playwright: dashboard shows stats, navigate to teams, see org chart, navigate to logs, filter works, navigate to settings | All UI pages render with real API data |
| 6: Distribution | `docker compose up`, health check passes, SPA loads, create team via mock channel, verify in web portal | Full deployment works |

Phase gate tests use **real implementations** where possible (real SQLite, real HTTP server, real WebSocket) but **mock external dependencies** (Docker API, Claude Agent SDK, Discord/WhatsApp). The Claude Agent SDK mock returns canned responses.

---

## What NOT to Test

- **Don't test mocked behavior** -- if your test only verifies that a mock was called, it proves nothing about correctness.
- **Don't test standard library internals** -- don't test that `JSON.stringify()` works.
- **Don't test trivial getters/setters** -- if it is a one-line field access, skip it.
- **Don't test configuration constants** -- port numbers, default values (test the validation logic instead).

---

## Open Questions

- **Container lifecycle in E2E tests:** Do we start/stop real Docker containers in phase gate tests, or mock the Docker API? Real containers are slower but higher confidence. Recommendation: mock in CI, real in local dev with a `--skip-docker` flag.
- **Web portal Playwright test data:** Use API fixtures or seed the database directly? Recommendation: seed DB directly for speed, test API separately in backend tests.

---

## Cross-References

| Topic | Page |
|-------|------|
| Built-in tools (~22) and tool scope by role | [[MCP-Tools]] |
| Self-developing integrations and staged lifecycle | [[Self-Developing-Integrations]] |
| Design invariants tested as assertions | [[Design-Rules]] |
| Technology stack and test dependencies | [[Technology-Stack]] |
| Database tables tested in store tests | [[Database-Schema]] |
