---
name: saas-involuntary-churn
description: >
  Use this skill whenever a SaaS founder needs to reduce churn caused by
  failed payments. Trigger on: "involuntary churn", "failed payments",
  "payment failures", "dunning", "how do I recover failed payments",
  "card declines", "subscription failures", "how do I reduce payment churn",
  "failed payment recovery", "dunning email", "retry logic", "smart dunning",
  "expired credit cards", "how do I handle failed billing", "payment recovery",
  "Stripe dunning", "how much churn is from failed payments", or any question
  about recovering revenue lost to billing failures rather than customer
  decisions to cancel.
---

# SaaS Involuntary Churn

## The silent killer

Involuntary churn — subscription loss due to payment failure rather than
customer decision — accounts for approximately **30% of all SaaS churn**.
Most founders assume all churn is voluntary and focus exclusively on
product and value improvements. A third of their churn problem is actually
a billing infrastructure problem.

The key insight: the customer does not want to leave. They just forgot
to update their card. Or their card was compromised and replaced. Or
their corporate card limit was hit. Recover these customers — you don't
have to re-earn their trust, just fix the billing.

---

## The payment failure lifecycle

**Day 0: Initial failure**
A subscription renewal attempt fails. Common causes:
- Insufficient funds (31% of declines)
- Card expired (25% of declines)
- Do not honour / issuer decline (18%)
- Card reported lost or stolen (12%)
- Other (14%)

**Industry baseline recovery without intervention:** 23% of failed
payments recover on their own via single retry. This is the baseline
you're improving from.

**With smart dunning:** 68%+ recovery rate.

---

## The smart dunning sequence

### Proactive prevention (before failure)

**Card expiry notifications:** send an email 30 days, 14 days, and 7
days before a card expires. Subject: "Your payment method expires on
[date]." Update rate from proactive notifications: 40–50% of recipients
update before the failure occurs.

**Stripe's automatic card updates:** Stripe's card updater automatically
updates card details when a card is reissued (new card number for the
same account). Enable this. It recovers 15–20% of what would otherwise
be failures.

### After failure: the retry sequence

**Retry timing:** don't retry immediately after failure and don't wait
7 days. The optimal retry windows:
- Retry 1: 24 hours after initial failure (different time of day)
- Retry 2: 3 days after failure (beginning of week performs better)
- Retry 3: 7 days after failure (beginning of month performs better)
- Retry 4: 14 days after failure (final attempt)

Stripe's Smart Retries uses machine learning to optimise timing. Enable it.

### The dunning email sequence

**Email 1 — Day 0 (same day as failure):**
Subject: "Payment issue with your [Product] subscription"
Tone: helpful, not alarming. "We tried to charge your card ending in
[last 4] and it didn't go through. This happens sometimes — updating
your payment method takes 30 seconds."
CTA: direct link to payment update page (one click, pre-filled with
their account)

**Email 2 — Day 3:**
Subject: "Action needed: Your [Product] subscription"
Tone: slightly more urgent. Show specifically what they'll lose access to.
"Your account access will be limited on [date] if we can't process payment."

**Email 3 — Day 7:**
Subject: "Final notice: [Product] account"
Tone: urgent but not aggressive. "We'll pause your account on [specific date]
to protect your data. Update your payment to continue without interruption."
Include: what data is preserved during pause, how to resume

**Email 4 — Day 14 (account paused):**
Subject: "Your [Product] account has been paused"
Tone: matter-of-fact. Not shaming. "Your account is paused and your data
is safe. To resume, update your payment details anytime."
Include: clear resume CTA, data preservation reassurance

**Email 5 — Day 30 (final recovery attempt):**
Subject: "Your [Product] data will be deleted in 7 days"
If the customer genuinely wants to leave, this email completes the process.
If they forgot, this is the urgency needed to act.

---

## Account pause vs immediate cancellation

**Never delete a paused account immediately.** A paused account with
preserved data has a significantly higher recovery rate than a fully
cancelled account.

During the pause period (days 14–30):
- Data is fully preserved
- The account can be resumed with one click
- The customer can log in to see their preserved data (reinforces the
  value of what they're risking losing permanently)

After 30–45 days of no recovery: export the data, send a final email,
then close the account.

---

## Recovery rate benchmarks

| Dunning approach | Recovery rate |
|-----------------|---------------|
| No dunning (single retry) | 23% |
| Basic dunning (3 retries, no emails) | 35% |
| Emails only (no smart retry) | 45% |
| Smart retry + email sequence | 68% |
| Best-in-class (proactive + smart retry + emails) | 75%+ |

The difference between no dunning and best-in-class dunning: if you
have $100K MRR and 5% monthly failed payment rate ($5,000 at risk),
best-in-class dunning recovers $3,750 vs $1,150 with no dunning.
At scale, this is a significant revenue difference.

---

## Tools

**Stripe Billing** — built-in smart retries and basic dunning. Free with
Stripe. Enable Smart Retries and Revenue Recovery in the Stripe dashboard.

**Baremetrics Recover** ($50+/month) — dedicated dunning management
layered on top of Stripe. Better email customisation and analytics.

**Paddle** / **Chargebee** — both include sophisticated dunning
as part of their billing platforms.

---

## Output format for this skill

When applying this skill:

1. **Calculate current involuntary churn** — estimate % of total churn
   that is payment-related
2. **Audit current recovery setup** — what retries and emails are currently
   in place
3. **Design the full dunning sequence** — retry timing and all 5 emails
4. **Enable proactive prevention** — card expiry notifications and card
   updater
5. **Project the revenue recovery** — MRR recovered per month with
   improved dunning
