# Key Learnings and Design Decisions

> Part of [[Phase 1: GraphRAG Engine]]

---

## Overview

Every prototype surfaces surprises. This page documents what we discovered during GraphRAG prototyping — the things that worked differently than expected, the pitfalls we hit, and the architectural decisions that emerged from hands-on experimentation rather than upfront planning.

These learnings directly inform the production architecture.

> **Phase 1 vs Phase 2 Note:** The learnings below are from the Phase 1 prototyping phase using Jupyter notebooks and Cytoscape.js. Many of the Cytoscape.js-specific issues (canvas sizing, entity ID sanitization for CSS selectors, compound node layout crashes) were resolved in Phase 2 by migrating to `3d-force-graph` + `Three.js` WebGL visualization. The broader architectural learnings (extraction resilience, semantic entity grouping, content-type-aware temporal decay, triple-factor retrieval) remain highly relevant.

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

**Production implication:** The semantic entity grouping layer (learning #18) now addresses the fuzzy matching gap. Entities like "FTC" and "FEDERAL TRADE COMMISSION" are grouped by embedding similarity without modifying the original entities.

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
| `nomic-embed-text` (768-dim) | Validated | Sufficient quality for entity/chunk similarity and semantic grouping |
| GLiNER for NER | Validated | ~300x faster than LLM, multilingual, zero-shot entity types match project schema |
| Hybrid extraction mode | Validated | Best trade-off: GLiNER speed for entities + LLM quality for relationships/claims |
| SQLite + sqlite-vec | Validated | Single-file storage, JOINs across tables, good enough for MVP |
| NetworkX for graph algorithms | Validated | PageRank, centrality, community detection all work correctly |
| Leiden for community detection | Validated | Guarantees well-connected communities; replaced Louvain which can produce disconnected clusters |
| Triple-factor retrieval | Validated | Better results than pure semantic search |
| 600-char chunks, 100 overlap | Validated | Good balance for entity extraction, entities aren't split |
| Multi-source pipeline | Validated | 7 sources, cross-document entity merge works |
| Full PDF extraction | Validated | 60x more content per paper, dramatically better entity coverage |
| Content-type-aware decay | Validated | Per-entity half-lives based on source content type |
| Standalone HTML visualization | Validated | Better than Jupyter widgets — full browser tab, no extension issues. Phase 2 migrated to `3d-force-graph` + `Three.js` WebGL |
| Entity-chunk provenance | Validated | Enables tracing entities back to exact source text, critical for explainability |
| Semantic entity grouping | Validated | Non-destructive overlay catches near-duplicates exact matching misses |
| Jupyter for prototyping | Validated | Fast iteration, visible intermediate state, executable documentation |

---

### 12. ipycytoscape Doesn't Work with System-Installed JupyterLab

**The problem:** ipycytoscape (and ipywidgets) were installed in the project's virtual environment, but JupyterLab was installed system-wide via Homebrew. JupyterLab couldn't find the `jupyterlab_widgets` extension — the widget rendered as empty space.

**The solution:** Replaced ipycytoscape entirely with **standalone HTML** using Cytoscape.js CDN. The notebook generates a self-contained HTML file and opens it via `webbrowser.open()`.

This turned out to be strictly better:
- Full browser tab instead of a small Jupyter widget
- No widget extension compatibility issues
- Richer interaction model (sidebars, tooltips, chunk expansion)
- Removed two dependencies (ipycytoscape, ipywidgets)

**Production implication:** Jupyter widgets add fragile coupling between Python packages and JupyterLab extensions. For complex visualizations, standalone HTML is more portable and more capable.

> **Phase 2 Update:** The production frontend further evolved this approach by integrating the visualization directly into the FastAPI application using `3d-force-graph` + `Three.js` WebGL, eliminating standalone HTML generation entirely. Graph data is served as static JSON and rendered in the browser as a 3D spherical world map.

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

### 16. spaCy Is Incompatible with Python 3.14 — GLiNER Is the Better Choice

**The problem:** When the extraction pipeline needed fast NER (to avoid ~18s/chunk LLM calls for entities), spaCy was the obvious first choice. However, spaCy depends on pydantic v1, which fails to build on Python 3.14. The spaCy team hasn't released a pydantic v2 compatible version.

**The solution:** GLiNER (`urchade/gliner_small-v2.1`) — a zero-shot NER model that:
- Works on Python 3.14 with no compatibility issues
- Is **multilingual by default** — a single 166 MB model handles English, Spanish, and more (no per-language model downloads like spaCy's `en_core_web_sm`)
- Specifies entity types **at inference time** — our project schema (`person`, `organization`, etc.) maps directly to GLiNER labels
- Runs on CPU at ~300x the speed of LLM entity extraction

**Production implication:** GLiNER is a strictly better fit than spaCy for this use case. It removes the dependency on language-specific model downloads, works across Python versions, and the zero-shot approach means entity types can be changed without retraining. The trade-off is that it may miss entities that a fine-tuned model would catch, but for our use case (diverse cross-domain content), zero-shot generality is more important than domain-specific precision.

---

### 17. Hybrid Extraction Is the Sweet Spot

**The discovery:** Pure LLM extraction produces the highest quality but is prohibitively slow at scale (~18s/chunk, ~6.5 hours for all 7 sources with full PDFs). Pure NLP extraction is fast (<0.1s/chunk) but produces lower-quality relationships (co-occurrence only) and no claims.

Hybrid mode is the sweet spot:
- **Entities via GLiNER** — Fast, good quality, multilingual
- **Relationships via LLM** — High quality semantic understanding of how entities relate
- **Claims via LLM** — Factual statements that NLP can't extract

| Mode | Entity Speed | Relationship Quality | Claims | Overall |
|------|-------------|---------------------|--------|---------|
| `llm` | ~14.8s/chunk | High | Yes | Best quality, slowest |
| `nlp` | <0.05s/chunk | Low (co-occurrence) | No | Fastest, lowest quality |
| `hybrid` | <0.05s/chunk | High | Yes | Best trade-off |

The per-chunk saving is ~15s (entity extraction dominates LLM time). For 1,200 chunks, this saves ~5 hours.

**Production implication:** Make extraction mode configurable. Default to hybrid, but allow users to switch to `nlp` for quick iterations or `llm` for maximum quality. The mode flag is a single variable change.

---

### 18. Semantic Entity Grouping Must Be Non-Destructive

**The problem:** Exact-name entity merging misses near-duplicates like "GRAPH RAG" vs "GRAPHRAG" or "LLM" vs "LARGE LANGUAGE MODEL". The initial instinct was to merge these into a single entity, but that would:
1. Lose information about how different sources refer to the same concept
2. Make it impossible to undo bad merges
3. Corrupt the entity-chunk provenance map

**The solution:** A **non-destructive overlay** — semantic groups are a separate data structure that sits alongside the original entities:

```python
semantic_entity_groups = [
    {"group_id": 0, "canonical": "LARGE LANGUAGE MODELS",
     "members": ["LARGE LANGUAGE MODELS", "LLM", "LLMS"],
     "member_similarities": {"LLM": 0.923, "LLMS": 0.891}}
]
entity_to_semantic_group = {"LLM": 0, "LLMS": 0, "LARGE LANGUAGE MODELS": 0}
```

Original entities, relationships, claims, and provenance maps remain unchanged. The grouping can be used for:
- **Compound node visualization** — render grouped entities as nested nodes (quarks inside protons)
- **Improved deduplication scoring** — boost entities that appear under multiple aliases
- **Alias resolution** — map alternate names to canonical forms

**The threshold (0.85)** was tuned using the top-25 similar pairs preview. Setting it too low (0.7) would group unrelated entities; too high (0.95) would miss most near-duplicates.

**Union-Find enables transitive grouping:** If "LLM" ~ "LARGE LANGUAGE MODEL" and "LARGE LANGUAGE MODEL" ~ "LARGE LANGUAGE MODELS", all three join the same group. Without transitive closure, indirect matches would be missed.

**Production implication:** Always preserve raw data and build derived structures as overlays. This enables A/B testing of different thresholds, undo functionality, and debugging. The non-destructive approach is more work upfront but prevents data loss.

---

### 19. Full PDFs Produce 30x More Content — Requires Pipeline Resilience

**The discovery:** Switching from arXiv abstracts (~1.5K chars) to full PDF extraction via pymupdf (~90K chars per paper) increased total content from ~20K to ~595K characters. This was essential for entity coverage but introduced new challenges:

1. **LLM timeouts** on dense chunks (methodology sections, tables) that produce large JSON outputs
2. **PDF artifacts** — page headers, footers, figure captions, and bibliography entries that produce noise entities
3. **Processing time** increased from minutes to hours for full LLM extraction

**The solution:** Three resilience mechanisms:
- **Retry logic** (2 attempts with exponential backoff) handles transient timeouts
- **Skip-on-error** — failed chunks are logged with diagnostics but don't crash the pipeline
- **Source limits** (`ARXIV_LIMIT`/`WEB_LIMIT`) enable single-source debugging

```
Chunks: 191 succeeded, 2 skipped
  [arxiv:2404.16130] chunk 45: TimeoutException: read timed out
  [arxiv:2404.16130] chunk 112: TimeoutException: read timed out
```

**Production implication:** Any pipeline processing 1,000+ chunks must be resilient to individual failures. Log everything for post-hoc analysis. Consider pre-filtering PDF content to strip references, figure captions, and acknowledgments — this could reduce chunk count by 30-40%.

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

### 20. Cytoscape.js Compound Nodes Need Size Filtering (Phase 1)

> **Archived:** This learning is specific to the Phase 1 Cytoscape.js implementation. Phase 2 uses `3d-force-graph` + `Three.js` which does not use compound nodes.

**The problem:** Semantic entity groups vary wildly in size — from 2-member pairs to a 366-member author-name mega-cluster. Rendering all groups as compound containers would produce a few massive containers that dominate the layout and make the graph unusable.

**The solution:** A `MAX_COMPOUND_SIZE = 15` filter that only creates compound nodes for groups with 2-15 valid graph members. This excludes 4 of 123 groups while keeping 119 that are visually meaningful.

Additionally, groups where fewer than 2 members exist as valid graph nodes are silently skipped — this handles the case where grouped entities were filtered out during graph construction (e.g., empty-name entities).

**The data flow:** Semantic groups are exported from notebook 01 as a JSON structure, loaded in notebook 02, converted to Cytoscape.js compound parent nodes (setting `parent: "sg-{id}"` on child entity nodes), and injected into the HTML via placeholder substitution. The `buildSemanticGroupHtml()` JS function renders member lists with similarity scores in the sidebar.

**Production implication:** Any visualization feature that involves grouping variable-size collections needs a size cap. The cap should be configurable and the filtering should be transparent (print how many groups were excluded and why). The COSE layout handles compound nodes well, but performance degrades with very large containers.

---

### 21. Cytoscape.js Canvas Needs Explicit Pixel Dimensions (Phase 1)

**The problem:** The Cytoscape.js visualization rendered as a pure black screen — no nodes, no edges, no errors in the console. The JSON data was valid (verified by Plotly rendering of the same data), the CDN loaded correctly, and the Cytoscape.js initialization completed without errors.

**Root cause:** The `#cy` container used CSS `flex: 1` for sizing. Cytoscape.js creates an HTML5 canvas element internally that requires explicit pixel dimensions. With flex layout, the computed dimensions were 0x0 — a valid state that produces no error, just a 0x0 canvas.

**The fix:**
```css
/* Before (broken — canvas computes to 0x0) */
#cy { flex: 1; }

/* After (working — container has concrete dimensions) */
#cy {
  position: absolute;
  top: 0;
  left: 0;
  right: 360px;  /* sidebar width */
  bottom: 0;
}
```

**Debugging approach:** Created a minimal test (3 hardcoded nodes, no template) — worked fine. Then used the template with minimal data — sidebar rendered but canvas was black. This isolated the problem to CSS layout, not data or library issues.

**Production implication:** Always verify that the Cytoscape.js container has non-zero pixel dimensions before initialization. Use `getBoundingClientRect()` as a sanity check. This is the #1 cause of "blank graph" bugs and produces zero error output.

---

### 22. Entity IDs Must Be Sanitized for Cytoscape.js CSS Selectors (Phase 1)

**The problem:** Nodes rendered in the graph but click handlers silently failed for ~23% of entities. Some operations like `cy.getElementById()` returned empty collections for nodes that were visually present.

**Root cause:** 107 of 466 entities contained characters that break Cytoscape.js CSS selectors: `.#[]():"',\`. Examples: "A. YATES", "ARXIV:202310.13848", "CHUNG ET AL.", "CRISPR-CAS9 (GENE EDITING)". Cytoscape.js uses node IDs as CSS selectors internally — `cy.$('#A. YATES')` is interpreted as ID `A` with class `YATES`.

**The fix:**
```python
import re
_CYTO_UNSAFE = re.compile(r'[.#\[\]():"\',\\]')
def sanitize_cyto_id(name: str) -> str:
    return _CYTO_UNSAFE.sub('_', name)
```

Applied to all element IDs, edge source/target references, and chunk ref keys. Display labels remain unsanitized — users see the original names.

**Production implication:** Any system that uses user-generated strings as CSS selectors or DOM IDs must sanitize them. This includes entity names, tags, categories — anything that flows from data into the DOM. The safest approach is a whitelist (alphanumeric + hyphen + underscore) rather than a blacklist.

---

### 23. Cytoscape.js `cose` Layout Crashes on Compound Nodes with Grandchildren (Phase 1)

**The problem:** Clicking a community node to expand its children threw: `undefined is not an object (evaluating 'o.layoutNodes[o.idToIndex[b]].children')`.

**Root cause:** The expand function used `metaNode.children()` to get the entities for relayout, then ran the `cose` layout on them. But entities parented to semantic groups are **grandchildren** of the community node, not direct children. `children()` returned the semantic group containers, and `cose` tried to process them as regular nodes — it looked for their children in its internal `layoutNodes` index and crashed because compound nodes aren't indexed the same way.

**The fix:**
```javascript
// Before (crashes — misses grandchildren, cose can't handle compound nodes)
metaNode.children().layout({ name: 'cose' }).run();

// After (works — gets all descendants, circle handles compounds safely)
var descendants = metaNode.descendants();
descendants.filter('node[type != "SEMANTIC_GROUP"]').layout({
  name: 'circle',
  ...
}).run();
```

`descendants()` traverses the full compound node hierarchy. `circle` layout positions nodes without trying to process parent-child relationships internally.

**Production implication:** When working with Cytoscape.js compound nodes, always use `descendants()` instead of `children()` for layout operations. Avoid `cose` layout on collections that contain compound/parent nodes — it assumes all nodes are leaf nodes. `circle`, `grid`, and `concentric` are safe alternatives.

---

### 24. Cross-Origin Error Masking Hides Real Cytoscape.js Errors (Phase 1)

**The problem:** When a community click handler threw an error, `window.onerror` reported: "Script error. Line: 0, Col: 0" — completely useless for debugging.

**Root cause:** The browser's same-origin policy prevents `window.onerror` from seeing error details for exceptions thrown inside callbacks invoked by scripts loaded from a different origin (the Cytoscape.js CDN). The error is real, but its message, file, and line number are masked.

**The fix:** Add try-catch directly inside the event handler:
```javascript
cy.on('tap', 'node', function(e) {
  try {
    // ... click handling logic ...
  } catch(err) {
    document.getElementById('node-info').innerHTML =
      '<div style="color:red">Click Error: ' + err.message + '</div>';
  }
});
```

This catches the error before it propagates to `window.onerror`, giving the real error message in the UI.

**Production implication:** Any web app that uses CDN-loaded libraries must handle errors inside callbacks, not rely on global error handlers. `window.onerror` is useful for same-origin errors but worthless for CDN callback errors. For production, load Cytoscape.js from the same origin (bundled or self-hosted) to get full error details in global handlers.

---

### 25. Built-In Cytoscape.js Layouts Don't Account for Compound Node Size (Phase 1)

**The problem:** After expanding a community (which becomes a large compound node containing children), the `concentric` relayout of top-level nodes produced overlaps. The expanded community's bounding box was much larger than its original meta-node, but the layout positioned it as if it were still small.

**Root cause:** Cytoscape.js built-in layouts (`cose`, `concentric`, `grid`) calculate node positions based on declared dimensions (width/height style properties), not the actual rendered size of compound nodes. A compound node's rendered size is the bounding box of its children — which is only known after the children are placed — but the layout uses the node's style dimensions.

**The fix:** Manual trigonometric positioning for top-level relayout:
```javascript
function relayoutTopLevel() {
  // 1. Measure actual bounding box of expanded communities
  // 2. Place expanded at center
  // 3. Calculate outer ring radius = expanded bbox + gap
  // 4. Arrange collapsed nodes in ring at that radius
}

function arrangeInCircle(nodes, cx, cy, radius) {
  nodes.forEach(function(n, i) {
    var angle = (2 * Math.PI * i) / nodes.length;
    n.position({ x: cx + radius * Math.cos(angle), y: cy + radius * Math.sin(angle) });
  });
}
```

**Production implication:** For any visualization with expand/collapse of compound nodes, do not rely on built-in layouts for the parent-level positioning. Calculate positions manually based on actual bounding boxes. This is more code but guarantees no overlaps.

---

## What We'd Do Differently

1. **Start with multi-source from day one.** The initial single-document prototype produced only 14 entities — too few to see meaningful graph structure. Multi-source should have been the starting point.

2. **Test prompt robustness early.** The brace-escaping and markdown-wrapping issues cost debugging time. A prompt test suite (even just a few examples) would have caught these immediately.

3. **Profile memory earlier.** The `OLLAMA_MAX_LOADED_MODELS` issue only appeared when we started switching between chat and embedding models. Understanding the memory budget upfront would have saved time.

4. **Skip Jupyter widgets for visualization.** Standalone HTML is more capable, more portable, and eliminates the JupyterLab extension compatibility problem entirely. Phase 2 further validated this by moving to `3d-force-graph` + `Three.js` WebGL directly integrated into the FastAPI frontend.

8. **Extract visualization from notebooks immediately.** Embedding HTML generation in notebook cells creates a 10-30 minute iteration cycle for visual changes. Standalone scripts reading from SQLite regenerate in seconds. The data contract (SQLite schema) should be the boundary from day one.

5. **Track provenance from the start.** The entity-to-chunk mapping should have been built into extraction from day one, not retrofitted. Every derived artifact should carry a reference to its source evidence.

6. **Use hybrid extraction from the start.** Pure LLM extraction was the natural first approach, but it took two iterations (abstracts → full PDFs → realization that LLM extraction doesn't scale) to arrive at the hybrid model. If we'd benchmarked extraction speed before switching to full PDFs, we would have integrated GLiNER earlier.

7. **Design for non-destructive overlays from the start.** The semantic entity grouping works well as a separate overlay, but if we'd established this pattern earlier, the cross-document merge itself could also be an overlay, making the entire pipeline more composable and debuggable.

---

← [[Triple-Factor Retrieval]] | [[Algorithm Reference]] →
