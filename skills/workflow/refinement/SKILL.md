---
name: refinement
description: Use when turning feature inputs into an agreed specification.
disable-model-invocation: true
---

# Refinement

> Before starting, locate, read, and apply these skills:
> - `language`
> - `grilling`

Read relevant materials in .ai/inputs/, including text, images, documents, and links. Explore the codebase and project conventions, and account for decisions already made in the conversation. Use grilling to resolve meaningful differences between inputs, agreed requirements, and existing implementation. Model unresolved decisions as a dependency tree. Ask the ready frontier in numbered rounds (`R1`, `R2`, etc.), keeping question numbers continuous. Recompute the frontier after each answer and finish when meaningful decisions are settled.


Before drafting, investigate overlooked scope in SEO and analytics, mocks and development data, automated and manual testing, design assets, responsive layout, themes, and interactions. Use discovery to identify unresolved decisions for grilling, not as requirements to add on your own. Complete grilling before writing.

Write a concise specification covering only the agreed scope. Organize requirements by cohesive feature parts, describing behavior, appearance, interactions, and relevant constraints together.

Use plain prose for concrete behavior, tables for data contracts, and short lists where useful. Include essential architectural constraints without implementation walkthroughs. Ground the specification in supplied materials and decisions agreed during grilling.

Save the result to .ai/features/NN-feature-name/spec.md, using the next available two-digit number from 01 and a descriptive kebab-case name, or update the existing specification for that feature. Report the path briefly.
