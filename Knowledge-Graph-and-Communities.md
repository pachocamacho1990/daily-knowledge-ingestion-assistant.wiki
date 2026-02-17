# Knowledge Graph and Communities

> Part of [[Phase 1: GraphRAG Engine]]

---

## From Flat Data to Structure

After [[Multi-Source Ingestion]] produces entities, relationships, and claims, this stage transforms that flat data into a **graph structure** that reveals the hidden topology of knowledge — which entities are most important, which bridge different domains, and what natural topic clusters emerge.

This is implemented in `02_graph_construction_communities.ipynb`.

---

## Building the Graph

### NetworkX DiGraph

We use a directed graph because relationships have directionality:
- "NASA **leads** the JWST mission" is not the same as "JWST **leads** NASA"
- "OpenAI **develops** GPT-5" captures the creator→product relationship

```python
G = nx.DiGraph()

# Entities become nodes with rich metadata
G.add_node("NASA",
    type="ORGANIZATION",
    description="...",
    source_refs='["arxiv:2304.04869", "web:planetary-voyager"]',
    num_sources=2
)

# Relationships become weighted edges
G.add_edge("NASA", "JWST",
    description="NASA leads the JWST mission",
    weight=0.9
)
```

Every node carries its **source provenance** — the list of source documents that mentioned it. Nodes appearing in multiple sources (`num_sources > 1`) are cross-domain bridge entities.

---

## Graph Metrics

Three centrality metrics are computed, each revealing different aspects of entity importance:

### PageRank

**What it measures:** Global importance based on the structure of incoming connections. An entity is important if it's pointed to by other important entities.

**Why it matters for DKIA:** PageRank identifies the entities that the knowledge naturally "flows toward." In a knowledge graph about AI and space, "NASA" has high PageRank because many entities (missions, telescopes, scientists) point to it.

**Implementation:** `nx.pagerank(G, weight="weight")` — uses edge weights (relationship strength) to influence importance propagation.

### Degree Centrality

**What it measures:** The fraction of other nodes each node is connected to. High degree = highly connected hub.

**Why it matters:** Degree centrality finds entities that participate in the most relationships, regardless of the importance of their neighbors.

### Betweenness Centrality

**What it measures:** How often a node lies on the shortest path between other nodes. High betweenness = bridge between clusters.

**Why it matters for DKIA:** This is the metric that identifies **cross-domain connectors**. An entity like "LARGE LANGUAGE MODELS" that bridges the AI cluster, the biology cluster (CRISPR-GPT), and the economics cluster (IMF analysis) will have high betweenness centrality. These are exactly the entities the Navigator should highlight when users ask about connections between topics.

### How Metrics Feed into Retrieval

The **PageRank score** becomes the graph centrality component of [[Triple-Factor Retrieval]]:

```
final_score = 0.6 × semantic_similarity + 0.2 × temporal_decay + 0.2 × graph_centrality
                                                                         ↑ PageRank
```

This ensures that structurally important entities get boosted in search results, even if their text description isn't the closest semantic match.

---

## Community Detection

### The Leiden Algorithm

Communities are clusters of entities that are more densely connected to each other than to the rest of the graph. We use the **Leiden algorithm** — a modularity optimization method that guarantees well-connected communities. Unlike Louvain (which can produce internally disconnected communities), Leiden adds a refinement phase ensuring every community is well-connected. The algorithm:

1. Assigns each node to its own community
2. Iteratively moves nodes to neighboring communities if it increases modularity
3. Repeats until no improvement is possible

```python
# Convert NetworkX graph to igraph for Leiden
import igraph as ig
import leidenalg

G_ig = ig.Graph.from_networkx(G_undirected)
partition = leidenalg.find_partition(G_ig, leidenalg.ModularityVertexPartition, weights="weight")
```

The algorithm runs on an **undirected** version of the graph (community structure is about clustering, not directionality).

### What Communities Reveal

With 7 diverse sources, Leiden typically produces 8-15 communities. Examples:

| Community | Theme | Key Members |
|-----------|-------|-------------|
| C0 | AI Products & Companies | GPT-5, OpenAI, Microsoft, Goldman Sachs |
| C1 | AI Regulation | FTC, Lina Khan, Federal Trade Commission |
| C2 | Space Telescopes | JWST, NASA, ESA, L2, Carina Nebula |
| C3 | Gene Editing | CRISPR-GPT, Cas9, GPT-4, guide RNA |
| C4 | Climate Economics | EU ETS, ECB, carbon pricing, green bonds |
| C5 | Neuroscience | Hippocampus, visual cortex, Alzheimer's |
| C6 | Voyager Program | Voyager 1, Voyager 2, Golden Record, Carl Sagan |

Singleton communities (1 member) indicate isolated entities — often artifacts from extraction rather than meaningful knowledge nodes.

### Modularity Score

The quality of the partition is measured by **modularity** (range -0.5 to 1.0). Values above 0.3 indicate meaningful community structure. Our pipeline typically achieves 0.35-0.50.

### LLM-Generated Community Summaries

Following GraphRAG methodology, each community gets an LLM-generated summary:

```python
CommunitySummary(
    community_id=0,
    title="AI Products and Enterprise Strategy",
    summary="This community centers on the development and commercialization of AI...",
    key_entities=["GPT-5", "OPENAI", "MICROSOFT"],
    key_insights=[
        "GPT-5 is developed by OpenAI and integrated into Microsoft's product suite",
        "Financial markets react positively to AI advancements",
        ...
    ]
)
```

The LLM receives:
- All entity descriptions in the community
- All intra-community relationships
- Relevant claims (up to 10)

And produces a structured summary with a title, executive summary, and key insights.

**Why this matters:** Community summaries enable the Navigator to answer **global questions** like *"What are the main themes?"* without scanning every entity. It can read 8-15 community summaries instead of 80-150 entity descriptions.

---

## Interactive Visualization

![DKIA Knowledge Graph — Interactive Cytoscape.js visualization showing community-colored nodes, PageRank sizing, and sidebar with entity details and community summaries](knowledge-graph.png)

### Why Standalone HTML, Not ipycytoscape

We initially implemented visualization using [ipycytoscape](https://github.com/cytoscape/ipycytoscape) — a Jupyter widget wrapping Cytoscape.js. However, we hit a **JupyterLab widget compatibility issue**: JupyterLab installed system-wide (via Homebrew) couldn't see `ipywidgets` installed in the project's virtual environment, so the widget rendered as empty space.

Rather than debug JupyterLab extension plumbing, we switched to **standalone HTML** using Cytoscape.js CDN directly. This turned out to be strictly better:
- Opens in a full browser tab via `webbrowser.open()` — more screen real estate
- No widget dependencies or JupyterLab version coupling
- The same Cytoscape.js library we'll use in production
- Richer interaction (sidebar panels, tooltips, chunk expansion) that widgets can't easily provide

### Visual Encoding

Every visual property carries meaning:

| Visual Property | Maps To | Logic |
|----------------|---------|-------|
| **Node color** | Community membership | 15-color palette, one per community |
| **Node size** | PageRank | 20px (lowest) to 80px (highest), linearly scaled |
| **Node shape** | All ellipse (circle) | Uniform shape for visual clarity |
| **Edge direction** | Relationship direction | Arrow from source → target |
| **Edge opacity** | — | 60% to reduce visual clutter |

### Layout: fCOSE

We use the [fCOSE](https://github.com/iVis-at-Bilkent/cytoscape.js-fcose) (fast Compound Spring Embedder) layout — a force-directed algorithm loaded via CDN that:
- Pushes unconnected nodes apart (`nodeRepulsion: 8000`)
- Pulls connected nodes together (`idealEdgeLength: 100`)
- Applies gravity to keep the graph compact (`gravity: 0.25`)
- Tiles disconnected components neatly (`packComponents: true`)
- Handles compound/parent nodes (semantic groups) with constraint-based positioning
- Accounts for label dimensions (`nodeDimensionsIncludeLabels: true`)

fCOSE was chosen over the built-in COSE layout because it properly tiles disconnected subgraphs, supports compound node hierarchies, and uses spectral initialization for O(n log n) performance. See [[Visualization Optimization]] for the full rationale.

### Interaction

- **Click** an entity node to expand its source text chunks as satellite nodes, and see its community summary in the sidebar
- **Click** a community in the legend to focus that cluster and see its LLM-generated summary (title, executive summary, key insights)
- **Hover** over a chunk node to see the full text in a tooltip
- **Click** a chunk card in the sidebar to highlight the corresponding node in the graph
- **Drag** nodes to rearrange the layout
- **Zoom** to explore dense clusters
- **Fit / Re-layout / Reset** controls in the sidebar

### Entity-to-Chunk Provenance

A key feature of the visualization is **bidirectional entity-chunk navigation**. When you click an entity:

1. Its source text chunks appear as small cyan nodes arranged in a circle around the entity
2. Dashed cyan edges connect the entity to its chunks
3. Hovering over a chunk node shows the full text passage in a tooltip
4. The sidebar shows expandable chunk cards with source IDs

This closes the loop between abstract knowledge (entities in the graph) and concrete evidence (the exact text passages they were extracted from). You can trace any entity back to the words that created it.

The provenance data flows through the pipeline as an `entity_chunk_map` — a dict mapping entity names to lists of `{chunk_index, source_id}` references, built during extraction in notebook 01 and consumed by the visualization in notebook 02.

### Community Summaries in the Visualization

Because the visualization runs as the final step in notebook 02 (after LLM community summaries are generated and stored in SQLite), each community's summary is embedded directly in the HTML. This means:

- The **legend** shows each community's LLM-generated title (e.g., "Voyager 1 Space Exploration Community") rather than just "C40"
- Clicking a **community in the legend** shows the full summary in the sidebar: title, executive summary, key insights, and member list
- Clicking an **entity node** shows its community summary below the entity details

This connects the graph-level structure (communities) with the LLM-level understanding (what each community means).

### Community Legend

A color-coded legend in the sidebar maps community colors to their LLM-generated titles with member counts. Clicking any community entry focuses the graph on that cluster and displays the full summary.

### Semantic Entity Group Compound Nodes

Notebook 01 produces **semantic entity groups** — clusters of entities with similar embeddings (e.g., "GRAPH RAG" / "GRAPHRAG", "LLM" / "LARGE LANGUAGE MODEL"). These are a non-destructive overlay: original entities are preserved, and the grouping sits alongside them as a separate data structure.

The visualization renders these groups as **Cytoscape.js compound/parent nodes** — "quarks inside protons." Member entities are visually nested inside a dashed lime-green container:

| Visual Property | Maps To |
|----------------|---------|
| **Dashed border** | Semantic group container (`:parent` selector) |
| **Lime-green color** (`#bfef45`) | Distinguishes groups from community colors |
| **Round-rectangle shape** | Visually distinct from entity ellipses |
| **Label at top** | Canonical entity name for the group |

#### Size Filtering

Not all semantic groups are suitable for compound visualization. A `MAX_COMPOUND_SIZE = 15` filter excludes oversized groups that would wreck the layout. In typical runs:
- 119 of 123 groups pass the filter
- 4 groups are excluded (366, 43, 37, 23 members — mostly large author-name clusters)
- Groups with fewer than 2 valid graph members are also skipped

#### Interaction

- **Click a compound container:** Sidebar shows the canonical name, member count, full member list with cosine similarity scores, and highlights the group's children
- **Click an entity inside a compound container:** Normal entity info appears (PageRank, community summary, chunk expansion) plus a **semantic group badge** showing which group it belongs to, with the member list and similarity scores
- **Existing features preserved:** Chunk expansion, community legend, background reset all work unchanged

#### Data Flow

```
Notebook 01: semantic_entity_groups + entity_to_semantic_group
    → extraction_results.json
        → Notebook 02: cyto_semantic_groups dict
            → SEMANTIC_GROUPS_JSON placeholder in HTML
                → JavaScript: buildSemanticGroupHtml() + parent node tap handler
```

The fCOSE layout handles compound nodes natively — a node with `parent: "sg-{id}"` is automatically positioned inside its parent container.

---

## SQLite Schema

Everything is persisted to `graphrag.db` for use by notebook 03 (embeddings + retrieval):

### Tables

```sql
sources          -- Ingested documents with metadata
entities         -- Nodes with PageRank, centrality, community, source_refs
relationships    -- Edges with descriptions and weights
claims           -- Factual statements linked to entities
community_summaries  -- LLM-generated cluster summaries
chunks           -- Source text chunks with source_ref provenance
```

### Key Design Decisions

**Source provenance on entities:** Each entity row stores `source_refs` (JSON array of source_ids) and `num_sources`. This enables provenance-aware retrieval — when the Navigator returns an entity, it can tell the user *which sources* mentioned it.

**Chunks linked to sources:** Each chunk stores `source_ref` pointing back to the `sources` table. This connects text chunks to their origin document through the entire pipeline.

**Community summaries as a table:** Pre-computed summaries are stored rather than generated on-the-fly. The overnight processing pipeline generates these once; the Navigator reads them many times.

### Indexes

```sql
idx_entities_name        -- Fast entity lookup by name
idx_entities_community   -- Fast community member queries
idx_relationships_source -- Fast outgoing edge queries
idx_relationships_target -- Fast incoming edge queries
idx_chunks_source        -- Fast chunk-by-source queries
idx_sources_source_id    -- Fast source lookup
```

---

← [[Multi-Source Ingestion]] | [[Visualization Optimization]] →
