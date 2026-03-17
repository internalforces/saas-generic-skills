---
name: launch-readiness
description: Evaluate whether a SaaS product or feature is ready for beta or public launch, and produce a prioritized launch checklist with blockers, risks, and next actions.
---

# Launch Readiness

## When to use this
Use this skill before a beta, limited release, general availability launch, or major feature rollout.

## Expected input
Provide as much as you know:
- product or feature being launched
- target audience
- release type and timeline
- known dependencies
- current state of product, support, analytics, billing, and communications

## Output
Return Markdown with these sections:
1. Launch summary
2. Readiness by area
3. Critical blockers
4. High-priority risks
5. Required pre-launch actions
6. Day-one checklist
7. First-week watch metrics
8. Launch recommendation

## Rules
- Focus on launch-critical issues, not nice-to-have polish.
- Consider product, reliability, analytics, support, and communication readiness.
- Distinguish blockers from manageable risks.
- Keep the checklist prioritized.
- State assumptions when evidence is incomplete.

## Process
1. Clarify the launch type and audience.
2. Check the minimum product experience.
3. Review operational readiness areas proportionally.
4. Identify blockers that should stop launch.
5. Identify risks that can be mitigated while still launching.
6. Produce an ordered action list and launch recommendation.

## Definition of done
The team should know whether to launch now, launch with conditions, or delay—and exactly what to do next.
