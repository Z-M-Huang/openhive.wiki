# Channel Adapters

Channel adapters connect external messaging systems to OpenHive. Each adapter implements `IChannelAdapter` and handles its own inbound message flow. The `ChannelRouter` coordinates adapters and tracks which adapter owns each channel ID for targeted response routing.

## Adapter Types

| Adapter | Transport | Channel ID Format | Use Case |
|---|---|---|---|
| `WsAdapter` | WebSocket (`/ws`) | `ws:{random-hex}` | Browser UIs, API clients, testing |
| `DiscordAdapter` | Discord.js | Discord snowflake (e.g., `123456789`) | Discord bot integration |
| `CLIAdapter` | stdin/stdout | `cli` | Local development, debugging |

## WebSocket Protocol

The WebSocket adapter (`/ws`) uses a progressive response protocol with four message types:

### Message Types

| Type | Direction | Purpose |
|---|---|---|
| `ack` | Server → Client | AI-generated acknowledgment (sent immediately) |
| `progress` | Server → Client | Intermediate streaming updates |
| `response` | Server → Client | Final response with full content |
| `notification` | Server → Client | Task completion notification (async) |
| `error` | Server → Client | Error message |

### Request/Response Flow

```
Client                          Server
  │                               │
  │──── JSON {message: "..."}────>│
  │                               │── spawn AI session
  │<──── {type: "ack", ...} ─────│── AI-generated acknowledgment
  │<──── {type: "progress", ...} ─│── (optional) streaming updates
  │<──── {type: "response", ...} ─│── final response
  │                               │
```

### JSON Structure

**Client → Server:**
```json
{"message": "Build a login page"}
```

**Server → Client (ack):**
```json
{"type": "ack", "content": "I'll start working on the login page..."}
```

**Server → Client (response):**
```json
{"type": "response", "content": "Login page complete. Created src/login.tsx..."}
```

**Server → Client (notification):**
```json
{"type": "notification", "content": "[engineering] Task completed: Build login page\n\nResult: ..."}
```

**Server → Client (error):**
```json
{"type": "error", "content": "OpenHive is not configured yet..."}
```

### Per-Socket Serialization

Each WebSocket connection processes one message at a time. If a second message arrives while the first is being processed, it is rejected with an error:

```json
{"type": "error", "content": "A request is already being processed on this connection. Please wait for the current response to complete."}
```

This prevents race conditions in session management. Clients should wait for a `response` or `error` before sending the next message.

## Channel Router

The `ChannelRouter` sits between adapters and the message handler:

1. Each adapter registers a message callback via `onMessage`
2. When a message arrives, the router records `channelId → adapter` in its `#channelOwners` map
3. The router forwards the message to the application handler
4. Responses are sent back through the owning adapter via `sendResponse(channelId, content)`

### Notification Routing

Task completion notifications are routed to the originating channel:

- **With `sourceChannelId`**: notification sent only to that channel via `ChannelRouter.sendResponse`, with fallback to direct adapter routing for WS/Discord channels
- **Without `sourceChannelId`** (null): **error** — logged as a bug. Every task must have a `sourceChannelId`. There is no broadcast fallback.

The `sourceChannelId` is threaded through the entire request chain: WS header `X-Source-Channel` → MCP handler → `scopeQueue()` → task DB `options` JSON → task-consumer → child session. For `query_team` (synchronous), the `sourceChannelId` is forwarded through the `TeamQueryRunner` to the child session.

### Router Resilience

The `ChannelRouter` wraps each `adapter.connect()` call in a try-catch. If one adapter fails to connect (e.g., Discord timeout due to network issues), the router continues starting the remaining adapters. Failed adapters are removed from the active set so `getConnectedCount()` remains accurate. The server continues operating with the available adapters.

## Discord Adapter

The Discord adapter connects via Discord.js and supports:

- **Watched channels**: optional allowlist of channel IDs to listen on
- **Notification channels**: channels that receive task completion notifications
- **Message chunking**: responses over 2000 characters are split into multiple messages
- **Progress streaming**: intermediate results sent as channel messages

Configure in `channels.yaml`:
```yaml
discord:
  token: BOT_TOKEN
  watched_channels:
    - "123456789"
  notify_channels:
    - "987654321"
```

## CLI Adapter

The CLI adapter reads from stdin and writes to stdout. It uses a fixed channel ID of `cli` and is enabled when no other adapters are configured (or via config).

## Interaction Logging

All adapters contribute to the `channel_interactions` SQLite table via `InteractionStore`. Three types of events are logged:

| Event | Logged By | Fields |
|---|---|---|
| Inbound user message | `channel-handler-factory.ts` | direction=`inbound`, channelId, userId, contentSnippet (2000 char cap) |
| Outbound main-agent reply | `channel-handler-factory.ts` | direction=`outbound`, channelId, teamId=`main`, contentSnippet |
| Async task notification | `task-consumer.ts` | direction=`outbound`, channelId (from sourceChannelId), teamId (child team), contentSnippet |

Intermediate WS frames (ack, progress) are **not** logged — only the final response.

Interactions are retained for 24 hours and cleaned up by a periodic interval in `index.ts`. They feed back into agent context via `buildConversationHistorySection()` in the system prompt, giving agents awareness of prior channel conversation.
