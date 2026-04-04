---
name: saas-metrics-framework
description: >
  Use this skill whenever a SaaS founder needs to understand, define, or
  prioritise the key metrics for their business. Trigger on: "SaaS metrics",
  "what metrics should I track", "MRR", "ARR", "churn rate", "NRR", "net
  revenue retention", "LTV", "CAC", "burn multiple", "rule of 40", "SaaS
  KPIs", "what does a good SaaS look like", "investor metrics", "growth
  metrics", "what metrics matter", "how do I know if my SaaS is healthy",
  "SaaS benchmarks", "key performance indicators SaaS", "how do I calculate
  LTV", "how do I calculate CAC", "how do I measure my SaaS", "north star
  metric", or any question about which numbers to track and what they mean
  for a SaaS business.
---

# SaaS Metrics Framework

## The metrics that actually matter

Most SaaS founders track too many metrics and act on too few. The goal
is not a comprehensive dashboard — it is a small set of metrics that
create clarity about what is working and what needs to change.

---

## The SaaS metrics hierarchy

### Tier 1: Survival metrics (track weekly)

**MRR (Monthly Recurring Revenue)**
The single most important number for any SaaS business.

MRR = sum of all active monthly subscriptions
Annual plans: divide by 12 to get monthly contribution

Track MRR components separately:
- New MRR: revenue from new customers
- Expansion MRR: upgrades and seat additions from existing customers
- Churned MRR: revenue lost from cancellations
- Contraction MRR: revenue lost from downgrades
- Net New MRR = New MRR + Expansion MRR - Churned MRR - Contraction MRR

**Monthly churn rate**
(MRR lost to churn ÷ MRR at start of month) × 100

Benchmarks by segment:
- SMB: 3–7% monthly (high churn is normal, price accordingly)
- Mid-market: 1–3% monthly
- Enterprise: under 1% monthly

**Burn rate and runway**
Cash spent per month. Months of runway remaining.
Runway = cash in bank ÷ monthly burn rate
Minimum safe runway: 12 months. Raise when you have 9 months left.

### Tier 2: Health metrics (track monthly)

**Net Revenue Retention (NRR)**
The percentage of revenue retained from existing customers including
expansions, contractions, and churn — but NOT new customers.

Formula: ((MRR at start of period + expansion MRR - churned MRR -
contraction MRR) ÷ MRR at start of period) × 100

Benchmarks:
- Under 90%: the business is shrinking even without new customers. Fix this first.
- 90–100%: sustainable but not exceptional
- 100–110%: existing customers grow revenue without new customer acquisition
- 110%+: top quartile; existing customers alone grow the business
- 120%+: best-in-class (Airtable enterprise achieves 170%)

**Customer Acquisition Cost (CAC)**
Total sales and marketing spend ÷ new customers acquired in the same period

Track blended CAC (all channels combined) and channel-specific CAC
(paid CAC vs organic CAC) separately.

**LTV (Customer Lifetime Value)**
Average revenue per account ÷ monthly churn rate

Or more precisely: ARPA × gross margin ÷ monthly churn rate

**LTV:CAC ratio**
The fundamental health ratio.
- Under 1:1: losing money on every customer
- 1–3:1: marginal, unsustainable
- 3:1: minimum viable
- 5:1+: healthy, room to invest more in growth
- 10:1+: either very efficient or underinvesting in growth

**CAC Payback Period**
CAC ÷ (ARPA × gross margin)

Benchmarks:
- Under 12 months: excellent
- 12–18 months: acceptable for growth-stage
- Over 18 months: problematic unless enterprise with high LTV

### Tier 3: Growth metrics (track monthly, report quarterly)

**ARR (Annual Recurring Revenue)**
MRR × 12. The standard metric for fundraising discussions and investor
reporting. Use ARR for strategic conversations; MRR for operational ones.

**MoM growth rate**
(MRR this month - MRR last month) ÷ MRR last month × 100

Benchmarks:
- Pre-PMF: anything above 0%
- Early growth: 10–15% MoM
- Growth stage: 5–10% MoM (compounding means this is fast)
- Scale: 3–5% MoM

**The Burn Multiple**
Net cash burned ÷ net new ARR added

The primary efficiency metric in 2025. Replaces "growth at all costs."
- Under 1x: exceptional (adding $1 ARR for every $1 burned)
- 1–1.5x: great
- 1.5–2x: good
- Over 2x: concerning — review unit economics

**The Rule of 40**
Revenue growth rate (%) + profit margin (%) should exceed 40%.

A company growing 50% YoY with -10% margins scores 40. A company growing
20% YoY with 20% margins also scores 40. Used to evaluate the trade-off
between growth and profitability.

---

## The SaaS metrics waterfall

Understanding how each metric connects to the others:

```
Traffic → Signups (conversion rate: 2–5%)
Signups → Activated users (activation rate: 25–45%)
Activated users → Trial-to-paid (conversion: 15–25% for PLG)
Paid customers → Retained customers (churn rate: 1–7%/month)
Retained customers → Expanded customers (expansion MRR)
```

Each stage has a conversion rate. The business improves by improving
conversion at each stage. Identify the worst-performing stage and fix
it before optimising the others.

---

## The north star metric

One metric that captures the value your product delivers and predicts
long-term revenue health. Used to align the whole team around a single
number that matters.

**Examples:**
- Notion: weekly active workspaces (not users — workspaces indicates team adoption)
- Slack: daily active users (DAU measures habit formation)
- ClickUp: tasks completed per week (measures product utility)
- Linear: issues resolved per active team (efficiency delivered)

Your north star should: correlate strongly with revenue, measure value
delivered (not just usage), be understandable by the whole team, and be
improvable by product, not just sales.

---

## Benchmarks by ARR stage

| Metric | $0–1M ARR | $1–5M ARR | $5–20M ARR |
|--------|-----------|-----------|------------|
| MoM growth | 15–25% | 10–15% | 5–10% |
| Gross margin | 60–75% | 70–80% | 75–85% |
| NRR | 80–95% | 90–105% | 100–115% |
| CAC payback | 12–24 months | 9–18 months | 6–15 months |
| Burn multiple | 2–4x | 1.5–3x | 1–2x |

---

## Output format for this skill

When applying this skill to a specific business:

1. **Calculate the current state** — MRR, MoM growth, monthly churn,
   NRR, CAC, LTV:CAC, and burn multiple
2. **Identify the weakest metric** — the number most out of benchmark
3. **Recommend the north star metric** — tied to product-specific value delivery
4. **Set 90-day targets** — for the three most important metrics
5. **Design the weekly review** — the 5 metrics that should be reviewed every week
