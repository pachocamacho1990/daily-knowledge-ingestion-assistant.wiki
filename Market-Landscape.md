# Market Landscape

> Part of [[Phase 0: Research and Vision]]
> Research date: February 6, 2026 | Updated: February 13, 2026

---

## Methodology

We analyzed 30+ commercial products, 25+ open-source projects, and the latest academic work on GraphRAG, temporal retrieval, and knowledge management. The goal was to answer one question: **does anything already solve this problem?**

The answer: **no**. Individual pieces exist — good chat interfaces, good RSS readers, good graph databases — but nobody has assembled them into a system that treats knowledge consumption as a navigation problem.

---

## Commercial Products

### Tier 1: Closest to the Vision

These products overlap most with DKIA's goals, but each falls short in fundamental ways:

| Product | What It Does Well | Where It Falls Short |
|---------|------------------|---------------------|
| **Readwise Reader** (~$8/mo) | Most comprehensive content aggregation. Read-it-later + RSS + newsletters + PDF. "Ghostreader" AI chat alongside reading. | Per-document chat only — no cross-document synthesis. No graph. No temporal awareness. Reactive, not guided. |
| **Feedly + Leo AI** (free/$8.25/mo) | Mature RSS infrastructure. Leo's train-by-example priority system is clever. | Feed-centric, not conversation-centric. No graph. No chat/Q&A. No knowledge connections. |
| **Huxe** (free) | Most innovative UX — audio-first daily briefing. You can interrupt the AI hosts mid-stream. Built by ex-NotebookLM team. | Audio-only. No visualization. No graph. No personal source ingestion. |
| **Inoreader Intelligence** ($7.50-10/mo) | "Intelligence Reports" for cross-article analysis is unique. | No conversational interface. No graph. Reports are batch, not interactive. |
| **ChatGPT Pulse** (included in Plus) | Best proactive morning briefing. "Curate" button steers with natural language. Memory + Gmail + calendar. | Locked to OpenAI. No self-hosted. No graph visualization. No personal source control. Shallow summarization. |

### The Artifact Lesson

Instagram's founders built Artifact — "TikTok for news." It shut down in January 2024 and was acquired by Yahoo. Their conclusion: "the market opportunity isn't big enough" for pure news aggregation as a standalone product.

**Our takeaway:** We're not building a news aggregator. We're building a knowledge navigation system. The difference is fundamental — aggregation is about collecting; navigation is about understanding.

### Tier 2: Partial Overlap

| Product | Key Insight |
|---------|-------------|
| **Perplexity Discover** | Feed of *questions worth asking* (not articles). Not customizable to personal sources. |
| **Particle News** | "Opposite Sides" multi-perspective views. Story-centric. News-only. |
| **Google NotebookLM** | Best audio generation quality. Manual per-notebook, not a daily system. |
| **Summate** | Closest to "daily briefing." TLDR + key takeaways. No chat, no graph. |
| **Saner.AI** | Proactive daily planning. Workplace-focused, not knowledge discovery. |
| **Dume.ai** | AI executive assistant. Learns routines. Workplace-only. |
| **Bulletin** | Anti-clickbait headline rewriting. Apple ecosystem only. |

---

## Open-Source Projects

### The Capability Matrix

This is the critical comparison. We evaluated every major open-source project against 10 capabilities that define DKIA:

| Project | Multi-Source | Chat-First | Graph | Temporal | Visualization | Self-Hosted | Local LLM | License | Stars |
|---------|:-----------:|:----------:|:-----:|:--------:|:------------:|:-----------:|:---------:|---------|------:|
| **LightRAG** | - | Partial | YES | - | YES | YES | YES | MIT | ~28.2K |
| **Khoj** | Partial | YES | - | - | - | YES | YES | AGPL | ~25.6K |
| **SurfSense** | YES | YES | - | - | - | YES | YES | MIT | ~12.7K |
| **Graphiti (Zep)** | - | - | YES | YES | - | YES | Partial | Apache | ~20K |
| **nano-graphrag** | - | YES | YES | - | - | YES | YES | MIT | ~2.8K |
| **fast-graphrag** | - | YES | YES | - | - | YES | YES | MIT | ~3.6K |
| **auto-news** | YES | - | - | - | - | YES | YES | Apache | ~1.5K |
| **TrendRadar** | YES | Partial | - | - | - | YES | YES | GPL | ~42.9K |
| **Open WebUI** | - | YES | - | - | - | YES | YES | MIT | ~110K |
| **RAGFlow** | - | YES | - | - | - | YES | YES | Apache | ~70K |
| **DKIA** | **YES** | **YES** | **YES** | **YES** | **YES** | **YES** | **YES** | MIT | — |

**No existing project fills all columns.**

### The Closest Contenders

**LightRAG** (MIT, ~28.2K stars) — Best GraphRAG implementation. Has graph visualization + entity extraction + community detection + Ollama support. But it's a document Q&A tool, not a knowledge ingestion system. No source connectors, no daily processing, no temporal awareness.

**Khoj** (AGPL, ~25.6K stars) — Best personal AI assistant. Chat-first, multi-platform, scheduled automations. But no graph structure, no visualization, AGPL license is restrictive.

**SurfSense** (MIT, ~12.7K stars) — Best multi-source + chat. 20+ source connectors. But no graph, no temporal awareness, no visualization.

**Graphiti/Zep** (Apache, ~20K stars) — Best temporal knowledge graph. Carries temporal metadata on every node and edge. Contradiction resolution. But requires Neo4j (heavy dependency), no multi-source ingestion, no visualization.

### Key Architectural Inspirations

| Project | What We Took From It |
|---------|---------------------|
| **nano-graphrag** | At ~1,100 lines, the most hackable GraphRAG. Showed us the minimal viable extraction pipeline. |
| **fast-graphrag** | PageRank-based retrieval (27x faster than Microsoft's approach). Auto-refining ontology. |
| **Graphiti** | Temporal metadata on every graph node/edge. Episodic + semantic memory. Contradiction resolution. |
| **auto-news** | Multi-source ingestion pipeline pattern. Source → LLM summarization → structured output. |
| **Open WebUI** | Best self-hosted chat UI. Potential future frontend inspiration. |

---

## Academic Foundations

### Microsoft GraphRAG (arXiv:2404.16130)

The foundational approach that DKIA's pipeline is based on:

1. Chunk documents
2. Extract entities and relationships using an LLM
3. Build a knowledge graph
4. Detect communities using Leiden/Louvain
5. Generate community-level summaries
6. Use graph structure + text embeddings for retrieval

**Results:** +45% comprehensiveness, +57% diversity vs. naive RAG on global sensemaking questions.

**Limitation:** Extremely LLM-intensive at indexing time (~36 hours on local hardware for a small corpus with cloud GPT-4).

### Temporal Knowledge Graphs (Graphiti Pattern)

Key concepts we adopted:
- Every piece of knowledge carries a timestamp
- Temporal decay in retrieval scoring: `0.5 ^ (age_days / half_life)`
- Content-type-aware half-lives (news decays fast, research decays slow)

### Relevant Papers

| Paper | Key Contribution |
|-------|-----------------|
| **"From Local to Global: A Graph RAG Approach"** (arXiv:2404.16130) | The GraphRAG methodology |
| **"Solving Freshness in RAG"** (arXiv:2509.19376) | Half-life decay function for temporal scoring |
| **"Temporal RAG via Graph"** (arXiv:2510.16715) | Propagating temporal relevance through graph relationships |
| **"LightRAG: Simple and Fast RAG"** (EMNLP 2025) | Most practical graph-RAG implementation |

---

## The Five Gaps

These are the market opportunities that DKIA uniquely addresses:

### Gap 1: No conversational knowledge navigation
Every tool is either a feed reader (you scroll), a dashboard (you scan), or a chatbot (you already know what to ask). None guide you through learning.

### Gap 2: No growing knowledge graph visualization
LightRAG has a basic graph view, but it's per-document, not a persistent personal knowledge map across all sources and time.

### Gap 3: No triple-factor retrieval
No product combines vector search + graph structure + temporal decay for scoring. This triple-factor approach directly maps to how humans evaluate information relevance.

### Gap 4: No multi-level summarization
Single-pass summaries are everywhere. A pipeline that builds from item-level → topic-level → landscape-level synthesis doesn't exist.

### Gap 5: No learning-first framing
Every competitor is a "reader," a "news aggregator," or a "chatbot." The framing of *optimizing how humans learn from data* is entirely unoccupied.

---

## Strategic Decision

Four options were evaluated:

| Option | Approach | Trade-off |
|--------|----------|-----------|
| **A: Build Custom** | SQLite + NetworkX + Cytoscape.js + full control | Most work, only path to full vision |
| B: Extend LightRAG | Add source connectors + temporal scoring + Navigator UI | Constrained by LightRAG's architecture |
| C: Compose Components | auto-news (ingestion) + nano-graphrag (graph) + Open WebUI (chat) | Glue code becomes the hardest part |
| D: Extend Khoj | Add GraphRAG layer + visualization + temporal awareness | AGPL license is restrictive |

**Decision: Option A — Build Custom.**

The full vision requires control over every layer: how sources are ingested, how the graph is built, how retrieval is scored, and how the Navigator guides the user. No existing project provides the right foundation without fighting its architecture decisions.

---

← [[Phase 0: Research and Vision]] | [[Architecture Vision]] →
