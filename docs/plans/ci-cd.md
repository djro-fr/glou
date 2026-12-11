# GLOU Toulouse – CI/CD Pipeline Plan

Target pipeline for `.github/workflows/ci-cd.yml`: tests in parallel, SonarQube analysis, E2E tests, API documentation, image build, deployment, then post-deployment security and load tests. The test cases themselves are described in [tests.md](tests.md).

Related documents: [security.md](security.md) (supply chain, image scan), [accessibility.md](accessibility.md) (automated checks), [search-visibility.md](search-visibility.md) (crawl files, IndexNow).

---

## 1. Decisions

- **SonarQube**: SonarQube Cloud (free for public repositories, `djro-fr/glou` is public), no server to run.
- **Build**: Docker images are built in CI, tagged with the commit SHA and pushed to GitHub Container Registry (GHCR). The VPS only pulls; it no longer builds.
- **Post-deployment tests on production are safe by design**: ZAP passive baseline scan plus an API scan that never calls `POST /contact`; JMeter light load (about 20 users for 1 minute) on `GET` endpoints only.
- **"Seed JMeter user"**: GLOU has no user accounts, so this step generates the load-test input data (fountain ids, cities, districts, filter combinations) from the API. It writes nothing to production.

---

## 2. Pipeline overview

Stages run from top to bottom; a stage starts only when the previous one has passed. Jobs on the same line run in parallel.

```text
PULL REQUESTS AND PUSHES TO MAIN

   1  Lint          db  |  backend  |  frontend  |  files  |  conventions
         │
         ▼
   2  Tests         test-unit  |  test-ui  |  test-integration
         │
         ▼
   3  SonarQube     analysis + quality gate
         │
         ▼
   4  E2E           seed test data  →  E2E tests  →  cleanup test data
         │
         ▼
   5  API docs      bake OpenAPI + Swagger UI
         │
         ├────────► pull request: the pipeline ends here
         │
         ▼
PUSHES TO MAIN ONLY

   6  Build         build images  →  Trivy scan  →  push to GHCR
         │
         ▼
   7  Deploy        the VPS pulls the images of the commit SHA
         │
         ▼
   8  Verify        health, home page, image SHA, headers, crawl files, IndexNow
         │
         ▼
   9  Post-deploy   ZAP  |  JMeter (seed load data  →  load test)
         │
         ▼
  10  Cleanup       VPS images and build cache, old GHCR versions
```

| Stage | Jobs | Runs on | If it fails |
| --- | --- | --- | --- |
| 1 | `lint` (matrix `db`, `backend`, `frontend`, `files`, `conventions`) | PR and push | stops the pipeline |
| 2 | `test-unit`, `test-ui`, `test-integration` | PR and push | stops the pipeline |
| 3 | `sonarqube` | PR and push | stops the pipeline (quality gate) |
| 4 | `e2e`: seed test data, E2E tests, cleanup test data | PR and push | stops the pipeline |
| 5 | `api-docs`: bake the Swagger/OpenAPI documentation | PR and push | stops the pipeline |
| 6 | `build`: build, scan and push the images | push to `main` | stops the pipeline, nothing deployed |
| 7 | `deploy` | push to `main` | stops the pipeline (the previous version keeps running) |
| 8 | `verify`: check the deployment | push to `main` | stops the pipeline, red workflow; rollback by hand |
| 9 | `zap` (security test) and `jmeter` (seed load-test data, load test) | push to `main` | red workflow with reports; the deployment stays in place |
| 10 | `cleanup`: Docker images and old builds on the VPS, old GHCR versions | push to `main` | runs anyway (`if: always()` after a successful deploy) |

- On pull requests, the pipeline stops after `api-docs`: nothing is pushed or deployed.
- The lint stage comes first because it is the fastest feedback (about 1 to 2 minutes): no test runner minutes are spent on code that does not even type-check.
- Third-party actions are pinned by commit SHA (version in a comment) and updated by Dependabot ([security.md](security.md) 8).
- `zap` and `jmeter` run after a successful verification. A failure turns the workflow red and keeps the reports, but the deployment stays in place: rolling back is a manual decision (section 4.6).

---

## 3. CI jobs (pull requests and `main`)

### 3.1 Lint stage

One `lint` job with a matrix of five entries, run in parallel; it replaces the current `db`, `backend` and `frontend` jobs. The tests start only if every entry passes.

| Entry | Checks |
| --- | --- |
| `db`, `backend` | ESLint (new, same base as the frontend), type check (tests included in `backend/`), `npm audit --omit=dev --audit-level=high` |
| `frontend` | ESLint with the Svelte accessibility rules, Stylelint ([styles.md](styles.md) 6), `svelte-check` and `tsc`, `npm audit` |
| `files` | `markdownlint-cli2`, `actionlint`, `shellcheck` (`deploy/deploy.sh`), `hadolint` (Dockerfiles) |
| `conventions` | Commit messages (`commitlint`), branch name on pull requests (`scripts/lint-branch-name.sh`) |

- **Markdown**: `.markdownlint.jsonc` enables the rules also checked by SonarQube (MD009, MD036, MD038, MD059, MD060); MD041 is disabled for the PR template.
- **Commits and branches** follow the conventions of `CLAUDE.md` (types, allowed scopes, `<type>/<short-kebab-description>` branches). `commitlint.config.js` holds the scope list; the branch script allows `dependabot/…`. Merge commits and the history before this job are not checked.
- **Security**: the branch name is passed through an environment variable, never interpolated in a `run` script.
- **Speed**: `files` and `conventions` only install their own tools from a small root `package.json`, so they finish first.
- **Locally**: each package keeps `npm run lint` and `npm run check`; Git hooks (Husky or Lefthook) run `commitlint` on `commit-msg` and the branch script on `pre-push`.
- **PR titles are not checked** (merge commits make it redundant); to reconsider if the repository switches to squash merging.

### 3.2 Parallel tests

These jobs implement the phases of [tests.md](tests.md). They no longer lint or type-check: the lint stage did it.

| Job | Content | Output |
| --- | --- | --- |
| `test-unit` | `db`: nothing yet. `backend` and `frontend`: `build`, then Vitest unit tests with coverage | `lcov` reports (artifact) |
| `test-ui` | Frontend component tests (`@testing-library/svelte`, jsdom) with coverage | `lcov` report (artifact) |
| `test-integration` | Backend integration tests against a `postgres:18` service container loaded with `db/init/*.sql` and the fixtures | `lcov` report (artifact) |

### 3.3 SonarQube analysis

- `SonarSource/sonarqube-scan-action` with `SONAR_TOKEN` (repository secret), after the three test jobs.
- Downloads the `lcov` artifacts so SonarQube Cloud shows the coverage of all test types.
- `sonar-project.properties` at the repository root: project key, `sonar.sources` (`backend/src`, `backend/config`, `frontend/src`, `db/scripts`), `sonar.tests` (`backend/tests`, `frontend/tests`, `tests`), exclusions (`node_modules`, `dist`, generated `tokens.*`), `sonar.javascript.lcov.reportPaths`.
- Waits for the quality gate (`sonar.qualitygate.wait=true`): a failing gate stops the pipeline.
- Pull requests from forks have no access to the secret: the job is skipped for them.
- SonarQube Cloud "Automatic Analysis" must be turned off, since CI-based analysis replaces it.

### 3.4 E2E tests

Tool: [Playwright](https://playwright.dev/) (Chromium and WebKit, the latter for the Safari issues met in PR #13), tests in `tests/e2e/` ([tests.md](tests.md) 2.1).

#### Seed test data

- Starts a throwaway copy of the production stack on the runner with `docker-compose.prod.yml` plus the `tests/e2e/docker-compose.e2e.yml` override:
  - `GLOU_DOMAIN=localhost` (Caddy serves `https://localhost` with its internal certificate; Playwright ignores HTTPS errors);
  - a [Mailpit](https://mailpit.axllent.org/) container as the SMTP server, so the contact form can be tested end to end without sending real emails;
  - throwaway Postgres credentials.
- Loads the full fountain dataset with the `seed` service, the same one used in production.

#### E2E tests

- Map page: the splash screen disappears, markers and clusters are shown, a click on a fountain opens its details.
- Filters: city, district (disabled outside Toulouse), type, status, live count, reset.
- Contact: validation errors, successful sending (the email is checked through the Mailpit API), honeypot.
- Routing: About page, unknown route shows the 404 page, direct access to a deep link works (history mode).
- Geolocation: allowed (mocked position), denied (toast shown).
- HTTP: security headers present (CSP, HSTS, Permissions-Policy).
- Accessibility: `@axe-core/playwright` on each page and state of the audit sample, failing on "serious" or "critical" violations, plus a keyboard-only scenario ([accessibility.md](accessibility.md) 5).
- Search visibility: a unique title and description per route, canonical URL, HTTP 404 status for unknown URLs ([search-visibility.md](search-visibility.md) 3), once implemented.
- Reports: Playwright HTML report, plus traces and screenshots of failed tests (artifact).

#### Cleanup test data

- `docker compose ... down --volumes` in an `if: always()` step, so the database, the Mailpit inbox and the Caddy volumes are removed even when tests fail.

### 3.5 Swagger: bake the API documentation

- A backend script (`npm run build-openapi`) generates `openapi.json` (OpenAPI 3.1) from the existing Zod schemas (`src/DTO/*`) with Zod's native `z.toJSONSchema()`, plus the response shapes and the shared `{ errors }` format. The schemas stay the single source of truth.
- The step fails if the generated file differs from the committed `docs/openapi.json` (documentation out of date).
- The file is baked into the frontend image with a self-hosted Swagger UI (`swagger-ui-dist`, no CDN), served by Caddy at `/api-docs/`. The initialization script is a separate file, not inline, so the CSP needs no change.
- `llms.txt` and the ARD manifest link to `/api-docs/openapi.json`.
- The same `openapi.json` feeds the ZAP API scan (section 4.4).

---

## 4. Delivery jobs (push to `main` only)

### 4.1 Build

- `docker/build-push-action` for the three images: `glou-backend`, `glou-frontend` (Caddy + SPA + API docs) and `glou-seed`.
- Tags: `ghcr.io/djro-fr/glou-<name>:<commit SHA>` and `:latest`. Frontend built with `VITE_API_URL=/api`, as today.
- Layer cache in GitHub Actions (`cache-from/cache-to: type=gha`), shared with the `e2e` job, so the build reuses the layers already built and tested there.
- Job permissions: `packages: write`. The GHCR packages are made public, so the VPS pulls without credentials.
- Image vulnerability scan with Trivy before the push; a "critical" vulnerability with a fix available fails the job ([security.md](security.md) 7.2).

### 4.2 Deploy

- `docker-compose.prod.yml`: each service gets `image: ghcr.io/djro-fr/glou-<name>:${GLOU_TAG:-latest}` while keeping `build:` for local builds.
- The SSH step sends the commit SHA. The forced command still only runs `deploy.sh`, which reads the SHA from `SSH_ORIGINAL_COMMAND` and accepts it only if it is 40 hexadecimal characters and an ancestor of `origin/main`.
- `deploy.sh`: updates the clone (compose file, `db/init`), then `GLOU_TAG=<sha> docker compose pull` and `up -d --wait` (no more `--build` on the VPS).
- Unchanged: lock against concurrent runs, `concurrency: production`, `production` environment and its secrets.

### 4.3 Verify deployment

- `GET /api/health` returns `{ status: "ok" }` (retries, as today).
- The home page returns 200, and the deployed images match the commit SHA (`deploy.sh` prints `docker compose images`, checked by the job).
- Security headers are present on `/` (CSP, HSTS, Permissions-Policy, X-Content-Type-Options).
- `/api-docs/` and `/api-docs/openapi.json` return 200.
- Crawl and agent files return 200: `/robots.txt`, `/sitemap.xml` (once added), `/llms.txt`, `/.well-known/ard.json`.
- IndexNow ping with the changed URLs, so Bing (and the AI search tools that use it) see the update quickly ([search-visibility.md](search-visibility.md) 8).

### 4.4 Security test with ZAP (Zed Attack Proxy)

- `zaproxy/action-baseline` on `https://glou.sylys.dev`: passive scan only (headers, cookies, CSP, information leaks), spider limited to a few minutes.
- `zaproxy/action-api-scan` with a copy of `openapi.json` from which `POST /contact` is removed: the scan only targets the read-only `GET` endpoints, so no email can be sent.
- `tests/security/zap/rules.tsv` lists the alerts accepted after review (e.g. `style-src 'unsafe-inline'`, needed by MapLibre), with a comment for each.
- GitHub issue creation is disabled (`allow_issue_writing: false`); the HTML and JSON reports are uploaded as artifacts. Only `FAIL` level alerts fail the job.

### 4.5 Load test with JMeter

#### Seed JMeter data

- A script (`tests/load/scripts/seed-load-data.ts`) reads `/api/fountains` and `/api/districts` on production and writes `tests/load/data/*.csv` (existing ids, cities, district numbers, types and filter combinations), uploaded as an artifact.
- Read-only: nothing is written to the production database.

#### JMeter test

- Test plan `tests/load/glou.jmx`, run with the official JMeter distribution in non-GUI mode (`jmeter -n`).
- Scenario: about 20 virtual users for 1 minute with a ramp-up, replaying what the app does: `GET /` and static assets, `GET /api/fountains`, `GET /api/districts`, plus a few `GET /api/fountains/:id` and filtered requests from the CSV files. Never `POST /contact`.
- Assertions: 0 % errors, 95th percentile under 800 ms for the API (values to adjust after the first runs).
- JMeter HTML dashboard uploaded as an artifact.
- The load stays light on purpose: the VPS is shared with the Breco project.

### 4.6 Cleanup

- **VPS**, through the same forced command (`deploy.sh cleanup`, the only other accepted argument):
  - `docker image prune -af --filter "until=168h"`, keeping the images of the current and previous release for a quick rollback;
  - `docker builder prune -af`: removes the build cache left by the former on-VPS builds;
  - prints the disk usage (`docker system df`) in the job log.
- **GHCR**: `actions/delete-package-versions` keeps the 10 most recent versions of each image.
- **Rollback**: re-run `deploy.sh` with a previous SHA (e.g. re-run the `deploy` job of an older workflow run); the image is still in GHCR.

---

## 5. One-time setup (manual)

- **SonarQube Cloud**: import the repository, turn off Automatic Analysis, add the `SONAR_TOKEN` repository secret.
- **GHCR**: after the first push, set the three packages to public and link them to the repository.
- **VPS**: nothing new in `.env`; after the first deployment with GHCR, remove the old locally built images.
- **GitHub variables/secrets**: unchanged otherwise (`production` environment, `VITE_API_URL`).

---

## 6. Implementation order (one PR each)

The order follows the dependencies, not the pipeline order.

### Step 1: lint stage

**Goal:** fast static checks on every PR, before any test runs. It has no dependency, so it can be done first.

Done when:

- [ ] ESLint is set up in `backend/` and `db/` with the same base as the frontend, and the existing code passes it.
- [ ] `.markdownlint.jsonc` enforces MD009, MD036, MD038, MD059 and MD060, and every Markdown file passes it.
- [ ] `actionlint`, `shellcheck` and `hadolint` pass on the workflow, `deploy/deploy.sh` and the three Dockerfiles.
- [ ] `commitlint` checks the commits of every PR and push, with the scope list in `commitlint.config.js`, and the local `commit-msg` hook runs the same rules.
- [ ] The branch name is checked on every PR by `scripts/lint-branch-name.sh`, also run by the local `pre-push` hook, with the Dependabot exception.
- [ ] The `lint` matrix job replaces the current `db`, `backend` and `frontend` jobs, and `deploy` needs it.

### Step 2: tests

**Goal:** the parallel test jobs exist.

Done when:

- [ ] Phases 1 to 3 of [tests.md](tests.md) are merged, with `test-unit`, `test-ui` and `test-integration` producing `lcov` reports.

### Step 3: SonarQube

**Goal:** every PR gets a SonarQube Cloud analysis with coverage and a quality gate.

Done when:

- [ ] The `sonarqube` job runs after the three test jobs and a failing quality gate blocks the pipeline.

### Step 4: build in CI and deploy from GHCR

**Goal:** the VPS no longer builds; it pulls the images tested in CI.

Done when:

- [ ] `build`, `deploy` (by SHA), `verify` and the VPS cleanup work, and a rollback to the previous SHA has been tested once.

### Step 5: E2E

**Goal:** the main user journeys are tested in a browser before any deployment.

Done when:

- [ ] The `e2e` job seeds, tests and cleans up on every PR, with the Playwright report as an artifact.

### Step 6: API documentation

**Goal:** an always up-to-date OpenAPI file and Swagger UI.

Done when:

- [ ] `openapi.json` is generated from the Zod schemas, checked in CI and served at `/api-docs/`.

### Step 7: ZAP

**Goal:** a security scan of production after each deployment.

Done when:

- [ ] Baseline and API scans run after `verify`, with accepted alerts documented in `tests/security/zap/rules.tsv`.

### Step 8: JMeter

**Goal:** a load-test baseline after each deployment.

Done when:

- [ ] Data seeding and the JMeter test run after `verify`, with thresholds set from the first measurements.

### Step 9: docs

Done when:

- [ ] `CLAUDE.md`, `README.md` (deployment section) and `docs/SPECIFICATIONS.md` (section 8) describe the new pipeline.
- [x] The "Conventions" section of `CLAUDE.md` lists the allowed commit scopes.
- [ ] `CLAUDE.md` says the scopes are enforced by commitlint, once the `conventions` lint entry is live.

---

## Last update

December 11, 2026
