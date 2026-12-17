---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/website-visitor-identification.md`

# website-visitor-identification

Most B2B sites convert 2–3% of traffic to forms — the rest looks like dark

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most B2B sites convert 2–3% of traffic to forms — the rest looks like dark
traffic. Visitor identification (deanonymization) recovers **company** or
**person** signals from anonymous sessions. The mistake: buying RB2B or 6sense
before deciding identification **level**, running person-level ID on EU traffic
without privacy review, or routing every alert to SDRs without an ICP filter.

This method is the **canonical home** for visitor ID strategy: person vs business
decision tree, vendor comparison (Clearbit/Breeze, RB2B, 6sense, Demandbase,
ZoomInfo WebSights, Leadfeeder/Dealfront, Warmly, Koala, Factors.ai, Albacross),
privacy operational checklist (not legal advice), and GTM workflows from
website visit → MQL or guardrailed outbound trigger.

### Phase 1: Choose Identification Level

Load `references/person-vs-business-identification.md`.

1. Map primary motion: ABM account prioritization → **company**; authenticated
PLG → **person (1P)**; SDR outbound trigger → **person (guardrailed)**.
2. Run privacy go/no-go (`references/visitor-id-privacy-gtm.md`) before person ID.
3. Document decision: level, lawful basis note (counsel confirms), geo scope.

### Phase 2: Vendor Selection

Load `references/visitor-id-vendor-comparison.md` and
`templates/visitor-id-vendor-eval-scorecard.md`.

| Need | Directional pick |
|---|---|
| HubSpot stack | Breeze Intelligence / Clearbit Reveal |
| Enterprise ABM | 6sense OR Demandbase (one) |
| SMB company ID | Leadfeeder/Dealfront or Albacross (EU) |
| Person LinkedIn ID | RB2B (US-primary, privacy review) |
| PLG sales-assist | Koala or Warmly |
| Analytics + firm ID | Factors.ai |

Run 30-day pilot: ICP-qualified rate, false positive sample (n=50), cost per
qualified ID. Register vendor in `gtm-spend-management` → `GTM-Data` class.

### Phase 3: Privacy & Consent (Operational)

Load `references/visitor-id-privacy-gtm.md`.

**Disclaimer:** Not legal advice — involve privacy counsel for person-level ID.

- Update privacy policy disclosures
- Fire visitor ID scripts after consent in EU
- Sign vendor DPA (`vendor-contracts`)
- Wire suppression list to CRM + sequencer
- Document security questionnaire triggers

Cross-links: `references/gtm-data-exchange-playbook.md`,
`references/gtm-security-hygiene-basics.md`,
`references/security-questionnaire-deal-guide.md`

### Phase 4: Build Workflows

Load `references/visitor-identification-playbook.md`.

**Company ID → MQL path:**

**Person ID → outbound trigger (if approved):**

Integrations: CRM account/contact, Slack (`templates/visitor-alert-triage-checklist.md`),
Clay/n8n webhooks, SEP enrollment rules.

### Phase 5: Measurement & Governance

| Metric | Purpose |
|---|---|
| ICP-qualified ID rate | Quality over raw volume |
| Alert → meeting | ROI on person ID |
| False positive rate (sampled) | Vendor renewal input |
| Opt-out / complaint rate | Kill switch for person ID |

Quarterly: stack overlap audit (`revops-tech-stack`), spend review
(`gtm-spend-management`).

**Where it fails**

- Person ID without privacy review.
- No ICP filter.
- Duplicate intent vendors.
- Creepy outbound copy.
- Ignoring opt-outs.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[inbound-triage]]
- [[icp-scoring]]
- [[1p-tagging-pixels]]
- [[revops-tech-stack]]
- [[gtm-spend-management]]
- [[cold-email-strategy]]
- [[lead-enrichment]]
- [[campaign-governance]]
- [[attribution]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[inbound-triage]]
- [[icp-scoring]]
- [[1p-tagging-pixels]]
- [[revops-tech-stack]]
- [[gtm-spend-management]]
- [[cold-email-strategy]]
- [[lead-enrichment]]
- [[campaign-governance]]
- [[attribution]]

### In

- [[Method Index]]
- [[1p-tagging-pixels]]
- [[gtm-spend-management]]
- [[inbound-triage]]
- [[rb2b-outbound-triggers]]
