---
name: saas-pricing-model
description: >
  Use this skill whenever a SaaS founder needs to decide which pricing model
  to use — freemium, free trial, paid-only, or a hybrid. Trigger on: "should
  I have a free plan", "freemium vs free trial", "should I charge from day one",
  "should I require a credit card", "what pricing model should I use", "is
  freemium right for me", "should my product be free to start", "how do
  competitors structure their free access", "should I do a trial or a free tier",
  "reverse trial", "opt-in vs opt-out trial", "paid-only SaaS", "when should I
  go freemium", "free plan strategy", or any question about the fundamental
  structure of how users access the product before paying. This skill provides
  conversion benchmarks, real examples from Notion, ClickUp, Monday.com, Linear,
  and Airtable, and a decision framework for choosing the right model at the
  right stage.
---

# SaaS Pricing Model

## The four models — defined clearly

Before choosing, understand what each model actually means. These are frequently
conflated.

### 1. Freemium
Users get permanent free access to a limited version of the product. No time
limit. No credit card required. Upgrade when they hit limits or want premium
features.

**Examples:** Notion (unlimited pages, solo), ClickUp (unlimited tasks),
Linear (250 active issues), Asana (up to 10 users), Monday.com (2 seats).

### 2. Opt-in free trial
Users get full product access for a fixed period (7, 14, or 30 days) with no
credit card required. After the trial ends, they either convert or lose access.

**Examples:** Most B2B SaaS pre-2018. Less common now for PLG products.

### 3. Opt-out free trial (credit card required)
Users enter payment details upfront, get full access for a trial period, then
are charged automatically unless they cancel. Higher friction at signup but
dramatically higher conversion.

**Examples:** Traditional enterprise SaaS, some SMB tools. Rarely used in
modern productivity SaaS.

### 4. Paid-only
No free tier, no trial. Users pay before accessing the product. Requires
strong brand awareness or a clear referral-driven pipeline.

**Examples:** Basecamp ($299/month flat), some niche B2B vertical tools.

### 5. Reverse trial (hybrid — the 2025 standard)
Users sign up free and immediately get full premium access for 14 days. After
the trial, they downgrade to the permanent free tier rather than losing access
entirely. Best of both worlds: trial conversion psychology plus freemium
retention safety net.

**Examples:** Monday.com (free up to 2 users, 14-day Pro trial on signup),
Notion (full Business trial on signup before settling into free tier).

---

## Conversion benchmarks — the numbers that drive the decision

These are the most important numbers in this decision, Sir. Source: ProfitWell,
ProductLed, Crazy Egg aggregate data.

| Model | Visitor → Signup | Signup → Paid | Notes |
|-------|-----------------|---------------|-------|
| Freemium | 13–16% | 2–5% | High volume, low conversion |
| Opt-in free trial | 8–10% | 17–18% | Lower volume, higher conversion |
| Opt-out trial (CC required) | 2–5% | 48–51% | Low volume, very high conversion |
| Reverse trial | 12–15% | 8–14% | Best balance for PLG |
| Paid-only | 1–3% | 60–80% | Tiny funnel, needs brand |

**The key insight:** freemium generates 2–3x more signups than free trials,
but converts at 5–8x lower rates. The math only works if your product has
strong viral mechanics or very low marginal cost per free user.

ClickUp's data point: **60% of paying customers started on the free plan.**
This is the strongest argument for freemium in productivity SaaS — the free
tier is not charity, it's a long-duration acquisition channel.

---

## Decision framework: which model fits your situation

Work through these four questions in order.

### Question 1: What is your marginal cost per free user?

If free users cost you meaningful money to serve (compute, storage, AI
inference, support), freemium economics deteriorate fast.

- **Near-zero marginal cost** (task managers, note-taking, project boards):
  freemium works well
- **Meaningful marginal cost** (video, AI-heavy features, data processing):
  cap free usage hard or use a reverse trial instead
- **High marginal cost** (transcription, rendering, LLM calls per action):
  paid-only or opt-out trial

### Question 2: How long is your time-to-value?

- **Under 10 minutes to aha moment:** freemium or reverse trial — users
  experience value before any commitment is required
- **10 minutes to a few hours:** opt-in free trial with 14 days — enough
  runway to reach value
- **Days or weeks:** opt-out trial or paid pilot — long time-to-value
  requires real skin in the game from the user
- **Requires setup, data migration, or team coordination:** reverse trial
  with white-glove onboarding

### Question 3: Do you have strong viral / word-of-mouth mechanics?

Freemium lives or dies on organic distribution. If your product:
- Gets shared externally (Notion pages, ClickUp embeds, shared dashboards)
- Invites teammates naturally (collaboration tools)
- Gets mentioned in communities (dev tools, productivity tools)
- Has a visible brand moment (Calendly booking links, Typeform forms)

→ **Freemium is worth the lower conversion rate.** The top of funnel is
doing your marketing.

If none of the above apply, freemium just creates a large pool of users
who never upgrade and never refer. Use an opt-in trial instead.

### Question 4: What stage are you at?

| Stage | Recommended model | Reason |
|-------|------------------|--------|
| Pre-launch / beta | Invite-only (no self-serve) | Validate PMF before scaling |
| Early beta (under 1,000 users) | Freemium or reverse trial | Maximise learning |
| Post-PMF, pre-scale | Reverse trial | Optimise conversion while building |
| Growth stage | Freemium + sales assist | PLG motion feeds sales pipeline |
| Mature | Freemium + enterprise tier | Full spectrum coverage |

---

## How the leaders chose their model

### Notion — Freemium (individual-first)
Started as fully free for individuals. Teams required payment from early on.
The individual freemium tier was their primary acquisition channel — students,
creators, and professionals adopted it personally, then brought it into
workplaces. Result: **95% organic traffic**, near-zero paid acquisition cost
for years. The trade-off: very low free-to-paid conversion on the individual
tier (~2–3%), compensated by enormous volume.

### ClickUp — Freemium (unlimited free tier)
One of the most generous free tiers in productivity SaaS — unlimited tasks,
unlimited members, unlimited storage (capped at 60MB). Calculated bet:
eliminate every reason not to try ClickUp. **60% of paying customers entered
via free.** The free tier is their largest sales team.

### Linear — Waitlist → Closed beta → Freemium
Did not launch freemium immediately. Ran a year-long closed beta via waitlist
(10,000 signups before launch). This created scarcity, prestige, and a
community of evangelists before a single free user existed. Launched freemium
only after validating that the product could retain paying teams. Critical
lesson: freemium is not always the right Day 1 model.

### Monday.com — Reverse trial
Free plan limited to 2 seats (barely usable for teams) plus a 14-day full
Pro trial on signup. Forces teams to experience the full product, then feel
the downgrade. This is why Monday.com has exceptionally high enterprise
conversion rates despite being a consumer-ish product on the surface.

### Airtable — Freemium with hard record limits
Generous free tier (1,000 records per base) that feels unlimited for
exploration but hits a wall the moment any real workflow is built. The limit
is perfectly calibrated: generous enough to validate the product, painful
enough to force the upgrade decision within weeks of real use.

---

## The reverse trial: why it's the 2025 best practice

The reverse trial solves the fundamental tension between freemium (high
volume, low conversion) and free trials (low volume, high conversion).

**How it works:**
1. User signs up — no credit card
2. Immediately gets full premium access for 14 days
3. At day 14, downgraded to permanent free tier (not locked out)
4. Upgrade prompts appear contextually when they hit downgrade limits

**Why it outperforms standard freemium:**
- Users experience premium value before forming habits around free-tier limits
- Downgrade feels like a loss (loss aversion) — more powerful than
  "you could gain X by upgrading"
- Users who don't convert still stay active on the free tier, extending
  the acquisition window indefinitely

**Implementation requirements:**
- Your free tier must still be genuinely useful post-trial (no bait-and-switch)
- Downgrade experience must be graceful — data preserved, nothing deleted
- Re-upgrade prompts must be contextual, not spam

---

## Credit card requirement: when to demand it, when not to

**Never require a credit card for productivity SaaS freemium.** The data is
unambiguous: removing the credit card requirement increases signup rates by
17–33% on average (Totango benchmark). The users lost to friction far outweigh
the conversion lift from forcing intent.

**Do require a credit card when:**
- Your free tier has meaningful marginal cost (AI inference, video processing)
- You're running an opt-out trial model deliberately
- You're targeting enterprise buyers where intent qualification matters more
  than volume

**The hybrid approach:** offer both. "Start free — no card needed" as the
primary CTA. Offer an accelerated full-access option ("Start Pro trial —
enter card, cancel anytime") as a secondary path for high-intent visitors.
Monday.com executes this precisely.

---

## Common mistakes

**Freemium too generous:** free tier so capable that users never need to
upgrade. Basecamp made this mistake in their freemium era and abandoned the
model. Your free tier should create genuine value AND genuine friction.

**Freemium too restrictive:** free tier so limited that users never reach
the aha moment. They churn before understanding why the product matters.
The aha moment must be reachable on free.

**Trial too short:** 7-day trials underperform 14-day trials significantly
for collaboration tools. Teams need time to invite members, establish
workflows, and experience the product together. 14 days minimum; 30 days
for complex products with long setup times.

**Switching models too early:** changing from freemium to paid-only (or
vice versa) mid-growth disrupts existing users, signals instability to
the market, and resets acquisition channels. Choose deliberately and commit
for at least 12–18 months before evaluating.

**Not measuring model performance:** track cohort-level free-to-paid
conversion by signup month. If it's declining, your free tier is too good.
If signups are declining, your free tier is too weak.

---

## Output format for this skill

When applying this skill to a specific product:

1. **Run through the four decision questions** — marginal cost, time-to-value,
   viral mechanics, current stage
2. **Recommend a specific model** with a one-sentence rationale
3. **Define the free tier boundary** — exactly what's included and what's
   gated
4. **Set trial duration** if applicable (7 / 14 / 30 days and why)
5. **Specify the credit card policy** — required or not, and the reasoning
6. **Flag the primary conversion trigger** — the specific moment or limit
   that should prompt the upgrade CTA
