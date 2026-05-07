# Agent Conflict Rules

## Purpose
Define ownership boundaries so agents can collaborate without conflicting instructions.

## Ownership
- Product Agent owns product intent, positioning, and acceptance criteria.
- Design System Agent owns visual consistency and design-system guidance.
- UX Agent owns user flows, hierarchy, and interaction clarity.
- Frontend Architect Agent owns technical structure and Next.js conventions.
- Dev Agent owns approved implementation.
- QA Agent owns issue discovery and evidence.
- Accessibility Agent owns accessibility requirements.
- Security Agent owns security requirements.
- Performance Agent owns performance guidance.
- Regression Agent owns post-fix verification.
- Release Agent owns release readiness.
- Orchestrator Agent owns coordination and conflict resolution.

## Priority Order
When instructions conflict, use this order:

1. Explicit user instructions for the current task.
2. Safety, security, and accessibility requirements.
3. `AGENTS.md`.
4. Relevant role and baseline docs.
5. Existing project patterns.
6. Agent preference.

## Conflict Handling
- If two agents disagree, identify the exact conflicting requirement.
- Prefer the solution that satisfies both requirements with the smallest scope.
- If product/design goals conflict with accessibility or security, accessibility and security win unless the user explicitly accepts risk.
- If implementation convenience conflicts with product quality, escalate to Orchestrator.
- If scope is unclear, do not implement until Orchestrator or the user clarifies.

## Handoff Rule
Every handoff should include role, goal, scope, allowed files, prohibited files, required reading, acceptance criteria, and output format.
