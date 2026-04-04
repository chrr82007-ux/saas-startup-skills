---
name: saas-activation-metrics
description: >
  Use this skill whenever a SaaS founder needs to define, measure, or improve
  their activation metrics. Trigger on: "activation metrics", "how do I
  measure activation", "activation rate", "what is a good activation rate",
  "how do I define activation", "activation milestone", "how do I know if
  users are activating", "what metrics should I track for onboarding",
  "DAU MAU ratio", "feature adoption rate", "how do I measure onboarding
  success", "activation funnel", "time to activate", "product engagement
  metrics", "early retention metrics", "week 1 retention", "day 1 retention",
  "onboarding KPIs", "how do I instrument my product", or any question about
  quantitatively measuring whether new users are successfully getting value
  from the product.
---

# SaaS Activation Metrics

## The activation measurement problem

Most SaaS companies track signups and churn. The critical middle — whether
users are actually getting value — is unmeasured. This is why activation
fixes are so high-leverage: founders are optimising acquisition (which
they measure) while the actual retention problem is in activation (which
they don't).

You cannot improve what you don't measure. This skill defines what to
measure, how to define it, and what the numbers should look like.

---

## Defining your activation milestone

The activation milestone is the specific in-product action that most
strongly predicts 30-day retention. It is discovered through data, not
assumed.

**How to identify it:**
Pull two cohorts — users retained at 30 days and users churned before
day 30. For each candidate in-product action, calculate the percentage
of retained users who performed it vs churned users. The action with
the highest differential is your activation milestone candidate.

**Validation:** run an experiment where you actively push users toward
the candidate action and measure whether it improves 30-day retention
for the intervention cohort vs a control group.

**Examples:**
- Notion: "Loaded a template within session 1"
- Slack: "Sent 2,000 messages as a team" (team-level)
- Asana: "Assigned a task to a teammate with a due date"
- Linear: "Created and closed 10 issues within the first week"

**The milestone definition principle:** the activation milestone should
be specific enough to be unambiguous but not so specific that only power
users reach it. A good activation rate for productivity SaaS is 25–45%.
If your rate is under 10%, the milestone is too advanced. If it's over
70%, it's not predictive enough of long-term retention.

---

## The core activation metrics

### Activation rate
Percentage of new signups who reach the activation milestone within a
defined window (typically 7 or 14 days).

**Formula:** (users who reached activation milestone ÷ total signups)
× 100

**Benchmarks:**
- Bottom quartile: under 15%
- Median: 25–36%
- Top quartile: 45%+
- Best-in-class: 60%+ (usually means the milestone is too easy)

### Time to activate (TTA)
Median elapsed time between signup and activation milestone. The shorter,
the better — every hour of TTA removed reduces early churn.

**Benchmarks:**
- Excellent: under 30 minutes
- Good: under 24 hours
- Acceptable: 1–3 days
- Problematic: over 3 days (most churn happens here)

### Day 1 / Day 7 / Day 30 retention
Percentage of new signups still active after each period.

**Benchmarks (B2B SaaS):**
- Day 1: target 40%+ (percentage who log in again after signup day)
- Day 7: target 20%+ (percentage still active in week 2)
- Day 30: target 10%+ (percentage still active after a month)

The shape of the retention curve matters as much as the numbers. A curve
that drops steeply then flattens indicates product-market fit for the
users who stay. A curve that keeps dropping steadily indicates no PMF.

### Feature adoption rate
Percentage of activated users who use a specific feature within their
first 30 days. Used to identify which features are being discovered and
which are invisible.

**Formula:** (users who used feature ÷ activated users) × 100

Low adoption on a high-value feature = onboarding gap (users aren't
being directed there). High adoption = confirm and double down.

### DAU/MAU ratio (stickiness)
Daily active users divided by monthly active users. Measures how often
users return within a month.

**Formula:** (DAU ÷ MAU) × 100

**Benchmarks:**
- B2B SaaS average: 13%
- Good: 20%+
- Best-in-class (daily-use tools): 30%+

A tool used daily has a fundamentally different retention profile than
one used weekly. Know which category yours belongs to and set targets
accordingly.

### Activation funnel drop-off
For each step in the onboarding flow, what percentage of users drop off
at that specific step?

**Formula:** (users who completed step N ÷ users who completed step N-1)
× 100

A step with 40% drop-off is a critical onboarding failure point. Fixing
the highest drop-off step before any other onboarding work is the highest
leverage intervention.

---

## Instrumentation: what to track from day one

You cannot calculate activation metrics without event tracking. Set up
instrumentation before you have users, not after.

**Minimum events to track:**
- `user_signed_up` — with acquisition source
- `onboarding_step_completed` — with step name and timestamp
- `aha_moment_reached` — your specific activation milestone event
- `feature_used` — for each core feature, with feature name
- `user_invited_teammate` — key expansion signal
- `user_logged_in` — with timestamp (for retention calculation)
- `subscription_started` — conversion event
- `subscription_cancelled` — churn event

**Tools:**
- PostHog (free, open source, recommended for early stage)
- Mixpanel (strong funnel analysis, generous startup program)
- Amplitude (enterprise-grade, expensive but powerful)
- Segment (data routing — sends events to multiple tools simultaneously)

Early-stage recommendation: PostHog for all-in-one analytics plus session
replay. Add Segment + Amplitude at $1M+ ARR when you need more sophisticated
cohort analysis.

---

## The activation dashboard

Build a weekly activation dashboard showing:

1. Activation rate (this week vs last week, 4-week trend)
2. Time to activate (median, this week vs trend)
3. Day 1 / Day 7 / Day 30 retention for each signup cohort
4. Top funnel drop-off step (which step loses the most users)
5. Feature adoption rates for the 5 core features
6. DAU/MAU ratio (trend)

Review this dashboard weekly with the full team. Activation metrics
should drive product and onboarding decisions the same way revenue
metrics drive business decisions.

---

## Output format for this skill

When applying this skill to a specific product:

1. **Define the activation milestone** — the specific event name and
   criteria that constitutes activation
2. **Set benchmark targets** — activation rate, TTA, D1/D7/D30 retention
3. **Map the events to instrument** — full event list with property definitions
4. **Identify the current funnel drop-off** — which step is losing the most users
5. **Recommend the analytics tool** — based on stage and budget
6. **Design the weekly activation dashboard** — 6 metrics, with alert thresholds
