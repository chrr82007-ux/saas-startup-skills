---
name: saas-plg
description: >
  Use this skill whenever a SaaS founder needs to design, build, or fix a
  product-led growth motion. Trigger on: "product led growth", "PLG", "how
  do I grow without a sales team", "how does Notion grow", "how did ClickUp
  grow so fast", "self-serve growth", "how do I make my product sell itself",
  "PLG flywheel", "product led acquisition", "how do I build virality into
  my product", "bottom up growth", "individual adoption then team", "how do
  I get users to invite teammates", "PLG metrics", "activation rate", "time
  to value", "PLG motion", "free to paid PLG", "how does Linear grow without
  marketing", "product qualified leads", "PQL", "PLG vs sales led", "how do
  I transition from sales led to PLG", or any question about using the product
  itself as the primary acquisition and expansion engine. Draws on how Notion
  reached 1M users with 18 employees, ClickUp bootstrapped to $20M ARR with
  no marketing budget, and Linear built $100M ARR with word of mouth and
  quality alone.
---

# Product-Led Growth (PLG)

## What PLG actually means

Product-led growth is a go-to-market strategy where the product is the
primary driver of acquisition, activation, retention, and expansion —
not sales or marketing. Users discover the product, experience its value,
and convert to paid without requiring a human touchpoint.

PLG is not a feature. It is not a pricing model. It is a fundamental
architectural decision about how growth happens.

The test: can a user find your product, sign up, reach value, and become
a paying customer — all without talking to anyone at your company? If yes,
you have PLG infrastructure. If not, you have a sales-dependent motion
regardless of what you call it.

---

## Why PLG wins in productivity SaaS

The unit economics are structurally superior:

- **CAC:** PLG CAC is 5–10x lower than sales-led CAC for the same customer
  segment. No SDR sequences, no demo calls, no proposal cycles.
- **Payback period:** PLG SaaS payback periods average 6–12 months vs
  18–24 months for sales-led SaaS.
- **Scale:** a sales team scales linearly with headcount. A PLG motion
  scales with product quality and word of mouth — both have compounding
  returns.
- **Retention:** users who chose the product themselves (vs being sold)
  have higher intrinsic motivation to make it work. Self-serve customers
  churn at lower rates than sales-assisted customers at equivalent ARPU.

The proof: Notion reached **1 million users with 18 employees and zero
outbound sales.** ClickUp hit **$20M ARR in under two years with no
external marketing budget.** Linear built **$100M ARR with 178 people**
and no traditional sales motion. These are not anomalies — they are PLG
executed correctly.

---

## The PLG flywheel

PLG is not a funnel. It is a flywheel — a self-reinforcing cycle where
each stage feeds the next.

```
Acquisition → Activation → Retention → Expansion → Referral → Acquisition
```

**Acquisition:** users discover the product organically (SEO, word of
mouth, shared content, Product Hunt, community).

**Activation:** users reach the aha moment — the specific action that
makes them say "I need this." They experience core value in the first
session.

**Retention:** the product becomes part of the user's daily or weekly
workflow. Habit is formed. Switching cost accumulates.

**Expansion:** individual users invite teammates. Usage grows within
the account. The collaboration cliff triggers an upgrade.

**Referral:** satisfied users recommend the product. Shared content
(Notion pages, ClickUp embeds) exposes non-users to the product. The
cycle restarts.

Each stage of the flywheel must be deliberately engineered. A PLG motion
with a broken activation stage (users don't reach the aha moment) will
spin the flywheel slowly regardless of acquisition volume.

---

## The four PLG levers

### 1. Frictionless acquisition

Every signup step that requires effort loses users. The target: zero to
product in under 60 seconds.

- No credit card required (removing CC requirement increases signups
  17–33%)
- Social login (Google, GitHub) — one click vs form fill
- No email verification wall before first product experience
- Mobile-responsive signup flow
- Immediate product access on signup — no "you'll receive an email" delays

Notion's signup: click "Get Notion free" → Google login → workspace name
→ inside the product. Four steps, under 30 seconds. Every additional
step costs conversion.

### 2. Fast time-to-value

Time-to-value (TTV) is the elapsed time between signup and the user
experiencing their first genuine win. The target for productivity SaaS:
**under 10 minutes for the first aha moment.**

The benchmark: average TTV across SaaS is 1 day, 1 hour, and 54 minutes.
Every minute you shave off TTV directly improves activation rates.

Tactics that reduce TTV:
- Templates that provide instant populated content (Notion's killer move)
- Onboarding checklists with 3–5 steps, each completable in under 2 minutes
- Pre-filled example data so the product doesn't look empty on first load
- Progressive disclosure — surface the most valuable features first, hide
  advanced complexity until users are ready
- Contextual prompts that guide users toward the aha moment without
  forcing a linear tour

### 3. Viral product mechanics

Virality means the product itself generates new user acquisition as a
side effect of existing users doing their jobs.

**Collaboration invitations:** the user's job requires inviting someone
else. Every invite is an acquisition touchpoint. Notion, ClickUp, Asana,
and Monday.com all depend on this mechanic.

**Shared output:** when a user shares something they created in the product,
non-users encounter the product. Notion's public pages, Calendly's booking
links, and Typeform's forms all do this. The product's brand is visible on
every shared artefact.

**Network effects:** the product becomes more valuable as more people in
an organisation use it. Pure network effects (the product is worthless
without others) are rare — more common is the "team network effect" where
collaboration features improve with adoption.

**Embed and referral mechanics:** "Built with [Product]" attribution on
public-facing outputs, referral programs that reward existing users for
bringing in new ones, API integrations that expose the product to new
audiences.

### 4. The collaboration cliff (expansion trigger)

The collaboration cliff is the usage limit or feature gate that creates
natural pressure for teams to upgrade. Designed correctly, it converts
organic team growth into recurring revenue without sales involvement.

The cliff must:
- Be something individual users almost never hit
- Be something growing teams always hit
- Appear at the moment of maximum engagement (when users are most invested)
- Feel like a natural next step, not a punishment

Notion (1,000 blocks per team workspace), ClickUp (60MB storage), Asana
(10 users), Linear (250 active issues) — all designed to this specification.

---

## PLG metrics: what to measure

### The activation funnel

```
Signups → Activated users → Retained users → Paying customers
```

Track conversion at each stage separately. The problem is almost always
at one specific transition — find it and fix it before optimising elsewhere.

**Activation rate:** percentage of signups who complete your defined
activation milestone (e.g., "created first project AND invited one
teammate within 7 days"). Industry median: 25–36%. Top quartile: 45%+.

**Time to activate:** median time from signup to activation milestone.
Target: under 24 hours. Linear's activation is measured in minutes.

**Day 1, Day 7, Day 30 retention:** percentage of activated users still
active after each period. Healthy PLG SaaS: D1 >40%, D7 >20%, D30 >10%.

**DAU/MAU ratio:** daily active users as a percentage of monthly active
users. Measures habit formation. B2B SaaS benchmark: 13%. Top performers
in daily-use categories: 30%+.

**Product-qualified leads (PQLs):** users who have hit specific behavioural
signals that predict conversion (e.g., used 3+ core features, invited a
teammate, hit a usage limit). PQLs are the input to any sales-assist motion.

### The viral coefficient

Viral coefficient (K) = (invitations sent per user) × (invitation
acceptance rate).

- K > 1: viral growth (each user brings in more than one new user on average)
- K = 0.5–1: strong word of mouth, supplemental to other channels
- K < 0.5: product is not self-spreading — acquisition depends on external channels

Most productivity SaaS operates at K = 0.3–0.7. True K > 1 viral growth
is rare and temporary. Design for K = 0.4–0.6 as a sustainable contribution
to the growth mix.

---

## PLG by stage

### Pre-PMF ($0–$500K ARR)

Focus: learn, not scale. PLG infrastructure at this stage is about removing
friction from user discovery and eliminating the barriers to experiencing
core value.

Must-haves:
- Self-serve signup with no credit card required
- Working onboarding that reaches the aha moment
- Basic analytics to understand where users drop off (PostHog is sufficient)

Do NOT build: referral programs, viral loops, complex PQL scoring. These
require volume to work. At 100 users, build the product.

### Early growth ($500K–$2M ARR)

Focus: activate and retain before scaling acquisition. If you scale
acquisition before activation is solid, you fill a leaky bucket faster.

Build:
- Defined activation milestone (the specific action that predicts retention)
- Activation rate tracking by cohort
- Email onboarding sequence triggered by activation state
- First collaboration/invite mechanic
- Template library (even 10 templates dramatically improves activation)

### Growth stage ($2M–$10M ARR)

Focus: compound the flywheel. Every stage should feed the next.

Build:
- PQL model and scoring
- Sales-assist motion layered on top of self-serve
- Referral program
- Integration ecosystem (each integration is a distribution channel)
- Community (extends the flywheel beyond the product)

---

## How the leaders built their PLG motions

### Notion
Started as fully free for individuals. Zero marketing spend. The PLG
motion: individual users created and shared pages publicly → pages ranked
in Google → new users discovered Notion through shared content → they
signed up → they invited teammates → teams upgraded. **95% organic
traffic.** The product was the marketing department.

### ClickUp
Bootstrapped to $20M ARR with what founder Zeb Evans called "zero
marketing budget." Their motion: generous free tier (unlimited tasks,
unlimited members) → SEO-driven blog content → competitor comparison
content → users switched from Asana/Monday → they brought their team →
team upgraded. Six PLG pillars: stellar onboarding, aggressive SEO,
referral mechanics, bold brand marketing, rapid feature shipping, and
community building.

### Linear
Waitlist → closed beta → word-of-mouth launch. No cold outreach, no
paid ads, no AppSumo. Built entirely on Twitter/X reputation of the
founders and "building in public" transparency. 10,000 waitlist signups
before launch. Launched to raving users who had been waiting for months.
Result: every YC company talks about Linear. **45% of YC companies** use
it. PLG through cult product quality.

---

## Output format for this skill

When applying this skill to a specific product:

1. **Audit the current PLG motion** — identify where the flywheel is
   broken (acquisition, activation, retention, expansion, or referral)
2. **Define the activation milestone** — the specific action that predicts
   30-day retention for this product
3. **Calculate the viral coefficient** — estimate K based on current invite
   and referral mechanics
4. **Map the collaboration cliff** — the specific limit that triggers team
   upgrades
5. **Prioritise the next PLG investment** — one lever to fix or build,
   ranked by expected impact
6. **Set the activation rate target** — with a 90-day plan to reach it
