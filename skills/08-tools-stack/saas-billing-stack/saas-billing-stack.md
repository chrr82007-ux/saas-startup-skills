---
name: saas-billing-stack
description: >
  Use this skill whenever a SaaS founder needs to choose, set up, or migrate
  their billing and subscription management infrastructure. Trigger on:
  "billing stack", "subscription billing", "Stripe vs Paddle", "Stripe vs
  Lemon Squeezy", "how do I handle subscriptions", "billing infrastructure",
  "how do I manage recurring billing", "Chargebee", "Recurly", "subscription
  management", "dunning management", "failed payment recovery", "how do I
  handle tax compliance", "Merchant of Record", "VAT for SaaS", "global
  tax SaaS", "billing for international customers", "how do I set up Stripe",
  "proration handling", "trial billing", "upgrade downgrade billing",
  "metered billing implementation", or any question about the technical
  and operational infrastructure for charging SaaS customers.
---

# SaaS Billing Stack

## The billing decision that nobody talks about enough

Billing infrastructure seems like a commodity decision. It isn't. The
wrong billing stack creates: failed payment churn (involuntary churn),
tax compliance exposure, revenue recognition errors, international
barriers, and engineering maintenance debt that compounds for years.

Choose billing infrastructure thoughtfully at the start — migrations are
painful and disruptive to customers.

---

## The three billing approaches

### Approach 1: Stripe Billing (direct)
**Cost:** 2.9% + 30¢ per transaction + 0.5% for recurring billing

**You handle:**
- Tax calculation and remittance (sales tax, VAT, GST) per country
- Compliance for each jurisdiction you sell into
- Refund policy and handling
- Dispute/chargeback management
- Revenue recognition for annual contracts

**Best for:** technically capable teams who want maximum control and
are primarily selling to a single country (e.g., US only at launch).
Also best when you need the most flexibility in billing logic.

**Stripe's advantages:** best developer experience in the industry,
most integrations, widest payment method support, best documentation.

### Approach 2: Merchant of Record (Paddle, Lemon Squeezy)
**Cost:** 5% + 50¢ per transaction (Paddle), 5% + 50¢ (Lemon Squeezy)

**They handle:**
- Global VAT/GST/sales tax — they are the seller of record
- Fraud prevention
- Chargebacks (they own the dispute process)
- Local payment methods (SEPA, iDEAL, etc.)
- GDPR compliance for payment data

**Best for:** founders who want zero tax headaches and are selling
internationally from day one. The higher fee is worth it if you're
selling into EU, UK, or other VAT jurisdictions.

**Paddle's sweet spot:** $10K–$5M MRR, selling internationally, small
team without dedicated finance/legal.

**Lemon Squeezy:** newer, simpler UI, better for smaller products and
indie developers. Less enterprise-grade than Paddle.

### Approach 3: Subscription Management Platform (Chargebee, Recurly)
**Cost:** $299+/month (Chargebee) or $249+/month (Recurly) + Stripe fees

**They handle:**
- Complex subscription logic (trials, proration, plan changes)
- Dunning management (failed payment recovery)
- Revenue recognition (ASC 606 compliant)
- Multi-currency billing
- Coupon and discount management at scale

**Best for:** companies with complex billing requirements: multiple plans,
usage-based components, enterprise invoicing, or revenue recognition
requirements for fundraising/IPO.

Add a subscription management layer when: your Stripe billing logic
is getting too complex to maintain, you need auditable revenue recognition,
or your dunning recovery is manual.

---

## Dunning: the billing function most founders ignore

Involuntary churn (failed payments) accounts for approximately 30% of
all SaaS churn. Smart dunning recovers most of it.

**The dunning sequence:**
- Day 0: payment fails → retry immediately
- Day 3: retry + email "Your payment failed, update your card"
- Day 7: retry + email with urgency
- Day 14: retry + final email "Your subscription will pause in 3 days"
- Day 17: account pauses (don't delete — preserve data)
- Day 30: final recovery attempt before permanent cancellation

**Smart retry logic:** retry at a different time of day than the original
failure. Retry on days with higher approval rates (beginning of the
month). Use Stripe's smart retries (machine learning-based retry timing).

**Recovery rates:**
- Single retry: recovers ~23% of failed payments
- Smart dunning (multiple retries + emails): recovers 68%+

Tools with best-in-class dunning: **Chargebee** (built-in), **Paddle**
(built-in), **Stripe Billing** (basic), **Baremetrics Recover** (add-on).

---

## Tax compliance: the hidden billing risk

Every country where you sell is a potential tax compliance obligation.
The risk: under-collecting VAT/sales tax creates personal liability for
founders.

**The simple solution:** use a Merchant of Record (Paddle, Lemon Squeezy)
and transfer the compliance obligation to them. They handle every
jurisdiction.

**If using Stripe directly:** use **Stripe Tax** (0.5% per transaction)
which automatically calculates and collects tax in most jurisdictions,
or **Avalara** / **TaxJar** for more complex requirements.

---

## The billing stack recommendation by stage

| Stage | Recommended stack | Reason |
|-------|------------------|--------|
| Pre-launch → $500K ARR | Stripe (direct) | Simplest, full control, low volume |
| Selling internationally from day 1 | Paddle or Lemon Squeezy | Tax handling included |
| $500K–$5M ARR, growing internationally | Stripe + Stripe Tax | Add tax compliance without migration |
| $5M+ ARR with complex billing | Chargebee + Stripe | Subscription management at scale |

---

## Output format for this skill

When applying this skill to a specific situation:

1. **Recommend the billing approach** — Stripe direct, MoR, or subscription
   management layer — based on geography, complexity, and team size
2. **Design the dunning sequence** — retry timing and email copy
3. **Assess tax exposure** — which jurisdictions create obligations
4. **Map the subscription states** — trial, active, past-due, paused,
   cancelled — and the transitions between them
5. **Estimate the involuntary churn recovery opportunity** — based on
   current failed payment rate
