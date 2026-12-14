---
name: geo-audit
description: Audit how visible a business, brand or website is in AI-generated answers (ChatGPT, Perplexity, Grok, Google AI Overviews, Gemini, Claude, Copilot) and produce a scored GEO report with a prioritised fix plan. Use when the user asks for a GEO audit, AI search visibility check, "why doesn't ChatGPT recommend us", AI citation or share-of-voice analysis, or wants to know which competitors AI assistants recommend instead. Works in English, Spanish and Russian.
---

# GEO Audit

Produce an evidence-based audit of how a business appears in AI-generated answers, score it on a 100-point scale, and hand back a prioritised action plan. Built on the open **default-answer** SEO × GEO framework: https://github.com/ararehighenchanter/default-answer

The audit answers three questions for the client:
1. **Do AI assistants mention us** when real customers ask about our category?
2. **Who do they recommend instead, and why** them?
3. **What exactly should we fix first** to become the default answer?

## Ground rules

- **Never invent AI answers, citations or metrics.** Every presence claim in the report must come from an answer you actually retrieved or the user pasted. If you could not collect data for something, say so in the report.
- **Label the data mode** (live / proxy / manual — see Step 3) in the report. Proxy data is a signal, not proof of what an AI assistant says.
- **AI answers vary** by engine, date, location, language, login state and phrasing. Record the date, engine and language of every answer. Present results as a snapshot, not a ranking guarantee.
- **Make every result checkable by the client.** Keep the evidence for each answer (Step 3) so the client can see exactly what was asked, where, when, and what came back — and re-run it themselves.
- **Do not promise outcomes** such as "you will appear in ChatGPT".
- **Recommend only legitimate ways to be recommended:** real facts, independent coverage, genuine reviews. Never suggest fake or incentivised reviews, sponsored content passed off as independent, mass-produced comparison pages, or hidden text and instructions aimed at AI crawlers — they break platform rules, and assistants increasingly detect and discount them. Recommend measurable improvements and a re-audit date.
- **Regulated niches** (finance, legal, health): flag claims on the client's site that could create compliance risk, but do not give legal or financial advice.

## Workflow

### Step 1 — Intake

Collect, asking only for what is missing:

| Field | Example |
|---|---|
| Business name and website | "Acme Tax Advisors", acme-tax.es |
| All brand-owned domains | Main site plus product, regional, investor-relations or group domains (e.g. a bank with a group site, a private-bank site and a retail brand). All of them count as **own** in Step 3 and are checked in Step 4 |
| What they sell, to whom | Tax filing for freelancers and small companies |
| Location / market served | Valencia, Spain (or "online, Spain-wide") |
| Markets deliberately not served | Countries the business has exited or does not serve (licence, sanctions, strategy). Check the newsroom if unsure. These are **not** visibility gaps |
| Audit languages | Any of EN / ES / RU — default to the market's language plus the user's |
| Niche | Pick the closest in `references/query-library.md` |
| Business type | Local service, regulated financial product, media/publisher, SaaS/B2B, or **holding / employer brand** (a group whose customers know its product brands, not the group name) — selects the check variants in `references/site-checks.md` |
| Depth | **Full audit** (20–30 queries, default) or **quick check** (8–12 queries, e.g. for a free sample to a prospect) |
| 2–5 known competitors | Optional; you will also discover them from answers |
| Engines to cover | Chosen by the user — see **Choose the engines** below |
| Previous audit | Ask, and look for `geo-audit-[brand]-*.md` files in the working directory. If there is one, reuse its company card, query set and engines (new queries may be added, but report them separately) and fill **Change since the previous audit** in the report |

Write the report in the language the user writes to you in, unless they ask otherwise.

**Comparing with a previous audit.** Compare only like with like: the same queries, engines, languages and data mode. If the mode changed (e.g. proxy → live) or queries changed, say so and compare only the matching part — in test audits proxy and live totals differed by up to 10 points, which must not be reported as growth or decline. Show score and band, mention rate and position per engine and language, queries where the brand appeared or disappeared, claims that are gone or new, and which previous recommendations were done.

#### Identify the company

A wrong or ambiguous name is the most common reason an audit is wrong: answers about a namesake get counted as the brand, or real mentions are missed. Before building queries, fill a **company card** (in the report header and the answer log):

| Field | Example |
|---|---|
| Brand name as customers write it | "Pave Bank" |
| Other spellings | Short forms, old names, transliterations (Cyrillic / Latin), common misspellings |
| Legal entities | Name, country, registration or licence number for each (e.g. "Pave Bank Georgia JSC, NBG licence 305") |
| Official domains and social accounts | Every brand-owned domain and subdomain, including mirrors, regional copies (e.g. a copy of the site on another domain for one country) and help centres (`help.*`, `support.*`, a brand's Zendesk / Intercom / docs site), verified X / LinkedIn / Telegram accounts. All of them count as the brand's own site |
| Parent group and sub-brands | The group the company belongs to (e.g. "part of Sigma Group, Sweden") and the product or consumer brands it runs. For a holding, ask the client for the brand names if the site does not list them |
| Namesakes and look-alikes | Other companies with the same or a similar name, look-alike or clone domains (e.g. for "Sigma Software": Sigma Technology, SigmaSoft, Sigma Group's other units) |

To fill the last row, search the brand name alone and with "reviews", "scam" and the category, and note any other company or domain that comes up. Show the card to the user and get it **confirmed before collecting answers** — it is what every answer is matched against. If a namesake exists, add the distinguishing word customers would use to branded queries (e.g. "Pave Bank Georgia") and record the collision under B3.

#### Choose the engines

Let the user pick the engines — do not apply a fixed set silently. **First ask how answers can be collected**, because it decides what the engine choice gives: **live** (the user has API keys or a data tool), **manual** (the user will paste answers), or **proxy** (estimate from web search). In proxy mode there are no per-engine answers — say so in the question ("proxy gives one estimate for all engines; pick engines to plan a later live or manual check"), or suggest manual mode for at least one engine. Then show the full engine list as a choice: with a multiple-choice tool (e.g. `AskUserQuestion` in Claude Code) as a multi-select, otherwise as a numbered list.

| Engine | Provider / live API |
|---|---|
| ChatGPT *(recommended)* | OpenAI |
| Perplexity *(recommended)* | Perplexity Sonar |
| Grok *(recommended)* | xAI |
| Claude | Anthropic |
| Google AI Overviews / AI Mode | Google |
| Gemini | Google |
| Copilot | Microsoft |

If the tool allows only a few options per question (`AskUserQuestion`: 4), split it into two multi-select questions: **chat assistants** (ChatGPT, Perplexity, Grok, Claude) and **search assistants** (Google AI Overviews / AI Mode, Gemini, Copilot). In one window, put the collection-mode question first. **Do not add a "none" / "don't add" option to a multi-select** — a user can tick it together with engines and the answer contradicts itself; an empty selection already means "none". If an answer still contradicts itself, follow the engines that were ticked and say so. See `references/engines.md` for what each option means per engine. Only if no one can be asked (an unattended run), use ChatGPT, Perplexity and Grok and say so in the report.

### Step 2 — Build the query set

Read `references/query-library.md`. Build **20–30 queries** for a full audit (up to 15 per extra language) or **8–12** for a quick check, mixing these intents:

- **Recommendation** — "best [service] in [city]", "who can help me with [problem]"
- **Comparison** — "[brand] vs [competitor]", "alternatives to [competitor]"
- **Cost / decision** — "how much does [service] cost in [location]"
- **Trust** — "is [brand] reliable", "[brand] reviews"
- **Problem-first** — the customer's question before they know the category exists

For a **holding / employer brand**, build queries for the audiences that search for the group name — partners and affiliates, B2B buyers, job candidates, investors — and add 2–3 queries about its product brands from the company card, so the report shows whether AI links the brands to the group. Write queries the way a customer would type or say them, not as keywords. Avoid words with a second meaning in the niche — in finance "alternatives to X" is often read as "alternative investments"; use "competitors of X" or "what to use instead of X". If an answer clearly misreads a query, exclude it from scoring and note why. Localise — do not translate word for word (e.g. Spain uses "gestoría" and "autónomo", Latin America varies by country). Show the query list to the user and adjust before collecting answers if they are present.

### Step 3 — Collect AI answers

Read `references/engines.md` for how each chosen engine builds answers and how to collect it. Use the mode the user chose in Step 1 (or the best one available), and say which one you used:

1. **Live mode** — you have a tool that returns real AI-engine answers (an MCP server or API for OpenAI, Perplexity Sonar, xAI, Anthropic, Gemini, Google AI Overviews data, or a marketplace tool provider). Run every query on every chosen engine. Modes can be mixed per engine (e.g. live Perplexity, manual Grok) — label each.
2. **Proxy mode** — you only have web search. For each query, record which domains and brands appear in the top results. AI search engines draw heavily on these sources, so this approximates — but does not equal — AI answers. Mark every proxy result as such. **For licence queries in regulated niches** ("licensed / authorised [operators / brokers] in [country]"), also open the official register of each country's regulator (e.g. Coljuegos, MINCETUR, provincial lotteries, FCA, CySEC) and check whether the client is in it: engines answer such queries from the registers, while search results are dominated by news about new licences. A client found in the register counts as mentioned, source type "registry". Proxy position comes only from ranked lists, never from a directory's sort order (`scoring-rubric.md`).
3. **Manual mode** — no suitable tools. Generate the answer log from `templates/answer-log.md` with the query list, ask the user to run each query in the engines and paste the answers (or screenshots) back, then continue.

**Status and tone decide what counts** (details in `scoring-rubric.md`): a "no answer" is left out of the count; a clarifying question counts as half a mention; a mention that **warns** about the brand (unlicensed, on a regulator's alert list, "avoid") is not a mention — it is a finding. Without the tone column a broker named in every answer only as a warning would look fully present.

**Location.** Pick the VPN or search location by the **client's market, not by the query language** — engines answer for the country they think the user is in, and Spanish or Russian alone does not tell them which. Run the main set from one location (the client's main market, or a neutral one if there are several), then, for each **regulated market** of the client (finance, gambling, health, legal), re-run 1–2 key queries from that country. The local re-run rarely moves positions; it is there to find what only local sources show: local arguments against the client (e.g. a foreign IBAN for a Spanish company), new local rules and regulator warnings, and the 2–3 local rankings or aggregators the engines cite — with the client's place in them. Report local re-runs in their own line per market; **do not add them to the presence score** (they would weight those queries twice). For **Russian-language** queries, ask the client which market they mean (Russia, Kazakhstan / CIS, Cyprus, UAE, Israel, Russian speakers in the EU): Gemini and Grok tend to answer "for Russian companies" whatever the location, so record the assumed market and do not count misread answers against the client.

**Match answers to the company card.** Count a mention only when the answer is about the entity on the card. An answer about a namesake or a look-alike domain is recorded as **wrong entity** — not a mention — and is itself a finding (B3; and an accuracy problem if a branded query returns it).

For each answer record: engine, date, language, query, **answer status** (answered / no answer / clarifying question / no search), **market the engine assumed** (the country or audience it answered for, e.g. "Spain", "Russian companies", "no country" — it can differ from the VPN location), **brand mentioned?** (yes / no / wrong entity), **tone** (recommends / neutral / warns), **source type** of the mention (own = any brand-owned domain or official social account / independent / **sponsored** = paid articles, advertorials, paid press releases and affiliate pages, even on third-party sites — look for "sponsored", "partner content", "press release" labels or affiliate links / **registry** = an official regulator register / competitor-owned), **linked or cited as a source?**, **position** among recommended options, **accuracy** of what is said about the brand, and **every competitor named**.

**Claims to verify** — a required section; if there are none, say so. List every factual claim an answer makes about the brand that you cannot confirm from an official or reliable source (e.g. "hacked in October", "leaving the EU in July", a fee or licence that does not match the site). Give each a **kind**: **negative** (audits, enforcement, sanctions, bans, regulator warnings, hacks, complaint patterns), **figure** (prices, fees, headcount, number of countries or licences), **licence** (which entity holds which licence where), or other. **Check negatives first** — they do the most damage and are often mentioned by only one engine (in a test audit only Grok named a regulator-ordered external audit, and it was true). Then figures and licences. For each: claim, kind, engine, cited source, and status — **confirmed / contradicted / unverified**. Check that the cited source is about the same entity and domain as the card: third-party databases sometimes merge a clone or look-alike domain into the brand's record — mark such claims **wrong entity**, not contradicted. Never repeat an unverified claim in the report as fact. Unverified or contradicted negative claims lower the *accuracy* component (see `scoring-rubric.md`). All **warnings** (tone "warns") and **negative claims** also go into the report's required **Negatives and risks** section, with how many engines say each, the cited source, the status and the action that addresses it — or "none found".

**Evidence, so the client can trust and re-check the result.** A client who sees "ChatGPT does not mention you" will ask "how do you know?". For every answer keep:

- the exact query text, engine, model or mode (e.g. "search on"), date **and time**, country or VPN location, logged in or not. If your tool does not return a time or lets you search only from one country (some web search tools are US-only), write down the session time yourself and state the search location — and say in the report that results for other markets may be distorted;
- the full answer text and every cited URL (Grok: web and X citations separately);
- in manual mode a share link (ChatGPT, Perplexity and Grok all offer one) or a screenshot; in live mode the raw API response.

**Repeat answers.** Answers change from run to run. Run each non-branded query at least **twice** per engine (quick check: at least the 3–4 most important queries), and report a mention as a share of runs (e.g. "mentioned in 2 of 3 runs"), not as a plain yes / no. A result that holds across runs and engines is reliable; one that appears once is reported as unstable. In **proxy mode**, repeating the identical search mostly returns the same results, so make the second run a **paraphrase** of the query (same intent, different wording, e.g. "cent account broker with $10 minimum" instead of "low minimum deposit broker"). If a brand has no mentions at all after the first run of every query, repeats are optional — say so.

Save the evidence as an appendix file `geo-audit-[brand]-[YYYY-MM-DD]-answers.md` (from `templates/answer-log.md`) next to the report, and say in the report that any query can be re-run by the client. In proxy mode say plainly that the evidence is web search results, not assistant answers — never present proxy results as "what ChatGPT says".

Watch for answers built mainly on the brand's own blog, on sponsored articles or on competitors' comparison pages: they count as mentions but score low on independent support, and assistants often flag them as vendor-written or unverified.

**Source map.** After collecting, list every cited site (not only the ones that mention the brand), per language, with:

- **type** — own / competitor / independent media / directory or review site / registry / social (LinkedIn, X, Reddit) / ownership-lookup site ("who owns X" pages) / sponsored;
- **engines that cited it** — sites cited by **3 or more engines** in one language are the **core** of that language;
- **is the brand on it, and where** (listed / position in a ranking / absent).

Mark the **main local directory and local media** of each language market (e.g. Rankia for Spain, Sostav and VC.ru for Russian-speaking business, DOU for Ukrainian IT, brokersregulados.com for Latin American brokers). Report the **share of competitor-owned sources per engine**: if an engine leans on rivals' pages, it repeats their framing. Core sites where the brand is absent become concrete E1 / E5 targets.

**Competitor pages about the brand.** Search for rivals' pages that review or compare the brand ("[brand] review", "[brand] alternatives", "[brand] vs [competitor]", in each language of the audit). For each: owner, URL, verdict in one line, and whether any engine cited it. These pages often decide comparison answers (in test audits ChatGPT cited a competitor's "Competitor vs [brand]" page in two of five queries).

### Step 4 — On-site and off-site checks

Read `references/site-checks.md` and run the checks you can with your tools (fetching `robots.txt`, `llms.txt`, homepage, about page, licence or regulatory page, 2–3 key service or product pages, and searching for the brand's off-site mentions). Use the check variants for the business type. Check `robots.txt` and entity data on **every brand-owned domain** from intake, and say which domain each finding is on. Record each check as pass / partial / fail / not checked, with the evidence (URL, snippet).

- **Bot protection:** if pages return an empty body, a 202/403, or a challenge page to a plain fetch while `robots.txt` allows AI bots, record it under A5 (see `site-checks.md`) — it may hide the content from AI crawlers too.
- **Location-dependent sites:** many sites (brokers, iGaming, regional products) show a different page by country — a login wall, a regional entity, `noindex`. Record **where the pages were fetched from** next to every site finding. If a key page shows a gate or `noindex` from your location, re-check from another region if your tools allow; otherwise mark the content checks on it "not checked" and report the risk that AI bots from some regions see the same gate (see `site-checks.md`).
- **Holding with several corporate sites** (e.g. an investor-relations site and a group / careers site): check each against the audience it serves — investors against the IR site, candidates and partners against the group site — and score each dimension on the site for the main audience; say which one in the report.

- **Get raw HTML** for schema and meta checks — use a shell fetch such as `curl` if available (see "How to fetch pages" in `site-checks.md`). If your fetch tool only returns converted text, mark the schema-dependent checks "not checked", never "fail".
- **Compare facts across pages** (customers, employees, founding year, licences) for B6 — contradictions are a common and high-impact finding.
- **Look for outdated assets** (old media kits, price lists, PDFs) that appear in the Step 3 results — they belong in C5. Also check the fetched page text for **expired time-limited offers** (a sale or promo banner whose end date has passed is still in the HTML) — AI can quote them as current.

### Step 5 — Score

Score with `references/scoring-rubric.md`. Show the score and the assessed maximum for each of the six dimensions, the raw fraction and the total rescaled to 100. Checks not run are excluded from their dimension's maximum. If the assessed maximums add up to less than 80, mark the result "low confidence" and list what was not checked. In proxy mode, show the **raw presence score** next to the capped one (e.g. "25 (proxy cap; raw 33)") and say that in proxy mode the Default answer band is reachable only if almost every other check passes; give the proxy total as a ±10-point range and mark the band "preliminary" if the range crosses a band boundary. If the audit covers several languages, score presence per language and combine with the client's weights (see `scoring-rubric.md`).

### Step 6 — Diagnose competitors

For the 2–3 competitors named most often in answers, briefly explain **why** AI assistants likely pick them: the visible signals they have that the client lacks (reviews volume, directory listings, press, clear service pages, credentials, schema). Base this on what you actually observed.

Absence in a market the business **deliberately does not serve** (intake) is not a gap: report it as context, do not compare competitors there, and do not recommend entering it.

### Step 7 — Improvement strategy

The action plan lists fixes; the strategy says **where to win and why**, so the client knows what the fixes add up to. Keep it to one page, and build every part of it from what the audit found — no generic advice.

1. **Goal for 90 days** — a measurable target from this audit's numbers: e.g. "non-branded mention rate from 17% to 35%; move from Contender to Strong". Realistic: usually one band up. A target, not a promise.
2. **Where to win** — 2–3 query clusters (intent × market × language) to focus on. Choose where the brand has a real advantage that answers do not show yet, where competitors are weak or the cited sources are open to new entries, and where the business value is highest. Example: "MiCA-licensed exchanges for EU users" for an exchange that holds the licence but is missing from those lists.
3. **Where not to fight now** — clusters dominated by much stronger competitors, with one line on why. Never a market the business deliberately does not serve.
4. **Core message** — the one defining sentence AI assistants should repeat, built on the **attribute engines already link to the brand** in the answers (e.g. instant withdrawals, Spanish-language support) where it is true and matters to customers — reinforcing it works faster than introducing a new one — plus 3 proof facts that are verifiable on official or independent sources (licence number, price, year, client count). This sentence goes on the site, in schema, in `llms.txt` and in every press and listing text.
5. **Three directions** — group the work into: (a) **foundation** — crawler access, entity data, consistent facts; (b) **citable proof** — pages and data that answer the chosen clusters; (c) **independent voices** — the specific lists, reviews, media or communities the answers in those clusters already cite. Name the actual sources from the answer log.
6. **Path into AI answers** — for each target query from "Where to win", one row that shows how the brand gets **mentioned and recommended** there: the query → who AI names today → the sources the answers cite (from the answer log) → what to do to appear in those sources or become one (get into that ranking, publish the missing fact, collect reviews on that platform) → what the answer should say about the brand once it works (the core message). This is the client's direct answer to "how do we get AI to recommend us". Only legitimate methods (see Ground rules).
7. **Engine focus** — which chosen engine to prioritise and why (e.g. Grok lags → X presence; Perplexity cites listicles the brand is missing from).
8. **Milestones** — what should be visible at 30, 60 and 90 days, checked by re-running the same query set (e.g. "day 30: licence page readable by crawlers, schema live; day 60: listed in 2 of the 5 cited rankings; day 90: re-audit").
9. **Risks** — what could slow it down or backfire (compliance wording in regulated niches, clone domains, unresolved complaints).

**Quick check:** give a short version — goal, the one cluster to win first with its path into AI answers (one row), and the core message (3–5 lines) — and say that a full audit adds the complete strategy.

### Step 8 — Action plan

Map every failed or partial check to an action from `references/fix-playbook.md`, and tag each action with the strategy direction it serves (foundation / proof / independent voices). Rank by **impact ÷ effort**, putting actions for the chosen clusters first, and group into:
- **This week** — quick wins (usually crawl access, entity data, core service page clarity)
- **This month** — content and trust work
- **This quarter** — off-site authority and monitoring

Each action states: what to do, where, why it matters for AI answers, effort (S / M / L), and the framework chapter with the full method. If one engine lags the others, include the engine-specific action from `fix-playbook.md` (e.g. X presence for Grok). Never recommend entering a market the business deliberately does not serve.

### Step 9 — Write the report

Fill `templates/audit-report.md`. Save it as `geo-audit-[brand]-[YYYY-MM-DD].md` in the working directory (or where the user asks), with the evidence appendix `geo-audit-[brand]-[YYYY-MM-DD]-answers.md` beside it. Keep the executive summary to five sentences a business owner can understand without SEO knowledge. Close with the recommended re-audit date (default: 30–45 days after fixes go live) using the same query set, so results are comparable.

## Files in this skill

| File | Use it for |
|---|---|
| `references/engines.md` | All seven engines: how they answer, how to collect (live / manual), crawlers |
| `references/query-library.md` | Query patterns in EN / ES / RU and niche seed queries |
| `references/site-checks.md` | On-site and off-site checklist with how to verify each item |
| `references/scoring-rubric.md` | The 100-point scoring model |
| `references/fix-playbook.md` | Finding → action → effort → framework chapter |
| `templates/audit-report.md` | Report structure |
| `templates/answer-log.md` | Answer log for manual mode and for recording live answers |
