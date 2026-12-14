# Fix Playbook

Map each failed or partial check to an action. Effort: **S** = hours, **M** = days, **L** = weeks. Impact is for AI-answer visibility specifically.

Framework chapters (full method): base URL `https://github.com/ararehighenchanter/default-answer/blob/main/`

---

## Crawler access

| Finding | Action | Effort | Impact | Framework |
|---|---|---|---|---|
| A1 fail — answer bots blocked | Remove the `Disallow` for the search/answer bots; keep training bots as the client prefers | S | Very high — a blocked site cannot be cited live | `03-visibility/geo-tactics.md` |
| A2 fail — blanket block | Fix `robots.txt` immediately; check staging rules were not deployed to production | S | Critical | — |
| A4 fail — key pages not indexable | Remove `noindex`, fix status codes, add to sitemap | S | High | `03-visibility/metrics-new-world.md` (Tier 4) |
| A5 fail — content only via JS | Server-side render or pre-render key pages | M–L | High | — |
| A5 partial — bot protection serves empty pages | In the CDN / bot-management settings, allow verified AI search bots (checked by published IP ranges or reverse DNS, not by User-Agent alone); confirm in server logs that they receive 200 with full HTML | S–M | High — `robots.txt` says "allowed" but the content may never arrive | — |
| A4 partial — licence / legal page disallowed in `robots.txt` | Remove the `Disallow` rule (including wildcard rules) for the licence, regulation and legal-documents pages; keep only private or account paths blocked | S | Very high for trust queries — "is [brand] licensed?" can only be answered from pages crawlers can read | — |
| B3 partial — mirror domain with its own `canonical` | Point the mirror's pages to the main domain with `canonical` or `hreflang`; use one `url` in schema; list all official domains on the site | S–M | Medium–high — one entity instead of two | — |
| Holding — brands not linked to the group | Name the product brands on the site, with `brand` / `subOrganization` in schema and each brand's licence where regulated; link back to the group from each brand's site | S–M | High for branded and trust queries about the group | — |
| Visibility rests on sponsored articles | Replace with independent coverage: industry media, conference talks, awards, analyst or directory listings; label any remaining paid content honestly | M–L | High — AI flags sponsored sources as unverified | — |
| A4 partial — brand-owned domain is a placeholder | Replace "Coming soon" with a real page: legal entity, regulator, licence number, link to the register, countries served, launch date; or redirect to the live section of the main site | S | High for queries about that market | — |
| A3 note — `Content-Signal: ai-input=no` | Confirm with the client it is intended; set `ai-input=yes` if they want to appear in AI answers | S | High if unintended | — |
| A3 note — high `Crawl-delay` for AI bots | Lower or remove it for AI search bots | S | Medium — faster fact updates in answers | — |
| A3 note — dead or invalid bot tokens | Remove rules for tokens no bot uses (`BingAI`, `anthropic-ai`, `Claude-Web`); write the intended rule for the current token (`Bingbot`, `ClaudeBot`, `Claude-SearchBot`, `Claude-User`) | S | Low–medium — removes false confidence | — |
| Unofficial Grok tokens in `robots.txt` | Keep rules if the client wants them, but do not rely on them; manage Grok visibility through content and X presence | S | Low | — |

## Entity clarity

| Finding | Action | Effort | Impact | Framework |
|---|---|---|---|---|
| B1 fail — no Organization schema | Add JSON-LD with the most specific type (e.g. `AccountingService`, `FinancialService`, `LegalService`, `NewsMediaOrganization`) | S | Medium–high | `03-visibility/schema-markup.md` |
| B1 partial — schema hygiene | Remove boilerplate blocks (slogan-as-`Article`, platform-boilerplate `VideoObject`), replace staging hostnames and placeholder authors, add missing `url` | S | Medium — junk data blurs what AI learns about the entity | `03-visibility/schema-markup.md` |
| B2 fail — no or stale `sameAs` | Add current official profiles and registries; remove dead networks | S | Medium | `03-visibility/schema-markup.md` |
| B3 partial/fail — inconsistent contacts | Unify name, address, phone and social handles on site, Google Business Profile, top directories | S–M | High for local queries | — |
| B3 partial/fail — name confused with a namesake or look-alike domain | Use a distinguishing full name consistently ("Pave Bank Georgia", legal entity); Organization schema with `legalName`, licence identifier and `sameAs` to registries; an "Official domains and how to spot a fake" page; ask databases that merged a clone domain into the brand's record to split it; report clone pages to the host | S–M | High for branded and trust queries | — |
| B6 fail — contradictory facts | Pick one source of truth for key numbers (headcount, countries, licences, clients, founding year), date them, and update homepage, about page, careers page, press kit, schema and `llms.txt` together; regenerate `llms.txt` from live data. If group and local figures differ (e.g. "2,000+ in the group" vs "~1,700 in one country"), label each with its scope | S | High — assistants may quote any of the conflicting numbers (in a test audit both headcounts appeared in answers) | — |
| B4 fail — no quotable "what we are" | Write one plain sentence: who, what, for whom, where. Put it on homepage and about page | S | High | `03-visibility/geo-tactics.md` (Tactic 1) |
| B5 fail — weak about page | Add team, history, location, registrations | S–M | Medium | `03-visibility/geo-tactics.md` (Tactic 2) |

## Citability

| Finding | Action | Effort | Impact | Framework |
|---|---|---|---|---|
| C1 fail — answers buried | Lead each service section with the direct answer | S–M | High | `03-visibility/geo-tactics.md` |
| C2 fail — no specifics | Publish price ranges, timelines, eligibility; source factual claims | M | High — specifics get quoted | `03-visibility/geo-tactics.md` |
| C3 fail — no FAQ | Add an FAQ from real customer questions (use the audit queries) | S–M | Medium–high | `03-visibility/schema-markup.md` |
| C4 fail — wall of text | Restructure: headings, lists, comparison tables | M | Medium | `02-engine/pillar-strategy.md` |
| C5 fail — stale facts | Update and date time-sensitive pages; set a review cadence | S | Medium–high in regulated niches | `01-foundation/seo-constitution.md` |
| C5 partial — expired promo still in HTML | Remove or hide promo banners from the HTML (not only visually) as soon as the offer ends; schedule the end date in the CMS | S | Medium — AI may quote an ended offer as current | — |
| A4/A5 partial — gate or `noindex` by country | Serve public pages (about, regulation, terms, pricing) without a login wall and without `noindex` in every region; check server logs for what verified AI bots receive by region | S–M | High — a gated site gives AI nothing to cite | — |
| C5 fail — outdated assets ranking | Redirect or `noindex` old media kits, price lists and PDFs; point to the current version | S | Medium — prospects and AI see outdated offers | — |
| C6 fail — missing languages or markets | Localise the top service pages for each target market (e.g. Spain *and* Latin America), add `hreflang` | M–L | High for multilingual markets | `04-scale/README.md` (Geographic Expansion) |
| C6 partial — duplicated locale copies | Set `canonical` and `hreflang` so translated or regional copies of one article reinforce each other instead of competing | M | Medium | `03-visibility/schema-markup.md` |
| No page for a high-intent query | Create a pillar page for the query cluster that competitors win | L | High | `02-engine/pillar-strategy.md`, `02-engine/money-intent-filter.md` |
| No comparison pages in a market language | Publish "best [category] for [segment]", "[Brand] vs [Competitor]" and "alternatives to [Competitor]" pages **in every language of the market**, with dated, sourced facts and a fair verdict. Start with the language where the brand is mentioned but never first | M | High — comparison answers in that language otherwise rest only on rivals' and affiliates' pages | `02-engine/pillar-strategy.md` |
| One generic page for many services or niches | Give each service or niche the brand wants to win its own page (e.g. `/services/adtech/dsp`, not one "AdTech" page): what it is, for whom, proof (cases, clients, numbers) | M | High — engines cite the narrow page that matches the query | `02-engine/pillar-strategy.md` |
| Key data only in PDF or images | Publish prices, plans, licences and investor or annual-report highlights as HTML (or a plain `.md` / text version) next to the PDF, with the same date | S–M | Medium–high — plain-text versions get cited (a pricing `.md` file was cited in a test audit), PDF-only reports were not | — |
| Ad landing pages cited instead of main pages | Add `noindex` to paid-traffic landing pages (`/ppc/`, `/lp/`, campaign parameters) and keep them out of the sitemap; make sure the main product page covers the same facts | S | Medium — engines quote thin ad copy instead of the full page | — |
| Recurring weakness named in answers | For each minus that engines repeat (no deposit insurance, plan conditions, unsupported countries, account freezes), publish a plain answer on the site — an FAQ entry or a page that states the fact, why, and what the customer can do | S–M | High — without it, engines take the wording from rivals or forums | `03-visibility/geo-tactics.md` |
| Brand's distinctive attribute is under-supported | Take the attribute engines already link to the brand (e.g. instant withdrawals, Spanish-language support) and give it a dedicated page with proof, then get it mentioned in independent sources (reviews, rankings, media) | S–M | High — strengthens the one reason engines already give for choosing the brand | `03-visibility/geo-tactics.md` |

## Trust and E-E-A-T

| Finding | Action | Effort | Impact | Framework |
|---|---|---|---|---|
| D1 fail — anonymous content | Add named authors with credentials and author pages (`Person` schema) | S–M | High | `03-visibility/geo-tactics.md` (Tactic 2) |
| D2 fail — licences not shown (regulated product) | One licences page: every entity with regulator, licence number, register link and region served. Add an "Is [Brand] safe?" article that answers the safety question with verifiable facts (licences, safeguarding of funds, audits, incidents and how they were handled). For a **group**, a table "brand → legal entity → licence → country", so engines link local brands to the group | S–M | Very high in finance and gambling | `niches/financial-media-fintech.md` |
| D2 fail — impersonation reported | Publish "official domains and how to spot a clone"; link it from help and footer | S | High — gives assistants an official answer to safety questions | — |
| D2 fail — publisher not identified (media) | Name the legal entity, owner and editor-in-chief on the about page | S | High for "is X reliable" queries | — |
| D2 fail — registrations not shown (local service) | Display registration numbers, professional bodies, regulator links | S | Very high in finance, legal, health | relevant guide in `niches/` |
| D3 fail — few reviews (local service, SaaS) | Start a review-request routine (Google, G2, Capterra, Trustpilot); reply to reviews | M (ongoing) | High for recommendation queries | — |
| D3 fail — no independent assessment (media) | Pursue citations by other media, awards, and listing in media directories | M–L | Medium–high | — |
| Third-party error about the brand | Contact the publisher with the correct fact and source; correct it on your own site too | S | High — wrong facts get repeated in AI answers | — |
| Unverified or false claims in AI answers (from "Claims to verify") | Publish a dated official statement on the site (newsroom or status page) and the official X account that addresses the claim directly; request corrections from the cited sources | S–M | High — assistants need an official source to quote against the rumour | — |
| Several brand domains, entity data on the wrong one | Put the full `Organization` schema, the defining sentence and `sameAs` on the main domain; link the domains to each other (`subOrganization` / `parentOrganization`) | S–M | Medium–high | `03-visibility/schema-markup.md` |
| D4 fail — no proof | Publish 2–3 case studies with concrete outcomes | M | Medium | `03-visibility/geo-tactics.md` |
| D5 fail — risky claims | Remove guarantees; replace with verifiable facts | S | Medium; reduces compliance risk | relevant guide in `niches/` |

## Off-site presence

| Finding | Action | Effort | Impact | Framework |
|---|---|---|---|---|
| Low independent support — visibility rests on own blog | Shift effort from vendor comparison posts to independent rankings, review platforms, analyst and media coverage; check own comparisons do not crown a competitor | M–L | High — vendor-written answers are increasingly discounted | `03-visibility/geo-tactics.md` |
| E1 fail — missing from listings | Get listed on the directories and "best of" pages that appear for category queries | M | Very high — AI answers often summarise these pages | `03-visibility/geo-tactics.md` |
| E2 fail — no press | Offer expert commentary to local/industry media on recurring topics (tax deadlines, regulation changes) | M–L | High | `03-visibility/geo-tactics.md` |
| E3 fail — absent from communities | Answer real questions in relevant forums and groups, transparently as the business | M (ongoing) | Medium–high | — |
| Grok lags other engines — weak X presence | Verify the official X account; post the facts customers ask about (prices, licences, outages, changes) as plain, quotable posts; reply to recurring complaints; report impersonation accounts | M (ongoing) | High for Grok — it searches X in real time | — |
| Perplexity / ChatGPT lag — missing from cited listicles | Use the citation lists from Perplexity to find the pages that drive the answer; get listed or corrected there (see E1) | M | High | `03-visibility/geo-tactics.md` |
| E4 fail — no knowledge-base entry | Create or correct Wikidata / map / registry data; Wikipedia only if notability rules are met | S–M | Medium | `03-visibility/schema-markup.md` |
| E4 — ChatGPT business listing not claimed (client eligible) | Claim the listing in Businesses in ChatGPT (verification by business phone, email, DNS record on the domain or Shopify; OpenAI reviews the claim); fill it from the company card — legal entities, licences, sub-brands. Re-check eligibility at each audit: the beta is expanding | S | Medium — unproven effect on recommendations, but gives first-party ChatGPT data (see Monitoring) | — |
| Absent from core sources (source map) | Start with the core sites of each language (cited by 3+ engines) and the main local directory / media where the brand is absent: get listed, reviewed or quoted there before working on long-tail sources | M | Very high — these few sites shape most answers in that language | `03-visibility/geo-tactics.md` |
| Competitor pages about the brand are cited | Publish the brand's own fair comparison ("[Brand] vs [Competitor]") with dated, sourced facts, in every language where the competitor page is cited; correct factual errors on the rival page by contacting its owner | S–M | High for comparison queries — otherwise the rival's framing is the only one available | — |
| E5 — competitor-only sources | Work through the gap list from E5, highest-traffic sources first | M–L | High | — |

## Monitoring

Always end the plan with: re-run the same query set 30–45 days after fixes go live, and monthly after that. Track mention rate, position and warnings per engine and per language, and compare only like with like (same queries and data mode — see SKILL.md Step 1). Method: `03-visibility/metrics-new-world.md` (AI Citation Rate).

If the client has a claimed Businesses in ChatGPT listing, add its insights (28-day window: mentions, website clicks, discovery topics) to each re-check. They are first-party ChatGPT data, but they measure **references to the website** and recorded link clicks — closer to "cites own site" than to the audit's mention rate, and the clicks will not match ChatGPT referral sessions in web analytics. Use them as a cross-check, not a replacement for the query set.
