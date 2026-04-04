---
name: saas-unit-economics
description: >
  Use this skill whenever a SaaS founder needs to calculate, understand, or
  improve their unit economics. Trigger on: "unit economics", "LTV CAC ratio",
  "customer lifetime value", "customer acquisition cost", "CAC payback period",
  "gross margin SaaS", "contribution margin", "how do I calculate LTV",
  "how do I calculate CAC", "are my unit economics good", "SaaS margins",
  "payback period", "how long to recover CAC", "unit economics benchmark",
  "how much can I afford to spend to acquire a customer", "LTV to CAC",
  "how do I improve my unit economics", "ARPU", "average revenue per user",
  or any question about the per-customer financial mechanics of a SaaS business.
---

# SaaS Unit Economics

## Why unit economics determine everything

Unit economics answer the single most important question in SaaS: does
acquiring and serving one customer make money? If yes — and if the ratio
is good enough — you can scale. If no, scaling just loses money faster.

The three numbers that define unit economics: LTV, CAC, and gross margin.
Every other metric is a derivative of these three.

---

## The core calculations

### Gross Margin
(Revenue - Cost of Goods Sold) ÷ Revenue × 100

COGS for SaaS includes: hosting infrastructure, payment processing fees,
customer support costs, and AI/compute costs (for AI-enabled products).
Does NOT include: sales, marketing, R&D, or G&A.

Benchmarks:
- Under 60%: concerning — review infrastructure and support costs
- 60–70%: acceptable early stage
- 70–80%: good
- 80%+: excellent (best-in-class SaaS)
- Notion, Linear, Asana: estimated 80–85% gross margins

### ARPU (Average Revenue Per User/Account)
Total MRR ÷ number of paying customers

Track ARPU by cohort and by acquisition channel. Rising ARPU indicates
successful upsell and expansion. Declining ARPU indicates price erosion
or mix shift toward lower-tier customers.

### LTV (Customer Lifetime Value)
ARPU × Gross Margin % ÷ Monthly Churn Rate

Example: $50 ARPU × 75% gross margin ÷ 5% monthly churn = $750 LTV

The gross margin adjustment is critical — LTV without margin is misleading.
A $750 LTV with 70% gross margin is a $525 value business. A $750 LTV
with 85% gross margin is a $637.50 value business.

**Alternative LTV calculation (when churn rate is unreliable):**
ARPU × gross margin × average customer lifespan in months

### CAC (Customer Acquisition Cost)
Total sales and marketing spend in period ÷ new customers acquired in period

Use the same time period for both numbers. Quarter-based CAC is more
stable than monthly CAC.

Track separately:
- Blended CAC (all channels)
- Paid CAC (only customers from paid channels)
- Organic CAC (only customers from organic channels)

Paid CAC is typically 3–5x organic CAC. If your blended CAC is close to
your paid CAC, you have very little organic acquisition — a risk.

### LTV:CAC Ratio
LTV ÷ CAC

- Under 1:1: destroying value on every customer acquired
- 1–3:1: marginal, not yet scalable
- 3:1: minimum viable (the industry standard threshold)
- 5:1+: healthy, room to invest more in growth
- 10:1+: either exceptionally efficient or significantly underinvesting

**The 10:1 paradox:** a 10:1 LTV:CAC ratio sounds excellent. But it often
means you're leaving growth on the table. If you can acquire customers
profitably at 3:1, and you have 10:1, you could invest 3x more in
acquisition and still be at the minimum threshold.

### CAC Payback Period
CAC ÷ (ARPU × gross margin)

The number of months until a customer has paid back their acquisition cost.

Benchmarks:
- Under 12 months: excellent (best-in-class PLG)
- 12–18 months: good (typical healthy growth-stage SaaS)
- 18–24 months: acceptable if LTV is very high (enterprise)
- Over 24 months: requires significant capital to sustain growth

Monday.com's median CAC payback at IPO: 21 months — acceptable for their
enterprise-heavy, sales-assisted model with high LTV.

---

## Unit economics by business model

| Model | Typical CAC | Typical LTV | LTV:CAC | Payback |
|-------|------------|-------------|---------|---------|
| PLG self-serve SMB | $50–200 | $300–800 | 3–5x | 6–12 months |
| Sales-assisted mid-market | $2K–8K | $15K–40K | 5–8x | 12–18 months |
| Enterprise | $15K–50K | $100K–500K | 5–10x | 18–24 months |
| Marketplace (AppSumo LTD) | ~$30 (after split) | $30 (one-time) | 1x | Never recurs |

The AppSumo row illustrates why LTDs damage unit economics — there is no
LTV to speak of, just a one-time payment.

---

## Improving unit economics

### Improve LTV
- **Reduce churn:** every percentage point of monthly churn reduction
  significantly extends LTV. 5% churn = 20-month average lifespan.
  3% churn = 33-month lifespan. Same ARPU, 65% more LTV.
- **Increase ARPU:** tier upgrades, seat expansion, usage-based add-ons.
  Expansion MRR from existing customers is the highest-margin revenue.
- **Improve gross margin:** optimise infrastructure costs, automate support,
  implement model routing for AI costs.

### Reduce CAC
- **Improve conversion rates:** better onboarding, better landing pages,
  better trial-to-paid mechanics. Same traffic, more customers.
- **Invest in organic channels:** SEO and community compound — the CAC
  approaches zero for organic acquisition over time.
- **Improve lead quality:** better ICP definition means fewer wasted sales
  cycles and lower sales CAC.

### Shorten payback period
- **Move customers to annual plans:** annual customers pay 12 months upfront,
  instant payback. Monthly customers take months to pay back CAC.
- **Offer annual discounts aggressively:** the payback improvement from
  annual conversion justifies a 20–25% discount on its own.

---

## Output format for this skill

When applying this skill to a specific business:

1. **Calculate all six metrics** — gross margin, ARPU, LTV, CAC (blended
   and by channel), LTV:CAC, CAC payback
2. **Compare to benchmarks** — identify which metrics are below target
3. **Identify the highest-leverage improvement** — churn reduction, ARPU
   increase, or CAC reduction?
4. **Model the improvement impact** — what does a 1% churn reduction do
   to LTV? What does 20% annual plan conversion do to payback period?
5. **Set 90-day targets** — for the two most actionable metrics
