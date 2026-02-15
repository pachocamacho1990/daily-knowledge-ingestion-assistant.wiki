# Triple-Factor Retrieval

> Part of [[Phase 1: GraphRAG Engine]]

---

## The Core Insight

Pure semantic search answers the question *"What text looks most like my query?"* But that's not the same as *"What's most **relevant** to my query?"*

Relevance is multi-dimensional:
- A **semantically similar** result is about the right topic
- A **temporally relevant** result is current (or timeless, depending on content type)
- A **structurally important** result is a hub in the knowledge graph — an entity that many other entities relate to

DKIA's triple-factor retrieval combines all three into a single score.

---

## The Formula

```
final_score = 0.6 × semantic_similarity + 0.2 × temporal_decay + 0.2 × graph_centrality
```

| Factor | Weight | Signal | Source |
|--------|--------|--------|--------|
| Semantic similarity | 60% | Cosine similarity between query embedding and entity embedding | sqlite-vec |
| Temporal decay | 20% | Freshness based on content type | Content-type-aware half-life formula |
| Graph centrality | 20% | Structural importance in the knowledge graph | Normalized PageRank |

### Why 60/20/20?

Semantic similarity must dominate — if a result isn't about the right topic, temporal freshness and graph importance don't matter. But the 40% from temporal and graph factors is enough to meaningfully **re-rank** results when multiple entities have similar semantic scores.

These weights should be configurable in production. Consider A/B testing different combinations.

---

## Factor 1: Semantic Similarity

### Embedding Model

`nomic-embed-text` via Ollama produces 768-dimensional vectors. Each entity is embedded as a composite string:

```
"NASA (ORGANIZATION): Space agency that leads the JWST mission | Led the Voyager program"
```

This combines the entity name, type, and description — giving the embedding model rich context rather than just the name.

### Vector Search

sqlite-vec stores embeddings and performs cosine distance search:

```sql
SELECT
    e.id, e.name, e.type, e.description, e.pagerank,
    vec_distance_cosine(ee.embedding, ?) as distance
FROM entity_embeddings ee
JOIN entities e ON e.id = ee.entity_id
ORDER BY distance ASC
LIMIT ?
```

Cosine distance is converted to similarity: `similarity = 1 - distance`

### Why sqlite-vec?

For MVP scale (~100-500 entities, ~50-200 chunks):
- No external service needed (no Docker containers for Qdrant/Milvus)
- Single SQLite file contains everything: graph, vectors, metadata
- Sufficient performance for interactive queries
- Simple JOIN with other tables (entities, sources, communities)

**Scaling limit:** For >100K vectors, evaluate pgvector or Qdrant. Design the storage layer with abstraction to allow future migration.

---

## Factor 2: Temporal Decay

### The Half-Life Formula

```python
temporal_score = 0.5 ^ (age_days / half_life)
```

This produces an exponential decay curve:
- At age 0: score = 1.0 (perfectly fresh)
- At 1 half-life: score = 0.5
- At 2 half-lives: score = 0.25
- At 3 half-lives: score = 0.125

### Content-Type-Aware Half-Lives

Not all content ages at the same rate. A breaking news article from last week is stale. A research paper from last month is still current. A reference document from last year is perfectly relevant.

| Content Type | Half-Life | Examples |
|-------------|-----------|----------|
| `news` | 7 days | IMF blog, Quanta Magazine articles |
| `research_paper` | 30 days | arXiv papers (GraphRAG, CRISPR-GPT, etc.) |
| `reference` | 365 days | Planetary Society Voyager article |

### Per-Entity Half-Life Lookup

Each entity knows which sources mentioned it (via `source_refs`). At retrieval time, we look up the content types of those sources and use the **longest half-life**:

```python
def get_half_life_for_entity(entity_id: int) -> float:
    # 1. Get source_refs from entities table
    # 2. Look up content_type from sources table for each source
    # 3. Return max half-life across all source content types
```

Why the maximum? If an entity appears in both a news article (7-day half-life) and a research paper (30-day half-life), the research paper gives it more persistent relevance.

### Decay Curves by Content Type

```
Age    news (7d)   paper (30d)   ref (365d)
  0    1.0000      1.0000        1.0000
  1    0.9057      0.9772        0.9981
  7    0.5000      0.8509        0.9868
 14    0.2500      0.7240        0.9737
 30    0.0584      0.5000        0.9447
 90    0.0002      0.1250        0.8395
365    ~0          ~0            0.5000
```

This means:
- News entities are practically invisible after a month
- Research entities maintain relevance for several months
- Reference entities stay relevant for over a year

---

## Factor 3: Graph Centrality

### Normalized PageRank

PageRank measures global importance in the knowledge graph. An entity is important if important entities point to it.

For retrieval, PageRank is normalized to 0-1 by dividing by the maximum PageRank in the result set:

```python
graph_score = entity_pagerank / max_pagerank
```

### What PageRank Captures

PageRank boosts entities that are **structurally central** to the knowledge — the entities that the rest of the knowledge "flows toward":

- **NASA** has high PageRank because JWST, Voyager missions, ESA partnerships, and Deep Space Network all point to it
- **Large Language Models** has high PageRank because GraphRAG, CRISPR-GPT, and IMF analyses all reference it
- **GPT-5** has high PageRank because OpenAI and Microsoft both point to it

### Why This Beats Pure Semantic Search

Consider the query "AI regulation":

**Semantic-only results:**
1. EXAMPLE CORP (0.55) — mentions "regulation" in description
2. STARTUPXYZ (0.54) — tangentially related
3. TREASURY SECRETARY (0.53) — government official

**Triple-factor results:**
1. SUNDAR PICHAI (0.71) — high PageRank as Google CEO
2. GPT-5 (0.69) — highest PageRank, central AI entity
3. LINA KHAN (0.68) — FTC chair, directly relevant + high PageRank

The triple-factor results are better because they surface entities that are both topically relevant AND structurally important in the knowledge graph. LINA KHAN is directly about AI regulation and has high centrality in the regulatory cluster. Pure semantic search missed her because her description didn't have the best string match.

---

## The Navigator Query Pipeline

The retrieval results feed into a conversational query interface — the Navigator.

### Pipeline

```
User Question
    ↓
1. Triple-factor search → top 5 entities
    ↓
2. Get community context for top result's cluster
    ↓
3. Get related claims for retrieved entities
    ↓
4. Collect source provenance from all results
    ↓
5. Build LLM prompt with entities + community + claims + sources
    ↓
6. Generate answer via qwen2.5:3b
    ↓
Answer (with source attribution)
```

### Source Provenance in Answers

Every entity carries `source_refs` — the list of source documents that mentioned it. The Navigator prompt includes this provenance:

```
RELEVANT ENTITIES:
- NASA (ORGANIZATION): Space agency... [from: arxiv:2304.04869, web:planetary-voyager]
- JWST (PRODUCT): Space telescope... [from: arxiv:2304.04869]

Sources consulted: arxiv:2304.04869, web:planetary-voyager
```

This enables the LLM to reference specific sources in its answers and helps users trace claims back to their origin.

### Cross-Domain Queries

The real test of the multi-source pipeline is queries that should pull from multiple domains:

| Query | Expected Sources |
|-------|-----------------|
| "Role of AI in scientific research" | GraphRAG paper, CRISPR-GPT, IMF analysis |
| "Large-scale observation instruments" | JWST paper, Voyager article |
| "Economic impacts of emerging technologies" | IMF blog, Climate economics |
| "Graph-based knowledge discovery" | GraphRAG paper |

When the retrieval correctly pulls entities from multiple source domains, the Navigator can synthesize cross-domain insights — exactly what DKIA is designed for.

---

## Production Considerations

### Weight Tuning
The 60/20/20 split is a starting point. In production:
- Log retrieval results and user feedback
- A/B test different weight combinations
- Consider query-type-aware weights (factual queries might want higher semantic weight; exploratory queries might want higher graph weight)

### Temporal Freshness
In the prototype, `content_age_days` defaults to 0 (all content is "fresh"). In production:
- Use `fetched_at` from the sources table
- Compute actual age at query time
- The temporal factor will naturally prioritize recent ingestion over older content

### Embedding Updates
When new sources are ingested nightly:
- New entities get embedded and added to sqlite-vec
- Existing entities may get updated descriptions (from new source mentions)
- Re-embed updated entities to reflect merged descriptions

---

← [[Knowledge Graph and Communities]] | [[Key Learnings and Design Decisions]] →
