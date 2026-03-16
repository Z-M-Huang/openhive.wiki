# Memory Architecture

## Overview

OpenHive uses a four-tier memory model inspired by [OpenClaw](https://docs.openclaw.ai/concepts/memory)'s architecture. Tiers 1-3 are implemented in the initial release; Tier 4 (semantic search) ships as a light version with SQLite LIKE matching, with full vector+BM25 hybrid search planned for a future release.

**Design principle:** Conversation continuity is built at the **application level**, not at the SDK session level. This is provider-agnostic — it works with Anthropic, MiniMax, and any other API provider.

---

## Four-Tier Memory Model

### Tier 1: Session Continuity (within one connection)

Within a single CLI or channel connection, the agent maintains full conversation history via the Claude Agent SDK's session mechanism.

| Aspect | Detail |
|--------|--------|
| **Mechanism** | SDK `continue: true` option resumes the most recent session in the agent's working directory |
| **Storage** | SDK session file at `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl` |
| **Scope** | Per-agent, per-connection |
| **Lifetime** | Lost on disconnect (ephemeral by design) |
| **Provider dependency** | None — session state is local (managed by SDK filesystem), not API-side |

**Example:** Within one CLI session, the user says "My name is Mark" then "What's my name?" — the agent remembers without needing any tool call.

### Tier 2: Persistent Memory (MEMORY.md + save_memory)

Long-term facts and preferences are persisted to the agent's `MEMORY.md` file via the `save_memory` MCP tool. This file is auto-injected into the system prompt at the start of every new session.

| Aspect | Detail |
|--------|--------|
| **Mechanism** | Dual-write: workspace file (source of truth) + SQLite index (searchable) |
| **Storage** | `<workspace>/memory/<agent-aid>/MEMORY.md` (curated) |
| | `<workspace>/memory/<agent-aid>/YYYY-MM-DD.md` (daily append log) |
| **Injection** | System prompt prepend: `## Your Memory\n{MEMORY.md content}` |
| **Scope** | Per-agent (INV-07: agent memory is scoped per-agent, not per-team) |
| **Lifetime** | Persistent across container restarts (bind-mounted workspace) |
| **Trigger** | Agent proactively calls `save_memory` for important facts |

**System prompt instruction** (auto-appended):
```
## Memory Management
- When users share personal information, preferences, or important facts, IMMEDIATELY save them using the save_memory tool
- Periodically review the conversation for key context worth preserving
- When the conversation gets long, save a summary of important decisions and facts
- Always check your memory (above) before asking the user to repeat information
```

### Tier 3: Conversation History (task store bridge)

When starting a new session (no SDK session to continue), the agent receives a summary of recent completed tasks as conversation context. This bridges the gap between disconnected sessions.

| Aspect | Detail |
|--------|--------|
| **Mechanism** | Query task store for recent completed tasks by this agent |
| **Format** | `## Recent Conversation History\nUser: {prompt}\nAssistant: {result}\n...` |
| **Limit** | Last 5 completed tasks (configurable) |
| **Injection** | System prompt section, after MEMORY.md, before base instructions |
| **Scope** | Per-agent |

### Tier 4: Semantic Search (recall_memory)

Agents can search their memory index using the `recall_memory` MCP tool. This is the programmatic interface to the memory store.

#### Current Implementation (Light)

| Aspect | Detail |
|--------|--------|
| **Search** | SQLite LIKE-based text matching on memory content |
| **Filters** | agentAid, teamSlug, created_at (since) |
| **Ranking** | Newest first, limit parameter |
| **Performance** | Fast for small memory sets (<1000 entries) |

#### Target Implementation (Future)

Following [OpenClaw's hybrid retrieval model](https://docs.openclaw.ai/concepts/memory):

| Aspect | Detail |
|--------|--------|
| **BM25 keyword search** | SQLite FTS5 extension (30% weight) |
| **Vector similarity** | sqlite-vec extension with embedding vectors (70% weight) |
| **Temporal decay** | 30-day half-life — recent memories ranked higher |
| **Reranking** | Maximal Marginal Relevance (MMR) for diversity |
| **Embedding model** | Local (e.g., all-MiniLM-L6-v2) or provider-based |
| **Index** | HNSW for approximate nearest neighbor on memory embeddings |

---

## Comparison with OpenClaw / NanoClaw

| Feature | OpenClaw | NanoClaw | OpenHive |
|---------|----------|----------|----------|
| Session persistence | JSONL transcript per agent | Per-group session dir | SDK session file + task history |
| Long-term memory | MEMORY.md + vector+BM25 hybrid | Per-group CLAUDE.md | MEMORY.md + SQLite index |
| Semantic search | Vector+BM25+MMR+temporal decay | None | Light (LIKE) → Full (FTS5+vector) |
| Pre-compaction flush | Silent hidden agent turn | N/A | System prompt instruction |
| Memory scope | Per-agent | Per-group | Per-agent (INV-07) |
| Cross-session bridge | Session store + memory search | SQLite message log | Task history summary |
| Memory file format | Markdown (curated + daily) | CLAUDE.md (single file) | Markdown (curated + daily) |
| Dual-write | File + search index | File + SQLite | File + SQLite |

---

## Memory Flow

```
User sends message via CLI/Discord
    │
    ├─ Existing session? ──YES──→ Resume SDK session (Tier 1)
    │                              Full conversation context preserved
    │
    └─ New session? ──────────→ Build contextual system prompt:
                                   1. Read MEMORY.md (Tier 2)
                                   2. Query last 5 tasks (Tier 3)
                                   3. Append memory management instructions
                                   4. Start fresh SDK query
    │
    ↓
Agent processes message
    │
    ├─ User shares important info → Agent calls save_memory (Tier 2)
    ├─ Agent needs past context  → Agent calls recall_memory (Tier 4)
    └─ Long conversation         → Agent proactively saves summary
    │
    ↓
Task completes → stored in task store (Tier 3 source)
```

---

## MCP Tools

### save_memory

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `content` | string | yes | Memory content to save |
| `memory_type` | enum | yes | `curated` (overwrites MEMORY.md) or `daily` (appends to daily log) |

**Dual-write pattern (AC-L6-06):**
1. Write to workspace file first (source of truth)
2. Write to SQLite `agent_memories` table (search index)
3. If SQLite write fails, queued for retry on reconnection

### recall_memory

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | yes | Search query |
| `limit` | number | no | Max results (default: 10) |
| `since` | number | no | Timestamp filter (epoch ms) |

**Returns:** Array of `MemoryEntry` objects with `id`, `content`, `memory_type`, `created_at`.

---

## Database Schema

```sql
CREATE TABLE agent_memories (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  agent_aid TEXT NOT NULL,
  team_slug TEXT NOT NULL,
  content TEXT NOT NULL,
  memory_type TEXT NOT NULL CHECK(memory_type IN ('curated', 'daily')),
  created_at INTEGER NOT NULL,
  deleted_at INTEGER  -- soft delete
);

CREATE INDEX idx_memories_agent ON agent_memories(agent_aid);
CREATE INDEX idx_memories_team ON agent_memories(team_slug);
CREATE INDEX idx_memories_created ON agent_memories(created_at);
```

**Future:** Add FTS5 virtual table for BM25 search, vector column via sqlite-vec.

---

## ADR: Application-Level Memory (not SDK Sessions)

**Decision:** Build conversation continuity at the application level using MEMORY.md injection + task history + system prompt instructions.

**Context:** The Claude Agent SDK's `sessionId` parameter provides session resumption, but it only works reliably with native Anthropic models. Non-Anthropic providers (MiniMax, proxy endpoints) may not support it. OpenClaw and NanoClaw both build memory at the application level for the same reason.

**Consequences:**
- Provider-agnostic: works with any Anthropic-compatible API
- Survives container restarts (workspace is bind-mounted)
- Agent controls what to remember (via save_memory), not everything is saved
- Requires system prompt overhead (~500-2000 tokens for memory injection)
- No automatic pre-compaction flush (relies on system prompt instruction instead)

---

## Configuration

Memory behavior is controlled by:

| Setting | Location | Default |
|---------|----------|---------|
| Memory directory | `<workspace>/memory/<agent-aid>/` | Auto-created on first save |
| History depth | Executor code | 5 recent tasks |
| Memory injection | Executor system prompt | Always on |
| Save instruction | Executor system prompt | Always on |
| recall_memory limit | Tool default | 10 results |

---

## Invariants

- **INV-07:** Agent memory is scoped per-agent, not per-team. Agents share a workspace but have separate memory directories.
- **INV-04:** Memory SQLite writes go through root container only. Non-root agents forward via WebSocket.
- **INV-09:** Memory persistence is an invariant (code); memory curation behavior is a policy (skills/system prompt).
