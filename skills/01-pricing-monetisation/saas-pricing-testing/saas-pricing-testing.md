---
name: saas-pricing-testing
description: >
  Use this skill whenever a SaaS founder needs to test, validate, or iterate
  on their pricing. Trigger on: "how do I test my pricing", "should I raise
  my prices", "pricing A/B test", "how do I know if my pricing is right",
  "pricing experiment", "how do I validate my price point", "testing price
  changes", "pricing iteration", "how do I raise prices without losing
  customers", "grandfathering pricing", "price sensitivity", "willingness
  to pay", "Van Westendorp", "price testing tools", "how do I change my
  pricing", "pricing feedback", "customer interviews pricing", "should I
  charge more", "price increase strategy", or any question about validating,
  changing, or optimising pricing through testing and data. This skill covers
  qualitative and quantitative pricing research methods, A/B testing mechanics,
  statistical requirements, safe price change execution, and how to grandfather
  existing customers through pricing transitions without destroying trust.
---

# SaaS Pricing Testing

## Why pricing testing is the highest-ROI activity in SaaS

Price Intelligently's data across 2,000+ SaaS companies: a 1% improvement
in pricing yields an 11% profit improvement — outperforming a 1% improvement
in acquisition (3.3%) or retention (6.7%). Yet the median SaaS company
updates pricing once every 18–24 months. Companies that update every 6
months achieve 2x ARPU versus those that update annually.

Pricing is not a launch decision. It is an ongoing optimisation process
with a compounding return.

---

## Phase 1: Qualitative research before any test

Never run a pricing A/B test without first understanding willingness to
pay through customer research. Testing the wrong price points wastes months.

### The Van Westendorp Price Sensitivity Meter

The most reliable qualitative pricing research framework. Ask four questions
to a sample of 30–50 target customers (not existing customers — prospects):

1. "At what price would this product be so cheap you'd question its quality?"
2. "At what price would this product start to feel like a bargain?"
3. "At what price would this product start to feel expensive?"
4. "At what price would this product be so expensive you wouldn't consider it?"

Plot the four response distributions. The intersection of "too cheap" and
"too expensive" curves defines your **Acceptable Price Range**. The
intersection of "bargain" and "expensive" curves defines your **Optimal
Price Point**.

This tells you where to set your initial price and the ceiling before
significant demand destruction.

### Customer development pricing questions

Run 15–20 customer interviews. The most useful questions:

- "What do you currently pay for tools that solve similar problems?"
- "If this product were $X/month, would that feel reasonable, too cheap,
  or too expensive?" (test 3–4 price points)
- "What would make you hesitate to pay $X/month?"
- "What would you need to see to justify $X/month?"
- "What do you compare this to when thinking about price?"

The last question is critical. Customers anchor your price against something
— a spreadsheet, a competitor, a human hire. Understanding the anchor tells
you how to frame your pricing.

### Competitor pricing audit

Before testing anything, map every competitor's pricing:
- What do they charge at each tier?
- What do they include in free?
- What do they gate?
- How long have those prices been in place?
- What do their customers complain about regarding pricing?

Pricing relative to competitors is positioning. Charging significantly
more requires demonstrable differentiation. Charging significantly less
signals inferiority unless explicitly positioned as a budget alternative.

---

## Phase 2: What to test and in what order

Never test multiple variables simultaneously. Isolate one change per test.
Run in this priority order — highest expected impact first.

### Test priority order

1. **Annual vs monthly default toggle** — which is shown first on the
   pricing page. Defaulting to annual meaningfully shifts revenue mix.
   Highest impact, easiest to implement.

2. **"Most Popular" badge position** — which tier the badge sits on.
   Moves 15–25% of buyers toward the badged tier.

3. **Price point on the middle tier** — test ±20% on your primary
   conversion tier. E.g., if Business is $15/user, test $12 and $18.

4. **CTA button copy** — "Start free", "Get started", "Try Pro free",
   "Start building". Small changes, measurable impact.

5. **Free tier limits** — tightening or loosening what's included in free
   affects free-to-paid conversion rates significantly.

6. **Number of tiers** — 3 vs 4. More tiers can increase average order
   value through the decoy effect but can also cause decision paralysis.

7. **Annual discount depth** — 15% vs 20% vs 25% vs 30%. Find the
   threshold where annual uptake meaningfully increases.

8. **Feature allocation between tiers** — moving features between Pro
   and Business changes which tier customers land on.

---

## Phase 3: A/B test mechanics

### Minimum requirements before running a test

- **Traffic volume:** 500+ unique pricing page visitors per variant per
  week. Below this, tests take too long and results are unreliable.
- **Test duration:** minimum 2 weeks regardless of traffic. Shorter tests
  miss weekly buying pattern variation.
- **Statistical significance:** 95% confidence before calling a winner.
  Use a significance calculator — never eyeball results.
- **Single variable:** one change per test. Two simultaneous changes make
  it impossible to attribute results.

### Tools for pricing page A/B testing

- **Optimizely** — enterprise-grade, expensive, reliable
- **VWO (Visual Website Optimizer)** — mid-market, good for pricing pages
- **Google Optimize** (deprecated 2023) — replaced by Firebase A/B Testing
- **Statsig** — developer-friendly, free tier, strong for SaaS
- **PostHog** — open source, good if already using PostHog for analytics
- **LaunchDarkly** — feature flag-based testing, good for in-product pricing

For early-stage (under $1M ARR): PostHog or Statsig. Free, reliable,
integrates with your existing stack.

### What to measure

Primary metric: **conversion rate to paid** (visitors who start a trial
or subscribe divided by total pricing page visitors).

Secondary metrics:
- Plan mix (which tier buyers choose)
- Average order value (ACV per new customer)
- Trial-to-paid conversion rate (if running trials)
- Time to convert (days from first visit to payment)

Do not optimise for signups alone. A price test that increases signups
but decreases paid conversion is a failure.

---

## Phase 4: Qualitative validation during a test

Quantitative A/B tests tell you what happened. Qualitative research tells
you why.

Run these in parallel with any pricing test:

**Exit intent surveys** — trigger a one-question survey when a visitor
shows exit intent on the pricing page: "What stopped you from signing up
today?" Options: Too expensive / Missing a feature / Not sure it's right
for me / Just browsing / Other. Responses reveal whether price is the
actual objection.

**Post-signup surveys** — ask new paid customers: "How did you feel about
the price when you signed up?" Options: Very reasonable / About right /
Slightly expensive but worth it / Expensive but I went ahead anyway. A
high proportion of "about right" signals you may be underpriced.

**Churned customer interviews** — ask 10 churned customers: "Did pricing
play a role in your decision to cancel?" Separate pricing churn from
value churn — they require different responses.

---

## Phase 5: Raising prices safely

The most common pricing mistake: not raising prices when the data supports
it. The second most common: raising prices badly and destroying customer
trust.

### Signals that you should raise prices

- More than 30% of prospects say "That's cheaper than I expected"
- Your trial-to-paid conversion rate exceeds 25% (you're converting so
  easily the price is too low)
- Your support team fields no price objections during sales calls
- Competitors with equivalent or inferior products charge 30%+ more
- You're cash-flow negative despite strong retention (LTV:CAC is poor)
- NPS is high (above 40) — happy customers are less price-sensitive

### The safe price increase playbook

**Step 1: Grandfather all existing customers permanently or for 12 months.**
This is non-negotiable. Raising prices on existing customers who joined
under a different price is the fastest way to destroy trust and trigger
a wave of churn and negative reviews. Grandfather them at their current
price, permanently if possible, minimum 12 months.

**Step 2: Announce the change 30–60 days in advance.**
Email all active users: "We're updating our pricing on [date]. Your plan
is not affected — you stay at [current price] forever." This email will
have the highest open rate of any email you send. Use it to also remind
customers of the value they're getting.

**Step 3: Raise prices only for new customers first.**
Deploy the new pricing for new signups. Monitor conversion rates for
4–8 weeks before any broader rollout. This is your real-world price test
with zero risk to existing revenue.

**Step 4: Offer existing customers the opportunity to lock in the old price
on an annual plan.** Before the change takes effect, email them: "Lock in
your current price for the next 12 months by switching to annual today."
This converts monthly customers to annual (reducing churn risk) while
managing the perception of the price increase.

**Step 5: Communicate the value, not the price change.**
Every communication about a price increase should lead with what the
customer is getting: new features shipped, improvements made, support
upgraded. The price increase is mentioned second. Never lead with
"our prices are going up."

### How much to raise by

ProfitWell data: the optimal price increase for SaaS is **15–30%** at
a time. Less than 15% and you barely move the needle. More than 30% and
churn spikes even with grandfathering.

If you need to double your prices, do it in two steps 12 months apart.

---

## Pricing test cadence

| Company stage | Recommended test cadence |
|--------------|--------------------------|
| Pre-PMF | Don't A/B test — interview instead |
| $0–$500K ARR | One pricing change every 6 months |
| $500K–$2M ARR | Quarterly pricing page tests |
| $2M–$10M ARR | Dedicated pricing team or consultant, monthly tests |
| $10M+ ARR | Continuous testing program, pricing as a function |

---

## What not to do

**Don't show different prices to different users without full transparency.**
Price discrimination without disclosure destroys trust when discovered
(and it always gets discovered). Segment-based pricing (student discount,
nonprofit pricing, geographic pricing) is acceptable when publicly stated.

**Don't run a test during a major external event.** Product Hunt launches,
major feature announcements, holidays, and end-of-quarter sales all skew
pricing test results. Run tests during "boring" periods.

**Don't declare a winner before statistical significance.** The classic
mistake: ending a test after 5 days because one variant is ahead. Sample
size requirements exist for a reason. Premature test conclusions lead to
suboptimal pricing decisions.

**Don't test price and copy simultaneously.** If you change the price and
rewrite the headline at the same time, you cannot attribute results to
either change.

---

## Output format for this skill

When applying this skill to a specific pricing situation:

1. **Recommend the research method** — Van Westendorp, customer interviews,
   or competitive audit based on stage and available data
2. **Define the test hypothesis** — "If we change X to Y, we expect Z to
   improve by N% because..."
3. **Calculate required sample size** — visitors per variant needed for
   95% significance at expected effect size
4. **Set the test duration** — in weeks, based on current traffic
5. **Define success metrics** — primary and secondary, with specific targets
6. **Draft the price increase communication** — if a raise is indicated,
   write the customer email
