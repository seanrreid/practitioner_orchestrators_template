---
description: Load project context and understand the codebase before starting any feature work. Run this at the start of every session or before planning a non-trivial feature. Produces a session context summary.
---

# /prime

Load and internalize project context. Produce a dense, verified session summary that can seed future compaction.

## Process

### 1. Load always-available context
Read and internalize:
- `CLAUDE.md` — stack, conventions, constraints, structure
- `.agents/plans/` — any existing plans relevant to today's work
- Recent git log (last 10 commits) to understand what's changed

### 2. Read the codebase entry points
Based on the stack in `CLAUDE.md`, read:
- The main entry point(s)
- The routing/URL layer
- The data model definitions
- Any file explicitly mentioned by the user in `$ARGUMENTS`

**Do not read entire files.** Read the first 50 lines to understand structure, then read specific sections on demand.

### 3. Identify the relevant surface area
If `$ARGUMENTS` describes a feature or area to focus on:
- Find the files most relevant to that area
- Note exact file paths and line ranges
- Do not read beyond what the feature requires

### 4. Produce the session context summary

Output a compact summary in this format:

```markdown
## Session Context
Date: [today]
Focus: [what was passed in $ARGUMENTS, or "general"]

### What I understand about this codebase
- [verified fact: file:line]
- [verified fact: file:line]
- [verified fact: file:line]

### Files relevant to today's work
| File | Lines | Why relevant |
|------|-------|-------------|
| [path] | [range] | [reason] |

### Active plans
- [plan file] — [status: in progress / ready to execute / complete]

### Constraints to remember
- [constraint from CLAUDE.md]
- [constraint from CLAUDE.md]

### Ready for
[ ] /plan — to plan a new feature
[ ] /execute [plan-file] — to implement an existing plan
```

## Rules

- Never read entire large files — use targeted reads
- Never guess file paths — verify they exist before referencing
- If something in `CLAUDE.md` is outdated or missing, flag it explicitly
- The session summary is the only output — do not start planning or implementing
- If `$ARGUMENTS` is empty, do a general prime of the full project
