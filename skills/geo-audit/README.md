# geo-audit — AI Search Visibility Audit Skill

An agent skill that audits how visible a business is in AI-generated answers — the client picks the engines from ChatGPT, Perplexity, Grok, Claude, Google AI Overviews / AI Mode, Gemini and Copilot — and writes a scored report with a prioritised fix plan. English, Spanish and Russian.

Built on the [default-answer SEO × GEO framework](https://github.com/ararehighenchanter/default-answer).

## What you get

- A confirmed company card (legal entities, official domains, namesakes) so answers about a different company are not counted
- A customer-style query set (20–30 queries) for the business's niche and market
- An answer log of what AI assistants actually say, per engine, and which competitors they recommend — with times, sources and share links or screenshots, so the client can check and re-run every result
- The **tone** of every mention (recommends / neutral / warns): a brand named only as a warning — e.g. on a regulator's alert list — is reported as a risk, not counted as presence
- Results **per language and market**: VPN set to the client's market, the country each engine actually assumed, and local re-runs for regulated markets to surface local rules and local arguments against the brand
- A **source map**: the sites each engine cites, the core sources shared by most engines, the main local directories and media, whether the brand is on them, and competitors' pages about the brand
- A list of claims the assistants make about the brand, marked confirmed / contradicted / unverified — negatives checked first — and a **Negatives and risks** section in the report
- On-site and off-site checks: AI crawler access, entity data, citability, trust signals, listings, and the brand's **Businesses in ChatGPT** listing
- A 100-point score across six dimensions, with a band from *Invisible* to *Default answer*
- A **comparison with the previous audit**, if there was one: what changed, which recommendations were done, compared like for like
- A one-page 90-day improvement strategy: goal, which queries to win and which to skip, the core message, three directions, engine focus, milestones and risks
- An action plan grouped into this week / this month / this quarter, linked to the strategy and the framework's methods

## Data modes

The skill uses the best data source your agent has, and labels it in the report:

| Mode | Needs | Accuracy |
|---|---|---|
| **Live** | A tool, MCP server or API that returns real AI-engine answers (OpenAI, Perplexity Sonar, xAI, Anthropic, Gemini, Google AI Overviews data) | Highest |
| **Proxy** | Web search only | Estimated — shows the sources AI engines draw on; the total is given as a ±10-point range and cannot see the tone of answers |
| **Manual** | Nothing; you paste answers from the engines | High, takes ~20 minutes |

For the on-site checks, a shell with `curl` lets the skill read raw HTML (schema, meta robots, `hreflang`). Without it, those checks are reported as "not checked" and the score is marked accordingly.

Two depths: a **full audit** (20–30 queries) and a **quick check** (8–12 queries) — handy as a free sample for a prospect.

## Install

**Claude Code** — copy the `geo-audit` folder to one of:

- `~/.claude/skills/geo-audit/` — available in all your projects
- `.claude/skills/geo-audit/` inside a project — available in that project only

**Other agents** that support the Agent Skills format (`SKILL.md` with frontmatter): place the folder in that agent's skills directory — check its documentation for the path.

## Use

Ask your agent, for example:

> Run a GEO audit for acme-tax.es — tax advisory for freelancers in Valencia, in Spanish and English.

> ¿Por qué ChatGPT no recomienda mi gestoría? Haz una auditoría GEO de mi web.

> Сделай GEO-аудит сайта моей бухгалтерской компании, рынок — русскоязычные ИП в Испании.

## Files

```
geo-audit/
├── SKILL.md                      ← Workflow the agent follows
├── references/
│   ├── engines.md                ← The 7 engines: how they answer, how to collect
│   ├── query-library.md          ← EN / ES / RU query patterns + niche seeds
│   ├── site-checks.md            ← On-site and off-site checklist
│   ├── scoring-rubric.md         ← 100-point scoring model
│   └── fix-playbook.md           ← Finding → action → framework chapter
└── templates/
    ├── audit-report.md           ← Report structure
    └── answer-log.md             ← Answer log and evidence appendix
```

## Limits

AI answers change by engine, date, location and phrasing, so every report is a dated snapshot. The skill never invents answers or promises placement; it measures, explains and recommends.

## License

[CC BY 4.0](../../LICENSE), same as the framework.
