# Frontend Rules

## Stack
This project uses Next.js, TypeScript, Tailwind, and i18n. Follow existing project patterns before introducing new ones.

## Next.js Requirement
Before writing or changing application code, read the relevant guide in `node_modules/next/dist/docs/` because this version may differ from common Next.js conventions.

## TypeScript
- Prefer explicit, simple types at boundaries.
- Avoid `any` unless there is a clear local reason.
- Keep component props narrow and readable.
- Do not silence type errors without documenting why.

## React and Next.js
- Respect server/client component boundaries.
- Use client components only for interactivity that requires them.
- Keep data fetching, routing, metadata, and layout patterns aligned with the current app.
- Avoid broad refactors during focused fixes.

## Tailwind and Styling
- Prefer existing tokens, utilities, and component conventions.
- Keep styles close to the component when that matches the project pattern.
- Do not create one-off visual systems for a single task.
- Preserve responsive behavior and avoid layout shifts.

## i18n
- Keep user-facing copy translation-friendly.
- Avoid concatenated sentence fragments that are hard to translate.
- Preserve existing locale routing and message patterns.

## Quality Gates
- Run relevant lint, type, test, or build checks when feasible.
- If a check cannot be run, report why.
- Do not modify unrelated app, config, or generated files.
