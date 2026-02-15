# Phase 1: GraphRAG Engine

> **Dates:** February 14 – 15, 2026
> **Status:** Completed
> **Branch:** `feature/graphrag-backend-engine`
> **Artifacts:** 3 Jupyter notebooks implementing the full pipeline

---

## What This Phase Accomplished

We built and validated the entire GraphRAG pipeline — from raw documents to intelligent retrieval — using Jupyter notebooks as a rapid prototyping environment. This is the engine that will power DKIA's overnight processing and morning navigation experience.

By the end of this phase, we had a working system that:
- Fetches **7 documents** from arXiv and the web (with offline fallbacks)
- Extracts **80-150 entities**, **40-80 relationships**, and **30-60 claims** using a local 3B-parameter LLM
- Builds a **directed knowledge graph** with PageRank centrality scores
- Detects **meaningful topic communities** using the Louvain algorithm
- Generates **LLM-powered community summaries** for each cluster
- Tracks **entity-to-chunk provenance** — every entity traces back to the exact text passages it was extracted from
- Renders an **interactive standalone HTML visualization** with Cytoscape.js — click entities to expand their source chunks
- Embeds all entities and chunks into a **vector store** (sqlite-vec)
- Answers questions using **triple-factor retrieval** that combines semantic similarity, temporal relevance, and graph importance

---

## Why GraphRAG?

Traditional RAG (Retrieval-Augmented Generation) works well for pointed questions like *"What did the CEO say about revenue?"* — you embed the query, find similar chunks, and pass them to an LLM.

But it fails completely on **global sensemaking questions** like *"What are the main themes across today's readings?"* or *"How do these topics connect?"* These questions require understanding the **structure** of the knowledge, not just surface-level text similarity.

Microsoft's [GraphRAG paper](https://arxiv.org/abs/2404.16130) (April 2024) solves this by adding a graph layer:

1. Extract entities and relationships from documents
2. Build a knowledge graph
3. Detect communities of related entities
4. Pre-generate summaries for each community
5. Use both graph structure and text embeddings for retrieval

This is exactly what DKIA needs — a system that can process diverse overnight readings and surface **connections, themes, and importance** the next morning.

---

## The Pipeline at a Glance

```
Documents ──→ Chunks ──→ Entities/Relations/Claims ──→ Graph ──→ Communities ──→ Summaries ──→ SQLite ──→ Viz ──→ Embeddings ──→ Retrieval
   (7)         (40-60)        (80-150 / 40-80 / 30-60)    (NetworkX)  (Louvain)       (LLM)       (persist) (Cytoscape.js) (sqlite-vec) (Triple-factor)
```

Each stage is implemented in one of three notebooks:

| Notebook | Pipeline Stages | Runtime |
|----------|----------------|---------|
| `01_graphrag_extraction.ipynb` | Fetch → Chunk → Extract → Merge | 8-15 min |
| `02_graph_construction_communities.ipynb` | Graph → Communities → Summaries → SQLite → Visualization | 2-4 min |
| `03_embeddings_vector_search.ipynb` | Embed → Vector Store → Retrieval → Navigator | 2-3 min |

Notebooks run sequentially: **01 → 02 → 03**. Each passes data to the next via `extraction_results.json` and `graphrag.db`.

---

## Why Jupyter Notebooks?

We deliberately chose notebooks over production code for this phase:

1. **LLM prompt engineering requires rapid iteration.** When `qwen2.5:3b` produced malformed JSON, we could see the raw output, tweak the prompt, and re-run the cell — not restart a whole application.

2. **Every pipeline stage produces artifacts that need inspection.** Entity lists, graph structures, community memberships, embedding distances. Notebooks make all of these visible.

3. **Fail fast, learn fast.** We discovered that NetworkX's PageRank requires scipy, that Ollama model swapping takes 10-15 seconds with `OLLAMA_MAX_LOADED_MODELS=1`, and that small models wrap JSON in markdown code blocks. Each of these would have been a slow debugging session in production code.

4. **The notebooks become executable documentation.** Anyone can trace exactly how the pipeline works by reading the cells in order.

---

## Sources Processed

The pipeline processes 7 diverse sources spanning 5+ knowledge domains:

| # | Domain | Type | Source |
|---|--------|------|--------|
| 1 | AI/Knowledge Graphs | arXiv | GraphRAG paper (2404.16130) |
| 2 | AI/Biology | arXiv | CRISPR-GPT (2404.18021) |
| 3 | Climate/Economics | arXiv | Climate economics review (2312.14090) |
| 4 | Astrophysics | arXiv | JWST mission (2304.04869) |
| 5 | Neuroscience | Web | Quanta Magazine — memory + perception |
| 6 | Economics/AI | Web | IMF blog — AI global economy |
| 7 | Space Exploration | Web | Planetary Society — Voyager mission |

Each source has **hardcoded fallback content** (~1000-1500 characters) so the pipeline runs fully offline.

This diversity is deliberate — it stress-tests cross-document entity merging (e.g., "NASA" appears in both JWST and Voyager sources) and validates that community detection produces meaningful clusters even with unrelated topics.

---

## Scale Achieved

| Metric | What We Got |
|--------|-------------|
| Sources | 7 |
| Total content | ~20-30K characters |
| Chunks | 40-60 |
| Entities | 80-150 (after deduplication) |
| Relationships | 40-80 |
| Claims | 30-60 |
| Communities | 8-15 meaningful clusters |
| LLM calls | ~150-200 |
| Total runtime | ~15-22 minutes |

---

## Deep Dives

Each major subsystem has its own wiki page:

- **[[GraphRAG Pipeline Architecture]]** — The 6-stage pipeline explained in detail
- **[[Multi-Source Ingestion]]** — Source fetching, chunking, entity extraction, cross-document merging
- **[[Knowledge Graph and Communities]]** — NetworkX graph, PageRank, Louvain communities, Cytoscape.js visualization with chunk expansion
- **[[Triple-Factor Retrieval]]** — The scoring formula, content-type-aware temporal decay, Navigator queries
- **[[Key Learnings and Design Decisions]]** — Every surprise, pitfall, and architectural insight from prototyping

---

## What Comes Next

The notebooks validated the pipeline. Phase 2 will extract this logic into production Python modules:

```
src/
├── extraction/
│   ├── chunker.py          # From notebook 01
│   ├── entity_extractor.py # From notebook 01
│   └── prompts.py          # LLM prompt templates
├── graph/
│   ├── builder.py          # From notebook 02
│   ├── metrics.py          # PageRank, centrality
│   └── communities.py      # Louvain + summarization
├── retrieval/
│   ├── embedder.py         # From notebook 03
│   ├── vector_store.py     # sqlite-vec wrapper
│   └── retriever.py        # Triple-factor scoring
└── navigator/
    └── query.py            # RAG query pipeline
```

Key additions for production: retry logic for LLM calls, graceful handling of malformed responses, logging, transaction management, configuration management, and testing.

---

← [[Phase 0: Research and Vision]] | [[Home]] | [[GraphRAG Pipeline Architecture]] →
