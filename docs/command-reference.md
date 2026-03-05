# Command Reference

Quick reference for all slash commands in this template.

---

## Core Workflow

### `/prime [focus]`
**When:** Start of session, before planning a non-trivial feature, after picking up stale work.
**What:** Reads `CLAUDE.md`, scans active plans, reads entry points. Produces a session context summary.
**Output:** Session summary — not code, not a plan.

```
/prime
/prime auth flow
/prime .agents/plans/email-confirmation.md
```

---

### `/plan [feature description]`
**When:** Before implementing anything touching more than 1–2 files.
**What:** Researches the relevant codebase, produces a precise implementation plan, saves to `.agents/plans/`.
**Output:** Plan file at `.agents/plans/[feature-name].md`

```
/plan Add email confirmation to registration
/plan Fix streak calculation bug when completing after midnight
/plan Refactor auth middleware to support API key auth
```

**Review the plan before running `/execute`.** Check that file paths are real and steps are specific.

---

### `/execute [plan-file]`
**When:** After reviewing and confirming a plan.
**What:** Implements the plan one step at a time, validates after each step, waits for confirmation before proceeding.
**Output:** Code changes, step-by-step confirmation.

```
/execute .agents/plans/email-confirmation.md
/execute .agents/plans/streak-fix.md
```

**Never run without a plan file.** If you don't have one, run `/plan` first.

---

## Validation

### `/validate [scope]`
**When:** After `/execute` completes.
**What:** Runs linting, type checking, unit tests, integration tests, and E2E tests. Reports pass/fail with exact failures.
**Output:** Validation report.

```
/validate
/validate backend
/validate frontend
/validate tests
```

---

### `/review [files]`
**When:** After `/validate` passes, before `/commit`. Optional but recommended for significant changes.
**What:** Code review against `CLAUDE.md` conventions. Checks correctness, conventions, test coverage.
**Output:** Prioritized list of issues. HIGH issues block commit.

```
/review
/review backend/app/routers/habits.py
```

---

## Utilities

### `/commit`
**When:** After `/validate` passes (and `/review` if you ran it).
**What:** Stages changes, writes a conventional commit message, commits.
**Output:** Commit hash and summary.

```
/commit
```

---

## Skills (auto-triggered or invoked)

### `/rpi-design [project name]`
**When:** Starting a new project and designing its agent architecture.
**What:** Runs the RPI Meta-Agent — interviews you about the project, generates a full agent architecture with all files.
**Output:** `{project-name}-agents/` directory with system prompts, configs, compaction artifact, README, and diagram.

```
/rpi-design
/rpi-design My SaaS Platform
```

---

## The full sequence

```
New feature:
  /prime [area]
  /plan [feature]
  # review .agents/plans/[feature].md
  /execute .agents/plans/[feature].md
  /validate
  /review         # optional
  /commit

New project architecture:
  /rpi-design [project name]

Resuming stale work:
  # paste .agents/plans/session-compact-[date].md as first message
  /execute .agents/plans/[plan].md

Context getting noisy:
  # start a new Claude Code session
  # paste the current plan file as your opening message
  /execute .agents/plans/[plan].md   # resume from where you left off
```

> **Note on context management:** This template doesn't include a `/compact` command.
> When context gets noisy, the recommended approach is to start a new Claude Code session
> and paste the relevant plan file as your first message. The plan is already a compact
> artifact — it has everything the next session needs to continue.

---

## Command locations

```
.claude/
├── commands/
│   ├── core/
│   │   ├── prime.md        → /prime
│   │   ├── plan.md         → /plan
│   │   └── execute.md      → /execute
│   ├── validation/
│   │   ├── validate.md     → /validate
│   │   └── review.md       → /review
│   └── utils/
│       └── commit.md       → /commit
└── skills/
    └── rpi-design/         → /rpi-design
        └── SKILL.md
```
