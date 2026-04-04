# SaaS Startup Skills

A collection of 46 Claude micro-skills built from deep SaaS playbook research,
modelled on how Notion, ClickUp, Monday.com, Asana, Airtable, and Linear
grew from zero to scale.

Each skill is a standalone `.skill` file that can be installed into Claude
to give it specialised, data-backed guidance for a specific SaaS decision.

> **Open source.** Use these skills for any SaaS product — productivity tools,
> vertical SaaS, developer tools, or anything subscription-based.

---

## Structure

```
skills/
├── 01-pricing-monetisation/     8 skills
├── 02-marketing-acquisition/   13 skills
├── 03-onboarding-activation/    8 skills
├── 04-product-strategy/         4 skills
├── 05-growth-metrics-analytics/ 4 skills
├── 06-team-hiring/              2 skills
├── 07-fundraising/              4 skills
├── 08-tools-stack/              3 skills
├── 09-customer-success/         5 skills
└── 10-competitive-positioning/  4 skills
```

---

## Skill Index

### 01 — Pricing & Monetisation
| # | Skill | Status |
|---|-------|--------|
| 1 | `saas-pricing-tiers` | ✅ Done |
| 2 | `saas-pricing-model` | 🔲 Pending |
| 3 | `saas-pricing-psychology` | 🔲 Pending |
| 4 | `saas-seat-vs-usage` | 🔲 Pending |
| 5 | `saas-enterprise-pricing` | 🔲 Pending |
| 6 | `saas-ai-monetisation` | 🔲 Pending |
| 7 | `saas-ltds` | 🔲 Pending |
| 8 | `saas-pricing-testing` | 🔲 Pending |

### 02 — Marketing & User Acquisition
| # | Skill | Status |
|---|-------|--------|
| 9 | `saas-plg` | 🔲 Pending |
| 10 | `saas-seo-content` | 🔲 Pending |
| 11 | `saas-viral-loops` | 🔲 Pending |
| 12 | `saas-paid-ads` | 🔲 Pending |
| 13 | `saas-influencer-creator` | 🔲 Pending |
| 14 | `saas-community-led-growth` | 🔲 Pending |
| 15 | `saas-reddit-marketing` | 🔲 Pending |
| 16 | `saas-podcast-advertising` | 🔲 Pending |
| 17 | `saas-product-hunt-launch` | 🔲 Pending |
| 18 | `saas-referral-program` | 🔲 Pending |
| 19 | `saas-warm-audience` | 🔲 Pending |
| 20 | `saas-partnership-integrations` | 🔲 Pending |
| 21 | `saas-plg-to-enterprise` | 🔲 Pending |

### 03 — Onboarding & Activation
| # | Skill | Status |
|---|-------|--------|
| 22 | `saas-aha-moment` | 🔲 Pending |
| 23 | `saas-onboarding-flow` | 🔲 Pending |
| 24 | `saas-template-strategy` | 🔲 Pending |
| 25 | `saas-email-onboarding` | 🔲 Pending |
| 26 | `saas-empty-states` | 🔲 Pending |
| 27 | `saas-team-onboarding` | 🔲 Pending |
| 28 | `saas-reengagement` | 🔲 Pending |
| 29 | `saas-activation-metrics` | 🔲 Pending |

### 04 — Product Strategy
| # | Skill | Status |
|---|-------|--------|
| 30 | `saas-feature-prioritisation` | 🔲 Pending |
| 31 | `saas-individual-vs-team` | 🔲 Pending |
| 32 | `saas-integration-strategy` | 🔲 Pending |
| 33 | `saas-api-first` | 🔲 Pending |

### 05 — Growth Metrics & Analytics
| # | Skill | Status |
|---|-------|--------|
| 34 | `saas-metrics-framework` | 🔲 Pending |
| 35 | `saas-analytics-stack` | 🔲 Pending |
| 36 | `saas-cohort-analysis` | 🔲 Pending |
| 37 | `saas-unit-economics` | 🔲 Pending |

### 06 — Team & Hiring
| # | Skill | Status |
|---|-------|--------|
| 38 | `saas-hiring-sequence` | 🔲 Pending |
| 39 | `saas-team-structure` | 🔲 Pending |

### 07 — Fundraising
| # | Skill | Status |
|---|-------|--------|
| 40 | `saas-bootstrap-vs-vc` | 🔲 Pending |
| 41 | `saas-investor-metrics` | 🔲 Pending |
| 42 | `saas-pitch-deck` | 🔲 Pending |
| 43 | `saas-funding-timing` | 🔲 Pending |

### 08 — Tools & Stack
| # | Skill | Status |
|---|-------|--------|
| 44 | `saas-early-stack` | 🔲 Pending |
| 45 | `saas-growth-stack` | 🔲 Pending |
| 46 | `saas-billing-stack` | 🔲 Pending |

### 09 — Customer Success & Retention
| # | Skill | Status |
|---|-------|--------|
| 47 | `saas-churn-reduction` | 🔲 Pending |
| 48 | `saas-involuntary-churn` | 🔲 Pending |
| 49 | `saas-power-users` | 🔲 Pending |
| 50 | `saas-nps-feedback` | 🔲 Pending |
| 51 | `saas-cs-scaling` | 🔲 Pending |

### 10 — Competitive Positioning
| # | Skill | Status |
|---|-------|--------|
| 52 | `saas-positioning` | 🔲 Pending |
| 53 | `saas-niche-strategy` | 🔲 Pending |
| 54 | `saas-category-creation` | 🔲 Pending |
| 55 | `saas-messaging` | 🔲 Pending |

---

## Installation

Each skill folder contains a `SKILL.md` file. To install:

1. Open Claude.ai Settings → Skills
2. Upload the `.skill` file for the skill you want
3. Claude will automatically trigger the skill when relevant

---

## Research basis

All skills are derived from deep research into how the following companies
grew from zero to their current scale:

- **Notion** — $500M ARR, 100M+ users, $11B valuation
- **ClickUp** — $278.5M ARR, $4B valuation, bootstrapped-first
- **Monday.com** — $1.23B revenue, public (NASDAQ: MNDY)
- **Asana** — Public, $700M+ ARR
- **Airtable** — $11B peak valuation, ~$200M ARR
- **Linear** — $100M ARR, $1.25B valuation, 178 employees, profitable

Built from real data. Applicable to any SaaS product at any stage.

---

## Downloading individual skills

Pre-packaged `.skill` files are in the `releases/` folder, organised by domain.
Download the `.skill` file for the skill you want and install it directly into Claude.

```
releases/
└── 01-pricing-monetisation/
    ├── saas-pricing-tiers.skill
    ├── saas-pricing-model.skill
    ├── saas-pricing-psychology.skill
    ├── saas-seat-vs-usage.skill
    ├── saas-enterprise-pricing.skill
    └── saas-ai-monetisation.skill
```
