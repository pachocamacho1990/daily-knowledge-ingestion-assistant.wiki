# Daily Knowledge Ingestion Assistant (DKIA)

**starting point**: "I feel like everyday I wake up and I look at the internet, social networks, reviews, magazines and ... there is so much information !! it's overwhelming and I don't have enough human lifetime to read and understand all of it", but what if you could ? that's what we are trying to do here.

**A personal knowledge navigation system that ingests content from multiple sources overnight, builds a knowledge graph, and lets you explore it through conversation and interactive visualization.**

The core belief behind this project: **this is about the future of education** — optimizing how humans learn from large volumes of data.

---

## The Product

DKIA has two components working side by side:

| Component | What It Does |
|-----------|-------------|
| **The Navigator** | Conversational chat interface (~40% of screen). You drive discovery each morning through questions. The AI has processed everything overnight and guides you on where to look, why it matters, and how to approach it. |
| **The Visualization Platform** | Interactive 3D WebGL knowledge graph powered by `3d-force-graph` + `Three.js` (~60% of screen). Shows entities, relationships, and topic clusters as a spherical world map. Nodes sized by centrality, colored by category, clustered by community. |

---

## Design Principles

- **100% open-source** — No paid APIs, no proprietary services
- **Runs locally** — Ollama on Apple Silicon with Metal GPU acceleration
- **Privacy-first** — Your knowledge graph stays on your machine
- **Overnight processing** — Heavy computation happens while you sleep; mornings are for exploration

---

## Build Phases

This wiki documents the evolution of DKIA from concept to working product. Each phase captures the architecture decisions, the complex logic, and the lessons learned along the way.

| Phase | Dates | Status | Description | Wiki |
|-------|-------|--------|-------------|------|
| **Phase 0: Research & Vision** | Feb 6 – 13, 2026 | Completed | Problem statement, market research (30+ products, 25+ OSS), architecture plan, 3 design concepts | [[Phase 0: Research and Vision]] |
| **Phase 1: GraphRAG Engine** | Feb 14 – 17, 2026 | Completed | Core pipeline: entity extraction (GLiNER hybrid + LLM), knowledge graph, community detection, semantic entity grouping, triple-factor retrieval, standalone visualization | [[Phase 1: GraphRAG Engine]] |
| **Phase 2: Design System & Frontend** | Feb 18 -- 19, 2026 | Completed | Koine Design System integration, FastAPI scaffold, Navigator + Visualization panes, 3D WebGL knowledge graph (`3d-force-graph` + `Three.js`) with spherical world map layout, dual Dark/Light theme support, performance optimizations | [[Phase 2: Design System and Frontend Scaffold]] |
| Phase 3: Production Modules | — | Upcoming | Extract notebook logic into Python modules (`src/`) | — |
| Phase 4: Backend & Streaming | — | Upcoming | REST API, SSE streaming, query endpoints | — |
| Phase 5: Source Connectors | — | Upcoming | RSS, Hacker News, arXiv ingestion with APScheduler | — |
| Phase 6: Docker Packaging | — | Upcoming | Container deployment on separate Mac | — |

---

## Technical Foundation

| Component | Choice | Why |
|-----------|--------|-----|
| Language | Python 3.12+ | Ecosystem for ML/NLP, async support |
| LLM Runtime | Ollama (host-native) | Metal GPU acceleration, no cloud dependency |
| Chat Model | `qwen2.5:3b` | Fits in 8GB RAM alongside embeddings model |
| NER Model | GLiNER `gliner_small-v2.1` | Zero-shot, multilingual, ~300x faster than LLM extraction |
| Embedding Model | `nomic-embed-text` (768-dim) | Fast, good quality, local |
| Database | SQLite + sqlite-vec | No external services, sufficient for MVP scale |
| Graph Algorithms | NetworkX + igraph + leidenalg | PageRank, centrality, community detection |
| Retrieval | Triple-factor scoring | Semantic similarity + temporal decay + graph centrality |

---

## Navigation

### Phase 0: Research & Vision
- [[Phase 0: Research and Vision]] — The problem statement, philosophy, and what motivated this project
- [[Market Landscape]] — 30+ commercial products, 25+ open-source projects, and where they all fall short
- [[Architecture Vision]] — Full system design: deployment, 5-level summarization, database schema, 10-step plan
- [[Design Explorations]] — Three visual identity concepts (Observatory, Morning Edition, Briefing Room)

### Phase 1: GraphRAG Engine
- [[Phase 1: GraphRAG Engine]] — Overview and what was accomplished
- [[GraphRAG Pipeline Architecture]] — The 6-stage pipeline from documents to answers
- [[Multi-Source Ingestion]] — Fetching 7 sources across 5 domains with offline fallbacks
- [[Knowledge Graph and Communities]] — Graph construction, PageRank, Leiden clustering, visualization
- [[Triple-Factor Retrieval]] — The scoring formula that beats pure semantic search
- [[Key Learnings and Design Decisions]] — What we discovered during prototyping
- [[Algorithm Reference]] — Full algorithm specification with mathematical equations, complexity analysis, and empirical results

### Phase 2: Design System & Frontend
- [[Phase 2: Design System and Frontend Scaffold]] — Overview and what was accomplished

---

> *This wiki is a living document. It grows with each phase of development.*
>
> **Started:** February 6, 2026
