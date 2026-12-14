---
name: pragmatism
description: Check whether complexity is justified.
---

Start with what users need. Read the requirements and trace how
callers use the code. Check assumptions about future needs and
backward compatibility against the project. Existing behavior
alone doesn't make it a requirement.

Review the implementation and proposed fixes independently.
What would users lose if we removed the behavior? What problem
would remain if we skipped the fix? Check whether the scenario
can actually occur and how much it matters.

Compare the proposal with the smallest change that solves the
same problem. Follow both through the same use case, including
the call sites. Weigh the benefit against any added complexity.

For each disputed change, recommend what to keep, remove or
change and give the deciding reason. Show a simpler solution
when one exists. If nothing needs changing, say so.

Use `$explain` when presenting recommendations to the user.
Do not modify code.
