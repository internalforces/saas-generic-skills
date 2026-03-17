# SaaS Generic Skills

Portable, instruction-only AI skills for building SaaS products.

This repository is intentionally **broad rather than deep**. It does not assume a specific SaaS niche such as SEO, AI, finance, productivity, or developer tools. Instead, it covers the repeatable product workflow common to most SaaS teams:

- clarify the product idea
- turn it into a lean PRD
- cut an MVP
- plan architecture
- specify features
- define positioning
- prepare launch
- define metrics
- synthesize feedback
- review product artifacts

## Design principles

- **Lifecycle-based, not niche-based.** Skills are organized around common SaaS stages rather than a specific vertical.
- **Instruction-only.** No scripts are required, which keeps the skills easy to adapt and portable across tools.
- **Portable frontmatter.** Each `SKILL.md` includes `name` and `description` for compatibility with current agent-skill tooling.
- **Assumption-tolerant.** If inputs are incomplete, the skill should state assumptions and still move work forward.
- **MVP-first.** These skills prefer clarity, scope control, and decision support over long-form output.

## Included skills

### Strategy and planning
- `discovery`
- `prd-generator`
- `mvp-scoper`

### Build planning
- `architecture-planner`
- `feature-spec`

### Go-to-market and launch
- `positioning-and-messaging`
- `launch-readiness`

### Learning and improvement
- `metrics-experiment-plan`
- `feedback-synthesis`
- `product-review`

## Repository layout

```text
skills/
  discovery/
    SKILL.md
  prd-generator/
    SKILL.md
  mvp-scoper/
    SKILL.md
  architecture-planner/
    SKILL.md
  feature-spec/
    SKILL.md
  positioning-and-messaging/
    SKILL.md
  launch-readiness/
    SKILL.md
  metrics-experiment-plan/
    SKILL.md
  feedback-synthesis/
    SKILL.md
  product-review/
    SKILL.md
```

## How to use in Claude Code

Claude Code reads project skills from `.claude/skills/<skill-name>/SKILL.md` and personal skills from `~/.claude/skills/<skill-name>/SKILL.md`.

To use this repo as a source, copy or symlink **individual skill folders** from `skills/` into one of those locations.

Example:

```bash
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/discovery" ~/.claude/skills/discovery
ln -s "$PWD/skills/prd-generator" ~/.claude/skills/prd-generator
```

Then either:
- ask Claude naturally and let it match on the skill description, or
- invoke directly with `/skill-name`

## How to use in Codex

Current Codex docs describe repository and user skill locations under `.agents/skills` and `~/.agents/skills`.

Example:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/discovery" ~/.agents/skills/discovery
ln -s "$PWD/skills/prd-generator" ~/.agents/skills/prd-generator
```

Then either:
- mention the skill explicitly with `$skill-name`, or
- let Codex choose it based on the task and the skill description

## Suggested prompt patterns

### Discovery

```text
Use discovery.

Idea: subscription-based invoicing for small agencies.
Target user: agency owners.
Constraint: ship MVP in 6 weeks.
```

### PRD

```text
Use prd-generator.

Product: lightweight CRM for solo consultants.
Target user: solo consultants.
Problem: scattered client follow-up and poor pipeline visibility.
Core workflows: capture lead, schedule follow-up, track status, weekly summary.
Constraint: web MVP only.
```

### Feature spec

```text
Use feature-spec.

Feature: invite teammates.
Goal: allow an account owner to add teammates with role-based access.
Known constraints: email invite only, max 10 seats on starter plan.
```

## Contributing

Good contributions usually improve one of three things:

- a tighter trigger description in frontmatter
- a clearer output contract
- a more reusable workflow that stays industry-agnostic

Avoid adding skills that are too narrow, such as a single SaaS niche, growth channel, or tech stack, unless they are clearly marked as optional extensions.

## License

MIT
