---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/security-assessments.md`

# security-assessments

Every enterprise customer will ask: "Are you secure? Prove it." Your answer

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Every enterprise customer will ask: "Are you secure? Prove it." Your answer
cannot be "trust us." It must be: penetration test reports, security
questionnaires, incident response plans, and compliance certifications.
The mistake: waiting for the first enterprise deal to start thinking about
security. By then, it's too late — the security review takes 4-8 weeks
and the deal stalls. This method covers the complete security assessment
playbook: penetration testing, vulnerability management, bug bounties,
security questionnaires, and incident response.

### Phase 1: Penetration Testing

**What it is:** Third-party security experts attempt to hack your application
and report vulnerabilities. Not the same as a vulnerability scan. Pen testers
think like attackers, chain multiple vulnerabilities, and demonstrate
business impact.

**When to get one:**
- Before first enterprise deal (required by most procurement teams)
- Annually thereafter (most enterprise contracts require annual pen tests)
- After major architectural changes
- After a security incident

**Types of pen tests:**

| Type | What's Tested | When | Cost |
|---|---|---|---|

### Phase 2: Vulnerability Scanning

**Continuous scanning (not one-time).** Unlike pen tests, vulnerability scans
are automated and run regularly.

**Tools:**
- **SAST (static):** Snyk, Semgrep, SonarQube — scans your code
- **DAST (dynamic):** OWASP ZAP, Burp Suite, Detectify — scans your running app
- **Dependency:** Snyk, Dependabot, npm audit — scans your libraries
- **Container:** Trivy, Snyk — scans your Docker images
- **Infrastructure:** AWS Inspector, Prowler, ScoutSuite — scans your cloud

**Cadence:**
- Dependencies: on every PR (automated in CI)
- Dynamic scanning: weekly
- Infrastructure: monthly

### Phase 3: Bug Bounty Program

**Bug bounties are NOT a replacement for pen testing.** They're a supplement.
Pen tests are thorough, methodical, and time-boxed. Bug bounties are
crowdsourced, ongoing, and unpredictable.

**When to start a bug bounty:**
- You've passed at least one pen test (fix the known stuff first)
- You have internal security expertise to triage reports
- You have budget for bounties ($500-5,000 per valid report)
- You have a process for responding to reports (SLA: acknowledge within 24
hours, validate within 7 days)

**Platforms:**
- HackerOne (most common, enterprise-friendly)
- Bugcrowd (similar to HackerOne)

### Phase 4: Security Questionnaires

**The enterprise gauntlet.** Every enterprise customer will send you a security
questionnaire — usually a 200-400 question spreadsheet. Your job is to answer
it truthfully and route it through your team efficiently.

**Common questionnaire formats:**
- **VSAQ (Google):** 50-100 questions, web-based, self-service
- **SIG (Shared Assessments):** 200-400 questions, spreadsheet
- **CAIQ (CSA):** 300+ questions, cloud-focused
- **Custom:** Every enterprise has their own version (sigh)

**Strategy:**
1. **Build a knowledge base of answers.** Every question only needs to be
answered once. Store answers in a shared doc or tool.
2. **Use a tool.** SafeBase, SecurityPal, or Vanta can auto-answer 70-80% of

### Phase 5: Incident Response Plan

**Every SaaS company needs one.** If you don't have an incident response plan
when a breach happens, you're making it up in real-time while regulators,
customers, and lawyers demand answers.

**Incident Response Plan template:**

### Phase 6: Trust Center

**What it is:** A public page documenting your security posture for customers
and prospects. Shows you take security seriously without requiring an NDA.

**What to include:**
- SOC2 report (or status if in progress)
- Penetration test summary (not the full report — that's confidential)
- Sub-processor list (who handles customer data)
- Security certifications (SOC2, ISO 27001, GDPR, etc.)
- Encryption details (in transit: TLS 1.2+. At rest: AES-256)
- Uptime and status page
- Vulnerability disclosure policy (how to report a bug)
- Contact: security@[company].com

**Tools for trust centers:** SafeBase, Conveyor, or custom page.

**Where it fails**

- No pen test before enterprise deal.
- Pen test findings not fixed.
- Answering security questionnaires without engineering.
- No incident response plan.
- Relying on bug bounties instead of pen tests.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[soc2-compliance]]
- [[data-privacy-compliance]]
- [[legal-for-founders]]
- [[vendor-contracts]]
- [[business-insurance]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[soc2-compliance]]
- [[data-privacy-compliance]]
- [[legal-for-founders]]
- [[vendor-contracts]]
- [[business-insurance]]

### In

- [[Method Index]]
- [[business-insurance]]
- [[data-privacy-compliance]]
- [[deal-desk]]
- [[revenue-team-onboarding]]
- [[vendor-contracts]]
