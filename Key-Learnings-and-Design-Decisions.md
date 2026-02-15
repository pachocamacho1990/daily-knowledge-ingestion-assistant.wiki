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
| Jupyter for prototyping | Validated | Fast iteration, visible intermediate state, executable documentation |

---

## What We'd Do Differently

1. **Start with multi-source from day one.** The initial single-document prototype produced only 14 entities — too few to see meaningful graph structure. Multi-source should have been the starting point.

2. **Test prompt robustness early.** The brace-escaping and markdown-wrapping issues cost debugging time. A prompt test suite (even just a few examples) would have caught these immediately.

3. **Profile memory earlier.** The `OLLAMA_MAX_LOADED_MODELS` issue only appeared when we started switching between chat and embedding models. Understanding the memory budget upfront would have saved time.

---

← [[Triple-Factor Retrieval]] | [[Home]]
