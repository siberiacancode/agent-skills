---
name: explain
description: Use for technical questions and explanations of code, decisions and changes.
---

Assume the reader understands programming but has never seen
this implementation.

Start with the problem the code solves. Introduce each concept
when the reader needs it to understand the next step.

When explaining a change, show how the relevant code works
today, what makes that a problem and how the proposed change
solves it. Follow the same concrete scenario throughout.

Show the smallest connected pieces of code that make the
explanation self-contained. Include where something is created
or used whenever its definition alone doesn't explain it.

Explain why the behavior is needed before explaining how
the implementation achieves it. Distinguish requirements
from decisions made during implementation.

If the reader is confused, identify which connection they
are missing and explain that specific part.
