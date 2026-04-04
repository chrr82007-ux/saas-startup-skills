---
name: saas-onboarding-flow
description: >
  Use this skill whenever a SaaS founder needs to design, audit, or improve
  their user onboarding flow. Trigger on: "onboarding flow", "user onboarding",
  "how do I improve onboarding", "onboarding checklist", "product tour",
  "interactive walkthrough", "first run experience", "how do I reduce early
  churn", "new user experience", "onboarding UX", "welcome screen", "how
  do I get users to complete setup", "onboarding steps", "how do I design
  onboarding", "onboarding best practices", "Appcues", "Pendo", "onboarding
  tooltips", "how do I guide new users", "first session experience",
  "what should onboarding look like", or any question about the in-product
  experience that moves new users from signup to value.
---

# SaaS Onboarding Flow Design

## The first 5 minutes determine everything

90% of users who don't grasp a product's value within the first week
never return. 40–60% of trial signups never come back after the first
session. The first 5 minutes of the product experience are the highest-
leverage surface area in the entire product.

The goal of onboarding is not to show users how to use features. The
goal is to deliver the aha moment as fast as possible.

---

## The onboarding architecture

A complete onboarding system has five layers:

### Layer 1: Signup flow (before the product)
The path from landing page to first product experience. Every unnecessary
step costs 10–15% of users. Optimal: social login (Google, GitHub) →
one qualifying question → inside the product. Under 60 seconds.

**The one qualifying question:** ask only what is necessary to personalise
the experience. "What will you primarily use [Product] for?" with 4–6
options is sufficient. Do not ask for company size, phone number, or
payment details at this stage.

### Layer 2: Welcome screen (first thing they see)
The first screen a user sees after signup. Options:

**Blank state with guidance:** "Create your first project →" with context
about what the product does. Simple, clear, low anxiety.

**Template selection:** "Choose a starting point" with 4–6 use-case
templates. Reduces blank page paralysis. Notion's approach — immediately
provides value without requiring the user to create anything.

**Setup wizard:** step-by-step configuration (workspace name, invite
teammates, connect integrations). Good for team tools where configuration
is necessary before the product is useful.

**Recommendation:** template selection or a minimal 2–3 step wizard.
Blank states with no guidance are the highest-churn first experiences.

### Layer 3: Onboarding checklist
A persistent sidebar or modal showing 3–5 key actions to complete.
Drives engagement through the Zeigarnik effect (compulsion to complete
incomplete tasks) and the endowed progress effect (starting the checklist
at 20% complete rather than 0% increases completion rates by 30%).

**Optimal checklist structure:**
- 3–5 items maximum
- Each item completable in under 3 minutes
- Time estimate shown per item ("~2 min")
- Progress bar visible
- Celebration on completion (Asana's flying unicorn is the benchmark)
- Checklist disappears after completion — don't leave it visible as a
  permanent reminder of tasks the user has already done

**Checklist items should be your aha moment path** — not feature
demonstrations. If your aha moment is "create a project AND invite a
teammate," those are your first two checklist items.

### Layer 4: Contextual tooltips and hotspots
Triggered by specific user actions or locations, not shown in sequence.
Good for surfacing feature discovery at the moment of relevance.

**What works:**
- Single-sentence tooltip appearing when a user first encounters a feature
- Hotspot (pulsing dot) on an undiscovered feature after the user has
  been active for 3+ sessions
- "Did you know?" tooltip triggered by a user doing something manually
  that could be automated

**What doesn't work:**
- Sequential product tours that walk users through every feature linearly
- Tooltips that appear on every page before the user has done anything
- More than 3 tooltips visible simultaneously

### Layer 5: In-app messaging
Chat-based prompts, banners, and modals triggered by user behaviour.
Tools: Intercom, Appcues, Pendo, Customer.io.

**Highest-impact in-app message triggers:**
- User has been active for 3 days but hasn't invited a teammate → "Your
  work is better together — invite someone to your workspace"
- User hits 80% of free plan limit → upgrade prompt with specific context
- User completes onboarding checklist → "You're set up! Here's what
  most teams do next..."
- User hasn't logged in for 5 days → re-engagement prompt

---

## The onboarding for different user types

### Solo users
Goal: reach their first personal win as fast as possible.
Path: signup → template selection → first created item → share/export.
Time target: under 10 minutes.

### Team admins
Goal: set up the workspace for their team.
Path: signup → workspace configuration → invite teammates → assign first
project. Time target: under 20 minutes.

### Enterprise users (IT admin)
Goal: SSO configuration, user provisioning, security settings.
Path: admin console → SSO setup → SCIM configuration → bulk user import.
Different onboarding entirely — document-led rather than product-led.

Route each persona appropriately. The signup routing question should
determine which onboarding path the user sees.

---

## Onboarding UX principles

**Show, don't tell.** A 30-second GIF of the feature in action converts
better than a paragraph of description. Embed short videos in tooltips
and empty states.

**Never block the user.** Forced product tours that won't let the user
skip generate resentment, not activation. Make everything skippable.
Motivated users will explore themselves; unmotivated users won't sit
through a tour regardless.

**Pre-fill where possible.** The user is logged in. You know their email,
name, and any intake information they provided. Pre-fill every form field
you can. Never ask for information you already have.

**Celebrate small wins.** Micro-animations, confetti, encouraging copy
at each checklist item completion ("Nice work!") reinforce positive
associations with the product and drive continued engagement.

**Remove decisions.** Every decision point in onboarding is a churn risk.
"Would you like to start with a template or a blank page?" is two options
fewer than "Would you like to create a project, import from another tool,
use a template, or start with the tutorial?" Present the best default,
not all options.

---

## Onboarding tools

| Tool | Best for | Pricing |
|------|---------|---------|
| Appcues | Product tours, tooltips, checklists | $249+/month |
| Pendo | Detailed analytics + in-app guidance | $7,000+/year |
| Intercom | In-app chat + onboarding messages | $74+/month |
| Customer.io | Behavioural email + in-app messaging | $100+/month |
| Userflow | Checklists, tours, no-code | $240+/month |
| Chameleon | Onboarding + microsurveys | $279+/month |
| Custom built | Full control, no monthly cost | Engineering time |

**For early stage ($0–$1M ARR):** build key onboarding elements natively
(checklist, welcome screen, template selection). Use Intercom for in-app
messaging. Invest in tools after activation rate is measured and understood.

---

## Measuring onboarding effectiveness

**Funnel metrics:**
- Signup → first session: >80% (users who sign up should start the product)
- First session → checklist started: >60%
- Checklist started → completed: >40%
- Checklist completed → aha moment: >70%
- Aha moment → Day 7 active: >50%

**If a stage is below target:** the problem is usually at that specific
transition. Fix the bottleneck before optimising anything upstream.

---

## Output format

1. Audit the current onboarding flow against the five-layer architecture
2. Identify the highest-churn transition in the current funnel
3. Design the welcome screen — template selection, wizard, or blank state
4. Write the onboarding checklist — 3–5 items, each linked to the aha moment path
5. Specify the first 3 contextual tooltips — trigger condition and copy
6. Define the in-app message triggers for Days 1, 3, 5, and 7
