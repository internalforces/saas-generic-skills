---
name: feedback-synthesis
description: Synthesize customer feedback, interviews, support tickets, or user notes into themes, pain points, opportunities, and recommended actions for a SaaS team.
---

# Feedback Synthesis

## When to use this
Use this skill when you have qualitative input from customers or users and need structured insight rather than a raw summary.

## Expected input
Provide one or more of these:
- interview notes
- support tickets
- survey responses
- call summaries
- churn reasons
- free-form feedback documents

## Output
Return Markdown with these sections:
1. Source summary
2. Main themes
3. Repeated pain points
4. Feature requests and desired outcomes
5. Frictions by journey stage
6. Suggested product actions
7. Suggested messaging or onboarding actions
8. Confidence and evidence notes

## Rules
- Group feedback by theme, not by person.
- Preserve signal strength: repeated issues should stand out.
- Distinguish symptoms from root problems.
- Do not treat every request as a roadmap commitment.
- Note when evidence is weak, biased, or incomplete.

## Process
1. Identify the source types and likely bias.
2. Cluster comments into recurring themes.
3. Separate problems, requests, and emotional reactions.
4. Map issues to product stages where possible.
5. Recommend actions with a rough priority.
6. Note confidence based on repetition and evidence quality.

## Definition of done
A product team should be able to turn the output into prioritized product, onboarding, or messaging decisions.
