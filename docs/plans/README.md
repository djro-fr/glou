# GLOU Toulouse – Project Plans

Plans with checklists and action plans, one file per topic. The product itself (user stories, data model, API) is described in [SPECIFICATIONS.md](../SPECIFICATIONS.md).

In every plan, `[x]` means in place and checked, `[ ]` means to do or to verify.

Checkboxes are only used for one-time tasks; recurring routines (at each pull request, every month, every year) and permanent rules are plain lists or paragraphs, since they are never "done".

The per-PR items are gathered in the pull request template (`.github/pull_request_template.md`), where each PR gets its own checkboxes. When a change affects a plan, tick the done items, update the text and its "Last update" date in the same change (rule in `CLAUDE.md`).

## Files

| Plan | Covers | Main open items |
| --- | --- | --- |
| [Tests](tests.md) | Vitest unit, UI and integration tests: tooling, folder structure, test cases, phases | Everything: no automated test yet; phase 1 starts with the app/server split |
| [CI/CD](ci-cd.md) | Target pipeline: lint, tests, SonarQube, E2E, API docs, build, deploy, verify, ZAP, JMeter, cleanup | Lint stage first, then tests, SonarQube, images built in CI and pulled from GHCR |
| [Security](security.md) | Threat model, backend, frontend, headers, secrets, VPS, supply chain, incident response | Rate limiting on the contact form, Dependabot and `npm audit`, branch protection |
| [Accessibility](accessibility.md) | WCAG 2.2 AA and RGAA 4.1.2 checklists, audit method, accessibility statement | Keyboard and screen reader access to the fountains (list), page titles, visible focus |
| [GDPR](gdpr.md) | Record of processing, information of visitors, processors, rights, retention, breaches | Legal notice, privacy policy, notice under the contact form, retention of contact emails |
| [Styles](styles.md) | Global foundations and scoped component styles, BEM naming, audit, renaming map, Stylelint, migration | Generic and abbreviated class names in the global namespace, a class built from visible text, unused classes |
| [Search visibility](search-visibility.md) | SEO, AEO, GEO and LLMO: technical SEO, content, structured data, AI crawlers and agents | Titles per page, pre-rendering, sitemap and canonical URLs, Search Console and Bing |

## Last update

December 11, 2026
