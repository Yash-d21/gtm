---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/headless-support.md`

# headless-support

Every support ticket costs $15-50 in human time. Deflecting 40% of tickets

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Every support ticket costs $15-50 in human time. Deflecting 40% of tickets
with self-serve and AI agents isn't just cost savings — it's better customer
experience. Customers want answers in seconds, not hours. The mistake: thinking
"headless support" means "no support." It means "answers without waiting." This
skill covers AI agent deployment, knowledge base architecture, ticket deflection
strategy, and the metrics to prove headless support works.

**BYOAI / headless stack:** Technical teams often pair **Attio** (programmable CRM)
with **Plain** (API-first support + native MCP) and connect **Cursor / Claude Code**
instead of vendor AI (Fin, Zendesk AI). Load `references/byoai-headless-stack.md`
for integration map, MCP setup, and when to choose Plain vs Intercom.

### Phase 1: Knowledge Base Architecture

**The foundation of headless support.** AI agents are only as good as the
content they're trained on.

**Article architecture (30-50 articles minimum for effective deflection):**

| Category | Articles | Examples |
|---|---|---|
| Getting Started | 5-10 | Account setup, team invites, first campaign |
| Core Features | 15-20 | Step-by-step guides for every major feature |
| Billing & Account | 5-8 | Plans, invoices, upgrade/downgrade, cancel |
| Troubleshooting | 10-15 | Common errors, workarounds, fixes |
| Integrations | 5-10 | Setup guides for each integration |
| Best Practices | 5-8 | Pro tips, workflows, customer examples |
| FAQ | 10-15 | Short answers to most common questions |

### Phase 2: AI Agent Deployment

**Path A — Vendor AI (Intercom Fin, Zendesk AI):** Train on help center, configure
persona and escalation in-platform. Best when CS team lives in one UI.

**Path B — BYOAI (Plain + MCP):** Plain as support infrastructure; your agent
(Cursor, Claude Code, Codex) connects via Plain MCP (`https://mcp.plain.com/mcp`).
Agent reads threads and help center, drafts with `addGeneratedReply`, human approves
before `replyToThread`. Load `references/byoai-headless-stack.md` and `mcp-setup`
for tool scope and write gates. Best for dev-tool products and Attio-style composable stacks.

**Pre-deployment checklist (both paths):**
- [ ] 30+ help center articles published (minimum for effective AI)
- [ ] 100+ past tickets reviewed to identify top deflection opportunities
- [ ] AI persona defined: "Friendly, expert, concise. Uses customer's name. Admits when it can't answer."
- [ ] Escalation path designed: what triggers handoff to human?

### Phase 3: In-Product Self-Serve

**Contextual help (Level 0 — before they search):**

| Surface | Method | Example |
|---|---|---|
| Empty states | Explain what goes here + link to setup guide | "No campaigns yet. Start your first →" |
| Hover tooltips | 1-sentence explanation of each field | "Bounce rate: % of emails that couldn't be delivered" |
| Feature announcement | In-app modal with 3-step walkthrough | "New: Auto-rotate mailboxes. Here's how →" |
| Error messages | What happened + how to fix + link to article | "Domain not verified. 2-min fix →" |
| Setup wizard | Step-by-step onboarding flow | 1. Connect inbox 2. Add team 3. Send first campaign |

**Principle:** Answer the question BEFORE they ask it. Every place a customer
could get stuck, put the answer. This is the highest-ROI deflection — it
costs nothing and prevents tickets entirely.

### Phase 4: Automated Triage and Routing

**For tickets that DO reach human agents, automate the triage:**

**Auto-responders that set expectations:**

### Phase 5: Measuring Deflection

**Core deflection metrics:**

| Metric | Formula | Target |
|---|---|---|
| Deflection Rate | Questions Answered by AI ÷ Total Questions | 40%+ (startup), 60%+ (scale) |
| Self-Serve Rate | KB article views ÷ (KB views + tickets created) | 3:1 or higher |
| AI CSAT | AI conversation CSAT score | Within 10% of human CSAT |
| Escalation Rate | AI conversations escalated to human | Under 30% |
| Resolution Time (AI) | Median time per AI-resolved question | Under 5 minutes |
| Cost per Resolution | Total support cost ÷ total resolutions | Target: $5-10 (AI), $20-50 (human) |

**Dashboard to track:**

**Where it fails**

- AI agent launched too early.
- No escape hatch.
- AI persona mismatch.
- Not measuring CSAT per channel.
- Static knowledge base.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[support-tool-stack]]
- [[mcp-setup]]
- [[attio-setup]]
- [[cs-playbooks]]
- [[sla-management]]
- [[cs-analytics-dashboards]]
- [[customer-onboarding]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[support-tool-stack]]
- [[mcp-setup]]
- [[attio-setup]]
- [[cs-playbooks]]
- [[sla-management]]
- [[cs-analytics-dashboards]]
- [[customer-onboarding]]

### In

- [[Method Index]]
- [[sla-management]]
- [[support-tool-stack]]
- [[support-toolkit]]
