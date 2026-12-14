# Site and Off-Site Checks

Record each check as **pass / partial / fail / not checked**, with evidence (URL, snippet, or what you searched). IDs are referenced by `scoring-rubric.md` and `fix-playbook.md`.

## How to fetch pages

Several checks (schema, meta robots, `hreflang`, JavaScript rendering) need the **raw HTML**, not a text conversion.

1. **Prefer a shell fetch** if you have one, e.g.
   `curl -sL -A "Mozilla/5.0 (compatible; GEO-audit)" https://example.com/ -o page.html`
   then extract `<script type="application/ld+json">` blocks, `<meta name="robots">`, `<link rel="canonical">` and `<link rel="alternate" hreflang>`.
2. **If you only have a text-converting fetch tool**, run what you can and mark B1, B2, A5, C6 (`hreflang` part) and any schema-based finding as **not checked** — never as fail. Say in the report that raw HTML was not available.
3. **Note the served locale.** Many sites redirect by IP (e.g. `/eu/`, `/en-au/`). Record which version you saw, and fetch the target market's locale path explicitly when you know it.

---

## A. AI crawler access (`/robots.txt`)

Fetch `https://[domain]/robots.txt`. Distinguish **search/answer bots** (blocking them removes the site from that assistant's live answers) from **training bots** (blocking them is a legitimate business choice, not a fault).

| ID | Check | Pass when |
|---|---|---|
| A1 | Search/answer bots allowed | Not disallowed for the key paths: `OAI-SearchBot` and `ChatGPT-User` (ChatGPT), `PerplexityBot` and `Perplexity-User`, `Claude-SearchBot` and `Claude-User`, `Bingbot` (Copilot; also feeds other engines), `Googlebot` (AI Overviews use normal Google crawling). Grok: xAI publishes no official crawler names — report rules for unofficial tokens (`xAI-SearchBot`, `GrokBot`, `xAI-Grok`, `Grok-DeepSearch`) but do not score them (see `engines.md`) |
| A2 | No blanket block | No `User-agent: *` + `Disallow: /` on production |
| A3 | Training-bot policy is deliberate | `GPTBot`, `Google-Extended`, `CCBot`, `ClaudeBot`, `Applebot-Extended` are allowed or blocked on purpose. Report the current state; only flag if it contradicts the client's stated goals. Also report (not scored): **`Content-Signal`** lines (e.g. `search=yes, ai-train=no, ai-input=yes` — `ai-input=no` asks AI not to use the content in answers, which works against GEO); **`Crawl-delay`** for AI bots (high values slow down how fast new facts reach answers; Google ignores it); **dead or invalid tokens** that no current bot uses (e.g. `BingAI`, `anthropic-ai`, `Claude-Web`) — rules for them do nothing, so the client may think a bot is blocked or allowed when it is not |
| A4 | Key pages discoverable and indexable | Service, about and pricing pages — and for regulated businesses the **licence / regulation / legal-documents page** — return 200, are not `noindex`, are **not disallowed in `robots.txt`** (check wildcard rules such as `Disallow: *legal*`), and a sitemap is declared in `robots.txt` or otherwise findable. A page that is `index, follow` but disallowed is a contradiction worth reporting: crawlers cannot read the facts that trust queries ask about |
| A5 | Content readable without JavaScript | Main text of key pages is present in the raw HTML. Many AI crawlers do not render JS |

A `robots.txt` that returns **404** means crawlers are not restricted (A1 and A2 pass), but no sitemap is declared — score A4 partial at most.

**Brands with several domains:** run A1–A4 on every brand-owned domain from intake; the dimension takes the result of the domain that serves the audited market, and differences between domains go in the findings. Also open the **home page of every brand-owned domain**: a domain that is announced or licensed (e.g. a regional domain for a newly licensed entity) but shows a placeholder ("Coming soon", parked page, redirect loop) gives AI nothing to cite for that market — score A4 partial and report it.

**Mirror domains:** follow redirects from every brand domain and compare. A full copy of the site on another domain (often for one country or language) with its **own `canonical`** and its own `url` in schema looks to AI like a second official site and splits signals — record it under B3 (partial) and C6. The fix is a `canonical` or `hreflang` pointing to the main domain, or a list of official domains on the site. In regulated niches, also note in the report if the mirror serves a market where the business is not licensed or regulators have issued warnings — as a fact to check with the client's lawyers, not a legal conclusion.

**Bot protection (A5):** if key pages return an empty body, HTTP 202/403/429 or a challenge page ("checking your browser", CAPTCHA) to a plain fetch with a browser User-Agent, while `robots.txt` allows AI bots, score A5 **partial** and say: "content may not reach AI crawlers; verify in the bot-management settings and server logs that verified AI search bots receive full HTML". You cannot test what a real AI bot receives — do not score it as fail without log evidence. If no text at all could be fetched, the content-based checks on those pages are "not checked". **Test several paths**, not just the home page — protection is often set per path (e.g. home, fees, licences and FAQ challenged while the about page loads). List which paths were blocked and which were readable.

**Location-dependent pages (A4, A5):** a site may show a different page by the visitor's country — a "sign in or register" wall, another legal entity, or `noindex, nofollow` on every page. Note the fetch location with each finding. If key pages are gated from your location, re-check from another region (VPN or a fetch tool with country choice) if available; if not, score A4/A5 **partial**, mark the content checks on those pages (C, parts of B and D) "not checked", and write: "from [country] every page returns [gate]; if AI bots from some regions receive the same, the site is empty for them — check server logs by bot and region". Do not score fail without log evidence.

**Holding with several corporate sites:** a group often runs an investor-relations site and a separate group / careers site. Run the checks on both, then score each dimension on the site that serves the audience of the queries (IR site for investor queries; group site for candidates, partners and affiliates). Report differences between them — e.g. one open, one behind bot protection.

Bot names change; if the user's tools allow, confirm current names in each vendor's crawler documentation and note the date checked.

## B. Entity clarity

| ID | Check | Pass when |
|---|---|---|
| B1 | Organization schema present and clean | JSON-LD on the homepage with the most specific type (`Organization`, `LocalBusiness`, `FinancialService`, `NewsMediaOrganization`, …), with `name`, `url` and `logo`. **Partial** if it exists but has hygiene problems: boilerplate or irrelevant blocks (e.g. an `Article` whose headline is the site slogan, a `VideoObject` with platform boilerplate), staging or development hostnames, placeholder authors ("admin", "clientcare"), or other domains in `sameAs` |
| B2 | `sameAs` links | Schema links to current official profiles: LinkedIn, Google Business Profile, Crunchbase, relevant registries, Wikidata/Wikipedia if they exist. Dead networks (e.g. Google+) count against it |
| B3 | Consistent and distinct name | Name, address, phone and social handles identical across site, Google Business Profile and top directories (e.g. one Telegram channel, not two). **Also:** the name is not confused with another company — search the brand name alone and with "reviews" / "scam"; if a namesake or a look-alike domain takes the results or is merged into the brand's records (e.g. in broker or review databases), mark partial or fail (company card, SKILL.md Step 1) |
| B4 | One-sentence "what we are" | The homepage or about page states plainly who the business is, what it does, for whom, and where — a sentence an AI could quote |
| B5 | About page | Exists, names founders/leadership, history, location, legal entity, registrations |
| B6 | Consistent facts | Key numbers and facts (founding year, customers, employees, offices, licences count) match across homepage, about page, press kit, schema and `llms.txt`, and are dated where they change. Different numbers on different pages = fail |

## C. Citability of content

Check 2–3 key service, product or pillar pages.

| ID | Check | Pass when |
|---|---|---|
| C1 | Direct answers | Page answers the customer's question or defines the product in the first 1–2 sentences, not with a slogan |
| C2 | Specific facts | Prices or price ranges, timeframes, eligibility, numbers — with sources where they are claims |
| C3 | Q&A or explainer content | FAQ section answering real customer questions (FAQPage schema optional). For media: topic hubs or explainers on the core subjects |
| C4 | Structure | Descriptive headings, lists, comparison tables |
| C5 | Freshness | Visible "last updated" date within 6 months on pages with time-sensitive facts (rates, regulations, prices), **and** no outdated versions (old media kits, price lists, PDFs, last year's offers) appearing for the audit queries, **and** no expired time-limited offers still in the page HTML (e.g. a "sale ends 30 November" banner after that date) — partial if found |
| C6 | Language coverage | Key pages exist in each audit language and target market (e.g. Spain *and* Latin America for Spanish), properly localised, with `hreflang`; translated copies of one article have correct `canonical` |

## D. Trust and E-E-A-T

| ID | Check | Pass when |
|---|---|---|
| D1 | Named experts | Content has named authors with credentials and author pages, with consistent bios across the site |
| D2 | Licences / registrations / accountability | See the variant for the business type below |
| D3 | Independent reputation | See the variant for the business type below |
| D4 | Proof | Case studies, outcomes, client logos or testimonials (with consent); self-reported numbers count as partial unless externally confirmed |
| D5 | Claim hygiene | No unsupported superlatives or guarantees ("world's premier", "guaranteed returns"); required risk warnings present; the site follows its own published policies (e.g. an editorial policy that promises primary sources) |

### Variants by business type

| Business type | D2 passes when | D3 passes when |
|---|---|---|
| **Local service** (accountants, clinics, lawyers) | Registration numbers and professional body membership shown | Reviews on Google and niche platforms comparable to the competitors AI recommends |
| **Regulated financial product** (brokers, payments, fintech) | Every legal entity is listed with its regulator, **licence number** and a link to the regulator's public register, plus which entity serves which region; an "official domains / how to spot a clone" page if impersonation is reported | Independent reviews (Trustpilot, app stores, specialist review sites) and no unresolved negative pattern in third-party safety reviews |
| **Media / publisher** | Publisher legal entity, ownership, named editor-in-chief, editorial and corrections policy | Cited or quoted by other media, industry awards, independent assessments; customer reviews are not expected |
| **SaaS / B2B software** | Security and compliance certifications with dates (SOC 2, ISO 27001), legal entity | Reviews on G2, Capterra or similar, with recent volume |
| **Holding / employer brand** | Legal entity and country, named leadership, the product brands it runs and — in regulated sectors (gambling, finance) — each brand's licence; parent group named | Employer reviews (Glassdoor, local job boards), coverage in independent industry media; sponsored articles do not count |

For a holding, B4 and B5 also need the **link between the group and its brands** stated on the site and in schema (`brand` or `subOrganization`) — "5 leading brands" without names gives AI nothing to connect.

## E. Off-site presence

Search for the brand name, and for the top 3 recommendation queries note which third-party pages appear.

| ID | Check | Pass when |
|---|---|---|
| E1 | Directories, rankings and listings | Listed on the independent directories, rankings and "best of" pages that appear for the category queries (not only on competitors' comparison pages) |
| E2 | Press and expert mentions | Mentioned or quoted in industry or local media in the last 12 months |
| E3 | Community discussions | Mentioned positively in forums, Reddit, local groups, Q&A sites where the category is discussed. **If Grok is in scope**, include X: a verified official account that states the facts customers ask about, and no unanswered viral complaints or impersonation accounts among the posts Grok cites |
| E4 | Knowledge bases and AI-engine business profiles | Wikidata/Wikipedia entry if notability allows; Crunchbase or similar; consistent data on maps and registries. **Also:** if ChatGPT is in scope, ask whether the client has claimed its listing in **Businesses in ChatGPT** (Business Hub, beta since November 2026) and whether its data matches the company card. Eligibility is limited (local businesses: US only at launch; online businesses: by country, industry and OpenAI's checks, no published country list) — if the client is not eligible, do not count it against E4, just note it. A claimed listing does not guarantee recommendations |
| E5 | Competitor gap | List the off-site sources that mention the top competitors but not the client; pass only if there are no important gaps |

## F. Optional signals

| ID | Check | Note |
|---|---|---|
| F1 | `/llms.txt` | Emerging proposal; impact on AI answers is unproven. Never score its absence as a failure. **If it exists**, check that its facts and dates match the live site — a stale `llms.txt` is evidence for B6 |
| F2 | Page speed / Core Web Vitals | Affects classic SEO more than AI answers; note only severe problems |
