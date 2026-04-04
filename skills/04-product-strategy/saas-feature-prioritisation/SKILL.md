---
name: saas-feature-prioritisation
description: >
  Use this skill whenever a SaaS founder needs to prioritise features, decide
  what to build next, or manage a product roadmap. Trigger on: "feature
  prioritisation", "what should I build next", "how do I prioritise my
  roadmap", "RICE scoring", "ICE scoring", "Kano model", "MoSCoW",
  "product roadmap", "how do I decide which features to build", "feature
  request management", "how do I say no to features", "should I build this
  feature", "what features should I build for MVP", "how do I evaluate feature
  requests", "product backlog", "how do I prioritise user requests", "roadmap
  planning", "sprint planning", "feature vs bug priority", or any question
  about deciding which product work to do and in what order.
---

# SaaS Feature Prioritisation

## Why prioritisation is the most important product skill

The product backlog of any SaaS company with real users is always longer
than what can be built. Prioritisation is not a planning exercise — it
is the primary mechanism by which product strategy is executed.

Getting prioritisation wrong means: building what's loudest instead of
what's most valuable, losing focused roadmap momentum, shipping features
that don't improve retention or conversion, and burning engineering time
on work that doesn't compound.

---

## The four prioritisation frameworks

### Framework 1: ICE Score (fast, early-stage)
**Impact × Confidence × Ease** — each scored 1–10, multiplied together.

Best for: early-stage teams that need a quick way to rank a backlog
without heavy process. Fast to apply, subjective but consistent.

| Feature | Impact (1–10) | Confidence (1–10) | Ease (1–10) | ICE Score |
|---------|--------------|-------------------|-------------|-----------|
| Template library | 9 | 8 | 6 | 432 |
| Dark mode | 4 | 9 | 8 | 288 |
| API v2 | 7 | 6 | 4 | 168 |

Highest ICE score ships first.

### Framework 2: RICE Score (rigorous, growth-stage)
**Reach × Impact × Confidence ÷ Effort**

- **Reach:** how many users will this affect in a given period (raw number)?
- **Impact:** how much will this move the key metric (0.25–3x multiplier)?
- **Confidence:** how sure are you of the estimates (percentage)?
- **Effort:** person-weeks of work required

Best for: growth-stage teams with more data, where decisions need to be
defensible across stakeholders. Intercom invented and popularised this
framework for exactly this reason.

### Framework 3: Kano Model (user satisfaction lens)
Classifies features into five categories based on their relationship
to user satisfaction:

- **Must-be (basic):** users expect these; their absence causes dissatisfaction.
  Presence doesn't delight. (e.g., basic search functionality)
- **Performance (linear):** more of it = more satisfaction. (e.g., speed)
- **Attractive (delighters):** unexpected features that create delight when
  present, no dissatisfaction when absent. (e.g., Asana's flying unicorn)
- **Indifferent:** no impact on satisfaction either way
- **Reverse:** causes dissatisfaction when present for some users

Best for: deciding which features to invest in for differentiation vs
which are table stakes. Run Kano surveys with target users to classify
your backlog.

### Framework 4: Opportunity Scoring
Used to find underserved needs. Ask users two questions about each job-to-be-done:
1. How important is this to you? (1–10)
2. How satisfied are you with current solutions? (1–10)

Opportunity Score = Importance + max(Importance − Satisfaction, 0)

High importance + low satisfaction = highest opportunity. Prioritise these.

---

## The prioritisation decision tree

Before applying any framework, run through these questions:

**1. Does this fix retention or reduce churn?**
Retention work always gets priority over acquisition or engagement work.
A leaky bucket empties regardless of how much water you pour in.

**2. Is this blocking sales?**
If a feature is actively preventing deals from closing (a specific
integration, an enterprise security requirement), it jumps the queue.
Revenue-blocking issues have an implicit cost every week they're not fixed.

**3. Does this move the activation rate?**
Features that help more users reach the aha moment compound with every
new user. Prioritise activation improvements over feature additions.

**4. Is this a platform capability vs an end-user feature?**
Platform capabilities (API, webhooks, integrations framework) unlock
an ecosystem. They're often undervalued in short-term prioritisation
but have compounding long-term value.

**5. Who is asking for this?**
A feature requested by 200 churned users is higher priority than a
feature requested by 200 power users. Weight requests by the segment
that matters most to current business goals.

---

## How Notion, ClickUp, and Linear approach prioritisation

**Notion:** ruthlessly protects the block-based architecture. Every
feature decision is evaluated against "does this fit naturally into
blocks?" If not, it's deprioritised regardless of demand. This is why
Notion's complexity didn't compound despite adding hundreds of features.

**ClickUp:** opposite approach — ship everything fast. 100+ features
in a single year. Trade-off: complexity and performance issues. Lesson:
high-velocity shipping without architectural constraints creates debt.

**Linear:** "The Linear Method." Deliberately opinionated product —
they reject features that increase complexity even if users ask for them.
"We design it so there's one really good way of doing things." Result:
a product that is fast, simple, and beloved by engineers. Trade-off:
smaller addressable market.

The insight: your prioritisation framework should be consistent with
your positioning. If you're positioning as simple and opinionated (Linear),
your framework should include a "does this add complexity?" filter that
kills features regardless of user demand. If you're positioning as
comprehensive (ClickUp), your framework should weight feature coverage
more heavily.

---

## Saying no to feature requests

The hardest part of prioritisation is not choosing what to build — it's
declining requests from users who are actively using and paying for the product.

**The response framework:**

"We hear you on [feature]. Here's why we haven't built it yet: [honest
reason — not enough users need it / conflicts with our architecture /
lower priority than X]. We're tracking this request. If [condition that
would change our view], this would move up the roadmap. The best way to
influence this: [specific action — upvote the request, tell us your use case]."

What this does:
- Acknowledges the request without committing
- Gives an honest reason (builds trust)
- Invites continued engagement
- Doesn't close the door permanently

Never say "we'll consider it" — that's a commitment to nothing. Be honest
about the prioritisation reason.

---

## Output format for this skill

When applying this skill to a specific backlog:

1. **Choose the framework** — ICE for early-stage speed, RICE for growth-
   stage rigour, Kano for user satisfaction lens
2. **Score the top 10 backlog items** — using the chosen framework
3. **Apply the decision tree** — run each top item through the five questions
4. **Identify the top 3 to build next** — with specific reasoning
5. **Write the "no" responses** — for the items being deferred
6. **Set the review cadence** — when the backlog is re-prioritised
