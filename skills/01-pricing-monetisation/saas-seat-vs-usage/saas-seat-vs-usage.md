---
name: saas-seat-vs-usage
description: >
  Use this skill whenever a SaaS founder needs to decide between per-seat,
  usage-based, flat-rate, or hybrid pricing models — or needs to understand
  when and how to transition between them. Trigger on: "per seat vs usage
  based", "should I charge per user", "how do I price AI features", "usage
  based pricing", "flat rate pricing", "how do I price automations", "should
  I charge for API calls", "consumption based pricing", "how do I add usage
  limits", "my pricing doesn't scale with value", "how do I price for teams
  of different sizes", "seat-based pricing", "per user per month", "pricing
  model for AI SaaS", "hybrid pricing", "how does ClickUp price AI",
  "monetising usage", or any question about the fundamental unit of value
  that pricing should be built around. This skill draws on 2025–2026 SaaS
  benchmark data and real pricing structures from Notion, ClickUp, Monday.com,
  Asana, Airtable, and Linear.
---

# SaaS Seat vs Usage Pricing

## The four models — clearly defined

### 1. Per-seat (per-user)
Price is set per user per month. Revenue scales directly with team adoption.
Everyone who accesses the product pays.

**Examples:** Asana ($10.99/user), Linear ($6.40/user), Monday.com ($9/seat),
Notion ($10/user).

**Revenue formula:** Users x price per seat = MRR

### 2. Usage-based (consumption)
Price scales with how much of the product is consumed — API calls, AI
inference, automation runs, records processed, messages sent, storage used.
No usage = no charge. Heavy usage = higher bill.

**Examples:** Twilio (per SMS), Stripe (per transaction), Snowflake (per
compute second), AWS (per resource consumed).

**Revenue formula:** Units consumed x price per unit = MRR (variable)

### 3. Flat-rate
Single fixed price regardless of users or usage. One product, one price,
everyone in.

**Examples:** Basecamp ($299/month for unlimited users).

**Revenue formula:** Fixed monthly fee = MRR (no expansion revenue)

### 4. Hybrid (per-seat base + usage-based add-ons)
Per-seat pricing for core access, usage-based billing layered on top for
high-cost or high-value features. The dominant model in 2025-2026.

**Examples:** ClickUp ($7-$12/user/month base + $7/user/month for ClickUp
Brain AI add-on), Notion (per-seat base + AI bundled into Business tier),
HubSpot (per-seat CRM + usage-based contact limits + marketing email volume).

**Revenue formula:** (Users x seat price) + (Units consumed x unit price) = MRR

---

## The data: why hybrid is winning

Maxio 2025 SaaS Benchmark Report across 2,400+ companies:

| Model | Median ARR Growth | Predictability | Expansion Revenue |
|-------|------------------|----------------|-------------------|
| Per-seat only | 17% | High | Medium |
| Usage-based only | 14% | Low | High |
| Flat-rate | 9% | Very high | None |
| Hybrid | 21% | Medium-high | Very high |

Hybrid wins because it captures two expansion vectors simultaneously: team
growth (more seats) and product depth (more usage). OpenView Partners found
that 65% of SaaS vendors now layer usage-based components onto per-seat
pricing, up from 27% in 2020.

Net dollar retention (NDR) by model:
- Pure per-seat: median NDR ~105%
- Hybrid: median NDR ~118%
- Usage-based: median NDR ~124% (but with high revenue volatility)

---

## Decision framework: which model for your product

### Step 1: Identify your unit of value

The pricing model must align with the unit that grows as customers get more
value from the product. Ask: what increases as a customer succeeds with us?

| What scales with customer success | Model signal |
|----------------------------------|--------------|
| More people use the product | Per-seat |
| More data processed or actions taken | Usage-based |
| Team size is fixed but depth grows | Hybrid |
| Customers are all roughly the same size | Flat-rate |

For productivity SaaS, the answer is almost always both people and usage
grow together — pointing to hybrid.

### Step 2: Assess your marginal cost structure

Usage-based pricing only makes sense if your marginal cost scales with
usage. If serving 10x more usage costs you 10x more, you need usage-based
pricing to protect margins.

| Cost structure | Pricing implication |
|----------------|---------------------|
| Near-zero marginal cost per action | Per-seat + soft usage limits |
| Real compute cost per action (AI, video, rendering) | Usage-based or hybrid |
| Storage-heavy | Per-seat + storage tiers |
| API-heavy product | Usage-based on API calls |

### Step 3: Consider your buyer's psychology

**Per-seat:** predictable. Finance loves it. Easy to budget. Every new
hire who needs access costs a known, approvable amount.

**Usage-based:** unpredictable for the buyer. Requires trust. Works best
when value is directly proportional to usage. Fails when buyers fear
runaway bills — which kills team-level adoption.

**Hybrid:** fixed, predictable base (easy to approve) plus variable
components that align with deep value (easy to justify retrospectively).
Risk: billing complexity that confuses customers.

---

## How the leaders implement their models

### Monday.com — Pure per-seat with seat minimums
Per seat with minimum seat requirements at higher tiers. No usage-based
components. Revenue floor prevents small teams accessing team features
at unfairly low prices. Simplicity at the cost of expansion depth.

### ClickUp — Per-seat + AI add-on (hybrid)
Core: $7/user/month or $12/user/month. ClickUp Brain: $7/user/month
additional. The cleanest hybrid implementation: keep the base per-seat,
add AI as a clean per-seat add-on. Reported 400% growth in AI sales
year-over-year after introducing this model.

### Notion — Per-seat with AI bundled into tier
Originally: AI as a $10/month flat add-on. Restructured May 2025: AI
bundled into Business ($20/user) and above. Effect: increased ARPU,
simplified pricing page, made AI feel native rather than bolted on.
Lesson: start with add-on, move to bundle once AI is core to experience.

### Airtable — Per-seat with usage-based record limits
Record limits by tier: Free (1,000/base), Team ($20/seat, 50,000/base),
Business ($45/seat, 125,000/base), Enterprise (unlimited). The record limit
is usage-based in nature but structured as a tier benefit — predictable
for buyers, effective as an upgrade trigger for Airtable.

### Linear — Pure per-seat, issue-count limit on free only
Standard: $6.40/user. Business: ~$10/user. Free: 250 active issues.
Deliberately simple — engineering teams value predictability. No usage-based
components at any paid tier.

### Asana — Per-seat with automation limits per tier
Starter: $10.99/user. Advanced: $24.99/user. Automation rules capped per
plan (25/month on Starter, unlimited on Advanced). Usage limits as upgrade
triggers, not usage billing.

---

## When to introduce usage-based pricing

Usage-based pricing is not appropriate at early stage for most productivity
SaaS. Introduce it only when:

1. **You have a high-cost feature** — AI inference, video transcription,
   large-scale data processing — where margin compression is real
2. **You have consumption data** — you know what average and heavy users
   consume, so you can set prices that work for both
3. **You have billing infrastructure** — metering, aggregation, and
   invoicing systems (Stripe Metered Billing, Chargebee, Maxio) in place
4. **Your customers trust you** — usage-based billing fails when buyers
   fear unpredictable bills

**Recommended transition sequence:**

- Stage 1 (pre-PMF): Per-seat only
- Stage 2 (post-PMF, growth): Per-seat + soft usage limits as upgrade triggers
- Stage 3 ($1M+ ARR): First usage-based add-on for highest-cost feature (AI)
- Stage 4 ($5M+ ARR): Full hybrid — base + usage-based AI, storage, automations, API

---

## How to price AI features specifically

Three proven approaches in 2025-2026:

### Approach 1: Bundle into higher tier (Notion model)
Include AI in Business and Enterprise only. No separate charge.
- Pro: Clean pricing, AI feels native, drives tier upgrades
- Con: You absorb all AI costs on Business tier, margin risk at scale
- Best for: AI deeply integrated into core workflows

### Approach 2: Per-seat add-on (ClickUp model)
Charge $5-$10/user/month for AI as a separate line item.
- Pro: Only AI users pay, protects margin, clear value attribution
- Con: Adds a decision point, two-line billing complexity
- Best for: AI as a distinct capability, not core to every flow

### Approach 3: Usage-based AI credits
Charge per AI action, query, or token consumed.
- Pro: Perfectly margin-aligned, scales precisely with value
- Con: Unpredictable bills, complex to communicate, requires metering
- Best for: Developer tools, API-first products, technical buyers

**Recommendation for most productivity SaaS at early stage:** Start with
Approach 1 (bundle into higher tier). If AI cost becomes a margin issue
at scale, transition to Approach 2 (per-seat add-on).

---

## Flat-rate: when it works, when it doesn't

Flat-rate worked for Basecamp ($299/month unlimited users) because their
brand was strong, their target buyer values simplicity above all, and they
explicitly rejected growth as a goal.

Flat-rate fails for most SaaS because:
- No expansion revenue — a customer going from 5 to 50 users pays the same
- No price discrimination between tiny teams and large enterprises
- Revenue depends entirely on new acquisition, not expansion

The only case for flat-rate: you target a specific, fixed business size,
your product's value does not scale with team size, and simplicity is your
primary competitive differentiator.

---

## Transitioning between models safely

**Safe transitions:**
- Per-seat to hybrid: add usage-based component as optional add-on first.
  Never change how existing customers are billed without notice.
- Per-seat to higher per-seat: grandfather existing customers for 12 months,
  communicate clearly, justify with new value delivered.
- Free unlimited to capped free: 90-day grace period minimum, communicate
  via personal email not in-app banners, offer meaningful upgrade discount.

**Never do:**
- Remove a feature from a paid tier without compensation
- Introduce usage caps retroactively on existing annual plans
- Change billing cycles without customer consent

---

## Output format for this skill

When applying this skill to a specific product:

1. **Identify the unit of value** — what grows as the customer succeeds?
2. **Assess marginal cost** — which features have real cost per use?
3. **Recommend a specific model** with rationale
4. **Design the hybrid structure** if applicable — what is per-seat, what
   is usage-based, what the units are and how they are priced
5. **Specify AI monetisation approach** — bundle, add-on, or credits
6. **Define the transition roadmap** — what stage to introduce each component
