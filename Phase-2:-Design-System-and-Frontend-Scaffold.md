# Phase 2: Design System and Frontend Scaffold

**Dates:** February 18 -- 19, 2026
**Status:** Completed
**Branches:** `feature/design-system-integration`, `feature/frontend-enhancements`
**PRs:** [#3](https://github.com/pachocamacho1990/daily-knowledge-ingestion-assistant/pull/3), [#5](https://github.com/pachocamacho1990/daily-knowledge-ingestion-assistant/pull/5)

---

## Overview

Phase 2 bridges the gap between prototyping (notebooks) and production by establishing the visual foundation and application shell. Rather than jumping straight into refactoring notebook code into modules, this phase prioritizes the user-facing interface to ground all future development in a coherent design language.

**What was accomplished:**
1. Integrated the **Koine Design System** into the project
2. Scaffolded the **FastAPI application** with Jinja2 templates
3. Built the **Navigator and Visualization pane** empty states with full design system fidelity
4. Integrated the **Knowledge Graph** from the prototype into the frontend with Koine theming
5. Migrated visualization from 2D Cytoscape.js to **3D WebGL** using `3d-force-graph` + `Three.js` with a spherical world map layout
6. Implemented **dual Dark/Light mode** themes with dynamic illumination, high-contrast typography, and glassmorphism elements
7. Optimized rendering performance: O(D) adjacency lookups, CSS viewport transforms, GC-friendly render loops

---

## Koine Design System

The Koine Design System is a custom design language built around three sacred motifs from Pentecost iconography:

| Motif | Meaning | Where It Appears |
|-------|---------|-----------------|
| **The Dove** | Intelligence, the AI agent | Logo, loading states, AI response indicators |
| **The Flame** | Active knowledge, seven capabilities | Buttons, progress, processing states, badges |
| **Connected Nodes** | Knowledge graph, community | Visualization, relationship displays, navigation |

### Design Language

- **Color palette**: Gold and cream on dark surfaces -- "candlelight in a cathedral"
- **Typography**: Cormorant Garamond (display), DM Sans (body), Libre Baskerville (accents)
- **Motion**: Warm, gentle, deliberate -- never sharp or mechanical
- **Themes**: Dark (default), Light (parchment), Liturgical Red (special states)

### Assets Included

```
design-system/
  README.md                -> Design system overview and usage guide
  manifest.json            -> Design system metadata and version
  assets/logos/            -> 4 variants: full, reduced, minimal, glyph (dark + light)
  assets/favicons/         -> Complete favicon set (ico, png 16-512, apple-touch)
  styles/global.css        -> 500+ lines: CSS custom properties, 3 themes, animations, typography
  tokens/                  -> Design tokens (colors, motion, spacing, typography)
    └── themes/            -> Theme overrides (dark.json, light.json, liturgical.json)
  docs/components.md       -> Component specs: buttons, cards, inputs, nav, modals, toasts
  tailwind.config.js       -> Tailwind 4 preset mapping all Koine tokens
```

---

## Frontend Scaffold

### Architecture

```
Split-pane layout:
  Left (~40%):  Navigator -- conversational chat interface
  Right (~60%): Visualization Platform -- 3D WebGL knowledge graph (3d-force-graph + Three.js)
```

Running locally via FastAPI + Uvicorn with hot-reload. No Docker needed during active development.

### Files Created

| File | Purpose |
|------|---------|
| `src/main.py` | FastAPI app with routes and static mounts |
| `src/web/templates/base.html` | Shell template: favicons, CSS, split-pane layout |
| `src/web/templates/navigator.html` | Navigator + Visualization with inline SVG logos |
| `src/web/static/css/app.css` | Application styles using Koine CSS custom properties |
| `pyproject.toml` | Python dependencies (FastAPI, Uvicorn, Jinja2) |
| `tailwind.config.js` | Root Tailwind config using design-system preset |
| `package.json` | Node.js dev dependencies (tailwindcss 4, @tailwindcss/cli) |

### Design System Integration Points

- **Navbar**: Minimal dove SVG + `.koine-wordmark` title
- **Welcome state**: Reduced dove+flames SVG with `koine-glow-pulse` animation
- **Visualization placeholder**: Full logo (dove, flames, people, knowledge graph edges)
- **Suggestion cards**: Using Koine card specs (surface-primary, border-subtle, radius-lg)
- **Input area**: Koine input specs (border-default, focus-ring, text-primary)
- **Animations**: `koine-fade-in`, `koine-fade-in-up`, `koine-stagger` entrance sequences
- **Favicons**: Full set served from `/design-system/assets/favicons/`

---

## Knowledge Graph Integration

The knowledge graph prototype from Phase 1 (`notebooks/knowledge_graph.html`) was integrated into the Visualization pane and migrated from Cytoscape.js to a 3D WebGL graph powered by `3d-force-graph` + `Three.js` with a spherical world map layout and full Koine Design System theming.

### Data Pipeline

The hardcoded JavaScript data from the prototype was extracted into a static JSON file:

| Data | Count | Description |
|------|-------|-------------|
| Meta-elements | 42 | Community nodes + inter-community edges |
| Communities | 40 | Full entity sets, internal edges, semantic groups |
| Chunk texts | 96 | De-duplicated source document chunks |
| Entity chunk refs | 158 | Maps entities → source chunks |
| Community summaries | 40 | Titles, summaries, key insights per community |
| Semantic groups | 18 | Groupings of semantically similar entities |

**File:** `src/web/static/data/graph_data.json` (207KB)

### Koine Color Remapping

The prototype used 20 bright categorical colors (`#e6194b`, `#3cb44b`, etc.). These were replaced with a 15-color warm palette harmonized with Koine's candlelight aesthetic:

| Slot | Color | Name | Origin |
|------|-------|------|--------|
| 0 | `#c9a84c` | Gold | `--koine-gold-400` |
| 1 | `#daa540` | Flame amber | `--koine-flame-medium` |
| 2 | `#a06218` | Deep amber | `--koine-gold-700` |
| 3 | `#c97a20` | Burnt orange | `--koine-flame-deep` |
| 4 | `#8b6b3a` | Tawny gold | Custom |
| 5 | `#7a8a5a` | Sage green | Custom |
| 6 | `#5a7a9a` | Slate blue | `--koine-info` |
| 7 | `#8a5a6a` | Dusty rose | Custom |
| 8 | `#6a5a8a` | Muted plum | Custom |
| 9 | `#5a8a7a` | Teal sage | Custom |
| 10 | `#9a7a5a` | Warm khaki | Custom |
| 11 | `#7a6a4a` | Dark bronze | Custom |
| 12 | `#a08060` | Sandstone | Custom |
| 13 | `#6a8090` | Steel blue | Custom |
| 14 | `#8a7060` | Mocha | Custom |

Community `N` gets `KOINE_PALETTE[N % 15]`. Colors remap at load time before `3d-force-graph` init. In Dark Mode, the palette uses warm candlelight golds; in Light Mode, it shifts to deep jewel tones for high contrast against the parchment background.

### 3D Node Visual Encoding

The `3d-force-graph` WebGL visualization uses Three.js spheres as the primary node geometry. Visual differentiation is achieved through:

- **Node size**: Proportional to PageRank (global importance in the knowledge graph)
- **Node color**: Community assignment (15-color Koine palette, theme-aware)
- **Node position**: Force-directed physics simulation in 3D space with gravity toward origin
- **Ghosting effect**: Reduced opacity for non-highlighted nodes during hover interaction
- **High-contrast text labels**: Outline rendering for readability on both light and dark 3D backgrounds
- **Chunk coloring**: Non-expanded nodes use a calm uniform base color; expanded community nodes adopt their community palette color

> **Historical note:** The Phase 1 Cytoscape.js prototype used distinct 2D shapes per entity type (diamond, hexagon, etc.). The 3D migration replaced these with uniform spheres, using size and color as the primary visual encoding channels.

### Sidebar Components

The prototype's sidebar was reimplemented as a **floating glassmorphism panel** within the Visualization pane:

- **Node Info Panel** — entity details (PageRank, degree centrality, betweenness, description)
- **Community Summary Box** — title, summary, key insights per community
- **Chunk Panel** — expandable source text cards with click-to-expand
- **Legend** — color-coded community list with click-to-focus
- **Controls** — Fit, Collapse All, Reset buttons
- **Stats Bar** — static counts (40 communities · 158 entities · 96 chunks)
- **Level Indicator** — shows current drill-down depth (Level 0/1/2)

### DS Consistency Audit

All graph components were verified against Koine Design System patterns:

| Area | Token/Pattern | Status |
|------|---------------|--------|
| Sidebar background | `rgba(10,10,14,0.82)` + `backdrop-filter: blur(24px)` | ✅ Matches glassmorphism spec |
| Typography | DM Sans (body), JetBrains Mono (labels), Cormorant Garamond (headings) | ✅ Correct font stack |
| Border colors | `--koine-border-subtle` (`#1a1608`) | ✅ Uses token |
| Gold accents | `--koine-gold-400` for highlights, selection, controls | ✅ Uses token |
| Text hierarchy | accent → secondary → tertiary via Koine text tokens | ✅ Uses tokens |
| Scrollbar styling | `--koine-gold-500` thumb on transparent track | ✅ Matches spec |
| Motion | `--koine-transition-fast`, `--koine-transition-normal` | ✅ Uses tokens |
| Spacing | Consistent 12/16/20px rhythms matching Koine space scale | ✅ Uses scale |
| Dark theme | All surfaces use `--koine-surface-*` and `--koine-dark-*` | ✅ Correct |

### Files Created/Modified

| File | Type | Purpose |
|------|------|---------|
| `src/web/static/data/graph_data.json` | New | Extracted graph data (207KB) |
| `src/web/static/css/graph.css` | New | Graph sidebar, legend, tooltip styles, 3D canvas |
| `src/web/static/js/graph.js` | New | 3d-force-graph + Three.js WebGL logic, Koine palette, sidebar, theme-aware rendering |
| `src/web/templates/base.html` | Modified | Added `{% block extra_css %}` |
| `src/web/templates/navigator.html` | Modified | Graph canvas + floating sidebar |
| `.gitignore` | Modified | Un-ignore `src/web/static/data/` |

---

## 3D WebGL Migration

### Why 3d-force-graph over Cytoscape.js?

The Phase 1 prototype used Cytoscape.js for 2D visualization. During Phase 2, we migrated to `3d-force-graph` (built on Three.js) for several reasons:

1. **True 3D rendering** -- nodes float in 3D space around a central origin, creating a spherical world map effect that better represents the high-dimensional nature of knowledge graphs
2. **Force-directed physics** -- the library handles layout automatically via physics simulation (repulsive forces, gravity, damping), eliminating the need for manual trigonometric positioning that Cytoscape.js required for compound nodes
3. **Performance at scale** -- WebGL rendering handles hundreds of nodes smoothly without the CSS selector overhead that caused issues with Cytoscape.js
4. **Orbital camera** -- users rotate and zoom the sphere naturally via mouse/trackpad, creating an intuitive exploration experience

### Spherical World Map Layout

Nodes are geometrically arranged in 3D space around origin `(0, 0, 0)`. The force simulation applies:
- **Repulsive forces** between all nodes (prevents overlap)
- **Gravity** pulling toward origin (prevents drift)
- **Damping** for convergence stability

A semi-transparent wireframe sphere overlay creates the "planetary data model" aesthetic.

### Dual Theme Support

The visualization dynamically adapts to Dark and Light modes without page reloads:

| Theme | Background | Node Colors | Text Labels |
|-------|-----------|-------------|-------------|
| **Dark** | Deep space (`#08080e`) | Warm candlelight golds from Koine palette | Gold outlines on dark |
| **Light** | Parchment (`#fdf9f0`) | Deep jewel tones (high contrast) | Dark outlines on light |

Theme changes trigger `reinitGraphStyles()` which recolors all nodes and edges instantly.

### Camera Viewport Handling

When the sidebar expands, the 3D globe needs to visually re-center in the remaining viewport space. Early attempts using 3D camera panning caused the globe to wobble and tilt off-axis. The solution: apply a 2D CSS `translateX` transform to the WebGL canvas container, preserving the rotational pivot at `(0, 0, 0)`.

---

## Performance Optimizations

### Adjacency Hover Lookups: O(E) to O(D)

The original hover implementation scanned all edges on every mouse move to find adjacent nodes. This was refactored to use a pre-computed adjacency list (`linksByNode`), reducing hover complexity from O(E) (all edges) to O(D) (node degree).

### GC-Friendly Render Loops

String interpolation and `Array` reallocations inside the animation frame render loop caused garbage collection stutter. These were replaced with pre-allocated objects and cached computations outside the hot path.

### Node Ghosting

During hover, non-adjacent nodes are "ghosted" (reduced opacity) to create focus. This uses the `3d-force-graph` node/link styling callbacks rather than full scene redraws.

---

## Key Decisions

### Why design system first?

Rather than refactoring notebooks into modules (the original Phase 2 plan), we prioritized the frontend shell because:

1. **Visual grounding** -- having a real interface makes all subsequent backend work more tangible
2. **Design consistency** -- establishing the token system early prevents ad-hoc styling later
3. **Parallel development** -- the frontend can evolve independently from the backend pipeline
4. **Motivation** -- seeing the product take shape keeps development momentum

### Why not Docker yet?

During active UI development, `uvicorn --reload` gives instant feedback on every save. Docker adds a build step that slows iteration. Docker will be introduced when:
- Neo4j/ArangoDB or other services are needed
- A stable deployment is desired
- Multi-container orchestration becomes necessary

### Why hardcoded graph data?

The graph data is currently extracted into a static JSON file rather than served dynamically because:
1. The backend GraphRAG pipeline hasn't been refactored into modules yet
2. Static data enables frontend development without a running database
3. The JSON structure is already the target format for the future API endpoint
4. Easy to A/B test different datasets during UI iteration

### Why Tailwind CSS v4?

The design system's Tailwind preset was authored for v4. The CSS-first config format is forward-compatible and the Koine tokens map cleanly to v4's extended theme syntax.

---

## What Comes Next

With the design system, frontend shell, and knowledge graph visualization established, the next steps are:
1. **Connect Navigator to Ollama** -- route chat messages to the LLM backend
2. **Refactor notebooks into modules** -- extract pipeline logic into `src/` packages
3. **Dynamic graph data** -- serve graph data from API instead of static JSON
4. **Add search** -- full-text search over entity labels and descriptions

---

<- [[Phase 1: GraphRAG Engine]] | Next Phase ->
