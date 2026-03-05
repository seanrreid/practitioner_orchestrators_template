# Practitioner Context Engineering Template

A Claude Code project template for developers who want to work with AI-assisted coding using deliberate context management — without building a full multi-agent system.

Inspired by Cole Medin's PIV loop and Dex Horthy's context engineering talk. Built to be used daily.

---

## What this is

A structured workflow for working with Claude Code on real projects. It gives you:

- A **`CLAUDE.md`** template — the permanent, always-loaded project context
- **7 slash commands** that enforce the Research → Plan → Implement → Validate cycle
- A **`.agents/plans/`** directory for persistent plan artifacts
- **Docs** that explain the why, not just the how
- The **`/rpi-design` skill** for designing multi-agent architectures when you need them

---

## The workflow

```
/prime    → load context before working
/plan     → research and produce a plan artifact
/execute  → implement the plan step by step
/validate → run the full test suite
/review   → code review before committing
/commit   → atomic, tagged commit
```

This isn't ceremony. Each step solves a specific context engineering problem:

| Step | Problem it solves |
|------|------------------|
| `/prime` | Starting with stale or empty context |
| `/plan` | Jumping into implementation before understanding the codebase |
| `/execute` | Implementing all at once without validation checkpoints |
| `/validate` | "I think it works" vs "it works" |
| `/review` | Convention drift and missing error paths |
| `/commit` | Messy, unreadable git history |

---

## Getting started

### 1. Copy the template into your project

```bash
cp -r practitioner-template/. your-project/
cd your-project
```

Or clone and adapt:
```bash
git clone [this-repo] your-project
cd your-project
rm -rf .git && git init
```

### 2. Fill in CLAUDE.md

Open `CLAUDE.md` — it's a minimal structure with blank sections. Fill in:

- Your stack and exact dependency versions
- Your project's directory layout
- The exact commands to install, run, and test
- Your coding conventions (specific rules, not aspirations)
- Any hard constraints or known gotchas

Leave a section blank rather than filling it with placeholders. A blank section causes no harm. A wrong section causes correction loops.

### 3. Verify the commands work

In Claude Code, run:
```
/prime
```

If it reads `CLAUDE.md` and produces a session summary, you're set up correctly.

### 4. Plan your first feature

```
/plan [describe your first feature]
```

Review the plan in `.agents/plans/`, then:
```
/execute .agents/plans/[your-feature].md
```

---

## File structure

```
your-project/
├── CLAUDE.md                        ← fill this in first (minimal structure provided)
├── .agents/
│   └── plans/                       ← plan files live here
│       └── README.md                ← naming conventions + example plan
├── .claude/
│   ├── commands/
│   │   ├── core/
│   │   │   ├── prime.md             → /prime
│   │   │   ├── plan.md              → /plan
│   │   │   └── execute.md           → /execute
│   │   ├── validation/
│   │   │   ├── validate.md          → /validate
│   │   │   └── review.md            → /review
│   │   └── utils/
│   │       └── commit.md            → /commit
│   └── skills/
│       └── rpi-design/              → /rpi-design
│           ├── SKILL.md
│           ├── phases/
│           └── templates/
└── docs/
    ├── daily-workflow.md            ← start here
    ├── command-reference.md         ← quick reference
    ├── working-with-plans.md        ← how plans work
    ├── context-discipline.md        ← the theory
    └── maintaining-claude-md.md     ← keeping CLAUDE.md healthy
```

---

## Key differences from a full multi-agent system

This template is designed for a **human working with Claude Code** — not for autonomous agents running without supervision.

| This template | Full multi-agent architecture |
|--------------|------------------------------|
| Human invokes commands deliberately | Agents delegate to sub-agents automatically |
| Plans are reviewed by a human before execution | Plans are generated and executed by orchestrators |
| `/prime` loads context manually | Parent orchestrator delegates context loading |
| `/compact` is triggered by the human | Compaction happens at orchestrator boundaries |
| One developer, one project | Multiple agents, multiple domains |

If your use case is autonomous multi-agent workflows, see the architect's template in the companion repo. If you want to design an agent architecture for a project, use `/rpi-design` from within this template.

---

## Docs

| Doc | Read when |
|-----|---------|
| `docs/daily-workflow.md` | Getting started — the full loop explained |
| `docs/command-reference.md` | Quick lookup for any command |
| `docs/working-with-plans.md` | Plans aren't working well, or you want to get more out of them |
| `docs/context-discipline.md` | Understanding *why* the workflow is structured this way |
| `docs/maintaining-claude-md.md` | `CLAUDE.md` is getting stale or not working well |

---

## Credits

- Dex Horthy — [Advanced Context Engineering for Coding Agents](https://youtu.be/rmvDxxNubIg)
- Cole Medin — [habit-tracker PIV loop](https://github.com/coleam00/habit-tracker)
- Andrej Karpathy — "context engineering is the delicate art of filling the context window with just the right information"
