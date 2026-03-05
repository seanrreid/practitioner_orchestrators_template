# Project Context

> Always-loaded project context for Claude Code.
> Fill in every section before your first session.
> See `docs/maintaining-claude-md.md` for what belongs here.

---

## Project

**Name:**
**Description:**

---

## Stack

| Layer | Technology |
|-------|-----------|
| Backend | |
| Frontend | |
| Database | |
| Testing | |
| Package manager | |

---

## Project Structure

```
[describe your directory layout here]
```

---

## Commands

```bash
# Install dependencies


# Run (development)


# Run tests


# Run E2E tests

```

---

## Architecture Decisions

<!-- One line per decision. Include a file:line reference where possible. -->

-
-

---

## Coding Conventions

<!-- Specific rules only. No vague aspirations. -->

-
-

---

## Testing Standards

<!-- Coverage targets and test patterns. -->

-
-

---

## What Claude Must Never Do

<!-- Hard constraints that override any session instruction. -->

- Never commit secrets, tokens, or credentials
- Never assume a library exists — only use packages listed in the package file
-

---

## Known Constraints

<!-- Non-obvious system behaviors, gotchas, or external limitations. -->

-

---

## Workflow

```
/prime → /plan → /execute → /validate → /review → /commit
```

Plans are stored in `.agents/plans/`. Never run `/execute` without a plan file.
See `docs/daily-workflow.md` for the full guide.
