# Architecture Vision

> Part of [[Phase 0: Research and Vision]]

---

## Overview

Before writing any code, we designed the complete system architecture. This page captures that vision — the deployment model, the processing pipeline, the database schema, and the implementation sequence. Everything here was designed on paper (Feb 6-13, 2026) and validated through prototyping in [[Phase 1: GraphRAG Engine]].

---

## Deployment Model

```
[macOS Host — Apple Silicon]
    │
    ├── Ollama (native, Metal GPU)
    │     ├── qwen2.5:3b           (chat, summarization, entity extraction)
    │     └── nomic-embed-text     (embeddings, 768-dim)
    │           ↑
    │           │ http://host.docker.internal:11434
    │           │
    └── Docker Container (DKIA)
          ├── FastAPI Web Server
          ├── Nightly Processing Pipeline
          ├── Navigator Engine (real-time)
          ├── Storage Layer (SQLite + sqlite-vec)
          └── APScheduler
```

**Why this split?** Ollama runs natively on the host to leverage Apple Silicon's Metal GPU acceleration. Putting it inside Docker would lose GPU access. The DKIA container connects to Ollama over the network via `host.docker.internal:11434`.

**Memory budget (8GB machine):**
- Ollama models: ~2.5GB (chat + embeddings)
- Docker container: ~500MB
- Leaves ~5GB for macOS and applications

---

## The Split-Pane Interface

```
+---------------------------+------------------------------+
| NAVIGATOR (Left, ~40%)   | VISUALIZATION (Right, ~60%)  |
|                           |                              |
| [AI]: Good morning. 47   | [Interactive Knowledge Graph] |
| items processed. 3 new   |                              |
| clusters: RAG advances,  |     ●──────●                |
| Rust in ML, local-first  |    / \    / \               |
| apps.                    |   ●   ●──●   ●              |
|                           |    \ /    \ /               |
| [User]: What's new in    |     ●──────●                |
| RAG research?            |                              |
|                           | [Highlighted: RAG cluster]   |
| [AI]: Three developments |                              |
| overnight... [1] [2] [3] | [Side panel: item detail]    |
|                           |                              |
| [Suggested follow-ups:]  |                              |
| • Compare approaches     |                              |
| • Show temporal evolution |                              |
+---------------------------+------------------------------+
```

The two panes are deeply integrated:
- The Navigator can say "Show in graph" to highlight relevant nodes
- Clicking a node in the graph shows its details and can feed context to the Navigator
- Community clusters in the graph correspond to the topic summaries the Navigator uses

---

## Five-Level Summarization Pipeline

This is a key differentiator. Most products do single-pass summarization. DKIA processes knowledge through five levels, each serving a different purpose:

| Level | When | Input | Output | Purpose |
|-------|------|-------|--------|---------|
| **1. Item Compression** | Overnight | Raw content | 2-3 sentence summary + categories + relevance score | Enable filtering: what's worth keeping? |
| **2. Topic Clustering** | Overnight | All entity embeddings | Community assignments, cluster labels | Enable landscape view: what themes emerged? |
| **3. Landscape Mapping** | Overnight | All items in a cluster | "State of the art" per topic cluster | Enable conversation: "What's the current state of X?" |
| **4. Query Synthesis** | Real-time | User query + retrieved items | Targeted answer with citations | The Navigator: answer with full context |
| **5. Progressive Detail** | Real-time | User follow-up + raw content | High-fidelity deep dive | Drill-down: zoom into specific aspects |

Levels 1-3 are pre-computed overnight. Levels 4-5 happen on-demand during conversation.

The power of this pipeline is **layered compression**: the Navigator doesn't need to scan 200 raw articles. It reads 10-15 community summaries (Level 3), identifies the relevant clusters, retrieves the top items (Levels 4-5), and synthesizes an answer. Each level builds on the previous one.

---

## Five Logical Agents

The system is organized around five agents, each with a distinct responsibility:

| Agent | When | What It Does |
|-------|------|-------------|
| **Collector Agents** | Nightly | One per source type (RSS, HN, arXiv). Fetch raw content into `raw_items`. |
| **Processor Agent** | Nightly | Summarize, extract entities/relationships, generate embeddings, build graph. |
| **Clustering Agent** | Nightly | Load graph into NetworkX, run community detection, compute metrics, generate landscape summaries. |
| **Navigator Agent** | Real-time | Embed query, triple-factor retrieval, synthesize answer, stream response. |
| **Visualization Agent** | Real-time | Serve graph data to the 3D WebGL frontend (`3d-force-graph` + `Three.js`), support interactive exploration. |

---

## Triple-Factor Retrieval

```
final_score = 0.6 × semantic_similarity + 0.2 × temporal_decay + 0.2 × graph_centrality
```

This formula emerged from analyzing how humans evaluate information:
- **Is it about the right thing?** → Semantic similarity (cosine distance between embeddings)
- **Is it current?** → Temporal decay with content-type-aware half-lives
- **Is it important?** → Graph centrality (PageRank — how central is this entity in the knowledge graph?)

No existing product combines all three signals. See [[Triple-Factor Retrieval]] for the validated implementation.

---

## Database Schema

The storage layer uses SQLite for everything — relational data, graph structure, and vector embeddings — with NetworkX as an in-memory computation layer for graph algorithms.

### Why SQLite + sqlite-vec?

- **Zero infrastructure.** No PostgreSQL server, no Neo4j instance, no Redis cache. One file.
- **JOINs across tables.** Vector similarity results join directly with entity metadata, community assignments, and source provenance. No cross-service calls.
- **Sufficient for MVP scale.** Hundreds of entities, thousands of chunks. sqlite-vec handles this easily.
- **Migration path.** If scale demands it later, the abstraction boundary allows swapping to pgvector + PostgreSQL without rewriting retrieval logic.

### Core Tables

```
sources              — Configured content sources (RSS feeds, arXiv queries, etc.)
raw_items            — Fetched content with metadata
processed_items      — Level 1 summaries, categories, relevance scores
entities             — Graph nodes (people, concepts, organizations, technologies)
relationships        — Graph edges with types and weights
item_entities        — Many-to-many: which items mention which entities
topic_clusters       — Community detection results + Level 3 landscape summaries
entity_embeddings    — Vector table (768-dim, sqlite-vec)
chunk_embeddings     — Vector table for long document chunks
conversations        — Chat sessions
chat_messages        — Navigator conversation history with RAG context references
user_preferences     — Configuration and personalization
```

---

## Technology Choices

| Component | Choice | Why This Over Alternatives |
|-----------|--------|--------------------------|
| **Python** | 3.12+ | Best ecosystem for ML/NLP, async support, Ollama SDK |
| **FastAPI** | Web framework | Async, SSE streaming for Navigator, automatic OpenAPI |
| **Jinja2 + HTMX** | Frontend | Server-rendered, minimal JS, instant interactivity |
| **3d-force-graph + Three.js** | 3D WebGL graph visualization | Force-directed physics in 3D space, spherical world map layout, theme-aware rendering, high performance at scale |
| **SQLite + sqlite-vec** | Storage | Zero infra, JOINs across all data types, one file |
| **NetworkX** | Graph algorithms | Mature library, PageRank, centrality, Leiden community detection |
| **Ollama** | LLM runtime | Local inference, Metal GPU, model swapping, no cloud dependency |
| **APScheduler** | Scheduling | In-process cron, lightweight, no external service |
| **trafilatura** | HTML extraction | Best article text extraction from web pages |
| **Docker** | Deployment | Reproducible, portable to target Mac |

---

## Implementation Sequence

The architecture plan defines a 10-step build sequence, where each step produces a verifiable artifact:

| Step | What | Verifiable Output |
|------|------|-------------------|
| 1 | Project scaffolding + Docker | `docker-compose up` starts, health check passes |
| 2 | Database layer | All tables created (relational + graph + vector) |
| 3 | Ollama integration | Chat + embeddings work from inside container |
| 4 | First collector (RSS) | Items appear in `raw_items` from test feed |
| 5 | Processing pipeline (Level 1) | Summaries + embeddings in database |
| 6 | Entity extraction + graph | `entities` + `relationships` tables populated |
| 7 | Community detection (Levels 2-3) | Communities assigned, landscape summaries generated |
| 8 | Navigator (Levels 4-5) | Questions answered with triple-factor retrieval, SSE streaming |
| 9 | Visualization Platform | 3D WebGL graph renders real data, click-to-inspect works |
| 10 | Remaining collectors + scheduler | All 3 source types + overnight automation |

**End-to-end verification:** Configure sources → overnight pipeline runs → morning: open Navigator, ask about topics, explore graph, get guided through the day's knowledge.

---

## MVP Scope

### Included in Phase 1
- 3 source connectors: RSS, Hacker News, arXiv (abstracts only)
- Full processing pipeline through all 5 summarization levels
- Navigator with triple-factor retrieval + SSE streaming
- Visualization Platform with 3d-force-graph (3D WebGL spherical layout)
- APScheduler for overnight automation
- Sources management page

### Deferred to Phase 2+
- Reddit, Email, Twitter/X, Browser bookmark connectors
- Full arXiv PDF extraction
- Content-similarity deduplication (beyond URL-exact)
- User preference learning from feedback
- Audio briefing generation

---

← [[Market Landscape]] | [[Design Explorations]] →
