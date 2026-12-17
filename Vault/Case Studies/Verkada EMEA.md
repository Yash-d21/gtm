---
tags:
  - gtm-engineering
  - case-study
status: seed
company: Verkada
date: 2026-12-14
---

`Vault/Case Studies/Verkada EMEA.md`

[[Home]]

# Verkada EMEA

Clay's own customer story about Verkada's EMEA team, led in the story by Cody. Source: [Clay, Verkada EMEA](https://www.clay.com/customers/verkada-emea). These are Clay's published figures. They are not an independent audit.

The job was expansion across 28 European countries, where a US data stack was missing local coverage.

## What they changed

Waterfalls in [[Clay]] across what Clay describes as 150+ regional sources, without a separate contract and an engineering ticket for each vendor. The page's headline claim is a 62% better enrichment rate than the large incumbent they had been using.

Email validation was regional. Cody's comparison of four validators showed a 10–20% disagreement. The old flow trusted one vendor, and about 15% of mail that validator had called good still bounced. A stack of regional validators is what they put in front of send. Clay says that removed about 10% of email waste that had been invisible, and that coverage moved from about 50% to over 80%, including thin geographies.

Third-party intent was weak because they could cookie only about 20% of European visitors. They pointed Clay at first-party history instead: old email, Gong transcripts, product use, and losses. "Not now" became a later nurture. "They left the company" was parsed for a referral. A banned competitor became a list of every deal previously lost to that vendor.

## What they say happened

Outbound reply rate doubled on the workflow that used those first-party signals.

## What we take

[[Enrichment Waterfall]] is regional. A validator that is right in one country can be wrong in another. [[Signals]] you already own, calls and old mail and lost deals, can beat a bought intent feed when the bought feed cannot see the visitor. The [[Sending Gate]] is where a 15% false "valid" would have been stopped.

## Links

- [[Clay]]
- [[Enrichment Waterfall]]
- [[Sending Gate]]
- [[Signals]]
- [[Clay GTM]]

## Connected Nodes

### Out

- [[Home]]
- [[Clay]]
- [[Enrichment Waterfall]]
- [[Signals]]
- [[Sending Gate]]
- [[Clay GTM]]

### In

- [[Home]]
- [[Daxko]]
- [[IREV]]
