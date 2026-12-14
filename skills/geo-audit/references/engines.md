# Engines: ChatGPT, Perplexity, Grok, Claude, Google, Gemini, Copilot

How each AI engine builds its answers, how to collect them, and what to check for it. Read this in Step 3. Record answers **per engine** — an average across engines hides where the brand is missing.

**The user chooses the engines** (SKILL.md Step 1, "Choose the engines"). Recommended starting set: ChatGPT, Perplexity, Grok. Add Claude, Google AI Overviews / AI Mode, Gemini or Copilot when the client's market uses them — e.g. Google AI Overviews for local services, Copilot for B2B audiences on Microsoft 365.

| Engine | Live mode (API) | Manual mode | Crawlers (A1) |
|---|---|---|---|
| ChatGPT | OpenAI Responses API, web search tool | chatgpt.com | `OAI-SearchBot`, `ChatGPT-User` |
| Perplexity | Perplexity Sonar API | perplexity.ai | `PerplexityBot`, `Perplexity-User` |
| Grok | xAI Responses API, `web_search` + `x_search` | grok.com or Grok in X | unofficial only — report, do not score |
| Claude | Anthropic Messages API, web search tool | claude.ai with web search | `Claude-SearchBot`, `Claude-User` |
| Google AI Overviews / AI Mode | SERP data providers that return AI Overview content | google.com, target country | `Googlebot` |
| Gemini | Gemini API with Google Search grounding | gemini.google.com | as Google |
| Copilot | no public API for the consumer app — use manual, or proxy via Bing | copilot.microsoft.com | `Bingbot` |

API answers are close to, but not the same as, the consumer apps (different system prompts, models, location and personalisation). Say which you used. For every engine keep the evidence listed in SKILL.md Step 3 (query, time, location, full answer, citations, share link or raw response).

---

## ChatGPT (OpenAI)

| | |
|---|---|
| **How it answers** | Model knowledge plus live web search when search is on (by default for most current or local questions). Shows sources as links or a sources panel |
| **Live mode** | OpenAI Responses API with the web search tool; record the URLs it cites |
| **Manual mode** | chatgpt.com in a private window, search on, new chat per query. Logged-out answers are closer to what a new customer sees. Use "Share" to save a link to the chat |
| **Crawlers (A1)** | `OAI-SearchBot` (search index), `ChatGPT-User` (fetches pages a user's chat asks for). `GPTBot` is training only (A3) |
| **Watch for** | Answers that rest on one listicle or one Reddit thread; answers without search that use outdated facts — note "no search used" |
| **Business listing** | Businesses in ChatGPT (Business Hub, beta since November 2026): an eligible business can claim its listing and see 28-day insights — website mentions, clicks, discovery topics. Ask the client for these figures if they have claimed it; they cross-check "cites own site", they do not replace the query set (E4, fix-playbook Monitoring) |

## Perplexity

| | |
|---|---|
| **How it answers** | Always searches; every answer carries numbered citations. The clearest engine for seeing *which* pages drive the answer |
| **Live mode** | Perplexity Sonar API; record the returned citations / search results with each answer |
| **Manual mode** | perplexity.ai in a private window, new thread per query; copy the answer **and** the source list, or share the thread |
| **Crawlers (A1)** | `PerplexityBot` (index), `Perplexity-User` (user-triggered fetches) |
| **Watch for** | Which cited sources are own / independent / competitor-owned — Perplexity is the main input for the *independent support* and *own-site citation* components |

## Grok (xAI)

| | |
|---|---|
| **How it answers** | Model knowledge plus real-time **web search and X (Twitter) search**. Posts on X — by the brand, its executives, customers and critics — can carry as much weight as websites, especially for trust and news-driven queries |
| **Live mode** | xAI API (Responses API) with the `web_search` and `x_search` tools; inline citations are returned by default. Record web and X citations separately |
| **Manual mode** | grok.com or Grok inside X, new chat per query; copy the answer and the cited links and posts, or share the chat |
| **Crawlers (A1)** | xAI does not publish official crawler documentation. Third-party directories list tokens such as `xAI-SearchBot`, `GrokBot`, `xAI-Grok`, `Grok-DeepSearch`, and it is unconfirmed that robots.txt rules are honoured. **Report** any rules for these tokens; do not score A1 on them |
| **Watch for** | Answers built on X posts: unverified claims, viral complaints, impersonation accounts. Record them in the claims list (Step 3). Check E3 on X: does the brand have a verified official account that posts the facts customers ask about, and is it what Grok cites? In proxy mode X presence cannot be assessed — mark it "not checked" |

## Claude (Anthropic)

| | |
|---|---|
| **How it answers** | Model knowledge plus web search when it is enabled; cites the pages it used |
| **Live mode** | Anthropic Messages API with the web search tool; record the cited URLs |
| **Manual mode** | claude.ai with web search on, new chat per query |
| **Crawlers (A1)** | `Claude-SearchBot` (search), `Claude-User` (user-triggered fetches). `ClaudeBot` is training only (A3) |

## Google AI Overviews / AI Mode

| | |
|---|---|
| **How it answers** | Summaries above or instead of normal Google results, built from Google's index |
| **Live mode** | SERP data providers that return the AI Overview text and its sources for a set country and language |
| **Manual mode** | google.com in a private window, country set to the target market; AI Mode from its tab |
| **Crawlers (A1)** | `Googlebot` (normal indexing); `Google-Extended` is training only (A3) |
| **Watch for** | AI Overviews are not shown for every query — record "no AI Overview" as its own result, not as "not mentioned" |

## Gemini

| | |
|---|---|
| **Live mode** | Gemini API with Google Search grounding; record the grounding sources |
| **Manual mode** | gemini.google.com, new chat per query |
| **Crawlers (A1)** | as Google |
| **Watch for** | Results close to Google's index and Google Business Profile for local queries |

## Copilot (Microsoft)

| | |
|---|---|
| **Live mode** | No public API for consumer Copilot answers — use manual mode, or proxy via Bing results and label it |
| **Manual mode** | copilot.microsoft.com, new conversation per query |
| **Crawlers (A1)** | `Bingbot` |
| **Watch for** | Bing index and Bing Places matter, especially for local queries |

## Per-engine reporting

- Compute mention rate **per engine** as well as overall (see `scoring-rubric.md`), as a share of runs. Leave "no answer" runs out of the count and report how many there were; if an engine fails on more than half the queries (refusals, overload), drop it from the score and say so.
- Record the **market each engine assumed**. Engines read location and language differently: in the test audits ChatGPT and Perplexity followed the VPN country, while Gemini and Grok followed the query language (Russian → "Russian companies") even from a VPN abroad.
- If one engine is far behind the others, name the likely reason in the report: a blocked crawler, missing X presence (Grok), missing from the listicles Perplexity cites, or missing from Bing (Copilot, partly ChatGPT).
- In proxy mode there are no per-engine answers: say so, and do not fill the per-engine table.
