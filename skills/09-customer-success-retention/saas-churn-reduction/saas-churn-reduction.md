---
name: saas-churn-reduction
description: >
  Use this skill whenever a SaaS founder needs to reduce customer churn or
  improve retention. Trigger on: "reduce churn", "how do I stop customers
  from leaving", "churn reduction", "customer retention", "how do I improve
  retention", "why are customers churning", "churn analysis", "retention
  strategy", "how do I keep customers longer", "churn rate is too high",
  "what causes churn", "how do I predict churn", "at-risk customers",
  "customer health score", "retention playbook", "how do I do churn
  interviews", "cancellation flow", "pause vs cancel", "win-back after
  churn", "how did Monday.com reduce churn", or any question about keeping
  existing customers subscribed and engaged.
---

# SaaS Churn Reduction

## The economics of churn reduction

Improving retention is the highest-ROI activity in SaaS. A 1% reduction
in monthly churn rate increases LTV by 20–30% and compounds dramatically
at scale.

Example: $50 ARPU, currently 5% monthly churn → LTV = $1,000
Reduce churn to 4% → LTV = $1,250 (+25% LTV, same acquisition cost)

Every customer retained is a customer you don't have to re-acquire.

---

## Churn benchmarks by segment

| Segment | Healthy monthly churn | Concerning monthly churn |
|---------|----------------------|--------------------------|
| Individual/consumer SaaS | 3–7% | Over 10% |
| SMB SaaS | 3–5% | Over 7% |
| Mid-market SaaS | 1–3% | Over 4% |
| Enterprise SaaS | 0.5–1% | Over 2% |

High ARPU products churn less: products charging $1,000+/month average
1.8% monthly churn vs 6.1% for products under $25/month. The commitment
that comes with higher spend drives lower churn.

---

## The two types of churn

### Voluntary churn
The customer actively decided to cancel. The most preventable and
most informative type.

Causes:
- Product didn't deliver expected value
- Found a better alternative
- Budget cuts or company downsizing
- Champion (internal advocate) left the company
- Onboarding was insufficient — never reached real adoption

### Involuntary churn
The subscription failed to renew due to payment failure — the customer
didn't intend to cancel.

**Involuntary churn represents ~30% of all SaaS churn.** This is the
easiest churn to recover. See saas-involuntary-churn for the full
dunning playbook.

---

## The churn reduction playbook

### Step 1: Fix onboarding before fixing retention

Most early churn (months 1–3) is an onboarding failure, not a product
failure. If users never reached genuine value, they leave — not because
the product is bad but because they never understood why it was good.

Before building retention campaigns: audit activation rates. If fewer
than 30% of signups are reaching the aha moment, fix onboarding first.

### Step 2: Identify churn reasons before acting on them

Exit interviews are the highest-signal churn data available. When a
customer cancels:

- Trigger a cancellation survey (single-question: "What's the main reason
  for cancelling?") — even 30% response rates provide valuable data
- For accounts above $500 MRR: personal email from the founder or CSM
  within 24 hours of cancellation
- For accounts above $2,000 MRR: phone call attempt before cancellation
  is processed

Common churn reasons and their responses:
- "Too expensive" → offer a downgrade before cancellation; offer an annual
  plan discount; investigate whether price-to-value perception is broken
- "Missing feature X" → flag for product team; if in roadmap, offer a
  brief retention incentive to wait
- "Not using it enough" → this is an adoption failure; offer onboarding
  help before cancelling
- "Switching to [competitor]" → understand why; sometimes a specific
  feature gap is actionable

### Step 3: Deploy proactive intervention before churn signals appear

Product usage data predicts churn 30–60 days before it happens. Build
a health score system:

**Churn signals:**
- Login frequency drops below historical average for 14+ days
- Key feature usage decreases significantly
- Support tickets increase (especially complaints)
- Billing contact changes (often precedes budget review)
- Champion (main user) stops logging in

**Automated interventions:**
- Health score drops to amber → automated in-app check-in
- Health score drops to red → CSM or founder personal outreach within 48 hours
- No login in 10 days → reactivation email sequence

### Step 4: The cancellation flow

The cancellation experience is a last chance to retain the customer.
Most SaaS products make it too easy to cancel. A thoughtful flow:

1. Ask why they're cancelling (required field — valuable data)
2. Offer an alternative based on the reason:
   - "Too expensive" → offer a pause or downgrade option
   - "Not using it" → offer a CSM check-in call
   - "Missing a feature" → show it's on the roadmap (if true)
3. Show what they'll lose (specific data, integrations, history)
4. Offer a final discount or extended trial only if it makes economic sense
5. If still cancelling: graceful exit with data export option and
   "We'll hold your data for 30 days if you change your mind"

**Pause feature:** offering a 1–3 month subscription pause reduces
cancellations by 42% for users who cancel due to temporary situations
(budget freeze, project pause, personal reasons).

### Step 5: Annual contracts

Annual customers churn at dramatically lower rates than monthly customers.
A customer who has paid $1,200 upfront thinks very differently about
cancelling than one paying $100/month.

Annual discount of 15–25% is worth offering purely for the retention
benefit — the lost revenue per account is recovered by the retention uplift.

---

## Output format for this skill

When applying this skill to a specific churn problem:

1. **Calculate current churn rate** — monthly revenue churn and logo churn
2. **Identify churn type split** — voluntary vs involuntary percentage
3. **Prioritise the interventions** — onboarding fix, dunning improvement,
   health score system, cancellation flow
4. **Design the health score** — 3–5 signals with weights
5. **Model the retention improvement** — what does a 1% churn reduction
   do to LTV and MRR growth rate over 12 months?
