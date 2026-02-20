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

![DKIA Knowledge Graph — Interactive 3D WebGL visualization powered by 3d-force-graph + Three.js, showing a spherical world map with community-colored nodes, PageRank sizing, and sidebar with entity details and community summaries](knowledge-graph.png)

The visualization prototype from notebook 02 was initially extracted into standalone scripts using Cytoscape.js (see [[Standalone Visualization]] for Phase 1 historical details). In Phase 2, this was integrated into the FastAPI frontend and migrated to `3d-force-graph` + `Three.js` WebGL with a 3D spherical world map layout. See [[Phase 2: Design System and Frontend Scaffold]] for current implementation details.

### 3D Spherical Layout

The 3D WebGL visualization renders the knowledge graph as a spherical world map with force-directed physics:

- **Nodes float in 3D space** around a central origin, repelled by each other and pulled toward center by gravity
- **Spherical geometry:** All nodes are rendered as Three.js spheres, sized by PageRank
- **Community coloring:** Nodes colored from a 15-color Koine palette based on community assignment
- **Orbital camera:** User controls rotation and zoom via mouse; camera orbits the spherical graph
- **Sidebar interaction:** Node/entity details, community summaries, and chunk expansion are shown in a floating sidebar panel
- **Ghosting:** Non-highlighted nodes are faded (reduced opacity) during interaction for focus
- **High-contrast labels:** Text labels rendered with outlines for readability on both light and dark 3D backgrounds

### Visual Encoding

| Visual Property | Maps To |
|----------------|---------|
| **Node color** | Community membership (15-color Koine palette, theme-aware) |
| **Node size** | PageRank (global importance) |
| **Node geometry** | Three.js spheres |
| **Edge lines** | Relationship connections (Three.js line segments) |
| **Opacity** | Highlight state (full opacity for focused, ghosted for background) |

### Layout Algorithm

The `3d-force-graph` uses a physics-based force-directed algorithm:

- **Repulsive forces:** Nodes push each other apart (inverse-square law)
- **Gravity:** All nodes pulled toward the origin (0, 0, 0)
- **Damping:** Velocity damping prevents oscillation and speeds convergence
- **3D space:** Nodes arrange in full 3D volume, naturally forming community clusters through edge-weight cohesion

No manual positioning is needed -- the physics simulation naturally spreads nodes while maintaining community cohesion through edge weights.

### Entity-to-Chunk Provenance

Clicking an entity node in the 3D graph (or selecting it in the sidebar) shows its source text chunks in the sidebar panel. Chunk cards are expandable to reveal full text passages. This closes the loop between abstract knowledge (entities) and concrete evidence (text passages).

> **Phase 1 note:** The Cytoscape.js prototype rendered chunks as satellite nodes orbiting entities. Phase 2 uses sidebar panels for a cleaner, more scalable interaction model.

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

← [[Multi-Source Ingestion]] | [[Standalone Visualization]] →
