---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/sales-enablement.md`

# sales-enablement

Sales enablement materials are tools, not documents. If a rep can't find the

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Sales enablement materials are tools, not documents. If a rep can't find the
right asset in 30 seconds during a call, it might as well not exist. The best
enablement is concise, persona-specific, and structured for rapid access.

This method coordinates the creation of a complete sales enablement package:
pitch deck, one-pagers per persona, objection handling docs, demo scripts,
and a GTM playbook aligned to the sales process defined in `pipeline-management`.

Load `pipeline-management` first if no stage definitions exist — enablement
assets must map to specific stages (Goal, Actions, Exit Criteria) and SPICED
fields, not float as disconnected PDFs.

### Phase 1: Asset Inventory

Determine what's needed:

| Asset | Audience | Purpose | Priority |
|---|---|---|---|
| Pitch Deck (10-15 slides) | Prospects, demos | Present value, drive to next step | Highest |
| One-Pagers (per persona) | Champions, post-meeting | Enable internal selling | High |
| Battlecards (per competitor) | Reps in competitive deals | Win competitive situations | High |
| Objection Handling Doc | Reps on every call | Handle pushback confidently | High |
| Demo Script | Reps running demos | Consistent, compelling demos | High |
| ROI Calculator | Economic buyers, CFOs | Quantify value | Medium |
| Case Studies (sales format) | Late-stage prospects | Prove results | Medium |
| Sales Playbook | All reps, onboarding | Central reference for everything | Medium |

### Phase 2: Asset Creation by Persona

Every asset should be persona-aware. A deck for a CTO has different content,
examples, and proof points than one for a VP of Sales.

| Persona | Key Concerns | Relevant Proof | Deck Focus |
|---|---|---|---|
| CTO / VP Eng | Integration, security, scalability | Technical case study, architecture diagram | Technical depth |
| VP Sales / CRO | Revenue impact, ramp time, adoption | Revenue metrics, rep productivity data | Business impact |
| CEO / Founder | Strategic, defensible growth | Market positioning, competitive moat | Vision + outcomes |
| Champion (internal) | Easy to sell internally, safe choice | One-pager, internal memo template | Enablement |

### Phase 3: GTM Playbook Structure (WbD-Aligned)

The playbook mirrors `pipeline-management` stage definitions. Structure by stage:

| Playbook Section | Maps To | Contents |
|---|---|---|
| ICP & Personas | Pre-Target | Who we sell to, disqualifiers |
| Stage 1–2: Target & Connect | Target, Connect | Outreach templates, Situation questions |
| Stage 3: Discovery | Discovery | SPICED question bank, Impact quantification |
| Stage 4: Solution | Solution | Demo scripts per persona, Champion development |
| Stage 5–6: Proposal & Negotiate | Proposal, Negotiation | Pricing talk track, Andy Whyte MEDDICC scorecard (0/1/2), Champion test card |
| Objection Handling | All stages | Top objections by stage, not generic list |
| Competitive Positioning | Solution onward | Battlecards with talk tracks |
| Handoff to CS | Closed Won | AE → CS package template (SPICED summary) |
| CRM Quick Reference | All stages | Stage names, exit criteria fields, conversion targets |

**Where it fails**

- One deck for everyone.
- Feature dumps as decks.
- No talk tracks in battlecards.
- Assets nobody can find.
- Static assets.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[pipeline-management]]
- [[pitch-deck-builder]]
- [[one-pager-builder]]
- [[battlecard-builder]]
- [[demo-scripts]]
- [[objection-handling]]
- [[meeting-prep]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[pipeline-management]]
- [[pitch-deck-builder]]
- [[one-pager-builder]]
- [[battlecard-builder]]
- [[demo-scripts]]
- [[objection-handling]]
- [[meeting-prep]]

### In

- [[Method Index]]
- [[battlecard-builder]]
- [[case-study-builder]]
- [[conference-strategy]]
- [[demo-scripts]]
- [[field-marketing]]
- [[founder-sales]]
- [[inbound-triage]]
- [[integration-partnerships]]
- [[launch-planning]]
- [[one-pager-builder]]
- [[partnership-strategy]]
- [[pipeline-management]]
- [[pitch-deck-builder]]
- [[pricing-psychology]]
- [[revenue-team-onboarding]]
- [[roi-calculator]]
- [[sales-coaching]]
- [[sales-team-building]]
- [[using-gtm-skills]]
- [[webinar-strategy]]
