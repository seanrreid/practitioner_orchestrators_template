# Context Discipline

Why context management matters and the practical habits that keep it healthy. This is the theory behind the workflow — understanding it helps you know when to break the rules and when the rules are saving you.

---

## The core problem

Claude's context window is its entire working memory. It has no memory between sessions. Every decision — every line of code, every file it reads, every assumption it makes — is determined entirely by what's currently in the context window.

As the context window fills, quality degrades. This often starts around 40% of the window. When you're in this degraded region, Claude becomes less precise, more hedged, and more likely to make mistakes — regardless of how capable the underlying model is.

**The problem isn't the model. It's the input.**

---

## What pollutes context

**Large reads.** Dumping entire files into context when you only needed 20 lines. The remaining 480 lines are dead weight that the model has to read on every token it generates.

**Correction loops.** Each time you correct Claude, that correction becomes part of the context history. Three corrections means the context now contains a story of failure — and the most likely continuation of that story is another failure.

**Noisy history.** Exploratory back-and-forth that was useful during research but is now just noise during implementation. The model is still reading all of it.

**Scope drift.** Starting with one task and gradually shifting to another in the same session. The early context is now irrelevant but the model is still carrying it.

---

## What keeps context clean

**`CLAUDE.md`** is your always-loaded, compact fact set. It handles the project-wide context so you don't have to re-establish it in every session. Keep it dense and accurate.

**Plans** are compacted research artifacts. The `/plan` command does the heavy reading, then compresses what it learned into a precise plan. Execution starts from the plan, not from the exploratory reads that produced it.

**Phase transitions** are natural compaction points. Research ends, planning begins from the research artifact. Planning ends, execution begins from the plan. Each phase gets a clean start seeded only with what the previous phase produced.

**`/compact`** is your escape hatch. When a session has gotten noisy — too many corrections, too much exploratory reading, scope drift — compact it and start fresh. The compaction artifact carries forward everything that matters. The noise gets left behind.

---

## Trajectory

LLMs learn patterns within a conversation. If your session has:

1. Model makes a mistake
2. You correct it
3. Model makes another mistake
4. You correct it again

...the most statistically likely next token is another mistake. The model has learned the pattern of this conversation: make mistake, get corrected. You're not fixing it by correcting more — you're reinforcing the failure trajectory.

**The fix is to reset the trajectory**, not to correct more carefully. Run `/compact` and start fresh.

Conversely, a session that starts with clean context, correct information, and successful steps builds a positive trajectory. Each success makes the next step more likely to succeed.

This is why `/prime` matters at the start of a session and why phase transitions are worth the overhead of a compaction step.

---

## The practitioner's heuristics

**Before starting:** Run `/prime`. Cost: ~2 minutes. Benefit: avoids 30 minutes of correction.

**During planning:** The plan is a compaction of research. Trust it over your recollection of the exploratory reading that produced it.

**During execution:** One step at a time. Confirm before proceeding. Stop and compact if it gets messy.

**After 3 corrections:** Stop. Don't correct a 4th time. Run `/compact` and start fresh.

**When responses get vague:** Context is polluted. Run `/compact`.

**At the end of a session:** If you'll continue tomorrow, run `/compact` before closing. Tomorrow-you will thank today-you.

---

## The 40% rule

When Claude Code's context usage approaches 40%, quality starts degrading. You can see context usage in the Claude Code interface. Treat 35% as your warning threshold — compact before you hit 40%, not after.

This is especially important during `/execute`. Long execution sessions can fill context quickly, especially if intermediate tool outputs aren't being trimmed.

---

## Why this is worth the discipline

The alternative — just prompting and correcting until it works — feels faster in the short term. And for simple tasks, it is. But for complex features in real codebases, the correction loop compounds:

- Each correction adds noise
- Noise degrades quality
- Degraded quality requires more correction
- More correction adds more noise

You end up spending more time correcting than implementing. The practitioner workflow breaks this cycle by keeping context clean and transitions explicit.
