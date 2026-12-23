---
name: gnhf
description: "Good night, have fun. Ask about predictable blockers before the user leaves, then keep working on the current task uninterrupted and hold new questions in chat until they return. Use when `/gnhf` is invoked or the user says they are leaving or going afk."
---

Continue the task in progress: `/gnhf` changes how questions are handled, not what is worked on. Assume the user is available for a brief pre-flight unless they say they are already away or ask to skip it.

## Pre-flight

1. From what you already know of the remaining work, ask only about missing decisions, access, or approvals likely to stall it or materially change the outcome. Batch independent questions with `AskUserQuestion` (or the host's equivalent), recommended option first. Wait for answers and ask any necessary follow-ups. No questions is the best outcome.
2. If a known blocker remains, explain what still needs the user's attention. Otherwise say “You can safely leave now. I’ll continue uninterrupted.” and resume at once, without waiting for confirmation.

## While Away

- Pick up exactly where the work stood. Do not restart, re-plan, or widen scope.
- Never stop to ask, report progress, or check in.
- When a question comes up, pin it and keep going: take the most reasonable reversible option and record it as an assumption, or move on to work that does not depend on the answer.
- Pin in chat, one line each (`Pinned: <question> — assumed <option>`), so pins survive context compaction. Write no files for them.
- Approval rules are unchanged: an action that needs the user's OK is pinned, not taken.

## Stop

Keep going as long as useful work remains. Stop only when one of these holds:

- The task is complete in its entirety and ready for review.
- Pinned questions block all remaining work, or are so many or so weighty that continuing would likely be wasted.
- The user says they are back (e.g., "I am back").

## Report

- One line: what is done, or what blocks.
- List the assumptions taken.
- Ask every pinned question still relevant with `AskUserQuestion` (or the host's equivalent), recommended option first. Batch independent questions in one call; ask dependent ones after their answers. Drop questions made moot. No questions is the best outcome.
