---
description: Create a comprehensive implementation plan for a feature or bug fix. Saves the plan to .agents/plans/. Always run /prime first. Never start implementing without a plan file.
---

# /plan

Research the codebase and produce a precise implementation plan. Save it to `.agents/plans/`. Do not write any code.

## Input

`$ARGUMENTS` should describe the feature or bug fix. Examples:
- "Add email confirmation to the registration flow"
- "Fix the streak calculation bug when a habit is completed after midnight"
- "Refactor the auth middleware to support API key auth"

If `$ARGUMENTS` is empty, ask the user to describe the feature before proceeding.

---

## Process

### Phase 1: Research (read, don't write)

Identify and read only the files directly relevant to `$ARGUMENTS`:

1. Find entry points for the affected domain (routes, components, models)
2. Read the specific files — targeted sections, not entire files
3. Note exact file paths and line ranges for everything referenced
4. Identify what exists, what's missing, and what will be affected by the change

**Cap yourself at 15 files read.** If you need more, the feature scope is too large — ask the user to narrow it.

### Phase 2: Draft the plan

Produce a plan with the following structure. Every step must reference an exact file and line range.

```markdown
# Plan: [Feature Name]
Created: [date]
Status: ready

## Context
[2–3 sentences describing what exists today and what needs to change]

## Files in Scope
| File | Current state | Change needed |
|------|--------------|---------------|
| [path:lines] | [what it does now] | [what changes] |

## Implementation Steps

### Step 1: [Short title]
File: [exact path]
Lines: [range to modify or "new file"]
What: [precise description of the change]
Validate: [how to verify this step worked]

### Step 2: [Short title]
...

## Tests to Write
- [ ] [test description] — [file where it goes]
- [ ] [test description] — [file where it goes]

## Non-Goals
- [thing explicitly out of scope]
- [thing explicitly out of scope]

## Risks
- [anything that could go wrong or break something else]
```

### Phase 3: Save the plan

Save the plan to:
```
.agents/plans/[kebab-case-feature-name].md
```

Then output:
```
Plan saved to .agents/plans/[filename].md

Review it, make any edits, then run:
  /execute .agents/plans/[filename].md
```

---

## Rules

- Do not write any code in this phase
- Do not modify any files except creating the plan in `.agents/plans/`
- Every step must have a specific file reference — no vague steps like "update the frontend"
- If you discover the feature is more complex than expected, say so and ask the user to confirm scope before continuing
- Cap file reads at 15 — if you need more, the scope needs narrowing
- Non-goals are mandatory — always list at least 2
