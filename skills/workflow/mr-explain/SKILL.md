---
name: mr-explain
description: Use when a code change needs author-side explanations for reviewers.
disable-model-invocation: true
---

# MR Explain

> Before starting, locate, read, and apply these skills:
> - `language`

Inspect the MR/PR diff, relevant task, and surrounding code. Identify decisions whose motivation or trade-offs are not clear from the change itself. Use the diff to establish what changed and the task to establish why; distinguish confirmed intent from inference.

Draft one short Markdown comment per meaningful explanation, anchored to the relevant file and changed line. Explain the decision, constraint, or trade-off in plain language rather than narrating the code. Show only comments that add useful context for a reviewer. Present comments for the author's review without publishing them.
