---
description: Create an atomic, well-tagged git commit for the current changes. Run after /validate passes. Follows conventional commits format.
---

# /commit

Create a clean, atomic commit for the current changes.

## Process

### 1. Review what's changed

```bash
git diff --staged --stat
git diff --stat
```

If nothing is staged, stage all changed files first (ask the user if unsure what to include).

### 2. Determine the commit type

| Type | Use when |
|------|---------|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `refactor` | Code change with no behavior change |
| `test` | Adding or fixing tests only |
| `docs` | Documentation only |
| `chore` | Build, config, dependency updates |
| `perf` | Performance improvement |

### 3. Write the commit message

Format:
```
[type]([scope]): [short description]

[optional body — what changed and why, not how]

[optional: refs to plan file]
```

Rules for the message:
- Subject line: 50 chars max, imperative mood ("add", not "added")
- Scope: the domain area (auth, habits, calendar, api, etc.)
- Body: only if the "why" isn't obvious from the subject
- No period at end of subject line

Examples:
```
feat(habits): add planned absence support to streak calculation

fix(auth): correct token expiry check on refresh endpoint

test(completions): add edge case tests for after-midnight completion
```

### 4. Commit

```bash
git add -A  # or specific files if partial commit
git commit -m "[generated message]"
```

### 5. Confirm

Output:
```
✓ Committed: [short hash] — [message]
Files: [N files changed, N insertions, N deletions]
```

---

## Rules

- Never commit if `/validate` hasn't passed (ask the user if unsure)
- Never commit secrets, credentials, or `.env` files
- Never combine unrelated changes in one commit — ask the user to split if needed
- If `git diff` is empty, tell the user there's nothing to commit
- Prefer smaller, focused commits over large ones
