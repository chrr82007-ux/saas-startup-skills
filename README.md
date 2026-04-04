# SaaS Startup Skills

A collection of 55 Claude micro-skills built from deep SaaS playbook research,
modelled on how Notion, ClickUp, Monday.com, Asana, Airtable, and Linear
grew from zero to scale.

Each skill is a standalone `.skill` file that can be installed into Claude
to give it specialised, data-backed guidance for a specific SaaS decision.

> **Open source.** Use these skills for any SaaS product — productivity tools,
> vertical SaaS, developer tools, or anything subscription-based.

---

## Structure

```
skills/          ← raw SKILL.md files (read & contribute)
releases/        ← packaged .skill files (install directly into Claude)
```

---

## Skill Index

### 01 — Pricing & Monetisation (8 skills)
| Skill | Description |
|-------|-------------|
| `saas-pricing-tiers` | Free/Pro/Business/Enterprise tier design |
| `saas-pricing-model` | Freemium vs free trial vs paid-only decision |
| `saas-pricing-psychology` | Anchoring, decoy pricing, loss aversion |
| `saas-seat-vs-usage` | Per-seat vs usage-based vs hybrid models |
| `saas-enterprise-pricing` | Enterprise tier design and sales motion |
| `saas-ai-monetisation` | Pricing and managing costs for AI features |
| `saas-ltds` | Lifetime deal strategy and AppSumo economics |
| `saas-pricing-testing` | A/B testing pricing and raising prices safely |

### 02 — Marketing & User Acquisition (13 skills)
| Skill | Description |
|-------|-------------|
| `saas-plg` | Product-led growth flywheel design |
| `saas-seo-content` | SEO and content marketing strategy |
| `saas-viral-loops` | Viral mechanics and referral loop design |
| `saas-paid-ads` | Google, LinkedIn, Meta, YouTube ad strategy |
| `saas-influencer-creator` | Creator partnerships and ambassador programs |
| `saas-community-led-growth` | Building communities that drive acquisition |
| `saas-reddit-marketing` | Organic and paid Reddit strategy |
| `saas-podcast-advertising` | Podcast sponsorship and guest strategy |
| `saas-product-hunt-launch` | Product Hunt launch playbook |
| `saas-referral-program` | Structured referral program design |
| `saas-warm-audience` | Converting a warm/existing audience to users |
| `saas-partnership-integrations` | Partnership and integration-led growth |
| `saas-plg-to-enterprise` | Transitioning from PLG to enterprise sales |

### 03 — Onboarding & Activation (8 skills)
| Skill | Description |
|-------|-------------|
| `saas-aha-moment` | Identifying and engineering the aha moment |
| `saas-onboarding-flow` | First-run experience and onboarding architecture |
| `saas-template-strategy` | Templates as onboarding, SEO, and retention |
| `saas-email-onboarding` | Behavioural email sequences for new users |
| `saas-empty-states` | Designing empty states as onboarding surfaces |
| `saas-team-onboarding` | Onboarding teams vs individual users |
| `saas-reengagement` | Win-back sequences for dormant users |
| `saas-activation-metrics` | Defining and measuring activation |

### 04 — Product Strategy (4 skills)
| Skill | Description |
|-------|-------------|
| `saas-feature-prioritisation` | ICE, RICE, Kano frameworks |
| `saas-individual-vs-team` | Individual-first vs team-first product decisions |
| `saas-integration-strategy` | Which integrations to build and when |
| `saas-api-first` | Public API strategy and developer ecosystem |

### 05 — Growth Metrics & Analytics (4 skills)
| Skill | Description |
|-------|-------------|
| `saas-metrics-framework` | The SaaS metrics hierarchy that matters |
| `saas-unit-economics` | LTV, CAC, gross margin calculations |
| `saas-analytics-stack` | PostHog, Mixpanel, Amplitude selection |
| `saas-cohort-analysis` | Retention curves and cohort interpretation |

### 06 — Team & Hiring (2 skills)
| Skill | Description |
|-------|-------------|
| `saas-hiring-sequence` | Who to hire, when, and in what order |
| `saas-team-structure` | Team organisation by stage |

### 07 — Fundraising (4 skills)
| Skill | Description |
|-------|-------------|
| `saas-bootstrap-vs-vc` | Bootstrap vs VC decision framework |
| `saas-investor-metrics` | What metrics investors look for by stage |
| `saas-pitch-deck` | 10-slide pitch deck structure |
| `saas-funding-timing` | When and how much to raise |

### 08 — Tools & Stack (3 skills)
| Skill | Description |
|-------|-------------|
| `saas-early-stack` | Essential tools for pre-$1M ARR |
| `saas-growth-stack` | Tool upgrades for $1M–$10M ARR |
| `saas-billing-stack` | Stripe vs Paddle vs Chargebee decision |

### 09 — Customer Success & Retention (5 skills)
| Skill | Description |
|-------|-------------|
| `saas-churn-reduction` | Voluntary churn prevention playbook |
| `saas-involuntary-churn` | Failed payment recovery and dunning |
| `saas-power-users` | Identifying and leveraging top users |
| `saas-nps-feedback` | Running NPS and closing the feedback loop |
| `saas-cs-scaling` | Customer success from founder-led to scaled |

### 10 — Competitive Positioning (4 skills)
| Skill | Description |
|-------|-------------|
| `saas-positioning` | April Dunford's 5-step positioning process |
| `saas-niche-strategy` | Beachhead market selection and expansion |
| `saas-category-creation` | When and how to create a new category |
| `saas-messaging` | Translating positioning into homepage copy |

---

## Installation

Download the `.skill` file for any skill from the `releases/` folder.
Install via Claude.ai Settings → Skills.

---

## Research basis

All skills are derived from deep research into how the following companies
grew from zero to their current scale:

- **Notion** — $500M ARR, 100M+ users, $11B valuation
- **ClickUp** — $300M ARR, $4B valuation, bootstrapped-first
- **Monday.com** — $1.23B revenue, public (NASDAQ: MNDY)
- **Asana** — Public, $700M+ ARR
- **Airtable** — $11B peak valuation, ~$200M ARR
- **Linear** — $100M ARR, $1.25B valuation, 178 employees, profitable

Built from real data. Applicable to any SaaS product at any stage.
