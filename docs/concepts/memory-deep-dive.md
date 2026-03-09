---
title: "Memory Deep Dive"
summary: "Comprehensive guide to how OpenClaw's memory system works — storage, retrieval, indexing, and configuration"
read_when:
  - You want a full understanding of how OpenClaw memory works
  - You are new to OpenClaw and want to learn about the memory feature
  - You need to configure or troubleshoot memory search
---

# Memory Deep Dive

This document provides a comprehensive explanation of the **memories** feature
in OpenClaw — from the high-level concept down to storage, indexing, retrieval,
and advanced configuration. It is written for readers who may not be familiar
with the OpenClaw project.

---

## What is OpenClaw?

OpenClaw is an AI assistant platform that lets you run a personal AI **agent**
(a long-running bot) across multiple messaging channels — Telegram, Discord,
Slack, Signal, iMessage, WhatsApp, and more. The agent processes your messages,
remembers context, and can take actions on your behalf.

A few terms used throughout this document:

| Term | Meaning |
| --- | --- |
| **Agent** | A configured AI persona that handles conversations. You can run multiple agents, but most setups use a single "main" agent. |
| **Gateway** | The background process that routes messages between channels and the agent. |
| **Session** | A single conversation thread (e.g. a DM on Telegram, a Discord channel). Sessions track message history and token counts. |
| **Workspace** | The agent's working directory on disk (default `~/.openclaw/workspace`). This is where memory files live. |
| **Compaction** | When a session's context grows too large for the LLM's context window, OpenClaw summarizes older messages to free up space. |
| **Plugin** | An extension module. Memory is provided by the `memory-core` plugin (enabled by default). |

---

## Overview: What Are Memories?

Memories are **plain Markdown files stored on disk** that serve as the agent's
persistent, long-term knowledge. They are the **source of truth** — the AI model
only "remembers" what has been explicitly written to these files. When the
conversation context is compacted or a new session starts, anything not saved to
a memory file is lost.

This design is intentional: it gives you full visibility and control over what
your agent knows. You can read, edit, or delete memory files with any text
editor.

---

## Memory File Layout

All memory files live inside the agent's **workspace** (default:
`~/.openclaw/workspace`). There are two layers:

### 1. Daily Logs — `memory/YYYY-MM-DD.md`

These are **append-only** daily note files. Each day gets its own file (e.g.
`memory/2026-03-09.md`). They capture running context: what happened today, what
was discussed, tasks completed, etc.

- **Read at session start**: today's and yesterday's logs are automatically
  available.
- **Append-only**: new entries are added to the end; existing content is never
  overwritten.
- **Subject to temporal decay**: older daily logs naturally rank lower in search
  results (see [Temporal Decay](#temporal-decay-recency-boost) below).

### 2. Curated Long-Term Memory — `MEMORY.md`

A single file at the workspace root for **durable facts**: user preferences,
important decisions, reference information, and anything that should persist
indefinitely.

- **Only loaded in private sessions** (direct messages), never in group chats or
  channels — this prevents leaking personal context into shared spaces.
- **Never decayed**: unlike daily logs, `MEMORY.md` always retains its full
  search ranking.

### 3. Optional Reference Files — `memory/*.md`

You can create additional evergreen Markdown files inside the `memory/`
directory (e.g. `memory/projects.md`, `memory/network.md`). These are indexed
alongside daily logs but are not subject to temporal decay.

### Example directory tree

```
~/.openclaw/workspace/
├── MEMORY.md                   # Curated long-term facts
└── memory/
    ├── 2026-03-08.md           # Yesterday's daily log
    ├── 2026-03-09.md           # Today's daily log
    ├── projects.md             # Evergreen reference: active projects
    └── network.md              # Evergreen reference: home network details
```

---

## How Memories Are Created

### Explicit writes by the agent

During a conversation, the agent can write to memory files using its workspace
file-write capabilities. Best practices:

- **Day-to-day context** → append to `memory/YYYY-MM-DD.md`
- **Durable facts and decisions** → write to `MEMORY.md`
- If a user says **"remember this"**, the agent writes it to disk immediately.
- The agent always **appends** to daily log files and never overwrites existing
  entries.

### Automatic memory flush (pre-compaction)

When a session is close to hitting its context limit (triggering compaction),
OpenClaw automatically injects a **silent turn** that reminds the agent to save
any important information to disk before the context is summarized and older
messages are lost.

This happens transparently — the user never sees this turn. The agent either
writes to memory and responds with a silent `NO_REPLY` token, or simply replies
`NO_REPLY` if there is nothing worth saving.

Key details:

- **Trigger**: fires when estimated session tokens cross
  `contextWindow - reserveTokensFloor - softThresholdTokens` (default:
  4,000 tokens before the compaction reserve).
- **One flush per compaction cycle**: tracked in `sessions.json` to prevent
  duplicate flushes.
- **Skipped for read-only sessions**: if the workspace is not writable, the
  flush is skipped.

### User-initiated

You can always ask the agent directly: *"Remember that my deployment key is
stored in 1Password"* or *"Save this decision to memory."* The agent knows to
write it to the appropriate file.

---

## How Memories Are Retrieved

The agent has two tools for accessing memory:

### `memory_search` — Semantic Recall

This is the primary retrieval tool. It performs a **semantic search** over all
indexed memory files, returning the most relevant snippets even when the wording
differs from the original text.

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `query` | string (required) | The search query |
| `maxResults` | number (optional) | Maximum number of results to return |
| `minScore` | number (optional) | Minimum relevance score threshold |

**Returns** an array of results, each containing:

- `path` — the file path (e.g. `memory/2026-03-09.md`)
- `startLine` / `endLine` — line range of the matching snippet
- `score` — relevance score (0 to 1)
- `snippet` — the matched text (~700 characters max)
- `source` — either `"memory"` or `"sessions"` (if session indexing is enabled)
- `citation` — optional source reference (e.g. `memory/2026-03-09.md#L5-L12`)

### `memory_get` — Targeted Read

After finding relevant snippets via `memory_search`, the agent uses
`memory_get` to read specific lines from a memory file. This keeps context usage
small — the agent only pulls the exact lines it needs.

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `path` | string (required) | Workspace-relative file path |
| `from` | number (optional) | Starting line number |
| `lines` | number (optional) | Number of lines to read |

**Graceful degradation**: if a file does not exist (e.g. today's daily log
before anything has been written), `memory_get` returns `{ text: "", path }`
instead of throwing an error.

### When does the agent search memory?

The agent is instructed via its system prompt to **always search memory before
answering** questions about prior work, decisions, dates, people, preferences,
or to-do items. This is described as a "mandatory recall step" in the tool
definition.

---

## Indexing: How Search Works Under the Hood

### Chunking

Memory files are split into **chunks** of approximately 400 tokens each, with an
80-token overlap between adjacent chunks. This ensures that relevant context
near chunk boundaries is not lost.

### Embedding

Each chunk is converted to a **vector embedding** — a numerical representation
that captures its semantic meaning. When you search, your query is also embedded,
and the system finds chunks whose embeddings are most similar (cosine
similarity).

### Storage

The index is stored in a per-agent **SQLite database** at
`~/.openclaw/memory/<agentId>.sqlite`. It contains:

- **`files`** table — tracked files with hashes and modification times
- **`chunks`** table — text chunks with their embeddings
- **`chunks_fts`** table — full-text search index (FTS5) for keyword matching
- **`chunks_vec`** table — vector index (sqlite-vec) for fast similarity search
- **`embedding_cache`** table — cache of computed embeddings to avoid
  re-embedding unchanged text

### Automatic sync

A file watcher monitors `MEMORY.md` and the `memory/` directory. When changes
are detected (debounced by 1.5 seconds), the index is marked dirty. Sync runs
asynchronously at session start, on search, or on a configurable interval.

If the embedding provider or model changes, the entire index is automatically
rebuilt.

---

## Embedding Providers

OpenClaw needs an embedding provider to convert text chunks into vectors. It
supports multiple providers and auto-selects in this priority order:

1. **Local** — if a local model path is configured (uses `node-llama-cpp` with
   GGUF models, runs entirely on your machine)
2. **OpenAI** — if an OpenAI API key is available
3. **Gemini** — if a Google Gemini API key is available
4. **Voyage** — if a Voyage AI API key is available
5. **Mistral** — if a Mistral API key is available
6. **Ollama** — supported but not auto-selected (must be explicitly configured)

If no provider can be resolved, memory search stays disabled until one is
configured.

### Fallback behavior

If the primary provider fails at runtime, OpenClaw can fall back to a configured
alternative (e.g. `memorySearch.fallback = "openai"`). Set
`memorySearch.fallback = "none"` to disable fallback entirely.

---

## Hybrid Search: Vectors + Keywords

By default, OpenClaw uses **hybrid search** that combines two retrieval
strategies:

### Vector search (semantic)

Great at understanding meaning even when wording differs:

- *"Mac Studio gateway host"* matches *"the machine running the gateway"*
- *"debounce file updates"* matches *"avoid indexing on every write"*

### BM25 keyword search (exact tokens)

Strong at matching specific identifiers and code symbols:

- Commit hashes (`a828e60`)
- Config keys (`memorySearch.query.hybrid`)
- Error messages (`"sqlite-vec unavailable"`)

### How results are merged

1. Both engines retrieve a candidate pool (top `maxResults × candidateMultiplier`
   results each).
2. BM25 ranks are converted to a 0–1 score:
   `textScore = 1 / (1 + max(0, bm25Rank))`.
3. Candidates are unioned by chunk ID and scored:
   `finalScore = vectorWeight × vectorScore + textWeight × textScore`.
4. Weights are normalized to sum to 1.0 (default: 70% vector, 30% keyword).

If either engine is unavailable, the other runs alone — no hard failure.

---

## Post-Processing Pipeline

After the initial search, two optional stages refine results:

```
Vector + Keyword → Weighted Merge → Temporal Decay → Sort → MMR → Top-K Results
```

### Temporal Decay (recency boost)

Applies an exponential decay to scores based on age, so recent memories
naturally rank higher:

```
decayedScore = score × e^(-λ × ageInDays)
```

where `λ = ln(2) / halfLifeDays` (default half-life: 30 days).

| Age | Score retention |
| --- | --- |
| Today | 100% |
| 7 days | ~84% |
| 30 days | 50% |
| 90 days | 12.5% |
| 180 days | ~1.6% |

**Evergreen files** (`MEMORY.md`, non-dated files in `memory/`) are **never
decayed** — they contain durable reference information that should always rank
normally.

### MMR (Maximal Marginal Relevance)

Reduces redundant, near-duplicate results by balancing relevance with diversity.
For example, if five daily logs all mention the same router configuration, MMR
ensures the top results cover *different* aspects instead of repeating the same
information.

The `lambda` parameter controls the trade-off (default: 0.7):

- `1.0` = pure relevance (no diversity penalty)
- `0.0` = maximum diversity (ignores relevance)

---

## CLI Commands

OpenClaw provides a `memory` subcommand for managing the memory index from the
terminal:

### `openclaw memory status`

Show the current state of the memory index — provider, model, file/chunk counts,
whether the index is dirty, and more.

```bash
openclaw memory status          # Basic status
openclaw memory status --deep   # Probe embedding provider availability
openclaw memory status --json   # Machine-readable JSON output
openclaw memory status --agent main  # Scope to a specific agent
```

### `openclaw memory index`

Manually trigger a reindex of memory files.

```bash
openclaw memory index           # Reindex if dirty
openclaw memory index --force   # Force full reindex
openclaw memory index --verbose # Detailed logging
```

### `openclaw memory search`

Search memory from the command line (useful for debugging or quick lookups).

```bash
openclaw memory search "deployment key"
openclaw memory search --query "meeting notes" --max-results 10
openclaw memory search "router config" --json
```

---

## Configuration Reference

All memory configuration lives under `agents.defaults` in the OpenClaw config
file.

### Basic memory search setup

```json5
{
  agents: {
    defaults: {
      memorySearch: {
        // Embedding provider: "openai", "gemini", "voyage", "mistral",
        // "ollama", "local", or auto-detected
        provider: "openai",
        model: "text-embedding-3-small",

        // Fallback if primary provider fails
        fallback: "gemini",

        // Extra paths to index (outside the default workspace layout)
        extraPaths: ["../team-docs", "/srv/shared-notes"],

        // Hybrid search tuning
        query: {
          hybrid: {
            enabled: true,
            vectorWeight: 0.7,
            textWeight: 0.3,
            candidateMultiplier: 4,
            mmr: { enabled: false, lambda: 0.7 },
            temporalDecay: { enabled: false, halfLifeDays: 30 },
          },
        },

        // Embedding cache
        cache: { enabled: true, maxEntries: 50000 },

        // Session transcript indexing (experimental)
        experimental: { sessionMemory: false },
        sources: ["memory"],  // add "sessions" to include transcripts

        // Remote provider options (API key, custom endpoint, batch indexing)
        remote: {
          apiKey: "YOUR_API_KEY",
          baseUrl: "https://api.openai.com/v1/",  // or custom endpoint
          headers: {},
          batch: { enabled: false, concurrency: 2 },
        },

        // Local embedding options
        local: {
          modelPath: "hf:ggml-org/embeddinggemma-300m-qat-q8_0-GGUF/...",
        },
      },
    },
  },
}
```

### Memory flush (pre-compaction) settings

```json5
{
  agents: {
    defaults: {
      compaction: {
        reserveTokensFloor: 20000,
        memoryFlush: {
          enabled: true,
          softThresholdTokens: 4000,
          prompt: "Store durable memories now...",
          systemPrompt: "Session nearing compaction...",
        },
      },
    },
  },
}
```

### Citations

Control whether search results include source references:

```json5
{
  memory: {
    citations: "auto",  // "auto" | "on" | "off"
    // auto: show in DMs, suppress in groups/channels
  },
}
```

---

## QMD Backend (Experimental)

As an alternative to the built-in SQLite indexer, OpenClaw can use
[QMD](https://github.com/tobi/qmd) — a local-first search sidecar that
combines BM25, vectors, and reranking.

Key differences from the builtin backend:

- **Separate process**: runs as a sidecar via the `qmd` CLI binary.
- **Richer retrieval**: supports query expansion and neural reranking.
- **Fully local**: runs via Bun + `node-llama-cpp`, auto-downloads GGUF models.
- **Auto-fallback**: if QMD fails, OpenClaw falls back to the builtin SQLite
  manager automatically.

Enable it with:

```json5
{
  memory: {
    backend: "qmd",
    qmd: {
      searchMode: "search",  // "search", "vsearch", or "query"
      update: { interval: "5m" },
      limits: { maxResults: 6, timeoutMs: 4000 },
    },
  },
}
```

---

## Session Memory (Experimental)

Optionally, OpenClaw can index **session transcripts** (past conversations) and
surface them via `memory_search`. This means the agent can recall things from
previous conversations even if they were never explicitly saved to a memory
file.

```json5
{
  agents: {
    defaults: {
      memorySearch: {
        experimental: { sessionMemory: true },
        sources: ["memory", "sessions"],
      },
    },
  },
}
```

Notes:

- Session logs live at `~/.openclaw/agents/<agentId>/sessions/*.jsonl`.
- Indexing is **asynchronous** and uses delta thresholds (default: ~100 KB or 50
  messages) before triggering a sync.
- Results from sessions are tagged with `source: "sessions"` to distinguish them
  from explicit memory files.
- Isolated per agent — only that agent's own session logs are indexed.

---

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                     Agent Conversation                       │
│                                                              │
│  User: "What was Rod's new standup time?"                    │
│                                                              │
│  Agent internally calls:                                     │
│    memory_search({ query: "Rod standup time" })              │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────────────────────────────────────────────┐     │
│  │              Memory Search Manager                  │     │
│  │                                                     │     │
│  │  1. Embed query via provider (OpenAI/local/etc.)    │     │
│  │  2. Vector search (cosine similarity)               │     │
│  │  3. BM25 keyword search (FTS5)                      │     │
│  │  4. Merge + weight results                          │     │
│  │  5. Apply temporal decay (if enabled)               │     │
│  │  6. Apply MMR diversity (if enabled)                │     │
│  │  7. Return top-K snippets                           │     │
│  └──────────────┬──────────────────────────────────────┘     │
│                 │                                            │
│                 ▼                                            │
│  ┌─────────────────────────────────────────────────────┐     │
│  │         SQLite Index (per-agent)                    │     │
│  │  ~/.openclaw/memory/<agentId>.sqlite                │     │
│  │                                                     │     │
│  │  files │ chunks │ chunks_fts │ chunks_vec │ cache   │     │
│  └──────────────┬──────────────────────────────────────┘     │
│                 │ indexes                                     │
│                 ▼                                            │
│  ┌─────────────────────────────────────────────────────┐     │
│  │         Workspace (Markdown files)                  │     │
│  │  ~/.openclaw/workspace/                             │     │
│  │                                                     │     │
│  │  MEMORY.md              (curated long-term facts)   │     │
│  │  memory/2026-03-09.md   (today's daily log)         │     │
│  │  memory/2026-03-08.md   (yesterday's daily log)     │     │
│  │  memory/projects.md     (evergreen reference)       │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                              │
│  Agent receives snippets, optionally calls:                  │
│    memory_get({ path: "memory/2026-03-09.md", from: 5 })    │
│                                                              │
│  Agent: "Rod's standup moved to 14:15."                      │
└──────────────────────────────────────────────────────────────┘
```

---

## Key Design Decisions

1. **Markdown as source of truth**: Memory is plain text, not a black-box
   database. Users can inspect, edit, and version-control their agent's
   knowledge.

2. **Append-only daily logs**: Prevents accidental data loss. The agent never
   overwrites previous entries in daily files.

3. **Separation of daily vs. long-term**: Daily logs capture ephemeral context;
   `MEMORY.md` captures durable facts. This mirrors how human memory works —
   short-term vs. long-term.

4. **Privacy-aware**: `MEMORY.md` is only loaded in private sessions, preventing
   personal context from leaking into group conversations.

5. **Graceful degradation**: If the embedding provider is unavailable, the agent
   still works — it just cannot search memory semantically. Keyword search (BM25)
   may still function independently.

6. **Silent pre-compaction flush**: The automatic memory flush ensures important
   context survives compaction without any user intervention.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `memory_search` returns empty results | Index not built or provider not configured | Run `openclaw memory status --deep` to check; run `openclaw memory index` |
| "memory search unavailable" error | No embedding API key configured | Set an API key for OpenAI/Gemini/etc. or use `provider: "local"` |
| Old memories outrank recent ones | Temporal decay not enabled | Enable `memorySearch.query.hybrid.temporalDecay.enabled = true` |
| Duplicate/redundant results | MMR not enabled | Enable `memorySearch.query.hybrid.mmr.enabled = true` |
| Slow first search | Local model being downloaded | Wait for GGUF download to complete; subsequent searches will be fast |
| Index keeps rebuilding | Provider or model changed | Expected — OpenClaw auto-rebuilds when embedding config changes |
| Memory not persisting across sessions | Agent not writing to disk | Ask the agent to "write this to memory" explicitly |

---

## Further Reading

- [Memory concept guide](/concepts/memory) — concise reference for workspace
  layout and configuration
- [CLI reference: `openclaw memory`](/cli/memory) — full command-line options
- [Agent workspace](/concepts/agent-workspace) — workspace directory structure
- [Session management + compaction](/reference/session-management-compaction) —
  how compaction and memory flush interact
