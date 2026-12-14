# 🛡️ Workflow: Approve a New AI Tool

> **Business need**: Risk & compliance | **Time**: 3-10 working days per tool | **Agents**: 6 | **Human checkpoints**: 3

---

## When to use it

Someone on your team wants to use a new AI tool, chatbot, plug-in or automation: a meeting recorder, a CV screener, an AI feature inside your accounting software, a workflow that sends emails by itself. Before staff put company or customer data into it, you want to know what it touches, what could go wrong, and what rules apply.

**Trigger**: a staff member asks "can we use [tool]?", a vendor offers an AI add-on, or you discover a tool already in use without approval.

## What you get at the end

- A one-page data map: what data goes into the tool, where it is stored, and who can see it
- A privacy and security risk rating (red / amber / green) with the reasons
- A list of contract and terms-of-service points to accept, negotiate or refuse
- A clear decision: approved, approved with conditions, or not approved
- Short usage rules for staff, including what must go through the private gateway
- A review date to check the tool again

## What you need before you start

- The tool's name, website, and what the requester wants to use it for
- Its terms of service, privacy policy and data processing agreement (DPA), if it has one
- Any security information the vendor publishes (certifications, where data is hosted)
- A list of which teams would use it and what kind of data they would put in
- Your current IT, data and acceptable-use policies, if any

> **Privacy**: do not test a new tool with real customer or staff data. Use made-up examples until it is approved. When you run this review with AI agents, send it through Agency Shield (or another private gateway) so internal details and any sample data are masked before they reach an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Automation Governance Architect (`automation-governance-architect`) | Checks the use case: is it worth it, what must stay human-controlled, who owns it |
| 2 | Data Privacy Officer (`data-privacy-officer`) | Maps personal data, checks the legal basis and data-protection duties, rates privacy risk |
| 3 | Privacy Engineer (`engineering-privacy-engineer`) | Checks what the tool really stores, logs and trains on, and how data is deleted |
| 4 | Security Architect (`security-architect`) | Reviews access, connections to your systems, and what happens if the tool is breached |
| 5 | Legal Compliance Checker (`support-legal-compliance-checker`) | Reviews the terms of service and DPA; flags risky clauses |
| 6 | Compliance Auditor (`security-compliance-auditor`) | Turns the findings into conditions, usage rules and evidence to keep on file |

## Step by step

```
Day 1  SHOULD WE EVEN DO THIS?
└── Automation Governance Architect → value vs risk, human-control points, owner
    ✋ CHECKPOINT 1 — Owner decides if the use case is worth reviewing.
       Stop here if the answer is no.

Day 2-6  CHECK THE RISKS (in parallel)
├── Data Privacy Officer → data map, data-protection duties, privacy risk rating
├── Privacy Engineer → storage, logs, model training, deletion, data location
├── Security Architect → access, integrations, breach impact, required controls
└── Legal Compliance Checker → terms of service and DPA: red / amber / green
    ✋ CHECKPOINT 2 — Owner + the person responsible for data protection agree
       the overall risk and which conditions are must-haves.

Day 7-10  DECIDE & SET RULES
└── Compliance Auditor → approval record, conditions, staff usage rules, review date
    ✋ CHECKPOINT 3 — Owner signs the decision: approved / approved with
       conditions / not approved. Staff are told the rules before first use.
```

## Copy-paste prompts

**Step 1 — Automation Governance Architect**
```
A team member wants to use [tool name] for [use case]. It would be used by
[teams] about [how often]. Tell us: the real time or money it saves, what could
go wrong, which steps must stay with a human, who should own the tool, and what
the fallback is if it stops working. Recommend: review it, change the use case,
or drop it.
```

**Step 2 — Data Privacy Officer**
```
Here is what [tool name] does [paste description] and the data staff would put
in [list: e.g. customer names, emails, invoices, CVs]. Build a simple data map:
what data, whose data, where it goes, where it is stored, who can access it,
how long it is kept. We are in Qatar, so consider Qatar's personal data
protection law (Law No. 13 of 2016) in general terms, plus any foreign laws the
vendor falls under. Rate privacy risk red / amber / green and list what we must
do before use. We will confirm legal points with our lawyer.
```

**Step 3 — Privacy Engineer**
```
Read this privacy policy and documentation [attach] for [tool name]. Answer in
plain English: Does it store our inputs? For how long? Does it use our data to
train its models, and can we switch that off? Which country is data stored in?
Can we delete our data, and is there proof? What would need to be masked before
data goes in, if we route it through our private AI gateway?
```

**Step 4 — Security Architect**
```
[Tool name] would connect to [systems, e.g. email, shared drive, CRM] using
[login method]. Review the security: what access it asks for, whether it needs
that much, how staff log in (single sign-on, two-step login), what an attacker
could do if the tool or an account were hacked, and the minimum controls we
should require. Keep it short and rate each point red / amber / green.
```

**Step 5 — Legal Compliance Checker**
```
Review these terms [attach terms of service, DPA, order form] for [tool name].
List every clause about: ownership of our data and outputs, use of our data for
training, confidentiality, data location and transfers, breach notice, liability
caps, price changes, termination and getting our data back. Rate each red /
amber / green for a company of our size and suggest what to ask for instead.
This is a first review; we will confirm with our lawyer.
```

**Step 6 — Compliance Auditor**
```
Using these findings [paste steps 1-5], write: (1) a one-page approval record
with the decision options and conditions, (2) usage rules for staff in plain
language: allowed data, banned data, when to use the private gateway, who to ask,
(3) a list of evidence to keep on file, and (4) a review date and what would
trigger an early review.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Owner / business lead | The use case is worth reviewing |
| 2 | Owner + data protection lead (with lawyer if red items) | Overall risk and must-have conditions |
| 3 | Owner | Final decision and the staff usage rules |

## How you know it worked

- Every AI tool in use is on one approved list, with an owner and a review date
- No customer or staff personal data goes into a tool that was not approved
- Staff know which data must go through the private gateway, and use it
- New tool requests get an answer within 10 working days

## Make it yours

- Replace the step prompts' [brackets] with your own details once, then save them.
- Low-risk tools (no personal or confidential data): run steps 1, 5 and 6 only.
- Tools that touch customer, health, financial or staff data: always run every step and involve your lawyer.
- Keep each approval record: it becomes your evidence if a client or regulator asks how you control AI.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent automation-governance-architect,data-privacy-officer,engineering-privacy-engineer,security-architect,support-legal-compliance-checker,security-compliance-auditor
```
