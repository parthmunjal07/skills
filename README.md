# Skills

Personal repository of custom agent skills.

## Skills

| Skill | Status | Description |
| :--- | :--- | :--- |
| [`learn-skill`](./skills/learn-skill/SKILL.md) | Draft | Runs Q&A context discovery (including agent-written vs. ordered primary-source mode), renders a roadmap.sh-style HTML roadmap first via `roadmap-skill`, and incrementally populates the HTML study guide one module at a time. |
| [`roadmap-skill`](./skills/roadmap-skill/SKILL.md) | Draft | Generates interactive, visual roadmap.sh-style roadmaps (central spine + branching subtopics + progress states) tailored to user context. Works standalone or inside `learn-skill`. |

## How They Connect

```text
User Request (learn a topic)
  │
  ▼
learn-skill ──► Step 1: Q&A Context Discovery
  │                     (level L1–L4, content mode: agent-written vs. primary sources,
  │                      goals, background, gaps)
  │
  ├──► Step 2: roadmap-skill ──► Renders interactive roadmap.sh-style HTML file first
  │                              (user reviews & confirms path before any content is built)
  │
  └──► Step 3: Incremental HTML Guide (populates 1 module at a time in the chosen mode)
```

## Structure

```text
skills/
├── learn-skill/
│   └── SKILL.md
└── roadmap-skill/
    └── SKILL.md
```
