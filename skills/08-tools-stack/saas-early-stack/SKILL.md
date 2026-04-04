---
name: saas-early-stack
description: >
  Use this skill whenever a SaaS founder at early stage needs to choose
  the right tools for running their business. Trigger on: "what tools should
  I use", "early stage SaaS stack", "startup tools", "what CRM should I use",
  "what analytics tool", "what email tool", "what support tool", "best tools
  for early stage SaaS", "what do I need to run my SaaS", "tool stack for
  startups", "cheap tools for SaaS", "free tools for startups", "PostHog
  vs Mixpanel", "what billing tool", "Stripe alternatives", "intercom for
  startups", "tools under $200 a month", or any question about which tools
  to use when running a SaaS company with limited budget and a small team.
  Covers the essential stack from billing to analytics to support to CRM,
  with specific recommendations for pre-$1M ARR stage.
---

# Early-Stage SaaS Tool Stack

## The principle: use tools that make you faster, not tools that impress

Every tool has a cost beyond its subscription price: setup time, maintenance,
integration complexity, and switching cost. At early stage, the right tool
is the one that solves the problem with minimum friction — not the enterprise-
grade solution you'll need in three years.

---

## The essential early-stage stack (pre-$1M ARR)

### Payments & Billing
**Stripe** — the default choice. 2.9% + 30¢ per transaction. Handles
subscriptions, one-time payments, invoicing, and revenue recognition.
Best-in-class developer experience. The standard for SaaS billing.

Alternative: **Lemon Squeezy** ($0 monthly + 5% + 50¢) or **Paddle**
(5% + 50¢) — both act as Merchant of Record, handling global tax compliance
automatically. Better for founders who want zero tax headaches. Slightly
higher fees than Stripe but remove significant operational complexity.

### Product Analytics
**PostHog** — free up to 1M events/month. Open source. Includes product
analytics, session replay, feature flags, and A/B testing in one platform.
The best value stack for early-stage. No need for separate Hotjar, LaunchDarkly,
or basic A/B testing tool.

Alternative: **Mixpanel** — free up to 20M events for startups (< $8M raised,
< 5 years old). Stronger funnel analysis than PostHog but no session replay.

### Customer Support & In-App Messaging
**Intercom** — $74+/month. Best-in-class product, handles in-app
chat, in-app messages, email sequences, and a help centre. The gold
standard for SaaS support. Expensive but the ROI is high for early-stage
founders who need to stay close to users.

Budget alternative: **Crisp** ($25/month) for live chat + **Loops** for
email. Separate tools but much cheaper.

### Email Marketing & Onboarding Sequences
**Customer.io** — $100+/month. Best behaviour-triggered email for SaaS.
Trigger emails based on in-product actions. Essential for a proper
onboarding sequence.

Budget alternative: **Loops** ($49/month) — simpler than Customer.io
but purpose-built for SaaS email with good behavioural triggering.

### CRM
**HubSpot Free** — unlimited users, up to 1M contacts in the free tier.
Tracks leads, deals, and customer interactions. Sufficient for pre-$1M ARR.
Upgrade to paid only when you have a dedicated sales person.

Alternative: **Notion CRM template** — literally free, works well for
founder-led sales below $1M ARR where complexity is low.

### Internal Documentation & Wiki
**Notion** — $8–16/user/month. The tool the whole industry uses for
internal wikis, project management, and documentation. Use what you're
building (if you're building a workspace tool, there's some irony in
using Notion internally — but also useful for understanding the space).

### Project Management / Engineering
**Linear** — $6.40/user/month. The best issue tracker for small
engineering teams. Fast, clean, opinionated. Used by 45% of YC companies.

Alternative: **GitHub Issues** — free, sufficient for very small teams.

### Design
**Figma** — $12/editor/month. Industry standard for UI/UX design.
Essential if you have a designer. The free tier (3 projects) is sufficient
for solo founders.

### Video Communication & Screen Recording
**Loom** — free up to 25 videos. Essential for async communication with
remote teams and for creating onboarding videos without a production budget.

### Social Media Scheduling
**Typefully** — $15/month. Best for Twitter/X and LinkedIn scheduling.
Worth it if content is a primary acquisition channel.

---

## The complete early-stage monthly cost

| Tool | Monthly cost |
|------|-------------|
| Stripe | 2.9% + 30¢ per transaction |
| PostHog | Free (up to 1M events) |
| Intercom | $74 |
| Customer.io / Loops | $49–100 |
| HubSpot CRM | Free |
| Notion | $16/user |
| Linear | $6.40/user |
| Figma | $12/editor |
| Loom | Free |
| Typefully | $15 |

**Estimated total:** $170–250/month for a 2-person founding team.
This is the minimum viable stack for running a SaaS business professionally.

---

## What NOT to buy yet

**Salesforce:** unnecessary until you have a dedicated sales team and
$3M+ ARR. HubSpot free handles everything before that.

**Amplitude or Mixpanel (paid):** PostHog free covers early-stage
analytics needs. Upgrade only when you need enterprise features.

**Zendesk:** unnecessary until support volume exceeds 50 tickets/day.
Intercom handles support at early stage.

**Any expensive HR/payroll tool:** until you have employees (not contractors),
Gusto ($40/month) is sufficient.

---

## Output format for this skill

When applying this skill to a specific situation:

1. **Assess current stack** — what's being used, what's missing, what's
   redundant
2. **Recommend the minimum viable stack** — for the specific stage and team size
3. **Identify the highest-priority gap** — the missing tool causing the
   most friction or risk
4. **Calculate monthly stack cost** — so the founder knows the total spend
5. **Flag future upgrades** — when each tool should be revisited as the
   company scales
