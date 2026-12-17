---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/aeo-strategy.md`

# aeo-strategy

AI search engines (ChatGPT, Perplexity, Gemini, Claude) are capturing 10-30%

**Library:** [[LeadMagic gtm-skills]]

## How it does it

AI search engines (ChatGPT, Perplexity, Gemini, Claude) are capturing 10-30%
of B2B search traffic. Traditional SEO doesn't optimize for AI answers.
AEO ensures your content is the source AI engines cite when users ask questions
in your domain. This method covers the strategy.

### Phase 1: Understand How AI Search Works

AI search engines:

1. Receive a user query
2. Search the web for relevant sources (often using Bing/Google APIs)
3. Read the top sources
4. Synthesize an answer, citing specific sources
5. Present the answer with citations

Your goal: be the source they cite. This requires being the most authoritative,
clear, and well-structured source on the topic.

### Phase 2: AEO Content Principles

- **Authoritative voice:** Cite specific data, name specific experts, reference
specific studies. AI engines weight named sources higher.
- **Clear structure:** Use H2/H3 headers that mirror the questions people ask.
"What is [X]?" → H2. "How does [X] work?" → H2. "What are the benefits of [X]?" → H2.
- **Concise answers:** Start each section with a 1-2 sentence definitive answer
before expanding. AI engines extract these as the "answer snippet."
- **Source citations:** Link to primary sources (studies, reports, official docs).
AI engines follow citations to verify claims.
- **Entity-rich content:** Mention specific companies, products, people, and
concepts by name. AI engines build knowledge graphs from entities.
- **Schema markup:** FAQ schema, HowTo schema, Article schema. Helps AI engines
parse your content structure.

### Phase 3: Content Formats AI Engines Prefer

- **Definitions:** "What is [X]?" — clear, authoritative definition within 50 words
- **Comparisons:** "[X] vs [Y]" — structured comparison table, clear recommendation
- **How-to guides:** Step-by-step with numbered steps, clear prerequisites
- **Statistics/data:** "2026 [X] benchmarks" — tables, charts, sourced data
- **Listicles:** "Top 10 [X] tools" — numbered list with structured descriptions
- **FAQ pages:** Question-answer format, grouped by topic

### Phase 4: Technical AEO

- **Indexability:** AI engines can't cite content they can't crawl. Ensure
your content is publicly accessible (no paywalls, no login walls).
- **Page speed:** AI engines time out on slow pages. Core Web Vitals passing.
- **Structured data:** Implement FAQ, HowTo, Article, and Organization schema.
- **RSS/API feeds:** Make content available via RSS and API for direct ingestion.
- **LLMs.txt:** Create an llms.txt file at your root domain listing your key
content pages with descriptions (emerging standard for AI crawlability).

### Phase 5: Measurement

- **AI citation tracking:** Monitor whether your content is cited in AI answers.
Tools are emerging for this; currently manual sampling works.
- **Brand mentions in AI:** Track whether your brand appears in AI answers vs
competitors.
- **AI-referred traffic:** Check referrer headers for AI search engines.
- **Correlation with traditional SEO:** AEO optimization almost always improves
traditional SEO rankings too.

**Where it fails**

- Writing for search engines, not humans.
- Publishing and praying.
- Ignoring content freshness.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]

### In

- [[Method Index]]
- [[seo-strategy]]
