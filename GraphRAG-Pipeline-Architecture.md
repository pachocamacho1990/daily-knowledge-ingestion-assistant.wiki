# GraphRAG Pipeline Architecture

> Part of [[Phase 1: GraphRAG Engine]]

---

## The Problem with Traditional RAG

Standard Retrieval-Augmented Generation follows a simple pattern:

```
Query → Embed → Find similar chunks → Pass to LLM → Answer
```

This works for **local questions** — questions whose answers live in a specific passage:
- *"What is the JWST's primary mirror diameter?"* → Find the JWST chunk → Answer: 6.5 meters

It **fails** for **global questions** — questions that require synthesizing across many documents:
- *"What are the connections between AI and space exploration?"*
- *"Which topics have the most economic implications?"*
- *"What themes emerge across today's readings?"*

These questions need **structural understanding** of the knowledge, not just text similarity. That's what GraphRAG provides.

---

## The 7-Stage Pipeline

Our implementation follows Microsoft's GraphRAG methodology, adapted for local LLM execution on consumer hardware. A key extension is the **configurable extraction mode** (hybrid/nlp/llm) and **semantic entity grouping** layer.

```
┌─────────┐  ┌───────┐  ┌─────────────────┐  ┌──────────────┐  ┌───────────┐  ┌──────────┐  ┌────────────┐
│ 1.FETCH │─→│2.CHUNK│─→│ 3.EXTRACT       │─→│ 4.MERGE +    │─→│ 5.GRAPH + │─→│ 6.EMBED  │─→│ 7.RETRIEVE │
│ Sources │  │ Docs  │  │ GLiNER/LLM/Both │  │ SEM. GROUP   │  │ COMMUNITY │  │ Vectors  │  │ Triple-    │
│ (7 docs)│  │(600ch)│  │ (configurable)  │  │ (Union-Find) │  │ (Louvain) │  │ (vec)    │  │ Factor     │
└─────────┘  └───────┘  └─────────────────┘  └──────────────┘  └───────────┘  └──────────┘  └────────────┘
   NB 01       NB 01          NB 01                NB 01            NB 02         NB 03          NB 03
```

### Stage 1: Fetch Sources

**Input:** Source configurations (arXiv paper IDs, web URLs)
**Output:** 7 `SourceDocument` objects with full text content

Two fetching strategies with automatic fallback:

| Source Type | Primary Method | Content Size | Fallback |
|-------------|---------------|-------------|----------|
| arXiv papers | `arxiv` client → PDF download → `pymupdf` text extraction | ~90K chars per paper | Hardcoded ~1000-char summary |
| Web articles | `trafilatura` → full text extraction | 2-10K chars | Hardcoded ~1000-1500 char summary |

arXiv papers are now fetched as **full PDFs** rather than abstracts only. The `arxiv` Python client downloads the PDF, and `pymupdf` extracts the text content. This produces ~90K characters per paper (vs ~1.5K for abstracts alone) — a 60x increase in content per paper that dramatically improves entity extraction coverage.

Configurable source limits (`ARXIV_LIMIT`, `WEB_LIMIT`) allow running with a single source for fast debugging without waiting for the full 7-source pipeline.

Every source has fallback content baked into the notebook, so the pipeline runs fully offline. This was a deliberate design choice — we never want the pipeline to fail because a website is down.

Each document carries metadata:
```python
@dataclass
class SourceDocument:
    source_id: str       # "arxiv:2404.16130" or "web:quanta-memory"
    source_type: str     # "arxiv" or "web"
    title: str
    url: str
    content: str
    content_type: str    # "research_paper", "news", "reference"
    fetched_at: str      # ISO timestamp
```

The `content_type` field is critical — it drives [[Triple-Factor Retrieval|content-type-aware temporal decay]] later in the pipeline.

---

### Stage 2: Chunk Documents

**Input:** 7 documents (~595K characters total with full PDFs)
**Output:** 50-1,200+ chunks, indexed per source

Parameters following GraphRAG methodology:
- **Chunk size:** 600 characters (~150 tokens)
- **Overlap:** 100 characters (~25 tokens)
- **Splitter:** `RecursiveCharacterTextSplitter` from LangChain

The splitter tries separators in order: `\n\n` → `\n` → `. ` → ` ` → `""`, preserving paragraph and sentence boundaries where possible.

Each document is chunked independently, and chunks are tracked by source:

```python
source_chunks: dict[str, list[str]] = {
    "arxiv:2404.16130": ["chunk0", "chunk1", ...],
    "web:quanta-memory": ["chunk0", "chunk1", ...],
    ...
}
```

This per-source tracking is essential for the cross-document merge in Stage 3.

---

### Stage 3: Extract Entities, Relationships, and Claims

**Input:** 50-1,200+ chunks
**Output:** Raw entities, relationships, and claims per document

Extraction is **configurable via `EXTRACTION_MODE`** — the most significant architectural decision in this stage:

| Mode | Entity Extraction | Relationship Extraction | Claims | Speed per Chunk |
|------|-------------------|------------------------|--------|-----------------|
| `llm` | LLM (qwen2.5:3b) | LLM | LLM | ~18s |
| `nlp` | GLiNER (zero-shot NER) | Co-occurrence | None | <0.1s |
| `hybrid` (recommended) | GLiNER (zero-shot NER) | LLM | LLM | ~3s |

**Hybrid mode is the recommended default.** It combines the speed of GLiNER for entity extraction (~300x faster than LLM) with the quality of LLM-generated relationships and claims. For each chunk, up to three extraction passes run:

#### Entity Extraction

Entities are identified using a fixed type taxonomy:

```
PERSON | ORGANIZATION | LOCATION | EVENT | PRODUCT | DATE | MONEY | CONCEPT
```

**In LLM mode**, the LLM identifies named entities from the chunk text. Each entity gets a name (uppercased for consistency), type, and description derived from the text. High quality but slow (~14.8s/chunk average, with variance from 0.9s to 49.7s for dense chunks).

**In NLP/hybrid mode**, [GLiNER](https://github.com/urchade/gliner) (`urchade/gliner_small-v2.1`, ~166 MB, CPU) performs zero-shot Named Entity Recognition. Entity types are specified at inference time, matching the project schema directly — no label mapping needed. GLiNER is **multilingual by default** (single model handles English, Spanish, etc.) and was chosen over spaCy, which proved incompatible with Python 3.14 due to a pydantic v1 dependency. The model is lazy-loaded and cached in memory.

#### Relationship Extraction

**In LLM/hybrid mode**, given a chunk and its extracted entities, the LLM identifies connections (source → target, description, strength 1-10 normalized to 0-1). Only runs if the chunk has 2+ entities.

**In NLP mode**, relationships are inferred by co-occurrence — entities appearing in the same sentence are linked with a fixed strength (0.5) and the sentence as the description. Much faster but lower quality.

#### Claims Extraction

The LLM extracts factual statements categorized as FACT, EVENT, STATEMENT, METRIC, or PREDICTION. Each claim is linked to a subject entity and optionally to a date. **Claims are only available in LLM and hybrid modes** — NLP mode skips claims entirely.

#### Resilience

The extraction loop includes **retry logic** (2 attempts with exponential backoff for timeout/HTTP errors) and **skip-on-error resilience** — failed chunks are logged with diagnostics but don't crash the pipeline. Per-document language is detected via `langdetect` for metadata export.

#### Cross-Document Merge (Exact Name)

After per-document extraction, entities are deduplicated in two phases:

1. **Within-document dedup:** Merge entities with the same name, combining descriptions with `|` separator
2. **Cross-document merge:** Merge entities across all 7 sources, building an `entity_source_map` and `entity_chunk_map`

```python
entity_source_map = {
    "NASA": ["arxiv:2304.04869", "web:planetary-voyager"],
    "LARGE LANGUAGE MODELS": ["arxiv:2404.16130", "arxiv:2404.18021"],
}
entity_chunk_map = {
    "NASA": [{"chunk_index": 5, "source_id": "arxiv:2304.04869"}, ...],
}
```

These maps carry through the entire pipeline, enabling source provenance in retrieval and bidirectional entity-chunk navigation in the visualization.

#### Semantic Entity Grouping (Embedding Similarity)

Exact-name matching misses near-duplicates like "GRAPH RAG" vs "GRAPHRAG" or "LLM" vs "LARGE LANGUAGE MODEL". A semantic grouping layer addresses this:

1. **Embed all entities** using `nomic-embed-text` (name + type + description)
2. **Compute cosine similarity matrix** via numpy (NxN, all-pairs)
3. **Preview top-25 similar pairs** for threshold tuning
4. **Group transitively** using Union-Find: if A~B and B~C, all three join the same group

```python
SIMILARITY_THRESHOLD = 0.85  # Configurable
```

**Key design:** Original entities, relationships, claims, and provenance maps are **never modified**. Semantic groups are a separate non-destructive overlay — a list of `semantic_entity_groups` and an `entity_to_semantic_group` lookup map. This preserves extraction integrity while adding a higher-level structure for compound node visualization.

---

### Stage 5: Build Graph and Detect Communities

**Input:** Merged entities, relationships, claims
**Output:** NetworkX DiGraph with PageRank, centrality, and Louvain communities

See [[Knowledge Graph and Communities]] for the full deep dive.

Key operations:
- Build a directed graph where entities are nodes and relationships are weighted edges
- Compute **PageRank** — which entities are most structurally important?
- Compute **betweenness centrality** — which entities bridge different topic areas?
- Run **Louvain community detection** — what clusters of related entities emerge?
- Generate **LLM community summaries** — what is each cluster about?
- Persist everything to SQLite with a `sources` table tracking provenance

---

### Stage 6: Generate Embeddings

**Input:** Entities + chunks from SQLite
**Output:** 768-dimensional vectors stored in sqlite-vec

Using `nomic-embed-text` via Ollama's embedding API:
- Embed each entity (name + description + type)
- Embed each text chunk
- Store in sqlite-vec virtual tables for cosine similarity search

---

### Stage 7: Triple-Factor Retrieval

**Input:** User query
**Output:** Ranked results combining three signals

```
final_score = 0.6 × semantic_similarity + 0.2 × temporal_decay + 0.2 × graph_centrality
```

See [[Triple-Factor Retrieval]] for the full deep dive on why this formula works and how content-type-aware temporal decay is implemented.

---

## Data Flow Between Notebooks

```
NB 01                          NB 02                          NB 03
┌──────────────────┐          ┌──────────────────┐          ┌──────────────────┐
│ Fetch sources    │          │ Load JSON        │          │ Load from SQLite │
│ Chunk documents  │          │ Build NetworkX   │          │ Generate embeds  │
│ Extract (hybrid) │──JSON──→│ PageRank + cent. │──SQLite─→│ Store in vec     │
│ Merge cross-doc  │          │ Louvain communities│        │ Triple-factor    │
│ Semantic grouping│          │ Community summaries│        │ Navigator query  │
│ Save JSON        │          │ Save to SQLite   │          └──────────────────┘
└──────────────────┘          │ Cytoscape.js viz │
                              └──────────────────┘
```

**Intermediate artifacts:**
- `extraction_results.json` — Output of NB 01, input to NB 02
- `graphrag.db` — SQLite database created by NB 02, extended by NB 03

Both are gitignored and regenerated each time the notebooks run.

---

## Hardware Requirements

The pipeline was validated on a **Mac mini M1 with 8GB RAM**:

| Resource | Usage |
|----------|-------|
| RAM | ~2.5GB for Ollama models + ~166MB for GLiNER |
| GPU | Metal acceleration for LLM inference |
| Disk | ~50MB for SQLite database + vector store |
| Time (hybrid, 1 source) | ~15-30 min |
| Time (hybrid, all 7 sources) | Several hours (1,200+ chunks) |
| Time (nlp, all 7 sources) | Minutes (no LLM calls for extraction) |

Critical Ollama configuration:
```bash
export OLLAMA_MAX_LOADED_MODELS=2  # Keep chat + embedding model in memory
```

Without this, model swapping between `qwen2.5:3b` and `nomic-embed-text` adds 10-15 seconds per switch.

---

← [[Phase 1: GraphRAG Engine]] | [[Multi-Source Ingestion]] →
