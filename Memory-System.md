# Memory System

Each team has persistent memory stored in `.run/teams/{name}/memory/`. Only `MEMORY.md` is auto-injected into the system prompt via `memory-loader.ts:buildMemorySection()`; other memory files are read on demand through the `memory_search` tool or direct file access. Memory is filesystem-based, per-team isolated, and survives session restarts.

> For team configuration and provider profiles, see [[Team-Configuration]]. For persistence and crash recovery, see [[Durability-Recovery]]. For the architectural decision behind this system, see [[Architecture-Decisions#ADR-28]].

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Search Pipeline](#search-pipeline)
- [Schema](#schema)
- [Tool Specification](#tool-specification)
- [Configuration](#configuration)
- [Embedding Provider Integration](#embedding-provider-integration)
- [Graceful Degradation](#graceful-degradation)
- [Security and Isolation](#security-and-isolation)
- [Edge Cases](#edge-cases)

---

## Architecture Overview

The memory system has two layers: a **filesystem source of truth** and a **SQLite search index**. The filesystem stores raw memory files; the search index stores chunked, indexed copies for retrieval. `MEMORY.md` is injected into every prompt. All other memory is accessed through the `memory_search` tool.

```mermaid
graph TB
    sessionHandler["Session Handler"]
    promptBuilder["Prompt Builder<br/>(prompt-builder.ts)"]
    memoryLoader["Memory Loader<br/>(memory-loader.ts)"]
    memoryStore["Memory Store<br/>(memory-store.ts)"]
    memoryDir[".run/teams/{name}/memory/"]
    memorySearch["memory_search Tool"]
    memoryIndex["Memory Index<br/>(SQLite FTS5 + embeddings)"]
    embeddingProvider["Embedding Provider<br/>(providers.yaml profile)"]

    sessionHandler --> promptBuilder
    promptBuilder --> memoryLoader
    memoryLoader --> memoryStore
    memoryStore --> memoryDir
    memorySearch --> memoryIndex
    memoryIndex --> memoryDir
    embeddingProvider --> memoryIndex
```

**Filesystem layer** (`memory-store.ts:55 lines`): The `IMemoryStore` interface (`interfaces.ts:101-105`) exposes three methods — `readFile`, `writeFile`, `listFiles` — backed by direct filesystem operations. Path traversal is prevented by slug validation (`SLUG_RE`).

**Search layer**: The `memory_search` tool queries a SQLite index built from the filesystem contents. The index supports two search strategies — FTS5 keyword search (always available) and vector similarity search (requires an OpenAI-compatible embedding provider). See [Search Pipeline](#search-pipeline).

---

## Search Pipeline

The `memory_search` tool retrieves relevant memory fragments using two retrieval paths that run in parallel:

1. **Vector similarity search** — embeds the query via a configured provider and finds memory chunks by cosine similarity against pre-indexed embeddings.
2. **FTS5 keyword search** — full-text search with BM25 scoring. No embeddings required. Tokenized query matched against memory chunk content.

Results from both paths are merged with configurable weights (default 0.7 vector + 0.3 keyword), then refined through temporal decay and diversity re-ranking.

### Search Flow

```mermaid
graph TB
    memorySearchTool["memory_search(query)"] --> checkProvider{"Embedding provider<br/>available?"}
    checkProvider -->|Yes| embeddingPath["Embed query → cosine similarity"]
    checkProvider -->|No| keywordPath["FTS5 keyword search"]
    embeddingPath --> hybridMerge["Hybrid merge<br/>(0.7 vector + 0.3 keyword)"]
    keywordPath --> hybridMerge
    hybridMerge --> temporalDecay["Temporal decay"]
    temporalDecay --> mmrRerank["MMR re-ranking"]
    mmrRerank --> results["Top-k results"]
```

### Hybrid Merge

When both paths produce results, scores are combined:

- **Vector score**: Cosine similarity (0–1) between the query embedding and each chunk embedding.
- **Keyword score**: BM25 rank normalized to 0–1.
- **Combined**: `0.7 × vector_score + 0.3 × keyword_score` (weights configurable).

### Temporal Decay

An exponential decay function reduces scores for older content:

- **Half-life**: 30 days (default). A memory chunk last modified 30 days ago has its score multiplied by 0.5.
- **Evergreen files**: Files listed in the team's evergreen configuration are exempt from decay.

### MMR Re-ranking

Maximal Marginal Relevance prevents redundant results:

- **Lambda**: 0.7 (balances relevance vs. diversity).
- **Similarity metric**: Jaccard similarity between chunk token sets.
- After scoring, results are iteratively selected to maximize diversity among the top-k.

### Anthropic Provider Limitation

The `@ai-sdk/anthropic` package declares `textEmbeddingModel(): never` — Anthropic models do not support embeddings. When `memory.embedding_provider_profile` references an Anthropic profile, the system falls back to keyword-only search. Only OpenAI-compatible providers (`@ai-sdk/openai`) expose the `embeddingModel()` function (`provider-registry.ts:33-35`).

---

## Schema

### IMemoryStore Interface

The memory store interface (`interfaces.ts:101-105`) provides three filesystem operations:

| Method | Parameters | Returns |
|--------|-----------|---------|
| `readFile` | `teamName: string, filename: string` | `string \| undefined` |
| `writeFile` | `teamName: string, filename: string, content: string` | `void` |
| `listFiles` | `teamName: string` | `string[]` |

The implementation (`memory-store.ts:14-54`) is backed by direct filesystem operations. The constructor takes a `baseDir` pointing to `.run/teams/`. Path traversal is prevented by SLUG_RE validation on team names and filename checks that block `..`, `/`, and `\`.

### Memory File Layout

| File | Injection | Purpose |
|------|-----------|---------|
| `MEMORY.md` | Auto-injected every session | Team's persistent memory |
| `init-context.md` | Read on demand | Setup instructions from `spawn_team` |
| `.bootstrapped` | Not injected | Idempotency marker for bootstrap |
| Other `.md` files | Read on demand | Team-created notes and knowledge |

### Prompt Assembly

The memory section is assembled by `buildMemorySection()` (`memory-loader.ts:22-33`), which reads only `MEMORY.md`. This is injected into the dynamic suffix of the system prompt alongside rules, skills, and conversation history via `prompt-builder.ts`.

Only `MEMORY.md` is auto-injected — no fallbacks. If the file is missing, the memory section is empty. Corrupt memory files are silently skipped (fail-open). A warning is logged if memory content exceeds 12,000 characters.

### Search Index Tables

The SQLite search index adds four tables alongside the existing 8-table schema (`schema.ts`):

| Table | Purpose |
|-------|---------|
| `memory_files` | Tracks indexed files with content hash and last-modified timestamp |
| `memory_chunks` | Stores chunked content (~400 tokens, 80-token overlap at paragraph boundaries) |
| `memory_chunks_fts` | FTS5 virtual table for keyword search over chunk content |
| `embedding_cache` | Stores embedding vectors keyed by content hash to avoid redundant API calls |

---

## Tool Specification

The `memory_search` tool is an inline AI SDK `tool()` definition following the same pattern as organization tools (see [[Organization-Tools]]).

| Tool | Purpose | Enforcement |
|------|---------|-------------|
| `memory_search(query, max_results?)` | Search team memory using embedding similarity or keyword fallback. Returns top-k results with file path, text snippet, and relevance score. | Scoped to caller's own team. Results only from `.run/teams/{caller}/memory/`. |

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | `string` | required | Natural language search query |
| `max_results` | `number` | `5` | Maximum number of results to return |

**Return shape:**

```typescript
{
  results: Array<{
    path: string;       // relative path within memory directory
    snippet: string;    // matching text fragment (~400 tokens)
    score: number;      // combined relevance score (0–1)
    source: "hybrid" | "keyword";  // which search path produced this result
  }>;
  search_mode: "hybrid" | "keyword_only";  // whether embeddings were available
}
```

Standard file tools (`Read`, `Write`, `Edit`) also access memory files directly. These are standard SDK tools, not memory-specific — isolation is enforced by the team's `cwd` boundary (`.run/teams/{name}/`).

---

## Configuration

The embedding provider is configured through the team's `config.yaml` with a reference to a profile in `providers.yaml`.

**Config key:** `memory.embedding_provider_profile` — references a profile name from `/data/config/providers.yaml`. The profile owns the embedding model — there is no separate `embedding_model` key in config.yaml.

```yaml
# .run/teams/operations/config.yaml
name: operations
provider_profile: default
memory:
  embedding_provider_profile: openai-embed   # references providers.yaml profile
```

```yaml
# /data/config/providers.yaml
profiles:
  default:
    type: api
    provider: anthropic
    api_key: sk-ant-...
    model: claude-sonnet-4-6-20250514
  openai-embed:
    type: api
    provider: openai
    api_key: sk-...
    model: text-embedding-3-small   # profile owns the model
```

The profile's `model` field (`validation.ts:38-46` ProviderProfileSchema) determines which embedding model is used. No additional configuration is needed — the profile encapsulates provider, API key, and model.

### Failure Modes

| Failure | Behavior | Recovery |
|---------|----------|----------|
| Profile name not found in providers.yaml | Startup validation warning | Falls back to keyword-only search |
| Profile references Anthropic provider | `textEmbeddingModel()` returns `never` at runtime | Falls back to keyword-only search with log warning |
| API key invalid or expired | Embedding API call fails | Falls back to keyword-only search with error log |

---

## Embedding Provider Integration

Only OpenAI-compatible providers support embeddings. The `@ai-sdk/openai` package exposes `textEmbeddingModel()` (`provider-registry.ts:33-35`), while the `@ai-sdk/anthropic` package declares this method as returning `never`. The AI SDK's `embedMany()` function is used for batch embedding during indexing.

The provider profile referenced by `memory.embedding_provider_profile` must use `provider: openai` in `providers.yaml`. Any profile using `provider: anthropic` will trigger a graceful fallback to keyword-only search.

Supported embedding models (via OpenAI-compatible providers):
- `text-embedding-3-small` (1536 dimensions, recommended default)
- `text-embedding-3-large` (3072 dimensions, higher quality)
- `text-embedding-ada-002` (1536 dimensions, legacy)

---

## Graceful Degradation

The memory system is designed to degrade gracefully — search always returns results, even when components fail.

| Failure | Behavior | Recovery |
|---------|----------|----------|
| No embedding profile configured | Keyword-only search, startup log info | Configure `memory.embedding_provider_profile` |
| Embedding API unreachable | Fallback to keyword search + warning log | Check API connectivity |
| Corrupt `MEMORY.md` | Silently skipped (fail-open) | Fix or recreate the file |
| Memory directory missing | Empty string returned, team starts fresh | Directory created on first write |
| Memory exceeds 12,000 chars | Warning logged, no hard cap enforced | Split into multiple files |

The principle is **fail-open for reads, fail-loud for writes**. A corrupt memory file does not crash the session — the team continues without that memory. But a failed write operation is surfaced to the agent so it can retry or escalate.

---

## Security and Isolation

Memory is isolated per-team. Each team can only access its own memory directory, and `memory_search` enforces this boundary.

- **Per-team isolation**: The `MemoryStore` validates team names and blocks path traversal in filenames (`memory-store.ts:43-53`). A team cannot read or write another team's memory.
- **Search boundaries**: The `memory_search` tool only returns results from the calling team's memory directory. Cross-team memory access is not possible through search.
- **API key management**: Embedding provider API keys are centrally managed in `providers.yaml` by the system administrator, not configured per-team.
- **Credential redaction**: Memory file contents pass through the credential scrubber, which redacts sensitive values from logs and tool outputs.

---

## Edge Cases

- **Large memory files**: A warning is logged at 12,000 characters but no hard cap is enforced. Teams manage their own memory size.
- **Concurrent writes**: Last-write-wins semantics. No file locking is applied — if two sessions write to the same memory file simultaneously, the last write persists.
- **Bootstrap marker**: The `.bootstrapped` file in the memory directory prevents re-initialization on crash recovery (see [[Durability-Recovery]]).
- **Empty memory directory**: A newly spawned team starts with no memory. `MEMORY.md` is typically created during the team's bootstrap phase.
- **Team deletion**: The memory directory is removed along with the team's entire `.run/teams/{name}/` directory. This is irreversible — see [[Architecture-Decisions#ADR-28]].
