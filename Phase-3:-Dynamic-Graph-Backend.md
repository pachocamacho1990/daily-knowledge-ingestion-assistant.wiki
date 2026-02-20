# Phase 3: Dynamic Graph Backend

**Dates:** February 20, 2026
**Status:** Completed
**Branches:** `feature/dynamic-graph-backend`
**PRs:** [#7](https://github.com/pachocamacho1990/daily-knowledge-ingestion-assistant/pull/7)

---

## Overview

Following the Phase 2 scaffold, the `3d-force-graph` visualization in the frontend was consuming static JSON data exported from the GraphRAG notebooks as a bridging state. In Phase 3, we dynamically connected the backend `graphrag.db` database pipeline straight to the frontend.

Whenever the GraphRAG notebooks (01 and 02) execute and update the SQLite database, reloading the web app transparently recalculates and loads the updated graph data via a high-performance FastAPI endpoint, completely removing the need for intermediary script exports.

## Solution Architecture

```mermaid
flowchart TD
    subgraph Frontend ["Frontend (Browser)"]
        UI["graph.js\n(3d-force-graph)"]
    end

    subgraph Backend ["FastAPI Backend (src/main.py)"]
        Router["/api/graph/data\n(graph.py)"]
        Service["graph_service.py"]
        Cache[("In-Memory Cache")]
    end

    subgraph Storage ["Data Layer"]
        DB[(graphrag.db\nSQLite)]
        Notebooks["GraphRAG\nNotebooks\n(01, 02)"]
    end

    Notebooks -- "Extract & Load" --> DB
    UI -- "fetch('/api/graph/data')" --> Router
    Router -- "Extract Nodes/Edges" --> Service
    Service -- "Cache Miss" --> DB
    DB -- "Raw Data" --> Service
    Service -- "Prepare Cytoscape/3d-force-graph Data" --> Cache
    Cache -- "Cached JSON Payload" --> Router
    Router -- "Response" --> UI

    style Notebooks fill:#3a5a3a,stroke:#c9a84c,color:#fff
    style Cache fill:#3a5060,stroke:#6a8090,color:#fff
    style DB fill:#5a2a00,stroke:#8a6015,color:#fff
```

## Key Achievements

1. **Service Layer Extraction:** Refactored procedural logic out from `scripts/generate_viz.py` into `src/services/graph_service.py` to decouple database I/O, node/edge Math computations, and scaling formulas from the endpoint itself.
2. **FastAPI Endpoints:** Created the `src/api/graph.py` router serving the `/api/graph/data` JSON endpoint. Wired this into `src/main.py` gracefully with API prefixing.
3. **mtime Caching mechanism:** Engineered an extremely simple, reactive in-memory cache technique using Python's `os.path.getmtime()` on the SQLite database file.
   - If the DB file's modification timestamp hasn't changed, the endpoint serves the cached dictionary instantly.
   - If the timestamp differs (i.e. if the Data Ingestion pipeline just finished a new run), the API invalidates the cache, builds a fresh model computationally, stores it, and returns the result.
4. **Resilience & Safe Null-handling:** Prevented runtime `TypeError` issues involving `NoneType` values extracted from SQL by assigning fallback integer values where math operators expect numbers.
5. **Testing Suite:** Instantiated robust automated tests with `pytest` and `httpx`.
   - Setup `conftest.py` with an ephemeral logic-mirroring local SQLite instance.
   - Wrote unit testing validations for node counts and specific expected structures within `test_graph_service.py` and `test_api_graph.py`.

## Key Learnings & Design Refinements
1. **Semantic Coloring Beats Thematic Purity:** We initially configured the WebGL 3D graph to inherit dynamic jewel tones or pastel colors from the `data-theme` active on the page. However, in dense, 3D interactive visualizations, subtle themes obscured the user's ability to easily tell which communities were expanded vs. collapsed. **The Fix:** We stripped out the thematic color palettes from the graph rendering engine and implemented a strict, accessible "Traffic Light" semantic system: **Pure Red** (`#ff0000`) for inactive nodes, **Pure Green** (`#00ff00`) for active/expanded nodes, and **Blue** for physical text chunks. All accompanying side-panel legends were wired to sync perfectly with these explicit states.
2. **Interactive Toggles:** Data visualization scaling required letting users organically remove noisy data. We wired HTML toggle pills directly to the `/api/graph/data` endpoint, enabling parameters like `include_orphans=False` and `min_community_size=2` to trigger immediate backend recalculations and frontend re-renders.

## What Comes Next

With the visualization decoupled statically from extraction logs and served natively via REST APIs over the master SQLite database:
1. **Connect Navigator Chat to Ollama:** Link user text queries to context retrieval.
2. **Fully Migrate Notebooks:** Convert extraction procedures inside Notebook 01 over to standard python module `src/services/ingestion.py` executing overnight on an APScheduler.

---

<- [[Phase 2: Design System and Frontend Scaffold]] | Next Phase ->
