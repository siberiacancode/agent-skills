---
name: tickets
description: Use when turning an approved feature into implementation tasks.
disable-model-invocation: true
---

# Tickets

> Before starting, locate, read, and apply these skills:
> - `language`
> - `grilling`

## Process

### 1. Gather context

Use the selected `.ai/features/NN-feature-name/spec.md` and the context already provided. Explore relevant code and existing tasks as needed to understand current behavior and implementation conventions. Resolve decisions that block decomposition through grilling.

### 2. Plan tasks

Split the feature into cohesive, independently reviewable outcomes rather than files, layers, or specification headings. Keep related work together and identify real dependencies so independent tasks can run in parallel.

Present a compact numbered plan with titles, outcomes, and dependencies. Confirm coverage of the agreed scope and ask for approval or corrections before writing tasks.

### 3. Write tasks

Work through approved tasks one at a time. For each task, inspect the relevant code, resolve remaining technical decisions through grilling, and present a concise draft with its outcome, implementation approach, verification, and real dependencies. Save `.ai/features/NN-feature-name/tasks/N.md` only after approval, then proceed to the next task. Preserve existing task numbers when updating.

### 4. Roadmap

After all tasks are approved, offer to create a roadmap. If accepted, group the tasks into outcome-focused stages, each with a short result and a table of `# | Task | Depends on`. Use actual task numbers and dependencies, including dependencies across stages. Show the roadmap for approval before saving `.ai/features/NN-feature-name/roadmap.md`.

Report the created paths.
