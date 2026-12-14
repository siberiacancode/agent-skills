---
name: implementation
description: Use before writing or changing code and tests.
---

Read one or two nearby modules. Follow their current naming, structure,
exports and test style. Reuse existing utilities.

Keep simple steps inline. Extract a helper when its name explains the work
without opening it. Place it beside related utilities. Keep paired operations
like reading and writing at the same level of detail.

Name regexes and non-obvious protocol or domain values in UPPER_SNAKE_CASE.
Group related constants in one object, as in SLASHES.REPEATED and SLASHES.TRAILING.
Use a function for patterns built from arguments.

Separate logical steps with blank lines. Keep braces consistent across an
if chain and give nested loops room. Explain surprising constraints or
workarounds in a short comment. Leave unrelated comments alone.

Test the module's behavior with real collaborators. For I/O, clocks or heavy
subsystems, mock only the direct dependency. Avoid spying on internal helpers
or repeating the implementation in the expectation.

Keep each scenario's inputs visible at the call site. Separate setup,
action and assertions with blank lines.

Reread the diff as a newcomer. Can you see what each call takes, what it
changes and why each branch exists? Simplify anything you have to decode.

Use `$explain` when reporting changes directly to the user.
