---
tags:
  - gtm-engineering
  - playbook
  - enrichment
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Enrichment Waterfall.md`

[[Home]]

# Enrichment Waterfall

No single B2B provider covers the whole list. A waterfall tries providers in order and stops when one returns a valid result. This note merges the [[LeadMagic]] [[waterfall-enrichment]] method with the public method from [[Afeez Adebayo]] and the code path in [[Deepline GTM Skills]].

It sits between fit scoring and the [[Sending Gate]] on the [[GTM Engineering Pipeline]].

## Three waterfalls, not one

[[LeadMagic]] separates them. Company, email, and phone use different providers.

| Waterfall | Order cited in the LeadMagic skill | Last resort |
|---|---|---|
| Company | Clay native or Clearbit, then Apollo Company, then ZoomInfo | Claygent |
| Email | LeadMagic Email Finder, then Apollo, then Hunter, then People Data Labs | Claygent |
| Phone | Apollo, then Cognism, then ContactOut, then People Data Labs | — |

[[Afeez GTM Engineering Skills]] adds a rule the LeadMagic order does not replace: measure providers on your own sample, by region, before you lock the order. A provider that is strong in North America can be weak in the UK, DACH, or Africa.

## Ordering rule

Sort by cost per valid result, not by the sticker price of a lookup.

Cost per valid result = price per attempt ÷ hit rate.

A cheap provider with a poor hit rate can cost more per good row than a moderate provider with a high hit rate. The next step runs only when the previous step returned nothing valid and the row still qualifies.

[[LeadMagic]] caps a row at about 5–6 credits per waterfall. Their skill also says a single provider covers roughly 60–75% of contacts, and a tuned multi-provider waterfall reaches roughly 85–92%. Treat those as the skill’s planning figures, then replace them with your own sample.

## Verification statuses

From [[Afeez GTM Engineering Skills]]:

| Status | Default action |
|---|---|
| Valid | Send |
| Catch-all | Small volume, or skip, by written policy |
| Risky or unknown | Hold |
| Invalid | Do not send |

[[martechs GTM Skills]] `email-waterfall` stops at the first verified hit and does not guess address patterns. [[Deepline]] encodes the same cheapest-useful-first routing across its provider list.

## What to record per provider

Hit rate, verified-valid rate, cost per lookup, cost per valid result, and incremental coverage. Drop a provider that adds less than about 5% incremental coverage. Re-test about quarterly. Both figures are from the [[LeadMagic]] [[waterfall-enrichment]] method.

## Where this runs

- [[Clay]] conditional columns
- [[Deepline]] CLI waterfalls
- [[LeadMagic]] Find, then Verify, then Enrich

## Connected Nodes

### Out

- [[Home]]
- [[LeadMagic]]
- [[waterfall-enrichment]]
- [[Afeez Adebayo]]
- [[Deepline GTM Skills]]
- [[Sending Gate]]
- [[GTM Engineering Pipeline]]
- [[Afeez GTM Engineering Skills]]
- [[martechs GTM Skills]]
- [[Deepline]]
- [[Clay]]

### In

- [[Home]]
- [[Authentic]]
- [[Clay GTM]]
- [[Daxko]]
- [[IREV]]
- [[Verkada EMEA]]
- [[Afeez Adebayo]]
- [[Alex MacCaw]]
- [[Pat Spielmann]]
- [[GTM Engineering Pipeline]]
- [[Outbound Economics]]
- [[Scoring]]
- [[Sending Gate]]
- [[Skill Catalog]]
- [[Clay]]
- [[Deepline]]
- [[Eric on camera]]
- [[What the videos said]]
- [[Aero]]
- [[LeadMagic]]
- [[Afeez GTM Engineering Skills]]
- [[Clay Engineer]]
- [[Deepline GTM Skills]]
- [[LeadMagic gtm-skills]]
- [[martechs GTM Skills]]
- [[Omobamidele GTM Engineering Skills]]
- [[api-enrichment]]
- [[build-tam]]
- [[clay-automation]]
- [[clay-engineer]]
- [[clay-table-design]]
- [[clay-toolkit]]
- [[contact-verification]]
- [[data-deduplication-normalisation]]
- [[data-enrichment-strategy]]
- [[data-hygiene-dedupe]]
- [[deepline-gtm]]
- [[email-finding]]
- [[email-waterfall]]
- [[enrichment-waterfalls]]
- [[lead-enrichment]]
- [[leadmagic-bulk-enrichment]]
- [[leadmagic-waterfall]]
- [[linkedin-url-lookup]]
- [[waterfall-enrichment]]
