# Acceptance Criteria

## Global Criteria
- The site clearly communicates Handmade Studio’s premium, warm, handmade, tactile, calm, natural, elegant, and trustworthy positioning.
- The primary purpose of each page is understandable on mobile without extra explanation.
- Navigation is clear, predictable, and usable by touch.
- Key calls to action are visible, readable, and aligned with user intent.
- Layouts work at common mobile and desktop viewport sizes without overlap, clipping, or broken spacing.
- Copy is concise, polished, and suitable for i18n.
- Visual presentation follows `docs/design/design-system.md` and `docs/design/visual-quality-rubric.md`.
- Accessibility follows `docs/accessibility/accessibility-baseline.md`.
- Security-sensitive behavior follows `docs/security/security-baseline.md`.

## Mobile UX Criteria
- First viewport gives a strong brand/product signal and a clear next action.
- Tap targets are comfortable and not crowded.
- Text remains readable without horizontal scrolling.
- Menus, dialogs, forms, and carousels if present are operable by touch and keyboard.
- Images and media support the product story and do not hide essential content.

## Implementation Criteria
- Next.js, TypeScript, Tailwind, and i18n patterns are consistent with the existing project.
- Relevant Next.js docs in `node_modules/next/dist/docs/` are consulted before app-code changes.
- No unrelated files are changed.
- Checks are run or skipped with a clear reason.

## Done Means
Work is done only when the requested scope is implemented or reviewed, relevant acceptance criteria pass, and remaining risks are documented.
