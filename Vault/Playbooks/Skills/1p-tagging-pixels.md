---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/1p-tagging-pixels.md`

# 1p-tagging-pixels

Third-party cookies are dead. Apple ITP, Firefox ETP, and Chrome's phase-out

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Third-party cookies are dead. Apple ITP, Firefox ETP, and Chrome's phase-out
have made browser-based tracking unreliable. The future is first-party data
and server-side measurement — data your customers intentionally share with you
that survives ad blockers, cookie restrictions, and platform changes.

This method covers the complete measurement stack: 1P vs 3P strategy, pixel
implementation, UTM architecture, server-side tagging, consent management,
and identity resolution. The output is a privacy-resilient analytics
infrastructure that works when cookies don't.

### Phase 1: Pixel Inventory

Install these four pixels on every page:

**LinkedIn Insight Tag:** Base code in `<head>`, event tracking on conversions.
Identifies company visitors for ABM retargeting even without form fills.

**Meta Pixel (Facebook):** Base code + conversion events. Required for Meta
ads optimization, retargeting, and lookalike audience building.

**Google Ads Conversion Tag:** Via Google Tag Manager or gtag.js. Tracks
ad-driven conversions for bidding optimization.

**TikTok Pixel:** Base code + events. Required for TikTok ads optimization.

Plus: **Google Analytics 4 (GA4)** — your analytics foundation. Event-based
model (not pageview-based). Free, unlimited for most use cases.

### Phase 2: UTM Architecture

Standardize UTM parameters across all campaigns:

| Parameter | Purpose | Example |
|---|---|---|
| `utm_source` | Traffic origin | `linkedin`, `google`, `meta`, `email`, `direct` |
| `utm_medium` | Channel type | `cpc`, `organic`, `email`, `social`, `referral` |
| `utm_campaign` | Specific campaign | `product_demo_q1`, `webinar_feb` |
| `utm_content` | Ad/creative variant | `variant_a`, `video_testimonial` |
| `utm_term` | Keyword (search only) | `cold+email+software` |

**Enforcement:** Single source of truth spreadsheet. Consistent naming. Never
mix `linkedin` and `LinkedIn` and `li`. Pre-built UTM templates for common
campaign types.

### Phase 3: Server-Side Tagging

Move from browser tags to server-side dispatch:

**Benefits:**
- Supports controlled event dispatch for permitted measurement; honor consent choices, opt-outs, and browser privacy controls.
- Improves page speed (fewer browser scripts).
- Data control (filter, enrich, or suppress data before it leaves your server).
- Data minimization controls; server-side collection does not itself establish legal compliance.

**Setup:** Google Tag Manager Server-Side (free, Google-hosted or self-hosted),
Segment Protocols, or custom server endpoint. One server-side container
receives events, dispatches to all platforms.

**Architecture:**

### Phase 4: Consent Management

GDPR (EU): explicit opt-in before tracking. CCPA (California): right to
opt-out. Growing state laws.

**Implementation:** Consent Management Platform (Cookiebot, OneTrust, Termly).
Load tracking scripts only after consent. Block all cookies and pixels until
user accepts. Document data flows for compliance.

**Consent banner best practices:** Clear "Accept All" / "Customize" options.
Don't make rejecting harder than accepting. Don't use dark patterns.

### Phase 5: Identity Resolution

Connect anonymous visitors to known contacts:

- **Reverse-IP lookup:** Identify companies visiting your site (even without
form fills). Tools: Clearbit Reveal / HubSpot Breeze, 6sense, Demandbase,
Leadfeeder, Albacross. **Person-level** deanonymization (RB2B, Warmly) is
higher privacy risk — load `website-visitor-identification` before deploying.
Canonical playbook:
`website-visitor-identification/references/visitor-identification-playbook.md`.
- **First-party cookie matching:** Match returning visitors to previous
sessions. Survives 3P cookie restrictions.
- **Email-based identity:** The strongest identifier. Every form fill, login,
and email click links to a known identity.
- **Cross-device graph:** Link same user across phone, laptop, tablet via

**Where it fails**

- Client-side only.
- No UTM standardization.
- Tracking without consent.
- Pixel duplication.
- 3P dependency without 1P transition.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[attribution]]
- [[paid-advertising]]
- [[gtm-metrics]]
- [[proactive-alerts]]
- [[website-visitor-identification]]
- [[campaign-governance]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[attribution]]
- [[paid-advertising]]
- [[gtm-metrics]]
- [[proactive-alerts]]
- [[website-visitor-identification]]
- [[campaign-governance]]

### In

- [[Method Index]]
- [[event-analytics]]
- [[tracking-plan]]
- [[website-visitor-identification]]
