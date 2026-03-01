# OpenHive - Technology Stack & Dependencies

## Go Backend

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Language | Go 1.22+ | Backend, Docker orchestration, API server |
| HTTP Router | chi or net/http ServeMux | REST API routing |
| Database ORM | GORM | SQLite persistence for runtime data |
| Database | SQLite (WAL mode) | Messages, tasks, logs, sessions |
| Docker | Docker SDK for Go (`github.com/docker/docker`) | Container lifecycle management |
| Discord | `github.com/bwmarrin/discordgo` | Discord channel adapter |
| WhatsApp | `go.mau.fi/whatsmeow` | WhatsApp channel adapter |
| WebSocket | `github.com/gorilla/websocket` | Go backend ↔ containers (bidirectional), web portal real-time |
| Crypto | Go stdlib `crypto/aes`, `crypto/cipher` | API key encryption (AES-256-GCM) |
| Key Derivation | `golang.org/x/crypto/argon2` | Master key to AES key |
| Logging | Go stdlib `slog` + custom DB logger | Structured logging to stdout + DB |
| Config | `gopkg.in/yaml.v3` | YAML config file parsing |
| Mocking | `github.com/vektra/mockery` | Auto-generate test mocks from interfaces |
| Testing | Go stdlib `testing` + `github.com/stretchr/testify` | Test framework |
| Linting | golangci-lint | Code quality |
| Embedding | `//go:embed` | Embed React SPA in Go binary |

## Agent Runner (Node.js, inside containers)

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Runtime | Node.js 22 | Container runtime |
| Language | TypeScript (strict mode) | Container orchestrator + agent executor |
| Agent SDK | `@anthropic-ai/claude-agent-sdk` | AI agent execution (one instance per agent) |
| WebSocket | `ws` | WebSocket client (container → Go backend) |
| Package Manager | bun | Dependency management and script running |
| Testing | vitest | Test framework |
| Build | tsc or esbuild | TypeScript compilation |

## React Web Portal

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Framework | React 18+ | UI framework |
| Language | TypeScript | Type safety |
| Bundler | Vite | Fast dev server + build |
| UI Library | shadcn/ui (Radix primitives) | Component library |
| Data Fetching | TanStack Query | Server state management |
| Routing | React Router | Page navigation |
| Testing | vitest + React Testing Library | Component tests |
| Linting | eslint + prettier | Code quality |

## Infrastructure

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Containers | Docker | Team isolation |
| Networking | Docker bridge network | Go backend ↔ containers via WebSocket (no direct inter-container) |
| Container Registry | GHCR | Docker image hosting |

No CI/CD pipeline for now. Build and test locally.

## Docker Images

Two images, both MCP-capable (Node.js + Python pre-installed):

| Image | Base | Contents | Purpose |
|-------|------|----------|---------|
| `openhive-team` | `node:22-bookworm-slim` + Python 3 | Compiled JS + production node_modules + pip + uvx | All team containers |
| `openhive` (master) | `openhive-team` (extends it) | + Go binary (static) with embedded React SPA | Master container (Go backend + main assistant) |

Containers contain **only compiled code** — no TypeScript source, no Go source, no devDependencies.
Multi-stage Docker builds ensure source code never enters the final image.

## Communication Protocol

**WebSocket** is the single communication mechanism between Go backend and containers.

```
Go backend (gorilla/websocket server)
  ↕ WebSocket (JSON messages, persistent, bidirectional)
Container orchestrator (ws client, Node.js)
  ↕ Internal process management
Agent SDK instances (one per agent)
```

See [[WebSocket Protocol]] for full protocol specification.

## Provider Model

**Anthropic-protocol compatible only.** All AI providers must speak the Anthropic API protocol.

The Claude Agent SDK accepts these environment variables for model selection:
- `ANTHROPIC_API_KEY` — API key
- `ANTHROPIC_BASE_URL` — API endpoint URL
- `ANTHROPIC_DEFAULT_MODEL` — default model (set based on agent's `model_tier`)
- `ANTHROPIC_DEFAULT_HAIKU_MODEL` — model name for haiku-tier tasks
- `ANTHROPIC_DEFAULT_SONNET_MODEL` — model name for sonnet-tier tasks
- `ANTHROPIC_DEFAULT_OPUS_MODEL` — model name for opus-tier tasks

Skills specify a tier (`haiku`, `sonnet`, `opus`). Providers map tiers to actual model names. This allows non-Anthropic models via compatible API proxies (e.g., MiniMax-M2.5 served at an Anthropic-compatible endpoint).

Reference: Claude Agent SDK environment variables documentation.

## Key Dependencies to Verify Before Using

**Go:**
- `go.mau.fi/whatsmeow` — Active WhatsApp Go library (by tulir). Uses WebSocket to WhatsApp servers. Needs verification of current API compatibility.
- `github.com/docker/docker/client` — Official Docker SDK. Stable.
- `github.com/bwmarrin/discordgo` — Established Discord Go library. Stable.
- `github.com/gorilla/websocket` — Widely used WebSocket library for Go. Stable.

**Node.js:**
- `@anthropic-ai/claude-agent-sdk` — Anthropic's official SDK. Used in dev-buddy (v0.2.49 at `/app/vcp/plugins/dev-buddy/package.json`).
- `ws` — Most popular WebSocket client/server for Node.js. Stable.

## Build Artifacts

```
Go binary (statically compiled, ~15-20MB)
  + Embedded React SPA (~2-3MB via //go:embed)
  = Single binary serves API + web portal

Docker image: openhive-team (team containers)
  Base: node:22-bookworm-slim + Python 3
  Contains: compiled JS orchestrator, agent executor, Claude Agent SDK, ws
  Runs: multiple SDK instances per container (one per agent)
  MCP-capable: npx + uvx available for 3rd-party MCP servers
  Size target: < 300MB (Node.js + Python)

Docker image: openhive (master container)
  Base: openhive-team (extends it)
  + Go binary (statically compiled, ~15-20MB)
  Go is PID 1, spawns Node.js orchestrator as child process
  Size target: < 320MB
```
