---
tags:
  - gtm-engineering
  - playbook
status: seed
company:
date: 2026-12-14
---

`Vault/Playbooks/GTM Engineering Pipeline.md`

[[Home]]

# GTM Engineering Pipeline

The operating order behind [[Clay]], [[n8n]], [[Deepline]], [[Instantly]], and [[Smartlead]]. The libraries in [[Skill Catalog]] disagree on vendors. They run this same sequence.

```mermaid
graph TD
    A[Context] --> B[Fit score]
    B --> C[Three waterfalls]
    C --> D[Verify]
    D --> E[Sending gate]
    E --> F[Sequencer]
    F --> G[Measure and reorder]
```

## 1. Context before columns

Write what you sell, who buys, proof, tone, and banned claims. Later skills read that file. [[Agent Skills]] are explicit: missing facts stay “not found.” Guesses get labeled.

## 2. Fit before spend

Score accounts on firmographics, tech, and timing, checked against won and lost deals. Drop the row before any paid lookup. [[Clay Engineer]] calls this “gates before credits.”

[[Clay]] keeps a company table (one row per domain) and a person table (one row per contact, joined on domain) so the same company is not enriched once per employee. Source: the [[LeadMagic]] [[clay-automation]] method.

## 3. Three waterfalls

Company data, work email, and phone use different providers. Details live in [[Enrichment Waterfall]].

## 4. Verify, then the sending gate

Every found email is marked valid, catch-all, risky, or invalid. A formula column has to be true before [[Instantly]], HeyReach, [[HubSpot]], or a CRM create is allowed to run. See [[Sending Gate]].

[[Clay]] routes. The CRM holds the record. A status such as pending, enriched, verified, exported keeps half-finished rows out of sequences.

## 5. Constrained AI copy

Research prompts must cite a source URL, refuse invented facts, and fall back to a plain line when the signal is missing. Use them for the slice structured providers miss.

## 6. Infrastructure before volume

Separate sending domains, SPF, DKIM, DMARC, warmup, and mailbox rotation. [[Instantly Skills]] refuses a cold domain, keeps the campaign in draft, and will not skip verification.

## 7. QA, then measure, then reorder

Check a sample, often 10 to 50 rows, against a written spec before a full run. Track match rate, verified rate, bounce rate, and cost per valid result. Re-test provider order about quarterly.

## Rollout

[[Eric Nowoslawski]]’s crawl-walk-run, as encoded in the [[LeadMagic]] Clay skill:

1. Crawl. A handful of manual campaigns.
2. Walk. A reviewed prompt on the first 50 outputs.
3. Run. Automation into the sequencer.

[[Jen Igartua]] (Go Nimbly) is the maturity check cited beside that rollout: data before AI. [[Pat Spielmann]] is the verify-before-send check on the way into the sequencer.

## Default skill chain

From the [[using-gtm-skills]] router:

`gtm-context-bootstrap` → `icp-scoring` → `lead-enrichment` → `cold-email-strategy` → `email-deliverability` → `campaign-analytics`

One skill owns the deliverable. The others only feed it. Full list: [[Skill Catalog]].

## Connected Nodes

### Out

- [[Home]]
- [[Clay]]
- [[n8n]]
- [[Deepline]]
- [[Instantly]]
- [[Smartlead]]
- [[Skill Catalog]]
- [[Agent Skills]]
- [[Clay Engineer]]
- [[LeadMagic]]
- [[clay-automation]]
- [[Enrichment Waterfall]]
- [[HubSpot]]
- [[Sending Gate]]
- [[Instantly Skills]]
- [[Eric Nowoslawski]]
- [[Jen Igartua]]
- [[Pat Spielmann]]
- [[using-gtm-skills]]

### In

- [[Home]]
- [[Revenue Architecture]]
- [[Campaign Index]]
- [[Eric Nowoslawski]]
- [[Jacco van der Kooij]]
- [[Jen Igartua]]
- [[Pat Spielmann]]
- [[Agent Skills]]
- [[Enrichment Waterfall]]
- [[Sending Gate]]
- [[Skill Catalog]]
- [[What we are missing]]
- [[Attio]]
- [[Clay]]
- [[Deepline]]
- [[HubSpot]]
- [[Instantly]]
- [[n8n]]
- [[Salesforce]]
- [[Smartlead]]
- [[LeadMagic]]
- [[Afeez GTM Engineering Skills]]
- [[Agent GTM Skills]]
- [[Clay Engineer]]
- [[Deepline GTM Skills]]
- [[Instantly Skills]]
- [[LeadMagic gtm-skills]]
- [[martechs GTM Skills]]
- [[Omobamidele GTM Engineering Skills]]
- [[Sahin GTM Skills]]
- [[1p-tagging-pixels]]
- [[a-b-testing]]
- [[abm-1-to-1]]
- [[abm-1-to-few]]
- [[abm-1-to-many]]
- [[abm-strategy]]
- [[account-selection]]
- [[ad-creative-strategy]]
- [[advisor-recruitment]]
- [[aeo-strategy]]
- [[agent-guardrails]]
- [[ai-content-creation]]
- [[ai-copy-columns]]
- [[ai-prompts-toolkit]]
- [[ai-sdr-setup]]
- [[ai-video-creation]]
- [[analytics-toolkit]]
- [[api-enrichment]]
- [[attio-setup]]
- [[attribution]]
- [[battlecard-builder]]
- [[board-meeting-prep]]
- [[brand-kit]]
- [[build-tam]]
- [[building-saas]]
- [[business-insurance]]
- [[buyer-indecision]]
- [[buyer-psychology]]
- [[campaign-analytics]]
- [[campaign-governance]]
- [[campaign-qa-preflight]]
- [[case-study-builder]]
- [[churn-prediction]]
- [[churn-prevention]]
- [[citation-harvesting]]
- [[clay-automation]]
- [[clay-engineer]]
- [[clay-loops-toolkit]]
- [[clay-playbooks]]
- [[clay-table-design]]
- [[clay-to-deepline]]
- [[clay-toolkit]]
- [[co-founder-dynamics]]
- [[co-marketing]]
- [[cold-calling]]
- [[cold-email-copywriting]]
- [[cold-email-strategy]]
- [[competitive-intel]]
- [[conference-strategy]]
- [[contact-verification]]
- [[content-distribution]]
- [[content-led-growth]]
- [[content-marketing]]
- [[content-syndication]]
- [[copywriting]]
- [[crm-integration]]
- [[crm-sync-routing]]
- [[crm-toolkit]]
- [[cs-analytics-dashboards]]
- [[cs-playbooks]]
- [[customer-marketing]]
- [[customer-onboarding]]
- [[customer-research]]
- [[data-deduplication-normalisation]]
- [[data-enrichment-strategy]]
- [[data-hygiene-dedupe]]
- [[data-privacy-compliance]]
- [[deal-desk]]
- [[deepline-gtm]]
- [[deliverability-monitoring]]
- [[demo-scripts]]
- [[design-system-gtm]]
- [[developer-gtm]]
- [[domain-infrastructure]]
- [[earnings-signal-play]]
- [[email-deliverability]]
- [[email-finding]]
- [[email-gateway-detection]]
- [[email-waterfall]]
- [[employment-compliance]]
- [[engineer-to-founder]]
- [[enrichment-waterfalls]]
- [[equity-management]]
- [[event-analytics]]
- [[event-driven-outreach]]
- [[events-planning]]
- [[executive-compensation]]
- [[exiting-company]]
- [[expansion-selling]]
- [[faq-seo]]
- [[field-marketing]]
- [[financial-modeling]]
- [[first-hires-playbook]]
- [[founder-brand]]
- [[founder-comp-playbook]]
- [[founder-sales]]
- [[freemium-optimization]]
- [[funding-signal-play]]
- [[fundraising-strategy]]
- [[graphic-design-gtm]]
- [[growth-experimentation]]
- [[growth-hacking-tactics]]
- [[gtm-context-bootstrap]]
- [[gtm-context]]
- [[gtm-cost-control]]
- [[gtm-engineering-audit]]
- [[gtm-engineering]]
- [[gtm-infra]]
- [[gtm-leadership]]
- [[gtm-metrics]]
- [[gtm-operations]]
- [[gtm-recruiting]]
- [[gtm-reporting]]
- [[gtm-role-descriptions]]
- [[gtm-spend-management]]
- [[gtm-system-architecture]]
- [[gtm-tool-cost-model]]
- [[gtm-workflow-documentation]]
- [[gtm-workflow-qa]]
- [[headless-support]]
- [[hiring-agencies]]
- [[hiring-by-role]]
- [[hiring-contractors]]
- [[hiring-signal-play]]
- [[hubspot-sequences]]
- [[hubspot-setup]]
- [[hyperframes-animation]]
- [[hyperframes-audio]]
- [[hyperframes-cli]]
- [[hyperframes-core]]
- [[hyperframes-creative]]
- [[hyperframes-keyframes]]
- [[hyperframes-registry]]
- [[hyperframes-studio]]
- [[hyperframes]]
- [[icp-scoring]]
- [[icp-targeting-tiers]]
- [[inbound-triage]]
- [[inbox-setup]]
- [[instantly-gtm]]
- [[instantly-sequences]]
- [[integration-partnerships]]
- [[investor-updates]]
- [[job-change-play]]
- [[job-posting-strategy]]
- [[landing-page-copy]]
- [[landing-pages]]
- [[launch-planning]]
- [[lead-enrichment]]
- [[lead-finding]]
- [[lead-magnets]]
- [[leadmagic-bulk-enrichment]]
- [[leadmagic-cli]]
- [[leadmagic-integrations]]
- [[leadmagic-job-change]]
- [[leadmagic-mcp]]
- [[leadmagic-toolkit]]
- [[leadmagic-waterfall]]
- [[legal-for-founders]]
- [[lemlist-setup]]
- [[lifecycle-drips]]
- [[linkedin-algorithm]]
- [[linkedin-live-strategy]]
- [[linkedin-url-lookup]]
- [[list-building]]
- [[list-expander]]
- [[marketing-strategy]]
- [[mcp-setup]]
- [[media-use]]
- [[meeting-prep]]
- [[mql-nurture]]
- [[multi-channel-outreach]]
- [[multi-thread-orchestration]]
- [[n8n-automation]]
- [[n8n-toolkit]]
- [[niche-signal-discovery]]
- [[objection-handling]]
- [[onboarding-sequences]]
- [[one-pager-builder]]
- [[outreach-sequences]]
- [[paid-advertising]]
- [[paid-social-strategy]]
- [[partner-programs]]
- [[partnership-strategy]]
- [[pillar-pages]]
- [[pipeline-management]]
- [[pitch-deck-builder]]
- [[plg-strategy]]
- [[podcast-gtm]]
- [[positioning-messaging]]
- [[pricing-psychology]]
- [[pricing-strategy]]
- [[proactive-alerts]]
- [[product-launch-play]]
- [[pseo-strategy]]
- [[qbr-planning]]
- [[rb2b-outbound-triggers]]
- [[re-engagement]]
- [[referral-programs]]
- [[reply-handling]]
- [[revenue-forecasting]]
- [[revenue-team-onboarding]]
- [[review-platforms]]
- [[revops-tech-stack]]
- [[roi-calculator]]
- [[saas-metrics-calculator]]
- [[saas-outcomes]]
- [[sales-coaching]]
- [[sales-enablement]]
- [[sales-navigator-prospecting]]
- [[sales-team-building]]
- [[salesforce-setup]]
- [[salesloft-cadences]]
- [[security-assessments]]
- [[sending-platforms]]
- [[seo-strategy]]
- [[sequencing-toolkit]]
- [[signal-based-outbound]]
- [[signal-scoring]]
- [[skills-lock]]
- [[sla-management]]
- [[smartlead-workflows]]
- [[soc2-compliance]]
- [[social-intent-monitoring]]
- [[social-media-strategy]]
- [[social-selling]]
- [[solo-founder-gtm]]
- [[startup-communities]]
- [[strategic-gifting]]
- [[support-tool-stack]]
- [[support-toolkit]]
- [[tam-sizer]]
- [[team-management]]
- [[technical-seo-audit]]
- [[tool-selection-stack]]
- [[tracking-plan]]
- [[transparency-selling]]
- [[ui-ux-gtm]]
- [[using-gtm-skills]]
- [[v0-lander]]
- [[vc-outreach]]
- [[vendor-contracts]]
- [[vibe-coding]]
- [[vibe-marketing]]
- [[warmup-and-rotation]]
- [[waterfall-enrichment]]
- [[webinar-strategy]]
- [[website-visitor-identification]]
- [[win-loss-analysis]]
- [[yc-ecosystem]]
