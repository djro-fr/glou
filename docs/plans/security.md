# GLOU Toulouse – Security Plan

Security measures for the application, the infrastructure and the delivery pipeline: what is in place, what is missing, and how it is checked over time.

Related documents: [SPECIFICATIONS.md](../SPECIFICATIONS.md), [tests.md](tests.md), [ci-cd.md](ci-cd.md), [gdpr.md](gdpr.md) (personal data, breach notification).

---

## 1. Context and scope

GLOU is a public, read-only map of drinking water fountains plus a contact form. There are no user accounts, no login, no cookies and no personal data stored in the database.

### Assets to protect

| Asset | Why it matters |
| --- | --- |
| Availability of the site and the API | The service itself; the VPS is shared with the Breco project |
| Contact form and SMTP account | Can be abused to send spam or flood the mailbox; SMTP credentials give access to the mailbox |
| Visitor's position (geolocation) | Personal data, used only in the browser, never sent to the server |
| Secrets (`.env`, GitHub secrets, SSH deploy key) | Give access to the database, the mailbox or the server |
| VPS and Docker host | Compromise would affect GLOU and Breco |
| Integrity of the code and the images | A compromised dependency or CI step could ship malicious code to visitors |

### Out of scope

- Authentication and authorization (no accounts in V1). To be planned with any V2 feature that adds users (e.g. status updates).
- The open data source itself (Toulouse Métropole), which is public.

---

## 2. Threat model

| Threat | Entry point | Main mitigations | Status |
| --- | --- | --- | --- |
| SQL injection | `/fountains` query params, `/fountains/:id` | Zod validation, column whitelist, parameterized queries | Covered |
| XSS | Fountain data from the CSV, API responses | Svelte escaping, no `{@html}`, strict CSP | Covered |
| Email header injection | Contact form | Subject without line breaks, validated email, text-only email | Covered |
| Spam and mailbox flooding | `POST /contact` | Honeypot field | Partial: no rate limiting |
| Denial of service | All endpoints | Small dataset, Caddy in front | Partial: no rate limiting, default body limit |
| Information leak | Errors, headers | Generic 500, `x-powered-by` and `Server` removed | Covered |
| Clickjacking | Site pages | `frame-ancestors 'none'` | Covered |
| Secret leak | Repository, images, logs | `.gitignore`, `.dockerignore`, GitHub environment secrets | Covered |
| Vulnerable dependency | npm packages, base images | `npm ci` with lockfiles | Partial: no automated audit |
| Compromised CI or deploy key | GitHub Actions, SSH | Minimal permissions, forced command, `production` environment | Partial: actions not pinned by SHA |
| Server compromise | SSH, published ports | Key-only SSH, Fail2ban, UFW, only Caddy publishes ports | Covered, to review regularly |

---

## 3. Backend (API)

### 3.1 Input validation and database access

- [x] Every input is parsed with a Zod schema (`safeParse`) before use (`src/DTO/`).
- [x] `/fountains` uses a strict schema: unknown query params are rejected (400).
- [x] Lengths are bounded (city 20, type and status 50, contact fields 100 to 5000), ids are positive integers below the PostgreSQL integer limit.
- [x] Filters are mapped to column names through the `COLUMNS` whitelist; values are always passed as parameters (`$1, $2…`), never interpolated into SQL.
- [ ] Unit tests prove that a filter value never ends up in the SQL string ([tests.md](tests.md) 4.4).
- [ ] The API connects with a dedicated read-only PostgreSQL role (`SELECT` on `fountain` and `district` only) instead of the database owner; the owner is kept for `db/init` and the seed.

### 3.2 Errors and HTTP responses

- [x] Global error handler: generic 500 in the `{ errors }` format, details logged server-side only.
- [x] `x-powered-by` disabled in Express.
- [x] CORS restricted to `CORS_ORIGINS`, validated at startup (scheme and host only, no path).
- [ ] Explicit JSON body size limit (`express.json({ limit: '10kb' })`); the largest valid payload is a contact message of 5000 characters.

### 3.3 Contact form

- [x] Honeypot field (`website`): bots get a fake success and nothing is sent.
- [x] Subject rejected if it contains `\r` or `\n` (no header injection); email validated by Zod.
- [x] Email sent as plain text (no HTML rendering of user input); the visitor's address is only used as `replyTo`.
- [x] Messages are not stored in the database.
- [ ] Rate limiting on `POST /contact` (e.g. `express-rate-limit`, about 5 requests per hour per IP), with `app.set('trust proxy', 1)` so the visitor's IP is read from Caddy's `X-Forwarded-For`.
- [ ] Rate limit returns 429 in the `{ errors }` format with a French message, and the frontend shows it as a toast.

### 3.4 Configuration

- [x] Environment validated with Zod at startup (`config/env.ts`); the server exits if the database is unreachable.
- [ ] SMTP `secure` option: `config/transporter.ts` hardcodes `secure: true`, while the spec says it is derived from the port (465 vs 587). Align the code and the spec.

---

## 4. Frontend

- [x] Svelte escapes all interpolated values; no `{@html}`, `innerHTML` or `setHTML` in the code.
- [x] The only build-time variable is `VITE_API_URL`, which is public by nature; no secret in the bundle.
- [x] Geolocation is requested only on user action, used in the browser and never sent to the API; errors are shown as toasts.
- [x] Fonts and assets are self-hosted (no third-party CDN); the basemap hosts are the only external origins.
- [x] Contact form: client-side validation mirrors the backend schema, but the backend remains the authority.
- [ ] External link in `About.svelte` (`target="_blank"`): add `rel="noopener noreferrer"` explicitly.

---

## 5. HTTP security headers and TLS (Caddy)

- [x] HTTPS with Let's Encrypt, automatic HTTP → HTTPS redirect.
- [x] `Strict-Transport-Security: max-age=31536000`.
- [x] `Content-Security-Policy`: `default-src 'self'`, scripts limited to `'self'` and the hash of the font loader, basemap hosts listed explicitly, `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`, `frame-ancestors 'none'`.
- [x] `Permissions-Policy`: geolocation for the site only; camera, microphone, payment and USB disabled.
- [x] `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Server` header removed.
- [x] API responses: `Cache-Control: no-store`.
- [x] Known trade-off documented in the Caddyfile: `style-src 'unsafe-inline'` (required by MapLibre and Svelte inline styles).
- [x] Rule documented in `CLAUDE.md`: any new external host or inline script requires a CSP update in `frontend/Caddyfile`.
- [ ] Check the grade on [Mozilla HTTP Observatory](https://developer.mozilla.org/en-US/observatory) and [SSL Labs](https://www.ssllabs.com/ssltest/) after each change to the Caddyfile.

---

## 6. Secrets and data

- [x] `.env` is ignored by Git and by Docker (`.dockerignore`); only `.env.example` is committed.
- [x] The VPS `.env` and the GitHub `production` secrets are managed by hand, never in the repository.
- [x] Deployment secrets live in the `production` environment, restricted to `main`.
- [x] Images built from the repository root never include `.env`, `.git` or `.github`.
- [ ] Secret scanning and push protection enabled in the GitHub repository settings.
- [ ] Rotation procedure written down (section 10) and tested once for the SMTP password and the deploy key.
- [ ] Dev `docker-compose.yml` publishes Postgres on all interfaces (`5433:5432`): bind it to `127.0.0.1:5433:5432` so it is not reachable from the local network.
- [x] Personal data: contact messages are forwarded by email only; the position stays in the browser. No cookies, no analytics.
- [ ] The About or contact page states what happens to the data sent through the form (GDPR information).

---

## 7. Infrastructure (VPS and Docker)

### 7.1 Server

- [x] SSH key authentication only, custom port.
- [x] Fail2ban installed.
- [x] UFW firewall, only SSH and 80/443 open.
- [x] Dedicated `deploy` user; its key is restricted to the forced command `deploy.sh` (no PTY, no forwarding).
- [ ] Automatic security updates for the OS (`unattended-upgrades`) enabled and checked.
- [ ] Root login over SSH disabled (`PermitRootLogin no`), checked on the server.
- [ ] Disk usage alert or regular check (Docker images and logs).

### 7.2 Containers

- [x] Only Caddy publishes ports; backend and Postgres stay on the internal Docker network (Docker bypasses UFW).
- [x] Backend runs as the non-root `node` user, with production dependencies only.
- [x] Healthchecks on Postgres and the backend; `up --wait` fails the deployment if a service is unhealthy.
- [x] Log rotation (3 × 10 MB per service).
- [ ] Base images pinned by digest (or updated by Dependabot), instead of floating tags (`node:24-alpine`, `caddy:2-alpine`, `postgres:18-alpine`).
- [ ] Image vulnerability scan (e.g. Trivy) in the `build` job of [ci-cd.md](ci-cd.md).
- [ ] Hardening options where compatible: `read_only` root filesystem, `cap_drop: [ALL]`, `no-new-privileges` for the backend.

---

## 8. CI/CD and supply chain

- [x] Workflow permissions limited to `contents: read`.
- [x] Deployment only on push to `main`, after CI succeeds; one deployment at a time.
- [x] SSH host key pinned (`SSH_KNOWN_HOSTS`, `StrictHostKeyChecking=yes`); the key file is removed at the end of the job.
- [x] Dependencies installed with `npm ci` from committed lockfiles.
- [ ] Dependabot for npm (`backend/`, `frontend/`, `db/`), Docker base images and GitHub Actions.
- [ ] `npm audit --omit=dev --audit-level=high` in CI.
- [ ] Third-party actions pinned by commit SHA (with the version in a comment), especially those receiving secrets (SonarQube, ZAP).
- [ ] Branch protection on `main`: pull request required, CI checks required, no force push.
- [ ] GHCR images (once in place) contain no secret and are tagged by commit SHA, so what runs in production is traceable.

---

## 9. Security testing

- [ ] Static analysis with SonarQube Cloud and its quality gate in CI ([ci-cd.md](ci-cd.md) 3.3).
- [ ] Unit and integration tests for every validation rule and the error format ([tests.md](tests.md)).
- [ ] E2E checks of the security headers ([ci-cd.md](ci-cd.md) 3.4).
- [ ] ZAP baseline and API scans after each deployment, accepted alerts documented in `tests/security/zap/rules.tsv` ([ci-cd.md](ci-cd.md) 4.4).

Manual checks before each release (a routine, not a one-time task):

- `GET /fountains?city=' OR 1=1 --` returns no extra data and no SQL error.
- Contact subject with a line break is rejected; an HTML message arrives as plain text.
- An unknown route and a server error return no stack trace.
- Backend and Postgres ports are not reachable from outside (`nmap` on the VPS public IP: only SSH, 80 and 443).

---

## 10. Monitoring and incident response

### 10.1 Monitoring

- [x] `/api/health` checked after every deployment.
- [ ] External uptime monitoring on `https://glou.sylys.dev/api/health` with an alert by email.
- [ ] Fail2ban and Caddy logs reviewed regularly (section 12).

### 10.2 If a secret leaks

1. **SSH deploy key**: remove it from `authorized_keys` on the VPS, generate a new key, update `SSH_PRIVATE_KEY` in the `production` environment.
2. **SMTP password**: change it at the mail provider, update the VPS `.env`, redeploy.
3. **Database password**: change the role password in Postgres, update the VPS `.env`, redeploy.
4. **SonarQube token**: revoke it in SonarQube Cloud, create a new `SONAR_TOKEN`.
5. In every case: check the GitHub Actions history and the server logs for use of the secret.

### 10.3 If the site is compromised or broken

1. Roll back to the last known good version (redeploy a previous commit).
2. Keep the logs (`docker compose logs`) before restarting containers.
3. Rotate the secrets that the compromised component could read (section 10.2).
4. Fix, add a test that reproduces the issue, redeploy, and note the incident in this document.

---

## 11. Vulnerability disclosure

- [ ] `SECURITY.md` at the repository root: how to report a vulnerability privately (GitHub private vulnerability reporting), expected response time.
- [ ] Private vulnerability reporting enabled in the GitHub repository settings.
- [ ] `/.well-known/security.txt` served by Caddy (contact, expiry date, link to `SECURITY.md`).

---

## 12. Review routine

### At each pull request

Also in the pull request template (`.github/pull_request_template.md`), where they can be ticked for each PR.

- No secret, credential or personal data in the diff.
- New input → Zod schema, bounded lengths, tests for the invalid cases.
- New SQL → parameterized values, whitelisted identifiers.
- New external host or inline script → CSP updated.
- New dependency → justified, maintained, no known vulnerability.

### Every month

- Merge Dependabot updates; run `npm audit` in the three packages.
- Read the last ZAP reports and the SonarQube security hotspots.
- Check Fail2ban bans, disk usage and OS updates on the VPS.

### Every year

- Rotate the SSH deploy key and the SMTP password.
- Update `security.txt` (expiry date) and re-read this plan.

---

## 13. Action plan

Prioritized list of the open items above.

| Priority | Action | Section |
| --- | --- | --- |
| High | Rate limiting on `POST /contact` (with `trust proxy`) | 3.3 |
| High | Dependabot and `npm audit` in CI | 8 |
| High | Branch protection on `main`, secret scanning | 6, 8 |
| Medium | Read-only PostgreSQL role for the API | 3.1 |
| Medium | Explicit JSON body limit | 3.2 |
| Medium | Pin GitHub Actions by SHA, image scan with Trivy | 7.2, 8 |
| Medium | Check `unattended-upgrades` and `PermitRootLogin no` on the VPS | 7.1 |
| Medium | External uptime monitoring | 10.1 |
| Medium | `SECURITY.md`, private vulnerability reporting, `security.txt` | 11 |
| Low | Bind dev Postgres to `127.0.0.1` | 6 |
| Low | Align SMTP `secure` option with the spec | 3.4 |
| Low | `rel="noopener noreferrer"` on the external link | 4 |
| Low | Container hardening (`read_only`, `cap_drop`, `no-new-privileges`) | 7.2 |
| Low | GDPR information next to the contact form | 6 |

---

## Last update

December 11, 2026
