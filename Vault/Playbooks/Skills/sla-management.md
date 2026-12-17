---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/sla-management.md`

# sla-management

SLAs are promises. Breaking them breaks trust. The mistake: setting SLAs based

**Library:** [[LeadMagic gtm-skills]]

## How it does it

SLAs are promises. Breaking them breaks trust. The mistake: setting SLAs based
on what sounds good ("we respond in 1 hour!") instead of what's operationally
sustainable. When the team misses the SLA 50% of the time, customers learn the
promise is empty. This method covers SLA design by ticket priority, customer
tier, and channel — plus escalation paths, business hours configuration, and
the dashboard to track it all.

### Phase 1: SLA Architecture

**Two types of SLAs (implement both):**

1. **First Response Time (FRT):** Time until a HUMAN acknowledges the ticket.
Auto-replies DON'T count. "We're on it" = response. Auto-responder = not.

2. **Resolution Time:** Time until the issue is resolved. "Resolved" = customer
confirms it's fixed, OR 72 hours of silence after proposed solution.

**Priority matrix (4-level standard):**

| Priority | Definition | Examples | FRT | Resolution |
|---|---|---|---|---|
| **P1 — Critical** | System down, security incident, data loss, revenue blocked | Can't log in, billing failed for all users, API down | 15 min | 2 hours |
| **P2 — High** | Major feature broken, workflow blocked, no workaround | Export failing, campaign can't send, integration down | 1 hour | 8 hours |
| **P3 — Normal** | Question, minor bug, configuration help, workaround exists | "How do I set up X?", report looks wrong | 4 hours | 24 hours |
| **P4 — Low** | Feature request, cosmetic bug, nice-to-have | "Add dark mode", typo on page | 8 hours | 5 days or "Deferred" |

### Phase 2: Tier-Based SLAs

**Service levels by plan (if you offer tiered support):**

| Plan | P1 FRT | P2 FRT | P3 FRT | Channels | Dedicated CSM |
|---|---|---|---|---|---|
| **Free** | Best-effort | Best-effort | 24 hours | Email, KB | No |
| **Starter** | 1 hour | 4 hours | 8 hours | Email, Chat | No |
| **Growth** | 30 min | 2 hours | 4 hours | Email, Chat, Phone | No |
| **Enterprise** | 15 min | 1 hour | 2 hours | All + Slack | Yes |

**Enterprise SLA add-ons:**
- Dedicated CSM with direct phone/Slack
- Uptime SLA (99.9% = ~43 min downtime/month)
- Proactive monitoring (you alert them, not vice versa)
- Quarterly business reviews included

### Phase 3: Escalation Paths

**3-tier escalation model:**

**Escalation triggers (automated in help desk):**
- P1 ticket created → auto-page L3 on-call
- P2 ticket unresolved for 50% of SLA → auto-escalate to L2
- P3 ticket unresolved for 75% of SLA → auto-escalate to L2
- Customer replies with negative sentiment → auto-flag for manager review
- Enterprise customer + P2 or higher → auto-notify CSM

**Escalation communication template:**

### Phase 4: Business Hours and Coverage

**Standard business hours:**

**What "business hours" means for SLAs:**
- FRT clock PAUSES outside business hours for P2-P4
- FRT clock NEVER pauses for P1 (24/7/365)
- Ticket submitted Friday 5:30pm P3 → clock starts Monday 9am
- Ticket submitted Friday 5:30pm P1 → clock starts immediately

**Global coverage (if 24/7 for P2+):**

### Phase 5: SLA Performance Dashboard

**Track these 6 SLA metrics:**

| Metric | Target | Red Flag |
|---|---|---|
| P1 FRT Compliance | 100% | <95% — system failing |
| P2 FRT Compliance | 95% | <90% — staffing or process issue |
| P3 FRT Compliance | 90% | <85% — too many tickets per agent |
| P1 Resolution Compliance | 95% | <90% — escalation process broken |
| P2 Resolution Compliance | 90% | <80% — complexity or staffing gap |
| Overall SLA Compliance | 90% | <85% — systemic issue |

**Dashboard structure:**

**Where it fails**

- Overpromising SLAs.
- P1 inflation.
- No after-hours clock pause.
- Auto-replies counting as FRT.
- No escalation automation.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[support-tool-stack]]
- [[cs-playbooks]]
- [[headless-support]]
- [[cs-analytics-dashboards]]
- [[customer-onboarding]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[support-tool-stack]]
- [[cs-playbooks]]
- [[headless-support]]
- [[cs-analytics-dashboards]]
- [[customer-onboarding]]

### In

- [[Method Index]]
- [[cs-analytics-dashboards]]
- [[customer-onboarding]]
- [[headless-support]]
- [[support-tool-stack]]
- [[support-toolkit]]
