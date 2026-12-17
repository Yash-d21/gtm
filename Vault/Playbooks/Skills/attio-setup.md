---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/attio-setup.md`

# attio-setup

Attio objects and workflows.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Attio is the modern programmable CRM. Unlike HubSpot (unified suite) or
Salesforce (enterprise customizability), Attio is built for teams that want
a CRM that works like a database — flexible objects, real-time collaboration,
and API-first architecture. Best for startups and growth-stage B2B SaaS that
find HubSpot too rigid and Salesforce too heavy.

### Phase 1: Object Model

Attio is object-based. Standard: Companies, People, Deals. Custom objects
for anything: Subscriptions, Customer Success Plans, Partner relationships.

**Contacts vs leads:** No Lead object and no conversion step. Inbound → Person
with `status=inbound`; SDR list filters the queue; qualified → create Deal.
See **crm-toolkit** → contacts-vs-leads reference.

**Key difference vs Salesforce:** No rigid Lead→Account→Contact hierarchy.
Everything is a flat object that can be linked. A Person can belong to multiple
Companies. A Deal can involve multiple People.

### Phase 2: Lists and Views

Lists are Attio's killer feature. Create dynamic lists based on any attribute:
"Companies in my ICP with no open deals," "Deals stalled >14 days," "Contacts
with unverified emails."

Views: kanban, table, timeline, list. Each view filters a list. Share views
with the team. Save frequently-used views.

### Phase 3: Workflows

Attio's automation engine. Triggers: record created/updated/deleted, list
membership changed, date reached. Actions: update record, create task, send
Slack notification, call webhook.

Key workflows:
- New deal created → assign rep, create onboarding task
- Deal stalled >14 days → Slack alert to manager
- Company added to ICP list → auto-enrich via webhook
- Contact email unverified → flag for verification

### Phase 4: Enrichment Integration

Attio's API-first design makes enrichment integration clean:
- Webhook on record create → external enrichment → write back to Attio
- Scheduled list-based enrichment: "enrich all companies added this week"
- Real-time enrichment via Zapier/Make triggers

### Phase 5: Collaboration

Attio's real-time collaboration: multiple team members editing the same
record simultaneously. Notes, comments, mentions. Slack integration for
notifications on deal changes, new assignments, and stalled deals.

**Where it fails**

- Over-building objects.
- No lists.
- HubSpot migration without cleanup.
- API-first without API use.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Attio]]
- [[crm-integration]]
- [[hubspot-setup]]
- [[salesforce-setup]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Attio]]
- [[crm-integration]]
- [[hubspot-setup]]
- [[salesforce-setup]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[crm-integration]]
- [[crm-toolkit]]
- [[headless-support]]
- [[hubspot-setup]]
- [[salesforce-setup]]
