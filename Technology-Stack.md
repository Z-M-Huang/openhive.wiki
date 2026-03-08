# OpenHive - Technology Stack & Dependencies

## TypeScript/Bun Backend

Every container runs the same unified `openhive` image. The root container (`OPENHIVE_IS_ROOT=true`) additionally enables messaging channels, database, REST API, web portal, and WebSocket hub server. Non-root containers run the same orchestrator code but forward events and logs to root via WebSocket.

> **Dev vs Production runtime:** Bun is used exclusively as the development toolchain (package management, scripts, test runner). Production containers run on **Node.js 22 LTS** for native module compatibility (`better-sqlite3` requires Node-API) and LTS stability.

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Dev Toolchain | Bun 1.3+ | Package management, script execution, test runner |
| Production Runtime | Node.js 22 LTS | Container entry point (`node dist/index.js`). Required for native module compatibility (better-sqlite3) and production stability |
| Language | TypeScript 5.7 | Backend logic, strict mode enforced |
| HTTP Framework | Fastify 5.3 | REST API server |
| CORS | @fastify/cors 10.0 | Cross-origin request handling |
| Static Files | @fastify/static 8.1 | Serve embedded React SPA |
| WebSocket Server | @fastify/websocket 11.0 | Fastify WebSocket integration |
| WebSocket | ws 8.18 | Raw WebSocket connections to containers |
| Database ORM | Drizzle ORM 0.41 | SQLite persistence layer |
| Database Tooling | drizzle-kit 0.30 | Schema migrations and introspection |
| Database Driver | better-sqlite3 9.6 | SQLite driver (WAL mode) |
| Docker | dockerode 4.0 | Container lifecycle management (sibling containers) |
| Discord | discord.js 14.18 | Discord channel adapter |
| WhatsApp | baileys 6.7 | WhatsApp channel adapter |
| Config | yaml 2.8 | YAML config file parsing |
| Logging | pino 9.6 | Structured logging to stdout |
| Log Formatting | pino-pretty 13.0 | Human-readable log output (dev) |
| File Watching | chokidar 4.0 | Config file live-reload |
| IDs | uuid 11.1 | UUID generation for TIDs, AIDs |
| Crypto | argon2 0.43 | Master key derivation (AES-256-GCM) |
| Concurrency | async-mutex 0.5 | Mutual exclusion for concurrent operations |
| Scheduling | node-cron 3.0 | Cron-based trigger scheduling |
| Agent SDK | @anthropic-ai/claude-agent-sdk 0.2 | AI agent execution (one instance per agent). Requires `settingSources: ['project']` to load workspace files (CLAUDE.md, settings.json, agent/skill definitions) |
| MCP SDK | @modelcontextprotocol/sdk 1.8 | In-process MCP server for built-in tools |
| Validation | zod 3.25 | Runtime schema validation for messages |

## Web Portal (React)

Monitoring and configuration SPA. No AI functionality in the web frontend.

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Framework | React 18.3 | UI framework |
| Language | TypeScript 5.7 | Type safety |
| Bundler | Vite 6.0 | Dev server + production build |
| UI Components | shadcn/ui (Radix primitives) | Component library |
| Dialog | @radix-ui/react-dialog 1.1 | Modal dialogs |
| Dropdown | @radix-ui/react-dropdown-menu 2.1 | Dropdown menus |
| Select | @radix-ui/react-select 2.1 | Select inputs |
| Tabs | @radix-ui/react-tabs 1.1 | Tab navigation |
| Toast | @radix-ui/react-toast 1.2 | Notifications |
| Switch | @radix-ui/react-switch 1.1 | Toggle switches |
| Scroll Area | @radix-ui/react-scroll-area 1.2 | Custom scroll containers |
| Data Fetching | TanStack Query 5.0 | Server state management |
| Virtual Lists | @tanstack/react-virtual 3.11 | Virtualized rendering for large lists |
| Routing | React Router 7.0 | Page navigation |
| Icons | lucide-react 0.469 | Icon library |
| CSS Framework | Tailwind CSS 3.4 | Utility-first styling |
| CSS Utilities | tailwind-merge 2.6, clsx 2.1, class-variance-authority 0.7 | Class merging and variants |

## Docker Infrastructure

### Images

Single unified image, MCP-capable (Node.js + Python pre-installed):

| Image | Base | Contents |
|-------|------|----------|
| `openhive` | `node:22-bookworm-slim` + Python 3 + pip + uvx | Compiled JS + production deps. `OPENHIVE_IS_ROOT=true` enables channels, DB, API, web portal |

Containers contain **only compiled code** -- no TypeScript source, no devDependencies. Multi-stage Docker builds enforce this.

### Build Process

Single multi-stage build from one `Dockerfile`:

1. **builder** (`node:22-bookworm-slim`): installs bun 1.3, compiles TypeScript to JS via `tsc`, builds React SPA
2. **final** (`node:22-bookworm-slim`): copies compiled JS + production node_modules + web SPA. Installs Python 3 (pip + venv), curl, uvx, Claude Code CLI

The following diagram shows the full build pipeline from source to running containers:

```mermaid
graph LR
    TS["TypeScript Source"]
    React["React Source"]
    TSC["tsc compile"]
    Vite["Vite build"]
    JS["Compiled JS"]
    SPA["SPA Bundle"]
    Docker["Docker Multi-Stage"]
    Base["node:22-bookworm-slim\n+ Python 3 + Claude CLI"]
    Image["openhive image"]
    Root["Root Container\n(OPENHIVE_IS_ROOT=true)"]
    NonRoot["Non-Root Containers"]

    TS --> TSC --> JS
    React --> Vite --> SPA
    JS --> Docker
    SPA --> Docker
    Docker --> Base --> Image
    Image --> Root
    Image --> NonRoot
```

### Container Architecture

```
All containers run the same openhive image.

Root container (OPENHIVE_IS_ROOT=true)
  - Runs as root — needs volume + Docker socket access
  - Same unified orchestrator as non-root, plus:
    - Channels (Discord, WhatsApp, etc.)
    - Database (SQLite via Drizzle ORM)
    - REST API (Fastify)
    - Web portal (embedded React SPA)
    - WebSocket hub server
    - Docker socket (spawns all containers)
  - Mounts: .run/workspace/ → /app/workspace, data/ → /app/data/

Non-root containers
  - Run as 'node' user with sudo NOPASSWD (no security prompts)
  - Workspace mounted at fixed /app/workspace (team's workspace subtree)
  - Same unified orchestrator manages agent SDK instances
  - WebSocket client connects to root (hub-and-spoke)
  - Forward events and logs to root via WebSocket
  - MCP-capable: npx + uvx available for 3rd-party MCP servers
  - Request child team creation via SDK tool → WS → root orchestrator
```

### Networking

Hub-and-spoke topology: all containers connect to root via WebSocket over a Docker bridge network (`openhive-network`). No direct container-to-container communication -- all traffic routes through root's WebSocket hub. Root routes messages between containers based on the org chart hierarchy.

## Testing

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Test Framework | vitest 3.0 | All packages (backend, web) |
| Coverage | @vitest/coverage-v8 3.0 | Code coverage reporting |
| React Testing | @testing-library/react 16.0 | Component testing |
| DOM Assertions | @testing-library/jest-dom 6.0 | DOM matchers |
| Browser Testing | jsdom 26.0 | DOM simulation for web tests |
| E2E Testing | Playwright 1.50 | End-to-end browser tests (web) |
| Linting | eslint 8.57 | Code quality (all packages) |
| TypeScript ESLint | @typescript-eslint 8.0 | TypeScript-specific linting rules |
| React Linting | eslint-plugin-react-hooks 5.0, eslint-plugin-react-refresh 0.4 | React-specific linting |

Tests use manual test doubles (no mocking library). All interfaces have stub implementations that the TypeScript compiler verifies against the full interface contract.

## Communication Protocol

**WebSocket** is the single communication mechanism between the root container and all other containers (hub-and-spoke).

```
Root container (Fastify + @fastify/websocket server)
  |  WebSocket (JSON messages, persistent, bidirectional)
Non-root container (ws client)
  |  Internal process management
Agent SDK instances (one per agent)
```

See [[WebSocket Protocol]] for full protocol specification.

## Provider Model

**Anthropic-protocol compatible only.** All AI providers must speak the Anthropic API protocol.

The Claude Agent SDK accepts these environment variables for model selection:
- `CLAUDE_CODE_OAUTH_TOKEN` -- OAuth token (type: `oauth`)
- `ANTHROPIC_API_KEY` -- API key (type: `anthropic_direct`)
- `ANTHROPIC_BASE_URL` -- API endpoint URL
- `ANTHROPIC_DEFAULT_MODEL` -- default model (set based on agent's `model_tier`)
- `ANTHROPIC_DEFAULT_HAIKU_MODEL` -- model name for haiku-tier tasks
- `ANTHROPIC_DEFAULT_SONNET_MODEL` -- model name for sonnet-tier tasks
- `ANTHROPIC_DEFAULT_OPUS_MODEL` -- model name for opus-tier tasks

Skills specify a tier (`haiku`, `sonnet`, `opus`). Providers map tiers to actual model names. This allows non-Anthropic models via compatible API proxies.

## Build Commands

```bash
bun run build          # Compile TypeScript + build React SPA
bun run test           # Run all tests (backend + web)
bun run lint           # Run linters (eslint across all packages)
bun run docker         # Build openhive image + start via docker compose
```
