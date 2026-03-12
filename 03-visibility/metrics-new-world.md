# Metrics for the New World

> *If your primary metric is still total pageviews, you are optimising for a world that no longer exists.*

---

## The Metric Migration

The shift from SEO to SEO × GEO requires a shift in what you measure. Not because traffic doesn't matter — it does. But because traffic is now a lagging indicator of authority, not the thing itself.

| Old World Metric | Why It's Insufficient Now | New World Equivalent |
|---|---|---|
| Total organic traffic | AI Overviews absorb clicks; volume hides quality | Commercial traffic share + intent quality score |
| Keyword rankings | Position 1 means less if AI answers above you | AI citation rate + ranking for commercial terms |
| Backlink count | Volume without authority relevance is noise | Authoritative mention count + citation quality |
| Pageviews | Vanity metric; doesn't reflect business impact | Lead conversion from pillar pages |
| Bounce rate | Doesn't reflect content consumption depth | Time on pillar pages + email captures |
| Total articles published | Volume without compounding value | Pillar depth score + cluster completeness |

> 📚 **Source:** Ahrefs confirms this shift — SEO metrics (rankings, backlinks, traffic) vs GEO metrics (mentions & citations) → [ahrefs.com/blog/seo-vs-geo](https://ahrefs.com/blog/seo-vs-geo/) · [PDF](../references/SEO_vs_GEO_Ahrefs.pdf)

---

## The Four-Tier Metrics Stack

### Tier 1 — Authority Metrics (The New North Star)

These measure whether you are becoming the recognised source in your space — for both humans and AI systems.

**AI Citation Rate**
- Definition: % of monitored AI queries where your brand/content appears in the generated answer
- How to measure: Monthly manual spot-check of 20–30 target queries across ChatGPT, Perplexity, Google AI Overviews
- Target: Increase month-over-month in queries where you appear
- Tools: Otterly.ai, Profound, manual testing

**Topical Authority Score**
- Definition: How deeply and comprehensively you cover your core topic clusters
- How to measure: Ahrefs "Topical Authority" feature, or Semrush equivalent
- Target: Top 3 in your niche for core topic clusters within 12 months
- Why it matters: Topical authority is the strongest predictor of both rankings and AI citations

**Branded Search Volume**
- Definition: Monthly search volume for your brand name and brand + topic variations
- How to measure: Google Search Console (Performance → Queries → filter by brand name)
- Target: Growing month-over-month (indicates audience finding you directly, not via generic search)
- Leading indicator of: Direct traffic, email list health, community strength

**Authoritative Mention Count**
- Definition: Number of times your brand, data, or content is cited in high-authority publications
- How to measure: Ahrefs alerts, Google Alerts for brand mentions, manual tracking
- Target: Minimum 2–3 new authoritative mentions per month by Month 6
- Note: Quality matters more than quantity — 1 mention in a major trade publication > 50 low-quality backlinks

---

### Tier 2 — Traffic Quality Metrics

These tell you whether the traffic you're getting is the right traffic.

**Commercial Share of Traffic**
- Definition: % of total organic traffic going to commercial-intent pages (pillar pages, product pages, comparison content)
- How to measure: GA4 → create segments by page category
- Target: 40–50% by Month 6 (varies by business model)
- Why it matters: If 95% of your traffic goes to news and only 5% to commercial content, you're a media site, not a business asset

**Direct Traffic Share**
- Definition: % of total traffic arriving via direct (typed URL, email link, bookmark)
- How to measure: GA4 → Acquisition → Direct
- Target: Growing month-over-month
- Why it matters: Direct traffic is algorithm-proof and indicates true audience ownership

**Email Capture Rate**
- Definition: % of pillar page visitors who subscribe or download a lead magnet
- How to measure: GA4 → Conversions, email platform analytics
- Target: 2–5% of pillar page visitors
- Why it matters: Email is the only channel fully immune to algorithm changes

---

### Tier 3 — Revenue Attribution Metrics

These connect the visibility strategy to business outcomes.

**Lead Conversion From Commercial Pages**
- Definition: % of commercial page visitors who become leads (form fill, email sign-up, trial, contact)
- How to measure: GA4 → Conversions, segmented by page category
- Target: 2–5% (varies significantly by industry and offer)
- Primary metric for: B2B, SaaS, professional services

**MRR Attributed to Organic**
- Definition: Monthly recurring revenue traceable to organic/content acquisition
- How to measure: CRM attribution, UTM tracking from content to purchase
- Target: Defined in your kill switch threshold (see Constitution Article 5)
- Note: Attribution is imperfect. Use first-touch and multi-touch models and note the limitation.

**Customer Acquisition Cost (Organic Channel)**
- Definition: Total content/SEO investment ÷ customers acquired via organic
- How to measure: Monthly content spend ÷ organic-attributed new customers
- Target: Lower than paid channel CAC by Month 12
- Why it matters: SEO × GEO compounding means CAC should decrease over time, unlike paid

---

### Tier 4 — Operational Health Metrics

These are not KPIs. They are health indicators. If they're red, fix them. If they're green, don't optimise further.

| Metric | Healthy Range | Tool | Action If Red |
|---|---|---|---|
| Core Web Vitals (LCP) | < 2.5 seconds | Google Search Console | Developer priority fix |
| Core Web Vitals (CLS) | < 0.1 | Google Search Console | Developer priority fix |
| Crawl errors | < 1% of pages | Screaming Frog / GSC | Fix within 7 days |
| Index coverage | > 95% of intended pages | GSC | Investigate crawl blocks |
| Schema validation errors | 0 | GSC Enhancements tab | Fix within 7 days |
| Broken internal links | 0 on pillar pages | Screaming Frog | Fix weekly |
| Last updated dates | No pillar page > 3 months | Manual audit | Update content |

---

## Dashboard Setup

### Minimum Viable Dashboard (Google Sheets)

**Weekly update (15 minutes):**
```
Column A: Date
Column B: AI citation (spot check — yes/no/partial)
Column C: Branded search volume (GSC)
Column D: Commercial traffic share % (GA4)
Column E: Email captures this week
Column F: Notes / changes made
```

**Monthly update (45 minutes):**
```
Tab: Monthly Metrics
- All Tier 1 metrics vs previous month
- All Tier 2 metrics vs previous month
- Tier 3 revenue metrics
- Pillar page performance table (traffic, conversions, backlinks)
```

### Recommended Dashboard (Notion + GSC + GA4)

Connect Google Search Console and GA4 data to a Notion dashboard for:
- Automated weekly metric pulls (via n8n or Zapier)
- Pillar page performance database (one record per pillar, updated monthly)
- Competitor tracking table
- AI citation log (manual entries with screenshot archive)

### Advanced Dashboard (Metabase)

For teams with multiple data sources and stakeholder reporting needs:
- Pull from GA4, GSC, CRM, email platform, and social in one view
- Automated reporting to stakeholders (weekly email digest)
- Custom funnels: organic visitor → email capture → lead → customer
- Cohort analysis: customers by acquisition channel over time

---

## Reporting Framework

### Weekly (Internal — Visibility Champion)
- Primary metric vs target
- Any significant changes (rankings, traffic, technical issues)
- Content published and pipeline status
- AI spot-check results

### Monthly (Stakeholder Report)
- All four tiers summarised
- Progress toward kill switch threshold
- Top performing content
- Recommended adjustments for next month

### Quarterly (Strategy Review)
- Full metric trends
- Constitution review (are targets still right?)
- Competitor authority comparison
- Budget and resource allocation recommendation
