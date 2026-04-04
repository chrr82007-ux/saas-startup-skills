---
name: saas-api-first
description: >
  Use this skill whenever a SaaS founder needs to think about API strategy,
  platform thinking, or building for developer extensibility. Trigger on:
  "API first", "should I build an API", "public API strategy", "API
  monetisation", "developer platform", "how do I build a platform", "API
  documentation", "webhooks", "how do I make my product extensible",
  "platform vs product", "API rate limits", "API pricing", "how does Linear
  use its API", "Notion API", "developer ecosystem", "how do I attract
  developers", "API as distribution", "API gateway", "REST vs GraphQL for
  SaaS", "building a developer community", or any question about exposing
  your product's functionality through an API and the strategic implications
  of doing so.
---

# SaaS API-First Strategy

## What API-first means

API-first means designing your product so that everything available in
the UI is also accessible through an API. The API is not an afterthought
— it is the foundation on which the UI is built.

The practical consequence: if something can be done in your product's
interface, a developer can do it programmatically. This unlocks:
- Custom integrations that your team would never build
- Enterprise automation workflows
- Third-party app development on your platform
- Data export and interoperability (critical for enterprise trust)
- Developer community and evangelism

---

## Why API-first drives business outcomes

**Retention:** products with rich APIs have dramatically higher switching
costs. Churning means rewriting custom integrations and automation workflows —
a significant engineering investment for the customer's team.

**Enterprise sales:** "Do you have an API?" is one of the first questions
enterprise procurement teams ask. No API = no enterprise deal in most cases.

**Developer distribution:** Linear's API is so fast and clean that developers
build on it enthusiastically and share what they build. Every app built
on your API is a distribution channel.

**Platform premium:** platform companies (products with rich APIs and
ecosystems) command 2x revenue multiples compared to traditional SaaS.
The market values ecosystem defensibility.

---

## What to include in a production-grade public API

### Authentication
- OAuth 2.0 for user-level authentication (required for third-party apps)
- API keys for server-to-server authentication (simpler, appropriate
  for direct integrations)
- Clear token scope definitions (read, write, admin)

### Core resources
Every major data object in your product should be accessible via API:
- CRUD operations (Create, Read, Update, Delete) for each resource
- List endpoints with pagination (cursor-based pagination is standard)
- Filter and sort parameters

### Webhooks
Webhooks are the inverse of API calls — instead of your customer polling
your API for changes, you push changes to them in real-time.

Essential webhook events:
- Object created, updated, deleted
- Status changes
- User actions that trigger downstream workflows

Reliability requirements: idempotency keys (so duplicate deliveries
don't cause duplicate actions), retry logic with exponential backoff,
webhook signature verification (HMAC).

### Rate limiting
Protect your infrastructure and ensure fair access:
- Rate limits per API key (e.g., 1,000 requests per minute)
- Clear rate limit headers in responses (X-RateLimit-Remaining)
- Graceful 429 responses with retry-after timing
- Higher limits for enterprise customers (commercial incentive)

### Versioning
API versioning prevents breaking changes from disrupting existing integrations:
- URL versioning: `/v1/projects` → `/v2/projects`
- Deprecation policy: minimum 6 months notice before removing v1
- Changelog: every API change documented with migration guides

---

## API documentation: the most important developer investment

Bad API documentation kills developer adoption regardless of API quality.
Good documentation turns developers into product evangelists.

**Minimum documentation requirements:**
- Authentication setup (< 5 minutes to first authenticated request)
- Quick start guide (create, read, update one resource end-to-end)
- Complete reference (every endpoint, parameter, response type documented)
- Error codes (every error with its meaning and recommended action)
- Code examples in at least 3 languages (JavaScript, Python, cURL)

**Documentation tools:**
- Readme.com — best-in-class developer experience, $99+/month
- Stoplight — API design and documentation, $39+/month
- GitBook — documentation hosting, $6.70+/user/month
- Custom (built on OpenAPI/Swagger spec) — most control, most maintenance

Linear's documentation is held up as the gold standard for SaaS API docs.
Fast, clear, with working code examples for every endpoint.

---

## API rate limits and monetisation

API rate limits serve two purposes: infrastructure protection and commercial
differentiation.

**Tiered rate limits by plan:**
- Free: 100 requests/minute (exploration, personal projects)
- Pro: 500 requests/minute (production use, small teams)
- Business: 2,000 requests/minute (teams with significant automation)
- Enterprise: custom (negotiate based on expected volume)

Higher limits are a legitimate enterprise upgrade incentive. When an
enterprise customer's automation workflows need more throughput than
Business plan limits allow, upgrading becomes a technical necessity.

**API usage as an expansion signal:** monitor API usage per account.
Accounts approaching rate limits are candidates for proactive upgrade
outreach from customer success.

---

## Building a developer community

A developer community multiplies the value of your API by building things
your team would never build:

- Custom integrations with niche tools
- Automation templates shared publicly
- Browser extensions that extend your product
- Mobile apps (if you're web-only)
- Industry-specific workflow tools built on your platform

**How to seed the developer community:**
1. Build something impressive on your own API — show, don't just tell
2. Open source your SDKs and client libraries
3. Create a public community (Discord works well for developers)
4. Feature community-built integrations in your documentation
5. Offer a developer program with higher rate limits and early API access

Linear's approach: the founders and team actively use and promote the
Linear API themselves. They build their own workflows publicly, which
encourages the community to do the same.

---

## Output format for this skill

When applying this skill to a specific product:

1. **Assess current API maturity** — no API / internal only / public v1 / mature
2. **Define the core resource set** — which objects need CRUD API access first
3. **Design the webhook event list** — which events to emit
4. **Propose the rate limit tiers** — by plan with commercial rationale
5. **Recommend the documentation approach** — tool and minimum content set
6. **Define the developer community first step** — one action to start
   seeding the ecosystem
