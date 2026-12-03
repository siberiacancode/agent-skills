---
name: tickets
description: Use when turning an approved feature into implementation tasks.
disable-model-invocation: true
---

# Tickets

> Before starting, locate, read, and apply these skills:
> - `language`
> - `documentation`

## Process

### 1. Gather context

Read the selected `.ai/features/NN-feature-name/spec.md`, relevant files under `documentations/`, existing tasks for the feature, and the implementation where needed. Read `ai/config/tickets.md` if present. Treat the specification as the source of agreed product behavior, documentation as the source of documented contracts and scenarios, and code as the source of existing implementation conventions.

Investigate relevant scope across data and integrations, UI and responsive behavior, localization, mocks, testing, analytics, and infrastructure. Do not invent requirements or resolve product decisions by assumption. If a decision blocks decomposition, read and apply `grilling` and resolve it with the user before continuing.

### 2. Plan tasks

Decompose the feature into cohesive, independently reviewable implementation outcomes, not one task per specification heading, layer, or file. Combine small related changes and separate meaningful groundwork only when it can be implemented and reviewed independently. Include necessary documentation, test cases, mocks, and automated tests in the appropriate tasks; create dedicated tasks only when their scope or dependencies justify it.

Present a compact numbered plan with task titles, one-line outcomes, and actual dependencies. Check that every agreed requirement is covered, no task is oversized, and independent work can run in parallel. Ask for approval or corrections. Do not write task files before approval.

### 3. Write tasks

Create or update `.ai/features/NN-feature-name/tasks/1.md`, `2.md`, and so on. Preserve existing task numbers and unrelated content where possible. Each task must have a descriptive Russian title and these sections:

- **Описание** — the outcome and relevant behavior, without restating the full specification.
- **Реализация** — concrete work, technical constraints, and references to relevant existing documentation or contracts.
- **Тестирование** — meaningful acceptance checks and automated or manual verification, referencing existing test cases when applicable.
- **Зависимости** — include only for real blockers, using task numbers and full titles.

Keep tasks concise, self-contained, and implementation-ready. Do not repeat the same instructions across sections or prescribe unnecessary implementation details.

Create or update `tasks/roadmap.md` with a compact Mermaid Gantt showing task dependencies and parallel work. When dates or estimates are not agreed, label the timeline as illustrative rather than a delivery commitment. Validate task coverage, numbering, references, and acyclic dependencies.

### 4. Publish when configured

If `ai/config/tickets.md` does not configure a publication target, finish with local files only. Otherwise inspect existing remote epics, tasks, and artifacts; prepare a compact publication preview and obtain explicit approval before any remote changes.

Publish or update the parent epic and child tasks, preserving supported dependency links and avoiding duplicates using recorded IDs or stable matches. Publish ZIP artifacts only through the configured supported method. Link the epic to the specification, roadmap, and available artifacts. Verify every successful upload and link before reporting it.

Report the created or updated local paths and, if published, verified remote URLs.
