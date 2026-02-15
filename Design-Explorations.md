# Design Explorations

> Part of [[Phase 0: Research and Vision]]

---

## Why Three Concepts?

Before building anything, we explored three distinct visual identities for the split-pane Navigator + Visualization Platform interface. Each concept takes a different metaphor for the experience of navigating knowledge, and each makes different trade-offs between density, warmth, and structure.

The concepts are fully self-contained HTML mockups that can be opened in any browser. No external dependencies — everything is inline CSS and JavaScript.

**Location:** `docs/design-concepts/`

**User has not yet chosen a direction.** The concepts serve as a reference palette for when frontend development begins.

---

## Concept A: The Observatory

> *"An astronomer scanning the information universe"*

**File:** `concept-a-observatory.html`

### Visual Identity

| Element | Choice |
|---------|--------|
| **Metaphor** | Space observatory — scanning the information cosmos for signals |
| **Background** | Deep void black (#0a0e1a) with dark surface layers (#111827) |
| **Accent** | Warm amber (#f5a623) — the glow of discovered knowledge |
| **Text** | Starlight off-white (#e8eaf0) against dark backgrounds |
| **Typography** | Inter (interface) + JetBrains Mono (data/code) |
| **Graph style** | Constellation map — nodes glow in nebula tones (purples, blues, teals, corals) against dark canvas |

### Mood

Contemplative. Intelligent. Expansive. The dark background creates a sense of infinite space, and important information **glows** against the quiet darkness. The amber accent draws the eye to what matters.

This concept says: *"Signal in the silence."* The knowledge graph feels like a star chart, with clusters of entities forming constellations.

### Best For
- Users who want a focused, distraction-free environment
- Evening/nighttime use (easy on the eyes)
- Emphasizing the "exploration" aspect of knowledge navigation

---

## Concept B: The Morning Edition

> *"A bespoke newspaper published by your AI editor each morning"*

**File:** `concept-b-morning-edition.html`

### Visual Identity

| Element | Choice |
|---------|--------|
| **Metaphor** | Personal newspaper — crafted, warm, ritualistic |
| **Background** | Warm cream (#faf8f4) — parchment-like |
| **Accent** | Editorial red (#c0392b) for highlights, section blue (#2c5f8a) for navigation |
| **Text** | Black ink (#1a1a1a) on warm backgrounds |
| **Typography** | Playfair Display (serif headlines) + Source Sans 3 (body) + IBM Plex Mono (code) |
| **Graph style** | Editorial reds and section blues on warm background — the graph feels like an infographic in a quality newspaper |

### Mood

Warm. Editorial. Curated. This concept evokes the ritual of the morning newspaper — something crafted overnight specifically for you, laid out with care.

This concept says: *"A publication of one."* The Navigator feels like a conversation with a knowledgeable editor. The graph feels like an infographic that accompanies the story.

### Best For
- Users who value the reading ritual
- Daytime use (warm, high-contrast)
- Emphasizing the "curation" aspect — the sense that someone (the AI) prepared this for you

---

## Concept C: The Briefing Room

> *"An intelligence analyst's workspace"*

**File:** `concept-c-briefing-room.html`

### Visual Identity

| Element | Choice |
|---------|--------|
| **Metaphor** | Intelligence briefing — hierarchical, structured, signal-over-noise |
| **Background** | Light institutional gray (#f0f2f5) with white surfaces and dark sidebar (#1b2838) |
| **Accent** | Priority bands — red (critical), orange (high), blue (medium), green (normal) |
| **Text** | Dark text on light backgrounds, high density |
| **Typography** | DM Sans (interface) + DM Mono (data) |
| **Graph style** | Priority-based encoding — node colors and borders indicate importance level, not just topic |

### Mood

Structured. Analytical. Professional. This concept prioritizes information density and rapid scanning. Color is functional — it encodes priority, not decoration.

This concept says: *"Priority is visual."* At a glance, you can distinguish critical developments from routine information. The Navigator feels like a briefing, not a conversation.

### Best For
- Users who process high volumes of information professionally
- All-day use (neutral palette, low eye strain)
- Emphasizing the "efficiency" aspect — maximum information density with clear hierarchy

---

## Comparison

| Dimension | Observatory | Morning Edition | Briefing Room |
|-----------|:-----------:|:---------------:|:-------------:|
| **Primary emotion** | Wonder | Warmth | Clarity |
| **Information density** | Medium | Low-Medium | High |
| **Graph emphasis** | High (constellation) | Medium (infographic) | Medium (priority-encoded) |
| **Best time of day** | Evening | Morning | All day |
| **Metaphor strength** | Exploration | Curation | Analysis |
| **Accessibility** | Needs careful contrast | Good contrast | Excellent contrast |

---

## What They Share

All three concepts implement the same underlying layout:

- **Split-pane:** Navigator (left, ~40%) + Visualization Platform (right, ~60%)
- **Navigator:** Chat-style conversation with AI, suggested follow-ups, source citations
- **Graph:** Interactive Cytoscape.js visualization with click-to-inspect, cluster grouping, and node sizing by centrality
- **Integration:** "Show in graph" from Navigator, node details feeding context to chat

The visual identity is a skin over the same interaction model. The choice is about emotional tone, not functionality.

---

← [[Architecture Vision]] | [[Home]]
