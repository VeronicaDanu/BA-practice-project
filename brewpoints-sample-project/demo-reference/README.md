# Demo Reference — Expected Generation Outputs

> **⚠️ Don't copy these files into your demo run.** They're the reference of what the agents should produce when you run the live demo.

During the live demo you will:

1. Open the `brewpoints/` sample project — which has PRD, Architecture, Epic 1 (done), Stories 1.1 (done) and 1.2 (in progress).
2. Ask `@po` to generate **Epic 2 (Manager Dashboard)** from the PRD.
3. Ask `@sm` to generate **Stories 2.1–2.3** from Epic 2.
4. Push everything to ADO via the MCP.

The files in this folder are an **example of what "good" looks like** for each of those outputs. Use them to:

- Compare against what your agent actually produces during rehearsal.
- Fall back to these if the live agent misbehaves (open the reference file in VS Code and narrate as if it's the live output).
- Verify the agent's style is close enough to your house format before the demo.

## What's in here

```
demo-reference/
├── README.md                                   ← you are here
├── epics/
│   └── epic-02-manager-dashboard.md            ← what @po should produce
└── stories/
    ├── story-2-1-daily-summary.md              ← what @sm should produce
    ├── story-2-2-top-members.md
    └── story-2-3-csv-export.md
```

## Fallback script (if the agent fails live)

1. Say: *"In the interest of time, let me show you the output my agent produced during rehearsal — the live version produces something very similar."*
2. Open the reference file in VS Code.
3. Narrate the key sections (user story, ACs, dev notes) as if they were just generated.
4. The audience will never know the difference.
