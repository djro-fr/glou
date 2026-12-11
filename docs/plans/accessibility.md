# GLOU Toulouse – Accessibility Plan

Accessibility target, method, checklists and action plan. The checklists follow the French standard [RGAA 4.1.2](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/) (based on WCAG 2.1 level AA), each item mapped to its [WCAG 2.2](https://www.w3.org/TR/WCAG22/) success criterion, plus the criteria added by WCAG 2.2.

Related documents: [SPECIFICATIONS.md](../SPECIFICATIONS.md), [tests.md](tests.md), [ci-cd.md](ci-cd.md), [search-visibility.md](search-visibility.md) (shared items: page titles, fountain list).

---

## 1. Target and scope

### 1.1 Target

- **WCAG 2.2 level AA** and **RGAA 4.1.2** full conformity.
- The RGAA is mandatory for public bodies and large companies in France, not for this personal project: it is used here as a quality standard and as a portfolio skill.
- Lighthouse accessibility score: 100 (automated checks only, which cover a small part of the criteria).

### 1.2 Pages and states audited (sample)

| Page or state | URL |
| --- | --- |
| Splash screen | `/` (first load) |
| Map with clusters and markers | `/` |
| Filter panel (dialog) | `/`, "Filtrer" button |
| Fountain details | `/`, click on a marker |
| Geolocation (allowed, denied, unavailable) | `/`, locate button |
| Contact form: empty, with errors, sent | `/contact` |
| About page | `/about` |
| Page not found | any unknown URL |
| Error toast | API unavailable |

### 1.3 Test environment

- **Keyboard only** (no mouse), on every page and state.
- **Screen readers**: NVDA + Firefox (Windows), VoiceOver + Safari (macOS and iOS), TalkBack + Chrome (Android).
- **Zoom and reflow**: 200 % text zoom, 400 % page zoom (320 px wide), text spacing bookmarklet.
- **Automated tools**: axe DevTools, WAVE, Lighthouse, the Svelte compiler accessibility warnings (`svelte-check`).
- **Contrast**: Colour Contrast Analyser on the design tokens (`design-system/tokens.json`) and on the screen.
- **Preferences**: reduced motion, forced colors (Windows high contrast), dark mode of the OS.

---

## 2. Known issues

Found by reading the code; to confirm with the manual tests.

| # | Issue | RGAA / WCAG | Impact |
| --- | --- | --- | --- |
| A1 | Fountains are drawn on the map canvas: a keyboard or screen reader user cannot reach a fountain or open its details, and there is no text alternative (list of fountains) | 7.3, 1.1 / 2.1.1, 1.1.1 | Blocking |
| A2 | The page title is the same on every route (`index.html`), it does not change on navigation | 8.6 / 2.4.2 | High |
| A3 | No skip link to the main content | 12.7 / 2.4.1 | Medium |
| A4 | After a route change, the focus stays on the clicked link and nothing is announced | 7.1 / 2.4.3, 4.1.3 | Medium |
| A5 | The active navigation link has no `aria-current="page"` | – / 1.3.1 (good practice) | Low |
| A6 | Navigation icons (`Nav.svelte`) are not hidden from assistive technologies (`aria-hidden="true"` missing) | 1.2 / 1.1.1 | Low |
| A7 | Form fields remove the outline on focus (`outline: 0`) and only change a 1 px bottom border; the dropdown also removes it. Focus may not be visible enough | 10.7 / 2.4.7, 1.4.11 | High, to verify |
| A8 | Placeholder color (`$neutral-400`) may not reach 4.5:1 contrast | 3.2 / 1.4.3 | Medium, to verify |
| A9 | No zoom buttons on the map: zooming relies on gestures (pinch, wheel, double tap) or the keyboard once the map has focus | 13.10 / 2.5.1 | Medium |
| A10 | Toast animation (`fly` transition) ignores `prefers-reduced-motion` | – / 2.3.3 (AAA), comfort | Low |
| A11 | Required fields of the contact form are not indicated in the visible text (only the `required` attribute) | 11.10 / 3.3.2 | Medium, to verify |
| A12 | No accessibility statement page | Legal obligation of the RGAA / – | Medium |

---

## 3. RGAA checklist (with WCAG mapping)

Only the criteria that apply to GLOU are listed. Not applicable: theme 2 (frames), theme 4 (multimedia), theme 5 (data tables).

### 3.1 Images (theme 1)

- [x] **1.1 / 1.1.1** Logos in the About page and the splash have a text alternative (`alt`, `aria-label`).
- [x] **1.2 / 1.1.1** Decorative SVG icons in buttons are hidden (`aria-hidden="true"` in the filter, close and dropdown buttons).
- [ ] **1.2 / 1.1.1** Navigation icons hidden as well (A6).
- [ ] **1.3 / 1.1.1** Alternatives are relevant: the photo of the author and the logo, checked with a screen reader.
- [ ] **1.6 / 1.1.1** Map: a detailed text alternative gives the same information (A1).

### 3.2 Colors (theme 3)

- [ ] **3.1 / 1.4.1** Information is never given by color only: fountain status on markers and in the details also has a text (or shape) indicator.
- [ ] **3.2 / 1.4.3** Text contrast at least 4.5:1 (3:1 for large text), placeholders included (A8).
- [ ] **3.3 / 1.4.11** Contrast of controls and their states (input borders, focus indicator, dropdown, markers and clusters) at least 3:1.

### 3.3 Links (theme 6)

- [x] **6.2 / 2.4.4, 4.1.2** Every link has a name (the navigation links contain visible text).
- [ ] **6.1 / 2.4.4** Every link is explicit from its text or context (About page link to GitHub, footer links if any).

### 3.4 Scripts (theme 7)

- [x] **7.1 / 4.1.2** Dropdowns follow the ARIA "select-only combobox" pattern (`role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`, `role="listbox"`/`option`, `aria-selected`).
- [x] **7.1 / 4.1.2** The filter panel is a native `<dialog>` opened with `showModal()` (focus kept inside, Escape closes).
- [x] **7.1 / 4.1.2** Close buttons have an accessible name (`aria-label="Fermer"`, "Fermer la notification").
- [ ] **7.1 / 4.1.2** Each component is tested with NVDA and VoiceOver: dropdown, dialog, fountain details, geolocation button, toasts.
- [ ] **7.1 / 2.4.3** Focus returns to the "Filtrer" button when the dialog closes, and to the map when the details close.
- [ ] **7.1 / 2.4.3** Route change: focus moved to the page heading and the new page announced (A4).
- [ ] **7.3 / 2.1.1** Everything is usable with the keyboard, fountains included (A1).
- [x] **7.5 / 4.1.3** Status messages are announced: toasts (`aria-live="polite"`, `role="alert"` for errors), live count in the filter panel, contact result (`role="status"`), splash (`role="status"`).

### 3.5 Mandatory elements (theme 8)

- [x] **8.1 / –** HTML5 doctype.
- [ ] **8.2 / –** Valid generated HTML (W3C validator on each page).
- [x] **8.3 / 3.1.1** Default language `lang="fr"`.
- [x] **8.5 / 2.4.2** A page title is present.
- [ ] **8.6 / 2.4.2** The title is relevant for each route, e.g. "Contact – GLOU" (A2).
- [ ] **8.7 / 3.1.2** Language changes are marked (`lang="en"` on English words if any).

### 3.6 Structure (theme 9)

- [x] **9.1 / 1.3.1** One `h1` per page (map, contact, about, 404).
- [ ] **9.1 / 1.3.1** Heading hierarchy checked on each page (no skipped level, fountain details included).
- [x] **9.2 / 1.3.1** Landmarks: `<nav>` and `<main>`.
- [ ] **9.2 / 1.3.1** Footer or header landmark if the layout has one; the navigation has an accessible name if more than one `<nav>` is added.
- [x] **9.3 / 1.3.1** The navigation is a list (`<ul>`).

### 3.7 Presentation (theme 10)

- [ ] **10.4 / 1.4.4** Text readable at 200 % zoom without loss of content.
- [ ] **10.7 / 2.4.7** Focus visible on every interactive element (A7).
- [ ] **10.11 / 1.4.10** No horizontal scrolling at 320 px wide (filter panel, details, contact form, toasts).
- [ ] **10.12 / 1.4.12** Text spacing can be increased without loss of content.
- [ ] **10.13 / 1.4.13** Content shown on hover or focus (if any, e.g. map popups) can be dismissed and hovered.
- [x] **10.8 / 1.3.1** The hidden honeypot field is ignored by assistive technologies and out of the keyboard flow (`aria-hidden`, `tabindex="-1"`).

### 3.8 Forms (theme 11)

- [x] **11.1 / 1.3.1, 3.3.2, 4.1.2** Each contact field has a `<label for>`.
- [x] **11.2 / 2.5.3** Labels are relevant and match the visible text.
- [x] **11.10 / 3.3.1** Errors are linked to their field (`aria-invalid`, `aria-describedby`) and the first invalid field gets the focus.
- [ ] **11.10 / 3.3.2** Required fields are indicated in the visible text, with a legend explaining the indicator (A11).
- [ ] **11.11 / 3.3.3** Error messages suggest how to fix the input (e.g. expected format, minimum length): check each French message.
- [x] **11.13 / 1.3.5** Input purpose declared (`autocomplete="name"`, `autocomplete="email"`).
- [ ] **11.9 / 4.1.2** Buttons have a relevant name ("Envoyer", "Filtrer", "Réinitialiser", "Valider").

### 3.9 Navigation (theme 12)

- [ ] **12.1 / 2.4.5** At least two ways to reach each page: the navigation menu, plus a site map or a footer (to decide; with three pages, the menu on every page may be enough under RGAA 12.1).
- [ ] **12.6 / 1.3.1, 2.4.1** Landmarks let users reach the main zones.
- [ ] **12.7 / 2.4.1** Skip link to the main content, first focusable element (A3).
- [ ] **12.8 / 2.4.3** Tab order is logical on every page and in the dialog.
- [ ] **12.9 / 2.1.2** No keyboard trap (map canvas, dialog, dropdown).
- [ ] **12.11 / 2.1.1** Additional content shown on hover or focus (if any) is reachable with the keyboard.

### 3.10 Consultation (theme 13)

- [x] **13.1 / 2.2.1** No time limit: toasts stay until closed, the splash has no user interaction.
- [x] **13.8 / 2.2.2** The splash animation is stopped with `prefers-reduced-motion` and lasts less than 5 seconds otherwise (minimum 2 s, safety net 15 s only if the map never loads).
- [ ] **– / 2.3.3 (AAA)** Toast transition respects reduced motion (A10).
- [ ] **13.9 / 1.3.4** Works in portrait and landscape.
- [ ] **13.10 / 2.5.1** Gestures on the map (pinch, drag) have a single-pointer alternative: zoom buttons (A9).
- [ ] **13.11 / 2.5.2** Actions are triggered on release (native buttons and links only; check map markers).

---

## 4. WCAG 2.2 criteria not covered by RGAA 4.1.2

- [ ] **2.4.11 Focus Not Obscured (Minimum)**: the focused element is not hidden by the navigation bar, toasts or the filter panel.
- [ ] **2.5.7 Dragging Movements**: moving the map has a single-pointer alternative (zoom buttons, geolocation, filters, or a list of fountains).
- [ ] **2.5.8 Target Size (Minimum)**: interactive targets at least 24 × 24 CSS pixels (close buttons, dropdown options, map controls).
- [x] **3.2.6 Consistent Help**: the contact link is in the same place on every page (navigation).
- [x] **3.3.7 Redundant Entry**: no multi-step form.
- [x] **3.3.8 Accessible Authentication (Minimum)**: no authentication.

---

## 5. Automated checks

- [x] `svelte-check` and the Svelte compiler report accessibility warnings (run in CI with `npm run check`).
- [ ] `eslint-plugin-svelte` accessibility rules enabled and set to error.
- [ ] Component tests use accessible queries (`getByRole`, `getByLabelText`), which fail when a name or role is missing ([tests.md](tests.md) 7).
- [ ] E2E tests run `@axe-core/playwright` on each page and state of section 1.2, and fail on any "serious" or "critical" violation ([ci-cd.md](ci-cd.md) 3.4).
- [ ] E2E keyboard scenario: open the filters, choose a district, validate, open a fountain, close it, all without the mouse.

Automated tools find about a third of the issues: the manual tests of section 1.3 remain required before ticking a criterion.

---

## 6. Accessibility statement

- [ ] Page "Accessibilité" (e.g. `/accessibilite`) linked from every page, with:
  - the conformity status ("non conforme", "partiellement conforme" or "totalement conforme") and the conformity rate from the last audit;
  - the standard and version used (RGAA 4.1.2), the audit date, the sample and the tools;
  - the non-accessible content and its alternatives (e.g. the list of fountains instead of the map);
  - a way to report a problem (contact form) and the remedy (Défenseur des droits).
- [ ] The status is written in the footer or navigation: "Accessibilité : partiellement conforme" (until the audit says otherwise).

---

## 7. Action plan

| Priority | Action | Issue |
| --- | --- | --- |
| High | Accessible list of the filtered fountains (sorted by distance when geolocation is on), each item opening the details; reachable by keyboard and screen reader (also [search-visibility.md](search-visibility.md) 5) | A1 |
| High | Page title per route, updated on navigation (also [search-visibility.md](search-visibility.md) S2) | A2 |
| High | Visible focus indicator on every control (outline with 3:1 contrast) | A7 |
| Medium | Skip link, focus moved to the `h1` on route change | A3, A4 |
| Medium | Zoom buttons on the map (MapLibre `NavigationControl`) | A9 |
| Medium | Required fields indicated in the contact form | A11 |
| Medium | Contrast audit of the tokens (text, placeholders, borders, markers) | A8 |
| Medium | Accessibility statement page | A12 |
| Medium | axe checks in the E2E tests, `eslint-plugin-svelte` a11y rules as errors | 5 |
| Low | `aria-current="page"`, `aria-hidden` on navigation icons | A5, A6 |
| Low | Toast transition disabled with reduced motion | A10 |

---

## 8. Review routine

### At each pull request

Also in the pull request template (`.github/pull_request_template.md`), where they can be ticked for each PR.

- New interactive element → native HTML first, otherwise a documented ARIA pattern; keyboard usable; accessible name.
- New color → contrast checked in the tokens.
- New message (error, success, loading) → announced (live region or focus).
- New page → title, `h1`, link in the navigation.

### At each release

- Keyboard-only pass on the sample of section 1.2.
- Screen reader pass (NVDA or VoiceOver) on the map and the contact form.
- Lighthouse and axe on each page.

### Every year

- Full RGAA audit on the sample, conformity rate updated in the accessibility statement.

---

## Last update

December 11, 2026
