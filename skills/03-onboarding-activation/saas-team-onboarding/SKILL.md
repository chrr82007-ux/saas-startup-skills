---
name: saas-team-onboarding
description: >
  Use this skill whenever a SaaS founder needs to design or improve the
  onboarding experience specifically for teams rather than individual users.
  Trigger on: "team onboarding", "onboarding multiple users", "how do I
  onboard a whole team", "workspace setup", "admin onboarding", "how do I
  get a whole company using my product", "team adoption", "rolling out to
  a team", "how do I get buy-in from a whole team", "team workspace setup",
  "SSO onboarding", "enterprise onboarding", "how do I onboard enterprise
  clients", "white glove onboarding", "team kickoff", "how do I configure
  my product for a new team", "team vs individual onboarding", or any question
  about getting a group of people rather than a single user successfully
  started with a SaaS product.
---

# SaaS Team Onboarding

## Individual vs team onboarding: fundamentally different problems

Individual onboarding is a solo journey: one person, one aha moment,
one conversion decision.

Team onboarding is a coordination problem: multiple people, multiple
aha moments, an admin setting up the workspace, end users learning the
tool, and a buying decision that often involves someone who barely uses
the product.

The failure mode for team onboarding is not confusion — it's abandonment
by the admin. If the person responsible for setting up the workspace
finds the setup overwhelming, they deprioritise it, and the team never
gets started. Admin abandonment is the #1 cause of team churn in the
first 30 days.

---

## The two distinct team user types

### The admin / champion
Sets up the workspace, invites the team, configures permissions and
integrations. Evaluating the product. Has the most context and the
most to lose if the rollout fails.

**Their primary fear:** wasting the team's time on a tool that doesn't
stick.

**Onboarding goal:** make workspace setup fast and confidence-inspiring.
Show them what the team will see before anyone else is invited.

### End users / team members
Invited into a pre-configured workspace. Have less context about why
the tool was chosen. May be resistant to another new tool.

**Their primary fear:** learning curve on top of existing workload.

**Onboarding goal:** get to first value without requiring deep product
knowledge. Templates and pre-configured workflows do this — the admin's
setup should mean end users get a "ready to use" workspace, not a blank one.

---

## The admin onboarding flow

### Step 1: Workspace configuration (before the team is invited)

Prompt the admin to configure the workspace before inviting anyone.
This means:
- Setting the workspace name and branding
- Creating the first project or space (pre-populated with a template)
- Configuring the key settings (notifications, permissions defaults)
- Optionally connecting key integrations (Slack, Google Calendar)

Show a progress indicator: "Your workspace is X% ready for your team."
The admin should feel confident the team is joining something useful,
not something empty.

### Step 2: The team invitation flow

Make inviting the team the natural next step after workspace configuration —
not an afterthought buried in settings.

**Best practice:** bulk invite via email addresses OR share a join link.
The join link (a URL that anyone can use to join the workspace) is
dramatically more effective for team rollouts than individual email
invitations — it removes the friction of typing every email address.

Show a preview: "Here's what your team will see when they join."

### Step 3: The admin welcome email

After the admin sets up the workspace, send them an email with:
- A shareable "your team workspace is ready" message they can forward
- The join link
- A checklist of 3 things to do before the first team meeting using the product
- An offer for a 30-minute setup call (converts well for mid-market accounts)

---

## End user onboarding (what happens when a teammate joins)

End users who join via invitation need a different path than self-serve
signups. They're joining an existing workspace — they need to understand
what's already there, not start from scratch.

**The teammate welcome experience:**
1. They accept the invitation → land directly in the shared workspace
   (not in generic onboarding)
2. A contextual tooltip or welcome modal: "Welcome to [Workspace Name].
   [Admin Name] has set this up for your team. Here's where to start."
3. Guided tour of only the sections relevant to their role
4. Their first action: complete a task or review a project already
   assigned to them (pre-assigned by the admin) — immediate context

**The pre-assignment strategy:** before inviting the team, the admin
assigns specific tasks to each teammate. When teammates join, they
have something waiting for them. This is dramatically more effective
than joining an empty workspace.

---

## Enterprise and white-glove onboarding

For accounts above $10K ACV, self-serve onboarding is insufficient.
Enterprise onboarding is a project, typically spanning 30–90 days.

### The enterprise onboarding project plan

**Days 1–5: Kickoff**
- 45-minute kickoff call with the admin and IT contact
- SSO configuration and SCIM provisioning
- Workspace configuration aligned to their specific use case
- Identification of the internal champion and power users

**Days 6–15: Pilot deployment**
- Roll out to 5–10 pilot users (the most enthusiastic team)
- Daily check-in with the champion for the first week
- Address bugs, configuration issues, and training gaps immediately

**Days 16–30: Broader rollout**
- Expand to full team based on pilot learnings
- Admin training session (recorded)
- End user training session(s) — department by department for large orgs

**Days 31–90: Adoption monitoring**
- Weekly usage report shared with the champion
- Identify low-adoption users and address individually
- Set up automations and integrations that reduce friction
- Executive business review at day 90

---

## Team onboarding metrics

| Metric | Definition | Target |
|--------|-----------|--------|
| Team activation rate | % of invited teammates who complete onboarding | 60%+ |
| Admin setup completion | % of admins who complete workspace config | 70%+ |
| Time to first team action | Days from signup to first shared action | <3 days |
| 30-day team retention | % of teams with 50%+ members still active | 65%+ |
| Seat utilisation | Active users ÷ invited users after 30 days | 70%+ |

---

## Output format for this skill

When applying this skill to a specific product:

1. **Design the admin flow** — workspace config steps before team invitation
2. **Write the admin welcome email** — with sharable message and join link
3. **Design the teammate welcome experience** — what they see on first login
4. **Recommend the pre-assignment strategy** — what the admin should set up
   before inviting the team
5. **Define the enterprise onboarding project plan** — 30/60/90 milestones
   for accounts above the ACV threshold
