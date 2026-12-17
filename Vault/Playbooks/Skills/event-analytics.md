---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/event-analytics.md`

# event-analytics

Events are the atomic unit of customer understanding. Every signup, click,

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Events are the atomic unit of customer understanding. Every signup, click,
feature use, upgrade, and cancellation is an event. The mistake: tracking
events haphazardly ("track everything!") with no taxonomy, creating a data
swamp instead of a data pipeline. This method covers event analytics across
every GTM system — how to design an event taxonomy, implement tracking, and
unify event data across your stack to build a complete customer picture.

### Phase 1: Event Taxonomy Design

**The 4 event types (Segment spec):**

1. **Identify:** Who is the user? `identify(userId, traits)`
2. **Track:** What did they do? `track(eventName, properties)`
3. **Page:** What page did they view? `page(name, properties)`
4. **Group:** What account/workspace are they in? `group(groupId, traits)`

**Event naming convention (object-action framework):**

**Event taxonomy — core events every SaaS should track:**

### Phase 2: Implementation Strategy

**Source → CDP → Destinations architecture:**

**Implementation pattern (server-side preferred):**

### Phase 3: System-Specific Event Analytics

**Intercom Events:**
- Use as event triggers for: onboarding tours (if user does X, show tour Y),
email sequences (if user reaches milestone, send email), chat targeting
(if user is stuck, offer help), in-app messages (if feature unused, promote it)
- `Intercom('track', 'Feature Used', { feature: 'Reports' })`

**Salesforce Events (via Platform Events):**
- Track: Lead Status Changed, Opportunity Stage Changed, Task Completed
- Use for: real-time dashboards, Slack alerts on key deals, enrichment triggers

**HubSpot Events (via Custom Behavioral Events):**
- Track: Form Submission, Meeting Booked, Email Clicked, Page Viewed
- Use for: lead scoring, workflow triggers, list membership

**Amplitude / Mixpanel:**

### Phase 4: Event-Driven GTM Automation

**Example workflows:**

### Phase 5: Event Governance

**Event dictionary (living document — reference per event):**
| Event Name | Properties | Trigger | Destinations | Owner |
|---|---|---|---|---|
| Signed Up | plan, source, referrer | POST /auth/signup | Segment → all | Eng |
| Feature Used | feature_name, context | Client-side track call | Amplitude, Intercom | Product |

**Governance rules:**
- New events require: description, properties schema, destination list, owner
- No "track everything" — each event must have a purpose and an owner
- Deprecate, don't delete. Keep old events but stop sending them.
- Review event taxonomy quarterly. Remove unused events. Consolidate duplicates.
- Every event needs a test. CI/CD should verify events fire correctly.

**Tools for event governance:**

**Where it fails**

- Tracking everything.
- Inconsistent naming.
- Client-side only tracking.
- No group/account context for B2B.
- PII in event properties.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[cs-analytics-dashboards]]
- [[gtm-metrics]]
- [[campaign-analytics]]
- [[a-b-testing]]
- [[attribution]]
- [[1p-tagging-pixels]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[cs-analytics-dashboards]]
- [[gtm-metrics]]
- [[campaign-analytics]]
- [[a-b-testing]]
- [[attribution]]
- [[1p-tagging-pixels]]

### In

- [[Method Index]]
- [[analytics-toolkit]]
- [[tracking-plan]]
