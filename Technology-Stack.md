# Technology Stack

Reference card for all runtime, development, and infrastructure dependencies. For how these components interact, see [[Architecture]] and [[Control-Plane]].

---

## Runtime

Every container runs the same unified `openhive` image. The root container (`OPENHIVE_IS_ROOT=true`) additionally enables messaging channels, database, REST API, web portal, and WebSocket hub server.

> **Dev vs Production runtime:** Bun is the development toolchain (package management, scripts, test runner). Production containers run on **Node.js 20+ LTS** for native module compatibility (`better-sqlite3` requires Node-API) and LTS stability.

---

## Core Runtime Dependencies

| Dependency | Version | Purpose |
|-----------|---------|---------|
| Node.js | 20+ LTS | Production container runtime (`node dist/index.js`) |
| TypeScript | 5.x | Language; strict mode enforced |
| @anthropic-ai/claude-agent-sdk | 0.2.x | AI agent execution (one SDK instance per agent) |
| @modelcontextprotocol/sdk | 1.8.x | In-process MCP server for ~22 built-in tools |
| better-sqlite3 | 9.x | SQLite driver (WAL mode, single-writer) |
| drizzle-orm | 0.41.x | SQLite persistence layer |
| drizzle-kit | 0.30.x | Schema migrations and introspection |
| ws | 8.x | WebSocket connections (hub-and-spoke topology) |
| pino | 9.x | Structured JSON logging to stdout |
| zod | 3.x | Runtime schema validation for messages and configs |
| Fastify | 5.x | REST API server |
| @fastify/websocket | 11.x | Fastify WebSocket integration |
| @fastify/cors | 10.x | Cross-origin request handling |
| @fastify/static | 8.x | Serve embedded React SPA |
| dockerode | 4.x | Container lifecycle management (sibling containers) |
| yaml | 2.x | YAML config file parsing |
| chokidar | 4.x | Config and skill file live-reload (hot-reload) |
| uuid | 11.x | UUID generation for TIDs, AIDs |
| argon2 | 0.43.x | Master key derivation (AES-256-GCM) |
| async-mutex | 0.5.x | Mutual exclusion for concurrent operations |
| node-cron | 3.x | Cron-based trigger scheduling |

## Channel Adapters

| Dependency | Version | Purpose |
|-----------|---------|---------|
| discord.js | 14.x | Discord channel adapter |
| baileys | 6.x | WhatsApp channel adapter |

## Web Portal

Monitoring and configuration SPA embedded in the root container. No AI functionality in the frontend.

| Dependency | Version | Purpose |
|-----------|---------|---------|
| React | 18.x | UI framework |
| TypeScript | 5.x | Type safety |
| Vite | 6.x | Dev server and production bundler |
| shadcn/ui (Radix primitives) | -- | Component library (dialog, dropdown, select, tabs, toast, switch, scroll area) |
| TanStack Query | 5.x | Server state management and data fetching |
| @tanstack/react-virtual | 3.x | Virtualized rendering for large lists |
| React Router | 7.x | Page navigation |
| lucide-react | 0.469.x | Icon library |
| Tailwind CSS | 3.x | Utility-first styling |
| tailwind-merge, clsx, class-variance-authority | -- | CSS class merging and variants |

---

## Development Dependencies

| Dependency | Version | Purpose |
|-----------|---------|---------|
| Bun | 1.3+ | Package management, script execution, test runner |
| vitest | 3.x | Test framework (backend and web) |
| @vitest/coverage-v8 | 3.x | Code coverage reporting |
| @testing-library/react | 16.x | React component testing |
| @testing-library/jest-dom | 6.x | DOM assertion matchers |
| jsdom | 26.x | DOM simulation for web tests |
| Playwright | 1.50.x | End-to-end browser tests |
| ESLint | 8.x | Code quality linting |
| @typescript-eslint | 8.x | TypeScript-specific linting rules |
| pino-pretty | 13.x | Human-readable log output (dev only) |

---

## Infrastructure

### Docker

| Component | Version | Purpose |
|-----------|---------|---------|
| Docker Engine | 24+ | Container runtime |
| Docker Compose | 2.x | Multi-container orchestration |

Single unified image built from a multi-stage `Dockerfile`:

1. **Builder stage** (`node:22-bookworm-slim`): installs Bun, compiles TypeScript via `tsc`, builds React SPA via Vite.
2. **Final stage** (`node:22-bookworm-slim`): compiled JS + production `node_modules` + SPA bundle. Installs Python 3 (pip + venv), curl, uvx, Claude Code CLI.

Containers contain only compiled code -- no TypeScript source, no devDependencies.

For container architecture, networking, and lifecycle details, see [[Control-Plane]].

### Database

SQLite via `better-sqlite3` in WAL mode. Single-writer invariant enforced -- only the root container writes to the database. See [[Design-Rules]] for the single-writer constraint and [[Database-Schema]] for table definitions.

### Networking

Hub-and-spoke topology over a Docker bridge network (`openhive-network`). All containers connect to root via WebSocket. No direct container-to-container communication (ICC disabled). See [[WebSocket-Protocol]] for the wire protocol.

---

## Provider Model

Anthropic-protocol compatible only. All AI providers must speak the Anthropic API protocol.

Skills specify a model tier (`haiku`, `sonnet`, `opus`). Providers map tiers to actual model names. Non-Anthropic models can be used via compatible API proxies.

Key environment variables for model configuration:

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | API key |
| `ANTHROPIC_BASE_URL` | API endpoint URL |
| `ANTHROPIC_DEFAULT_MODEL` | Default model (set by agent's `model_tier`) |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Model name for haiku-tier tasks |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Model name for sonnet-tier tasks |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Model name for opus-tier tasks |

---

## Build Commands

```bash
bun run build          # Compile TypeScript + build React SPA
bun run test           # Run all tests (backend + web)
bun run lint           # Run linters (eslint across all packages)
bun run docker         # Build openhive image + start via docker compose
```

---

## Cross-References

| Topic | Page |
|-------|------|
| System architecture and dispatch chain | [[Architecture]] |
| Control plane, containers, and networking | [[Control-Plane]] |
| Built-in MCP tools (~22) | [[MCP-Tools]] |
| Design invariants and constraints | [[Design-Rules]] |
| Testing framework and patterns | [[Testing-Standards]] |
| WebSocket wire protocol | [[WebSocket-Protocol]] |
