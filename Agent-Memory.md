# OpenHive - Agent Memory

## What Agent Memory Is

Agents persist knowledge across tasks using a two-tier storage system. Memory enables agents to learn from previous interactions, remember user preferences, and build on past work without requiring explicit context from the user each time.

Memory is **agent-scoped**, not team-scoped (see [[Design Rules#inv-07]]). Multiple agents share a team [[Glossary#workspace]], but each agent has its own separate memory directory. This prevents one agent's memories from leaking into another's context.

---

## Two-Tier Storage

Agent memory uses two complementary storage layers:

| Tier | Location | Purpose |
|------|----------|---------|
| **Workspace files** (source of truth) | `<workspace>/memory/<agent-aid>/` | Per-agent directories containing [[Glossary#memorymd]] and dated daily logs. Persist via [[Glossary#bind-mount]]. |
| **SQLite index** (for search/analytics) | `agent_memories` table in root DB | Searchable index enabling cross-team memory queries for reporting and analytics. Root-only writes (see [[Design Rules#inv-04]]). |

The workspace files are the source of truth. The SQLite index is a secondary index that enables search and analytics. Both are written simultaneously when an agent calls `save_memory`.

---

## Per-Agent Directory Structure

Each agent's memory lives in a dedicated subdirectory under the workspace's `memory/` folder, identified by the agent's [[Glossary#aid]]:

```
<workspace>/memory/
  aid-emailbot-abc12345/
    MEMORY.md            # curated long-term memory
    2026-03-07.md        # daily log (append-only)
    2026-03-06.md        # previous daily log
  aid-socialbot-def67890/
    MEMORY.md
    2026-03-07.md
```

| File | Type | Description |
|------|------|-------------|
| `MEMORY.md` | Curated | Agent's curated long-term memory. Overwritten (not appended) when the agent calls `save_memory` with `memory_type: 'curated'`. |
| `YYYY-MM-DD.md` | Daily log | Append-only daily log entries. New entries are appended when the agent calls `save_memory` with `memory_type: 'daily'`. |

---

## MEMORY.md Injection

On task start, the [[Glossary#orchestrator]] prepends the agent's `MEMORY.md` content to the system prompt. This gives the agent context from previous tasks without requiring it to explicitly search:

```
Agent receives new task
  |
  v
Orchestrator reads <workspace>/memory/<agent-aid>/MEMORY.md
  |
  v
Content prepended to agent's system prompt
  |
  v
Agent begins task execution with full memory context
```

This injection is automatic -- agents do not need to call `recall_memory` to access their curated memories. The curated memory serves as a persistent "briefing" that the agent receives at the start of every task.

---

## Built-in Tools

Two built-in tools manage agent memory (see [[Built-in Tools]] for the complete tool reference):

### `save_memory`

Writes to the agent's memory files and indexes in SQLite.

| Parameter | Type | Description |
|-----------|------|-------------|
| `content` | string | Memory content to save |
| `memory_type` | `'curated'` or `'daily'` | Target file: MEMORY.md (overwrite) or daily log (append) |

**Timeout:** 60s (mutating tier, see [[Design Rules#con-10]])

### `recall_memory`

Searches the agent's memory files and the SQLite memory store.

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Search query (keyword-based) |
| `limit` | number | Optional: max results to return |
| `since` | Date | Optional: only return memories after this date |

**Timeout:** 10s (query tier)

---

## Memory Lifecycle

```
Agent executes task
  |
  v
Agent calls save_memory (learned pattern, user preference, etc.)
  |
  v
Written to workspace file + SQLite index
  |
  v
Persists across container restarts (bind-mount)
  |
  v
Next task: orchestrator loads MEMORY.md into agent context
```

The lifecycle is designed so that agents naturally accumulate knowledge over time. Curated memories (`MEMORY.md`) represent the agent's distilled understanding, while daily logs provide a chronological record of specific interactions.

---

## Deletion Behavior

Memory deletion follows the team and agent deletion cascades:

| Action | Workspace Files | SQLite Records |
|--------|----------------|----------------|
| `delete_team` | Workspace `rm -rf` cascade deletes all agent memory files | All agent memories for the team are **soft-deleted** (`deleted_at` set) |
| `delete_agent` | Agent's `memory/<agent-aid>/` directory removed | Agent's memories are **soft-deleted** |
| Purge cycle | N/A | Soft-deleted entries permanently removed after **30 days** via `purgeDeleted()` |

The 30-day retention period for soft-deleted SQLite entries allows recovery if a deletion was accidental, and provides time for any analytics or reporting that references historical memory data.

---

## See Also

- [[Configuration Schemas#memory-workspace]] -- workspace memory directory structure
- [[Core Interfaces#memorystore]] -- SQLite memory store interface (`save`, `search`, `getByAgent`, `softDeleteByAgent`, `softDeleteByTeam`, `purgeDeleted`)
- [[Architecture Decisions#decision-73]] -- per-agent memory scoping decision
- [[Design Rules#inv-07]] -- invariant: per-agent memory
