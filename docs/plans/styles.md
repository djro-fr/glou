# GLOU Toulouse – Styles Plan (architecture and naming)

How styles are organized and named: global foundations, component styles scoped by Svelte, BEM class names. Current state, rules, renaming map, enforcement and migration.

Related documents: [SPECIFICATIONS.md](../SPECIFICATIONS.md), [accessibility.md](accessibility.md) (focus and state styles), [ci-cd.md](ci-cd.md) (lint stage), [tests.md](tests.md) (component tests).

---

## 1. Goals and approach

### 1.1 Goals

- **No leaks**: a style written for one component never applies to another.
- **Readable names**: a class tells what the element is, in English and in full words.
- **Findable styles**: from a class in the browser, one search finds its file; from a component, its styles are next to it.
- **Enforced**: a linter and the Svelte compiler catch drift, not only reviews.

### 1.2 Approach: global foundations, scoped components, BEM names

Two mechanisms, each with a clear role:

- **Global styles** for what is shared by the whole page: tokens, reset, base element styles, the page frame, third-party overrides, and the splash screen (static HTML in `index.html`).
- **Scoped styles** for components: each component loads its own SCSS file inside its `<style lang="scss">` block. Svelte adds a unique hash to its selectors, so they cannot leak.

```svelte
<style lang="scss">
  @use './FountainDetails.scss';
</style>
```

Sass inlines the file first, then Svelte scopes the result: the styles stay in a separate `.scss` file next to the component, but behave as scoped styles.

**BEM names everywhere**, scoped or not: scoping prevents collisions, BEM keeps names meaningful in DevTools, tests and reviews.

### 1.3 Why this mix

| Option | Verdict |
| --- | --- |
| Strict BEM, all styles global (the current rule) | Collisions are avoided only by discipline |
| Svelte scoped styles written inside each component | Strongest isolation, but moves all CSS into the markup |
| Utility-first (Tailwind) | Full rewrite, duplicates the token pipeline |
| **Global foundations + scoped components + BEM** (chosen) | Isolation by the compiler, separate SCSS files kept, meaningful names, unused selectors reported by Svelte |

---

## 2. Current state

### 2.1 How styles are loaded

- [x] Global: `main.ts` imports `reset.scss`, `tokens.css` and `global.scss`.
- [x] Splash: `Splash.scss` is compiled and inlined in `<head>` by the `glou-splash` Vite plugin (must stay global and self-contained).
- [x] Components with their own file, imported from the script (so global, not scoped): `Dropdown`, `DistrictFilter`, `FountainDetails`, `FountainMap`, `Layout`, `Nav`.
- [x] Components with no file of their own, styled in `global.scss`: `Contact`, `FilterPanel`, `About`, `ToastContainer`, `NotFound`.
- [ ] `svelte.config.js` is empty: `<style lang="scss">` needs `vitePreprocess()` before any component style can be scoped.

### 2.2 Already following BEM

- [x] `dropdown` (`Dropdown.scss`): `dropdown__button`, `dropdown__menu`, `dropdown__option--focused`, `dropdown--open`…
- [x] `splash` (`Splash.scss`): `splash__logo`, `splash__level`, `splash--hidden`, `splash--full`…
- [x] `toast` (`global.scss`): `toast__close`, `toast--error`, `toast--info`, `toast--success`.
- [x] Modifiers set with Svelte `class:` directives on BEM names (`class:dropdown--open`).

### 2.3 Issues

| # | Issue | Examples | Risk |
| --- | --- | --- | --- |
| C1 | Generic names in the global namespace | `.content`, `.field`, `.error`, `.success`, `.primary`, `.secondary`, `.status`, `.center` | A rule written for one component applies to others |
| C2 | Abbreviations | `.op`, `.cl`, `.nc` (fountain status), `.loca-slot`, `.btn-group`, `.filter-btn` | Unclear without reading the code |
| C3 | French names | `.miel` (honeypot), `.quartier` | Mixed languages; the code is in English |
| C4 | Class generated from visible text | `Dropdown.svelte`: `class="custom-dropdown {slugify(label)}"` gives `.quartier`, `.commune`… | Renaming a label in the UI silently breaks its styles |
| C5 | Two block names for one component | `.custom-dropdown` and `.dropdown` | Unclear which one to style |
| C6 | Deep nesting with element selectors | `.fountain-panel .content .close-wrapper button svg` (`FountainDetails.scss`) | High specificity, styles tied to the HTML structure |
| C7 | ID selectors | `nav#main-nav` (`Nav.scss`), `div#map` (`FountainMap.scss`) | Very high specificity |
| C8 | Same class styled in several files | `.close-wrapper` and `.field` (`FountainDetails.scss`, `global.scss`), `.dropdown` (three files) | Result depends on load order |
| C9 | Classes styled but never set in the markup (to verify) | `.active` (`Nav.scss`), `.hidden` (`FountainMap.scss`), `.contact` (`global.scss`) | Dead CSS; for `.active`, the current page is not highlighted ([accessibility.md](accessibility.md) A5) |
| C10 | Classes set in the markup but never styled (to verify) | `.center` (`FilterPanel.svelte`), `.img-center` (`About.svelte`) | Dead markup, or lost styles |
| C11 | Page-level class outside BEM | `.map-page` (`Layout.svelte`) | Inconsistent with the rest |

---

## 3. Layers

| Layer | File | Scope | Content | Naming |
| --- | --- | --- | --- | --- |
| Tokens | `tokens.scss`, `tokens.css` (generated by `npm run build-tokens`) | Global | Design variables | Variables, never edited by hand |
| Reset | `shared/styles/reset.scss` | Global | Browser defaults | Element selectors |
| Base | `shared/styles/global.scss` | Global | Typography, links, form controls, buttons, `body` | Element selectors only, no class |
| Page frame | `shared/layout/Layout.scss` | Global | Main area, page content typography | BEM block `layout` |
| Splash | `shared/components/Splash.scss` | Global, inlined in `<head>` | Splash screen (static HTML, classes added by `splash.ts`) | BEM block `splash` (already done) |
| Third-party | `shared/styles/maplibre.scss` (new) | Global | Overrides of MapLibre controls | Their own classes (`maplibregl-*`), one comment per override |
| Components | One `.scss` file next to each component, loaded in its `<style lang="scss">` | **Scoped** | Everything else | BEM block named after the component |

Rules:

- A style that belongs to one component goes in that component's file, never in `global.scss`.
- Global files hold no component class (except `layout`, `splash` and third-party classes).
- Scoped files can use the tokens (`@use '../../shared/styles/tokens.scss' as *;`).

---

## 4. Naming rules

### 4.1 BEM

- **Block** = the component, in kebab-case: `FountainDetails.svelte` → `fountain-details`, `FilterPanel.svelte` → `filter-panel`, `Nav.svelte` → `main-nav`. One block per file.
- **Element** = a part of the block, `block__element`: `fountain-details__close`, `contact-form__field`. Never an element of an element (`block__a__b`); flatten to `block__b`.
- **Modifier** = a variant or state, `block--modifier` or `block__element--modifier`: `toast--error`, `fountain-details__status--open`, `main-nav__link--current`. Always together with the base class (`class="toast toast--error"`).
- **States are modifiers** (`--open`, `--current`, `--hidden`), not separate classes such as `.active`, `.hidden` or `is-open`.

### 4.2 Words

- English, full words, kebab-case: `honeypot`, not `miel`; `--closed`, not `cl`; `locate-slot`, not `loca-slot`.
- Names describe what the element is, not how it looks: `contact-form__notice--success`, not `green-box`.
- No class built from visible text or data: map the value to a fixed modifier in code (`status_f` → `--open`, `--closed`, `--unknown`).

### 4.3 Selectors

- One class per selector most of the time; at most three levels (`.block--modifier .block__element:hover`).
- Elements and modifiers written with `&__` and `&--` inside the block.
- No ID selector anywhere; IDs are for ARIA references and anchors only.
- No element selector (`button`, `svg`, `h2`) in component files: give the element a class.

### 4.4 Styling a child component

- A parent never styles the inside of a child component. The child exposes a variant instead: a prop that adds a modifier (`<Dropdown variant="district">` → `dropdown--district`).
- `:global(...)` only for third-party markup rendered inside a component (MapLibre controls), with a comment.

### 4.5 Utility classes

- None today. If a real need appears (e.g. `u-visually-hidden` for screen-reader-only text), add it to `global.scss` with the `u-` prefix and list it here.

---

## 5. Renaming map

Proposed names, confirmed in each migration PR and kept up to date here.

| Component | Current | New |
| --- | --- | --- |
| `FountainDetails` | `fountain-panel`, `content`, `close-wrapper`, `field` | `fountain-details`, `fountain-details__card`, `fountain-details__close`, `fountain-details__field` |
| `FountainDetails` | `status op`, `status cl`, `status nc` | `fountain-details__status` with `--open`, `--closed`, `--unknown` |
| `FilterPanel` | `panel-content`, `close-wrapper`, `drops`, `center`, `btn-group`, `filter-btn`, `primary`, `secondary` | `filter-panel__content`, `filter-panel__close`, `filter-panel__filters`, `filter-panel__count`, `filter-panel__actions`, `filter-panel__open-button`, `filter-panel__button--primary`, `filter-panel__button--secondary` |
| `Dropdown` | `custom-dropdown {slugify(label)}` | `dropdown`, plus `dropdown--<variant>` from a `variant` prop |
| `DistrictFilter` | Styles in `DistrictFilter.scss` targeting `.custom-dropdown` | `<Dropdown variant="district">`, styles moved to `Dropdown.scss` under `dropdown--district` |
| `FountainMap` | `div#map`, `filter-bar`, `loca-slot`, `hidden`, `quartier` | `fountain-map__canvas`, `fountain-map__filter-bar`, `fountain-map__locate-slot`, `fountain-map__filter-bar--hidden` (if still used), `dropdown--district` |
| `FountainMap` | MapLibre overrides (`maplibregl-ctrl-*`) | Moved to `shared/styles/maplibre.scss` (global) |
| `Contact` | `contact`, `field`, `error`, `success`, `miel` | `contact-form`, `contact-form__field`, `contact-form__error`, `contact-form__notice--success`, `contact-form__honeypot` |
| `About` | `img-center` | `about__image` |
| `Nav` | `nav#main-nav`, `active` | `main-nav`, `main-nav__link`, `main-nav__link--current` (set with `aria-current="page"`) |
| `Layout` | `map-page` | `layout__main--map` |
| `ToastContainer` | `toasts`, `toast…` | `toast-list`, `toast…` unchanged (already BEM) |
| `NotFound` | Styled through `Layout.scss` typography | `not-found` block only if it gets its own styles |

---

## 6. Enforcement

- [ ] **Svelte compiler**: unused selectors in scoped styles are reported (`css_unused_selector`); `svelte-check` runs in the `frontend` lint entry with `--fail-on-warnings`, so dead CSS fails CI.
- [ ] **Stylelint** in `frontend/` (`stylelint`, `stylelint-config-standard-scss`, plus `postcss-html` to read the `<style>` blocks of `.svelte` files), run by `npm run lint`, so by the `frontend` lint entry ([ci-cd.md](ci-cd.md) 3.1):
  - `selector-class-pattern`: BEM, `^[a-z]+(-[a-z]+)*(__[a-z]+(-[a-z]+)*)?(--[a-z]+(-[a-z]+)*)?$`, with `maplibregl-` and `u-` allowed;
  - `selector-max-id: 0`;
  - `selector-max-compound-selectors: 3` and `max-nesting-depth: 3`;
  - `selector-max-type: 0` in component files (allowed in `reset.scss`, `global.scss` and `Layout.scss`).
- [ ] **Pull request template**: the UI section reminds these rules (`.github/pull_request_template.md`).

Class names written in the Svelte markup are not checked by Stylelint; the Svelte unused-selector warning and reviews cover them.

---

## 7. Migration

One PR per step, each with a visual check before and after (map, filter panel, fountain details, contact, About, 404; mobile and desktop). Commit scope `ui` or the feature scope, e.g. `refactor(map): scope and rename fountain details styles`.

- [ ] `vitePreprocess()` in `svelte.config.js`; Stylelint installed with the rules of section 6, violations listed but not failing CI yet.
- [ ] `shared/styles/maplibre.scss` created; MapLibre overrides moved out of `FountainMap.scss`.
- [ ] `FountainDetails` scoped and renamed; status values mapped to modifiers.
- [ ] `Dropdown` and `DistrictFilter` scoped; `variant` prop replaces the class built from the label (C4, C5).
- [ ] `FilterPanel` given its own scoped file, moved out of `global.scss`, renamed.
- [ ] `FountainMap` scoped and renamed; `div#map` replaced by a class.
- [ ] `Contact` given its own scoped file, moved out of `global.scss`, renamed; honeypot class in English.
- [ ] `Nav`, `About`, `ToastContainer` scoped and renamed; current link styled with a modifier and `aria-current="page"`.
- [ ] `Layout` renamed (stays global); `global.scss` reduced to base element styles.
- [ ] Dead classes removed (C9, C10), confirmed by the Svelte unused-selector warnings.
- [ ] Stylelint and `--fail-on-warnings` switched to failing CI.
- [ ] `CLAUDE.md` working rule updated from "SCSS files are imported globally" to the layers of section 3.
- [ ] Once E2E tests exist, Playwright screenshot comparisons catch visual regressions ([ci-cd.md](ci-cd.md) 3.4).

---

## 8. Review routine

At each pull request that touches styles or markup (also in the pull request template):

- New style for a component → in that component's scoped file, never in `global.scss`.
- New class → BEM, English, full words, block named after the component.
- No ID selector, no element selector in a component file, no selector deeper than three levels.
- No class built from visible text or data; a parent passes a variant prop instead of styling a child's inside.

---

## Last update

December 11, 2026
