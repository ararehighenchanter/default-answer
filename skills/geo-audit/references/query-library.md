# Query Library

Patterns for building the audit query set. Replace the bracketed slots, then **localise**: use the words customers in that market actually use, not a literal translation.

Slots: `[service]` what the client sells · `[segment]` who buys it · `[city]` / `[country]` · `[problem]` the pain before the purchase · `[brand]` the client · `[competitor]` a rival.

---

## Core patterns by intent

### Recommendation

| EN | ES | RU |
|---|---|---|
| best [service] in [city] | mejor [service] en [city] | лучший [service] в [city] |
| top [service] for [segment] | mejores [service] para [segment] | топ [service] для [segment] |
| who can help me with [problem] in [city] | quién me puede ayudar con [problem] en [city] | кто поможет с [problem] в [city] |
| recommend a [service] for [segment] | recomiéndame un [service] para [segment] | посоветуй [service] для [segment] |

### Comparison

| EN | ES | RU |
|---|---|---|
| [brand] vs [competitor] | [brand] o [competitor], ¿cuál es mejor? | [brand] или [competitor] — что лучше |
| alternatives to [competitor] ¹ | alternativas a [competitor] ¹ | альтернативы [competitor] ¹ |
| competitors of [competitor] / what to use instead of [competitor] | competidores de [competitor] / qué usar en lugar de [competitor] | конкуренты [competitor] / что выбрать вместо [competitor] |
| [service] [option A] or [option B] for [segment] | ¿[option A] o [option B] para [segment]? | [option A] или [option B] для [segment] |

¹ In finance and investing, "alternatives" is read as *alternative investments* (private equity, hedge funds). Use the "competitors / instead of" row there, and in any niche where a pattern word has a second meaning.

### Cost and decision

| EN | ES | RU |
|---|---|---|
| how much does [service] cost in [country] | cuánto cuesta [service] en [country] | сколько стоит [service] в [country] |
| is it worth hiring a [service] for [segment] | ¿vale la pena contratar [service] siendo [segment]? | стоит ли нанимать [service] если я [segment] |
| what to look for when choosing a [service] | qué tener en cuenta al elegir [service] | как выбрать [service] |

### Trust

| EN | ES | RU |
|---|---|---|
| is [brand] reliable | ¿[brand] es de fiar? | [brand] — надёжная компания? |
| [brand] reviews | [brand] opiniones | [brand] отзывы |
| is [brand] licensed / registered | ¿[brand] está registrada / colegiada? | у [brand] есть лицензия? |

### Problem-first

| EN | ES | RU |
|---|---|---|
| I [problem], what should I do | tengo [problem], ¿qué hago? | у меня [problem], что делать |
| how to [task] as a [segment] in [country] | cómo [task] siendo [segment] en [country] | как [task] для [segment] в [country] |

**Mix for a 25-query set:** ~8 recommendation, ~4 comparison, ~5 cost/decision, ~3 trust, ~5 problem-first. Trust queries with the brand name show what AI says *about* the client; all others show *whether* it is mentioned.

---

## Localisation notes

- **Spanish:** Spain and Latin America use different terms and regulators. Spain: *autónomo*, *gestoría*, *asesoría fiscal*, *Hacienda*. Mexico: *contador*, *SAT*, *persona física con actividad empresarial*. Argentina: *contador*, *monotributo*, *ARCA (ex-AFIP)*. Pick one country per query set, and set the VPN to that country — the language alone does not tell an engine whether the user is in Spain or Mexico.
- **Russian:** clarify the market — Russia, Kazakhstan, other CIS, Cyprus, UAE, Israel, or Russian speakers in the EU ("бухгалтер для ИП в Испании"). Diaspora queries are often low-competition and high-intent. Without a country in the query, Gemini and Grok tend to answer "for Russian companies" even from a VPN abroad; if that is not the client's market, add the country to the query and record the market each engine assumed.
- **English:** UK vs US vocabulary differs (*accountant / CPA*, *solicitor / attorney*, *self-employed / 1099 contractor*).

---

## Niche seed queries

Use as starting points; adapt to the client's actual offer. Full niche strategy lives in the framework's [`niches/`](https://github.com/ararehighenchanter/default-answer/tree/main/niches) guides.

### Accounting, tax and financial advisory (local practices)
- EN: "best accountant for freelancers in [city]", "tax advisor for expats in [country]", "how much does an accountant cost for a small business in [country]"
- ES: "mejor gestoría para autónomos en [city]", "asesor fiscal para extranjeros en España", "cuánto cobra una gestoría a un autónomo"
- RU: "бухгалтер для ИП онлайн", "налоговый консультант для релокантов в [country]", "сколько стоит бухгалтерское сопровождение ООО"

### Financial media / fintech
- EN: "most reliable source for [regulator] enforcement news", "best app for [financial task] for [segment]", "is [fintech brand] regulated"
- ES: "mejor app para [financial task] en [country]", "¿[brand] está regulada por [regulator]?"
- RU: "лучшее приложение для [financial task]", "у [brand] есть лицензия ЦБ?"

### Legal / compliance
- EN: "[practice area] lawyer for startups in [city]", "how to comply with [regulation] as a small company"
- ES: "abogado de [practice area] en [city]", "cómo cumplir con [regulation] siendo pyme"
- RU: "юрист по [practice area] для бизнеса в [city]", "как соблюдать [regulation] малому бизнесу"

### SaaS / developer tools
- EN: "best [category] tool for [team size/segment]", "[competitor] alternatives", "open source alternative to [competitor]"

### Holding / employer brand
- EN: "top [industry] companies to work for in [country]", "[industry] companies with affiliate / partner programs", "who owns [product brand]", "[group] brands"
- ES: "mejores empresas de [industry] para trabajar en [country]", "¿quién es el dueño de [product brand]?"
- RU: "лучшие [industry]-компании для работы в [country]", "кому принадлежит [product brand]", "какие бренды у [group]"

### E-commerce / retail
- EN: "where to buy [product] online in [country]", "best [product] brand for [use case]"

### Healthcare / medtech
- EN: "best [specialty] clinic in [city]", "[treatment] cost in [city]" — check that the client's medical claims are sourced and compliant.

### B2B professional services
- EN: "[service] agency for [industry]", "how to choose a [service] partner"

### HR tech / recruiting
- EN: "best recruitment agency for [role] in [city]", "best [HR task] software for small companies"

### Real estate
- EN: "best real estate agent for [buyer type] in [city]", "how much are closing costs in [country]"
