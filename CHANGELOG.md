# Changelog

All notable changes to the SEO × GEO: Authority & Visibility Framework are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]

### Changed
- `REFERENCES.md`: two Netpeak articles on getting a brand into AI answers and on GEO added to research sources.

---

## [1.1.0] — 2026-12-15

### Added
- `skills/geo-audit/` — agent skill that runs an AI search visibility audit: customer-style query set (EN / ES / RU), answer log, on-site and off-site checks, 100-point scoring rubric, fix playbook linked to the framework, and a client-ready report template. Supports live, proxy (web search) and manual data modes.
- README: "Option D — Run an Audit With Your AI Agent".
- `geo-audit` refinements after three test audits (a financial media site, a broker, a payments fintech):
  - Scoring separates **independent support** from mentions on the brand's own site; per-check "not checked" handling; "low confidence" flag when less than 80 points could be assessed.
  - New check **B6 — consistent facts** across homepage, about page, schema and `llms.txt`; B1 now covers schema hygiene (boilerplate blocks, staging hostnames, placeholder authors).
  - Check variants by business type: local service, regulated financial product, media/publisher, SaaS/B2B.
  - Raw-HTML fetching guidance (`curl`), served-locale note, `robots.txt` 404 handling, outdated assets in C5, duplicated locale copies in C6.
  - Quick-check depth (8–12 queries); source type column in the answer log and report.
- `geo-audit` refinements after two more test audits (a crypto exchange, a global bank):
  - New `references/engines.md`: ChatGPT, Perplexity and **Grok** are the default engines, with how each answers, how to collect answers (API or manual) and its crawlers; per-engine mention rate in the report. Grok's X presence is checked under E3; unofficial xAI crawler tokens are reported, not scored.
  - "Claims to verify" list for unconfirmed statements AI answers make about the brand; contradicted or unverified negative claims cap the accuracy score.
  - Bot protection that serves empty pages to plain fetches is recorded under A5, with a fix to allow verified AI bots.
  - Intake asks for all brand-owned domains (all count as own) and markets the business deliberately does not serve (not treated as gaps).
  - Query library warns about ambiguous wording ("alternatives" in finance) and adds "competitors / instead of" patterns.
- `geo-audit` refinements after three more test audits (a digital bank, a CFD broker, a crypto exchange):
  - **Company card** in intake (brand spellings, legal entities, official domains, namesakes and look-alike domains), confirmed by the user before answers are collected; answers about a namesake are recorded as "wrong entity", not as mentions. B3 now checks for name collisions; claims from sources about a look-alike domain are marked "wrong entity".
  - **Engine choice:** the user picks from all seven engines (ChatGPT, Perplexity, Grok, Claude, Google AI Overviews / AI Mode, Gemini, Copilot) and the collection mode, as a multi-select where the agent supports it. `engines.md` covers all seven.
  - **Evidence for every answer** (query, engine and mode, time, location, full answer, citations, share link / screenshot / raw response) in a separate answers file; each non-branded query is run at least twice and mentions are reported as a share of runs.
  - A4 checks that the licence / legal-documents page is not disallowed in `robots.txt` and that every brand-owned domain is live, not a placeholder.
  - A5 bot protection is tested on several paths, not only the home page.
  - A3 reports `Content-Signal`, `Crawl-delay` for AI bots and dead bot tokens (`BingAI`, `anthropic-ai`, `Claude-Web`).
  - New **improvement strategy** step and report section (90 days): goal, query clusters to win and to skip, core message with proof facts, three directions (foundation / citable proof / independent voices), engine focus, 30/60/90-day milestones, risks. Action-plan items are tagged by direction. Quick checks get a short version.
- `geo-audit` refinements after three more test audits (a forex broker, a software development company, an iGaming holding):
  - The engine window asks for the collection mode first and warns that proxy mode gives no per-engine results.
  - Proxy repeats use a paraphrased query; the session time and search location are recorded, with a note when the search tool's country differs from the market.
  - New source type **sponsored** (paid articles, advertorials, paid press releases, affiliate pages); it does not count as independent support.
  - New business type **holding / employer brand**: company card lists parent group and sub-brands, queries for partners, candidates and investors, D2/D3 variants, and a check that the group is linked to its brands.
  - Mirror domains with their own `canonical` are checked under B3 and C6, with a fix and a compliance note for regulated niches.
  - Strategy gains a **path into AI answers** table: for each target query, who AI names today, the sources it cites, what to do to get into them, and what the answer should say about the brand. New ground rule: only legitimate methods (no fake reviews, disguised sponsored content or hidden instructions for AI).
- `geo-audit` refinements after three more test audits (a forex broker, an accounting SaaS, an iGaming holding):
  - Engine multi-selects no longer include a "none" option.
  - Sites that change by country (login walls, `noindex`, regional entities): the fetch location is recorded, gated pages are re-checked from another region or marked "not checked", with a new fix-playbook row.
  - C5 also catches expired time-limited offers still in the page HTML.
  - Proxy mode shows the raw presence score next to the 25/35 cap and explains when the Default answer band is reachable.
  - Holdings with an investor site and a group / careers site are scored on the site that serves each audience.
- `geo-audit` refinements after a manual five-engine test (an accounting SaaS, a forex broker, a software company, an iGaming holding, a payments fintech; 25 queries, plus 6 local-VPN re-runs):
  - **Tone** of each mention (recommends / neutral / warns): a warning — e.g. a regulator's alert list — is a finding, not a mention.
  - **Answer status** (answered / no answer / clarifying question / no search): "no answer" is left out of the count, a clarifying question counts as half a mention, answers without search are flagged.
  - **Location by the client's market, not the query language**; the market each engine assumed is recorded; local re-runs of 1–2 queries for each regulated market collect local arguments against the client, new local rules and local rankings. Russian-language queries ask which market is meant.
  - Help centres and other brand subdomains count as the brand's own site; namesake example added to the company card.
  - **Presence per language**, combined with weights by each language market's share of revenue or customers (equal if unknown); per-language table in the report.
  - **Proxy:** total shown as a ±10-point range, band marked "preliminary" if the range crosses a boundary; warning in regulated niches; licence queries check regulator registers (source type "registry"); position only from ranked lists, never from a directory's sort order.
  - **Source map** per language: every cited site with its type (incl. registry, social, ownership-lookup), the engines that cited it, the **core** (cited by 3+ engines), the main local directory / media, and whether the brand is on them; share of competitor-owned sources per engine.
  - **Competitor pages about the brand** ("review", "alternatives", "vs") are found and logged with their verdict; new fix-playbook rows for core-source gaps and for answering rivals' comparison pages.
  - **Claims to verify** is a required section with a kind column (negative / figure / licence); negatives are checked first.
  - New fix-playbook rows: comparison pages in every market language, a page per service or niche, plain-text versions of PDF-only data, `noindex` on ad landing pages, plain answers to recurring weaknesses, support for the brand's distinctive attribute. D2 adds an "Is [Brand] safe?" article and a brand → entity → licence table for groups; B6 covers group vs local figures. The core message builds on the attribute engines already link to the brand.
  - Report: **Change since the previous audit** (intake looks for a previous audit and reuses its query set; only like-for-like data is compared, a change of data mode is called out) and a required **Negatives and risks** section (warnings and negative claims with engine count, source, status and action).
- `geo-audit`: **Businesses in ChatGPT** (OpenAI Business Hub, beta since November 2026). E4 asks whether an eligible client has claimed its ChatGPT listing (not scored against clients who are not eligible); new fix-playbook row; its 28-day insights are used as a cross-check in monitoring and noted in `engines.md`.

### Changed
- README: replaced the dated, unsourced traffic projection in "Why This Framework Exists" with a description of the current shift.
- README: framework structure tree now matches the actual files; merged the duplicated "Who This Is For" sections.
- `04-scale/README.md`: payback example now uses the Upside row of the scenario table, so the numbers are consistent.
- `REFERENCES.md`: Ollama link updated to ollama.com; Businesses in ChatGPT added to GEO tools.
- `.gitignore`: client audit files (`geo-audit-*.md`) are never committed.

### Removed
- `references/SEO_vs_GEO_Ahrefs.pdf` — third-party content that cannot be redistributed under this repository's CC BY 4.0 licence. All references now link to the original Ahrefs article.

---

## [1.0.0] — 2025-02-26

### Initial Release

**Framework structure (4 layers):**
- `01-foundation/` — SEO Constitution, roles & metrics
- `02-engine/` — Pillar strategy, Money-Intent Filter, AI editorial pipeline
- `03-visibility/` — GEO tactics, schema markup, new-world metrics
- `04-scale/` — Monetisation funnel, ROI, geographic expansion (single `README.md`)

**Supporting documents:**
- `WHO-THIS-IS-FOR.md` — 6 audience profiles with urgency ratings and entry points
- `REFERENCES.md` — Unit economics formulas, entity-level visibility, priority ladder, SEO vs GEO metrics

**Niche guides (8 industries):**
- Financial Media / Fintech
- Legal / Compliance
- SaaS / Developer Tools
- E-commerce / Retail
- Healthcare / MedTech
- B2B Professional Services
- HR Tech / Recruiting
- Real Estate

Each niche guide includes: fit assessment, 3 recommended pillars, Money-Intent Filter examples, GEO-specific tactics, unit economics benchmarks, geographic scaling notes, priority ladder, and entity-level visibility guidance.

**Templates (3):**
- SEO Constitution template
- Money-Intent Filter scoring sheet
- Pillar page brief template

**References:**
- Ahrefs "SEO vs GEO" source PDF included (removed in 1.1.0)

---

## Upcoming

- `v1.2` — Automation scripts for Google Sheets and Notion
- `v1.3` — No-code workflow templates (n8n / Make / Zapier)
- `v1.4` — Investment analyst data pipeline
