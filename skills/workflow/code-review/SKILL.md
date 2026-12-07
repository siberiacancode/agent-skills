---
name: code-review
description: Use when reviewing code changes for defects and practical improvements.
disable-model-invocation: true
---

# Code Review

> Before starting, locate, read, and apply these skills:
> - `language`
> - `coding`
> - Relevant `testing`, `practices`, and `packages` skills when applicable

## Review

Establish the review range from the supplied Git ref and target (`HEAD` by default), using their merge base. When invoked by `implementation` without refs, compare its staged and unstaged changes with the established starting state. Inspect the related task when available, surrounding code, tests, and applicable `coding` rules. Establish the existing behavior and impact of the changes before assessing the diff; clarify an indeterminate review range.

Review behavior, regressions, and **Standards** (contracts, types, accessibility, states, styles, architecture, and project conventions). Trace each potential finding through the relevant code and evidence. Include confirmed defects, meaningful convention violations, and optional simplifications with a concrete benefit. Treat code smells as suggestions when the repository conventions permit them.

## Findings

Use `### Code Review · N findings`. Number findings continuously in descending severity order: 🔴 Critical, 🟠 Major, 🟡 Minor, 🔵 Suggestion. Give each finding a short title and exact code location for the review report.

Write the comment itself as a short, natural remark to a teammate looking at the same diff line. Lead with the issue and its practical impact. State confirmed defects directly, ask focused questions about uncertain choices, and phrase optional improvements as suggestions. Include **Repro** or **💡 Possible fix** when they clarify a non-obvious issue or help act on it, without turning every comment into a template.

For precise, localized fixes, provide a ready-to-apply inline suggested change using the Git provider’s native suggestion format. Anchor it to the correct diff lines and verify that the replacement applies cleanly to the current source. Use prose or a code example when the fix spans files or cannot be expressed as a reliable inline suggestion.

Include necessary review-range limitations briefly, and use `0 findings` when no issue is confirmed. Deliver drafts for human review; the invoking `implementation` workflow owns fixes and review iterations.
