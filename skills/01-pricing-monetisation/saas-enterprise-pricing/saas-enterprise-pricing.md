---
name: saas-enterprise-pricing
description: >
  Use this skill whenever a SaaS founder needs to understand, design, or
  execute enterprise pricing and sales. Trigger on: "when should I add an
  enterprise tier", "how do I sell to enterprise", "enterprise pricing",
  "contact sales pricing", "how do I approach large companies", "enterprise
  contracts", "how do I move upmarket", "custom pricing", "annual contracts",
  "enterprise sales motion", "how do I get my first enterprise customer",
  "what do enterprise buyers need", "enterprise security requirements",
  "SSO SAML pricing", "SOC2 HIPAA pricing", "how do I do a pilot with an
  enterprise", "enterprise deal structure", "how do I price for large teams",
  "moving from SMB to enterprise", "how do I build an enterprise tier",
  "net 30 invoicing", "enterprise onboarding", or any question about selling
  to or pricing for large organisations. This skill draws on how Notion,
  ClickUp, Monday.com, Asana, Airtable, and Linear approached enterprise,
  including the specific triggers, features, sales motions, and contract
  structures that define successful enterprise GTM in productivity SaaS.
---

# SaaS Enterprise Pricing

## When to introduce enterprise pricing

The single most common mistake: building an enterprise tier before you
have enterprise demand. Enterprise pricing without enterprise customers
is decoration. Enterprise pricing with enterprise inbound is a revenue
multiplier.

**The three signals that tell you it's time:**

1. **Three or more customers paying $1,000+/month** spontaneously — without
   you selling to them. If companies this size are finding and paying for
   your product without a sales motion, enterprise demand exists.

2. **Inbound from IT, legal, or procurement** — not just end users. When
   the questions shift from "how do I use this feature" to "do you have
   a BAA?", "what's your SOC 2 status?", or "can we pay by invoice?" —
   enterprise buyers are circling.

3. **Team size creep** — free or SMB-plan customers with 50+ active users.
   When teams grow this large on your self-serve plan, they've outgrown
   it whether or not they know it. This is enterprise revenue sitting
   uncaptured.

**The signals that tell you it's NOT time:**
- You haven't reached $1M ARR
- You don't have a repeatable SMB sales motion yet
- Your product has known stability or security gaps
- You have fewer than 5 full-time employees

Enterprise sales requires resources — legal review, security questionnaires,
procurement cycles, custom onboarding. Pursuing enterprise before you have
the operational capacity to serve them will burn the relationship and your team.

---

## What enterprise buyers actually need

Enterprise buyers are not power users. They are IT directors, procurement
managers, CFOs, and legal teams. They do not buy features. They buy
**risk reduction, compliance, and control.**

### The non-negotiable enterprise requirements

**Security and compliance:**
- SSO / SAML 2.0 — single sign-on via Okta, Azure AD, Google Workspace.
  This is the #1 enterprise blocker. Without it, IT will not approve the
  tool regardless of how much end users love it.
- SCIM provisioning — automated user lifecycle management (add/remove
  users from identity provider, not manually). Required for companies
  with 200+ employees.
- Audit logs — who accessed what, when, from where. Required for
  compliance-sensitive industries (finance, healthcare, legal).
- Data residency — EU or US data storage options. Required for GDPR-
  regulated companies, most European enterprises.
- HIPAA BAA — business associate agreement. Required for healthcare.
- SOC 2 Type II certification — third-party security audit. Required
  by most enterprise procurement teams before contract signature.

**Commercial and contractual:**
- Annual contracts with NET 30/60/90 payment terms — enterprise companies
  do not pay by credit card. They pay by invoice on net terms.
- Custom MSA (Master Service Agreement) — their legal team will want to
  redline your standard ToS.
- DPA (Data Processing Agreement) — required for GDPR compliance.
- SLA (Service Level Agreement) — 99.9% uptime guarantee with defined
  remedies for breaches.
- Volume discounts — enterprise buyers expect to negotiate. Build margin
  into your enterprise list price to allow for this.

**Operational:**
- Dedicated customer success manager — a named human point of contact.
  Not a shared support queue.
- Custom onboarding — migrating data, configuring SSO, training admins.
  Enterprise onboarding is a project, not a self-serve flow.
- Executive business reviews (EBRs) — quarterly check-ins with usage
  data, roadmap previews, and renewal discussions.
- Priority support — defined response SLAs (e.g., P1 issues resolved
  within 4 hours).

---

## How to structure the enterprise tier

### Pricing

**Never publish enterprise prices.** The "Contact Sales" label on your
pricing page is not evasion — it serves two functions:

1. **Anchoring** — the absence of a price implies a number larger than your
   Business tier, making Business feel affordable (see saas-pricing-psychology)
2. **Qualification** — only buyers with real budget and real intent will
   book a sales call. This filters out explorers.

**What enterprise deals actually cost:**

Benchmarks from productivity SaaS at growth stage:
- Early enterprise (100–500 seats): $20–$35/seat/month on annual contracts
- Mid-market enterprise (500–2,000 seats): $15–$25/seat/month (volume discount)
- Large enterprise (2,000+ seats): $10–$20/seat/month (negotiate hard)
- Minimum annual contract value (ACV): set a floor. Most productivity SaaS
  companies set enterprise ACV minimums at $10,000–$25,000/year to ensure
  the account justifies the support cost.

**ClickUp's approach:** kept their Business tier ($12/user/month) as the
ceiling of self-serve, then built enterprise deals starting at $19/user/month
for accounts needing SSO and compliance — a clear value step-up.

**Monday.com's approach:** Enterprise pricing starts materially above their
$19/seat Pro tier, with custom pricing for accounts above 50 seats. Their
IPO S-1 showed that enterprise accounts (defined as $50K+ ACV) grew to
represent the majority of revenue even though they were a minority of
customer count.

**Notion's approach:** Only introduced Enterprise pricing after reaching
$50M ARR. Deliberately delayed enterprise to let the PLG motion build
maximum bottom-up adoption within large organisations first, then harvested
that adoption into top-down enterprise contracts. Result: many enterprise
deals closed with minimal sales effort because the product was already
embedded across 50–200 users within the organisation.

### Features to gate in enterprise only

These features have near-zero marginal cost but enormous willingness-to-pay
from enterprise procurement:

- SSO / SAML — cost to implement: one-time engineering. Value: unlocks every
  enterprise deal.
- SCIM — cost: moderate engineering. Value: removes the biggest IT objection.
- Advanced audit logs — cost: logging infrastructure. Value: mandatory for
  regulated industries.
- Data residency — cost: multi-region infrastructure. Value: unlocks European
  enterprise.
- Custom security review — cost: your time. Value: removes procurement blocker.
- Dedicated CSM — cost: headcount. Value: drives retention and expansion.
- Unlimited guest access — cost: near zero. Value: enterprise procurement
  will pay for this.
- Custom contract terms — cost: legal time. Value: closes deals that would
  otherwise die in procurement.

---

## The enterprise sales motion

Enterprise does not buy. Enterprise is sold.

The self-serve PLG motion that works beautifully for SMB breaks at enterprise
for one reason: **enterprise buying involves multiple stakeholders**, none of
whom have the authority to decide alone.

Typical enterprise buying committee for a $50K productivity SaaS deal:
- **Champion** — the internal advocate (usually an ops manager, team lead,
  or power user) who wants the product and drives internal buy-in
- **Economic buyer** — the person who controls the budget (CFO, VP Finance,
  department head). Signs the cheque. Rarely uses the product.
- **IT/Security** — evaluates compliance, integration with identity provider,
  data security. Can veto any deal.
- **Legal/Procurement** — reviews the contract, negotiates terms. Slows
  everything down.
- **End users** — the people who actually use the product. Rarely involved
  in purchase decision but determine whether the renewal happens.

**The enterprise sales playbook in sequence:**

1. **Identify the champion** — find the power user or team lead who loves
   the product and has organisational influence. This is your internal seller.

2. **Equip the champion** — give them a one-pager, ROI calculator, security
   documentation, and talking points for their internal pitch. Your champion
   is selling on your behalf without your help. Make it easy.

3. **Get to the economic buyer** — champion introduces you. Your goal in
   the first call with the economic buyer: understand their business problem,
   tie your product to a measurable outcome (time saved, tools consolidated,
   errors reduced), and establish budget range.

4. **Run the security review in parallel** — do not wait for commercial
   agreement before starting security review. Both tracks run simultaneously.
   Send your security questionnaire pre-filled before they ask.

5. **Negotiate on scope, not price** — when the economic buyer pushes back
   on price, offer more seats, more features, or longer onboarding support
   before discounting. Discounting trains future buyers that your list price
   is negotiable.

6. **Paper the deal** — legal review, contract redlines, DPA, and SLA.
   Have a standard enterprise contract ready before your first enterprise
   conversation. Do not draft from scratch each time.

7. **Structured onboarding** — enterprise onboarding is a 30–90 day project:
   SSO configuration, data migration, admin training, end-user training,
   and a formal go-live date.

---

## Product-led enterprise: harvesting bottom-up adoption

The most capital-efficient enterprise motion is not outbound. It is
harvesting enterprise accounts that have already adopted the product
bottom-up through PLG.

**How to identify these accounts:**

Build a product-qualified account (PQA) model. Flag accounts where:
- 10+ active users on free or SMB plans within a single company domain
- Usage has been growing for 3+ consecutive months
- Users from multiple departments (signals cross-functional adoption)
- Any user has connected an enterprise integration (Okta, Salesforce, JIRA)

These accounts are pre-sold. A sales rep reaching out to a company where
80 employees are already daily active users is having a very different
conversation than cold outbound.

**Notion's enterprise flywheel:** individual users adopt Notion personally
→ bring it to their team → team adopts it → neighbouring teams notice →
IT receives 50 access requests for the same tool → IT evaluates for
enterprise license → Notion closes a $100K+ deal on an account that has
already proven retention. Zero outbound required.

ClickUp's COO Gaurav Agarwal reported an **11x LTV lift** when customers
moved from self-serve to sales-assisted. The product-led enterprise motion
captures this lift without the CAC of traditional enterprise outbound.

---

## When to hire your first enterprise sales rep

The most common mistake: hiring enterprise sales before the product and
support infrastructure can handle enterprise demands.

**Prerequisites before hiring:**
- SOC 2 Type II in progress or complete
- SSO/SAML implemented
- At least 3 enterprise customers closed without a dedicated sales rep
- A standard enterprise contract drafted and reviewed by a lawyer
- A customer success process that can handle named accounts

**The right sequence:**
1. Founder-led enterprise sales for the first 5–10 deals — you need to
   understand the objections, buying process, and champion dynamics before
   handing this to a rep
2. First enterprise AE at $1–2M ARR (when you can see a repeatable pattern)
3. Solutions engineer / sales engineer at $3–5M ARR (when deals require
   technical demos and security deep-dives)
4. VP of Sales at $5M ARR (when you have 2+ AEs hitting quota consistently)

---

## Enterprise pricing mistakes

**Discounting too early:** the first customer who extracts a 40% discount
sets a precedent your sales team will fight for years. Discount on scope
(more seats, longer contract) not on unit price.

**Skipping the champion:** going straight to the economic buyer without
an internal champion means you have no one selling internally when you're
not in the room. Deals die in committee.

**Underpricing security features:** SSO and SCIM have near-zero marginal
cost but should be priced as though they are worth $10–20K/year to the
buyer. Because to the buyer, the alternative is an IT veto. Price against
the cost of the alternative.

**Over-customising:** enterprise buyers will ask for custom features as a
condition of purchase. The answer is almost always no. Custom features for
one enterprise account become support debt forever and delay your roadmap.
Close on your existing product or walk away.

**Neglecting the renewal:** enterprise accounts that don't expand churn at
year two. Build QBR cadences, usage review processes, and expansion
conversations into the customer success motion from day one.

---

## Output format for this skill

When applying this skill to a specific situation:

1. **Assess readiness** — run through the three enterprise timing signals
2. **Identify what's missing** — list the enterprise features not yet built
   (SSO, SCIM, audit logs, etc.) and prioritise by deal-blocking potential
3. **Propose enterprise pricing** — specific ACV range and per-seat price
   for the target segment
4. **Map the buying committee** — for a specific target account, identify
   the champion, economic buyer, IT gatekeeper, and procurement contact
5. **Draft the enterprise one-pager** — the document the champion uses to
   sell internally
6. **Define the onboarding project plan** — 30/60/90 day milestones for
   enterprise go-live
