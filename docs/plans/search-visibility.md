# GLOU Toulouse – Search Visibility Plan (SEO, AEO, GEO, LLMO)

How people and machines find GLOU: classic search engines (SEO), answer engines and featured answers (AEO), generative search engines that cite sources (GEO), and large language models and AI agents (LLMO). Current state, checklists and action plan.

Related documents: [SPECIFICATIONS.md](../SPECIFICATIONS.md), [accessibility.md](accessibility.md), [gdpr.md](gdpr.md), [ci-cd.md](ci-cd.md).

---

## 1. Definitions and goals

| Term | Meaning | Where GLOU should appear |
| --- | --- | --- |
| SEO (Search Engine Optimization) | Ranking in the classic results of Google, Bing, Qwant, Ecosia | "fontaine eau potable Toulouse" and district searches |
| AEO (Answer Engine Optimization) | Being the direct answer: featured snippets, "People also ask", voice assistants | "Où boire de l'eau gratuitement à Toulouse ?" |
| GEO (Generative Engine Optimization) | Being cited as a source in AI answers: Google AI Overviews and AI Mode, Bing Copilot, Perplexity, ChatGPT search | Answers about drinking water points in Toulouse, with a link to GLOU |
| LLMO (Large Language Model Optimization) | Being known, understood and usable by LLMs and AI agents: llms.txt, machine-readable API, clear entity | Agents that query the GLOU API to find the nearest fountain |

### Goals

- Be the reference answer for "where to drink water in Toulouse", for people and for AI.
- Reach the target audiences named in the About page: delivery cyclists, athletes, walkers, and everyone during heatwaves.
- Keep the constraints of the project: no tracking cookies ([gdpr.md](gdpr.md)), performance and accessibility first.

### Target queries (to validate with Search Console data)

- Generic: "fontaine eau potable Toulouse", "fontaine à boire Toulouse", "point d'eau Toulouse", "où boire de l'eau Toulouse", "eau gratuite Toulouse".
- Local: "fontaine eau potable" + district name (Capitole, Saint-Cyprien, Rangueil…) or city of the métropole (Blagnac, Colomiers, Tournefeuille…).
- Situational: "canicule Toulouse point d'eau", "remplir sa gourde Toulouse", "fontaine vélo Toulouse".
- English (tourists): "drinking water fountain Toulouse", "free water Toulouse".

---

## 2. Current state

### Strengths

- [x] Lighthouse SEO 100, performance 97, accessibility 100, best practices 100 (November 2026 audit).
- [x] HTTPS with HSTS, mobile-first, fast (lazy-loaded map, subset fonts).
- [x] `lang="fr"`, a `<title>` and a meta description in `index.html`.
- [x] `robots.txt` allows every crawler, AI crawlers included.
- [x] `llms.txt` and the ARD manifest (`/.well-known/ard.json`, legacy alias `ai-catalog.json`) describe the site and the public API.
- [x] Public read-only JSON API with no key, readable cross-origin for the agent files.
- [x] About page with the author, the purpose and the open data source (trust signals).

### Weaknesses

| # | Issue | Affects |
| --- | --- | --- |
| S1 | Single-page app rendered in the browser: the initial HTML holds only the splash screen. Google renders JavaScript (with a delay), but most AI crawlers (GPTBot, ClaudeBot, PerplexityBot) do not, so they see no content | SEO, GEO, LLMO |
| S2 | Same title and description on every route | SEO, AEO |
| S3 | No `sitemap.xml`, and no `Sitemap:` line in `robots.txt` | SEO |
| S4 | No canonical URL | SEO |
| S5 | No Open Graph or Twitter Card tags, no share image | Social, GEO |
| S6 | No structured data (JSON-LD) | SEO, AEO, GEO |
| S7 | Unknown URLs return HTTP 200 with the "Page inexistante" view (soft 404) | SEO |
| S8 | Only three pages: no indexable content per district, city or fountain, and no question-and-answer content | SEO, AEO, GEO |
| S9 | Data freshness (date of the last import) and license of the dataset not shown | GEO (trust) |
| S10 | No Search Console or Bing Webmaster Tools, no measurement of AI visibility | All |
| S11 | No OpenAPI description of the API (planned in [ci-cd.md](ci-cd.md) 3.5) | LLMO |

---

## 3. Technical SEO

### 3.1 Crawling and indexing

- [x] `robots.txt` served at the root.
- [ ] `robots.txt` links the sitemap: `Sitemap: https://glou.sylys.dev/sitemap.xml` (S3).
- [ ] `robots.txt` keeps `/api/` crawlable on purpose (agents use it), but the API responses send `X-Robots-Tag: noindex` so raw JSON does not appear in search results.
- [ ] `sitemap.xml` generated at build time with every public route and its `lastmod` (S3).
- [ ] Canonical URL on each page (`<link rel="canonical">`, no trailing slash, `https://glou.sylys.dev`) (S4).
- [ ] Real 404 status for unknown URLs: Caddy returns 404 with the SPA page for paths that are not known routes (S7).
- [ ] Redirects: `www` and HTTP versions redirect once to the canonical HTTPS URL (HTTP already done by Caddy; check `www` if the DNS has it).

### 3.2 Rendering (S1)

- [ ] Pre-render the static routes at build time (`/about`, `/contact`, and the home content outside the map) so the HTML holds the real text; the SPA then takes over.
- [ ] Home page: a short text block in the HTML (what GLOU is, how many fountains, source, how to use it), visible to users and readable without JavaScript.
- [ ] `<noscript>` message with a link to the list of fountains (section 5) and to the API.
- [ ] Check what crawlers see: "URL inspection" in Search Console, and `curl` of each page (no JavaScript).

### 3.3 Head and metadata

- [ ] Title per route, unique, about 50 to 60 characters, main keyword first, e.g. "Fontaines d'eau potable à Toulouse : carte interactive | GLOU" (S2, also [accessibility.md](accessibility.md) A2).
- [ ] Meta description per route, about 150 characters, with a call to action (S2).
- [ ] Open Graph tags (`og:title`, `og:description`, `og:url`, `og:type`, `og:image` 1200 × 630, `og:locale=fr_FR`) and `twitter:card=summary_large_image` (S5).
- [ ] Share image: logo plus a map extract and the text "481 fontaines d'eau potable à Toulouse".
- [ ] Web app manifest and `apple-touch-icon` (installable, better display when shared or bookmarked).
- [x] `viewport` and `charset` set.

### 3.4 Performance and Core Web Vitals

- [x] Lighthouse performance 97: map lazy-loaded, fonts subset and preloaded, hashed assets cached for a year.
- [ ] Field data (Chrome UX Report in Search Console) checked once there is enough traffic: LCP under 2.5 s, INP under 200 ms, CLS under 0.1.
- [ ] Re-run Lighthouse after each change that adds content or scripts (pre-rendering, new pages).

---

## 4. On-page content

- [x] One `h1` per page.
- [ ] Home `h1` and intro text contain the main query in natural language ("Trouvez une fontaine d'eau potable à Toulouse").
- [ ] Source and freshness shown on the map page: "Données : Toulouse Métropole, fontaines à boire, mises à jour le …" with a link to the dataset (S9).
- [ ] Dataset license checked on the open data portal and the required attribution displayed (S9).
- [ ] About page: keep the author's expertise and the purpose (E-E-A-T signals), add the date of the project and a link to the GitHub repository with an explicit name.
- [ ] Internal links between home, district pages, fountain list, FAQ and About (section 5).
- [ ] Images: explicit file names, `alt` text, `width`/`height` set ([accessibility.md](accessibility.md) theme 1).

---

## 5. Local content strategy (S8)

Turn the 481 fountains into indexable, useful pages, generated from the same data as the map.

- [ ] **District pages** (`/quartier/<number>-<slug>`): a short intro, the number of fountains, the list with addresses and status, a small static map or a link to the map filtered on the district. One page per Toulouse district.
- [ ] **City pages** (`/commune/<slug>`) for the other cities of the métropole that have fountains.
- [ ] **Accessible list of fountains** (also the fix for [accessibility.md](accessibility.md) A1), sorted by district, each with address, type, status and a link to open it on the map.
- [ ] Fountain pages (`/fontaine/<id>-<slug>`) only if they bring unique content (address, district, status, nearby landmarks); otherwise 481 thin pages would hurt more than help. Decide after the district pages are measured.
- [ ] Map deep links: filters reflected in the URL (`/?quartier=3`), so a district or a fountain can be shared and linked to.
- [ ] Every generated page is in the sitemap and pre-rendered (section 3.2).

---

## 6. Structured data (S6)

JSON-LD in the `<head>`, validated with the [Rich Results Test](https://search.google.com/test/rich-results) and the [Schema.org validator](https://validator.schema.org/).

- [ ] `WebSite` (name "GLOU Toulouse", URL, language) and `WebApplication` (category, free, works in the browser) on the home page.
- [ ] `Person` for the author (name, job, `sameAs` GitHub and professional profiles) on the About page, linked as `author`/`creator`.
- [ ] `Dataset` describing the fountains data served by the API (`distribution` as JSON, `isBasedOn` the Toulouse Métropole dataset, license, `dateModified`).
- [ ] `ItemList` of `Place` items on the district pages (name, address, `geo` coordinates, `amenityFeature` drinking water).
- [ ] `FAQPage` on the FAQ page (section 7). Google shows FAQ rich results only for some sites now, but the markup still helps answer engines understand the questions and answers.
- [ ] `BreadcrumbList` on district, city and fountain pages.
- [ ] One consistent entity everywhere: same name ("GLOU Toulouse"), same description, same logo, same URLs in the HTML, JSON-LD, `llms.txt`, ARD manifest, GitHub README and social profiles.

---

## 7. AEO (answer engines)

- [ ] **FAQ page** (`/faq`) with short answers (40 to 60 words, answer first, then details), each question as a heading. Answers sourced from Toulouse Métropole or the dataset, with the source linked. Candidate questions:
  - "Où trouver une fontaine d'eau potable à Toulouse ?"
  - "Combien y a-t-il de fontaines à boire à Toulouse ?"
  - "L'eau des fontaines publiques de Toulouse est-elle potable ?"
  - "Les fontaines fonctionnent-elles toute l'année ?"
  - "Comment trouver la fontaine la plus proche de moi ?"
  - "Que signifie « Fermée pour maintenance » ?"
- [ ] District pages start with a one-sentence answer: "Le quartier X compte N fontaines d'eau potable, dont M ouvertes."
- [ ] Lists and tables in HTML (not only on the map), which answer engines reuse directly.
- [ ] Questions phrased as people ask them, including voice queries ("fontaine d'eau près de moi").
- [ ] Track the "People also ask" questions for the target queries and add the missing ones to the FAQ.

---

## 8. GEO (generative engines)

- [ ] Content readable without JavaScript (section 3.2): the condition for being read, then cited.
- [ ] Citable facts with figures and dates: number of fountains per district, share of open fountains, date of the last data update, source.
- [ ] Source attribution and freshness on every content page (section 4), which generative engines use as trust signals.
- [ ] Clear, self-contained paragraphs: each section answers one question without needing the rest of the page.
- [ ] Indexed by Bing (Bing Webmaster Tools, IndexNow ping on deployment): ChatGPT search and Copilot rely on Bing's index.
- [ ] Indexed by Google (Search Console): AI Overviews and AI Mode rely on Google's index.
- [ ] Mentions on trusted sites (section 10): generative engines favor sources cited elsewhere.
- [ ] Prompt tests every month (section 11) to see whether GLOU is cited.

---

## 9. LLMO (language models and AI agents)

- [x] `llms.txt` at the root: summary, pages, API endpoints and fields, sources.
- [x] ARD manifest at `/.well-known/ard.json` (and the legacy `ai-catalog.json`), with representative queries in French and English.
- [x] Public JSON API without key; field names documented in `llms.txt`.
- [x] `robots.txt` allows AI crawlers (decision: GLOU wants to be known and cited; the data is public open data).
- [ ] OpenAPI description served at `/api-docs/openapi.json`, linked from `llms.txt` and the ARD manifest (S11, [ci-cd.md](ci-cd.md) 3.5).
- [ ] `llms-full.txt`: the full content of the site in Markdown (About, FAQ, district summaries), for models that read one file.
- [ ] `llms.txt` updated when pages or endpoints change (rule already in [SPECIFICATIONS.md](../SPECIFICATIONS.md) for the ARD manifest), including the new FAQ and district pages.
- [ ] A "nearest fountain" capability for agents: a documented way to get the closest fountains from coordinates (client-side computation explained in `llms.txt`, or a future `GET /fountains/nearest?lat=&lon=` endpoint).
- [ ] Explicit list of AI crawlers in `robots.txt` (GPTBot, OAI-SearchBot, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended, Applebot-Extended), all allowed, to make the decision visible and easy to change.
- [ ] GitHub README states what GLOU is, its URL and its API in the first lines (repositories are part of model training data and of agent searches).

---

## 10. Off-site and authority

- [ ] Declare GLOU as a reuse ("réutilisation") of the dataset on [data.gouv.fr](https://www.data.gouv.fr/) and on the Toulouse Métropole open data portal: a trusted backlink and visibility to the data community.
- [ ] Share the project with a clear description and link: LinkedIn, Toulouse local groups, cycling and running communities, delivery riders' associations.
- [ ] Propose the site to local media or city services during heatwaves (seasonal interest).
- [ ] Consistent profiles (GitHub, LinkedIn, portfolio) that link to GLOU with the same name and description.
- [ ] No paid links or link schemes.

---

## 11. Measurement

Without tracking cookies, consistent with [gdpr.md](gdpr.md).

- [ ] Google Search Console: indexing, queries, clicks, Core Web Vitals; property verified by DNS.
- [ ] Bing Webmaster Tools: indexing, IndexNow, Copilot citations report when available.
- [ ] Monthly AI visibility test: the target queries of section 1 asked to ChatGPT, Perplexity, Google (AI Overviews), Copilot, Claude and Le Chat; note whether GLOU is cited, the link and the answer quality, in a dated table.
- [ ] AI crawler visits: either Caddy access logs limited to the user agent and path (IP removed with a log filter, short retention, added to the GDPR record) or no logs and the measurement above only. Decide with [gdpr.md](gdpr.md) section 2.
- [ ] Lighthouse SEO score checked in the release routine.

---

## 12. Action plan

| Priority | Action | Issue |
| --- | --- | --- |
| High | Title and meta description per route | S2 |
| High | Pre-render static routes and add an intro text to the home page | S1 |
| High | `sitemap.xml`, `Sitemap:` in `robots.txt`, canonical URLs | S3, S4 |
| High | Search Console and Bing Webmaster Tools | S10 |
| High | Data source, license and update date shown on the map page | S9 |
| Medium | JSON-LD: `WebSite`, `WebApplication`, `Person`, `Dataset` | S6 |
| Medium | Open Graph and Twitter tags, share image | S5 |
| Medium | Real 404 status for unknown URLs | S7 |
| Medium | District pages and accessible fountain list | S8 |
| Medium | FAQ page with `FAQPage` markup | S8 |
| Medium | Declare the reuse on data.gouv.fr and the Toulouse Métropole portal | 10 |
| Medium | OpenAPI linked from `llms.txt` and the ARD manifest | S11 |
| Low | `llms-full.txt`, explicit AI crawler list in `robots.txt` | 9 |
| Low | Filters in the URL (shareable district views) | 5 |
| Low | Web app manifest and icons | 3.3 |
| Low | Monthly AI visibility test table | 11 |

---

## 13. Review routine

### At each pull request

Also in the pull request template (`.github/pull_request_template.md`), where they can be ticked for each PR.

- New page → title, description, canonical, `h1`, sitemap entry, internal links, `llms.txt` entry.
- New endpoint or field → `llms.txt`, ARD manifest and OpenAPI updated.
- No content added only for the map (canvas): the same information exists as text.

### Every month

- Search Console and Bing: indexing errors, top queries, pages losing clicks.
- AI visibility test (section 11).

### At each data update

- Update date shown on the site, `lastmod` of the sitemap and `dateModified` of the `Dataset` JSON-LD refreshed.

---

## Last update

December 11, 2026
