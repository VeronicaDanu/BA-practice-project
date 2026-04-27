# ☕ BrewPoints — Coffee Shop Loyalty App

> **Sample BMAD project for the BA Community Demo**

This is a mid-stream BMAD project used to demonstrate how a Business Analyst works with AI agents. You will not need to run anything — we open, read, generate, and push to ADO. Everything on the file side is markdown.

---

## The current state of the project

This is what a real project looks like a few sprints in — not a blank folder. Here's what exists:

| Artefact | Status |
|---|---|
| `docs/prd.md` | ✅ PRD v2.0 approved (detailed, with tech anchors) |
| `docs/architecture.md` | ✅ Architecture v1.2 approved |
| `docs/epics/epic-01-rewards-engine.md` | 🟢 In progress (Stories 1.1 done, 1.2 awaiting QA) |
| `docs/stories/story-1-1-earn-points.md` | ✅ Done (Sprint 25) |
| `docs/stories/story-1-2-view-balance.md` | 🟡 In progress |
| **Epic 2 (Manager Dashboard)** | ⬜ **To be generated in the demo** |
| Stories 2.x | ⬜ **To be generated in the demo** |

## What we'll do in the demo

1. **Open** the project in VS Code.
2. **Review** the detailed PRD and Epic 1 — show the state of play.
3. **Generate Epic 2** (Manager Dashboard) from the PRD using `@po`.
4. **Generate Stories 2.1 – 2.3** from Epic 2 using `@sm`.
5. **Push** Epic 2 and its child stories to ADO via MCP.

## Folder tour

```
brewpoints/
├── README.md                              ← you are here
├── .bmad-core/                            ← the BMAD agents live here (black box)
│   └── README.md
└── docs/
    ├── prd.md                             ← detailed Product Requirements (v2.0)
    ├── architecture.md                    ← Architecture overview (v1.2)
    ├── epics/
    │   └── epic-01-rewards-engine.md      ← done + in-progress stories
    └── stories/
        ├── story-1-1-earn-points.md       ← ✅ Done — reference quality bar
        └── story-1-2-view-balance.md      ← 🟡 In progress
```

## For the audience

You do not need to install anything to follow this demo — just watch. Everything you see — PRD, epics, stories, ADO tickets — can be produced on your own machine once you have BMAD set up. Your IT partner can help with setup; your BA brain does the rest.

## During the demo — prompts we'll use

```
@po Generate Epic 2 for the Manager Dashboard feature, based on PRD §6.3 and §7.5.
    Follow the format of epic-01-rewards-engine.md.

@sm Generate stories 2.1, 2.2, and 2.3 from epic-02-manager-dashboard.md.
    Follow the format of story-1-1-earn-points.md.

Create Epic 2 in ADO with its three child stories, assigned to me,
    area path Helios\BrewPoints, including the Custom.Start_Date field.
```

One sentence per step. That's the whole pitch.
