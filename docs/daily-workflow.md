# Daily Workflow

How to use this template effectively day-to-day. The full workflow for any non-trivial feature is:

```
/prime → /plan → /execute → /validate → /review → /commit
```

You don't always need every step. Here's when to use each.

---

## The Full Loop

### Starting a session

Always start with `/prime` when:
- You haven't worked on this project in more than a day
- You're starting work on a new feature area
- You're picking up from a session that was compacted

```
/prime
# or, focused on an area:
/prime auth flow
```

Prime loads the project context from `CLAUDE.md`, scans active plans, and produces a session summary. It costs a little time upfront and saves a lot of correction later.

**Skip prime when:** You're continuing a session that's already warm and you're doing a small, isolated task.

---

### Planning a feature

Always plan before implementing anything that touches more than 1–2 files.

```
/plan Add email confirmation to registration
```

The plan is saved to `.agents/plans/`. Review it before executing — this is your most important quality gate. A bad plan produces bad code. A good plan makes execution nearly mechanical.

**What to check in the plan:**
- Do the file references actually exist? (Claude sometimes hallucinates paths)
- Are the steps specific enough? Vague steps produce vague code.
- Are non-goals listed? This prevents scope creep during execution.
- Are the validation steps realistic? Can you actually run them?

**Skip planning when:** Single-file fix, trivial change, or you're working from a plan that already exists.

---

### Executing the plan

```
/execute .agents/plans/email-confirmation.md
```

Execute runs one step at a time and waits for confirmation between steps. This is intentional — you're the quality gate at each checkpoint, not just at the end.

**During execution:**
- Confirm each step before moving to the next
- If something looks wrong, stop — don't let it compound
- If the context starts feeling noisy (many corrections), run `/compact` before continuing

**The most common mistake:** Letting Claude run all steps without checkpoints. This almost always produces something that mostly works but has subtle issues that are expensive to untangle.

---

### Validating

```
/validate
```

Run after execution completes. This runs your full test suite, linter, type checker, and E2E tests. If everything passes, you're done. If something fails, the report tells you exactly what broke and where.

**Don't skip validation.** It's the difference between "I think it works" and "it works."

---

### Reviewing

```
/review
```

Optional but recommended before committing anything significant. Catches things validation misses: convention violations, missing error paths, subtle logic bugs.

Run it after `/validate` passes. If `/review` returns HIGH priority issues, fix them before committing.

---

### Committing

```
/commit
```

Creates an atomic, well-tagged commit. Only run this after `/validate` passes.

---

## Shorter Workflows

### Small bug fix (1 file, well-understood)
```
/prime [area]          # optional if session is warm
# describe the bug, implement directly
/validate tests        # run tests only
/commit
```

### Picking up from yesterday
```
# Start new session
# Paste contents of .agents/plans/session-compact-[date].md
/execute .agents/plans/[plan-file].md   # continue where you left off
```

### Exploring before planning
```
/prime [area]          # understand the area
# ask questions, read files, understand the system
/plan [feature]        # now plan with full context
```

---

## When Things Go Wrong

### Claude starts giving vague or wrong answers
Run `/compact`. The context has grown noisy. Start fresh with the compaction artifact.

### A step fails during /execute
Don't push through. Either:
1. Fix the issue and retry the step
2. Update the plan to reflect what you've learned
3. Run `/compact` and restart clean

### /validate fails after /execute
Read the failure report carefully before doing anything. The most common cause is a step that was skipped or partially implemented. Match the failure against the plan.

### The plan turns out to be wrong mid-execution
Stop execution. Update the plan file. Resume from the corrected step. Don't try to correct mid-execution by describing the fix in chat — that's how context gets polluted.

---

## Context Discipline

A few rules that prevent most problems:

**One task per session.** Don't mix feature work with refactoring in the same session. Finish one, `/compact`, start the next.

**Plans are the source of truth.** If reality diverges from the plan, update the plan before proceeding. Don't let plan and code drift apart.

**Compact at phase transitions.** Research → Plan is a natural compaction point. So is Plan → Execute. Fresh context at each phase keeps the model focused.

**`CLAUDE.md` is a living document.** If you discover something about the codebase that should be in `CLAUDE.md`, add it immediately. Stale `CLAUDE.md` is worse than no `CLAUDE.md`.
