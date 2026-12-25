---
name: roadmap-skill
description: >-
  Generates interactive, visual roadmap.sh-style learning roadmaps (central
  sequential spine with branching subtopics, prerequisite links, and progress
  states) tailored to rich user context. Works standalone (with Q&A discovery
  first) or as the roadmap engine inside learn-skill using the context already
  collected there.
---

# Roadmap Skill

Design and render a **roadmap.sh-style visual learning roadmap** tailored precisely to the user's context, level, and goals.

## How This Skill Connects to `learn-skill`

This skill operates in two modes:

1. **Inside [`learn-skill`](../learn-skill/SKILL.md)**: Consume the **Learner Context** already gathered during `learn-skill`'s Q&A discovery (topic, level L1–L4, goal, existing background, pain points, scope/style). Do **not** re-ask questions the user already answered — only ask a quick clarifying question if a roadmap-specific boundary is unclear.
2. **Standalone**: If invoked directly without prior context, run focused Q&A discovery first (level L1–L4, goal/trigger, existing background, specific confusions, scope) so the roadmap is pixel-perfect before drawing it.

## Non-Negotiable Rules

1. **Context-driven, never generic.** Never output a one-size-fits-all internet roadmap. Shape every milestone, branch, and entry point around the user's exact level, background, and goals.
2. **Map only — never dump full lessons.** A roadmap shows sequence, structure, relationships, and concise node intent (1–2 lines per node). Full learning material belongs to `learn-skill` and is generated incrementally there.
3. **Confirm before locking.** Present the proposed roadmap structure (or initial interactive HTML roadmap) so the user can add, prune, reorder, or adjust depth before moving forward.

## Level-Adapted Roadmap Shaping (L1–L4)

| Level | How to Shape the Roadmap |
| :--- | :--- |
| **L1 — Scratch** | Clean, mostly linear spine with minimal branching. Keep cognitive load low; prioritize mental models and core building blocks before optional branches. |
| **L2 — Scattered** | Organize familiar buzzwords into coherent clusters off the main spine so the user immediately sees how scattered terms connect into one system. |
| **L3 — Working Knowledge** | Collapse or mark basic usage/syntax nodes as *Assumed Known*. Make the central spine focus on fundamentals, internals, architecture, and key trade-offs. |
| **L4 — Mastery** | Center the spine on first principles, low-level internals, invariants, and constraints, with rich branches for surrounding problems, failure modes, and ecosystem trade-offs. |

## Visual & Structural Design (roadmap.sh Style)

Render the roadmap as a clean, self-contained **HTML + inline SVG** diagram (either standalone `<topic-slug>-roadmap.html` or embedded at the top of `learn-skill`'s HTML guide):

### Layout
- **Central Vertical Spine**: Numbered major stages/milestones flowing top-to-bottom in strict learning sequence, connected by clean vertical spine paths.
- **Branching Subtopics (Left & Right)**: Related concepts, sub-skills, or surrounding problems branch cleanly off each milestone node via curved or orthogonal SVG connectors (solid lines for core sequence/dependencies, dashed lines for optional/deep-dive or adjacent branches).
- **Clear Visual Legend**: Include a compact legend at the top explaining node colors/styles.

### Node Taxonomy & States
Distinguish nodes visually at a glance:
- **Core Milestone (Spine)**: Primary sequential stages (high visual prominence, e.g., bold accent fill like roadmap.sh's signature milestone cards).
- **Core Subtopic (Branch)**: Essential supporting concepts branching off a milestone.
- **Deep Dive / Surrounding Problem**: Optional or advanced branches (especially highlighted for L3–L4), linked with dashed connectors.
- **Assumed Known / Skipped**: Visually muted or badged based on the user's existing background from Q&A, so they see *why* they start where they do without clutter.
- **Progress States**:
  - `Completed` — finished stage
  - `Current` — active stage being studied
  - `Upcoming` — planned next stages

### Interactivity
- **Standalone mode**:
  - Clicking any node opens a clean side drawer or popover showing: *Why this matters*, *Key concepts/questions it answers*, *Prerequisites*, and a status toggle (`Upcoming` / `In Progress` / `Done` / `Skip`) persisted in `localStorage`.
  - Include a progress counter (e.g., `X / Y core nodes completed`).
- **Embedded in `learn-skill`**:
  - Clicking a generated module node jumps/scrolls directly to that module in the guide (or highlights it).
  - Clicking an upcoming (not-yet-generated) node shows its brief preview card ("Coming up next — ask to generate when ready").
  - Progress badges update automatically as each new module is added to the HTML guide.

## Output & Handoff

1. Build the roadmap using the full Learner Context so every node earns its place.
2. When standalone, save as a self-contained `.html` file (e.g., `<topic-slug>-l<level>-roadmap.html`) with embedded CSS/JS and zero external dependencies.
3. When called from `learn-skill`, render the initial self-contained `.html` file first (e.g., `<topic-slug>-l<level>-guide.html`) containing:
   - The **interactive roadmap.sh-style visual component** at the top (with all core milestones initially `Upcoming` and skipped prerequisites marked `Assumed Known`),
   - The **ordered milestone sequence** (which defines the exact module-by-module generation order for `learn-skill`), and
   - A clean, empty module container below the roadmap so `learn-skill` can append modules incrementally once the user approves the roadmap.
