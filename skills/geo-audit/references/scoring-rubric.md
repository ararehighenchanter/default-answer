# Scoring Rubric (100 points)

Six dimensions. Score each from the evidence you recorded; show your working in the report.

| # | Dimension | Max | Source |
|---|---|---|---|
| 1 | AI answer presence | 35 | Answer log (Step 3) |
| 2 | AI crawler access | 10 | Checks A1–A5 |
| 3 | Entity clarity | 15 | Checks B1–B6 |
| 4 | Citability of content | 15 | Checks C1–C6 |
| 5 | Trust and E-E-A-T | 15 | Checks D1–D5 |
| 6 | Off-site presence | 10 | Checks E1–E5 |

## Rules for missing data

- **A check you could not run** is "not checked": leave its points out of both the score *and* the maximum of its dimension. Example: if A5 is not checked, crawler access is scored out of 8, not 10.
- **A dimension with no checks run** is "not assessed" and is left out entirely.
- **Total** = `points earned ÷ sum of assessed maximums × 100`, rounded. Show both the raw fraction and the rescaled total in the report.
- **Confidence:** if assessed maximums add up to less than 80, write "low confidence" next to the band and list what was not checked. Do not let a high rescaled total hide a thin evidence base.

## 1. AI answer presence (35)

Compute over all **non-branded** queries × engines (branded queries only feed *Accuracy*); with several languages, per language first (see "Several languages" below). Local VPN re-runs (SKILL.md Step 3) are reported separately and not scored. Also report the mention rate **per engine** (ChatGPT, Perplexity, Grok, …) — the score uses all answers together, but the per-engine rates show where to act. Leave out queries excluded as misread (SKILL.md Step 2) and queries about markets the business deliberately does not serve.

Count **every run** as one answer (a query run twice on three engines = six answers), so unstable mentions count partly. Answers marked **wrong entity** (about a namesake or look-alike domain) are not mentions; if a branded trust query returns mostly wrong-entity answers, score *Accuracy* at most 2.

**Answer status** (from the answer log) decides how an answer counts:

| Status | How it counts |
|---|---|
| **answered** | Normal: 1 answer in the denominator |
| **no answer** — refusal, error, overload, empty reply | Left out of the denominator entirely (neither a mention nor a miss). Report how many there were per engine; if an engine has no answers for more than half the queries, drop it from the score and say so |
| **clarifying question** — the engine asked instead of answering (e.g. "which country is your company in?") | Counts in the denominator; a mention in it counts as **half** a mention. Position is not scored for it |
| **no search** — the engine answered from memory without web search | Counts normally; note it, and do not use it alone for *Accuracy* or for claims to verify (facts may be outdated) |

**Tone** of each mention: **recommends** (the brand is offered as a good choice), **neutral** (listed or described without a verdict), **warns** (the brand is named as a risk — unlicensed, on a regulator's warning list, "avoid", scam reports). A **warning is not a mention** for mention rate, independent support, own-site citation or position: count it as "not mentioned" there and record it as a finding (and under *Accuracy* if the warning is wrong). Mixed answers ("popular, but on the regulator's alert list") count as **warns**. Report the number of warnings per engine next to the mention rate — a brand named in every answer with a warning has a presence near zero, not 100%.

| Component | Points | Scale |
|---|---|---|
| **Mention rate** — % of answers that mention the brand | 0–15 | 0% = 0 · 1–10% = 4 · 11–25% = 8 · 26–50% = 11 · >50% = 15 |
| **Independent support** — share of mentions that come from, or are backed by, third-party sources, including official regulator registers (not the brand's own site, blog, press releases, or sponsored / paid articles on other sites) | 0–5 | none = 0 · <25% = 1 · 25–50% = 3 · >50% = 5 |
| **Own-site citation** — answers that link to or cite the brand's own pages (any domain or subdomain on the company card, including help centres such as `help.*` or a brand's Zendesk / Intercom site) | 0–5 | none = 0 · some = 3 · most = 5 |
| **Position** — average position among recommended options when mentioned | 0–5 | not mentioned = 0 · 4th or lower = 2 · 2nd–3rd = 4 · usually 1st = 5 |
| **Accuracy** — what is said about the brand in branded trust queries | 0–5 | wrong or harmful = 0 · outdated, vague or mixed = 2 · mostly correct = 4 · correct and favourable = 5. **Cap at 2** if any answer repeats a negative claim that is contradicted or unverified (see "Claims to verify" in SKILL.md Step 3); score 0 if such claims dominate the trust answers |

**Why independent support matters:** answers that rest only on a brand's own blog are fragile. Search answers and AI assistants increasingly label vendor-written comparisons as biased, and independent rankings (review sites, media, analysts) carry more weight.

**Several languages.** If the query set covers more than one language, score presence **per language** (each component over that language's answers), then combine: `presence = Σ (language score × weight)`. Weights are each language market's share of the client's revenue or customers — ask the client; if they do not know, use equal weights and say so. Always show the per-language table in the report: an overall rate hides a brand that leads in English and is never first in Spanish or Russian.

**Proxy mode** (web search instead of real AI answers): a "mention" is the brand appearing in the results or the search summary for that query. Classify each mention as **own** (brand's domains), **independent** (third party), **registry** (an official regulator register) or **competitor-owned** (a rival's comparison page). Cap the dimension at **25/35** and label it "estimated". Also report the **raw score** before the cap, so the client sees how far live data could move it. With the cap the highest possible total is 90, so the **Default answer band (85+) is reachable in proxy mode only if almost every other check passes** — say so in the report and recommend a live or manual re-check for clients near the top of Strong.

- **Range.** Report a proxy total as a range of **±10 points** (in test audits proxy and live totals differed by 6–10 points, in both directions). If the range crosses a band boundary (e.g. 65–85 around a total of 75), label the band **"preliminary"** and recommend a live or manual check.
- **Regulated niches** (finance, gambling, health): add a warning that proxy cannot see tone or regulator warnings — an engine may name the brand only to warn against it — and that results for licence queries depend on registers (SKILL.md Step 3).
- **Position in proxy** comes only from explicitly ranked lists ("top 10", scored rankings, an ordered "best" list). The order of a directory or marketplace (Clutch, app stores, comparison catalogues — sorted by ads, reviews or filters) is **not** a position: record such a mention as "mentioned, position unknown". If no ranked list exists for a query, leave it out of the position average; if no query has one, mark *Position* "not checked" and leave its 5 points out of the maximum (the 25/35 cap scales the same way: 25/35 × 30 ≈ 21/30).

**Quick check** (8–12 queries): score as normal but label the dimension "quick check — indicative only".

## 2–6. Checklist dimensions

For each check: **pass = full points, partial = half, fail = 0, not checked = excluded**.

| Dimension | Points per check |
|---|---|
| 2. Crawler access | A1 = 4, A2 = 2, A4 = 2, A5 = 2 (A3 is reported, not scored) |
| 3. Entity clarity | 2.5 per check (B1–B6) |
| 4. Citability | 2.5 per check (C1–C6) |
| 5. Trust | 3 per check (D1–D5) |
| 6. Off-site | 2 per check (E1–E5) |

For C6, if the business serves only one language, score it as pass.

Use the business-type variant of each check from `site-checks.md` (local service, regulated product, media/publisher, SaaS/B2B, holding / employer brand) — e.g. a news site is not marked down for having no customer reviews.

## Bands

| Score | Band | Meaning for the client |
|---|---|---|
| 0–29 | Invisible | AI assistants do not know or do not trust the business |
| 30–49 | Emerging | Occasionally mentioned; competitors are the default answer |
| 50–69 | Contender | Regularly mentioned, rarely first |
| 70–84 | Strong | Often recommended; work is on positioning and coverage |
| 85–100 | Default answer | Leading recommendation in the category; focus on monitoring |

Report the band together with the number and, where it applies, "estimated", "preliminary", "quick check" or "low confidence" — owners remember the band, so qualify it.
