---
name: tickets
description: Turns an agreed specification into verifiable Markdown tasks. Use /tickets to agree on a plan, then review and save each task separately.
disable-model-invocation: true

skills: [grilling, language]
---

# Tickets

Follow the `language` skill and use the project's terminology.

Read the agreed `/refinement` spec at the supplied path or find it in `.ai/features/NN-feature-name/spec.md`. Ask if missing or ambiguous. Review existing tasks in the `tasks/` directory beside the spec and any others referenced. Explore the codebase to understand how the change affects existing functionality. Use `grilling` to resolve decisions about how to organize the work.

## Plan

Each task should deliver a complete result that can be reviewed and verified independently of later tasks.

- Plan each requirement as generally as the specification states it; cases a general requirement covers are not separate requirements, checks, or tests. Distinguish requirements from illustrative examples.
- Consider how much work each task takes to implement and review. If it's too large, split it into smaller, independently verifiable results.
- Keep small documentation updates and extensions to existing tests in the main task. Plan substantial new automated coverage separately.
- Scope automated tests to the changed code. Group scenarios by the behavior they verify.
- Produce each shared result once, in one of the tasks that need it or in a separate task if that simplifies development and lets the others proceed in parallel.

Show a numbered plan with titles, outcomes, what each prerequisite provides, and what can run in parallel. Get explicit approval before writing files.

## Write

Show one draft at a time. Incorporate feedback and get explicit approval before saving and moving on.

Save tasks in the spec's task folder in plan order, continuing the numbering (`1.md`, `2.md`, …). Update existing tasks in place.

Apply agreed decisions to all affected tasks. If the plan or dependencies change, get the revised plan approved before saving.

## Task format

Use a numbered title. Write for a developer who knows the project and can consult the source materials. Make the required changes clear from the task alone.

Describe only this task's own work. Do not mention what other tasks do or verify or what is not required, re-check results of earlier tasks, confirm that existing behavior stays unchanged, or carry over the planning discussion. Briefly name another task's result only when the developer would otherwise rebuild it.

### Цель

Explain why the change is needed and what it achieves.

### Что сделать

Describe only the agreed changes and how the affected parts will work together. Explain unfamiliar concepts through their purpose.

When a task covers several topics, group requirements under descriptive subheadings that show the scope of work on their own. Keep paragraphs short. Use bullet lists whenever readers would otherwise have to unpack multiple distinct items from prose.

Include a detail only if removing it would change what the developer must do, check, or decide. Describe requirements, constraints, and open questions in terms of the domain and behavior, leaving implementation details to the developer. Do not carry over internal names, structures, or data formats from external materials.

### Как проверить

Include this section only when the task introduces or changes an observable outcome of using the product, or of building or releasing the project. Omit it when the task does not change those outcomes and checking it only confirms the work from «Что сделать».

Write short statements in the specification’s terminology. State the expected observable outcome. Avoid step-by-step instructions and UI navigation details. Do not repeat other sections.
