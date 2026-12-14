---
name: feature-workflow
description: Delegate spec tasks, cross-component features and API or architecture changes.
---

Coordinate from the parent thread. Use this for implementation requests only.
Use the full cycle for a spec task, even a small one. Leave other small,
isolated edits to `$implementation`. Never restart this workflow in a child.

Read the task and affected code. Share a brief plan covering the expected
behavior, scope and checks. Keep pre-existing edits separate from the work.

Check T3 Code's available models. Pass the provider, model and effort explicitly.
Honor user overrides. Ask before substituting an unavailable model.

Use codex/gpt-6.3-astra with reasoningEffort=medium for implementation and fixes.
Give one writer the task and scope. Have them use `$implementation` and run
the relevant checks. Verify the result against the requirements before review.

Run `$code-review` on the complete feature diff. Use codex/gpt-6.3-astra
for both parallel reviewers, with reasoningEffort=high for correctness
and reasoningEffort=medium for the `$readability` pass.

Give antigravity/gemini-4-neon with thought_level=high the task, diff and
both completed reports, even if empty. Have it use `$pragmatism` on the
implementation and proposed fixes. The coordinator handles failed reviews
before proceeding. A failed review never counts as an empty report.

Accept a fix only when it is necessary to meet the task requirements
or prevent a concrete regression in supported behavior.

Existing code, passing tests and reproducible edge cases alone
do not establish a requirement. Check whether the expected behavior
is correct and still relevant before preserving it.

Follow the `$pragmatism` recommendations unless you can show
a requirement or concrete consequence the reviewer overlooked.
Explain any disagreement before delegating the fix.

Delegate only accepted fixes and rerun affected checks. Repeat review
on substantially changed behavior or architecture. Stop when requirements
are met and no material issues remain.

Inspect the final diff against the original requirements.
Remove behavior and complexity that the task does not need,
including additions introduced during review.

Use `$explain` for the final walkthrough. Explicitly report any remaining
deviations from the requirements and disagreements with `$pragmatism`,
with their reasons. Mention risks and unchecked behavior.
Only commit, push or open a pull request when requested.
