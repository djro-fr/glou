# GLOU Toulouse – Test Plan

Automated unit and integration tests with [Vitest](https://vitest.dev/). This document describes the strategy, the tooling, the prerequisite refactors and the test cases to write, split into small phases (one PR each).

Related documents: [ci-cd.md](ci-cd.md) (how the tests run in the pipeline, E2E), [security.md](security.md), [accessibility.md](accessibility.md).

---

## 1. Goals and scope

### Goals

- Catch regressions in input validation, fountain filtering and the shared error contract `{ errors: [{ field, message }] }` (used by every endpoint and by the frontend).
- Run the tests in CI, so a failing test blocks the `deploy` job.
- Keep tests fast and deterministic: no network, no real email, no dependency on the production data.

### In scope

- Backend unit tests (DTOs, services, controllers, middleware, env config).
- Backend integration tests: HTTP → Express → a real PostgreSQL test database.
- Frontend unit tests (helpers, shared reactive state, loaders, splash screen).
- Frontend component tests (phase 3).

### Out of scope (for now)

- End-to-end/browser tests (Playwright), security (ZAP) and load (JMeter) tests: planned in [ci-cd.md](ci-cd.md).
- MapLibre rendering (`FountainMap.svelte`): needs a real browser and WebGL.
- Visual regression and front-end performance tests (Lighthouse is run manually).

The Postman collection (`docs/postman/GLOU.postman_collection.json`) stays as the manual/exploratory tool, and is still the only way to check a real email delivery (**Manual** folder).

---

## 2. Tooling

| Package | Runner | Environment | Extra libraries |
| --- | --- | --- | --- |
| `backend/` | Vitest | `node` | `supertest` (+ `@types/supertest`) for HTTP |
| `frontend/` | Vitest | `node` by default, `jsdom` per file when the DOM is needed | `@sveltejs/vite-plugin-svelte` (runes in `*.svelte.ts`), `jsdom`, `@testing-library/svelte` (phase 3) |
| `db/` | none for now | – | – |

- **Config**: one `vitest.config.ts` per package, with one Vitest project per test type (`unit`, `integration` in the backend; `unit`, `ui` in the frontend), each with its own environment, setup file and include pattern. The frontend config reuses the Svelte plugin so `$state` modules compile; it must not require `VITE_API_URL` (stub it with `vi.stubEnv` where needed).
- **Scripts**:
  - `npm test`: every Vitest project of the package, single run (what CI calls);
  - `npm run test:watch`: watch mode;
  - one script per type: `test:unit`, `test:integration` (backend, needs the test database), `test:ui` (frontend).
- **Coverage**: `@vitest/coverage-v8` on `src/` (and `config/` in the backend) only, reported (`npm test -- --coverage`) with no threshold at first; thresholds are added in phase 4 once the baseline is known.
- **TypeScript**: test files follow the repo rules (explicit `.ts` extensions, `import type`, `.svelte.js` for runes modules, no enums). The build configs only include `src/` (and `config/`), so a `tsconfig.test.json` per package (`noEmit`, includes `tests/`) is added and run by the `check` script: tests are type-checked but never compiled into `dist/`.

### 2.1 Folder structure

Tests never live next to the source code. Each package has a `tests/` folder split by test type, and the cross-package tests (E2E, load, security) live in a `tests/` folder at the repository root.

```text
backend/
├── src/ · config/                      # application code, no test file here
├── tests/
│   ├── unit/                           # mirrors src/ and config/, one file per module
│   │   ├── config/env.test.ts
│   │   ├── Controller/contactController.test.ts
│   │   ├── Controller/fountainController.test.ts
│   │   ├── DTO/contactSchema.test.ts
│   │   ├── DTO/fountainFilters.test.ts
│   │   ├── DTO/fountainId.test.ts
│   │   ├── Middleware/errorHandler.test.ts
│   │   └── Service/fountainService.test.ts
│   ├── integration/                    # one file per API resource, real Postgres
│   │   ├── contact.int.test.ts
│   │   ├── districts.int.test.ts
│   │   ├── fountains.int.test.ts
│   │   ├── health.int.test.ts
│   │   └── http.int.test.ts            # CORS, headers, unknown routes
│   ├── fixtures/                       # test data only
│   │   └── fountains.sql
│   ├── helpers/                        # shared test code (load fixtures, close the client…)
│   └── setup/                          # one Vitest setup file per project
│       ├── unit.setup.ts
│       └── integration.setup.ts
├── tsconfig.test.json
└── vitest.config.ts

frontend/
├── src/                                # application code, no test file here
├── tests/
│   ├── unit/                           # mirrors src/, logic without rendering
│   │   ├── features/contact/contactSchema.parity.test.ts
│   │   ├── features/map/districts.test.ts
│   │   ├── features/map/filters.test.ts
│   │   ├── shared/components/splash.test.ts
│   │   ├── shared/components/toasts.test.ts
│   │   └── shared/helpers/string.test.ts
│   ├── ui/                             # mirrors src/, Svelte component tests
│   │   ├── features/contact/Contact.test.ts
│   │   ├── features/map/FilterPanel.test.ts
│   │   ├── features/map/FountainDetails.test.ts
│   │   └── shared/components/ToastContainer.test.ts
│   ├── fixtures/                       # fountains.ts, districts.ts (typed sample data)
│   ├── helpers/                        # mockFetch, render helpers
│   └── setup/
│       ├── unit.setup.ts
│       └── ui.setup.ts
├── tsconfig.test.json
└── vitest.config.ts

tests/                                  # repository root: needs the whole stack
├── e2e/                                # Playwright, own package.json
│   ├── specs/                          # *.spec.ts, one file per user journey
│   ├── fixtures/
│   ├── helpers/                        # Mailpit client, page helpers
│   ├── docker-compose.e2e.yml
│   ├── playwright.config.ts
│   └── package.json
├── load/                               # JMeter
│   ├── glou.jmx
│   ├── scripts/seed-load-data.ts
│   └── data/                           # generated CSV files, ignored by Git
└── security/
    └── zap/rules.tsv                   # accepted ZAP alerts, with a reason each
```

Rules:

- **Mirror the source path**: `src/DTO/fountainFilters.ts` is tested in `tests/unit/DTO/fountainFilters.test.ts`. A test file's location tells which module it covers, and a missing file shows a missing test.
- **One folder per test type**, never mixed: `unit/` (no database, no DOM rendering), `integration/` (real database), `ui/` (rendered components), `e2e/` (browser and full stack).
- **Suffixes tell the runner**: `*.test.ts` for Vitest unit and UI tests, `*.int.test.ts` for integration tests, `*.spec.ts` for Playwright only, so Vitest never picks up an E2E file and the other way around.
- **Test data only in `fixtures/`**, shared code only in `helpers/`, setup only in `setup/`. A test file never imports another test file.
- **Imports from `tests/` to `src/`** use relative paths with the `.ts` (or `.svelte.js`) extension, like the rest of the code.
- **New test type** (e.g. contract tests) means a new sibling folder and a new Vitest project, never a subfolder of an existing type.

---

## 3. Prerequisites (testability)

These changes come first, in phase 1, with no behavior change.

### 3.1 Backend: split app and server

`backend/src/app.ts` calls `app.listen(3000)` at import time, so it cannot be imported by `supertest`.

- `src/app.ts`: builds and **exports** the Express app (`config/env.ts` stays the first import).
- `src/server.ts` (new): imports the app and calls `listen`.
- Update the entry point everywhere: `dev` (`tsx --env-file=../.env src/server.ts`), `start` (`dist/src/server.js`) and `backend/Dockerfile` (`CMD ["node", "dist/src/server.js"]`).

### 3.2 Backend: modules with side effects at import

- `config/env.ts` parses `process.env` at import and throws if SMTP/CORS variables are missing.
- `config/database.ts` connects with a top-level `await client.connect()` and calls `process.exit(1)` on failure.

Consequences:

- **Unit tests** mock the Repository layer (`vi.mock('../Repository/fountainRepository.ts')`, …), so `database.ts` is never loaded. When the app itself is imported (controller tests through `supertest`), a Vitest setup file provides fake but valid env values (`SMTP_*`, `CONTACT_RECIPIENT`, `CORS_ORIGINS`).
- **Integration tests** load a setup file that points `POSTGRES_*` at the test database before the app is imported, and close the client in `afterAll` (`client.end()`).
- **Contact**: `src/Repository/contactRepository.ts` is **always** mocked. No test may send a real email.

### 3.3 Frontend: module-level state

- `features/map/districts.svelte.ts` keeps a module-level `requested` flag; `shared/components/splash.ts` reads the DOM, `matchMedia` and starts timers at import.
- Tests that need a fresh module use `vi.resetModules()` followed by a dynamic `await import(...)`, and `vi.useFakeTimers()` for timers.
- Shared `$state` objects (`filters`, `toastState`) are reset in `beforeEach` (`resetFilters()`, emptying `toastState.list`).

### 3.4 Duplicated contact schema

`contactSchema` exists in both `backend/src/DTO/contactSchema.ts` and `frontend/src/features/contact/contactSchema.ts`. A **parity test** (frontend side, importing both files) runs the same set of valid and invalid inputs through each schema and expects identical results and messages, so the two copies cannot drift apart silently.

---

## 4. Backend unit tests (no database)

### 4.1 `src/DTO/fountainFilters.ts`

| Input (`req.query`) | Expected |
| --- | --- |
| `{}` | valid, all fields `undefined` |
| `{ city: '  Toulouse ' }` | valid, trimmed to `Toulouse` |
| `{ city: '   ' }` | invalid, "Le nom de ville doit avoir au moins 1 caractère" |
| `{ city: 'x'.repeat(21) }` | invalid (max 20) |
| `{ district: '3' }` / `{ district: 3 }` | valid, coerced to `3` |
| `{ district: 'abc' }` | invalid, "Le quartier doit être un numéro" |
| `{ district: '1.5' }` | invalid, "Le quartier doit être un entier" |
| `{ district: '0' }`, `{ district: '-2' }` | invalid, "Le quartier doit être positif" |
| `{ district: '2147483648' }` | invalid, "Le numéro de quartier est trop grand" |
| `{ type: 'x'.repeat(51) }`, `{ status: '' }` | invalid |
| `{ foo: 'bar' }` | invalid, issue code `unrecognized_keys` (strict object) |

### 4.2 `src/DTO/fountainId.ts`

- Valid: `'1'`, `'481'`, `String(PG_INTEGER_MAX)`.
- Invalid with the French message: `'abc'` (numéro), `'1.5'` (entier), `'0'` and `'-1'` (positif), `String(PG_INTEGER_MAX + 1)` (trop grand).

### 4.3 `src/DTO/contactSchema.ts`

- Valid payload; fields are trimmed.
- `name`: empty after trim / 101 characters → invalid.
- `email`: invalid format, 255 characters → invalid.
- `subject`: fewer than 5 characters, 151 characters, contains `\n` or `\r` → invalid ("Le sujet ne doit pas contenir de retour à la ligne", protects the email headers).
- `message`: fewer than 10 characters, 5001 characters → invalid.
- `fieldLabels` covers every schema key.

### 4.4 `src/Service/fountainService.ts` (repository mocked)

| Filters | Expected call to `getAllFountains(where, values)` |
| --- | --- |
| `{}` | `('', [])` |
| `{ city: 'Toulouse' }` | `(' WHERE f.city = $1', ['Toulouse'])` |
| `{ city: 'Toulouse', district: 3, type: 'X', status: 'Y' }` | `$1…$4` in key order, joined with `AND`, values in the same order |
| `{ city: undefined, type: 'X' }` | undefined keys skipped: `(' WHERE f.type_f = $1', ['X'])` |
| `{ city: "x' OR 1=1 --" }` | the value appears only in `values`, never in `where` |

- `getFountainByIdService(5)` forwards the id and returns the repository result (including `null`).

### 4.5 Controllers (services mocked, called through `supertest` on the exported app)

#### Fountains

- `GET /fountains?foo=1` → 400, `{ errors: [{ field: null, message: 'Paramètre(s) inconnu(s) : foo' }] }`.
- `GET /fountains?district=abc` → 400, `field: 'district'`.
- `GET /fountains?city=Toulouse` → 200 with the service result; the service receives the parsed filters.
- `GET /fountains/abc` → 400, `field: 'id'`.
- `GET /fountains/9999` with the service returning `null` → 404, `{ errors: [{ field: null, message: 'Fontaine introuvable' }] }`.
- Service rejects → 500 via `errorHandler` (generic message).

#### Contact

- Valid body → 200, `{ message: 'Merci, votre message a bien été envoyé.' }`, the service receives the trimmed data.
- Honeypot (`website` filled) → 200 with the same message, the service is **not** called.
- Invalid body → 400; each message is prefixed with the field label (`Nom : …`, `E-mail : …`).
- Non-object body (e.g. `[]` or no body) → 400 with the `Formulaire : …` prefix.
- Service throws → 500, "Une erreur est survenue lors de l'envoi. Merci de réessayer plus tard."
- Once rate limiting is added ([security.md](security.md) 3.3): requests over the limit → 429 in the `{ errors }` format, the service is not called.

#### Districts and health

- `GET /districts` → 200 with the service result.
- `GET /health`: 200 `{ status: 'ok' }`; service rejects → 500.

### 4.6 `src/Middleware/errorHandler.ts`

- Returns 500 `{ errors: [{ field: null, message: 'Une erreur interne est survenue. Merci de réessayer plus tard.' }] }`.
- The body never contains the error message or stack trace.
- If `res.headersSent` is true, it calls `next(err)` and writes nothing.

### 4.7 `config/env.ts` (`vi.stubEnv` + `vi.resetModules`)

- `CORS_ORIGINS='http://a.test, https://b.test'` → `['http://a.test', 'https://b.test']`.
- Rejected: an origin with a path (`https://a.test/app`), a trailing slash (`https://a.test/`), an empty list.
- `POSTGRES_HOST`/`POSTGRES_PORT` default to `127.0.0.1` / `5433`; `POSTGRES_PORT='abc'` or `70000` → error.
- Missing or invalid `SMTP_USER`/`CONTACT_RECIPIENT` → error.

---

## 5. Backend integration tests (HTTP → Express → PostgreSQL)

### 5.1 Test database

- Database `glou_test`, same schema as dev: `db/init/01-schema.sql` + `db/init/02-seed-districts.sql`, then `backend/tests/fixtures/fountains.sql`.
- **Fixtures**: about 10 fountains, enough to cover:
  - 2 cities (Toulouse and another one);
  - fountains with a district and without one (`district_number` null);
  - several `type_f` values;
  - an empty `status_f`;
  - known ids, so `/fountains/:id` can be asserted.
- **Isolation**: the endpoints are read-only, so the fountain table is truncated and reloaded once per test file (`beforeAll`), not per test.
- **Local**: the dev compose Postgres (port 5433) with a second database `glou_test`; env vars for the test run come from the integration setup file (never from `.env`).
- **CI**: a `services: postgres:18` container in the backend job, initialized by a step that runs the SQL files with `psql`.

### 5.2 Cases

#### `GET /health`

- 200 `{ status: 'ok' }`.

#### `GET /fountains`

- No filter → every fixture fountain, each with `name_d` from the join; `name_d` is `null` when there is no district.
- Each filter on its own (`city`, `district`, `type`, `status`) returns exactly the expected fixture ids.
- Combined filters (`city` + `district` + `type`) → intersection.
- Filter matching nothing → 200 `[]`.
- Unknown param / invalid value → 400 (same shape as in unit tests).

#### `GET /fountains/:id`

- Existing id → 200 with the fountain and `name_d`.
- Missing id → 404; invalid id → 400.

#### `GET /districts`

- Returns every district from `02-seed-districts.sql` with `number_d` and `name_d`. The query has no `ORDER BY`, so the test compares as a set (or the query gets an `ORDER BY number_d` if order matters to the UI).

**`POST /contact`** (repository mocked, the rest is real)

- 200 valid, 400 invalid, honeypot 200 without sending.

#### HTTP-level behavior

- CORS: a request with an allowed `Origin` gets `Access-Control-Allow-Origin` back; a request from another origin does not.
- `X-Powered-By` header is absent.
- An unknown route returns 404.
- Optional: database failure → `/health` returns 500 (simulated by making `client.query` reject).

---

## 6. Frontend unit tests

### 6.1 `src/shared/helpers/string.ts` (table-driven)

- `capitalize`: lowercases then capitalizes each word, including after a hyphen or apostrophe and with accented letters (`'ÉGLISE SAINT-ÉTIENNE'` → `'Église Saint-Étienne'`); particles `de`, `des`, `du`, `la`, `d'`, `l'` stay lowercase except as the first word.
- `orthograph`: `'Av '` → `'Avenue '`, `'Bd '` → `'Boulevard '`, `'Pl '` → `'Place '`, `'L '` → `'l’'`.
- `capitalizeList`: each part between `' / '` (default separator) is capitalized; custom separator.
- `sanitizeString`: end-to-end on real addresses picked from the source CSV (`db/data/`).
- `slugify`: accents removed, special characters dropped, spaces/underscores → `-`, no repeated or leading/trailing dashes, `undefined` → `''`.
- `truncateText`: shorter than or equal to the limit → unchanged; longer → cut + `...`; default limit 25.

### 6.2 `src/features/map/filters.svelte.ts`

- Initial state: `city = 'Toulouse'`, other filters `null`.
- `setCity('Blagnac')` clears the district; `setCity('Toulouse')` keeps it; `setCity(null)` clears it.
- `setDistrict(3)` forces `city = 'Toulouse'`; `setDistrict(null)` leaves the city unchanged.
- `resetFilters()` restores the initial state.
- `isDistrictAvailable`: true only for `'Toulouse'`.
- `matchesFilters(f)`: each filter individually, `null` = no constraint, all combined.
- `matchesFilters(f, except)`: the excluded key is ignored (this drives the faceted dropdown counts).

### 6.3 `src/shared/components/toasts.svelte.ts`

- `addToast` adds a toast with an incremental id and the given type.
- Adding a message already shown is ignored.
- `removeToast(id)` removes only that toast.

### 6.4 `src/features/map/districts.svelte.ts` (`fetch` stubbed with `vi.stubGlobal`, fresh module per test)

- Success: list mapped to `{ ...district, id: number_d, label: 'N. name' }`, `loading` becomes `false`.
- `response.ok === false` or a rejected `fetch` → `addToast(LOAD_ERROR_MESSAGE, 'error')`, `loading` becomes `false`, the error is logged.
- Calling `loadDistricts()` twice triggers a single `fetch`.
- The URL is built from `VITE_API_URL` (stubbed).

### 6.5 `src/shared/components/splash.ts` (`jsdom`, fake timers, `matchMedia` and `performance.now` mocked, fresh module per test)

- Without a `#splash` element, nothing throws.
- `reportProgress` counts each step once and is ignored after `markAppReady`.
- `markAppReady` is idempotent; the splash gets `splash--full`, then `splash--hidden`, not before the 2 s minimum.
- The element is removed on `transitionend` (own target only) or after the fallback delay.
- Safety net: without `markAppReady`, the splash is hidden after 15 s.
- Reduced motion: no animation, removed directly once ready.

### 6.6 `src/features/contact/contactSchema.ts`

- Parity test with the backend schema (see 3.4).

---

## 7. Frontend component tests (phase 3)

With `@testing-library/svelte` in `jsdom`; `fetch` mocked, no real API. Elements are queried by role and accessible name (`getByRole`, `getByLabelText`), so a missing label or role fails the test ([accessibility.md](accessibility.md) 5).

- **`ToastContainer`**: renders the toasts from `toastState`; the close button removes one.
- **`Contact.svelte`**: client-side validation messages; successful submit (fetch 200) shows the success state; a 400 response shows the field errors returned by the API; a 500 or network error shows an error toast; the honeypot field is not visible.
- **`FilterPanel` / `DistrictFilter` / `Dropdown`**: option counts follow `matchesFilters` with `except`; the district picker is disabled outside Toulouse; reset restores the defaults; keyboard selection.
- **`FountainDetails`**: sanitized address and status label.
- **Excluded**: `FountainMap.svelte` (needs WebGL, candidate for a future E2E test).

---

## 8. CI integration

The pipeline is described in [ci-cd.md](ci-cd.md) 3.1 and 3.2. In short:

- A **lint stage** runs first (ESLint, type checks including `tsconfig.test.json`, dependency audit, Markdown and config linters); the tests start only if it passes.
- **`test-unit`**: backend and frontend unit tests (`npm run test:unit`), with a dummy `VITE_API_URL` for the frontend.
- **`test-ui`**: frontend component tests (`npm run test:ui`).
- **`test-integration`**: `services: postgres:18` (health-checked), a step that creates the schema and loads `backend/tests/fixtures/fountains.sql` with `psql`, then `npm run test:integration` with the test env vars (dummy SMTP values, `CORS_ORIGINS`, `POSTGRES_*`).
- Each test job uploads its `lcov` report for SonarQube; a failing test blocks everything after it, deployment included.

---

## 9. Phases (one PR each)

Tick the boxes as each PR is merged.

### Phase 1: setup and pure unit tests

**Goal:** have Vitest running in both packages and in CI, starting with code that needs no database, network or DOM.

**Content:** app/server split (3.1), Vitest in `backend/` and `frontend/`, tests for the DTOs, `fountainService`, `errorHandler`, `string.ts`, `filters.svelte.ts`, `toasts.svelte.ts` and the contact schema parity.

Done when:

- [ ] `backend/src/app.ts` exports the app without listening; `server.ts` starts it; `dev`, `start` and the backend Dockerfile use `server.ts`, and the production stack still starts.
- [ ] `npm test` passes in `backend/` and `frontend/` without Docker or a `.env`.
- [ ] The CI backend and frontend jobs run `npm test`, so a failing test blocks `deploy`.
- [ ] The cases of sections 4.1 to 4.4, 4.6, 6.1 to 6.3 and 6.6 are covered.

### Phase 2: backend integration

**Goal:** test the full path HTTP → Express → SQL → PostgreSQL on a dedicated test database, so SQL or join regressions are caught.

**Content:** `glou_test` database, `backend/tests/fixtures/fountains.sql`, integration setup, the cases of section 5, the CI Postgres service, plus the controller (4.5) and `env.ts` (4.7) unit tests.

Done when:

- [ ] `npm run test:integration` passes locally against `glou_test` (dev compose running) and never touches the dev data.
- [ ] Every endpoint of section 5.2 has at least one success and one error case.
- [ ] No test sends a real email (contact repository always mocked).
- [ ] The CI backend job starts Postgres 18, loads the schema and fixtures, and runs the integration tests.

### Phase 3: frontend async, DOM and components

**Goal:** cover the frontend code that depends on `fetch`, the DOM or timers, then the main UI behaviors through component tests.

**Content:** `districts.svelte.ts` (6.4), `splash.ts` (6.5), then the component tests of section 7.

Done when:

- [ ] The cases of sections 6.4, 6.5 and 7 are covered (`FountainMap` excluded).
- [ ] The tests use no real network (`fetch` stubbed) and no real waiting (fake timers).
- [ ] `npm test` in `frontend/` stays under a few seconds and is stable across repeated runs.

### Phase 4: docs and thresholds

**Goal:** make the test suite part of the documented workflow and keep coverage from dropping.

Done when:

- [ ] `CLAUDE.md` lists the test commands and CI steps, and no longer says there is no automated test suite.
- [ ] `docs/SPECIFICATIONS.md` (CI section, Definition of Done) mentions the tests instead of "Vitest (planned)".
- [ ] Coverage thresholds are set from the measured baseline and enforced in CI.

---

## 10. Conventions

- `describe` names the unit (`fountainFiltersSchema`, `GET /fountains`); test titles are in English and describe behavior (`rejects unknown query params`).
- Use `it.each` tables for validation and string helpers.
- Assert French user-facing messages exactly: the frontend displays them as they are.
- No snapshots of API responses: assert status, shape and the relevant fields.
- Each test restores what it changes (`vi.restoreAllMocks()`, `vi.unstubAllEnvs()`, `vi.unstubAllGlobals()`, `vi.useRealTimers()`), ideally in the shared setup files.
- When an endpoint's responses change, update the tests, the Postman collection and `docs/SPECIFICATIONS.md` together.

## Last update

December 11, 2026
