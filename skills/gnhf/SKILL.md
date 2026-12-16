---
name: gnhf
description: "Good night, have fun. Ask about predictable blockers before the user leaves, then work uninterrupted and save new questions for their return. Use when `/gnhf` is invoked or the user says they are leaving or going afk."
---

Assume the user is available for a brief pre-flight unless they say they are already away or ask to skip it.

## Pre-flight

1. Quickly review the goal, current state, and likely next steps. Look up readily available facts. Skip detailed planning.
2. Ask only about missing decisions, access, or approvals likely to stall work or materially change the outcome. Batch independent questions with `AskUserQuestion` (or the host's equivalent), recommended option first. Wait for answers and ask any necessary follow-ups.
3. If a known blocker remains, explain what still needs the user's attention. Otherwise, as soon as there are no open questions, say “You can safely leave now. I’ll continue uninterrupted.” Enter **While Away** without waiting for confirmation.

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
