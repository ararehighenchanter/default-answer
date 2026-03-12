# Schema Markup for SEO × GEO

> *Schema is not a technical nice-to-have. It is the language you use to tell search engines and AI systems exactly who you are and why you're authoritative.*

---

## Why Schema Matters More in the GEO Era

Schema markup (structured data) helps both Google and AI systems understand the context of your content — not just the words, but what they mean, who wrote them, and why the source is trustworthy.

For AI systems specifically, schema provides explicit signals that complement their pattern-recognition:
- Who is the author? (Person schema)
- What is this organisation? (Organization schema)
- Is this a factual article or opinion? (Article schema)
- What questions does this answer? (FAQPage schema)

**Unstructured content makes AI guess. Schema tells AI explicitly.**

---

## Priority Schema Types for This Framework

### 1. Organization (Implement Once, Site-Wide)

The foundational schema. Tells every search engine and AI system who you are.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "[YOUR ORGANISATION NAME]",
  "url": "[YOUR DOMAIN]",
  "logo": "[LOGO URL]",
  "description": "[1-2 sentence description of what you do and who you serve]",
  "sameAs": [
    "[LINKEDIN URL]",
    "[TWITTER/X URL]",
    "[CRUNCHBASE URL]",
    "[WIKIPEDIA URL IF EXISTS]"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "contactType": "editorial",
    "email": "[EDITORIAL EMAIL]"
  }
}
```

**Where:** Site-wide (footer or `<head>` on every page)

---

### 2. Article (All Pillar Pages and Cluster Articles)

Critical for E-E-A-T. Explicitly attributes content to real people with real credentials.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "[ARTICLE TITLE]",
  "description": "[META DESCRIPTION]",
  "datePublished": "[ISO DATE: 2025-01-15]",
  "dateModified": "[ISO DATE: 2025-06-01]",
  "author": {
    "@type": "Person",
    "name": "[AUTHOR FULL NAME]",
    "url": "[AUTHOR BIO PAGE URL]",
    "jobTitle": "[AUTHOR TITLE]",
    "knowsAbout": ["[TOPIC 1]", "[TOPIC 2]", "[TOPIC 3]"]
  },
  "publisher": {
    "@type": "Organization",
    "name": "[YOUR ORGANISATION]",
    "url": "[YOUR DOMAIN]"
  },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "[THIS PAGE URL]"
  },
  "about": {
    "@type": "Thing",
    "name": "[CORE TOPIC]"
  }
}
```

**Where:** All content pages
**Critical fields:** `dateModified` (update every time content is updated), `author.url` (link to detailed author bio)

---

### 3. FAQPage (All Pillar Pages — High GEO Priority)

This is one of the highest-impact schema types for GEO. FAQ schema explicitly surfaces question-answer pairs for AI systems to extract and cite.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[QUESTION EXACTLY AS A USER WOULD TYPE IT]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[COMPLETE ANSWER — first sentence should answer directly, additional sentences add context. Do not truncate.]"
      }
    },
    {
      "@type": "Question",
      "name": "[SECOND QUESTION]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[SECOND ANSWER]"
      }
    }
  ]
}
```

**Where:** All pillar pages (minimum 5 FAQ items per pillar)
**Tips:**
- Write questions exactly as users would phrase them in voice or AI search
- Answers should be complete standalone — as if the user won't read anything else
- Update FAQ section regularly with new questions from your audience

---

### 4. BreadcrumbList (All Content Pages)

Helps both Google and AI understand content hierarchy and where a page sits within your pillar structure.

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "[DOMAIN]"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "[PILLAR TOPIC]",
      "item": "[PILLAR PAGE URL]"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "[CURRENT PAGE TITLE]",
      "item": "[CURRENT PAGE URL]"
    }
  ]
}
```

**Where:** All pages except homepage

---

### 5. Person (Author Bio Pages)

Each author who writes for you should have a dedicated bio page with Person schema. This is a direct E-E-A-T signal.

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "[AUTHOR NAME]",
  "url": "[AUTHOR BIO PAGE]",
  "jobTitle": "[TITLE]",
  "worksFor": {
    "@type": "Organization",
    "name": "[YOUR ORGANISATION]"
  },
  "description": "[2-3 sentences: expertise, background, what they write about]",
  "sameAs": [
    "[LINKEDIN]",
    "[TWITTER]",
    "[OTHER PUBLISHED WORK]"
  ],
  "knowsAbout": ["[TOPIC 1]", "[TOPIC 2]", "[TOPIC 3]"]
}
```

**Where:** Dedicated author bio pages (link every article to its author bio page)

---

### 6. HowTo (Process and Guide Content)

For content that walks through a process step by step. High citation value for instructional queries.

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "[HOW TO TITLE]",
  "description": "[Brief description of what this achieves]",
  "totalTime": "PT[N]M",
  "step": [
    {
      "@type": "HowToStep",
      "name": "[STEP NAME]",
      "text": "[STEP DESCRIPTION]",
      "position": 1
    },
    {
      "@type": "HowToStep",
      "name": "[STEP NAME]",
      "text": "[STEP DESCRIPTION]",
      "position": 2
    }
  ]
}
```

**Where:** Any content with a numbered process or step-by-step guide

---

## Implementation Priority Order

| Priority | Schema Type | Impact | Effort |
|---|---|---|---|
| 1 | Organization (site-wide) | High — foundational identity | Low — implement once |
| 2 | FAQPage (pillar pages) | Very high — direct GEO impact | Medium |
| 3 | Article (all content) | High — E-E-A-T signals | Low with template |
| 4 | Person (author pages) | High — E-E-A-T signals | Medium — need author pages |
| 5 | BreadcrumbList (all pages) | Medium — hierarchy signals | Low with CMS plugin |
| 6 | HowTo (process content) | Medium — instructional queries | Medium |

---

## Validation and Monitoring

**Before publishing:**
- Validate all schema: [Google Rich Results Test](https://search.google.com/test/rich-results)
- Check for errors: [Schema.org Validator](https://validator.schema.org/)

**Monthly:**
- Review Google Search Console → Enhancements section for schema errors
- Fix any validation errors within 7 days of discovery

**Common mistakes to avoid:**
- Incomplete FAQ answers (truncated text defeats the purpose)
- Missing `dateModified` updates (outdated signals hurt freshness)
- Author schema without a real, linkable author bio page
- Organization schema without `sameAs` links (sameAs is how AI systems verify identity)
