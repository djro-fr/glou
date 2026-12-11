<!--
Title: same format as a commit header, e.g. `feat(map): show nearby fountains` (scopes in CLAUDE.md).
Delete the checklist sections that do not apply to this pull request.
-->

## Summary

<!-- What changes and why, in a few lines. -->

Closes #

## How to test

<!-- Steps to check the change locally, or "covered by the automated tests". -->

1.

## Checklist

### Always

- [ ] Branch named `<type>/<short-kebab-description>`, commits and title follow Conventional Commits with an allowed scope
- [ ] CI passes (lint, type checks, build, tests)
- [ ] No secret, credential or personal data in the diff
- [ ] Tests added or updated for the changed behavior (folders and rules in `docs/plans/tests.md`)
- [ ] `docs/SPECIFICATIONS.md` and the affected plans in `docs/plans/` updated (done items ticked, "Last update" date)

### API (new or changed endpoint, field or validation)

- [ ] Input parsed with a Zod schema, lengths bounded, invalid cases tested, errors in the `{ errors: [{ field, message }] }` format with French messages
- [ ] SQL values parameterized, identifiers whitelisted
- [ ] Postman collection updated
- [ ] `llms.txt`, ARD manifest and OpenAPI updated

### UI (new or changed component, page or message)

- [ ] Native HTML first, otherwise a documented ARIA pattern; usable with the keyboard; accessible name
- [ ] New colors: contrast checked in the design tokens (4.5:1 for text, 3:1 for controls)
- [ ] New messages (error, success, loading) announced (live region or focus)
- [ ] No information shown only on the map: the same content exists as text
- [ ] Component styles in the component's scoped SCSS file; BEM class names in English and full words; no ID or element selector in a component (`docs/plans/styles.md`)
### New page

- [ ] Title, meta description, canonical URL and a single `h1`
- [ ] Link in the navigation, sitemap entry, `llms.txt` entry

### New dependency or external service

- [ ] Dependency justified, maintained, no known vulnerability
- [ ] External host or inline script: CSP updated in `frontend/Caddyfile`
- [ ] New data collected, new external host or new log: GDPR record and privacy policy updated (`docs/plans/gdpr.md`)
