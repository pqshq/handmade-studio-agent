# Security Baseline

## Goal
Keep the site trustworthy and avoid avoidable exposure of user data, secrets, or unsafe browser behavior.

## Baseline Requirements
- Never commit secrets, tokens, private keys, or credentials.
- Do not expose server-only values to client code.
- Validate and sanitize user input at appropriate boundaries.
- Treat contact forms, search fields, and user-generated content as untrusted.
- Use safe external links, including `rel="noopener noreferrer"` when opening a new tab.
- Avoid dangerous HTML injection. If unavoidable, document the source and sanitization.
- Keep dependencies intentional and avoid adding packages without clear need.
- Do not log sensitive user data.

## Forms and User Data
- Request only data needed for the user goal.
- Make error messages helpful without exposing internals.
- Consider spam and abuse risk for public forms.
- Preserve privacy expectations for contact or inquiry flows.

## Review Checklist
- Secrets exposure
- Client/server data boundary
- Input handling
- External links
- Dangerous rendering
- Dependency risk
- Error and logging behavior

## Severity Guidance
- `BLOCKER`: secret exposure, unsafe auth/data access, or exploitable injection.
- `HIGH`: serious data handling or unsafe rendering risk.
- `MEDIUM`: security weakness with limited impact.
- `LOW`: hygiene improvement.
