# QA Loop Process

## Purpose
Provide a repeatable process for reviewing, fixing, and re-testing work without blurring responsibilities.

## Steps
1. Intake: confirm scope, agent role, allowed files, prohibited files, and success criteria.
2. Review: inspect the current site, implementation, or documentation against relevant baselines.
3. Report: list findings with severity, evidence, expected behavior, and recommended fix.
4. Triage: Orchestrator or owner decides what will be fixed now.
5. Implement: Dev Agent fixes only approved scope.
6. Re-test: QA or Regression Agent verifies the fix and checks adjacent behavior.
7. Close: Release Agent or Orchestrator confirms definition of done.

## Evidence Expectations
- Include page, component, viewport, browser, command, or file reference where relevant.
- Describe observed behavior and expected behavior.
- Avoid vague findings such as "needs polish" without specifics.

## QA-Only Rule
During QA-only tasks, do not edit app code, styles, components, config, or docs unless explicitly requested.

## Standard QA Output
```md
# QA Review

## Verdict
PASS / NEEDS FIX / BLOCKED

## Tested Scope
Pages, flows, viewports, tools.

## Findings
Severity, location, evidence, expected behavior, recommended fix.

## Acceptance Criteria Check
Pass/fail/unknown.

## Retest Notes
What should be checked after fixes.
```
