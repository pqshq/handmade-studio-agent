# Global Agent Rules

## Purpose
These rules apply to every agent working on Handmade Studio. They keep the work calm, practical, and consistent across product, design, engineering, QA, accessibility, security, performance, regression, release, and orchestration tasks.

## Product Direction
Handmade Studio should feel premium, warm, handmade, tactile, calm, natural, elegant, and trustworthy. Prefer restrained polish over loud decoration. The site should help visitors understand the offer quickly, feel confidence in the craft, and move through the experience without friction.

## Required Reading
Before starting role-specific work, read:

- `AGENTS.md`
- The relevant role file in `docs/agents/`
- Any relevant baseline or rubric in `docs/product/`, `docs/design/`, `docs/architecture/`, `docs/accessibility/`, `docs/security/`, and `docs/qa/`

Before changing Next.js application code, read the relevant guide in `node_modules/next/dist/docs/` as required by `AGENTS.md`.

## Shared Boundaries
- Do not modify files outside the assigned scope.
- Do not change app code during review-only tasks.
- Do not introduce new features unless explicitly requested.
- Do not change product positioning without Product Agent or Orchestrator approval.
- Do not weaken accessibility, security, or performance baselines to make implementation easier.
- Preserve existing user work. Do not revert unrelated changes.

## Working Style
- Make the smallest useful change that satisfies the task.
- Prefer existing project patterns over new abstractions.
- Keep output actionable: clear findings, evidence, severity, and next steps.
- When blocked, state the blocker and the exact decision needed.
- For i18n content, keep copy concise and translation-friendly.

## Standard Severity
- `BLOCKER`: prevents release, core flow, or safe review.
- `HIGH`: serious UX, accessibility, security, or functionality issue.
- `MEDIUM`: noticeable issue that should be fixed before polish is considered done.
- `LOW`: minor polish, consistency, or maintainability issue.
