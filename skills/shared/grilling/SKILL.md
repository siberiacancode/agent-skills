---
name: grilling
description: Use when a task requires the user to resolve decisions or choose between alternatives.
---

# Grilling

Grill the user until each meaningful decision is settled. Find facts in the provided materials, code, and tools. Decisions belong to the user.

Ask one decision per question. Present meaningful options with their main trade-offs and allow a custom answer. Mark one `💡 Recommended` when justified. Match the number of options to the decision rather than filling a fixed count. Treat the user's answer, not the recommendation, as the decision.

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
