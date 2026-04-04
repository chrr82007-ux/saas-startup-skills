---
name: saas-viral-loops
description: >
  Use this skill whenever a SaaS founder needs to design, audit, or improve
  viral and referral mechanics within their product. Trigger on: "how do I
  make my product viral", "viral loop", "referral program", "how do I get
  users to invite teammates", "product virality", "viral coefficient", "K
  factor", "how does Notion spread", "how did Slack grow", "word of mouth
  growth", "invite mechanics", "how do I build sharing into my product",
  "viral feature design", "how do I engineer virality", "network effects",
  "collaboration invites", "how do I get users to share my product", "powered
  by badge", "referral incentives", "built-in referral loop", "how to add
  virality to SaaS", or any question about designing product mechanics that
  cause existing users to bring in new users. Covers viral coefficient
  calculation, the five virality archetypes, referral program design, and
  real examples from Notion, ClickUp, Calendly, Typeform, and Dropbox.
---

# SaaS Viral Loops

## The viral loop defined

A viral loop is a mechanism where using the product causes new users to
encounter and sign up for the product. It is distinct from word of mouth
(which is organic and undesigned) — a viral loop is deliberately engineered
into the product experience.

The key property: **the loop is triggered by the user doing their job,
not by asking users to promote the product.** Users who share a Notion
page are not marketing Notion — they're sharing their work. The marketing
is a side effect of the job.

This distinction matters because asking users to share ("tell a friend!")
has low conversion. Designing the product so that using it naturally
exposes it to others has high conversion because the context is genuine.

---

## The viral coefficient (K-factor)

The viral coefficient (K) measures how many new users each existing user
brings in on average.

```
K = (average invitations sent per user) × (invitation acceptance rate)
```

**K > 1:** true viral growth. Each user brings in more than one new user.
The user base grows exponentially without external acquisition. Rare and
usually temporary.

**K = 0.5–1:** strong referral contribution. Half to all users are acquired
through existing users. Significantly reduces paid CAC.

**K = 0.1–0.5:** typical range for productivity SaaS. Virality supplements
but does not replace other acquisition channels.

**K < 0.1:** negligible viral contribution. Growth depends entirely on
external channels.

**Improving K:** you can improve K by either increasing invitations sent
(better collaboration triggers, easier invite flows) or improving acceptance
rates (better landing pages, clearer value proposition, social proof in
invite emails).

---

## The five virality archetypes

### 1. Collaboration virality
The product requires or benefits from multiple users working together.
Every collaboration event is an acquisition opportunity.

**Mechanic:** user creates content or workflow → needs a teammate to
collaborate → sends an invite → teammate signs up → teammate experiences
value → teammate invites their contacts → loop continues.

**Examples:** Notion (share a page), Google Docs (share a document),
Figma (invite to a design file), Monday.com (add a team member to a board).

**How to engineer it:** identify every task in your product that is better
done with another person. Add an "invite a collaborator" CTA at the exact
moment of that task. Remove every friction point from the invite flow.

### 2. Viral content/output virality
The product creates output that is shared externally, and that output
carries the product's branding.

**Mechanic:** user creates something in the product → shares it with
non-users → non-users encounter the product brand → some sign up →
cycle continues.

**Examples:**
- Notion: publicly shared pages indexed by Google and shared on social
- Calendly: booking links (every meeting invite contains a Calendly link)
- Typeform: surveys sent to respondents who see the Typeform brand
- ClickUp: shared status dashboards with "Made in ClickUp" attribution
- Beehiiv: newsletter footers with "Built on Beehiiv"

**The viral coefficient of this mechanic:** Calendly estimates that each
shared booking link is seen by 4–6 non-users, with a 5–10% signup rate.
At scale, this generates significant organic acquisition with zero effort
from the user.

**How to engineer it:** identify every piece of output your product creates
that users share externally. Add tasteful branding to that output. Make
it removable on paid plans (this becomes an upgrade incentive).

### 3. Integration virality
Your product integrates with another product, and the integration exposes
your brand to users of the other product.

**Examples:**
- Slack apps: when a team installs a Slack integration, every team member
  sees it
- Zapier: your product listed in Zapier's app directory is seen by millions
  of potential users
- Chrome extensions: visible in the browser across every website

**How to engineer it:** build integrations with products that have large,
overlapping user bases. Prioritise integrations where your brand is visible
to the partner's users, not just functional for the person who installed it.

### 4. Incentivised referral virality
Existing users actively refer new users in exchange for a reward.

**Examples:**
- Dropbox's 500MB additional storage for every referred user (grew from
  100K to 4M users in 15 months)
- ClickUp's referral credit program
- Notion's referral program (credits toward paid plan)

**The economics:** the referral reward must be less than your CAC through
other channels. If CAC via paid ads is $150 and a referral reward costs
$15 in credits, referrals are dramatically cheaper.

**Design principles:**
- Reward both sides (referrer AND referee) — double-sided incentives
  convert 2–3x better than one-sided
- Make the reward immediately valuable (account credits, features, storage)
- Trigger the referral ask at peak satisfaction (just after the user
  completes onboarding, achieves their first win)
- Remove friction — a shareable link is better than a form

**What Dropbox did:** simplified the referral to a single shareable link.
No form, no email required. Just "copy this link, share it, get storage
for every signup." Conversion rate was exceptional because the mechanic
matched how people actually share things.

### 5. Community virality
Users form communities around the product. Community members recruit other
members who become product users.

**Examples:**
- Notion's ambassador program (300+ ambassadors running local groups)
- Figma's community of designers sharing files
- ClickUp's Facebook group (100K+ members)
- Linear's Twitter/X following

**How to engineer it:** identify the power users who are already talking
about your product publicly. Reach out, give them early access, recognise
them publicly, give them tools to evangelise (templates, resources, co-
marketing). Don't build the community yourself — cultivate the community
your users are already building.

---

## Designing a referral program from scratch

### Step 1: Choose the reward type

**Bilateral credit (most effective for SaaS):**
Referrer gets $X credit toward subscription. Referee gets $X credit or
extended trial. Both sides win. Best for products with subscription revenue
to credit against.

**Feature unlock:**
Referrer unlocks a premium feature (additional storage, more seats, an
AI feature). High perceived value, low actual cost. Good for early-stage
before subscription revenue is significant.

**Cash payment:**
Referrer receives a cash payment per successful referral. High motivation
but also highest cost. Best for high-ARPU products where CAC supports it.

**Tier upgrade:**
Accumulate enough referrals → upgrade to next tier free for a period.
Notification about tier proximity drives referral bursts.

### Step 2: Define "successful referral"

A referral should only reward when the referred user has reached a
meaningful activation milestone — not just signed up. Rewarding on signup
incentivises referrers to refer anyone, including low-quality users. Reward
on:
- First paid subscription (most conservative, highest quality)
- Completion of onboarding checklist (balances quality and volume)
- Activation milestone (e.g., created first project and invited a teammate)

### Step 3: Build the mechanics

Minimum referral program infrastructure:
- Unique referral link per user (generated automatically on signup)
- Referral dashboard in the product (shows clicks, signups, rewards earned)
- Automated reward delivery (credits applied immediately on qualification)
- Share copy pre-written for email, Twitter/X, LinkedIn
- Trigger the referral CTA at the right moment (post-onboarding, post-
  first win, at plan upgrade)

Tools: Rewardful, GrowSurf, PartnerStack, or custom-built with Stripe
for credit management.

### Step 4: The ask timing

**When to ask for a referral:**
- Immediately after the user completes their first meaningful action
- When the user upgrades (peak satisfaction)
- When the user leaves a positive review or NPS score of 9–10
- After a power user milestone ("You've created 50 projects — you're
  clearly getting value. Know someone else who would benefit?")

**When not to ask:**
- On first login (before the user has experienced value)
- When the user encounters a bug or support issue
- Generically in newsletters without context

---

## The invite flow: every step lost is conversion lost

The invite flow is the mechanics of getting an existing user to send an
invitation and getting the recipient to sign up.

**Optimal invite flow structure:**

User triggers invite → modal/page with pre-filled invite options →
single input (email or shareable link) → sent → recipient receives branded
email with personalised message ("[Name] invited you to join them on
[Product]") → landing page with social proof and specific context about
why they were invited → one-click signup (Google login) → immediate
value (they're dropped into the project/workspace the inviter shared,
not a blank onboarding flow).

**Every deviation from this path costs conversion.** The most common
mistakes:
- Generic invite email with no context ("You've been invited to [Product]")
- Landing page that sends invitees through standard onboarding instead
  of directly to the shared context
- Requiring email verification before accessing the shared content
- Invite form that requires filling in multiple fields

---

## Measuring viral loop performance

Track these metrics weekly:

| Metric | Definition | Target |
|--------|-----------|--------|
| Viral coefficient (K) | Invites sent × acceptance rate | 0.3–0.7 |
| Invite send rate | % of activated users who sent ≥1 invite | 20%+ |
| Invite acceptance rate | % of invites that result in signup | 15–25% |
| Referral contribution | % of new signups from referral | 20–40% |
| Referral CAC | Cost per referred customer (reward value) | <50% of paid CAC |

---

## Output format for this skill

When applying this skill to a specific product:

1. **Identify which virality archetypes apply** — which of the five can
   be engineered into this specific product?
2. **Map existing viral touchpoints** — every moment where a non-user
   currently encounters the product
3. **Design the primary viral loop** — specific mechanic, trigger, and
   reward
4. **Spec the invite flow** — step by step, from trigger to signed-up
   new user
5. **Define the referral program structure** — reward type, qualification
   event, reward amount
6. **Set K-factor target** — with quarterly milestones
