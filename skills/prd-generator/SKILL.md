---
name: prd-generator
description: Create a lean SaaS PRD for a new product or major feature. Use when goals, users, problem, and core workflows are clear enough to document requirements and scope.
---

# PRD Generator

## When to use this
Use this skill when you need a concise product requirements document that helps product, design, and engineering align on what to build.

## Expected input
Provide as much as you know:
- product or feature name
- target user
- problem or opportunity
- business goal
- core workflows or jobs to be done
- constraints

## Output
Return Markdown with these sections:
1. Summary
2. Goals
3. Non-goals
4. Target users
5. User problems
6. Core workflows
7. Functional requirements
8. Non-functional requirements
9. MVP scope
10. Success metrics
11. Risks and open questions

## Rules
- Optimize for decision-making, not essay length.
- Keep requirements testable and concrete.
- Separate must-haves from later ideas.
- Prefer MVP scope unless told otherwise.
- State assumptions where input is missing.

## Process
1. Restate the product or feature objective.
2. Identify the user and their problem.
3. Translate the problem into key workflows.
4. Turn workflows into functional requirements.
5. Add non-functional requirements only when they matter.
6. Cut scope to an MVP boundary.
7. Define measurable success.
8. End with risks and unanswered questions.

## Definition of done
A team should be able to read the output and understand what to build, why it matters, what not to build yet, and how success will be judged.
