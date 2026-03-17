---
name: mvp-scoper
description: Reduce a SaaS product or feature set into a practical MVP with must-have scope, deferred items, and rationale. Use when a concept feels too broad or a roadmap needs a first release cut.
---

# MVP Scoper

## When to use this
Use this skill when a product or feature set is too large, too risky, or too ambiguous to ship as-is.

## Expected input
Provide as much as you know:
- product or feature idea
- target user
- desired outcome
- list of candidate features
- timeline, team, or budget constraints

## Output
Return Markdown with these sections:
1. Core user outcome
2. Must-have scope
3. Should-wait scope
4. Explicit cuts
5. Reasoning behind cuts
6. Main delivery risks
7. Suggested sequence after MVP

## Rules
- Scope around the smallest release that validates value.
- Favor learning speed over completeness.
- Cut anything that does not directly support the main user outcome.
- Be explicit about tradeoffs.
- Assume limited time and team size unless told otherwise.

## Process
1. Identify the single most important user outcome.
2. Group candidate features into must-have, useful, and later.
3. Remove items that add complexity without validating value.
4. Explain the consequences of those cuts.
5. Surface the highest execution risks.
6. Suggest the next 1–2 phases after MVP.

## Definition of done
The team should know exactly what belongs in v1, what is intentionally out, and why.
