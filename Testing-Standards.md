# OpenHive - Testing Standards

## Principles

1. **Interface-first development** — every external dependency and cross-package boundary sits behind an interface. Tests use mocks, not real implementations.
2. **95% minimum unit test coverage** per package (Go and TypeScript). Measured per package, not as a project-wide average.
3. **Phase gate tests** — each development phase ends with an integration test proving the phase works end-to-end with all prior phases.
4. **No testing debt** — a phase is not complete until its tests pass. Do not move to the next phase with failing or missing tests.
5. **Test real logic, not mocks** — tests must validate actual behavior. A test that only verifies a mock was called correctly is a tautological test and has no value.

## Coverage Requirements

| Layer | Tool | Minimum | Measured By |
|-------|------|---------|-------------|
| Go backend | `go test -coverprofile` | 95% per package | `go tool cover` |
| Node.js agent-runner | vitest | 95% per file | `vitest --coverage` |
| React web portal | vitest + React Testing Library | 95% per file | `vitest --coverage` |
| Web portal E2E | Playwright | All critical user flows | Pass/fail |

## Interface-First Design

Every external dependency and every cross-package boundary must be behind an interface:

```go
// GOOD: interface at the boundary
type ContainerRuntime interface {
    CreateContainer(ctx context.Context, config ContainerConfig) (string, error)
    StartContainer(ctx context.Context, id string) error
    // ...
}

// Implementation
type DockerRuntime struct {
    client *docker.Client
}

// Test
func TestContainerManager_EnsureRunning(t *testing.T) {
    mockRuntime := mocks.NewMockContainerRuntime(t)
    // test with mock — no Docker daemon needed
}
```

```typescript
// GOOD: interface at the boundary
interface WSClient {
  connect(url: string): Promise<void>;
  send(msg: WSMessage): void;
  onMessage(handler: (msg: WSMessage) => void): void;
}

// Test
const mockWS = vi.fn<WSClient>(() => ({
  connect: vi.fn(),
  send: vi.fn(),
  onMessage: vi.fn(),
}));
```

**Where to put interfaces:**
- Go: `internal/<package>/interfaces.go` — all interfaces for a package in one file
- TypeScript: `agent-runner/src/types.ts` or co-located `*.types.ts`

**Mock generation:**
- Go: `mockery --all --with-expecter --output ./internal/mocks`
- TypeScript: vitest `vi.fn()` / `vi.mock()`

## Go Testing Patterns

### Table-driven tests
```go
func TestValidateTeamConfig(t *testing.T) {
    tests := []struct {
        name    string
        config  TeamConfig
        wantErr bool
        errType error
    }{
        {"valid config", validConfig(), false, nil},
        {"empty TID", configWithEmptyTID(), true, &ValidationError{}},
        {"duplicate AID", configWithDuplicateAID(), true, &ConflictError{}},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := ValidateTeamConfig(&tt.config)
            if tt.wantErr {
                assert.Error(t, err)
                assert.IsType(t, tt.errType, err)
            } else {
                assert.NoError(t, err)
            }
        })
    }
}
```

### In-memory SQLite for store tests
```go
func setupTestDB(t *testing.T) *gorm.DB {
    db, err := gorm.Open(sqlite.Open(":memory:"), &gorm.Config{})
    require.NoError(t, err)
    require.NoError(t, db.AutoMigrate(&Task{}, &Message{}, &LogEntry{}))
    t.Cleanup(func() { sqlDB, _ := db.DB(); sqlDB.Close() })
    return db
}
```

### Testing HTTP handlers
```go
func TestHealthCheck(t *testing.T) {
    router := setupRouter(deps)
    req := httptest.NewRequest("GET", "/api/v1/health", nil)
    rec := httptest.NewRecorder()
    router.ServeHTTP(rec, req)
    assert.Equal(t, http.StatusOK, rec.Code)
}
```

## TypeScript Testing Patterns

### Agent executor with mocked SDK
```typescript
describe('AgentExecutor', () => {
  it('should set OAuth token for oauth providers', async () => {
    const mockQuery = vi.fn().mockResolvedValue({ result: 'done' });
    const executor = new AgentExecutor(mockQuery);

    await executor.execute({
      providerConfig: { type: 'oauth', oauthToken: 'tok-123' },
      // ...
    });

    expect(mockQuery).toHaveBeenCalledWith(
      expect.objectContaining({
        env: expect.objectContaining({
          CLAUDE_CODE_OAUTH_TOKEN: 'tok-123',
        }),
      })
    );
  });
});
```

### WebSocket client with mock server
```typescript
describe('WSClient', () => {
  let mockServer: MockWSServer;

  beforeEach(() => {
    mockServer = new MockWSServer();
  });

  afterEach(() => {
    mockServer.close();
  });

  it('should reconnect on disconnect', async () => {
    const client = new WSClient(mockServer.url);
    await client.connect();
    mockServer.disconnect();
    await vi.waitFor(() => expect(client.isConnected()).toBe(true));
  });
});
```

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

    expect(screen.getAllByRole('row')).toHaveLength(2); // only error rows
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

## Phase Gate Tests

Each phase must have an integration test that proves the entire phase works end-to-end with all prior phases. Phase gates are the minimum bar — they don't replace unit tests.

| Phase | Gate Test | What It Proves |
|-------|-----------|---------------|
| 1: Foundation | Load openhive.yaml + providers.yaml → validate → write log to DB → read back → API health check returns 200 | Config, DB, API, logging all wired together |
| 2: Channels | Mock channel adapter → receive message → router stores in DB → cursor advances → response sent back | Channel → router → store pipeline works |
| 3: Containers | Start Docker container → WebSocket connects with auth → container_init sent → heartbeat received → shutdown signal → container stops | Full container lifecycle via WebSocket |
| 4: Orchestration | Mock message → assistant creates team (two-step) → dispatches task → container receives → result returned → stored in DB | End-to-end task flow through both orchestration layers |
| 5: Web Portal | Playwright: login → dashboard shows stats → navigate to teams → see org chart → navigate to logs → filter works → navigate to settings | All UI pages render with real API data |
| 6: Distribution | `docker compose up` → health check passes → SPA loads → create team via mock channel → verify in web portal | Full deployment works |

Phase gate tests use **real implementations** where possible (real SQLite, real HTTP server, real WebSocket) but **mock external dependencies** (Docker API, Claude Agent SDK, Discord/WhatsApp). The Claude Agent SDK mock returns canned responses.

## What NOT to Test

- **Don't test mocked behavior** — if your test only verifies that a mock was called, it proves nothing about correctness
- **Don't test Go stdlib or framework internals** — don't test that `json.Marshal` works
- **Don't test trivial getters/setters** — if it's a one-line field access, skip it
- **Don't test generated code** — mockery mocks, protobuf, etc.
- **Don't test configuration constants** — port numbers, default values (test the validation logic instead)

## Open Questions

- **Container lifecycle in E2E tests:** Do we start/stop real Docker containers in phase gate tests, or mock the Docker API? Real containers are slower but higher confidence. Recommendation: mock in CI, real in local dev with `go test -short` to skip.
- **Web portal Playwright test data:** Use API fixtures or seed the database directly? Recommendation: seed DB directly for speed, test API separately in backend tests.
