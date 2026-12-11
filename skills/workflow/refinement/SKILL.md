---
name: refinement
description: Refine a task into a high-level picture of how the project will change.
disable-model-invocation: true
---

# Refinement

> Before starting, locate, read, and apply these skills:
> - `language`
> - `grilling`

Refinement produces a high-level picture of how the project will change: why it is needed, what we roughly want, and how it works as a whole — not a detailed specification. Questions and the document stay at that level.

## Context and code inspection

Read the provided materials, relevant inputs in `.ai/inputs/`, and the repository before asking questions. Stop reading once more context would not change what we are building. Bring contradictions between sources to the user instead of resolving them silently.

## Resolving questions

Grill the user on decisions that shape the picture. First establish the concrete problem and expected effect, not only a proposed mechanism or vague complaint. Clarify what happens to existing behavior being changed, moved, or removed, and how the change interacts with the system where relevant.

## Specification

Once decisions are settled, write the specification fresh for a colleague who was not in the conversation. Include only agreed facts and scope.

Code you read is context, not content: omit existing code details (such as versions, values, file paths, or internal identifiers) unless that exact detail was agreed as part of the change.

Apply both tests to every sentence and clause while writing; cut anything that fails either:

- **Changes the picture:** Removing it would change how the reader understands what is added, altered, or removed. The reader assumes everything else stays as is, so do not state what stays unchanged; cut Q&A traces, rejected options, confirmed defaults, and out-of-scope work. Mention current behavior only when this change replaces it.
- **States a real choice:** Its opposite is a viable alternative, not a bug. Cut how standard tools work on their own, and leave implementation, error-handling, and verification mechanics for later.

Open with a short paragraph describing the problem, change, and expected outcome. Group the rest by meaningful parts of the change, describing related behavior as one end-to-end flow. Use natural prose and preserve exact names when they matter.

Save to `.ai/features/NN-feature-name/spec.md`, using the next available two-digit number, or update the existing specification. Report the path, briefly summarize the result, and ask for confirmation.
