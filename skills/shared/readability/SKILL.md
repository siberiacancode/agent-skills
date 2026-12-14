---
name: readability
description: Review how easy the code is to understand.
---

Read the code as if you were seeing it for the first time.
Use the conventions from `$implementation`.

Notice where you have to stop and figure out what something
means, why a condition exists or how the data changes.

Read each call site on its own. Can you understand what happens
without opening every helper?

For each confusing piece, explain what makes it hard to follow
and show a clearer version that preserves behavior.
Use `$explain` when reporting directly to the user.

More lines are fine if they make the code easier to understand.
Leave understandable code alone.
