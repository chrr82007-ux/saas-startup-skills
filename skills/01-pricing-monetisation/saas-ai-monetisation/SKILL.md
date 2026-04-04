---
name: saas-ai-monetisation
description: >
  Use this skill whenever a SaaS founder needs to decide how to price, gate,
  bundle, or monetise AI features inside their product. Trigger on: "how do I
  charge for AI", "AI pricing strategy", "should AI be a separate add-on",
  "how do I monetise AI features", "AI upsell", "should I bundle AI into my
  plans", "how much should I charge for AI", "AI cost management", "LLM costs
  in SaaS", "how do I make AI profitable", "AI feature gating", "AI credits",
  "per-request AI pricing", "AI tier strategy", "how do I add AI to my product
  without losing money", "AI margin", "how do competitors charge for AI",
  "should I offer AI on my free plan", "AI add-on pricing", "OpenAI costs in
  my product", "Anthropic API costs", "how to pass AI costs to customers",
  or any question about the commercial strategy for AI features inside a SaaS
  product. This skill is built from how Notion, ClickUp, Monday.com, Asana,
  Airtable, and Linear have approached AI monetisation, plus the underlying
  economics of LLM inference costs and the market norms emerging in 2025-2026.
---

# SaaS AI Monetisation

## Why AI monetisation is a distinct problem

AI features introduce a cost structure that does not exist in traditional
SaaS. Every time a user runs an AI feature — generating text, summarising
a document, running an automation, asking a question — you pay an inference
cost to your LLM provider (OpenAI, Anthropic, Google, or your own model).

This changes the economics of your free tier, your paid tiers, and your
gross margin in ways that standard SaaS pricing does not account for. A
feature that costs you nothing to offer at scale (a Kanban board, a
calendar view, a filter) now has a variable cost that scales with usage.

The core tension: users expect AI to be included. You cannot afford to
include it everywhere at full usage without eroding margins. The pricing
strategy is how you resolve this tension.

---

## The current LLM inference cost landscape

Understanding your cost basis is mandatory before designing AI pricing.
Approximate costs as of 2025-2026 for the most common models:

| Model | Input cost | Output cost | Typical use case |
|-------|-----------|-------------|-----------------|
| GPT-4o | $2.50/1M tokens | $10/1M tokens | Complex reasoning, long-form |
| GPT-4o mini | $0.15/1M tokens | $0.60/1M tokens | Fast responses, summaries |
| Claude Sonnet | $3/1M tokens | $15/1M tokens | High-quality writing, analysis |
| Claude Haiku | $0.25/1M tokens | $1.25/1M tokens | Fast, cheap, good quality |
| Gemini Flash | $0.075/1M tokens | $0.30/1M tokens | High volume, cost-sensitive |
| Gemini Pro | $1.25/1M tokens | $5/1M tokens | Balanced quality/cost |

What this means in practice: a typical AI writing assist interaction
(500 token prompt + 300 token response) costs approximately:
- GPT-4o: ~$0.004 per interaction
- Claude Haiku: ~$0.0005 per interaction
- Gemini Flash: ~$0.00013 per interaction

At 1,000 AI interactions per user per month, costs range from $0.13
(Gemini Flash) to $4.00 (GPT-4o) per user per month. This directly
informs how much you must charge for AI access to maintain healthy margins.

Target gross margin for AI features: 60-70% (vs 80-85% for traditional
SaaS features). If your AI feature costs $1/user/month in inference, you
need to charge at least $3-4/user/month to hit target margins after
support and infrastructure overhead.

---

## The three AI monetisation models

### Model A — AI as a separate paid add-on

AI features are entirely separate from the base product. Users pay for
the core tool on one pricing line and opt into AI on a second line.

ClickUp's execution: ClickUp Brain at $7/user/month on top of any paid
plan. Users on the Unlimited plan ($7/user/month) pay $14/user/month
total with AI. Business plan ($12/user/month) users pay $19/user/month
with AI.

Pros:
- Clear cost recovery — AI revenue covers AI cost directly
- Customers who don't want AI don't pay for it
- AI revenue grows independently of seat growth
- Easy to test pricing without restructuring tier model

Cons:
- Reduces AI adoption — optional features get less usage than bundled ones
- Users who opt out miss retention-driving AI habits
- Billing complexity — two line items per customer
- Feels transactional to buyers who expect AI to be included

Best for: products where AI is genuinely powerful but optional, where a
meaningful segment of users won't use it, and where inference costs are
high enough that bundling would materially hurt margins.

---

### Model B — AI bundled into paid tiers

AI features are included at specific tier thresholds. Free and entry-level
plans get no AI or very limited AI. Mid and upper tiers get full AI access.

Notion's execution (May 2025 restructure): eliminated the standalone
$10/month AI add-on. AI features now bundled into Plus ($10/user/month),
Business ($20/user/month), and Enterprise. Free plan gets no AI. This
restructure simultaneously simplified billing and positioned AI as a core
product differentiator rather than an optional extra.

Monday.com's execution: AI features progressively available across tiers,
with the most powerful capabilities gated to Business and Enterprise.
No separate AI charge.

Pros:
- Higher AI adoption — paid tier users use AI because it is included
- Stronger retention — AI usage correlates with 40-60% lower churn rates
- Simpler billing — one line item per customer
- Positions the product as AI-native rather than AI-optional
- Higher perceived value at mid and upper tiers

Cons:
- Must price tiers higher to absorb inference costs
- Heavy AI users cost more than light users at the same price point
- Cannot easily recover costs if AI usage spikes unexpectedly

Best for: products where AI is central to the value proposition, where
adoption of AI features is a retention driver, and where inference costs
per user are manageable (under $3-5/user/month on the paid tier average).

---

### Model C — AI credits and token allowances

Users get a monthly allocation of AI credits. Credits are consumed per
AI action. Users can purchase additional credits when the allowance runs out.

How credits work in practice:
- Free plan: 50 AI credits/month (enough to try, not enough to depend on)
- Pro plan: 500 AI credits/month (enough for regular individual use)
- Business plan: 2,000 AI credits/month (team-level use)
- Additional credits: $X per 1,000 credits (usage-based top-up)

Pros:
- Most accurate cost recovery — charge precisely for what is used
- Protects against runaway inference costs from heavy users
- Creates a clear upsell trigger (running out = upgrade or top-up)
- Transparent — users can see exactly how much AI they have left

Cons:
- Highest friction — users must track and manage budgets
- Creates anxiety around usage ("should I use AI for this?")
- Complex to implement correctly (real-time tracking, deduction, top-up)
- Alienates users who expect predictable pricing

Best for: developer tools, API-forward products, and products where AI
usage distribution is very wide. Not recommended for consumer-facing or
SMB productivity tools where simplicity drives conversion.

---

## The market consensus forming in 2025-2026

The data is converging clearly. Most major productivity SaaS companies are
moving away from credits and separate add-ons toward bundled AI in mid and
upper tiers, with free and entry tiers getting limited or no AI access.

The reasons:

AI retention data is overwhelming. Users who engage with AI features churn
at 40-60% lower rates. Any pricing model that reduces AI adoption hurts
long-term revenue more than it saves in short-term inference costs.

Inference costs are falling. GPT-4o mini, Claude Haiku, and Gemini Flash
are 10-50x cheaper than frontier models and sufficient for most productivity
AI use cases. The economics of bundling improve every quarter.

Competitive pressure. If your competitor bundles AI and you charge extra
for it, you lose deals on pricing perception even if your AI is superior.

The emerging standard architecture:

```
Free tier:        No AI, or severely limited (5-10 requests/month)
Entry paid tier:  Basic AI (summarise, rewrite, simple Q&A)
Mid paid tier:    Full AI suite bundled
Enterprise:       Full AI + custom models + priority inference + controls
```

---

## AI feature allocation by tier

### Free — AI as a taste, not a habit
Give users enough AI to understand the value, not enough to depend on it.
- 5-10 AI requests per month maximum
- Basic text completion or rewriting only
- No document analysis, no multi-step reasoning
- Clear prompt to upgrade at the point of limit hit

### Entry paid tier — functional AI
Enough for regular individual use without team-level capabilities.
- Unlimited basic AI (rewrite, summarise, fix grammar, translate)
- Single document analysis
- AI search within the user's own content
- No cross-workspace AI, no AI automations

### Mid paid tier — AI as a workflow tool
This is where AI becomes a daily habit. Gate the features that save
significant time at team level.
- Full AI writing suite (generate, rewrite, translate, summarise, expand)
- AI across entire workspace (search all content, analyse multiple docs)
- AI-powered automations (auto-categorise, auto-assign, auto-summarise)
- Meeting transcription and summary (if applicable)
- AI Q&A over workspace content

### Enterprise — AI at scale with administrative control
- All mid-tier AI features
- Custom AI instructions at workspace level
- AI usage analytics — admins can see and limit AI consumption per user
- Priority inference — no rate limiting during peak hours
- Data isolation guarantees — AI does not train on customer data
- Custom model fine-tuning or private deployment (if applicable)

---

## Managing AI inference costs

The operational challenge: a small percentage of users will consume
disproportionate AI resources. Without guardrails these users destroy margins.

Rate limiting by tier: implement hard request limits per hour or day even
on "unlimited" plans. Define fair use in your ToS and enforce it
programmatically. "Unlimited" means unlimited within reasonable use,
not literally infinite.

Model routing: use cheaper models for simple tasks (rewriting a sentence
= Claude Haiku, not Claude Sonnet), reserve expensive models for complex
tasks (multi-document analysis, long-form generation). A well-implemented
model routing layer reduces inference costs by 60-70% with no perceptible
quality loss for the majority of use cases.

Caching: cache AI responses for identical or near-identical queries.
Semantic caching can eliminate 30-40% of inference calls for productivity
tools where users ask similar questions repeatedly.

Output length limits: set maximum token outputs by tier. Free users get
shorter responses. Paid users get longer responses. Enterprise gets
unlimited. Output tokens are typically 3-5x more expensive than input
tokens, so capping output length has outsized cost impact.

Cost monitoring: instrument every AI feature with cost tracking from day
one. Know your cost per user per month broken down by feature and tier.
Review weekly. Set alerts for accounts consuming more than 5x the tier
average — these are the users who will destroy your margin if unchecked.

---

## AI upsell mechanics

AI is the most powerful upgrade trigger in modern productivity SaaS because
users see its value immediately, the desire to use it more is triggered by
the first good output, and hitting an AI limit is emotionally frustrating
in a way that hitting a storage limit is not.

The highest-converting AI upgrade triggers:

Limit hit at the moment of failure: "You've used all 10 of your free AI
requests this month. Upgrade to [Plan] for unlimited AI." Show this at
the exact moment the request fails — not in a separate email sent later.

Feature preview: let free users see the AI feature interface but gate
the output. "Upgrade to see what AI would generate for your content."
Used effectively by Notion and Grammarly. Only ethical if the upgrade
delivers genuinely better results.

Team trigger: "3 of your teammates are using AI to complete this task
faster. Upgrade your workspace to unlock AI for everyone."

Usage summary email: weekly email showing "You used AI 8 times this week
and saved an estimated 2 hours. You're approaching your monthly limit —
upgrade to keep the momentum going."

---

## AI pricing benchmarks

| Company | AI model | Price | Included in |
|---------|---------|-------|------------|
| ClickUp Brain | Add-on | $7/user/month | Any paid plan |
| Notion AI | Bundled | Included | Plus ($10), Business ($20) |
| Monday.com AI | Bundled | Included | Standard and above |
| Asana AI | Bundled | Included | Advanced and above |
| Grammarly AI | Bundled | Included | Premium ($12/month) |
| Canva AI | Bundled | Included | Pro ($15/month) |
| HubSpot AI | Bundled | Included | Starter and above |

The pattern is clear: the market has moved to bundling. Standalone AI
add-ons are a minority model heading into 2026. If you are launching AI
pricing now, bundling into the mid tier is the safer competitive default.

---

## Output format for this skill

When applying this skill to a specific product:

1. Calculate inference cost per user per month at expected usage levels
   for each AI feature — this is the pricing floor
2. Recommend a monetisation model (add-on, bundled, or credits) with
   specific reasoning based on AI's role and the cost structure
3. Define AI feature allocation by tier — what AI is available where
4. Specify rate limits and fair use policy for each tier
5. Design the primary AI upgrade trigger — the specific moment and copy
6. Outline the model routing strategy — which model handles which task
7. Set cost monitoring thresholds — the alerts that fire before margin
   erosion becomes a problem
