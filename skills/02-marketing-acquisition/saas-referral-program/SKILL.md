---
name: saas-referral-program
description: >
  Use this skill whenever a SaaS founder needs to design, build, launch, or
  optimise a referral program. Trigger on: "referral program", "how do I
  build a referral program", "refer a friend", "referral incentives", "how
  do I reward referrals", "referral marketing", "referral tracking", "how
  does Dropbox referral work", "double-sided referral", "referral CAC",
  "referral conversion", "how do I get users to refer friends", "affiliate
  vs referral", "referral tools", "Rewardful", "GrowSurf", "how do I measure
  referral program success", "referral email", "referral link", or any question
  about building a systematic referral acquisition channel.
---

# SaaS Referral Programs

## The Dropbox benchmark

Dropbox's referral program is the definitive SaaS case study: 500MB of
additional storage for the referrer, 500MB for the referred user. Result:
user growth from 100,000 to 4 million in 15 months — a 3,900% increase.
CAC via referral: effectively zero beyond the storage cost.

The mechanics that made it work: double-sided reward (both parties win),
the reward was immediately valuable and directly relevant to the product,
the sharing mechanic was a single shareable link with no friction, and the
reward was delivered automatically with no manual approval process.

---

## Double-sided vs single-sided rewards

**Double-sided (referrer + referee both receive a reward):** converts
2–3x better than single-sided. Both parties have a reason to act — the
referrer is motivated to share, and the referee is motivated to sign up.

**Single-sided (referrer only):** simpler to implement but significantly
lower conversion. Users feel less good about "pushing" a product on
someone when there's nothing in it for the other person.

**Always use double-sided.** The incremental implementation cost is
negligible and the conversion lift is substantial.

---

## Reward type selection

| Reward type | Best for | Pros | Cons |
|------------|---------|------|------|
| Account credits | Subscription SaaS | Low cost, high perceived value | Only valuable if user intends to upgrade |
| Feature unlock | Feature-rich products | Near-zero cost, drives engagement | Only valuable if the feature is genuinely wanted |
| Extended trial | Trial-based products | Easy to implement | Low perceived value if free tier already exists |
| Storage/usage increase | Tools with consumption limits | Directly relevant to product value | Requires usage-based infrastructure |
| Cash payment | High-ARPU products | Maximum motivation | Highest cost, attracts low-quality referrals |
| Tier upgrade | Multi-tier products | High perceived value | Cannibalises upgrade revenue |

**For most productivity SaaS:** account credits (applied to subscription)
or feature unlocks. Both have near-zero marginal cost and high perceived
value for engaged users.

---

## The qualification event: when does the reward trigger?

This decision determines your referral program's quality and cost.

**On signup (loose):** reward triggers when referred user creates an account.
- Pro: high referral volume
- Con: low quality — many signups never activate. Referrers are incentivised
  to refer anyone, not ideal customers.

**On activation (balanced):** reward triggers when referred user completes
your defined activation milestone (created first project, invited a teammate,
etc.).
- Pro: ensures referred users are genuinely engaged before reward triggers
- Con: some delay before referrer receives reward

**On first payment (tight):** reward triggers only when referred user
makes their first payment.
- Pro: highest quality referrals, lowest fraud risk
- Con: lower referral volume, long delay to reward reduces motivation

**Recommendation:** activation milestone for most SaaS. High enough quality
to prevent abuse, low enough friction to maintain motivation.

---

## Implementation: minimum viable referral program

**Step 1: Generate unique referral links**
Every user gets a unique referral link automatically on signup.
Format: `yourproduct.com/join?ref=USERNAME` or `yourproduct.com/r/CODE`

**Step 2: Track referral attribution**
Store the referral source in the new user's record. Track through to
your qualification event.

**Step 3: Deliver rewards automatically**
Credits applied to account on qualification. No manual approval. Immediate
delivery.

**Step 4: Referral dashboard in product**
Show users: link, clicks, signups, rewards earned. Visibility drives
sharing — users who can see their referral count share more.

**Step 5: Surface the program**
Don't hide it in settings. Show it:
- In the onboarding checklist ("Invite a friend — get $10 credit")
- In a persistent sidebar element
- In the upgrade flow ("Or earn credits by referring friends")
- In the email onboarding sequence (Day 7 email)

**Tools:** Rewardful ($49/month, Stripe-native), GrowSurf ($149/month,
broader integrations), PartnerStack (for affiliate + referral combined),
or custom-built if engineering resources allow.

---

## The referral ask: timing and copy

**Best moments to ask for a referral:**
- Immediately after completing onboarding checklist
- After first meaningful win ("You just saved X hours")
- When NPS score of 9–10 is submitted
- At plan upgrade (peak satisfaction moment)
- Day 7 and Day 30 of email onboarding sequence

**Referral ask copy that works:**

"You're getting real value from [Product]. Know someone else who'd benefit?
Share your link — they get [reward] to get started, and you get [reward]
when they activate."

Short. Specific reward. No pressure. Both parties benefit stated explicitly.

---

## Referral program metrics

| Metric | Target | Action if below target |
|--------|--------|----------------------|
| Referral send rate | 15–25% of active users share | Surface program more prominently |
| Click-through rate | 20–35% of link recipients click | Improve referral landing page |
| Signup conversion | 30–50% of clicks sign up | Improve onboarding for referred users |
| Referral contribution | 20–40% of new signups | Increase reward or improve ask timing |
| Referral CAC | <50% of paid channel CAC | Adjust reward value |

---

## Output format

1. Recommend reward type and amount for both referrer and referee
2. Define the qualification event with reasoning
3. Specify the referral dashboard elements
4. Write the referral ask copy for email Day 7 and in-product prompt
5. Recommend the implementation tool based on current tech stack
6. Set 90-day referral contribution target
