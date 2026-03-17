---
name: feature-spec
description: Turn a SaaS feature idea into a build-ready specification with flows, requirements, acceptance criteria, edge cases, dependencies, and rollout notes.
---

# Feature Spec

## When to use this
Use this skill when one feature needs sharper definition before design or engineering work begins.

## Expected input
Provide as much as you know:
- feature name
- user goal
- trigger or entry point
- known constraints
- policy, plan, or access rules
- related dependencies

## Output
Return Markdown with these sections:
1. Feature goal
2. Primary user flow
3. Alternate and failure flows
4. Functional requirements
5. Acceptance criteria
6. Edge cases
7. Dependencies
8. Analytics or events to track
9. Rollout considerations

## Rules
- Write requirements that can be checked or tested.
- Use concise language and a stable structure.
- Cover failure states, permissions, and boundary conditions.
- Avoid implementation detail unless it affects product behavior.
- If something is unknown, label it clearly.

## Process
1. Define what user problem the feature solves.
2. Describe the main successful flow.
3. Add alternate states, failures, and permission scenarios.
4. Convert flows into requirements and acceptance criteria.
5. Surface dependencies and rollout considerations.
6. Add a light analytics plan where relevant.

## Definition of done
The output should be detailed enough for design and engineering to estimate and build with fewer follow-up questions.
