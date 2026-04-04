---
name: saas-integration-strategy
description: >
  Use this skill whenever a SaaS founder needs to decide which integrations
  to build, when to build them, and how to prioritise the integration roadmap.
  Trigger on: "integration strategy", "which integrations should I build",
  "how do I prioritise integrations", "Zapier integration", "Slack integration",
  "how do integrations help growth", "integration as acquisition", "native
  vs Zapier integration", "how do I build an integration ecosystem", "partner
  integrations", "API integrations", "how did Monday.com get 850 integrations",
  "integration marketplace", "embed integrations", "when should I build
  integrations", "integration ROI", "how do integrations affect retention",
  "how do I get listed on Zapier", or any question about the strategy behind
  building and prioritising product integrations.
---

# SaaS Integration Strategy

## Why integrations are a growth strategy, not a feature

Products with 4+ integrations show 25–30% higher retention than those
without. Platform companies (products with rich integration ecosystems)
command a 2x valuation premium (8.2x revenue multiple vs 3.9x for
traditional SaaS). Monday.com has 850+ integrations. ClickUp has 1,000+.

Integrations are not just feature additions. They are:

**Retention levers:** the more a product integrates with a user's existing
stack, the higher the switching cost. A tool connected to Slack, Google
Calendar, GitHub, and Salesforce is deeply embedded. Disconnecting it
means replacing four integrations simultaneously.

**Distribution channels:** listing on Zapier, Make, and major app
marketplaces exposes your product to millions of potential users who
would never have found you otherwise. Each integration is a discovery
surface.

**Enterprise sales enablers:** enterprise buyers evaluate integration
compatibility before making purchase decisions. "Does it integrate with
our CRM?" is one of the first enterprise procurement questions.

---

## The integration prioritisation framework

Not all integrations are equal. Prioritise in this order:

### Tier 1: Workflow-critical integrations (build native)
Integrations that users need in their daily workflow to get full value
from your product. Without these, the product feels incomplete.

Indicators of Tier 1:
- Users ask for it in every sales call or onboarding
- It would be used by 30%+ of your user base
- Its absence is causing churn or blocking deals

Examples for productivity SaaS:
- Slack (notifications, task creation from messages)
- Google Workspace (Calendar, Drive, Docs)
- GitHub/GitLab (for dev-adjacent tools)
- Salesforce or HubSpot (for tools with CRM adjacency)

**Build these native.** Third-party connectors (Zapier) are insufficient
for Tier 1 integrations — they require too much user setup and break too often.

### Tier 2: Ecosystem integrations (build via Zapier/Make first)
Integrations that are valuable but not critical. Users would benefit
from them but won't churn without them.

Indicators of Tier 2:
- Requested by 5–15% of users
- Useful for specific verticals or use cases
- Would improve NPS but isn't a deal-breaker

**Build via Zapier first.** Zapier and Make let you validate demand with
near-zero engineering investment. If a Zapier integration drives significant
usage, build it native. If usage is low, the native build wasn't worth the
engineering time.

### Tier 3: Long-tail integrations (Zapier/Make only)
Everything else. The thousands of tools that a minority of users have.

**Build via Zapier and Make.** By building on Zapier, your product
automatically integrates with 5,000+ other tools. This long-tail coverage
is marketing, not engineering — users find your product through Zapier's
app directory.

---

## The Zapier/Make strategy

Getting listed on Zapier is one of the highest-ROI distribution decisions
for early-stage SaaS.

**Zapier's app directory** has millions of users actively looking for
integrations. Being listed means organic discovery by users who need your
specific integration combination.

**How to get listed:**
1. Build a public API (required)
2. Apply to Zapier's developer program
3. Build at minimum 3 "Zaps" that demonstrate common use cases
4. Pass Zapier's review process (focus on authentication reliability
   and trigger/action consistency)

Timeline: 4–8 weeks from application to live listing.

**Make (formerly Integromat):** similar to Zapier but with more technical
users and better support for complex workflows. List on both.

---

## Integration as acquisition: the marketplace play

Every major SaaS platform has an app marketplace:
- Slack App Directory (750K+ daily active users)
- Notion Integrations (through the Notion API)
- HubSpot App Marketplace
- Salesforce AppExchange
- Microsoft Teams app store
- Chrome Web Store (for browser-based tools)

Being listed in these marketplaces provides:
- Organic discovery from users of the host platform
- Trust signal (the host platform has reviewed and approved the integration)
- Backlinks from high-DA domains

**Prioritise marketplaces** where your ICP already lives. If your ICP
uses Slack daily, the Slack App Directory is mandatory. If they use
HubSpot, HubSpot's marketplace is mandatory.

---

## Native vs third-party: the decision framework

| Factor | Build native | Use Zapier/Make |
|--------|-------------|-----------------|
| % of users who need it | 30%+ | Under 15% |
| Complexity of integration | Simple webhooks | Complex enough for Zapier |
| Reliability requirement | High (mission critical) | Moderate |
| Engineering cost | High | Near zero |
| User setup friction | Low | Medium-high |
| Validated demand? | Yes | Not yet |

The decision rule: validate demand via Zapier, then build native for
integrations where Zapier usage exceeds a threshold (e.g., 200+ active
Zaps per month, or requested by 20%+ of enterprise prospects).

---

## Integration retention data

The integration-retention relationship is the most compelling argument
for investing in integrations early:

- 0 integrations: baseline retention
- 1 integration: 15–20% better retention
- 4+ integrations: 25–30% better retention

The mechanism: each integration represents a workflow dependency. A user
who has integrated your product with their calendar, communication tool,
and CRM has built their work around your product. Churning means rebuilding
those workflows from scratch — a high switching cost.

---

## Output format for this skill

When applying this skill to a specific product:

1. **Tier the integration roadmap** — classify the top 20 requested
   integrations into Tier 1, 2, and 3
2. **Identify the three Tier 1 integrations** — with native build rationale
3. **Propose the Zapier strategy** — which integrations to build as Zaps first
4. **Identify marketplace listings** — which app directories to target
5. **Set the integration retention target** — % of users with 2+ integrations
   connected as a monthly metric
