---
name: write-report
description: Write a concise Markdown report with code links when the user wants to understand an implemented feature, PR, commit, or subsystem. Trace how it works end to end and why key decisions matter. Skip for isolated factual questions, planning, reviews, or reproduction guides.
---

# Write Report

Write for a technical reader who knows the problem but hasn't read the code. They should be able to predict what happens in a concrete case and know where to verify it.

## Establish the scope

- For a PR, check the base and head, read the diff, then trace the surrounding code at that head. Distinguish new behavior from what already existed. Flag any mismatch with the local checkout or stated plan.
- Let the user's questions guide the depth. Verify actual callers, configuration, and tests. Distinguish what's implemented, enabled by default, deployed, and tested when those differ.
- Create a separate `REPORT_<topic>.md` beside the matching `PLAN_<topic>.md`, otherwise in the project root. Use a short snake_case topic, e.g. `REPORT_post_training.md`. Respect project conventions and explicit destinations, including chat-only requests. Update an existing report on the same subject in place. Leave unrelated files and the implementation alone.

## Follow one real execution path

1. Open with what the user can now do, what changed, and the key design decision. Identify the revision briefly. For a multi-component system, show who owns what and how data moves in one compact table or diagram.
2. Walk from the initiating action to the observable result in execution order. Use numbered headings named after events, such as **Starting a session** or **Applying new weights**. At each important boundary, name who acts, what they receive, what changes, and what triggers the next step.
3. Trace one concrete example through the core logic using real defaults. Show which conditions pass or fail, what changes, and how that affects the next step or iteration. Explain shared behavior once, then compare variants where they diverge.
4. Follow the result through storage and subsequent use. Explain relevant failure, retry, cancellation, and resume paths where they branch. End with material limits or unverified behavior and their practical consequences. Omit empty sections.

## Anticipate the next question

Use these prompts selectively while investigating. Fold answers into the relevant step.

- **Where did this come from?** Distinguish upstream code, a paper's method, an existing internal implementation, and local adaptations. Check the original before claiming parity or attributing a choice. Explain what a custom path reuses, what it bypasses, and why the difference matters. Separate documented intent from inferred rationale.
- **What does this number control?** Distinguish fixed constants, editable defaults, inherited values, and derived quantities. Give units and cadence. Show how settings interact at a boundary. For example, “With a 10-episode warm-up and five updates per episode, episodes 1–9 fill the replay buffer. Episode 10 grants the first five updates. Episode 11 grants five more.”
- **Which version is used?** Track identity across creation, publication, activation, and resume. Say what happens concurrently, what blocks, when a change takes effect, and whether an ID, revision, or copy is reused. A short illustrative timeline can settle this in a few lines.
- **What actually gets updated?** For learning algorithms, distinguish collected data from fresh samples, which policy produced each, how samples are scored and combined, and where gradients go. Identify frozen, trainable, averaged, and deployed weights. Explain each loss or variant's effect and provenance. Say whether learning is on-policy or off-policy and why, separately for different updates if needed.
- **What happens when it fails?** Distinguish a valid negative outcome from missing or invalid data. Say what is kept, skipped, retried, or shown to the user. Quantify meaningful storage, latency, or compute costs when evidence permits. Label estimates and examples.

## Write and verify

- Use plain language, short paragraphs, and consistent names. Define unfamiliar terms and acronyms on first use. Replace vague verbs like “handles” with the actual operation. Cut boilerplate, file inventories, repeated summaries, and commentary about the investigation.
- Use a small table for comparisons, a short code excerpt or faithful pseudocode for control flow, and a formula only when it explains the calculation faster. Define symbols and translate the result into behavior. Label pseudocode and preserve actual nesting, update counts, and ordering.
- Link the decisive function, test, or original source beside the claim. Use descriptive Markdown links to exact lines, pinned to the inspected commit for PRs or relative to the report for local files. Keep the explanation readable without opening links.
- Recheck links, numbers, branch conditions, and examples against the implementation. Call out consequential discrepancies plainly. Separate evidence from recommendations. Never imply a test ran because it exists.
- Link the finished report in chat with the main takeaway and any material caveat. For follow-ups, answer directly and fold durable clarifications into the relevant section of the report. Correct stale claims in place. Keep the conversation history out of the file.
