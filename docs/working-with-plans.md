# Working With Plans

Plans are the central artifact of this workflow. They live in `.agents/plans/`, are created by `/plan`, and executed by `/execute`. Understanding how to write and review good plans is the highest-leverage skill in this system.

---

## Why plans matter

A plan is a compaction artifact for the research phase. Before writing a plan, Claude reads the relevant parts of the codebase and understands the current state. The plan captures that understanding in a compact, verified form — so that the execution phase starts with clean, dense context instead of carrying all the exploratory reads forward.

**A good plan makes execution nearly mechanical.**
**A bad plan makes execution a debugging session.**

The investment in a good plan always pays off.

---

## The plan lifecycle

```
/plan [feature]    →  plan created with status: draft
                   →  you review and edit it
                   →  you change status to: ready
/execute [plan]    →  status changes to: in-progress
                   →  steps execute one at a time
                   →  status changes to: complete
```

Don't skip the review step. Read the plan before executing it.

---

## Reviewing a plan before executing

When `/plan` produces a plan, read it carefully before running `/execute`. Check:

**File references are real**
Every file path in the plan should exist. Claude occasionally hallucinates paths. Verify them:
```bash
ls backend/app/routers/habits.py  # does this exist?
```

**Steps are specific**
A step like "update the frontend" is too vague. It should say:
```
File: frontend/src/features/habits/api.ts:35
Lines: add after line 35
What: Add markAbsent(habitId, date) function using the same pattern as markComplete()
```

**Validation steps are runnable**
Every step should have a validation check you can actually run. "Check that it works" is not a validation step. `uv run pytest tests/test_streak.py::test_absence_skipped -v` is.

**Non-goals are present**
If non-goals are missing, add them yourself. They prevent scope creep during execution.

**The scope is right**
If the plan touches more than 8–10 files, it's probably too large for one session. Consider splitting it.

---

## Editing plans

Plans are just markdown files. Edit them directly. Common edits before executing:

- Add missing file references you found during review
- Narrow or expand a step's description
- Add a non-goal you thought of
- Reorder steps if the order seems wrong
- Add a test case you want covered

After editing, change status from `draft` to `ready`.

---

## Splitting large plans

If `/plan` produces a plan with many steps or many files, split it into two plans:

1. Create `feature-name-part-1.md` with the backend/API changes
2. Create `feature-name-part-2.md` with the frontend changes
3. Note the dependency: "Execute part-1 first, validate, then run part-2"

Smaller plans are easier to execute, easier to validate, and easier to roll back if something goes wrong.

---

## When a plan turns out to be wrong

This happens. The plan was based on how Claude understood the codebase. If that understanding was wrong, the plan is wrong.

**Don't try to fix it by correcting mid-execution in chat.** That's how context gets polluted.

Instead:
1. Stop `/execute`
2. Open the plan file directly
3. Update the steps to reflect what you've learned
4. Run `/compact` if the session has gotten noisy
5. Resume `/execute` from the corrected step

The plan file is the source of truth. Keep it in sync with reality.

---

## Plan file naming

Use kebab-case, descriptive names:

```
email-confirmation.md
fix-streak-midnight-bug.md
refactor-auth-middleware.md
session-compact-2025-03-04.md    ← compaction artifacts
```

Avoid dates in feature plan names — the plan may span multiple days and the date becomes misleading.

---

## Archiving completed plans

Completed plans accumulate. Periodically move them to `.agents/plans/archive/`:

```bash
mkdir -p .agents/plans/archive
mv .agents/plans/[complete-plan].md .agents/plans/archive/
```

Keep the archive — completed plans are useful reference when planning similar features later.

---

## Using plans as reference

When planning a new feature similar to an old one, point Claude at the archived plan:

```
/plan Add push notifications — see .agents/plans/archive/email-confirmation.md for the pattern we used for email
```

This seeds the planning session with a real, proven pattern from the codebase instead of Claude guessing at conventions.
