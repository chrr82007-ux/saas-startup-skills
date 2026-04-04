---
name: saas-analytics-stack
description: >
  Use this skill whenever a SaaS founder needs to choose, set up, or improve
  their analytics and instrumentation stack. Trigger on: "analytics stack",
  "product analytics", "which analytics tool", "PostHog vs Mixpanel",
  "Amplitude vs Mixpanel", "how do I instrument my SaaS", "analytics setup",
  "event tracking", "how do I track user behaviour", "analytics for SaaS",
  "Segment", "data pipeline", "tracking plan", "how do I know what users
  are doing", "session recording", "heatmaps SaaS", "feature flags",
  "A/B testing tools", "how do I set up analytics from scratch", "analytics
  early stage", "self-hosted analytics", "privacy-first analytics", or any
  question about the tools and setup for understanding how users engage
  with a SaaS product.
---

# SaaS Analytics Stack

## Instrument early, regret it less

The most expensive analytics mistake: launching without instrumentation
and trying to backfill months of data later. User behaviour data from
day one is irreplaceable. It shows you what early adopters did differently,
where your first cohorts dropped off, and what the product looked like before
you changed it.

Instrument before launch. Even if you don't know what to track, capturing
everything costs less than missing the data you'll need in 6 months.

---

## The analytics stack layers

A complete analytics stack has four layers. Build them in order.

### Layer 1: Product analytics (what users do)

**PostHog** — recommended for early stage
- Free tier: generous (1M events/month)
- Includes: event tracking, session recording, feature flags, A/B testing,
  user surveys, cohort analysis
- Self-hostable for privacy-sensitive products
- Open source
- Best for: pre-$2M ARR, teams who want one tool for everything

**Mixpanel**
- Startup program: 1 billion events free for 1 year (companies <$8M raised,
  <5 years old)
- Strong cohort analysis, funnel visualisation, retention curves
- Better reporting UX than PostHog
- Best for: post-PMF, when you're doing deep funnel analysis

**Amplitude**
- Free tier: 50K monthly tracked users
- Most powerful retention and behavioural analysis
- Best for: growth-stage teams with dedicated data analyst
- More expensive to extract insight from for non-analysts

**Recommendation by stage:**
- Pre-launch → $1M ARR: PostHog (free, all-in-one, self-hostable)
- $1M → $5M ARR: PostHog or Mixpanel (startup program)
- $5M+ ARR: Amplitude or Mixpanel (full feature set, analyst support)

### Layer 2: Session recording and heatmaps (why users do it)

Numbers tell you where users drop off. Recordings tell you why.

**PostHog** includes session recording (if already using PostHog)
**FullStory** — enterprise-grade, expensive
**Hotjar** — affordable, good heatmaps, session recordings ($39+/month)
**Microsoft Clarity** — free, surprisingly good, privacy considerations

**Use case:** when an analytics funnel shows 40% dropout on Step 3 of
onboarding, watch 20 session recordings of users who dropped at Step 3.
The problem becomes obvious in a way the number never would.

### Layer 3: Data pipeline (connecting everything)

As data sources multiply (product, CRM, support, billing, email), you
need a way to route data between tools.

**Segment** — the standard: $0 for low volume, routes data to 300+ destinations
**RudderStack** — open-source Segment alternative, self-hostable
**PostHog** — can serve as a lightweight data hub for small stacks

**When to add a data pipeline:** when you have 3+ data sources that need
to talk to each other. Before that, direct integrations are simpler.

### Layer 4: Business intelligence (aggregating everything)

For cross-source reporting: combine product data, revenue data, support
data, and marketing data into one dashboard.

**Metabase** — open source, self-hostable, free
**Looker Studio (Google)** — free, connects to BigQuery and many sources
**Mode** — good for SQL-comfortable teams ($449+/month)
**Chartio** (acquired by Atlassian) — no longer standalone

**When to add BI:** when you need to answer questions that require combining
data from multiple sources. Typically $2M+ ARR.

---

## The tracking plan: what to instrument

The most common analytics mistake: instrumenting everything without a plan,
producing noisy data you can't interpret.

Build a tracking plan before instrumenting. A tracking plan defines:
- Which events to track
- What properties each event captures
- What question each event answers

### Universal events to track from day one

**User events:**
- `user_signed_up` — properties: plan, source, use_case_from_routing
- `user_logged_in` — properties: session_number
- `user_invited_teammate` — properties: invite_method
- `onboarding_step_completed` — properties: step_name, time_taken

**Core product events (define for your specific product):**
- `[primary_object]_created` — e.g., `project_created`, `task_created`
- `[primary_object]_completed`
- `[collaboration_action]` — e.g., `comment_added`, `file_shared`

**Conversion events:**
- `trial_started`
- `upgrade_clicked` — properties: plan, location_in_app
- `upgrade_completed` — properties: plan, billing_period
- `churn_initiated` — properties: plan, reason (from offboarding survey)

**Feature events (add as features are built):**
- `[feature]_used_first_time`
- `[integration]_connected`
- `template_applied`

---

## Feature flags: ship safely at any stage

Feature flags let you release features to a subset of users before rolling
out to everyone. They are also the infrastructure for A/B testing.

**Tools:**
- **PostHog** — feature flags included in free tier
- **LaunchDarkly** — enterprise-grade, expensive, more control
- **Statsig** — strong for A/B testing with statistical rigor

**Use cases:**
- Roll out a new feature to 10% of users first
- A/B test two versions of onboarding
- Give beta users access to unreleased features
- Immediately disable a feature if it causes issues (kill switch)

Build with feature flags from the start. The ability to roll back a
broken release without a code deploy is worth the setup cost.

---

## Privacy considerations

European SaaS products (and products with European users) face GDPR
requirements on user tracking.

**Cookie consent:** if using client-side tracking, you need cookie consent
for non-essential cookies.

**Self-hosting:** PostHog and RudderStack can be self-hosted so no user
data leaves your infrastructure. Eliminates third-party data transfer GDPR concerns.

**IP anonymisation:** anonymise IP addresses in your analytics tool
settings. Reduces PII risk significantly.

**Data retention:** set data retention policies in your analytics tools.
Don't keep data forever — set 12–24 month retention and clean up automatically.

---

## Output format

1. Recommend the analytics stack for the current stage — Layer 1 and 2 tools
2. Build the tracking plan — define the top 15 events to instrument from launch
3. Design the activation funnel in the analytics tool — the specific events
   and sequence that define the funnel
4. Specify the feature flag setup — which features need flags at launch
5. Define the weekly analytics review — which reports to look at and what
   decisions they should drive
6. Flag any privacy requirements and recommend self-hosting vs cloud
