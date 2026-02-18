# Phase 2: Design System and Frontend Scaffold

**Dates:** February 18, 2026
**Status:** Completed
**Branch:** `feature/design-system-integration`

---

## Overview

Phase 2 bridges the gap between prototyping (notebooks) and production by establishing the visual foundation and application shell. Rather than jumping straight into refactoring notebook code into modules, this phase prioritizes the user-facing interface to ground all future development in a coherent design language.

**What was accomplished:**
1. Integrated the **Koine Design System** into the project
2. Scaffolded the **FastAPI application** with Jinja2 templates
3. Built the **Navigator and Visualization pane** empty states with full design system fidelity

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
  assets/logos/     -> 4 variants: full, reduced, minimal, glyph (dark + light)
  assets/favicons/  -> Complete favicon set (ico, png 16-512, apple-touch)
  styles/global.css -> 500+ lines: CSS custom properties, 3 themes, animations, typography
  docs/components.md -> Component specs: buttons, cards, inputs, nav, modals, toasts
  tailwind.config.js -> Tailwind 4 preset mapping all Koine tokens
```

---

## Frontend Scaffold

### Architecture

```
Split-pane layout:
  Left (~40%):  Navigator -- conversational chat interface
  Right (~60%): Visualization Platform -- knowledge graph (Cytoscape.js)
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

### Why Tailwind CSS v4?

The design system's Tailwind preset was authored for v4. The CSS-first config format is forward-compatible and the Koine tokens map cleanly to v4's extended theme syntax.

---

## What Comes Next

With the design system and frontend shell established, the next steps are:
1. **Connect Navigator to Ollama** -- route chat messages to the LLM backend
2. **Integrate Cytoscape.js** -- populate the visualization pane with the knowledge graph
3. **Refactor notebooks into modules** -- extract pipeline logic into `src/` packages

---

<- [[Phase 1: GraphRAG Engine]] | Next Phase ->
