# Key Learnings and Design Decisions

> Part of [[Phase 1: GraphRAG Engine]]

---

## Overview

Every prototype surfaces surprises. This page documents what we discovered during GraphRAG prototyping — the things that worked differently than expected, the pitfalls we hit, and the architectural decisions that emerged from hands-on experimentation rather than upfront planning.

These learnings directly inform the production architecture.

---

## Prompt Engineering Surprises

### 1. Python Format Strings vs JSON Braces

**The problem:** Our first entity extraction prompt failed immediately with `KeyError: '"name"'`.

**Root cause:** Python's `.format()` interprets `{}` as placeholder braces. Our JSON example in the prompt — `{"name": "...", "type": "..."}` — was being parsed as format placeholders.

**The fix:** Escape all literal braces as `{{` and `}}` in prompt templates:
```python
# Before (broken)
prompt = '... Return JSON: [{"name": "ENTITY", "type": "PERSON"}] ...'

# After (working)
prompt = '... Return JSON: [{{"name": "ENTITY", "type": "PERSON"}}] ...'
```

**Production implication:** Use a proper templating system (Jinja2 with `{% raw %}` blocks) or store prompts as raw strings. Consider a dedicated prompt management layer that handles escaping automatically.

---

### 2. Small Models Wrap JSON in Markdown

**The problem:** `qwen2.5:3b` frequently returns JSON wrapped in markdown code blocks:

````
```json
[{"name": "NASA", "type": "ORGANIZATION"}]
```
````

Instead of raw JSON:
```
[{"name": "NASA", "type": "ORGANIZATION"}]
```

**The fix:** A `_parse_llm_json()` helper that strips markdown wrapping:

```python
def _parse_llm_json(response: str) -> list:
    json_str = response.strip()
    if json_str.startswith("```"):
        json_str = json_str.split("```")[1]
        if json_str.startswith("json"):
            json_str = json_str[4:]
    return json.loads(json_str.strip())
```

**Production implication:** Build a robust JSON parser that handles common LLM output variations. Consider retry logic — if parsing fails, re-prompt with a more explicit instruction like "Return ONLY the JSON array, no markdown formatting."

---

### 3. Entity Name Consistency Requires UPPERCASE

**The problem:** Without explicit instructions, the LLM would return "NASA", "Nasa", "nasa", and "National Aeronautics and Space Administration" as separate entities.

**The fix:** The prompt explicitly says "use UPPERCASE for consistency" and the extraction function calls `.upper()` on all names:

```python
Entity(name=e.get("name", "").upper(), ...)
```

**Production implication:** Consider a more sophisticated entity normalization step — acronym expansion, alias resolution, and fuzzy matching. For MVP, UPPERCASE + exact match deduplication works.

---

## Infrastructure Discoveries

### 4. Ollama Model Swapping is Slow

**The problem:** With `OLLAMA_MAX_LOADED_MODELS=1` (the default), switching between `qwen2.5:3b` (chat) and `nomic-embed-text` (embeddings) caused 10-15 second delays per switch as models were loaded/unloaded from GPU memory.

**The fix:**
```bash
export OLLAMA_MAX_LOADED_MODELS=2
```

This keeps both models in GPU memory simultaneously.

**Memory budget on 8GB machine:**
- `qwen2.5:3b`: ~2GB
- `nomic-embed-text`: ~0.5GB
- Total: ~2.5GB — leaves room for OS and applications

**Production implication:** Docker deployment must set this environment variable. Document minimum memory requirements. For 16GB+ machines, consider larger models (`llama3.1:8b`) for better extraction quality.

---

### 5. NetworkX PageRank Requires scipy

**The problem:** `nx.pagerank()` raised an ImportError — it uses scipy's sparse matrix operations internally, but scipy wasn't in our dependency list.

**The fix:** `pip install scipy`

**Production implication:** Document all transitive dependencies. Use `pip freeze` or `uv pip compile` to lock exact versions. Don't assume that a library's PyPI dependencies cover all optional features you'll use.

---

### 6. sqlite-vec Works Surprisingly Well

**The discovery:** sqlite-vec provides vector storage with cosine similarity search in a single SQLite file — no external service, no Docker container, no API server.

For our scale (~100-500 entities, ~50-200 chunks), query times are imperceptible.

**The JOINs are the real win:** Because vectors live in the same database as entities, communities, and sources, we can do:

```sql
SELECT e.name, e.pagerank, e.source_refs,
       vec_distance_cosine(ee.embedding, ?) as distance
FROM entity_embeddings ee
JOIN entities e ON e.id = ee.entity_id
ORDER BY distance ASC
```

No cross-service calls, no data synchronization, no eventual consistency issues.

**Scaling limit:** For >100K vectors, evaluate pgvector (if already using PostgreSQL) or Qdrant (if you need ANN indexing). Design the storage layer with an abstraction boundary so the retrieval code doesn't care which vector store backs it.

---

## Pipeline Design Learnings

### 7. Triple-Factor Retrieval Beats Pure Semantic Search

**The evidence:** For the query "AI regulation":

| Approach | Top Result | Why It's Wrong/Right |
|----------|-----------|---------------------|
| Pure semantic | EXAMPLE CORP (0.55) | Best text match, but irrelevant entity |
| Triple-factor | LINA KHAN (0.68) | FTC chair — directly relevant AND high PageRank |

The graph centrality component surfaces entities that are **structurally important** — entities that many other entities reference. These tend to be the entities that matter most for answering questions.

**Production implication:** The 60/20/20 weight split should be configurable. Log retrieval results and user satisfaction to tune weights over time.

---

### 8. Community Summaries Add Significant Value

**The discovery:** LLM-generated summaries for each community provide high-level context that the Navigator uses for global questions.

Without community summaries, the Navigator can only answer from individual entity descriptions. With them, it can say *"This cluster is about AI regulation, centered on the FTC's investigation of Microsoft-OpenAI..."* — a level of synthesis that individual entities can't provide.

**Production implication:** Pre-compute community summaries during nightly processing. Store in the `community_summaries` table. Include the top result's community summary in the Navigator's context window.

---

### 9. Content-Type-Aware Temporal Decay is Essential

**The problem:** A single half-life (e.g., 7 days) doesn't work for diverse content. It makes research papers "stale" after two weeks, when they're actually relevant for months.

**The solution:** Store `content_type` with each source and apply different half-lives:

| Content Type | Half-Life | Rationale |
|-------------|-----------|-----------|
| `news` | 7 days | News is highly perishable |
| `research_paper` | 30 days | Papers stay relevant for months |
| `reference` | 365 days | Reference docs are near-permanent |

For entities appearing in multiple content types, use the **longest half-life** — if NASA appears in both a news article and a reference document, it should decay at the reference rate.

**Production implication:** The content type taxonomy and half-life values should be configurable. As more source types are added (podcasts, social media, textbooks), new half-lives will be needed.

---

### 10. Cross-Document Entity Merging Needs Two Phases

**The problem:** Simple global deduplication misses within-document duplicates when entity descriptions differ slightly between chunks.

**The solution:** Two-phase deduplication:
1. **Within each document** — merge entities with same name, combine descriptions
2. **Across all documents** — merge entities globally, build `entity_source_map`

Phase 1 ensures each document contributes a clean, consolidated entity. Phase 2 merges across sources and tracks provenance.

**Production implication:** Consider fuzzy matching for near-duplicates (e.g., "FTC" and "FEDERAL TRADE COMMISSION"). The current exact-name matching works because we uppercase everything, but synonym and acronym resolution would improve quality.

---

### 11. Offline Fallbacks Are Non-Negotiable

**The discovery:** arXiv rate-limits API calls. Web pages go down. Trafilatura extraction sometimes returns too-short content. Without fallbacks, the pipeline would fail unpredictably.

**The solution:** Every source has hardcoded fallback content (~1000-1500 characters). The fetch functions try live sources first and fall back silently with a log message.

**Production implication:** The fallback pattern evolves into a **caching layer**:
1. Nightly processing fetches fresh content
2. If a source is unavailable, use the most recent cached version
3. Track `fetched_at` timestamps to know how stale the cache is
4. Alert if a source has been unavailable for multiple days

---

## Architecture Decisions Validated

| Decision | Status | Evidence |
|----------|--------|---------|
| Ollama for local LLM | Validated | Metal acceleration works, both models fit in 8GB |
| `qwen2.5:3b` for extraction | Validated | Good balance of quality/speed, handles JSON extraction with helper |
| `nomic-embed-text` (768-dim) | Validated | Sufficient quality for entity/chunk similarity, fast inference |
| SQLite + sqlite-vec | Validated | Single-file storage, JOINs across tables, good enough for MVP |
| NetworkX for graph algorithms | Validated | PageRank, centrality, community detection all work correctly |
| Louvain for community detection | Validated | Produces meaningful clusters with multi-source data |
| Triple-factor retrieval | Validated | Better results than pure semantic search |
| 600-char chunks, 100 overlap | Validated | Good balance for entity extraction, entities aren't split |
| Multi-source pipeline | Validated | 7 sources, cross-document entity merge works |
| Content-type-aware decay | Validated | Per-entity half-lives based on source content type |
| Standalone Cytoscape.js HTML | Validated | Better than Jupyter widgets — full browser tab, no extension issues, same lib as production |
| Entity-chunk provenance | Validated | Enables tracing entities back to exact source text, critical for explainability |
| Jupyter for prototyping | Validated | Fast iteration, visible intermediate state, executable documentation |

---

### 12. ipycytoscape Doesn't Work with System-Installed JupyterLab

**The problem:** ipycytoscape (and ipywidgets) were installed in the project's virtual environment, but JupyterLab was installed system-wide via Homebrew. JupyterLab couldn't find the `jupyterlab_widgets` extension — the widget rendered as empty space.

**The solution:** Replaced ipycytoscape entirely with **standalone HTML** using Cytoscape.js CDN. The notebook generates a self-contained HTML file and opens it via `webbrowser.open()`.

This turned out to be strictly better:
- Full browser tab instead of a small Jupyter widget
- No widget extension compatibility issues
- Same Cytoscape.js library that production will use
- Richer interaction model (sidebars, tooltips, chunk expansion)
- Removed two dependencies (ipycytoscape, ipywidgets)

**Production implication:** Jupyter widgets add fragile coupling between Python packages and JupyterLab extensions. For complex visualizations, standalone HTML is more portable and more capable. This also validated our production choice of Cytoscape.js.

---

### 13. Cytoscape.js Silently Fails on Empty Node IDs

**The problem:** After generating the HTML visualization, the graph rendered as a black screen with only the sidebar visible. The JSON was valid (147 elements), the CDN loaded correctly, and there were no JavaScript console errors.

**Root cause:** An entity with an empty string name (`""`, type UNKNOWN) from extraction created a node with an empty ID. Cytoscape.js silently fails when it encounters an empty-string node ID — it doesn't throw an error, it just doesn't render anything.

**The fix:** Filter out nodes with empty or whitespace-only names before building the Cytoscape elements array:

```python
if not node or not node.strip():
    skipped += 1
    continue
```

**Production implication:** Always validate entity names during extraction. Add a post-extraction cleanup step that removes entities with empty names, single-character names, or obviously invalid entries. The silent failure mode makes this particularly dangerous — you get no error, just a broken visualization.

---

### 14. sqlite-vec Virtual Tables Can't Be Dropped Without the Extension

**The problem:** Notebook 02 creates SQLite tables (entities, relationships, etc.) and notebook 03 adds sqlite-vec virtual tables (entity_embeddings, chunk_embeddings). When re-running notebook 02, `DROP TABLE IF EXISTS` on the vec0 virtual tables raised `OperationalError: no such module: vec0` because notebook 02 doesn't load the sqlite-vec extension.

**The fix:** Delete the entire database file (`DB_PATH.unlink()`) before recreating it, instead of trying to drop individual tables.

**Production implication:** sqlite-vec virtual tables have different lifecycle semantics than regular tables. If your application uses multiple entry points that touch the same database, you need either: (a) every entry point loads all required extensions, or (b) a clean-slate approach where you recreate the database. For the notebook prototyping flow, file deletion is the right approach.

---

### 15. Entity-to-Chunk Provenance Must Be Tracked During Extraction

**The problem:** After building the graph, there was no way to trace an entity back to the source text passages it was extracted from. The extraction step produced entities but didn't record *which chunks* each entity came from.

**The solution:** Build an `entity_chunk_map` during extraction that maps entity names to lists of `{chunk_index, source_id}`:

```python
entity_chunk_map: dict[str, list[dict]] = {}
for doc in all_documents:
    result = source_results[doc.source_id]
    for entity in result["entities"]:
        key = entity.name
        entry = {"chunk_index": entity.source_chunk, "source_id": doc.source_id}
        if entry not in entity_chunk_map[key]:
            entity_chunk_map[key].append(entry)
```

This map is saved in `extraction_results.json` and consumed by the visualization to enable click-to-expand chunk browsing.

**Production implication:** Provenance tracking should be a first-class concern from the start. Every derived artifact (entity, relationship, claim, community summary) should trace back to its source evidence. This enables explainability ("why does this entity exist?") and debugging ("where did this wrong entity come from?").

---

## LLM Extraction Performance Benchmarks

During prototyping we benchmarked the per-chunk extraction time for `qwen2.5:3b` running on a Mac mini M1 (8 GB RAM) via Ollama with Metal GPU acceleration. The test used 5 sample chunks from a 26-page arXiv paper (2404.16130, the GraphRAG paper itself).

### Per-Chunk Timing

| Step | Avg Time | Notes |
|------|----------|-------|
| Entity extraction | 14.8s | High variance: 0.9s (sparse chunks) to 49.7s (dense chunks with 16 entities) |
| Relationship extraction | 1.0s | Fast — short prompt, constrained output |
| Claims extraction | 2.1s | Moderate — sometimes produces longer output |
| **Total per chunk** | **17.8s** | Plus 1.5s sleep between LLM calls in the notebook |

### Pipeline Time Estimates (Full PDF Content)

| Scope | Chunks | Estimated Time |
|-------|--------|---------------|
| 1 arXiv paper (GraphRAG, 26 pages) | 193 | ~62 min |
| All 4 arXiv papers | ~1,200 | ~6.4 hours |
| All 7 sources (4 arXiv + 3 web) | ~1,243 | ~6.5 hours |

For comparison, when the pipeline used **abstracts only** (~1,500 chars per paper), all 7 sources produced only 52 chunks and completed in minutes. Switching to full PDF content increased total content from ~20K chars to ~595K chars — a 30x increase.

### Bottleneck Analysis

The dominant bottleneck is **entity extraction on dense chunks**. When the LLM encounters content-rich text (introductions, methodology sections), it generates long JSON arrays with many entities, taking up to 50 seconds per chunk. Sparse chunks (references, figure captions, page headers from PDF extraction) take under 1 second.

### Future Performance Improvement Opportunities

1. **Pre-filter PDF content.** Strip references/bibliography sections, figure captions, page headers/footers, and acknowledgments before chunking. These produce noise entities and waste LLM time. Could reduce chunk count by 30-40%.

2. **Batch processing.** Group multiple short chunks into a single LLM call where feasible. Some chunks from PDF extraction are very short (< 100 chars) and could be merged.

3. **Parallel extraction.** Entity, relationship, and claims extraction for *different chunks* are independent. With `OLLAMA_NUM_PARALLEL > 1` (requires more RAM), multiple chunks could be processed concurrently.

4. **Larger model on better hardware.** On a 16 GB+ machine, `llama3.1:8b` would produce higher-quality extraction (fewer parse errors, better entity boundaries) and may actually be faster per-entity due to fewer retries and cleaner output.

5. **Smarter chunking for PDFs.** The current 600-char fixed-size chunking doesn't account for PDF structure. Section-aware chunking (splitting on headings, skipping boilerplate) would produce more semantically coherent chunks and likely improve extraction quality while reducing count.

6. **Remove sleep between calls.** The 1.5s sleep per chunk (added during debugging) accounts for ~30 min of the total time. It can be removed or reduced in production since Ollama handles sequential requests fine.

7. **Cache extraction results.** If the same paper is re-processed (e.g., after a prompt change), only re-extract chunks whose content changed. Store a content hash per chunk to enable incremental re-extraction.

---

## What We'd Do Differently

1. **Start with multi-source from day one.** The initial single-document prototype produced only 14 entities — too few to see meaningful graph structure. Multi-source should have been the starting point.

2. **Test prompt robustness early.** The brace-escaping and markdown-wrapping issues cost debugging time. A prompt test suite (even just a few examples) would have caught these immediately.

3. **Profile memory earlier.** The `OLLAMA_MAX_LOADED_MODELS` issue only appeared when we started switching between chat and embedding models. Understanding the memory budget upfront would have saved time.

4. **Skip Jupyter widgets for visualization.** Standalone HTML with Cytoscape.js CDN is more capable, more portable, and eliminates the JupyterLab extension compatibility problem entirely. Widgets add fragile coupling that isn't worth it for complex interactive visualizations.

5. **Track provenance from the start.** The entity-to-chunk mapping should have been built into extraction from day one, not retrofitted. Every derived artifact should carry a reference to its source evidence.

---

← [[Triple-Factor Retrieval]] | [[Home]]
