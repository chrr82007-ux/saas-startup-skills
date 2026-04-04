---
name: saas-cohort-analysis
description: >
  Use this skill whenever a SaaS founder needs to understand, build, or
  act on cohort analysis. Trigger on: "cohort analysis", "cohort retention",
  "how do I do cohort analysis", "retention curves", "cohort table",
  "how do I know if retention is improving", "what is cohort analysis",
  "how do I read a cohort table", "week over week retention", "month over
  month cohort", "how do I segment cohorts", "why is retention dropping",
  "how do I identify churn patterns", "behavioural cohorts", "acquisition
  cohort", "how do I know my product is improving", "flattening retention
  curve", "product market fit signal", or any question about using cohort
  analysis to understand retention patterns and product health.
---

# SaaS Cohort Analysis

## Why cohort analysis is the most important analytical skill in SaaS

Aggregate metrics lie. Overall retention of 70% sounds good — until you
see that users acquired in Q1 retain at 85% and users acquired in Q3
retain at 50%. The aggregate hides the Q3 problem.

Cohort analysis reveals what aggregates conceal: how different groups of
users retain over time, which acquisition channels produce the best long-term
customers, and whether product changes are actually improving retention.

Andrew Chen of a16z: "The single most important metric is cohort retention
curves that flatten." A steep initial drop followed by a flat curve = PMF
for a defined user segment. Continued decline = no PMF.

---

## The cohort retention table

The fundamental output of cohort analysis. Rows are cohorts (usually
weekly or monthly signup groups). Columns are time periods (Week 1, Week 2,
Week 4, Week 8...). Each cell shows the percentage of the cohort still
active at that time period.

**Reading the table:**

Healthy productivity SaaS cohort pattern:
```
Cohort    W1    W2    W4    W8    W12
Jan       100%  55%   35%   28%   26%
Feb       100%  58%   37%   30%   29%
Mar       100%  61%   40%   33%   31%
Apr       100%  64%   43%   36%   -
```

This shows: a drop after Week 1 (expected — not all users return after
signup), then the curve flattening around Week 8–12. Each successive cohort
retains slightly better — product improvements are working.

Unhealthy pattern:
```
Cohort    W1    W2    W4    W8    W12
Jan       100%  45%   20%   8%    3%
Feb       100%  43%   18%   7%    2%
```

Continued decline through W12 with no flattening = no retained user base,
no PMF. The product is not creating habits.

---

## The three cohort types

### 1. Acquisition cohorts
Group users by when they signed up. Shows how retention differs across
signup periods. Answers: "Are newer cohorts retaining better than older
ones?" (Are product improvements working?)

### 2. Behavioural cohorts
Group users by actions they took. "Users who completed onboarding vs
those who didn't." "Users who invited a teammate vs solo users."

Behavioural cohorts reveal which actions predict retention — the aha moment
analysis. If users who invited a teammate in Week 1 retain at 45% vs 12%
for those who didn't, inviting a teammate is a strong aha moment candidate.

### 3. Channel cohorts
Group users by acquisition source. "Users from organic search vs paid ads
vs referral vs Product Hunt."

Channel cohorts reveal whether different acquisition channels produce
fundamentally different users — in terms of both retention and ARPU.
Product Hunt users often have lower retention than organic search users.
Referral users often have higher retention than paid acquisition.

---

## How to run cohort analysis without a data team

### Using PostHog
PostHog's Retention feature builds cohort retention curves automatically.
Define your cohort event (signup) and the retention event (any login, or
a specific action). The table populates from your event data.

### Using Mixpanel
Mixpanel's Retention report. Same inputs — define the cohort event and
the return event. Stronger visualisation options than PostHog.

### Using a spreadsheet (for early stage)

Export your user data with signup date and last active date. Group users
by signup month. For each subsequent month, count users who were still
active. Calculate as % of cohort. Build the table manually.

This is tedious but works at small scale and builds genuine intuition for
the data.

### Using SQL

For direct database analysis:

```sql
WITH cohorts AS (
  SELECT
    user_id,
    DATE_TRUNC('month', created_at) as cohort_month
  FROM users
),
activity AS (
  SELECT
    user_id,
    DATE_TRUNC('month', event_date) as activity_month
  FROM events
)
SELECT
  c.cohort_month,
  DATEDIFF('month', c.cohort_month, a.activity_month) as months_since_signup,
  COUNT(DISTINCT c.user_id) as cohort_size,
  COUNT(DISTINCT a.user_id) as retained_users,
  COUNT(DISTINCT a.user_id) * 100.0 / COUNT(DISTINCT c.user_id) as retention_rate
FROM cohorts c
LEFT JOIN activity a ON c.user_id = a.user_id
GROUP BY 1, 2
ORDER BY 1, 2
```

---

## Acting on cohort analysis

### If retention is declining with each cohort:
- Your acquisition is bringing lower-quality users (channel mix problem)
- Your product changes are negatively affecting retention
- Your onboarding is degrading as the product becomes more complex
- Investigate: compare new cohorts to old cohorts — what's different?

### If retention is flat (not improving with each cohort):
- Product improvements aren't reaching the retention driver
- The activation milestone is not predictive of long-term retention
- Consider: what do your retained users do that churned users don't?

### If retention curves aren't flattening (continued decline):
- No defined retained user segment exists yet
- PMF not established — product changes are the priority before growth
- Run qualitative research: interview the 20% of users who ARE retained.
  What's different about them?

### If newer cohorts retain better than older ones:
- Product improvements are working
- This is the right signal to increase acquisition investment
- The improving trend will eventually reach a plateau — identify it

---

## Retention benchmarks by product type

| Product type | Month 1 | Month 3 | Month 6 | Month 12 |
|-------------|---------|---------|---------|----------|
| Daily use (Slack, Linear) | 50–60% | 40–50% | 35–45% | 30–40% |
| Weekly use (Monday.com) | 40–50% | 30–40% | 25–35% | 20–30% |
| Monthly use (reporting tools) | 30–40% | 20–30% | 15–25% | 12–20% |

---

## Output format

1. Define the cohort and retention events for the specific product
2. Build the cohort table from available data
3. Identify the retention curve shape — flattening, declining, or improving
4. Segment by acquisition channel — are different sources producing different retention?
5. Run a behavioural cohort — users who took the aha moment action vs those who didn't
6. Set retention targets by cohort month based on benchmarks
