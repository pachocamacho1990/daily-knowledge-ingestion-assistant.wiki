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

## The 6-Stage Pipeline

Our implementation follows Microsoft's GraphRAG methodology, adapted for local LLM execution on consumer hardware.

```
┌─────────────┐    ┌──────────┐    ┌──────────────────────┐    ┌───────────┐    ┌─────────────┐    ┌────────────┐
│  1. FETCH   │───→│ 2. CHUNK │───→│ 3. EXTRACT           │───→│ 4. GRAPH  │───→│ 5. EMBED    │───→│ 6. RETRIEVE│
│  Sources    │    │ Documents│    │ Entities/Rels/Claims  │    │ Build +   │    │ Vectors +   │    │ Triple-    │
│  (7 docs)   │    │ (600 tok)│    │ + Cross-doc merge     │    │ Communities│   │ Store       │    │ Factor     │
└─────────────┘    └──────────┘    └──────────────────────┘    └───────────┘    └─────────────┘    └────────────┘
     NB 01              NB 01              NB 01                   NB 02             NB 03             NB 03
```

### Stage 1: Fetch Sources

**Input:** Source configurations (arXiv paper IDs, web URLs)
**Output:** 7 `SourceDocument` objects with full text content

Two fetching strategies with automatic fallback:

| Source Type | Primary Method | Fallback |
|-------------|---------------|----------|
| arXiv papers | `arxiv` Python client → abstract + title | Hardcoded ~1000-char summary |
| Web articles | `trafilatura` → full text extraction | Hardcoded ~1000-1500 char summary |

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

**Input:** 7 documents (~20-30K characters total)
**Output:** 40-60 chunks, indexed per source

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

**Input:** 40-60 chunks
**Output:** Raw entities, relationships, and claims per document → globally merged results

This is the most compute-intensive stage (~150-200 LLM calls, 8-15 minutes). For each chunk, three extraction passes run:

#### Entity Extraction

The LLM identifies named entities with types from a fixed taxonomy:

```
PERSON | ORGANIZATION | LOCATION | EVENT | PRODUCT | DATE | MONEY | CONCEPT
```

Each entity gets a name (uppercased for consistency), type, and description derived from the text.

#### Relationship Extraction

Given a chunk and its extracted entities, the LLM identifies connections:
- Source entity → Target entity
- Description of the relationship
- Strength score (1-10, normalized to 0-1)

Only runs if the chunk has 2+ entities (otherwise there's nothing to relate).

#### Claims Extraction

The LLM extracts factual statements categorized as:

```
FACT | EVENT | STATEMENT | METRIC | PREDICTION
```

Each claim is linked to a subject entity and optionally to a date.

#### Cross-Document Merge

After per-document extraction, entities are deduplicated in two phases:

1. **Within-document dedup:** Merge entities with the same name, combining descriptions with `|` separator
2. **Cross-document merge:** Merge entities across all 7 sources, building an `entity_source_map` that tracks which sources mention each entity

```python
entity_source_map = {
    "NASA": ["arxiv:2304.04869", "web:planetary-voyager"],
    "LARGE LANGUAGE MODELS": ["arxiv:2404.16130", "arxiv:2404.18021"],
    ...
}
```

This map carries through the entire pipeline, enabling source provenance in retrieval results.

---

### Stage 4: Build Graph and Detect Communities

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

### Stage 5: Generate Embeddings

**Input:** Entities + chunks from SQLite
**Output:** 768-dimensional vectors stored in sqlite-vec

Using `nomic-embed-text` via Ollama's embedding API:
- Embed each entity (name + description + type)
- Embed each text chunk
- Store in sqlite-vec virtual tables for cosine similarity search

---

### Stage 6: Triple-Factor Retrieval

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
│ Extract all      │──JSON──→│ PageRank + cent. │──SQLite─→│ Store in vec     │
│ Merge cross-doc  │          │ Louvain communities│        │ Triple-factor    │
│ Save JSON        │          │ Community summaries│        │ Navigator query  │
└──────────────────┘          │ ipycytoscape viz │          └──────────────────┘
                              │ Save to SQLite   │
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
| RAM | ~2.5GB for both Ollama models loaded simultaneously |
| GPU | Metal acceleration for LLM inference |
| Disk | ~50MB for SQLite database + vector store |
| Time | ~15-22 minutes end-to-end |

Critical Ollama configuration:
```bash
export OLLAMA_MAX_LOADED_MODELS=2  # Keep chat + embedding model in memory
```

Without this, model swapping between `qwen2.5:3b` and `nomic-embed-text` adds 10-15 seconds per switch.

---

← [[Phase 1: GraphRAG Engine]] | [[Multi-Source Ingestion]] →
