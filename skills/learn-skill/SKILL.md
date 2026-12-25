---
name: learn-skill
description: >-
  Guides a learner through a topic via deep Q&A context discovery (including
  choosing between agent-written content or ordered primary sources), renders a
  tailored roadmap.sh-style visual roadmap in an HTML file first (via
  roadmap-skill), and incrementally builds the study guide one module at a time
  (never generating all content at once). Use when the user wants to learn a
  topic at a specific depth level (L1 scratch, L2 scattered knowledge, L3
  working knowledge seeking fundamentals, or L4 mastery and surrounding
  problems).
---

# Learn Skill

Teach a topic in a deliberate, hyper-tailored sequence: discover context via Q&A, render a [`roadmap-skill`](../roadmap-skill/SKILL.md) roadmap in an HTML file first, and populate learning material incrementally (either agent-written or curated original sources in sequence).

## Non-Negotiable Rules

1. **Gather maximum context via Q&A first — including content mode.** Never jump straight into a roadmap or content. Ask targeted questions until you understand the learner's level, background, goals, gaps, and whether they want **agent-written material** or **actual primary sources in order**.
2. **Render the roadmap in an HTML file first using `roadmap-skill`.** Before writing or curating any module content, pass the full Q&A context into [`roadmap-skill`](../roadmap-skill/SKILL.md) to render an interactive roadmap.sh-style HTML file so the user can inspect and approve/tweak the path first.
3. **Never generate all content at once.** Whether writing material or curating original sources, build and deliver incrementally — one module/stage at a time — updating the HTML file and roadmap progress as the learner moves forward and gives feedback.

## Learner Levels (L1–L4)

| Level | Profile | What the Learner Needs |
| :--- | :--- | :--- |
| **L1 — Scratch** | No idea at all | Zero assumed knowledge. Start from "what problem does this solve?" Build intuitive mental models, define every term before using it, and progress step by step with simple concrete examples. |
| **L2 — Scattered** | Some knowledge, fragmented, or only heard the buzzwords | Connect the dots. Organize loosely known terms into a coherent mental map, clarify how the pieces relate to each other, and clear up common misconceptions. |
| **L3 — Working Knowledge** | Good practical hold (worked a few months on it), missing fundamentals or depth | Skip beginner basics. Peel back abstractions to explain *why* things work the way they do, core fundamentals under the hood, key trade-offs, design decisions, and non-obvious behavior. |
| **L4 — Mastery** | Needs absolute fundamentals and surrounding problems | First-principles depth. Cover core internals, theoretical/architectural foundations, edge cases, failure modes, constraints, and the surrounding problem space (ecosystem, adjacent challenges, and trade-offs at scale). |

## Content Modes (Ask First)

Always ask the user upfront which mode they want for the learning material:

| Mode | Description | Best For |
| :--- | :--- | :--- |
| **Agent-Written Guide** | The agent gathers, synthesizes, and writes tailored explanations, diagrams, mental models, and examples directly into the HTML guide. | Fast, cohesive, level-calibrated explanations anchored to the user's background. |
| **Ordered Primary Sources** | The agent curates the best actual/authoritative sources (official docs, RFCs/specs, foundational papers, source code, canonical articles/chapters, talks) in exact roadmap order with pinpoint reading directions. | Learners who prefer reading directly from original authors/specs without watered-down summaries. |

*(If the user prefers a **Hybrid** — primary sources paired with short agent-written bridges/mental models — support that cleanly.)*

## Step 1: Context Discovery (Q&A First)

Before drawing a roadmap or generating any content, run a focused Q&A with the user to gather as much relevant context as possible. Keep questions concise and structured (1–2 crisp rounds if needed):

1. **Current Level**: Confirm where they sit across **L1–L4** (if not already clear).
2. **Content Mode**: Ask explicitly — do they want **content gathered and written by the agent**, or do they want to **read the actual primary sources in a curated order** (or a hybrid)?
3. **Goal & Trigger**: Why are they learning this right now? (e.g., building something specific, debugging production issues, system design, interviews, filling mental-model gaps, curiosity.)
4. **Existing Background**: What adjacent topics, languages, tools, or domains do they already know well? (Use this to anchor analogies, pick familiar examples, and mark assumed-known nodes on the roadmap.)
5. **Specific Confusions or Focus Areas**: Are there particular terms, concepts, or problems they've already encountered and want unpacked?
6. **Boundaries & Style**: Practical/hands-on vs. conceptual/first-principles emphasis, preferred stack/language for examples, or anything explicitly out of scope.

If the user's answers reveal an important gap or ambiguity, ask a short follow-up round before moving on. Only proceed once you know *exactly* what will hit the mark.

## Step 2: Render the Roadmap in HTML First (via `roadmap-skill`)

Read and follow [`roadmap-skill`](../roadmap-skill/SKILL.md), passing the **full Learner Context** collected in Step 1 (do not re-ask the user the same questions):

1. Design a **roadmap.sh-style** learning path (central ordered spine of milestones + branching subtopics + assumed-known vs. core vs. deep-dive indicators), shaped strictly to the learner's level (L1–L4) and Q&A context.
2. **Render the roadmap into the HTML file first** (e.g., `<topic-slug>-l<level>-guide.html`) containing:
   - Header, level badge (`L1`–`L4`), chosen content mode badge, and concise tailored goal summary
   - The full interactive **roadmap.sh-style visual roadmap** (with all core milestones marked `Upcoming`, skipped prerequisites marked `Assumed Known`, and clickable preview drawers)
   - An empty, ready-to-grow module container below the roadmap — **no module content generated yet**.
3. Point the user to the rendered HTML roadmap file (plus a brief summary of the milestones) and ask them to confirm or tweak the roadmap (add, drop, reorder, or adjust depth on any node) — and re-confirm their Content Mode if not yet finalized — before proceeding to Step 3.

## Step 3: Populate the HTML Guide Incrementally (One Module at a Time)

**Never generate all modules at once.** Once the user approves the roadmap, expand the **same HTML file** one module at a time:

1. **Module 1 only**:
   - Update the roadmap in the HTML file so Module 1 is marked `Current` (clicking its node jumps straight to the module), and insert **only Module 1** (unless the user asks to start at a different milestone).
2. **Tailor module contents to the chosen Content Mode**:
   - **Agent-Written Guide**:
     - Focused explanation anchored to the learner's background and level (no filler)
     - Concrete examples, comparisons, or code snippets in the user's preferred stack/context
     - Visual aids (inline SVG diagrams, tables, or callouts) where visual structure aids clarity
     - Concise mental-model takeaway and a bridge into the next milestone
     - For **L3–L4**: explicit coverage of under-the-hood mechanics, trade-offs, failure modes, and surrounding problems.
   - **Ordered Primary Sources**:
     - Curate an ordered list of authoritative primary sources for this module (official docs, RFCs/specs, foundational papers, source code files/repos, canonical essays/book chapters, or authoritative talks) — never pad with generic SEO listicles.
     - For each source, include:
       - **Title, Source Type badge** (`Docs`, `Spec/RFC`, `Paper`, `Source Code`, `Book/Chapter`, `Talk`, `Post`), and **direct link** (verify links where possible; for offline books/papers, cite exact chapter/section)
       - **Exact reading scope**: which specific sections/pages/files to read and what to skip for their level
       - **Why it sits here in the sequence**: what concept or question it resolves before moving to the next source
       - **Active-reading questions**: 2–3 sharp questions to keep in mind while reading
       - **Read checkbox** persisted in `localStorage` so the user can track progress through the reading order.
3. **Pause for feedback & Q&A**:
   - After delivering a module, stop and check in with the user: answer doubts (including questions that came up while reading primary sources), calibrate depth/pacing, and adjust upcoming roadmap nodes if needed.
4. **Iterate module by module**:
   - Only when the user asks to continue, mark the finished module `Completed` on the roadmap, set the next milestone to `Current`, and append **only that next module** to the HTML file.

## HTML Structure & Quality Guidelines

- **Self-contained & growable**: Embed all CSS and minimal vanilla JS in the single HTML file so it opens cleanly offline with zero external dependencies, structured cleanly so appending subsequent modules and updating roadmap node states is seamless.
- **Interactive roadmap.sh-style map at the top**: Central spine + left/right branching SVG connectors + legend + node click behavior (jump to module if generated, show brief preview card if upcoming).
- **Readable & navigable**: Clean typography, generous spacing, clear hierarchy, persistent `localStorage` reading checkboxes (for primary-source mode), and quick navigation back to the roadmap.
