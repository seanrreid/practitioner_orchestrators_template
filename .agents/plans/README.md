# Plans Directory

Plans live here. Each plan is created by `/plan` and executed by `/execute`.

## Naming convention

```
[kebab-case-feature-name].md
session-compact-[YYYY-MM-DD].md   ← compaction artifacts
```

## Plan statuses

| Status | Meaning |
|--------|---------|
| `draft` | Still being written, not ready to execute |
| `ready` | Reviewed and confirmed, ready for `/execute` |
| `in-progress` | Currently being executed |
| `complete` | All steps done, tests written |
| `blocked` | Waiting on something external |

---

## Example Plan

The file below is an example. Delete it and replace with real plans.

---

```markdown
# Plan: Add Planned Absence Support
Created: 2025-03-04
Status: ready

## Context
Habits currently break streaks for any missed day. Users want to mark days
as "planned absences" that don't break streaks. The streak calculation in
backend/app/routers/habits.py:calculate_streak() needs to account for these.

## Files in Scope
| File | Current state | Change needed |
|------|--------------|---------------|
| backend/app/models.py:45–80 | Habit and Completion models | Add PlannedAbsence model |
| backend/app/routers/habits.py:120–160 | calculate_streak() | Skip absence dates |
| backend/app/schemas.py:30–55 | Request/response schemas | Add PlannedAbsence schema |
| frontend/src/features/habits/api.ts:20–40 | API client | Add absence endpoints |
| frontend/src/features/calendar/CalendarDay.tsx:1–60 | Day cell component | Show absence indicator |

## Implementation Steps

### Step 1: Add PlannedAbsence model
File: backend/app/models.py:80
Lines: insert after line 80
What: Add PlannedAbsence SQLAlchemy model with habit_id, date, reason fields
Validate: `uv run python -c "from app.models import PlannedAbsence; print('ok')"`

### Step 2: Add schema
File: backend/app/schemas.py:55
Lines: insert after line 55
What: Add PlannedAbsenceCreate and PlannedAbsenceResponse Pydantic schemas
Validate: `uv run python -c "from app.schemas import PlannedAbsenceResponse; print('ok')"`

### Step 3: Update streak calculation
File: backend/app/routers/habits.py:120–160
Lines: modify calculate_streak() function
What: Query PlannedAbsence for the habit, exclude those dates from streak breaks
Validate: `uv run pytest tests/test_streak.py -v`

### Step 4: Add API routes
File: backend/app/routers/habits.py:200
Lines: add after existing routes
What: POST /habits/{id}/absences and DELETE /habits/{id}/absences/{date}
Validate: `curl -X POST localhost:8000/api/habits/1/absences -d '{"date":"2025-03-01"}'`

### Step 5: Update frontend API client
File: frontend/src/features/habits/api.ts:40
Lines: add after existing functions
What: addAbsence(habitId, date) and removeAbsence(habitId, date) functions
Validate: TypeScript compiles without errors

### Step 6: Update CalendarDay component
File: frontend/src/features/calendar/CalendarDay.tsx
Lines: full file
What: Add visual indicator for absence days (distinct from completion)
Validate: Component renders without errors in browser

## Tests to Write
- [ ] Streak doesn't break on absence date — backend/tests/test_streak.py
- [ ] Streak does break on non-absence missed day — backend/tests/test_streak.py
- [ ] POST /absences returns 201 with valid data — backend/tests/test_absences.py
- [ ] DELETE /absences returns 204 — backend/tests/test_absences.py
- [ ] Calendar shows absence indicator — E2E: playwright test

## Non-Goals
- No bulk absence creation in this iteration
- No recurring absence patterns (weekly, etc.)
- No absence import/export

## Risks
- The streak calculation change could affect existing streaks — run full test suite before merging
- CalendarDay is used in multiple views — check all usages before modifying
```
