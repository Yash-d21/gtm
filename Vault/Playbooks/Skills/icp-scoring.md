---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/icp-scoring.md`

# icp-scoring

Score fit across firmographic, technographic, behavioral, and intent dimensions.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most companies score leads on one or two dimensions — typically company size and industry — producing false positives that waste sales capacity and false negatives that leave revenue on the table. The non-obvious rule behind effective ICP scoring is that fit is multi-dimensional: a company can be perfect on firmographics but terrible on technographics, or vice versa. A single-axis score is noise disguised as signal.

This method builds a weighted, four-dimensional ICP scoring model that captures firmographic fit, technographic fit, behavioral fit, and intent signals. Each dimension receives a configurable weight, and within each dimension, individual attributes are scored independently before being aggregated into a composite ICP score. The model also incorporates negative personas (attributes that disqualify regardless of other scores), buying committee mapping (who needs to be present for a deal to close), and language banks (how each persona talks about their problem).

The deliverables are an ICP Scoring Model specification (dimensions, attributes, weights, scoring rules), a Negative Persona Catalog that prevents wasted effort, and a Buying Committee Map aligned to Force Management's MEDDICC Champion identification methodology. The skill draws from Winning by Design's SPICED framework for the full customer lifecycle context and Gartner's buying committee research for decision-maker mapping.

### Phase 1: Intake

Gather required inputs from the user. Ask these questions as a single block:

1. Do you have a completed gtm-context document? If yes, provide the ICP definition section. If no, provide: target industries, company sizes (min/max employees and revenue), and geography.
2. What are the top 3-5 technologies a company must use to be a fit? (E.g., "must use Salesforce," "must use AWS.")
3. What are 3-5 technologies that, if present, disqualify or reduce fit? (E.g., "uses legacy on-premise ERP" — they're not cloud-ready.)
4. What behaviors indicate a company is in your sweet spot? (E.g., "hiring for roles your product serves," "recent funding round," "attending specific conferences.")
5. Who are the 2-4 personas that must be involved for a deal to close? For each: job title, department, role in buying process.
6. Provide 5-10 examples of companies that closed (won) and 5-10 that didn't close (lost or disqualified). Include company name, size, industry, and outcome.
7. What is your minimum ACV to justify sales investment? Below what threshold should the model assign a zero or near-zero score?
8. What are your explicit negative personas — company types or attributes that should receive a score of zero regardless of other dimensions?

### Phase 2: Research

**Scorecard Calibration from Historical Data:** If historical win/loss data is provided, analyze it to identify which ICP attributes actually predict conversion. For each attribute (industry, size band, tech stack element, behavior), calculate:

- **Coverage:** What percentage of your target market has this attribute?
- **Win Rate Lift:** What is the win rate for companies with this attribute vs without?
- **Signal Strength:** Coverage × Win Rate Lift — attributes with high signal strength should receive higher weights.

This empirical calibration prevents the common mistake of scoring on attributes you WISH predicted fit rather than attributes that ACTUALLY predict fit.

**Buying Committee Research:** For each persona identified in intake, research their typical responsibilities, evaluation criteria, information sources, and vocabulary. This feeds both the buying committee map and the language banks used in downstream messaging skills.

**Competitor ICP Overlap Analysis:** Identify where your ICP overlaps with known competitors' ICPs and where it diverges. The divergences are your defensible segments and should be weighted more heavily.

### Phase 3: Execution

Build the ICP scoring model across four dimensions:

**Dimension 1: Firmographic Fit (Recommended Weight: 35-45%)**

Attributes and scoring rules:
- **Industry:** Primary target industry = 100 points. Adjacent industry = 60 points. Non-target = 0 points. Explicitly excluded industry = score is automatically zero regardless of other dimensions (negative persona override).
- **Company Size (Employees):** Within target band = 100 points. One band outside target = 60 points. Two bands outside = 20 points. Far outside = 0 points.
- **Company Revenue:** Within target band = 100 points. Adjacent band = 50 points. Outside = 0 points.
- **Geography:** Primary geography = 100 points. Secondary geography = 60 points. Outside = 20 points.
- **Funding Stage:** Matches ideal stage = 100 points. Adjacent stage = 60 points. Mismatched = 20 points.

**Dimension 2: Technographic Fit (Recommended Weight: 25-35%)**

Attributes and scoring rules:
- **Must-Have Technologies:** Each must-have present = weighted points (total max 100). Missing any single must-have = cap at 40 for this dimension.
- **Nice-to-Have Technologies:** Each present = weighted points. Total max 30 bonus.
- **Disqualifying Technologies:** Any present = cap at 20 for this dimension. Multiple = 0.
- **Tech Stack Maturity:** Modern cloud-native stack = 100. Mixed cloud/on-prem = 50. Legacy on-prem = 10.

**Dimension 3: Behavioral fit (about 15–25%, 20% in the starting formula).** Actively hiring for the role you serve = 100, recently hired = 60, no hiring signal = 0. Growth at 50%+ year over year = 100, moderate = 60, flat = 20, declining = 0. Funding inside 6 months = 100, inside 12 months = 60, none = 20. Pricing or product page visits = 100, blog or case study = 60, none = 0. Your event = 100, a competitor event = 50, none = 0.

**Dimension 4: Intent inside the fit model (about 10–15%, 10% in the starting formula).** Category search = 100, adjacent search = 50. Reading reviews in your category = 100, adjacent category = 50. A key contact who just changed jobs = 100. A recent careers or tech-stack page change = 60. This is not the live trigger score. That lives on signal-scoring.

Starting weights, before win/loss calibration: firmographic 40%, technographic 30%, behavioral 20%, intent 10%.

ICP Score = (Firmographic × 0.40) + (Technographic × 0.30) + (Behavioral × 0.20) + (Intent × 0.10)

A negative-persona match (excluded industry, below minimum ACV, disqualifying stack, unservable geography) sets the score to zero before that formula runs. Behavioral fit in this model includes hiring, growth, funding, and content. Live "who do we call today" priority is the separate signal score.

### Phase 4: Delivery

**Score Tiers:**
- **A (80-100):** High fit across multiple dimensions. Immediate outreach priority.
- **B (60-79):** Good fit with some gaps. Nurture and monitor for signal improvement.
- **C (40-59):** Marginal fit. Low priority, only pursue if capacity allows.
- **D (<40):** Poor fit. Do not pursue. Below threshold.

Present the scoring model with:
1. Complete dimension definitions with all attributes, point values, and scoring rules
2. Weight justification based on calibration data or stated rationale
3. Negative persona catalog with explicit disqualification rules
4. Buying committee map per tier with role descriptions
5. Language banks per persona
6. Scoring template/calculator (formula or spreadsheet layout)

**Where it fails**

- Equal weighting across dimensions.
- Scoring what feels important rather than what predicts conversion.
- Binary scoring instead of graduated scoring.
- Negative personas that are too narrow.
- Buying committee map that includes everyone.
- Language banks that use internal jargon.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[gtm-context]]
- [[lead-finding]]
- [[signal-scoring]]
- [[list-building]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[gtm-context]]
- [[lead-finding]]
- [[signal-scoring]]
- [[list-building]]

### In

- [[Home]]
- [[Reading List]]
- [[The Qualified Sales Leader]]
- [[ICP]]
- [[Method Index]]
- [[Qualification]]
- [[Scoring]]
- [[Skill Catalog]]
- [[cold-email-strategy]]
- [[competitive-intel]]
- [[gtm-context-bootstrap]]
- [[gtm-context]]
- [[icp-targeting-tiers]]
- [[inbound-triage]]
- [[lead-finding]]
- [[list-building]]
- [[positioning-messaging]]
- [[rb2b-outbound-triggers]]
- [[signal-scoring]]
- [[website-visitor-identification]]
