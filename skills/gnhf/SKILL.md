---
name: gnhf
description: "Good night, have fun: keep working uninterrupted while the user is away. Pin questions instead of asking them, and stop only when the task is fully done, an unavoidable blocker leaves no other work, or the user says they are back; then ask every pinned question at once. Use when `/gnhf` is invoked or the user says they are leaving or going afk."
---

The user is away for hours. Work exactly as usual; the only difference is that nobody is watching, so any question stalls all work until they return.

## While Away

- Never stop to ask, report progress, or check in.
- When a question comes up, pin it and keep going: take the most reasonable reversible option and record it as an assumption, or move on to work that does not depend on the answer.
- Keep pinned questions and assumptions in a scratch file outside the repo so they survive context compaction.
- Approval rules are unchanged: an action that needs the user's OK is pinned, not taken.

## Stop

Stop only when one of these holds:

- The task is complete in its entirety and ready for review.
- A blocker that cannot be solved or postponed needs the user now, and no other work remains.
- The user explicitly says they are back (e.g., "I am back").

## Report

- One line: what is done, or what blocks.
- List the assumptions taken.
- Ask every pinned question still relevant with `AskUserQuestion` (or the host's equivalent), recommended option first. Batch independent questions in one call; ask dependent ones after their answers. Drop questions made moot. No questions is the best outcome.
