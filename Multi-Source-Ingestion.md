# Multi-Source Ingestion

> Part of [[Phase 1: GraphRAG Engine]]

---

## The Challenge

DKIA's value proposition depends on processing **diverse sources overnight** and surfacing connections between them. A knowledge graph built from a single document is just a fancy index. The real power emerges when the graph connects entities **across** documents — when "NASA" in a JWST paper links to "NASA" in a Voyager article, or when "large language models" bridges an AI paper to an economics analysis.

This page documents how we built the multi-source ingestion system and solved the cross-document entity merging problem.

---

## Source Selection Strategy

We chose 7 sources spanning 5+ knowledge domains to stress-test the pipeline:

| # | Source ID | Domain | Type | Content Type |
|---|-----------|--------|------|-------------|
| 1 | `arxiv:2404.16130` | AI/Knowledge Graphs | arXiv paper | `research_paper` |
| 2 | `arxiv:2404.18021` | AI/Biology | arXiv paper | `research_paper` |
| 3 | `arxiv:2312.14090` | Climate/Economics | arXiv paper | `research_paper` |
| 4 | `arxiv:2304.04869` | Astrophysics | arXiv paper | `research_paper` |
| 5 | `web:quanta-memory` | Neuroscience | Web article | `news` |
| 6 | `web:imf-ai-economy` | Economics/AI | Web article | `news` |
| 7 | `web:planetary-voyager` | Space Exploration | Web article | `reference` |

The diversity is deliberate:
- **Overlapping domains** (AI appears in sources 1, 2, and 6) test cross-document entity merging
- **Isolated domains** (neuroscience, climate) test that the graph handles unrelated clusters
- **Different content types** (`research_paper`, `news`, `reference`) test content-type-aware temporal decay

---

## Fetching Architecture

### The SourceDocument Data Model

Every document in the pipeline carries its provenance:

```python
@dataclass
class SourceDocument:
    source_id: str       # "arxiv:2404.16130" or "web:quanta-memory"
    source_type: str     # "arxiv" or "web"
    title: str
    url: str
    content: str
    content_type: str    # "research_paper", "news", "reference"
    fetched_at: str      # ISO 8601 timestamp
```

The `source_id` is the primary key that flows through the entire pipeline — from fetching through extraction, graph construction, and retrieval. When a user asks a question and gets results, each result carries `source_refs` back to these IDs.

### arXiv Fetching (Full PDFs)

For academic papers, we download the full PDF and extract text using `pymupdf`:

```python
client = arxiv.Client()
search = arxiv.Search(id_list=["2404.16130"])
paper = next(client.results(search))
pdf_path = paper.download_pdf(dirpath="/tmp")

doc = pymupdf.open(pdf_path)
text = "\n".join(page.get_text() for page in doc)
doc.close()
```

This produces ~90K characters per paper (vs ~1.5K for abstracts alone) — a **60x increase** in content per paper. The full text covers methodology, experimental results, references, and discussion sections that abstracts omit entirely.

The initial prototype used abstracts only, but switching to full PDFs was essential because:
1. Abstracts produce too few entities for meaningful graph structure
2. The relationship and claims extraction quality improves dramatically with full context
3. The chunking strategy (600 chars) naturally handles the increased content — it just produces more chunks per paper (~193 for a 26-page paper)

### Web Fetching

For web articles, we use `trafilatura` — a library specifically designed for extracting article text from web pages, stripping navigation, ads, and boilerplate:

```python
downloaded = trafilatura.fetch_url(url)
content = trafilatura.extract(downloaded)
```

### Offline Fallbacks

**Every source has hardcoded fallback content.** This was a critical early decision.

```python
FALLBACK_CONTENT = {
    "arxiv:2404.16130": """From Local to Global: A Graph RAG Approach...""",
    "web:quanta-memory": """Memory and Perception Are Deeply Intertwined...""",
    # ... all 7 sources
}
```

Why? Because:
- arXiv rate-limits API calls
- Web pages change, go down, or block scrapers
- We need the pipeline to be **deterministically reproducible** for development
- Conference demos should never fail because of a network issue

The fetch functions try the live source first and fall back silently:

```
  [OK] arxiv:2404.16130: fetched from arXiv (1843 chars)
  [FALLBACK] web:quanta-memory: Download failed
```

**Source limits for debugging:** Configurable `ARXIV_LIMIT` and `WEB_LIMIT` variables allow running with a single source (e.g., `ARXIV_LIMIT=1, WEB_LIMIT=0`) for fast iteration without waiting for the full 7-source pipeline.

**Production implication:** The fallback pattern becomes a caching layer. Overnight processing fetches fresh content; if a source is unavailable, the system uses the most recent cached version.

---

## Document Chunking

Each document is chunked independently using LangChain's `RecursiveCharacterTextSplitter`:

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `chunk_size` | 600 | ~150 tokens — fits in extraction prompt context alongside instructions |
| `chunk_overlap` | 100 | ~25 tokens — prevents entities split across chunk boundaries from being missed |
| `separators` | `["\n\n", "\n", ". ", " ", ""]` | Preserves paragraph > sentence > word boundaries |

Per-source chunking produces a mapping used throughout the pipeline:

```python
source_chunks = {
    "arxiv:2404.16130": ["chunk0", "chunk1", "chunk2", ...],
    "arxiv:2404.18021": ["chunk0", "chunk1", ...],
    ...
}
```

Typical results: each ~1000-1500 character source produces 2-4 chunks. Total across 7 sources: 40-60 chunks.

---

## Entity Extraction

Extraction is **configurable via `EXTRACTION_MODE`** — the pipeline supports three modes:

| Mode | Entity Extraction | Relationship Extraction | Claims | Per-Chunk Speed |
|------|-------------------|------------------------|--------|-----------------|
| `llm` | LLM (qwen2.5:3b) | LLM | LLM | ~18s |
| `nlp` | GLiNER (zero-shot NER) | Co-occurrence | None | <0.1s |
| `hybrid` (default) | GLiNER (zero-shot NER) | LLM | LLM | ~3s |

### GLiNER: Zero-Shot NER for Entity Extraction

In `nlp` and `hybrid` modes, entity extraction uses [GLiNER](https://github.com/urchade/gliner) (`urchade/gliner_small-v2.1`, ~166 MB, CPU) — a zero-shot Named Entity Recognition model. Entity types are specified at inference time:

```python
GLINER_LABELS = ["person", "organization", "location", "event",
                 "product", "date", "money", "concept"]
```

This maps directly to the project's entity taxonomy — no label conversion needed. GLiNER is **multilingual by default**, handling English, Spanish, and other languages with a single model (no per-language downloads). It was chosen over spaCy, which proved incompatible with Python 3.14 due to a pydantic v1 dependency.

The model is lazy-loaded and cached:

```python
_GLINER_MODEL = None
def get_gliner_model():
    global _GLINER_MODEL
    if _GLINER_MODEL is None:
        _GLINER_MODEL = GLiNER.from_pretrained("urchade/gliner_small-v2.1")
    return _GLINER_MODEL
```

### LLM Entity Extraction (llm mode)

The LLM extracts named entities with a fixed type taxonomy. Key prompt design decisions:
- **UPPERCASE names** — Forces consistency so "NASA" and "nasa" don't become separate entities
- **Fixed type taxonomy** — Prevents the LLM from inventing types like "TECHNOLOGY" or "THEORY"
- **JSON-only output** — No explanatory text, just parseable data

### Relationship Extraction

**LLM mode (llm/hybrid):** Given the chunk and its extracted entities, the LLM identifies connections (source → target, description, strength 1-10 normalized to 0-1). Only runs if the chunk produced 2+ entities.

**Co-occurrence mode (nlp):** Entities appearing in the same sentence are linked with a co-occurrence relationship (fixed strength 0.5, sentence text as description). Fast but lower quality — no semantic understanding of the relationship type.

### Claims Extraction

Factual statements categorized as FACT, EVENT, STATEMENT, METRIC, or PREDICTION. Claims link to subject entities and optionally to dates — essential for temporal reasoning in retrieval. **Only available in llm and hybrid modes.**

### The Unified Extraction Loop

All passes run in a single loop per document with progress tracking and **skip-on-error resilience**:

```
[1/7] arxiv:2404.16130: From Local to Global: A Graph RAG... (mode=hybrid)
  193 chunks to process
  Chunk 1/193: 5E 3R 2C
  Chunk 2/193: 4E 2R 3C
  ...
  Chunk 150/193: SKIPPED (TimeoutException: read timed out)
  ...
  => 890E, 420R, 310C (2 skipped)
```

**Retry logic** (2 attempts with exponential backoff) handles transient LLM timeouts. Failed chunks are logged with diagnostics but don't crash the pipeline — essential when processing 1,200+ chunks where occasional failures are expected.

### JSON Parsing Robustness

Small models like `qwen2.5:3b` sometimes wrap JSON in markdown code blocks. The `_parse_llm_json()` helper strips markdown wrapping. Parse failures are caught and logged but don't halt the pipeline.

### Language Detection

Each document's language is detected via `langdetect` and stored as metadata (`doc_languages` dict). This is for export and analytics — GLiNER handles multilingual content natively without needing language information.

---

## Cross-Document Entity Merging and Semantic Grouping

This is where multi-source processing becomes valuable — merging entities across documents and grouping near-duplicates.

### Phase 1: Exact-Name Deduplication

**Within each document:** The same entity often appears in multiple chunks. Descriptions are merged with a `|` separator:

```
"JWST" (chunk 1): "The James Webb Space Telescope, launched in 2021"
"JWST" (chunk 3): "JWST operates at the L2 Lagrange point"
→ Merged: "The James Webb Space Telescope, launched in 2021 | JWST operates at the L2 Lagrange point"
```

**Across all documents:** Entities with the same uppercase name from different sources are merged, and two provenance maps are built:

```python
entity_source_map = {
    "NASA": ["arxiv:2304.04869", "web:planetary-voyager"],
    "LARGE LANGUAGE MODELS": ["arxiv:2404.16130", "arxiv:2404.18021", "web:imf-ai-economy"],
}

entity_chunk_map = {
    "NASA": [
        {"chunk_index": 5, "source_id": "arxiv:2304.04869"},
        {"chunk_index": 42, "source_id": "web:planetary-voyager"},
    ],
}
```

The `entity_chunk_map` enables bidirectional entity-chunk navigation in the visualization — click an entity to see the exact text passages it was extracted from.

### What Cross-Source Entities Tell Us

Entities appearing in multiple sources are the **bridge nodes** of the knowledge graph. They connect otherwise isolated topic clusters:

- **NASA** bridges astrophysics (JWST) and space exploration (Voyager)
- **Large Language Models** bridges AI research (GraphRAG), biology (CRISPR-GPT), and economics (IMF)
- **AI/Artificial Intelligence** appears across multiple domains

These bridge entities naturally get high **betweenness centrality** in the graph, which feeds into the graph centrality component of [[Triple-Factor Retrieval]].

### Phase 2: Semantic Entity Grouping

Exact-name matching catches identical entities but misses near-duplicates:
- "GRAPH RAG" vs "GRAPHRAG"
- "LLM" vs "LARGE LANGUAGE MODEL"
- "FTC" vs "FEDERAL TRADE COMMISSION"

The semantic grouping layer uses **embedding similarity** to find and group these near-duplicates:

1. **Embed all entities** using `nomic-embed-text` — each entity is represented as `"NAME (TYPE): description"`
2. **Compute all-pairs cosine similarity** via numpy (NxN matrix)
3. **Preview top-25 similar pairs** — shows the highest-similarity pairs so the threshold can be tuned before grouping
4. **Group transitively** using Union-Find — if A is similar to B and B is similar to C, all three join the same group

```python
SIMILARITY_THRESHOLD = 0.85  # Configurable
```

The **Union-Find data structure** ensures transitive grouping:

```python
class UnionFind:
    def find(self, x):     # Path compression
    def union(self, x, y): # Union by rank
```

For each pair of entities with similarity >= threshold, `union()` joins their groups. After processing all pairs, `find()` reveals the final group membership.

**Key design principle:** Original entities are **never modified**. The grouping is a separate non-destructive overlay:

```python
semantic_entity_groups = [
    {
        "group_id": 0,
        "canonical": "LARGE LANGUAGE MODELS",  # Most-described member
        "members": ["LARGE LANGUAGE MODELS", "LLM", "LLMS"],
        "member_similarities": {"LLM": 0.923, "LLMS": 0.891}
    },
    ...
]
entity_to_semantic_group = {"LLM": 0, "LLMS": 0, "LARGE LANGUAGE MODELS": 0, ...}
```

This preserves the integrity of extraction results while enabling compound node visualization downstream (quarks inside protons — individual entities grouped under a canonical representative).

### Source Provenance in the Output

The multi-document JSON export preserves full provenance:

```json
{
  "extraction_mode": "hybrid",
  "doc_languages": {"arxiv:2404.16130": "en", ...},
  "sources": [
    {
      "source_id": "arxiv:2404.16130",
      "title": "...",
      "content_type": "research_paper",
      "language": "en",
      "entities": [...],
      "relationships": [...],
      "claims": [...]
    }
  ],
  "merged": {
    "entities": [...],
    "relationships": [...],
    "claims": [...],
    "entity_source_map": {"NASA": ["arxiv:2304.04869", "web:planetary-voyager"]},
    "entity_chunk_map": {"NASA": [{"chunk_index": 5, "source_id": "arxiv:2304.04869"}]}
  },
  "semantic_entity_groups": [...],
  "entity_to_semantic_group": {...}
}
```

This provenance carries through to the SQLite database (`source_refs` column on entities) and ultimately to retrieval results, so the Navigator can tell users *where* a piece of knowledge came from.

---

## Scale Characteristics

| Metric | Abstracts Only | Full PDFs (hybrid mode) |
|--------|---------------|------------------------|
| Sources | 7 | 7 |
| Total content | ~20-30K chars | ~595K chars |
| Chunks | 40-60 | 50-1,200+ |
| Entity extraction | LLM (~18s/chunk) | GLiNER (<0.05s/chunk) |
| LLM calls | 150-200 | Relationships + claims only |
| Entities (raw) | 200-400 | Hundreds |
| Entities (merged) | 80-150 | Hundreds |
| Semantic groups | N/A | Configurable (threshold 0.85) |
| Cross-source entities | 5-15 | Depends on content overlap |
| Communities | 8-15 | 300+ |

---

← [[GraphRAG Pipeline Architecture]] | [[Knowledge Graph and Communities]] →
