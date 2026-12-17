---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/proactive-alerts.md`

# proactive-alerts

GTM teams spend 30% of their time checking dashboards that should be checking

**Library:** [[LeadMagic gtm-skills]]

## How it does it

GTM teams spend 30% of their time checking dashboards that should be checking
themselves. Proactive alerts invert this: the system watches your pipeline and
signals 24/7, pushing notifications only when something needs attention.

This method designs an alert architecture: what to monitor, when to alert, who
to notify, and how to route each signal type to the right person at the right
time — all without alert fatigue.

### Phase 1: Alert Categories

| Category | Examples | Urgency | Channel |
|---|---|---|---|
| **Pipeline Risk** | Deal stalled >7 days, close date pushed, amount decreased, stage moved backward, missing next steps, no activity | High — requires action today | Slack DM to rep + manager |
| **Buying Signals** | Funding raised, hiring surge, exec change, tech stack shift, job change, website visit spike | High — time-sensitive outreach | Slack channel + CRM task |
| **Positive Signals** | Deal revived, amount increased, close date pulled in, new large deal created | Medium — awareness | Daily briefing |
| **Operational** | Bounce rate spike, domain health alert, sequence completion, credit usage threshold | Medium — requires monitoring | Slack channel |
| **Forecast** | Commit deal at risk, large deal slipped, pipeline coverage below target | High — executive visibility | Slack to CRO + weekly report |

### Phase 2: Alert Configuration by Role

| Role | Alerts They Receive |
|---|---|
| **SDR** | New lead assigned, lead response overdue, sequence bounce alert |
| **AE** | Deal stalled, close date pushed, competitor detected, champion left company |
| **Manager** | Team pipeline coverage, rep activity gaps, deal inspection flags |
| **CRO** | Forecast changes >20%, large deal at risk, pipeline coverage drop |
| **RevOps** | CRM data quality flags, integration failures, enrichment gaps |

### Phase 3: Routing and Delivery

1. **Real-time / Urgent** → Slack DM or dedicated #pipeline-alerts channel
2. **Daily briefing** → Scheduled message at 7am with ranked risk list
3. **Weekly digest** → Summary of all alerts, trends, and actions taken
4. **Escalation** → If alert acknowledged but no action in 24 hours → manager notified

### Phase 4: Alert Fatigue Prevention

- Max 5 high-priority alerts per person per day
- Group related alerts into single messages
- Allow per-user alert configuration (mute categories, adjust thresholds)
- Track alert-to-action rate — if alerts aren't driving action, tune thresholds
- Monthly alert audit: remove or adjust alerts with <10% action rate

**Where it fails**

- Alerting on everything.
- No owner.
- Alerting without context.
- Same alert for everyone.
- No alert audit.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[signal-scoring]]
- [[pipeline-management]]
- [[deliverability-monitoring]]
- [[gtm-metrics]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[signal-scoring]]
- [[pipeline-management]]
- [[deliverability-monitoring]]
- [[gtm-metrics]]

### In

- [[Method Index]]
- [[1p-tagging-pixels]]
