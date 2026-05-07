# Accessibility Baseline

## Goal
Handmade Studio should be refined and welcoming for users across devices, input methods, and assistive technologies.

## Baseline Requirements
- Use semantic HTML for headings, landmarks, navigation, buttons, links, lists, and forms.
- Maintain logical heading order.
- Ensure all interactive elements are keyboard reachable.
- Provide visible focus states.
- Use accessible names for icon-only controls.
- Keep text and control contrast readable.
- Do not rely on color alone to communicate state.
- Ensure form labels, instructions, errors, and success messages are clear.
- Respect reduced-motion preferences for nonessential animation.
- Keep mobile tap targets comfortable and not crowded.

## Images and Media
- Provide useful alt text for meaningful images.
- Use empty alt text for purely decorative images.
- Avoid autoplaying disruptive media.
- Ensure text over images remains readable at all viewport sizes.

## Review Checklist
- Keyboard navigation
- Focus order and focus visibility
- Screen-reader names and roles
- Contrast
- Touch target size and spacing
- Form labeling and errors
- Reduced motion behavior

## Severity Guidance
- `BLOCKER`: core flow cannot be completed with keyboard or assistive tech.
- `HIGH`: missing labels, focus traps, unreadable contrast, or inaccessible navigation.
- `MEDIUM`: accessibility issue with a workaround.
- `LOW`: minor improvement.
