---
name: saas-pricing-tiers
description: >
  Use this skill whenever a SaaS founder needs to design, structure, review, or
  reconsider their pricing tiers. Trigger on: "what should my pricing look like",
  "how do I structure my plans", "what should I put in each tier", "free vs paid
  tier", "what should be gated", "how many pricing plans should I have", "what
  features go on each plan", "should I have a free plan", "designing my pricing
  page", "what do I charge", "how should I price my product", "pricing tiers",
  "plan structure", "what to include in free tier", "what to gate behind paywall",
  "upgrade triggers", "collaboration limits", or any question about which features
  belong in which plan. Also trigger when the user is approaching a beta launch
  and hasn't finalised pricing. This skill provides a data-backed framework drawn
  from how Notion, ClickUp, Monday.com, Asana, Airtable, and Linear actually
  structure their tiers, plus the psychological and strategic principles behind
  each decision.
---

# SaaS Pricing Tiers

## The core principle: never gate the aha moment

The single rule that overrides everything else: **users must experience your product's core value before hitting any paywall.** If the upgrade wall appears before the user understands why the product matters, they leave. If it appears after they've built a habit, they convert.

Gate features that scale with team growth. Use usage limits as natural upgrade triggers — not artificial feature walls that block value delivery.

---

## The standard four-tier architecture

Every major productivity SaaS converges on the same structure. Deviate with a specific reason.

### Tier 0 — Free
**Purpose:** Acquisition. Get users in. Let them reach the aha moment.

What belongs here:
- Core functionality — unlimited (no time limit, no gimmicks)
- Solo or very small team use (1-2 seats, or unlimited seats with capped usage)
- Basic integrations (Google Calendar, Slack)
- Community/email support only
- Branded output (e.g. "Powered by [Product]" on exports/embeds)

What to gate immediately (upgrade triggers):
- **Collaboration limits** — the most natural upgrade trigger in productivity SaaS
- Storage cap (small — 60MB at ClickUp, 1,000 blocks at Notion)
- History/version limits (7-day activity log, 30-day version history)
- Advanced views (Gantt, Timeline, Calendar — gate these)
- Automations (allow 0 or 1 per month on free)
- Guest/external user access
- Priority support

The critical insight: **the free limit must be one that individual users rarely hit but growing teams always do.** If your limit frustrates solo users before they experience value, you've miscalibrated.

---

### Tier 1 — Pro / Starter (first paid tier)
**Purpose:** Convert activated individuals and small teams. This is the workhorse tier.

Target price: **$8–$16/user/month** (annual). Position well below Asana ($10.99) and above linear ($6.40) if targeting a general audience.

What gets unlocked:
- Unlimited storage or substantial increase
- Full version history (unlimited or 6 months)
- All core views (Gantt, Timeline, Calendar, Kanban)
- Basic automations (50–200 actions/month)
- Basic reporting/dashboards
- File attachments at reasonable limits
- Guest access (limited — 2-5 guests)
- Standard integrations
- Priority email support

Gate into Tier 2 (do not include here):
- Advanced automations
- Custom fields/properties beyond a cap
- Admin controls and permission management
- SSO
- API access at scale
- Advanced reporting
- Unlimited guests

---

### Tier 2 — Business (second paid tier)
**Purpose:** Convert teams that have fully adopted the product. The highest-revenue tier for most SaaS companies. 60–70% of paid customers should land here.

Target price: **$14–$25/user/month** (annual). The decoy effect makes this the natural choice when anchored against enterprise.

What gets unlocked:
- Advanced automations (unlimited or very high cap)
- Advanced reporting and analytics
- Unlimited guests/client access
- Admin controls — user permissions, role management
- Workload management / resource planning
- API access at full rate limits
- Time tracking
- Custom branding / white-labelling (light)
- Dedicated customer success manager (for larger accounts)
- Phone/chat support

Gate into Enterprise (do not include here):
- SSO/SAML
- SCIM provisioning
- Audit logs
- Data residency / HIPAA / SOC 2
- Contract and invoicing
- SLAs
- Custom security reviews

**AI features**: In 2025–2026, AI is the primary new Business-tier differentiator. Bundle AI into Business and above (as Notion did in May 2025), or charge as a separate add-on ($7/user/month as ClickUp does with ClickUp Brain). Never include AI on Free — the cost margin won't support it.

---

### Tier 3 — Enterprise
**Purpose:** Land large accounts. Unlock 10x+ deal sizes. This tier sells itself to IT and procurement, not end users.

Pricing: **Custom (contact sales).** Do not publish a price. Typical range: $25–$50+/user/month with 3-year contracts and volume discounts.

What gets unlocked:
- SSO/SAML and SCIM provisioning
- Audit logs and advanced security
- Data residency (EU, US)
- HIPAA/SOC 2 compliance
- Custom contracts and invoicing (Net 30/60)
- Dedicated account manager + SLA
- Custom onboarding and training
- Unlimited API access
- Advanced admin controls (IP allowlisting, session management)
- Custom integrations

Introduce enterprise pricing when: you have at least 3 customers paying $1,000+/month AND your product is genuinely being used company-wide at any customer. Don't create enterprise until you've validated what enterprise buyers actually need — talk to them first.

---

## Benchmarks: what the leaders actually charge

| Company | Free | Tier 1 | Tier 2 | Annual Discount |
|---------|------|--------|--------|----------------|
| Notion | Unlimited pages (solo) | Plus: $10/user/mo | Business: $20/user/mo | ~17% |
| Monday.com | 2 seats, 3 boards | Basic: $9/seat/mo | Standard: $12/seat/mo | ~18% |
| ClickUp | Unlimited tasks/members | Unlimited: $7/user/mo | Business: $12/user/mo | ~30% |
| Asana | 10 users, basic features | Starter: $10.99/user/mo | Advanced: $24.99/user/mo | ~20% |
| Airtable | 1,000 records/base | Team: $20/seat/mo | Business: $45/seat/mo | ~17% |
| Linear | 250 active issues | Standard: $6.40/user/mo | Business: ~$10/user/mo | 20% |

**Annual discount sweet spot:** 15–25%. ClickUp's aggressive 30% discount prioritises cash flow and retention (annual customers have dramatically lower churn). Go below 15% and the incentive is too weak to move buyers.

---

## The collaboration cliff: your primary upgrade trigger

Every winning productivity SaaS uses the same mechanism. Individual users rarely hit the free limit. Teams always do.

Real examples:
- Notion: 1,000 blocks per workspace (free team) — enough to get started, painful at scale
- ClickUp: 60MB storage — irrelevant until teams upload files regularly
- Airtable: 1,000 records per base — hit immediately in real workflows
- Asana: 10 users — any real team exceeds this
- Linear: 250 active issues — engineering teams hit this in a single sprint cycle

**Calibrate your own collaboration cliff:**
1. Look at the average session in your product. What does a power user do in a week?
2. Set the free limit at 30–40% of what a single power user does in a week.
3. Set the paid limit at 5–10x the free limit so the upgrade feels like headroom, not just permission.

---

## Upgrade trigger design

Don't wait for users to hit a wall and bounce. Design upgrade triggers as moments of success, not moments of failure.

**What works:**
- "You've used 80% of your storage — upgrade to keep building" (progress trigger)
- "Your team has grown to 3 members — unlock collaboration features" (team growth trigger)
- "You've created 5 automations this month — Business plan has unlimited" (usage trigger)
- Locking a genuinely valuable feature behind a one-click trial of the paid tier (reverse trial)

**What doesn't work:**
- Disabling existing functionality mid-task
- Showing a generic upgrade modal with no context about what they'd gain
- Hitting the wall on first session (calibration failure)
- Gating features that should be in free to seem more premium

---

## Pricing model decision: per-seat vs usage-based vs hybrid

For productivity SaaS specifically:

**Per-seat** is the default and correct starting point. Simple, predictable, scales naturally with team adoption. Monday.com, Asana, and Linear use pure per-seat.

**Hybrid (per-seat base + usage-based add-ons)** is the 2025–2026 standard. Charge per seat for core access; charge usage-based for AI, automations, storage, and API calls. Maxio reports hybrid models achieve 21% higher median growth than pure per-seat. ClickUp's $7/user/month ClickUp Brain add-on is a textbook example.

**Usage-based only** — avoid for productivity SaaS at early stage. Unpredictable for customers, unpredictable for you. Introduce gradually once you understand consumption patterns.

---

## How many tiers?

**Start with three: Free → Pro → Enterprise.**

Add a Business/Team tier only when you have clear evidence that a meaningful segment of users needs more than Pro but won't pay enterprise. Monday.com launched with this three-tier structure before adding a mid-tier when they had the data to justify it.

Research consistently shows **3–4 tiers are optimal.** Fewer than 3 and you leave LTV on the table. More than 4 and decision paralysis drops conversion rates.

---

## What to test first

If you're pre-launch or in beta, do not over-engineer pricing. Validate these three things before optimising anything:

1. **Does the free tier create genuine aha moments?** (if not, gates are irrelevant)
2. **Do paying beta users convert without friction?** (50% lifetime discount is a valid beta lever)
3. **Where do free users actually hit limits?** (watch session recordings — the real cliff may differ from your assumed one)

Price Intelligently data: a 1% improvement in pricing yields an 11% profit improvement. Pricing iteration is one of the highest-ROI activities in early SaaS. Revisit every 6 months minimum.

---

## Output format for this skill

When applying this skill to a specific product:

1. **Confirm the product's aha moment** — what action does a user take that makes them say "I need this"?
2. **Map the collaboration cliff** — what natural usage limit makes the most sense for this product?
3. **Propose a specific tier structure** with named plans, specific price points, and a feature allocation table
4. **Flag upgrade trigger copy** — the exact message shown when users approach limits
5. **Recommend annual discount** — default to 20% unless there's a reason to deviate
6. **Call out what NOT to gate** — features that should remain free to protect the aha moment
