# 🤝 Workflow: Onboard a New Employee

> **Business need**: People & HR | **Time**: 90 days from signed offer (most agent work in the first 2 weeks) | **Agents**: 5 | **Human checkpoints**: 3

---

## When to use it

You have hired someone and they have signed the offer. You want them legally ready to work, set up with the right accounts on day one, and doing real work within 90 days, instead of sitting at an empty desk waiting for a laptop and a password.

**Trigger**: a candidate signs the offer letter, or a manager says "my new person starts on [date]".

## What you get at the end

- A pre-arrival checklist: documents, residence/work permit steps, medical and ID steps, with an owner and date for each
- An access list: which accounts, tools and keys the person gets on day one, and who approves each
- A first-week plan, hour by hour for day one and day by day after that
- A short training plan for the role, with what "trained" looks like
- 30 / 60 / 90-day check-in forms, with clear goals agreed with the manager

## What you need before you start

- The signed offer letter, job title, department, manager and start date
- The job description and the 3-5 results you expect in the first 90 days
- Your company's current onboarding documents, if any (handbook, policies, forms)
- A list of the systems your team uses (email, accounting, CRM, shared drives, building access)
- Whether the person is already in the country, transferring from another employer, or arriving from abroad

> **Privacy**: passports, ID numbers, medical results, bank details and salary are sensitive personal data. Run this workflow through Agency Shield (or another private gateway) so names, ID numbers and salary are masked before anything reaches an outside AI. Never paste a scan of a passport or ID into a public chat tool.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Recruitment Specialist (`recruitment-specialist`) | Lists the hiring paperwork and permit steps for this person's situation, as a checklist to confirm with HR or your PRO |
| 2 | HR Onboarding (`hr-onboarding`) | Builds the full onboarding plan: pre-arrival, welcome message, first week, 30/60/90 journey |
| 3 | IT Service Manager (`engineering-it-service-manager`) | Turns the role into a standard "new joiner" request: accounts, devices, access, and who approves each |
| 4 | Corporate Training Designer (`corporate-training-designer`) | Designs the role training: what to learn, in what order, and how to check it was learned |
| 5 | Operations Manager (`operations-manager`) | Sets measurable 30/60/90 goals and turns this hire into a repeatable onboarding checklist |

## Step by step

```
Before day 1 (from signed offer)  PREPARE
├── Recruitment Specialist → paperwork and permit checklist for this person's case
└── HR Onboarding → pre-arrival plan, welcome email, day-one schedule
    ✋ CHECKPOINT 1 — HR / PRO confirms the paperwork steps against the current
       official rules. Nobody starts work until they are legally cleared.

Last week before day 1  SET UP
├── IT Service Manager → new-joiner access request: accounts, devices, approvals
└── Corporate Training Designer → training plan for weeks 1-4
    ✋ CHECKPOINT 2 — Manager approves the access list (least access needed)
       and the first-week plan.

Day 1 to day 90  RUN & CHECK
├── HR Onboarding → reminders and check-in forms at day 30, 60, 90
└── Operations Manager → 30/60/90 goals with numbers; review notes each time
    ✋ CHECKPOINT 3 — Manager and employee hold the day-90 review: confirm in
       role, extend support, or raise concerns with HR.

After day 90
└── Operations Manager → update the onboarding checklist with what went wrong
```

## Copy-paste prompts

**Step 1 — Recruitment Specialist**
```
We have hired a [job title] who starts on [date]. Their situation: [already in
the country on our sponsorship / transferring from another employer / arriving
from abroad / national]. List every document and step we usually need before
they can start work (permits, residence ID, medical, contract registration,
attestation of certificates). For each give: who does it, what the employee must
provide, and the typical waiting time. Mark anything we must confirm with our
PRO or HR because rules and fees change.
```

**Step 2 — HR Onboarding**
```
Build an onboarding plan for [name or "the new hire"], [job title] in
[department], reporting to [manager], starting [date]. Include: a pre-arrival
checklist, a warm welcome email in English [and Arabic], a day-one schedule
hour by hour, a first-week plan, and 30/60/90-day check-in forms. Our working
days and hours are [e.g. Sunday-Thursday, 8-4]. Keep it simple for a company of
[number] people.
```

**Step 3 — IT Service Manager**
```
Create a standard new-joiner request for a [job title] in [department]. Our
systems are [list]. For each one give: access level (view / edit / admin), why
the role needs it, who approves it, and who sets it up. Give the person the
least access they need to do the job. Add the matching leaver checklist, so we
know exactly what to switch off if they leave.
```

**Step 4 — Corporate Training Designer**
```
Design a 4-week training plan for a new [job title]. The 3-5 results we expect
in 90 days are: [list]. Split it into: must know in week 1, learn by week 2,
learn by week 4. For each item give the method (shadowing, short session,
written guide, practice task), who teaches it, and a simple check that shows the
person can now do it. Note anything that should be offered in Arabic too.
```

**Step 5 — Operations Manager**
```
Turn these expected results [paste] into 30, 60 and 90-day goals for a new
[job title]. Each goal needs a number or a clear yes/no test. Then review how
this onboarding went [paste notes] and update our standard onboarding checklist:
what to add, remove, or start earlier next time.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | HR / PRO | Paperwork steps are correct under current rules; the person is cleared to start |
| 2 | Hiring manager | Access list and first-week plan are approved |
| 3 | Manager + employee (with HR) | Day-90 outcome: confirmed in role, more support, or concerns raised |

## How you know it worked

- Laptop, email and system access ready before 10am on day one
- No start-date delays caused by missing documents
- 30/60/90 check-ins happen on time, with written notes
- The new person hits most of their 90-day goals, and is still with you a year later

## Make it yours

- Replace the step prompts' [brackets] with your own details once, then save them.
- Small teams: let one person own steps 2-5 and keep a single shared checklist.
- Hiring several people for the same role: reuse the training plan and access list, and only update names and dates.
- Probation length and paperwork depend on the contract and current labour rules: check with HR or your lawyer.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent recruitment-specialist,hr-onboarding,engineering-it-service-manager,corporate-training-designer,operations-manager
```
