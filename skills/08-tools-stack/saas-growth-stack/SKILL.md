---
name: saas-growth-stack
description: >
  Use this skill whenever a SaaS founder at growth stage ($1M–$20M ARR)
  needs to upgrade or expand their tool stack. Trigger on: "growth stage
  tools", "when to upgrade tools", "Segment setup", "Amplitude vs Mixpanel",
  "HubSpot vs Salesforce", "marketing automation", "data stack for SaaS",
  "when to move to Salesforce", "growth tools", "RevOps tools", "customer
  success tools", "Vitally", "Gainsight", "when to add Segment", "data
  warehouse", "product analytics at scale", "sales engagement tools",
  "Outreach Salesloft", "tools for $5M ARR", "scaling my tool stack",
  or any question about which tools to add or upgrade as a SaaS company
  scales from $1M toward $20M ARR.
---

# Growth-Stage SaaS Tool Stack

## When to upgrade the stack

The early-stage stack (PostHog, HubSpot free, Intercom, Customer.io)
works well up to $1–2M ARR. The signal that an upgrade is needed:

- Analytics: you're running queries that PostHog can't answer (complex
  cohort analysis, multi-touch attribution)
- CRM: your sales team is fighting HubSpot free's limitations or you
  need Salesforce integrations for enterprise customers
- Data routing: you have 5+ tools that need to share user data and
  the manual connections are breaking
- Customer success: you have 200+ paying accounts and a CSM needs a
  health score system

---

## The growth-stage additions ($1M–$10M ARR)

### Data Routing: Segment
**Segment** ($120+/month) — writes user events once, sends them to every
other tool simultaneously (Mixpanel, HubSpot, Intercom, Salesforce, data
warehouse). Eliminates the maintenance overhead of N×N tool integrations.

Add Segment when you have 4+ tools that need the same event data. The
setup cost pays back within weeks in reduced engineering maintenance.

### Product Analytics: Amplitude or Mixpanel (paid)
**Amplitude** ($61–$1,000+/month) — best-in-class for behavioural
cohorts, retention analysis, and product metrics. Strongest for PLG
companies optimising activation and retention.

**Mixpanel** ($28–$833+/month) — strong funnel analysis, slightly
simpler than Amplitude. Good when the primary use is conversion funnel
optimisation.

Upgrade from PostHog when: you need multi-path funnel analysis, complex
behavioural cohorts, or predictive retention modelling.

### CRM Upgrade: HubSpot Paid or Salesforce
**HubSpot Sales Hub Starter** ($45/month) — add when you hire your
first sales rep. Provides sequences, calling, deal tracking, and email
integration that the free tier lacks.

**Salesforce** ($25–300+/user/month) — only necessary at $3M+ ARR with
a dedicated RevOps or sales ops person to maintain it. Salesforce is
powerful and expensive to maintain. Don't migrate too early.

**The migration threshold:** move from HubSpot to Salesforce when you
have 3+ sales reps AND a RevOps person to manage the configuration.
Before that, HubSpot paid is sufficient and much easier to maintain.

### Sales Engagement: Outreach or Salesloft
**Outreach** or **Salesloft** ($100–150/user/month) — automated outbound
sequences, email tracking, call recording. Add when you have an SDR team
doing volume outbound (20+ contacts per day per rep).

Before an SDR team: **Apollo.io** ($49/month) provides prospecting data
and sequences at much lower cost.

### Customer Success: Vitally or ChurnZero
**Vitally** ($200+/month) — CS platform that aggregates product usage,
health scores, and playbooks for customer success managers. Add when
you have 200+ accounts and a dedicated CSM.

At smaller scale: a well-structured HubSpot pipeline with usage data
from PostHog serves the same purpose manually.

### Data Warehouse: BigQuery or Snowflake
Add a data warehouse when: you need to query data across multiple sources
(product usage + billing + support tickets), answer complex business
questions that no single tool can answer, or run your own BI reporting.

**BigQuery** (Google): pay-as-you-go, $5/TB queried. Starts free.
**Snowflake**: more powerful, more expensive. Appropriate at $5M+ ARR.

Connect with **dbt** (data build tool) for data transformation and
**Metabase** ($500/month) or **Looker Studio** (free) for BI visualisation.

---

## The growth-stage stack cost

| Tool | Monthly cost |
|------|-------------|
| Segment | $120 |
| Amplitude or Mixpanel | $100–300 |
| HubSpot Sales (2 reps) | $90 |
| Outreach/Salesloft (2 SDRs) | $200–300 |
| Vitally | $200 |
| BigQuery | $0–50 (usage based) |
| **Total additions** | ~$800–1,100/month |

Added on top of the $200/month early-stage stack: total ~$1,000–1,300/month.

---

## Output format for this skill

When applying this skill to a specific situation:

1. **Assess current stack gaps** — what questions can't be answered with
   current tools?
2. **Prioritise the upgrades** — which tool gap is causing the most
   friction or missed revenue?
3. **Recommend the migration sequence** — in what order to add tools
4. **Estimate setup time** — Segment implementation takes 2–3 weeks;
   Salesforce migration takes 6–8 weeks
5. **Define the success metric** — how will you know the new tool is
   delivering value within 90 days?
