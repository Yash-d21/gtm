---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/technical-seo-audit.md`

# technical-seo-audit

A useful technical SEO audit proves where discovery, crawling, rendering, indexing, canonicalization, or page experience breaks. It does not produce a hundred-tool checklist with no evidence or promise rankings from passing a score.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

A useful technical SEO audit proves where discovery, crawling, rendering, indexing, canonicalization, or page experience breaks. It does not produce a hundred-tool checklist with no evidence or promise rankings from passing a score.

### 1. Define the audit universe

Build a sample by page type and business value. Record hostname variants, protocols, locales, parameters, staging hosts, and known legacy paths. Do not infer sitewide health from the homepage.

### 2. Test access and response behavior

Check DNS/TLS, redirect chains, final status, HTML response, robots directives, `X-Robots-Tag`, and authentication. Flag soft 404s, redirect loops, mixed canonical targets, and indexable staging pages.

### 3. Trace discovery and crawling

Review `robots.txt`, XML sitemaps, internal links, orphan candidates, pagination, faceted URLs, and rendered link elements. Distinguish blocked crawling from excluded indexing.

### 4. Reconcile indexing and canonical signals

Compare declared canonical, sitemap URL, internal-link target, redirect target, hreflang cluster, and Search Console-selected canonical. Group conflicts by template so fixes address root causes.

### 5. Inspect rendered content and metadata

Compare raw HTML with rendered output for title, description, canonical, headings, primary content, links, and structured data. Note client-side delays or errors that hide decisive content.

### 6. Validate structured data

Check syntax, required properties, visible-content agreement, URL consistency, and feature-specific eligibility. Use the Rich Results Test or equivalent evidence when available.

### 7. Evaluate performance with field-first evidence

Prefer CrUX or Search Console field data; use lab tests for diagnosis. Report LCP, INP, and CLS by template and device. Do not average away a failing 75th percentile.

### 8. Prioritize fixes

Score each issue by affected valuable URLs, severity, confidence, effort, and dependency. Separate blocking indexation defects from enhancements and monitoring work.

### 9. Create verification cases

For every priority fix, define a pre-change failing URL, expected observable result, test method, owner, and post-deploy monitoring window.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[seo-strategy]]
- [[pillar-pages]]
- [[pseo-strategy]]
- [[tracking-plan]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[seo-strategy]]
- [[pillar-pages]]
- [[pseo-strategy]]
- [[tracking-plan]]

### In

- [[Method Index]]
