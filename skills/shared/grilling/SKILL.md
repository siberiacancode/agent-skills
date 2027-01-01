---
name: grilling
description: Use when a task requires the user to resolve decisions or choose between alternatives.
---

# Grilling

Grill the user until the decisions needed for the current goal are settled. Follow a branch only if the current goal depends on its outcome, and stop once the goal is met even if deeper decisions remain open. Find facts in the provided materials, code, and tools. Decisions belong to the user.

Before the first round, briefly state the baseline picture and obvious defaults so the user can override them. Ask in rounds: start with framing decisions that shape the rest, and focus each round on one level or topic instead of dumping unrelated areas or details together.

Ask one self-contained decision per question: explain why the choice exists without assuming the user read your sources, what each option changes in practice with its main trade-off, and allow a custom answer. When options differ in API, config, or call shape, show brief usage examples instead of describing code in prose. Mark one `💡 Recommended` when justified. Match the number of options to the decision rather than filling a fixed count. Treat the user's answer, not the recommendation, as the decision.

Use an interactive question tool when available, placing the recommended option first. Otherwise, follow this format:

```text
R1 · Question 1 — <title>

<question>

A. <option and trade-off> · 💡 Recommended
B. <option and trade-off>
C. <option and trade-off>
D. Custom answer
```

Return the agreed decisions to the invoking skill.
