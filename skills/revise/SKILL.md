---
name: revise
description: Persist project lessons, findings, and wrong approaches so future work can recall them
metadata:
  author: haru
  version: 1.3.0
---

# Revise

Persist durable lessons from the current work in the owning repository, where any later agent can find them. A task's issue, PR or handoff records *where the work is*; this records *what should change future behaviour*.

## When to use

After a meaningful discovery — a workflow worth repeating, a non-obvious project fact, or (most importantly) a dead end an agent should not re-walk. Capture while context is fresh. Not for ordinary task status, which belongs in the owning issue, PR or handoff.

## Classify

Read the user's free-form text and classify it yourself; ask only if it is too vague to preserve. Keep each lesson short and actionable — "do X because Y", not a transcript.

| Class | Means | Default file |
| --- | --- | --- |
| `work-experience` | how work was actually done | `docs/lessons/learnings.md` |
| `finding` | a non-obvious fact or gotcha | `docs/lessons/learnings.md` |
| `wrong-approach` | something tried and rejected | `docs/lessons/pitfalls.md` |

An architectural *choice* is a decision record, not a lesson: write it where the repository keeps its ADRs.

## Flow

1. **Find the home.** Check the owning repository's instructions (`AGENTS.md`, `CLAUDE.md`) for a named home for lessons or pitfalls; harus-workstation, for example, names `docs/runbooks/pitfalls/`. Failing that, use the repository's existing lesson or pitfall convention. Use the default files above only when neither exists.

2. **Dedup.** Search that home for the topic and read the matches. Append `seen-again YYYY-MM-DD: <evidence>` only for genuinely new evidence; skip an unchanged repeat. If the lesson contradicts an old one, correct the old entry rather than adding a rival.

3. **Write** under that repository's own conventions and templates. In the default files:

   - `learnings.md` — `## YYYY-MM-DD — <title>`, then Type (`work-experience`|`finding`) / Lesson
   - `pitfalls.md` — `## YYYY-MM-DD — <slug>`, then Status (`active`|`resolved`) / Tried / Why it failed / Do instead

4. **Confirm** in one line.

## Pitfalls

A pitfall warns future agents away from a rejected path; an ADR explains a *chosen* one. Write one entry per dead end, with a title that states the concrete warning. When the dead end is obsolete, set its status to `resolved` and add the date and why it no longer applies.

Preserve evidence and its limits: an observed failure is not proof of a root cause, and one task's workaround is not a universal policy.

## Confirmation

After a write, confirm its destination. For an unchanged repeat, say `No revision needed: existing lesson already covers this evidence.` Do not claim a save when nothing was written.

```text
Revision saved: <class> -> <file>.
```
