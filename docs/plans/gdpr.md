# GLOU Toulouse – GDPR (RGPD) Plan

Personal data processed by GLOU, legal basis, information of visitors, third parties, rights, retention and action plan, under the General Data Protection Regulation (GDPR, "RGPD" in French) and the French rules of the [CNIL](https://www.cnil.fr/).

Related documents: [SPECIFICATIONS.md](../SPECIFICATIONS.md), [security.md](security.md), [search-visibility.md](search-visibility.md) (measurement without cookies, possible access logs).

This plan is a working document, not legal advice.

---

## 1. Context and roles

- **Controller** (responsable de traitement): the publisher of the site, a private individual. The identity and contact details appear in the legal notice (section 5).
- **Visitors**: anonymous; no account, no login.
- **Processors** (sous-traitants): hosting provider of the VPS, email (SMTP) provider (section 6).
- **Principle of the project**: collect as little as possible. The map works without any personal data; the only data sent on purpose by a visitor is the contact form.

---

## 2. Record of processing activities

A record (registre des traitements) is kept even though a private individual with occasional processing may be exempt: it is short and shows what the site does.

| Processing | Data | Purpose | Legal basis | Recipients | Retention | Where |
| --- | --- | --- | --- | --- | --- | --- |
| Contact form | Name, email address, subject, message | Answer the visitor | Legitimate interest (answering a request the visitor sent) | The publisher, through the SMTP provider and the mailbox | 1 year after the last exchange (to confirm) | Mailbox of the SMTP provider |
| Geolocation | Position of the device | Center the map on the visitor and show nearby fountains | Consent (browser permission, on user action) | Nobody: processed in the browser only | Not stored | Visitor's browser |
| Basemap requests | IP address, requested map area (tiles) | Display the map | Legitimate interest (operating the site) | Basemap host (`openmaptiles.geo.data.gouv.fr`, `openmaptiles.data.gouv.fr`, Etalab) | Set by the host | Basemap host |
| Technical logs | Container error logs; IP addresses in Fail2ban and SSH logs | Operation and security | Legitimate interest (security) | The publisher | Docker logs rotated (3 × 10 MB); system logs per OS rotation (to check) | VPS |

### Notes

- Geolocation is never sent to the API. But when the map centers on the visitor, the basemap tiles of that area are downloaded from the tile host, which therefore sees the visitor's IP and an approximate area. This is stated in the privacy policy.
- Caddy has no `log` directive in `frontend/Caddyfile`, so HTTP access logs (IP addresses, URLs) are not written. Keep it that way, or define a retention period if access logs are enabled.
- The API does not log request data. The contact error log (`console.error` in `contactController.ts`) prints the Nodemailer error object, which may include email addresses: to check and reduce (section 8).

---

## 3. Data protection principles

- [x] **Minimization**: the contact form asks only for what is needed to answer (name, email, subject, message); no phone, no address.
- [x] **No storage in the database**: messages are forwarded by email, not saved by the application.
- [x] **Geolocation in the browser only**: requested on user action, never sent to the server.
- [x] **No cookies, no `localStorage`/`sessionStorage`, no analytics, no advertising** (checked in `frontend/src` and `index.html`).
- [x] **No third-party CDN**: fonts and scripts are self-hosted; the basemap host is the only external origin (enforced by the CSP).
- [x] **Security of the data**: HTTPS, security headers, validation, secrets outside the repository ([security.md](security.md)).
- [ ] **Retention** defined and applied for contact emails (section 8).
- [ ] **Accountability**: this plan and the record kept up to date (section 11).

---

## 4. Cookies and trackers

- [x] No cookie or tracker is set, so no consent banner is needed.
- [x] Fonts are not loaded from Google Fonts (which would send the IP address to Google).

Rule for the future: any audience measurement must either be exempt from consent under the CNIL conditions (e.g. Matomo configured accordingly, anonymized IP, no cross-site tracking) or come with a consent banner; it must also be added to the record (section 2) and the privacy policy.

---

## 5. Information of visitors

- [ ] **Legal notice** page (mentions légales, required by French law, LCEN): publisher, contact, publication director, host (name, address, phone).
- [ ] **Privacy policy** page (politique de confidentialité), linked from every page, written in plain French, with:
  - the controller and how to contact them;
  - each processing of section 2: data, purpose, legal basis, recipients, retention;
  - the basemap host and what it receives (IP address, map area);
  - the absence of cookies and trackers;
  - the visitors' rights and how to use them (section 7), and the right to lodge a complaint with the CNIL.
- [ ] **Notice under the contact form** (information at the time of collection, GDPR article 13), short, e.g.: "Vos données sont utilisées uniquement pour répondre à votre message et conservées 1 an. En savoir plus : politique de confidentialité."
- [ ] **Geolocation**: a short text near the locate button or in the privacy policy explains that the position stays in the browser.
- [ ] The privacy policy states its last update date.

---

## 6. Third parties and processors

| Third party | Role | Data received |
| --- | --- | --- |
| VPS hosting provider | Processor (hosts the site and the logs) | Everything that transits through the server |
| SMTP / mailbox provider | Processor (sends and stores contact emails) | Contact messages |
| Basemap host (Etalab, data.gouv.fr) | Independent controller for its own logs | IP address, map tiles requested |
| GitHub, SonarQube Cloud, GitHub Container Registry | Development tools | No visitor data |

- [ ] VPS hosting provider: data processing agreement (DPA) in the terms of service.
- [ ] VPS hosting provider: server located in the EU.
- [ ] SMTP provider: DPA in the terms of service.
- [ ] SMTP provider: data located in the EU or covered by adequate safeguards.
- [ ] Basemap host: its privacy policy referenced in GLOU's privacy policy.
- [x] Development tools: nothing to declare for visitors; no personal data in the repository, tests or fixtures.

Rule: before adding any new external service (map, font, analytics, form, captcha), check what it receives, then update the CSP, the record (section 2) and the privacy policy.

---

## 7. Rights of the data subjects

Rights: access, rectification, erasure, restriction, objection (GDPR articles 15 to 21). Portability does not really apply (no account, no structured data).

- [ ] A contact address for privacy requests is given in the privacy policy (the contact form, or a dedicated email address).
- [ ] Procedure:
  1. Check the identity of the requester when needed (e.g. answer from the email address concerned).
  2. Search the mailbox for the requester's messages.
  3. Answer within one month (extendable by two months for complex requests, with notice).
  4. For an erasure request, delete the messages and confirm.
- [ ] Each request and its answer is noted (date, type, outcome), without keeping more data than needed.

---

## 8. Retention and deletion

- [ ] Retention of contact emails set (proposal: 1 year after the last exchange) and written in the privacy policy.
- [ ] Deletion applied: a yearly reminder to clean the mailbox (section 11), or an automatic rule at the mail provider.
- [ ] Contact errors logged without personal data: log the error code and message only, not the full Nodemailer object.
- [x] Docker container logs are rotated (3 × 10 MB per service).
- [ ] OS logs on the VPS (SSH, Fail2ban): rotation period checked (e.g. `logrotate`, a few weeks).
- [x] No personal data in backups of the database: the database only holds public open data (fountains, districts).

---

## 9. Security and data breaches

- [x] Security measures described and tracked in [security.md](security.md).
- [ ] Rate limiting on the contact form (also limits abuse of the mailbox, see [security.md](security.md) 3.3).
- [ ] Breach procedure:
  1. Contain the breach (see [security.md](security.md) 10).
  2. Assess the risk for the people concerned (which data, how many people).
  3. If there is a risk: notify the CNIL within 72 hours (online notification on cnil.fr).
  4. If the risk is high: inform the people concerned.
  5. Record every breach, even when not notified (facts, effects, measures taken).

---

## 10. Privacy by design for future features

Ideas listed in [SPECIFICATIONS.md](../SPECIFICATIONS.md) (V2) that would change this plan:

- **District detection from geolocation in the backend**: the position would be sent to the server. Send it only on user action, round the coordinates, never log or store them, and update the record and the privacy policy.
- **Status updates by users**: would bring accounts or at least contributions linked to people. Requires a new record entry, information, retention rules and possibly a data protection impact assessment if it involves tracking.
- **Audience measurement**: see section 4.

Rule: each new feature that touches personal data starts with an update of this plan (section 2) before development.

---

## 11. Action plan and review routine

### Action plan

| Priority | Action | Section |
| --- | --- | --- |
| High | Legal notice page (LCEN) | 5 |
| High | Privacy policy page, linked from every page | 5 |
| High | Short notice under the contact form | 5 |
| Medium | Check the DPA and data location of the VPS host and the SMTP provider | 6 |
| Medium | Set and apply the retention of contact emails | 8 |
| Medium | Remove personal data from the contact error log | 8 |
| Medium | Rate limiting on the contact form | 9 |
| Low | Geolocation explanation near the locate button | 5 |
| Low | Check OS log rotation on the VPS | 8 |

### Review routine

- **At each pull request** (also in `.github/pull_request_template.md`): new data collected, new external host or new log → update the record (section 2) and the privacy policy.
- **Every year**: clean the mailbox according to the retention period, re-read the record and the privacy policy, check the processors' terms.

---

## Last update

December 11, 2026
