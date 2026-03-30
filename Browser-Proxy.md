# Browser Proxy (org-MCP → @playwright/mcp)

OpenHive provides browser automation through `@playwright/mcp`, proxied through the org-MCP server. This gives centralized audit logging, team-level gating, and domain allowlisting for all browser tool calls.

## Architecture

```
Team Session (web-team)
  │
  │ mcp__org__browser_navigate({ url: "..." })
  │
  ▼
org-MCP HTTP Server (localhost:3001)
  │
  │ 1. Gate 1: getTeamConfig(callerId).browser exists?
  │ 2. Domain allowlist: validateBrowserUrl(url, allowed_domains)
  │ 3. browserRelay.callTool("browser_navigate", { url })
  │
  ▼
BrowserRelay (browser-proxy.ts)
  │
  │ MCP Client ↔ StdioClientTransport
  │
  ▼
@playwright/mcp (child process, --headless --no-sandbox)
  │
  ▼
Chromium (PLAYWRIGHT_BROWSERS_PATH)
```

## BrowserRelay Lifecycle

The BrowserRelay manages a single `@playwright/mcp` child process:

| Phase | Behavior |
|---|---|
| **Startup** | `initBrowserRelay()` runs in the background (non-blocking). Resolves `@playwright/mcp/package.json` → `cli.js`. Spawns via `StdioClientTransport`. Enumerates tools via `client.listTools()`. |
| **Active** | `callTool()` forwards calls to the MCP client. Updates `lastUsedAt` timestamp on each call. |
| **Idle cleanup** | A 60-second interval checks `Date.now() - lastUsedAt > idleTtlMs` (default 5 min). On timeout, disconnects the MCP client and kills the child process. |
| **Reconnect** | After idle cleanup, the next `callTool()` spawns a new child process and reconnects. `available` remains `true` throughout. |
| **Shutdown** | `browserRelay.close()` kills the child process and clears the idle timer. Called during graceful shutdown. |
| **Init failure** | If `@playwright/mcp` is not installed or Chromium is missing, logs an error and returns `undefined`. Server continues without browser capability. |

### Connection Timeout

The initial `client.connect()` has a 2-second timeout. If the MCP handshake doesn't complete (e.g., Chromium can't launch), the transport is closed (fire-and-forget) and the error propagates to `initBrowserRelay` which logs and returns `undefined`.

### Chromium Resolution

The relay auto-detects the Playwright-bundled Chromium binary from `PLAYWRIGHT_BROWSERS_PATH`:

```
$PLAYWRIGHT_BROWSERS_PATH/chromium-*/chrome-linux64/chrome
```

If found, it passes `--executable-path` to the CLI. This avoids the default behavior of looking for Google Chrome at `/opt/google/chrome/chrome`.

## Tool Registration

Browser tools are conditionally registered in `buildToolDefs()`:

```typescript
if (deps.browserRelay?.available) {
  tools.push(...buildBrowserToolDefs({ ...deps, browserRelay: deps.browserRelay }));
}
```

This means:
- No `@playwright/mcp` installed → no browser tools in org-MCP
- Relay available but team has no `browser:` config → tools exist but return error on call (Gate 1)
- Relay available and team has `browser:` config → tools work

## Available Tools

| Tool | Purpose | URL Validation? |
|---|---|---|
| `browser_navigate` | Navigate to a URL | Yes — checked against `allowed_domains` |
| `browser_snapshot` | Accessibility snapshot (YAML tree) | No |
| `browser_screenshot` | Visual screenshot (ImageContent) | No |
| `browser_click` | Click an element by text or ref | No |
| `browser_type` | Type into an element | No |
| `browser_go_back` | Browser history back | No |
| `browser_go_forward` | Browser history forward | No |
| `browser_close` | Close the browser tab | No |

## SSRF Protection

The `validateBrowserUrl()` function in `url-validator.ts` enforces a hard security layer that blocks private/reserved addresses **regardless of domain allowlist configuration**:

| Blocked Range | Examples |
|---|---|
| Loopback | `127.0.0.1`, `localhost`, `::1` |
| Link-local | `169.254.x.x` (includes AWS/GCP metadata `169.254.169.254`) |
| RFC 1918 private | `10.x.x.x`, `172.16-31.x.x`, `192.168.x.x` |
| RFC 6598 shared | `100.64-127.x.x` |
| IPv6 private | `fe80::`, `fc00::`, `fd00::` |
| Null address | `0.0.0.0` |

This validation runs **before** domain allowlist checking and cannot be bypassed. It prevents browser tools from being used for SSRF attacks against internal services, cloud metadata endpoints, or other private network resources.

## Domain Allowlist

The `validateBrowserUrl()` function also checks the URL hostname against the team's `browser.allowed_domains`:

- **No allowlist** (omitted or empty): All public URLs allowed
- **Exact match**: `example.com` matches `example.com`
- **Glob match**: `*.example.com` matches `sub.example.com` but not `example.com` itself
- **No scheme restrictions**: `http`, `https`, `ftp` all allowed for public hosts

Domain validation runs **only** on `browser_navigate`. Other tools (snapshot, screenshot, click, etc.) operate on the already-navigated page.

## Audit Logging

Browser tool calls flow through the same audit path as all other org-MCP tools. The org-MCP HTTP server (http-server.ts) logs `McpToolCall:start` and `McpToolCall:end` events with tool name, callerId, duration, and outcome. MCP tools assembled into sessions are wrapped with `withAudit()` (tool-audit.ts) for credential scrubbing.

## Configuration

Add to a team's `config.yaml`:

```yaml
browser:
  allowed_domains:       # optional — omit for unrestricted access
    - "*.example.com"
    - "example.com"
  timeout_ms: 30000      # optional, default 30000
```

The `BrowserConfig` type and Zod schema:

```typescript
interface BrowserConfig {
  readonly allowed_domains?: readonly string[];
  readonly timeout_ms?: number;  // default 30000
}
```

## Dependencies

- `@playwright/mcp` — MCP server for Playwright browser automation (required)
- `playwright` — Provides Chromium binary and CLI (required, explicit dependency for bun compatibility)
- `@modelcontextprotocol/sdk` — MCP Client + StdioClientTransport (already a dependency)
- Chromium runtime libraries — installed in the Docker image via `npx playwright install --with-deps chromium`
