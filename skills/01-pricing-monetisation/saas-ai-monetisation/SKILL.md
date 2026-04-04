---
name: saas-ai-monetisation
description: >
  Use this skill whenever a SaaS founder needs to decide how to price, gate,
  bundle, or monetise AI features within their product. Trigger on: "how do I
  charge for AI", "should AI be free or paid", "AI monetisation", "how do I
  price AI features", "AI add-on pricing", "should I bundle AI into my plans",
  "how do I manage AI costs", "AI usage costs", "LLM costs in SaaS", "how do
  I make AI profitable", "AI credits", "AI tier", "should I charge per AI
  request", "how do ClickUp and Notion charge for AI", "AI upsell strategy",
  "how do I monetise my AI co-pilot", "AI feature gating", "AI in freemium",
  "how much does AI cost per user", "AI margin", "AI infrastructure costs",
  "how do I price an AI assistant", "Scout monetisation", or any question about
  turning AI capabilities into revenue without destroying margin. This skill
  draws on how Notion, ClickUp, Intercom, HubSpot, and the broader SaaS market
  approached AI monetisation in 2024–2026, including real cost benchmarks,
  pricing models, and the bundled vs metered decision framework.
---

# SaaS AI Monetisation

## The fundamental challenge

AI features are different from every other SaaS feature in one critical way:
**they have meaningful marginal cost per use.** A Kanban board costs the same
to serve whether a user moves one card or one thousand. An AI request costs
money every single time it runs — model inference, token processing, compute.

This changes the economics of every pricing decision. Features you'd normally
include in a free tier or bundle into a flat plan now have a cost structure
that must be accounted for. Getting this wrong in either direction kills you:

- **Too generous:** AI feature costs exceed revenue from the tier that
  includes them. You're paying for users to use your product.
- **Too restrictive:** AI adoption is low, which hurts retention (AI users
  churn at 40–60% lower rates) and differentation against competitors who
  are more generous.

The goal is to find the pricing model that maximises AI adoption while
maintaining healthy gross margins (target: 75%+ even with AI costs included).

---

## Real AI infrastructure costs: what you're actually paying

Understanding what AI costs before pricing it is non-negotiable. Most
founders dramatically underestimate per-user AI costs at scale.

### LLM API cost benchmarks (2025–2026)

| Model | Input cost | Output cost | Typical use case |
|-------|-----------|-------------|-----------------|
| Claude Sonnet 4 | $3/M tokens | $15/M tokens | Complex reasoning, writing |
| Claude Haiku 4.5 | $0.80/M tokens | $4/M tokens | Fast tasks, classification |
| GPT-4o | $2.50/M tokens | $10/M tokens | General purpose |
| GPT-4o mini | $0.15/M tokens | $0.60/M tokens | Simple tasks, summarisation |
| Gemini Flash | $0.075/M tokens | $0.30/M tokens | High-volume lightweight tasks |

### What this means per user per month

A "moderate AI user" in a productivity SaaS context (summarising documents,
drafting content, answering questions about their data) typically consumes:

- 50–200 AI requests per month
- 500–2,000 tokens per request (input + output combined)
- Total: 25,000–400,000 tokens per month per user

At mid-tier model pricing (e.g. Claude Sonnet):
- Light user (25K tokens): ~$0.10–0.15/month
- Moderate user (150K tokens): ~$0.60–0.90/month
- Heavy user (400K tokens): ~$1.50–2.50/month
- Power user (1M+ tokens): ~$4–8/month

**The margin implication:** if you charge $10/user/month and a power user
costs you $6–8/month in AI inference alone, your gross margin on that user
collapses. This is why usage caps and model tiering matter.

### Cost reduction strategies

**Model routing** — use cheaper models for simple tasks, expensive models
only for complex reasoning. A summarisation request doesn't need Claude Sonnet.
A nuanced analysis does. Smart routing cuts AI costs by 40–60%.

**Caching** — identical or near-identical queries (e.g., "summarise this
document" on the same document) return cached results. Reduces inference
costs dramatically for common patterns.

**Context management** — trim conversation history aggressively. Sending
100,000 tokens of context history for every message is expensive and usually
unnecessary. Most AI assistants need the last 3–5 turns, not 50.

**Streaming vs batch** — streaming responses feel faster to users but cost
the same. Batch processing identical requests during off-peak hours reduces
cost for background AI tasks.

**Prompt optimisation** — shorter, better-structured prompts produce better
results at lower cost. Poorly written system prompts that are 5,000 tokens
long cost 5x more than a well-crafted 1,000-token equivalent.

---

## The four AI monetisation models

### Model 1: AI bundled into paid tiers (Notion's approach)

AI features are included in specific tiers — typically Business and above.
Free and entry-tier users get no AI. Higher tiers get unlimited or
generously capped AI.

**How Notion does it (post May 2025 restructure):**
- Free: no AI features
- Plus ($10/user): no AI features
- Business ($20/user): AI fully included — writing assistant, summarisation,
  Q&A, translation, autofill
- Enterprise: AI included plus admin controls over AI usage

**Why it works:**
- Clean, simple pricing — customers know what they're paying
- AI becomes the primary reason to upgrade from Plus to Business
- No bill shock from unexpected AI usage
- Encourages AI adoption (no per-request anxiety), which drives retention

**The margin risk:** heavy AI users on Business at $20/user could cost
$5–8/month in inference. At 70–80% of Business plan revenue going to AI
costs for power users, margins compress. Mitigate with model routing and
usage caps that trigger model downgrades rather than hard blocks.

**Best for:** products where AI is a core differentiator, not an optional
feature. Where AI adoption directly drives retention.

---

### Model 2: AI as a separate paid add-on (ClickUp's approach)

AI is an explicit add-on that customers opt into, priced per seat per month
on top of their base plan.

**How ClickUp does it:**
- Any plan: base price ($7–$19/user/month)
- ClickUp Brain AI: +$7/user/month on top of base plan
- Enterprise: custom pricing, Brain included or priced separately

**Why it works:**
- Captures full value from users who heavily use AI
- Base plan economics are unaffected by AI costs
- AI revenue line is visible and scalable
- Customers self-select — only those who value AI pay for it

**The adoption risk:** opt-in add-ons have lower adoption than bundled
features. If only 20% of users enable the AI add-on, 80% of your users
never experience the retention benefits of AI. You're also giving competitors
an opening to say "our AI is included."

**Best for:** products where AI is powerful but genuinely optional — where
non-AI users still get full value from the core product.

---

### Model 3: AI credits / token allowance per tier

Each plan includes a monthly AI credit allowance. Users spend credits on
AI actions. Running out prompts an upgrade or credit purchase.

**How it typically works:**
- Free: 50 AI credits/month (enough to try, not enough to depend on)
- Pro: 500 AI credits/month
- Business: 2,000 AI credits/month
- Enterprise: unlimited or very high cap

**Why it works:**
- Direct alignment between AI cost and AI revenue
- Power users pay more (naturally) through credit top-ups or tier upgrades
- Transparent for customers — they see exactly what they're using

**The friction risk:** credit systems add cognitive load. Users start
rationing AI use to preserve credits, which reduces the habit formation
that drives retention. The feature they should be using freely becomes
something they use anxiously. Notion explicitly moved away from this model.

**Best for:** products with highly variable AI usage patterns, or where
a minority of users are dramatically heavier AI consumers than the majority.

---

### Model 4: Pure usage-based AI billing

AI features are metered and charged at a per-request or per-token rate.
No bundling. No credits. Pay as you go.

**Example:** $0.02 per AI request, or $0.10 per 1,000 tokens processed.

**Why it rarely works in productivity SaaS:**
- Unpredictable bills create anxiety and reduce usage
- Finance teams can't budget for it
- Customers feel punished for engaging deeply with the product
- Impossible to include in a simple pricing page

**When it does work:** developer APIs and infrastructure tools where the
buyer is also the builder and usage-based billing is the cultural norm
(OpenAI, Anthropic, Replicate). Not productivity SaaS.

---

## The bundled vs metered decision framework

Work through these questions in order:

**1. Is AI core to your value proposition or supplementary?**
- Core (AI is the reason users choose you over alternatives): bundle it
- Supplementary (AI accelerates tasks but users could live without it): add-on

**2. How variable is AI usage across your user base?**
- Low variance (most users use roughly similar amounts): bundle it — simple
  and fair
- High variance (a small % of users use 10–100x more than the average):
  add credits or usage caps to protect margin

**3. What are your gross margin targets?**
- If bundling AI into your primary paid tier puts you below 70% gross margin
  at moderate usage: add a usage cap or model downgrade at the limit
- If you can maintain 75%+ margin with AI bundled: bundle it freely

**4. What do your top competitors do?**
- If competitors bundle AI: you cannot charge separately without losing deals
- If competitors charge separately: you have an opportunity to win on
  simplicity by bundling

**5. What is your current growth stage?**
- Pre-PMF: give AI away free to learn how users engage with it
- Post-PMF, pre-scale: add-on or bundled in higher tier — start capturing value
- Growth stage: bundle into Business tier, add enterprise AI controls

---

## Real-world AI pricing benchmarks (2025–2026)

| Company | AI pricing model | AI price | Notes |
|---------|-----------------|----------|-------|
| Notion | Bundled (Business+) | Included in $20/user | Restructured May 2025 |
| ClickUp | Separate add-on | +$7/user/month | ClickUp Brain |
| HubSpot | Bundled + add-ons | Varies by hub | AI in Breeze platform |
| Intercom | Usage-based | $0.99/resolution | Fin AI Agent per resolution |
| Salesforce | Add-on (Einstein) | $50+/user/month | Enterprise positioning |
| GitHub | Bundled (Copilot) | +$10–19/user/month | Separate product |
| Linear | Not yet monetised | Included free | Building adoption first |
| Monday.com | Bundled in higher tiers | Included from Standard+ | AI automations |

**The emerging consensus:** bundle AI into the Business tier, gate it from
Free and entry tiers, and add enterprise-level controls (AI usage reporting,
model selection, data governance) in Enterprise. This is where the market
is converging.

---

## AI upsell mechanics

AI features are the most powerful upgrade trigger in 2025–2026 SaaS.
Use them deliberately.

### The AI trial-to-paid conversion pattern

Give free users a taste of AI (5–10 requests per month) — enough to
experience the value, not enough to rely on it. The upgrade prompt appears
at the moment of value realisation, not at an arbitrary usage wall.

Bad: "You've used your 5 free AI requests. Upgrade to get more."
Good: "You just saved 20 minutes summarising that document. Get unlimited
AI on the Business plan — your whole team saves time like this every day."

The second version ties the upgrade to a specific value moment the user
just experienced. It's the difference between a paywall and a value
proposition.

### Tracking AI-driven expansion revenue

Instrument every AI interaction separately from standard product usage:
- Which users are using AI features?
- How often? (sessions with AI vs without)
- What AI actions drive the most follow-on engagement?
- What is the retention delta between AI users and non-AI users?

ClickUp's published data: users who activate ClickUp Brain have
dramatically higher 90-day retention than those who don't. This data
justifies aggressive AI feature promotion — getting users to try AI is
a retention intervention, not just a revenue play.

### AI as the reason to talk to sales

For enterprise deals, AI governance is a conversation starter. Questions
like "how do we control what data is sent to AI models?" and "can we
disable AI for certain user groups?" are IT and legal concerns that create
a natural sales conversation. Build the enterprise AI controls (data
residency, model selection, usage reporting, PII filtering) and use them
as enterprise sales triggers.

---

## Managing AI costs as you scale

### The unit economics target

At scale, your blended AI cost per user should be below 15% of ARPU to
maintain healthy SaaS gross margins. If ARPU is $20/user/month, AI
infrastructure costs should average below $3/user/month across your
entire paid user base.

This is achievable because:
- Most paid users are light-to-moderate AI consumers
- Model routing keeps average cost low even if a few power users run expensive
  models
- Caching reduces repeat query costs dramatically
- Prompt optimisation compounds over time as you refine system prompts

### When costs exceed target

If AI costs exceed 15% of ARPU on a per-cohort basis:

1. **Audit the top 5% of AI consumers** — power users often have usage
   patterns that can be addressed with smarter model routing without
   degrading their experience
2. **Introduce soft limits** — when a user hits 80% of a generous cap,
   switch to a faster, cheaper model for the remainder of the month
   (slightly reduced capability, no hard block)
3. **Add a "heavy user" enterprise tier** — users whose usage patterns
   require expensive models should be on enterprise pricing where the
   per-seat price justifies the cost
4. **Renegotiate API contracts** — at 10M+ requests/month, direct model
   provider contracts cost 30–50% less than pay-as-you-go API pricing

---

## The AI co-pilot monetisation framework

For products with an AI co-pilot (like Scout in Scofus), the specific
monetisation structure that works:

**Free tier:** co-pilot exists but is heavily limited
- 10–20 AI requests per month
- Basic actions only (no multi-step reasoning, no tool use)
- Results in UI clearly marked as "AI Preview"
- Purpose: prove the concept, not deliver full value

**Pro/Business tier:** co-pilot fully unlocked
- Unlimited or very high cap (500–2,000 requests/month)
- Full reasoning capability including tool use and multi-step workflows
- Priority inference (faster response times)
- Included in the tier price — no add-on required

**Enterprise tier:** co-pilot with controls
- Unlimited requests
- Admin controls: enable/disable AI per team or user group
- Data governance: AI does not train on company data, data residency options
- Usage reporting: see which users use AI, how often, which features
- Custom AI instructions at the workspace level
- Dedicated model selection (choose Claude version, etc.)

This structure maximises adoption (full Business-tier users get unlimited
AI), protects margin (free users get a taste, enterprise pays for controls),
and creates a clear upgrade path at every tier.

---

## Output format for this skill

When applying this skill to a specific product:

1. **Estimate AI cost per user** — calculate light/moderate/heavy user
   cost based on expected token consumption and chosen models
2. **Recommend a monetisation model** — bundled, add-on, or credits —
   with specific reasoning
3. **Define tier-by-tier AI access** — exactly what AI features each
   tier gets and at what usage level
4. **Propose the AI upsell trigger** — the specific moment and copy that
   prompts the upgrade
5. **Specify enterprise AI controls** — the admin features that justify
   enterprise pricing for AI
6. **Set margin targets** — define the AI cost as % of ARPU that triggers
   a model routing or cap intervention
