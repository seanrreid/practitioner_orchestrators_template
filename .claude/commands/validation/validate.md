---
description: Run full validation suite — linting, type checking, tests, and E2E. Run after /execute completes. If everything passes, the feature is done. If anything fails, report exactly what broke and where.
---

# /validate

Run the full validation suite. Report pass/fail clearly. Do not fix issues — report them for `/review` or manual resolution.

## Input

`$ARGUMENTS` (optional): scope to validate. Examples:
- empty — runs everything
- `backend` — runs backend checks only
- `frontend` — runs frontend checks only
- `tests` — runs test suite only

---

## Process

Detect and run whatever tools exist in the project. Check `CLAUDE.md` for the test commands, and check for config files.

### Phase 1: Static Analysis

Run in order, stop phase if any fail:

```bash
# Linting (detect from: eslint, ruff, pylint, flake8, .eslintrc*, ruff.toml)
[linting command from CLAUDE.md or detected tool]

# Type checking (detect from: tsc, mypy, pyright, tsconfig.json, mypy.ini)
[type check command]

# Formatting (detect from: prettier, black, .prettierrc*)
[format check command]
```

### Phase 2: Unit & Integration Tests

```bash
# Unit tests
[test command from CLAUDE.md]

# Integration tests
[integration test command if separate]
```

Report: pass count, fail count, coverage % if available.

### Phase 3: E2E Tests

```bash
# E2E (detect from: playwright, cypress, playwright.config.*, cypress.config.*)
[e2e command]
```

Test complete user workflows, not just internal APIs.

### Phase 4: Report

Output the validation report:

```
## Validation Report
Date: [timestamp]

### Static Analysis
✓ Linting — passed
✓ Type checking — passed
✗ Formatting — 3 files need formatting (run: [command])

### Tests
✓ Unit — 47/47 passed (92% coverage)
✓ Integration — 12/12 passed
✗ E2E — 1/3 failed

### Failed: E2E — [test name]
File: [test file:line]
Error: [exact error message]
Likely cause: [brief analysis]

### Summary
Status: FAIL
Blocking issues: 2
  1. [issue]
  2. [issue]

Recommended:
  /review — to analyze the failures
  /execute .agents/plans/[fix-plan] — if a fix plan exists
```

---

## Rules

- Run tools exactly as configured — do not invent or modify commands
- Do not fix issues during validation — only report
- If a tool is not installed, report it as a warning, not a failure
- E2E tests must test complete user workflows — flag if tests only test internal APIs
- Coverage below the threshold in `CLAUDE.md` is a failure, not a warning
- Always output the full report even if early phases fail
