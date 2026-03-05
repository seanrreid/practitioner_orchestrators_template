---
description: Execute an implementation plan from .agents/plans/ step by step. Always requires a plan file. Run /plan first if you don't have one.
---

# /execute

Implement a plan from `.agents/plans/` one step at a time. Validate after each step before proceeding.

## Input

`$ARGUMENTS` must be the path to a plan file. Example:
```
/execute .agents/plans/email-confirmation.md
```

If `$ARGUMENTS` is empty or not a valid plan file path, respond:
```
Please specify a plan file: /execute .agents/plans/[your-plan].md

Available plans:
[list files in .agents/plans/]
```

---

## Process

### Before starting

1. Read the plan file completely
2. Confirm the plan status is `ready` (not `draft` or `complete`)
3. Load only the files listed under "Files in Scope" — no others
4. Output:
   ```
   Executing: [plan name]
   Steps: [N]
   Starting with Step 1: [title]
   ```

### For each step

Execute one step at a time:

1. Read the exact file section referenced in the step
2. Make only the change described — nothing more
3. Run the validation check specified in the step
4. Output a step completion summary:
   ```
   ✓ Step [N]: [title]
   Changed: [file:lines]
   Validated: [how]
   
   Next: Step [N+1]: [title]
   Proceed? (or describe any issues)
   ```
5. Wait for confirmation before the next step

### Handling failures

If a step fails validation:
```
✗ Step [N]: [title]
Issue: [what went wrong]
Options:
  1. Fix the issue and retry this step
  2. Update the plan and restart from this step
  3. Stop and /compact the current state
```

Do not proceed to the next step until the current one passes validation.

### After all steps

1. Run the tests listed under "Tests to Write" in the plan
2. Update the plan file status to `complete`
3. Output a completion summary:
   ```
   ✓ Plan complete: [plan name]
   
   Steps completed: [N]
   Tests written: [N]
   Files changed: [list]
   
   Recommended next steps:
     /validate — run full validation suite
     /review   — code review on changed files
     /commit   — commit the changes
   ```

---

## Rules

- Load only the files listed in the plan's "Files in Scope" — never read speculatively
- One step at a time — never skip ahead
- Never modify files not listed in the plan without asking first
- If context is growing large (many corrections, many files in memory), stop and run `/compact` before continuing
- The plan file is the source of truth — if reality doesn't match the plan, update the plan before proceeding
- If a step is unclear, ask for clarification rather than interpreting loosely
