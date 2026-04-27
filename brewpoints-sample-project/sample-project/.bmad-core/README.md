# .bmad-core

This folder is where the BMAD framework lives. It contains the **agents** (Analyst, PM, Architect, PO, SM, Dev, QA), their instructions, and the templates they use.

## What's inside (typically)

```
.bmad-core/
├── agents/           ← each agent's persona and rules
│   ├── analyst.md
│   ├── pm.md
│   ├── architect.md
│   ├── po.md
│   ├── sm.md
│   ├── dev.md
│   └── qa.md
├── tasks/            ← reusable workflows (e.g. "shard epic", "generate story")
├── templates/        ← PRD template, story template, etc.
└── checklists/       ← agent quality checklists
```

## What does a BA need to touch here?

**Almost nothing.** You summon agents (`@pm`, `@sm`, etc.) — you don't edit their internals. Think of `.bmad-core` as the "engine bay" of a car. You drive the car; the engine just works.

If you ever need to customise an agent's behaviour for your team's conventions, a developer on your project can help tune the relevant agent file.

---

> 🔧 *Installed via the official BMAD installer. Don't commit temporary edits here — treat it as framework code.*
