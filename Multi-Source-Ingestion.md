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

### arXiv Fetching

For academic papers, we use the `arxiv` Python client to fetch abstracts by paper ID:

```python
client = arxiv.Client()
search = arxiv.Search(id_list=["2404.16130"])
results = list(client.results(search))
content = f"{paper.title}.\n{paper.summary}"
```

We only use titles + abstracts (not full PDFs) for two reasons:
1. Abstracts are sufficient for entity extraction at prototype scale
2. Full papers would overwhelm a 3B-parameter model's context window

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

For each chunk, three LLM extraction passes run sequentially:

### Pass 1: Entities

The LLM extracts named entities with a fixed type taxonomy:

```
PERSON | ORGANIZATION | LOCATION | EVENT | PRODUCT | DATE | MONEY | CONCEPT
```

Prompt structure:
```
You are an expert at extracting named entities from text.
Extract all named entities... Return ONLY valid JSON array.
[examples]
TEXT: {chunk}
JSON OUTPUT:
```

Key design decisions in the prompt:
- **UPPERCASE names** — Forces consistency so "NASA" and "nasa" don't become separate entities
- **Fixed type taxonomy** — Prevents the LLM from inventing types like "TECHNOLOGY" or "THEORY"
- **JSON-only output** — No explanatory text, just parseable data

### Pass 2: Relationships

Given the chunk AND its extracted entities, the LLM identifies connections:

```
ENTITIES: NASA, JWST, ESA, L2
TEXT: {chunk}
```

Only runs if the chunk produced 2+ entities. Each relationship has a strength score (1-10) normalized to 0-1.

### Pass 3: Claims

Factual statements extracted independently (no entity list needed):

```
FACT | EVENT | STATEMENT | METRIC | PREDICTION
```

Claims link to subject entities and optionally to dates — essential for temporal reasoning in retrieval.

### The Unified Extraction Loop

All three passes run in a single loop per document with progress tracking:

```
[1/7] arxiv:2404.16130: From Local to Global: A Graph RAG...
  3 chunks to process
  Chunk 1/3: 5E 3R 2C
  Chunk 2/3: 4E 2R 3C
  Chunk 3/3: 3E 0R 1C
  => 12E, 5R, 6C
```

A `time.sleep(0.5)` between LLM calls prevents overwhelming Ollama on memory-constrained machines.

### JSON Parsing Robustness

Small models like `qwen2.5:3b` sometimes wrap JSON in markdown code blocks:

````
```json
[{"name": "NASA", "type": "ORGANIZATION", ...}]
```
````

The `_parse_llm_json()` helper handles this:

```python
def _parse_llm_json(response: str) -> list:
    json_str = response.strip()
    if json_str.startswith("```"):
        json_str = json_str.split("```")[1]
        if json_str.startswith("json"):
            json_str = json_str[4:]
    return json.loads(json_str.strip())
```

Parse failures are caught and logged but don't halt the pipeline — a chunk that fails extraction is simply skipped.

---

## Cross-Document Entity Merging

This is the key innovation that makes multi-source processing valuable.

### Two-Phase Deduplication

**Phase 1: Within each document.** The same entity often appears in multiple chunks of the same document. Descriptions are merged with a `|` separator:

```
"JWST" (chunk 1): "The James Webb Space Telescope, launched in 2021"
"JWST" (chunk 3): "JWST operates at the L2 Lagrange point"
→ Merged: "The James Webb Space Telescope, launched in 2021 | JWST operates at the L2 Lagrange point"
```

**Phase 2: Across all documents.** Entities with the same uppercase name from different sources are merged, and an `entity_source_map` is built:

```python
entity_source_map = {
    "NASA": ["arxiv:2304.04869", "web:planetary-voyager"],
    "LARGE LANGUAGE MODELS": ["arxiv:2404.16130", "arxiv:2404.18021", "web:imf-ai-economy"],
}
```

### What Cross-Source Entities Tell Us

Entities appearing in multiple sources are the **bridge nodes** of the knowledge graph. They connect otherwise isolated topic clusters:

- **NASA** bridges astrophysics (JWST) and space exploration (Voyager)
- **Large Language Models** bridges AI research (GraphRAG), biology (CRISPR-GPT), and economics (IMF)
- **AI/Artificial Intelligence** appears across multiple domains

These bridge entities naturally get high **betweenness centrality** in the graph, which feeds into the graph centrality component of [[Triple-Factor Retrieval]].

### Source Provenance in the Output

The multi-document JSON export preserves full provenance:

```json
{
  "sources": [
    {
      "source_id": "arxiv:2404.16130",
      "title": "...",
      "content_type": "research_paper",
      "entities": [...],
      "relationships": [...],
      "claims": [...]
    }
  ],
  "merged": {
    "entities": [...],
    "relationships": [...],
    "claims": [...],
    "entity_source_map": {
      "NASA": ["arxiv:2304.04869", "web:planetary-voyager"]
    }
  }
}
```

This provenance carries through to the SQLite database (`source_refs` column on entities) and ultimately to retrieval results, so the Navigator can tell users *where* a piece of knowledge came from.

---

## Scale Characteristics

| Metric | Typical Range | Notes |
|--------|--------------|-------|
| Sources | 7 | 4 arXiv + 3 web |
| Total content | 20-30K chars | With fallbacks; live fetch may be larger |
| Chunks | 40-60 | At 600-char chunk size |
| LLM calls | 150-200 | 3 passes × chunks (minus skipped relationship passes) |
| Runtime | 8-15 min | On Mac mini M1, 8GB RAM |
| Entities (raw) | 200-400 | Before deduplication |
| Entities (merged) | 80-150 | After two-phase dedup |
| Cross-source entities | 5-15 | Entities in 2+ sources |

---

← [[GraphRAG Pipeline Architecture]] | [[Knowledge Graph and Communities]] →
