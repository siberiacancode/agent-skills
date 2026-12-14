---
name: code-review
description: Review code changes for bugs and meaningful simplifications.
---

Confirm the requested diff and intended behavior. Stop if the diff is empty.

For a pull request, read its description and use its actual base and head.
For a branch, compare from the merge base with the specified or default branch.
For commits, inspect the requested commit or range. Respect staged or unstaged
scope. All local edits include both plus untracked files.

Start two reviewers in parallel, each with a fresh context. Give both the same
requirements and full diff. Each reads every changed file and follows callers.
They work read-only, without further delegation, and return all verified
findings with locations, consequences and concrete fixes.

The correctness reviewer checks for missing requirements and traces failures
introduced or exposed by the change. Show the trigger, expected result and
actual behavior. Consider ordering, retries and partial failures.

Have the second reviewer use `$readability`. Look for simplifications
that remove complexity without moving it elsewhere. Leave formatting to tools.

Wait for both reports. Merge findings by root cause and verify uncertain claims.
When coordinating a feature, pass both full reports back to the workflow.

For a standalone review, lead with the verdict. Use `$explain` to show
the practical impact and fix to someone without the diff open.
Flag rare scenarios. Mention missing checks only if they affect the verdict.

Group findings into bugs and simplifications in the user's language.
Unless asked for everything, show up to three bugs and two simplifications
by impact. Fill spare slots from either group and say how many remain.
If neither reviewer found an issue, say so.
