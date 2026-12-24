---
name: learn-skill
description: >-
  Creates structured, level-adapted learning material for a topic as a
  self-contained HTML file, starting by drawing a learning path/roadmap/sequence
  first. Use when the user wants to learn a topic at a specific depth level
  (L1 scratch, L2 scattered knowledge, L3 working knowledge seeking fundamentals,
  or L4 mastery and surrounding problems).
---

# Learn Skill

Teach a topic in a clear, deliberate sequence tailored to the learner's current level, and deliver the full learning material as a self-contained HTML file.

## Step 1: Identify Topic and Level

Determine the **topic** and the learner's **level** from the user's prompt. If the level is not specified, ask the user to pick one before generating the material:

| Level | Profile | What the Learner Needs |
| :--- | :--- | :--- |
| **L1 — Scratch** | No idea at all | Zero assumed knowledge. Start from "what problem does this solve?" Build intuitive mental models, define every term before using it, and progress step by step with simple concrete examples. |
| **L2 — Scattered** | Some knowledge, fragmented, or only heard the buzzwords | Connect the dots. Organize loosely known terms into a coherent mental map, clarify how the pieces relate to each other, and clear up common misconceptions. |
| **L3 — Working Knowledge** | Good practical hold (worked a few months on it), missing fundamentals or depth | Skip beginner basics. Peel back abstractions to explain *why* things work the way they do, core fundamentals under the hood, key trade-offs, design decisions, and non-obvious behavior. |
| **L4 — Mastery** | Needs absolute fundamentals and surrounding problems | First-principles depth. Cover core internals, theoretical/architectural foundations, edge cases, failure modes, constraints, and the surrounding problem space (ecosystem, adjacent challenges, and trade-offs at scale). |

## Step 2: Draw the Path / Roadmap / Sequence First

Always design the **learning sequence first** before writing the full material:

1. Break the topic into an ordered progression of stages/modules where each stage unlocks the next.
2. Tailor the entry point, pacing, and scope strictly to the selected level (L1–L4) — do not include L1 basics for an L3/L4 learner, and do not jump into internals for an L1 learner.
3. Show the sequence clearly (numbered stages with a brief note on what each stage answers and how it connects to the next).
4. If the topic is broad or ambiguous, share the proposed sequence with the user first so they can adjust scope before generating the HTML file; if the user asked to generate directly, present the sequence first and build the HTML around it.

## Step 3: Produce the HTML Learning File

Deliver the learning material in a **self-contained `.html` file** (e.g., `<topic-slug>-l<level>-guide.html`).

### Required Structure

1. **Header**: Topic title, selected level badge (`L1`–`L4`), and a concise summary of what the learner will understand by the end.
2. **Visual Path / Roadmap / Sequence**: Place the full learning path at the top as a visual, clickable sequence (e.g., styled step flow or inline SVG roadmap) linking directly to each module below.
3. **Sequential Modules**: Follow the exact order of the roadmap. Each module should match the target level's depth and include:
   - Core explanation focused on understanding, not filler
   - Concrete examples, comparisons, or code snippets where relevant
   - Visual aids (inline SVG diagrams, tables, or callout boxes) when a concept is easier to see than read
   - Short check-your-understanding takeaways or mental-model summaries linking into the next stage
4. **Surrounding Problems / Next Steps** (especially emphasized for L3–L4): Key pitfalls, adjacent problems, and where to go next.

### HTML Quality Guidelines

- **Self-contained**: Embed all CSS and minimal vanilla JS directly in the single HTML file so it opens cleanly offline in any browser with no broken dependencies.
- **Readable & navigable**: Clean typography, generous spacing, clear visual hierarchy, sticky or easy navigation back to the roadmap, and readable code/diagram styling.
- **Level fidelity**: Verify before finishing that the tone, vocabulary, and depth stay consistent with the chosen level (`L1`, `L2`, `L3`, or `L4`) throughout every module.
