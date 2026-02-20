# Standalone Visualization

> Part of [[Phase 1: GraphRAG Engine]]
> Date: February 17, 2026

> **Phase 2 Update:** This page documents the Phase 1 Cytoscape.js standalone visualization prototype. In Phase 2, the knowledge graph was integrated into the FastAPI frontend and migrated to `3d-force-graph` + `Three.js` WebGL with a 3D spherical world map layout. The scripts described here are retained for historical reference but the active visualization is now served by `src/web/static/js/graph.js`. See [[Phase 2: Design System and Frontend Scaffold]] for current implementation details.

---

## From Notebook to Standalone Scripts

The visualization was originally embedded in notebook 02 as inline HTML generation cells. This created two problems:

1. **Iteration friction.** Any visual change required re-running the entire notebook pipeline (graph construction, community detection, LLM summaries) — a 10-30 minute cycle.
2. **Data coupling.** The visualization logic was tangled with graph construction and SQLite persistence, making it hard to modify one without risking the other.

The solution: extract visualization into standalone scripts that read from SQLite and generate HTML independently. The pipeline now has a clean boundary:

```
Notebooks (pipeline)  →  SQLite (data contract)  →  Scripts (visualization)
```

Regenerating the visualization takes seconds, not minutes.

---

## Architecture

### Scripts

| Script | Purpose | Status |
|--------|---------|--------|
| `src/web/static/js/graph.js` | 3d-force-graph + Three.js WebGL visualization | **Active** (Phase 2) |
| `scripts/generate_viz.py` | Cytoscape.js multi-level drill-down | Deprecated (Phase 1) |
| `scripts/generate_viz_plotly.py` | Plotly fallback (entity or community views) | Deprecated (Phase 1) |
| `scripts/templates/knowledge_graph.html` | Cytoscape.js HTML template with JSON placeholders | Deprecated (Phase 1) |

### Data Flow

```
SQLite (graphrag.db)
  ├─ entities (name, type, pagerank, community_id)
  ├─ relationships (source, target, description, weight)
  ├─ community_summaries (title, summary, key_insights)
  ├─ chunks (content, source_ref)
  ├─ semantic_groups (group_id, canonical, members)
  └─ entity_chunk_map (entity_name, chunk_index, source_ref)
       │
       ▼
generate_viz.py
  ├─ load_entities(), load_relationships(), load_community_summaries()
  ├─ load_chunk_lookup(), load_semantic_groups(), load_entity_chunk_map()
  ├─ prepare_viz_data() → builds multi-level element data + legend
  └─ render_template() → injects JSON into HTML placeholders
       │
       ▼
knowledge_graph.html (standalone, opens in browser)
```

### New SQLite Tables

Two tables were added to notebook 02 to support standalone visualization:

```sql
CREATE TABLE IF NOT EXISTS semantic_groups (
    group_id INTEGER PRIMARY KEY,
    canonical TEXT NOT NULL,
    members TEXT NOT NULL,          -- JSON array
    member_similarities TEXT        -- JSON array
);

CREATE TABLE IF NOT EXISTS entity_chunk_map (
    entity_name TEXT NOT NULL,
    chunk_index INTEGER NOT NULL,
    source_ref TEXT
);
```

Previously, semantic groups and entity-chunk provenance lived only in `extraction_results.json`. Persisting them to SQLite means the visualization script doesn't need the extraction artifacts.

---

## Multi-Level Drill-Down (Phase 1 Prototype)

> **Note:** This section describes the Phase 1 Cytoscape.js prototype layout. Phase 2 migrated to 3D WebGL using `3d-force-graph` + `Three.js` with a spherical world map layout. Nodes float in 3D space around a central origin; interaction is handled through sidebar panels and mouse-based orbital camera control, not expand/collapse of compound nodes. See [[Phase 2: Design System and Frontend Scaffold]] for current implementation.

The visualization presents the knowledge graph at three levels of detail:

### Level 0: Community Overview

The initial view shows **community meta-nodes** — one circle per community, arranged in concentric rings with larger communities toward the center.

| Visual Property | Maps To |
|----------------|---------|
| Node size | Member count (more entities = larger circle) |
| Node color | Community color from 20-color palette |
| Node label | LLM-generated community title |
| Inter-community edges | Aggregated cross-community relationships |

With 40 communities, this gives a high-level map of the knowledge landscape. Inter-community edges (dashed) show cross-topic connections with hover tooltips listing specific relationships.

### Level 1: Community Expansion

Clicking a community meta-node expands it. The entity children appear inside the community circle, arranged in a circular pattern. Semantic groups appear as nested dashed containers.

| Visual Property | Maps To |
|----------------|---------|
| Entity node size | PageRank (20-80px) |
| Entity node color | Community color |
| Intra-community edges | Direct relationships between entities |
| Semantic group container | Dashed lime-green circle grouping similar entities |

The expand triggers a global relayout:
1. Children are placed in a circle inside the expanded community (radius proportional to entity count)
2. The expanded community moves to the center of the viewport
3. All collapsed communities animate outward to form a ring around it
4. This prevents overlaps between the expanded content and neighboring nodes

Clicking the community border or "Collapse All" reverses the expansion.

### Level 2: Chunk Expansion

Clicking an entity inside an expanded community reveals its source text chunks — small cyan nodes arranged in a circle around the entity with dashed edges. Hovering a chunk shows the full text passage in a tooltip.

---

## Layout Strategy

### Why Not Built-In Layouts?

Cytoscape.js provides several built-in layout algorithms (cose, grid, concentric, circle). We tried all of them for the expand/collapse relayout and each failed:

| Layout | Problem |
|--------|---------|
| `cose` (force-directed) | Crashes on compound nodes (`layoutNodes[idToIndex[b]].children` undefined) |
| `grid` | Rectangular arrangement breaks circular visual language |
| `concentric` | Doesn't account for compound node size — expanded community overlaps neighbors |

### The Solution: Manual Positioning

The final approach uses manual trigonometric positioning for top-level relayout:

```javascript
function relayoutTopLevel() {
  // Separate expanded (compound) nodes from collapsed ones
  // Expanded: place at center
  // Collapsed: arrange in a ring outside, radius = expanded bounding box + gap
}

function arrangeInCircle(nodes, cx, cy, radius) {
  // Place each node at angle = 2*PI*i/n
}
```

This guarantees:
- Expanded communities always sit at the center
- Collapsed communities form a clean ring outside with no overlap
- Multiple expanded communities spread around the center with collapsed nodes in an outer ring
- Collapse returns everything to a concentric arrangement by size

Children inside expanded communities use `circle` layout (Cytoscape.js built-in) constrained to the parent's position.

### Initial Layout

Level 0 uses `concentric` layout with `concentric: function(node) { return node.data('size'); }` — larger communities occupy the center rings, smaller ones the outer rings.

---

## Cytoscape.js Lessons Learned (Phase 1)

> **Archived:** The lessons below are specific to the Phase 1 Cytoscape.js implementation, which is now superseded by `3d-force-graph` + `Three.js` WebGL in Phase 2. These remain valuable for understanding the project's evolution and for anyone working with Cytoscape.js compound nodes.

Three bugs were discovered and fixed during development:

### 1. Black Screen (Container Sizing)

**Symptom:** The Cytoscape.js canvas rendered as pure black — no nodes, no edges, nothing.

**Root Cause:** The `#cy` container used `flex: 1` for sizing. Cytoscape.js creates a canvas element that needs explicit pixel dimensions. With flex layout, the computed dimensions were 0x0.

**Fix:** Changed to `position: absolute; top: 0; left: 0; right: 360px; bottom: 0;` — the container now has concrete dimensions derived from the viewport.

### 2. Entity ID Sanitization

**Symptom:** Nodes appeared in the graph but couldn't be selected or interacted with. Some click handlers silently failed.

**Root Cause:** 107 of 466 entities contained characters that break Cytoscape.js CSS selectors: `.#[]():"',\`. For example, "A. YATES", "ARXIV:202310.13848", "CHUNG ET AL." Entity IDs are used as CSS selectors internally by Cytoscape.js.

**Fix:** Added `sanitize_cyto_id()` in `generate_viz.py` that replaces these characters with `_`. Applied to all element IDs, edge source/target, and chunk ref keys. Display labels remain unsanitized.

### 3. Compound Node Layout Crash

**Symptom:** Clicking a community to expand produced `undefined is not an object (evaluating 'o.layoutNodes[o.idToIndex[b]].children')`.

**Root Cause:** The expand function used `metaNode.children()` to get entities for relayout, but entities parented to semantic groups are grandchildren. The `cose` layout received semantic group compound nodes but couldn't find their children in its internal index.

**Fix:** Switched to `metaNode.descendants()` (gets all nested nodes at any depth) and changed from `cose` to `circle` layout which handles compound nodes safely.

### Additional: Cross-Origin Error Masking

Browser `window.onerror` cannot see error details from callbacks invoked by CDN-loaded libraries (cross-origin policy). The initial error handler showed "Script error. Line: 0, Col: 0" — completely useless. Fixed by adding try-catch directly inside the `cy.on('tap', 'node', ...)` handler and displaying errors in the sidebar panel.

---

## Plotly Fallback (Deprecated)

> **Deprecated:** This Plotly fallback was a Phase 1 debugging tool. The Phase 2 production visualization uses `3d-force-graph` + `Three.js` WebGL directly integrated into the FastAPI frontend.

`scripts/generate_viz_plotly.py` provides a simpler alternative when Cytoscape.js debugging is needed or a static view suffices:

```
python scripts/generate_viz_plotly.py --view entity     # Node-level graph
python scripts/generate_viz_plotly.py --view community   # Community meta-graph
```

Uses NetworkX `spring_layout()` for positioning and Plotly `go.Scatter` traces for rendering. Nodes colored by community, sized by PageRank (entity view) or member count (community view). Hover tooltips show entity/community details.

---

## From Notebook Optimization to Standalone

This page supersedes the previous in-notebook visualization optimization work (isolate filtering, community collapsing, chunk dedup, fCOSE layout). Those optimizations were valuable learnings but are now handled differently:

| Previous Approach | Current Approach |
|-------------------|-----------------|
| Inline HTML generation in notebook cells | Standalone `generate_viz.py` script |
| fCOSE CDN layout | `concentric` + manual `arrangeInCircle()` |
| Flat graph (all entities visible) | Multi-level drill-down (communities → entities → chunks) |
| Single-level interaction | Three-level hierarchy with expand/collapse |
| 930 KB → 235 KB optimization | Not applicable — Level 0 shows only ~40 nodes |

The multi-level approach eliminates the size problem entirely. Level 0 shows only community meta-nodes (~40), making the initial render fast. Entity details load on-demand when a community is expanded.

---

<- [[Knowledge Graph and Communities]] | [[Triple-Factor Retrieval]] ->
