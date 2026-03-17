---
name: product-review
description: Review a SaaS artifact such as a PRD, roadmap, feature spec, launch plan, or strategy memo and return strengths, issues, risks, and prioritized improvements.
---

# Product Review

## When to use this
Use this skill when you want a structured critique of a product artifact before moving forward.

## Expected input
Provide:
- the artifact to review
- optional context such as company stage, target user, or goals
- optional review lens such as strategy, scope, UX, launch, or metrics

## Output
Return Markdown with these sections:
1. Overall assessment
2. What is strong
3. Issues by severity
4. Missing elements
5. Key risks and tradeoffs
6. Highest-priority improvements
7. Suggested next step

## Rules
- Be direct, but constructive.
- Prioritize issues that change decisions or execution risk.
- Avoid style nitpicks unless they reduce clarity.
- Tie criticism to impact.
- If context is missing, state the lens and assumptions used.

## Process
1. Identify the artifact type and intended use.
2. Evaluate clarity, completeness, and internal consistency.
3. Highlight what is already working.
4. Surface the most consequential weaknesses.
5. Group issues by severity and likely impact.
6. Recommend the smallest high-leverage improvements.

## Definition of done
The author should know what to keep, what to fix first, and whether the artifact is ready for the next stage.
