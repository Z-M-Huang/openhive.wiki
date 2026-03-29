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
  │                               │── spawn SDK session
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

This prevents race conditions in SDK session management. Clients should wait for a `response` or `error` before sending the next message.

## Channel Router

The `ChannelRouter` sits between adapters and the message handler:

1. Each adapter registers a message callback via `onMessage`
2. When a message arrives, the router records `channelId → adapter` in its `#channelOwners` map
3. The router forwards the message to the application handler
4. Responses are sent back through the owning adapter via `sendResponse(channelId, content)`

### Notification Routing

Task completion notifications are routed to the originating channel:

- **With `sourceChannelId`**: notification sent only to that channel via `ChannelRouter.sendResponse`
- **Without `sourceChannelId`** (null): fallback broadcast to all connected WS sockets and Discord channels

The `sourceChannelId` is carried through the task queue in the `options` JSON field and persisted in a dedicated `source_channel_id` column.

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
