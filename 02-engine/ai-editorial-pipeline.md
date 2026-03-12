# AI + Editorial Pipeline

> *AI doesn't replace editors. It removes grunt work. The human gate stays. The manual drudgery goes.*

---

## The Core Principle

The AI editorial pipeline is not about producing more content. It is about producing the **same quality content with dramatically less time investment** — so your team can focus on what AI cannot do: judgment, context, source relationships, and editorial authority.

Target: **~20 minutes per article instead of 2 hours.**
The workflow is documented, repeatable, and tool-agnostic — if you swap GPT-4 for Claude or Gemini tomorrow, the process doesn't change.

---

## Pipeline Architecture

### Stage 1: Monitor

**What happens:** Automated monitoring of your industry's key information sources — regulatory bodies, news feeds, competitor publications, social signals.

**Tool options:**
- n8n (recommended — self-hosted, flexible, no per-task pricing)
- Make (cloud-based, simpler setup)
- Zapier (most accessible, higher cost at scale)

**What to monitor (adapt for your niche):**

| [NICHE] Category | Example Sources |
|---|---|
| Regulatory / compliance | Official regulatory body RSS feeds, government publications |
| Industry news | Trade publications, newsletters, press release wires |
| Competitor content | Competitor blog RSS feeds, new page alerts |
| Search trends | Google Trends API, keyword ranking changes |
| Social signals | Reddit mentions, LinkedIn posts from key figures |

**Output:** Flagged items log with source, summary, and relevance score.

---

### Stage 2: Draft

**What happens:** AI generates a structured first draft based on the flagged item and your content templates.

**Prompt framework (adapt for your tone and format):**

```
You are a [ROLE: e.g., financial compliance editor / B2B SaaS writer].
Your audience: [AUDIENCE DESCRIPTION].
Content type: [e.g., analysis article / how-to guide / news brief].

Source material: [FLAGGED ITEM]
Related pillar: [PILLAR PAGE TITLE AND URL]
Commercial angle: [HOW THIS CONNECTS TO OUR PRODUCT/SERVICE]

Produce:
1. Headline (3 options)
2. 200-word draft (structured for E-E-A-T: lead with key insight, include specific detail, end with implication for reader)
3. Internal link suggestions to pillar page
4. FAQ additions for pillar page (2 questions this article answers)
5. Suggested lead magnet or CTA relevant to this topic
```

**Important:** The draft is a starting point, not a finished product. It handles structure, research synthesis, and format. The editor handles accuracy, nuance, and voice.

---

### Stage 3: Human Gate

**What happens:** Editor reviews the draft for accuracy, context, and quality. This is non-negotiable.

**Editor checklist:**
- [ ] Factual accuracy verified against primary sources
- [ ] Nuance and context added (what the AI can't know)
- [ ] Tone matches brand voice
- [ ] Commercial angle feels natural, not forced
- [ ] Money-Intent Filter confirmed (does this topic pass?)
- [ ] Internal links to pillar page confirmed
- [ ] Author attribution assigned (real person, with credentials)

**Time target:** 15–20 minutes per article.

If the editor is spending more than 30 minutes, the draft quality is too low — adjust the prompt or the source material.

---

### Stage 4: Publish & Distribute

**What happens:** Approved content is published and distributed automatically.

**Automation tasks:**
- Push to CMS (WordPress, Webflow, Ghost, etc.)
- Update relevant pillar page (add internal link, update "Last updated" date)
- Trigger email newsletter (if content meets broadcast threshold)
- Post social snippets to relevant channels
- Update internal content tracking sheet

**Tool:** Same orchestration layer as Stage 1 (n8n / Make / Zapier).

---

## The One-Conversation Pipeline

For audio/video content, a single expert conversation can generate multiple assets:

```
[Expert Conversation: 45-60 min]
           ↓
    [Upload to workflow]
           ↓
    [Transcription: Whisper / AI]
           ↓
    [Extraction: Key insights, clip markers, quotable moments]
           ↓
    [Repurpose: Shorts scripts, SEO article outlines, social posts]
           ↓
    [Human Gate: Editor reviews and approves]
           ↓
    [Publish: Video platform + podcast + pillar page embed]
```

**Output from one conversation:**
- 1 long-form authority episode
- 6–10 short clips (for social/YouTube Shorts)
- 1–2 SEO articles embedded in commercial pillars
- Email to list
- 5+ FAQ additions across relevant pillar pages

**Why this matters for GEO:** Transcripts from authoritative conversations become highly citable content. AI systems treat quoted expert opinions as high-credibility sources.

---

## Two-Track AI Architecture

Design your AI implementation for the long term:

| Layer | Phase 1: Speed | Phase 2: Control | Business Impact |
|---|---|---|---|
| Model | GPT / Claude / Gemini (API) | Local LLM via Ollama | 60–80% cost reduction at scale |
| Orchestration | n8n / Make | n8n (unchanged) | No technical debt |
| Knowledge | Prompts with context | RAG on your proprietary archive | Non-commoditised content IP |
| Security | API-level | Fully local | Sensitive content never leaves your infrastructure |
| Cost model | Variable (per token) | Fixed / predictable | Protected from vendor price increases |

**Key insight:** The workflow, editorial output, and quality metrics remain identical between Phase 1 and Phase 2. The only thing that changes is the "brain" powering the drafts.

Start with Phase 1. Migrate to Phase 2 when volume justifies it or when data sovereignty becomes a priority.

---

## Tool Stack Options

### Minimum viable (no code)

| Function | Tool | Cost |
|---|---|---|
| Monitoring | Google Alerts + RSS reader | Free |
| Drafting | ChatGPT / Claude (manual) | $20/month |
| Publishing | CMS native tools | Included |
| Tracking | Google Sheets | Free |

**Time saved:** ~30–40% vs fully manual
**Best for:** Teams just starting out, low content volume

---

### Recommended (some automation)

| Function | Tool | Cost |
|---|---|---|
| Monitoring + orchestration | n8n (self-hosted) | ~$20/month (server) |
| Drafting | GPT-4 / Claude API | Usage-based |
| Transcription | Whisper API | Usage-based |
| Publishing | n8n → CMS API | Included |
| Tracking | Notion database | Free / $10 month |

**Time saved:** ~70–80% vs fully manual
**Best for:** Teams publishing 10+ pieces per month

---

### Full implementation (high volume)

| Function | Tool | Cost |
|---|---|---|
| Monitoring + orchestration | n8n + custom webhooks | Server cost |
| Drafting | RAG system on proprietary archive | Infrastructure cost |
| Transcription + extraction | Whisper + custom prompts | Usage-based |
| Publishing | Fully automated CMS integration | Included |
| Analytics | Metabase or custom dashboard | Open source / hosted |

**Time saved:** ~85–90% vs fully manual
**Best for:** Media organisations, high-volume content operations

---

## What AI Cannot Do (The Human Remains Essential For)

- Source relationships and access to exclusive information
- Judgment on editorial sensitivity and risk
- Understanding of nuance that requires lived industry experience
- Voice and perspective that makes content genuinely differentiated
- Accountability — a named human editor is an E-E-A-T signal

The pipeline amplifies human expertise. It does not replace it.
