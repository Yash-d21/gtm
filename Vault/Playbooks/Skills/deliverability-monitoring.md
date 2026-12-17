---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/deliverability-monitoring.md`

# deliverability-monitoring

Deliverability Monitoring provides continuous surveillance of email infrastructure health — the foundation on which all outbound GTM rests. The core principle is that deliverability problems compound silently: by the time you notice lower reply rates, reputation damage may alread

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Deliverability Monitoring provides continuous surveillance of email infrastructure health — the foundation on which all outbound GTM rests. The core principle is that deliverability problems compound silently: by the time you notice lower reply rates, reputation damage may already be weeks deep and require months to repair. This method prevents the catastrophic mistake of discovering deliverability issues through pipeline decline rather than proactive monitoring.

The non-obvious rule: deliverability is not binary (delivered vs bounced). It exists on a spectrum — inbox vs spam folder vs promotions tab vs graymail vs blocked. A "delivered" email that lands in the spam folder is effectively undelivered. This method measures inbox placement, not just delivery status.

This method produces a Domain Health Dashboard with: real-time bounce tracking across all sending domains, spam placement rates by mailbox provider, blacklist status across 50+ blacklists, DMARC aggregate report analysis with forwarding source identification, authentication health scores (SPF/DKIM/DMARC), and predictive reputation trend alerts.

### Phase 1: Intake

Gather required information from the user. Ask all questions at once. Do not proceed until all answers are received.

Required intake questions:

1. **Domain inventory**: List all sending domains (primary + secondary cold outreach domains). How many total? How many mailboxes per domain?
2. **Sending volume**: Current daily send volume per domain and per mailbox. Total sends in the last 30 days.
3. **Sending platform**: Which platform(s) are being used? (Smartlead, Instantly, Salesforge, Apollo, custom SMTP?)
4. **Observed issues**: What deliverability problems have been noticed? (High bounce rate, low open rates, spam complaints, specific domains bouncing you, blacklisting?)
5. **Recent changes**: Any changes in the last 30 days? (New domain added, volume increased, sequence changed, new sending platform, DNS changes?)
6. **Monitoring access**: Do you have Google Postmaster Tools and Microsoft SNDS set up? Is DMARC reporting email configured? Credentials or access needed?
7. **Bounce data availability**: Can you export bounce data from your sending platform for the last 30-90 days?

### Phase 2: DNS Authentication Audit

Verify all three authentication mechanisms for every sending domain:

1. **SPF Check**:
- Query TXT record for each domain: `dig TXT domain.com | grep "v=spf1"`
- Verify it includes your sending platform's IPs or includes
- Check for common errors: multiple SPF records (invalid), missing mechanism for sending service, `~all` or `-all` at end, no DNS lookup limit exceedances (10 max)
- Validate SPF doesn't exceed 10 DNS lookups (each include, a, mx, ptr counts). Use SPF flattening if needed.

2. **DKIM Check**:
- Query DKIM selector for each domain: `dig TXT selector._domainkey.domain.com`
- Verify key length >= 1024 bits (2048 recommended)
- Confirm selector matches what sending platform publishes
- Check for expired or misconfigured keys
- Multiple sending platforms require multiple DKIM selectors — ensure no conflicts

### Phase 3: Bounce Rate Analysis

Analyze bounce patterns to identify root causes:

1. **Export bounce data** from sending platform: date, recipient email, bounce type (hard/soft/block), bounce reason/code, sending domain, sending mailbox, campaign/sequence.

2. **Categorize bounces** by type:
- **Hard bounces (5xx codes)**: Mailbox doesn't exist (550), domain doesn't exist (NXDOMAIN), user unknown (551), mailbox full and no longer accepting (552). These are permanent failures.
- **Soft bounces (4xx codes)**: Mailbox full (temporary), server temporarily unavailable (450/451), connection timed out, greylisting, rate limiting. These are transient.
- **Blocks**: Connection refused (554), spam content detected, IP/domain on blocklist, policy rejection. These indicate reputation problems.
- **Spam complaints**: Not a bounce but tracked via feedback loops (FBL). If platform provides complaint data, track separately.

3. **Calculate bounce metrics**:
- Overall bounce rate: total bounces ÷ total sent
- Hard bounce rate: hard bounces ÷ total sent (target: <2%)
- Soft bounce rate: soft bounces ÷ total sent (target: <3%)
- Block rate: blocks ÷ total sent (target: <1%)

### Phase 4: Spam Placement Detection

Determine actual inbox vs spam placement:

1. **Seed-list testing** (gold standard):
- Create seed accounts at Gmail, Outlook, Yahoo, and 2-3 other major providers
- Send test emails through the same infrastructure as real campaigns
- Check inbox vs spam placement within 5 minutes of sending
- Test with different content types: plain text, light HTML, with links, without links, with images
- Run weekly at minimum; daily if actively sending >100/day

2. **Google Postmaster Tools analysis**:
- Check Spam Rate graph: must stay below 0.1% (Google threshold is 0.3% but target below 0.1%)
- Check Domain Reputation: should be "High" or "Medium" — "Low" or "Bad" indicates critical problems
- Check IP Reputation if using dedicated IPs
- Check Authentication: DKIM and SPF should show "PASS" for all traffic

### Phase 5: Blacklist Monitoring

Continuous surveillance of 50+ public blacklists:

1. **Check all sending IPs and domains** against major blacklists:
- Spamhaus (SBL, XBL, PBL) — the most impactful. SBL listing means all Spamhaus users (most of the internet) reject your mail.
- Barracuda (BRBL) — used by Barracuda appliances in many enterprise environments
- SpamCop (SCBL) — real-time, automated listing based on spam trap hits
- Invaluement — used by many spam filters
- SORBS — various lists including dynamic IPs, open relays
- UCEPROTECT — three levels with different listing criteria
- SURBL — URI-based blacklist (checks links in emails, not sending IPs)
- URIBL — another URI blacklist covering domains in email bodies
- SEM FRESH, SEM BLACK — email sender blacklists
- Secondary lists: PSBL, WPBL, LASHBACK, RATS, JMF, MAILSPIKE, NIXSPAM, etc.

### Phase 6: DMARC Aggregate Report Analysis

Process DMARC rua (aggregate) reports for domain abuse detection:

1. **Collect DMARC reports** from the email address configured in the rua tag. Reports arrive as XML attachments (typically .xml or .xml.gz) from receiving mail servers.

2. **Parse each report** to extract:
- **Reporter**: Which organization sent the report (google.com, microsoft.com, yahoo.com, etc.)
- **Date range**: What time period the report covers (typically 24 hours)
- **Source IP**: The IP address that sent mail claiming to be from your domain
- **Count**: Number of emails from that IP
- **Disposition**: What the receiver did (none, quarantine, reject)
- **DKIM result**: pass or fail, and which domain signed
- **SPF result**: pass or fail, and which domain was used in envelope-from
- **DMARC policy applied**: whether DMARC policy was applied based on alignment
- **Header-from domain**: The domain in the From: header (may differ from envelope-from)

### Phase 7: Domain Health Dashboard Construction

Build a consolidated dashboard with all deliverability signals:

1. **Overall Health Score** (0-100):
- Bounce rate: subtract from 100 (0% = +25 points, 5%+ = 0 points)
- Spam complaint rate: 0% = +25 points, 0.3%+ = 0 points
- Blacklist status: clean = +20 points, 1 blacklist = +10, 2+ = 0
- Authentication: all three pass = +20, DKIM/SPF pass only = +10, failures = 0
- Inbox placement: >95% = +10, 80-95% = +5, <80% = 0
- Total: 0-40 (Critical), 41-60 (At Risk), 61-80 (Healthy), 81-100 (Excellent)

2. **Per-Domain Scorecard**: Each sending domain gets individual scores for bounce rate, spam rate, blacklist count, and inbox placement. Identify the weakest domain for priority remediation.

3. **Trend Graphs** (30/60/90 day):
- Bounce rate trend (is it improving, stable, or worsening?)
- Spam complaint trend

**Where it fails**

- Monitoring only bounce rate.
- Ignoring Google Postmaster Tools.
- Reacting instead of trending.
- Treating all blacklists equally.
- DMARC `p=reject` without understanding forwarding impact.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[domain-infrastructure]]
- [[cold-email-strategy]]
- [[campaign-analytics]]
- [[sending-platforms]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[domain-infrastructure]]
- [[cold-email-strategy]]
- [[campaign-analytics]]
- [[sending-platforms]]

### In

- [[Method Index]]
- [[proactive-alerts]]
