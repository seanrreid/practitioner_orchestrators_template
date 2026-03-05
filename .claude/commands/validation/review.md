---
description: Perform a technical code review on changed files. Run after /execute or before /commit. Focuses on correctness, conventions, and test coverage — not style preferences.
---

# /review

Review changed files against project standards. Produce a prioritized list of issues. Do not fix — report only.

## Input

`$ARGUMENTS` (optional): specific files to review. If empty, reviews all files changed since the last commit (`git diff`).

---

## Process

### 1. Identify changed files

```bash
git diff --name-only HEAD
# or if $ARGUMENTS provided, use those files
```

### 2. Load context

- Read `CLAUDE.md` conventions and constraints
- Read each changed file in full (these are focused — it's a review, not exploration)

### 3. Review each file against

**Correctness**
- Does the logic match what the plan intended?
- Are edge cases handled (null, empty, error paths)?
- Are there off-by-one errors, race conditions, or unhandled async?

**Conventions**
- Does it follow the coding conventions in `CLAUDE.md`?
- Are naming patterns consistent with the rest of the codebase?
- Are prohibited patterns used (check "What Claude Must Never Do" in `CLAUDE.md`)?

**Tests**
- Do the tests in the plan cover the new code?
- Are error paths tested, not just the happy path?
- Do tests test behavior, not implementation?

**Context engineering**
- Does any new code load more data than it needs?
- Are there any large reads that should be scoped or paginated?
- Are new API responses appropriately shaped (not returning entire records when a summary suffices)?

### 4. Output the review

```markdown
## Code Review
Files reviewed: [N]
Date: [timestamp]

### [filename]

**Priority: HIGH**
- [issue] — [file:line]
  Reason: [why this matters]
  Fix: [what to do]

**Priority: MEDIUM**
- [issue] — [file:line]
  Reason: [why]
  Fix: [what to do]

**Priority: LOW / STYLE**
- [issue] — [file:line]

### Summary
High priority issues: [N]
Medium priority issues: [N]
Low priority issues: [N]

Status: [APPROVE | APPROVE WITH FIXES | BLOCK]
```

Block if: any HIGH priority issue exists, or conventions from `CLAUDE.md` are violated.
Approve with fixes if: only MEDIUM/LOW issues.
Approve if: no significant issues.

---

## Rules

- Do not fix issues — report them with precise file:line references
- HIGH priority issues must block — do not approve with open HIGH issues
- Do not flag style preferences that aren't in `CLAUDE.md`
- If you cannot verify correctness without running the code, say so explicitly
- Review tests as carefully as implementation code
