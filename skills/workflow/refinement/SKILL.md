---
name: refinement
description: Refine a task into a high-level picture of how the project will change.
disable-model-invocation: true

skills: [language, grilling]
---

# Refinement

Refinement produces a high-level picture of how the project will change: why it is needed, what we roughly want, and how it works as a whole — not a detailed specification. Questions and the document stay at that level.

## Context and code inspection

Read the provided materials, relevant inputs in `.ai/inputs/`, and the repository before asking questions. Stop reading once more context would not change what we are building. Bring contradictions between sources to the user instead of resolving them silently.

## Resolving questions

First state the established picture from the materials and repository, then use `grilling` to settle only the decisions needed to agree on the overall direction: the goal, the main parts and boundaries between them, major user- or developer-facing shifts, and any relevant build, deploy, or runtime setup.

Leave out any local behavior, edge case, or interface detail that can be decided during design or implementation without revisiting that direction—unless it is the point of the task.

## Specification

Once decisions are settled, first write a brief outline in chat (no approval needed): the core change in one sentence, the sections a colleague who missed the discussion needs to approve it, and any discussed details you are leaving out for later design. Then write the specification fresh for a colleague who was not in the conversation.

Introduce the main concepts by purpose before referring to them, show how they work together, and explain what changes for users. Cover the whole change, not just the Q&A, and include only agreed facts and scope.

Code you read is context, not content: omit existing code details (such as versions, values, file paths, or internal identifiers) unless that exact detail was agreed as part of the change.

Apply both tests to every sentence and clause while writing; cut anything that fails either:

- **Changes the picture:** Removing it would change how the reader understands what is added, altered, or removed. The reader assumes everything else stays as is, so do not state what stays unchanged; cut Q&A traces, rejected options, confirmed defaults, and out-of-scope work. Mention current behavior only when this change replaces it.
- **States a real choice:** Its opposite is a viable alternative, not a bug. Cut how standard tools work on their own, and leave implementation, error-handling, and verification mechanics for later.

Open with a heading and a short paragraph describing the problem, change, and expected outcome. Group the rest by meaningful parts of the change, describing related behavior as one end-to-end flow. Use natural prose, preserve exact names when they matter, and show brief usage pseudocode when it clarifies how the main parts connect or how users call them.

Save to `.ai/features/NN-feature-name/spec.md`, using the next available two-digit number, or update the existing specification. Report the path, briefly summarize the result, and ask for confirmation.
