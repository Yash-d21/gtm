---
tags:
  - gtm-engineering
  - skill
status: seed
company:
date: 2026-12-14
---

`Vault/Playbooks/Skills/enrichment-waterfalls.md`

# enrichment-waterfalls

Benchmark providers on your own sample, by region, and order them by cost per valid result.

**Library:** [[Afeez GTM Engineering Skills]]

## How it does it

Operating rules from the published skill page:

1. Define success per field. For email: verified, matched to the right person and company, and not catch-all unless policy allows it.
2. Benchmark each provider on the same sample. Record match rate, verified-valid rate, cost per lookup, and cost per valid result, by region.
3. Order by cost per valid result inside each region.
4. Each step runs only if earlier steps returned nothing valid and the row still qualifies.
5. Verify every email. Mark valid, catch-all, risky, or invalid.
6. Write a confidence field from provider, verification, and match.
7. Use a different order where a region behaves differently.
8. Watch match rate, verified rate, bounce rate, and cost per valid result. Re-test providers on a quarterly cadence.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[Afeez GTM Engineering Skills]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]

## Connected Nodes

### Out

- [[Afeez GTM Engineering Skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]

### In

- [[Skill Catalog]]
