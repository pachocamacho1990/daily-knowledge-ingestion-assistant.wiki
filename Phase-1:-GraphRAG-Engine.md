# Phase 1: GraphRAG Engine

> **Dates:** February 14 – 17, 2026
> **Status:** Completed
> **Branch:** `feature/graphrag-backend-engine`
> **Artifacts:** 3 Jupyter notebooks implementing the full pipeline

---

## What This Phase Accomplished

We built and validated the entire GraphRAG pipeline — from raw documents to intelligent retrieval — using Jupyter notebooks as a rapid prototyping environment. This is the engine that will power DKIA's overnight processing and morning navigation experience.

By the end of this phase, we had a working system that:
- Fetches **7 documents** from arXiv (full PDF text via pymupdf) and the web (with offline fallbacks)
- Extracts entities using **configurable extraction modes**: pure LLM, pure NLP (GLiNER), or **hybrid** (GLiNER entities + LLM relationships/claims)
- Extracts **hundreds of entities**, **relationships**, and **claims** from full-text papers (~90K chars each)
- Performs **two-layer entity refinement**: exact-name cross-document merge + **semantic similarity grouping** via embeddings and Union-Find
- Builds a **directed knowledge graph** with PageRank centrality scores
- Detects **meaningful topic communities** using the Leiden algorithm (300+ communities at full scale)
- Generates **LLM-powered community summaries** for each cluster
- Tracks **entity-to-chunk provenance** — every entity traces back to the exact text passages it was extracted from
- Renders an **interactive standalone HTML visualization** (Cytoscape.js in Phase 1, migrated to `3d-force-graph` + `Three.js` WebGL in Phase 2) -- click/interact with nodes to view entity details and source chunks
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
Documents ──→ Chunks ──→ Extract (GLiNER/LLM) ──→ Merge + Semantic Group ──→ Graph ──→ Communities ──→ Summaries ──→ SQLite ──→ Viz ──→ Embeddings ──→ Retrieval
   (7)        (50-1200)  (hybrid/nlp/llm mode)    (exact name + embeddings)  (NetworkX)  (Leiden)       (LLM)      (persist) (3D WebGL)     (sqlite-vec) (Triple-factor)
```

Each stage is implemented in one of three notebooks:

| Notebook | Pipeline Stages | Runtime |
|----------|----------------|---------|
| `01_graphrag_extraction.ipynb` | Fetch → Chunk → Extract (hybrid/nlp/llm) → Merge → Semantic Group | Varies by mode (see below) |
| `02_graph_construction_communities.ipynb` | Graph → Communities → Summaries → SQLite → Visualization | 10-30 min (LLM summaries) |
| `03_embeddings_vector_search.ipynb` | Embed → Vector Store → Retrieval → Navigator | 2-3 min |

**Extraction mode runtimes** (notebook 01, Mac mini M1 8GB):

| Mode | Entity Extraction | Relationships | Claims | Per-Chunk Total |
|------|-------------------|---------------|--------|-----------------|
| `llm` | LLM (~14.8s) | LLM (~1.0s) | LLM (~2.1s) | ~18s |
| `nlp` | GLiNER (<0.05s) | Co-occurrence (<0.01s) | None | <0.1s |
| `hybrid` (recommended) | GLiNER (<0.05s) | LLM (~1.0s) | LLM (~2.1s) | ~3s |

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

arXiv sources are fetched as **full PDFs** (downloaded and extracted via pymupdf, ~90K characters per paper). Each source has **hardcoded fallback content** (~1000-1500 characters) so the pipeline runs fully offline. Configurable `ARXIV_LIMIT`/`WEB_LIMIT` controls allow single-source debugging without running the full 7-source pipeline.

This diversity is deliberate — it stress-tests cross-document entity merging (e.g., "NASA" appears in both JWST and Voyager sources) and validates that community detection produces meaningful clusters even with unrelated topics.

---

## Scale Achieved

With full PDF content extraction, the pipeline now processes substantially more data:

| Metric | Abstracts Only (initial) | Full PDFs (current) |
|--------|--------------------------|---------------------|
| Sources | 7 | 7 |
| Total content | ~20-30K chars | ~595K chars |
| Chunks | 40-60 | 50-1,200+ |
| Entities | 80-150 | Hundreds (mode-dependent) |
| Relationships | 40-80 | Hundreds |
| Claims | 30-60 | Hundreds (llm/hybrid only) |
| Communities | 8-15 | 300+ (at full scale) |
| Semantic entity groups | N/A | Configurable (0.85 threshold) |

Switching from abstracts to full PDFs increased total content by ~30x. The hybrid extraction mode makes this feasible by using GLiNER for fast entity extraction while keeping LLM quality for relationships and claims.

---

## Deep Dives

Each major subsystem has its own wiki page:

- **[[GraphRAG Pipeline Architecture]]** — The 6-stage pipeline explained in detail
- **[[Multi-Source Ingestion]]** — Full PDF extraction, chunking, GLiNER/LLM extraction modes, cross-document merging, semantic entity grouping
- **[[Knowledge Graph and Communities]]** — NetworkX graph, PageRank, Leiden communities, 3D WebGL visualization with chunk expansion
- **[[Triple-Factor Retrieval]]** — The scoring formula, content-type-aware temporal decay, Navigator queries
- **[[Standalone Visualization]]** — Phase 1 Cytoscape.js prototype (deprecated; see Phase 2 for current 3d-force-graph implementation)
- **[[Key Learnings and Design Decisions]]** — Every surprise, pitfall, and architectural insight from prototyping
- **[[Algorithm Reference]]** — Full scientific-style specification of every algorithmic component, with formal definitions, mathematical equations, Mermaid diagrams, complexity analysis, and empirical benchmarks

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
│   └── communities.py      # Leiden + summarization
├── retrieval/
│   ├── embedder.py         # From notebook 03
│   ├── vector_store.py     # sqlite-vec wrapper
│   └── retriever.py        # Triple-factor scoring
└── navigator/
    └── query.py            # RAG query pipeline
```

Key additions for production: graceful handling of malformed responses, logging, transaction management, configuration management, and testing. Retry logic and skip-on-error resilience are already implemented in the notebooks.

---

← [[Phase 0: Research and Vision]] | [[Home]] | [[GraphRAG Pipeline Architecture]] →
