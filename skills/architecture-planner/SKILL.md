---
name: architecture-planner
description: Outline a practical architecture for a SaaS product or major feature, including core components, data flow, interfaces, and tradeoffs. Use after scope and workflows are reasonably clear.
---

# Architecture Planner

## When to use this
Use this skill when a team needs a technical plan that is high-level enough for alignment but concrete enough to guide implementation.

## Expected input
Provide as much as you know:
- product or feature scope
- major workflows
- expected scale or traffic patterns
- constraints such as team size, timeline, cost, compliance, or existing stack
- integrations, if any

## Output
Return Markdown with these sections:
1. Architecture summary
2. Main components
3. Data model outline
4. Key data flows
5. External integrations
6. Operational concerns
7. Tradeoffs and alternatives
8. Recommended implementation sequence

## Rules
- Prefer boring, maintainable choices over novelty.
- Align with the existing stack if one is given.
- Do not over-engineer for unlikely scale.
- Call out assumptions and risk areas.
- Keep the plan implementation-oriented, not academic.

## Process
1. Restate the scope and technical constraints.
2. Identify the minimum set of components needed.
3. Map how data enters, moves, and is stored.
4. Highlight where integrations or async workflows matter.
5. Address reliability, auth, analytics, and observability at a proportional level.
6. Present the main tradeoffs and a recommended path.

## Definition of done
An engineering team should be able to start implementation with a shared mental model of components, data flow, and tradeoffs.
