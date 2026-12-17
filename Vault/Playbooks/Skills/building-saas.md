---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/building-saas.md`

# building-saas

Building a SaaS company is not the same as building a SaaS product. The product

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Building a SaaS company is not the same as building a SaaS product. The product
is one component of a system that includes pricing, distribution, support,
compliance, and operations. This method covers the complete build: from
architecture decisions at $0 to scaling infrastructure at $10M ARR.

### Phase 1: $0-10K MRR — Validation

**Product:**
- Ship the smallest thing that solves one real problem
- No microservices. Monolith or simple backend + frontend
- Host on one provider (Vercel + Supabase, or Railway, or Fly.io)
- Don't build auth, billing, or infrastructure yourself — use Stripe, Clerk, etc.
- Time to first user: days, not months

**Pricing:**
- Start with one plan. Add tiers when customers ask for them
- Price based on value, not cost. If they save $1,000/mo, $100/mo is cheap
- Annual billing discount: 20-30%. Improves cash flow immediately

**GTM:**
- Founder does all selling. No exceptions

### Phase 2: $10-100K MRR — Repeatability

**Product:**
- The product works. Now make it reliable
- Add monitoring (Sentry, Axiom, or equivalent)
- Add backups and disaster recovery
- Start thinking about SOC2 if enterprise customers ask

**Pricing:**
- 2-3 tiers: Starter, Pro, Enterprise
- Usage-based components for high-volume customers
- Raise prices on new customers. Grandfather existing ones

**GTM:**
- Founder still leads sales. Document the playbook
- First marketing hire if founder can't produce content

### Phase 3: $100K-2M ARR — Growth

**Product:**
- Dedicated infrastructure: separate staging/production
- CI/CD pipeline that deploys in minutes, not hours
- API for integrations. Partners will ask for it
- SOC2 Type II if enterprise is 20%+ of revenue

**Team:**
- 2-3 engineers. One can be a contractor initially
- First AE hired (founder closed 10-20 deals personally first)
- Part-time CFO or finance person for metrics and compliance
- Customer success hire when churn exceeds 3%

**GTM:**
- Documented sales playbook. Second AE can follow it

### Phase 4: $2-10M ARR — Scale

**Product:**
- SOC2 Type II complete (or equivalent compliance framework)
- 99.9% uptime SLA. Incident response process documented
- Enterprise features: SSO, RBAC, audit logs, data export

**Team:**
- 5-10 engineers across product areas
- VP Sales or Head of Sales (only after 2 AEs at quota)
- Dedicated finance/ops person
- Customer success team (1 CSM per $500K-1M ARR)

**GTM:**
- Multiple channels running: outbound, inbound, partnerships
- Events and conferences for enterprise pipeline

**Where it fails**

- Overbuilding before validation.
- Free tier without conversion path.
- Hiring VP Sales before $2M ARR.
- Enterprise features too early.
- No unit economics tracking.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[solo-founder-gtm]]
- [[saas-metrics-calculator]]
- [[pricing-strategy]]
- [[sales-team-building]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[solo-founder-gtm]]
- [[saas-metrics-calculator]]
- [[pricing-strategy]]
- [[sales-team-building]]

### In

- [[Method Index]]
- [[co-founder-dynamics]]
- [[engineer-to-founder]]
- [[hiring-contractors]]
- [[investor-updates]]
- [[soc2-compliance]]
- [[yc-ecosystem]]
