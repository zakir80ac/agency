# 🤝 Workflow: Run a Key Account Review

> **Business need**: Customer retention & growth | **Time**: 5-10 working days per account, every quarter | **Agents**: 5 | **Human checkpoints**: 3

---

## When to use it

A small number of customers bring in most of your revenue. You want to meet each of them every quarter to show the value you delivered, hear their concerns early, agree next steps and find honest ways to do more business together. This is often called a QBR (quarterly business review).

**Trigger**: the start of each quarter, a contract renewal coming up in the next 3-6 months, or warning signs from a big customer (fewer orders, slow payments, a new decision maker).

## What you get at the end

- One trusted set of numbers per account: what they bought, paid and used this quarter
- A health score: is this account growing, stable or at risk, and why
- A short review pack to present to the customer, focused on their goals
- A list of real growth opportunities, each one checked and ranked
- A follow-up summary with agreed actions, owners and dates, sent after the meeting

## What you need before you start

- Your list of key accounts (for example your top 10 by revenue or profit)
- Sales, invoices, payments and orders for each account for the last 4 quarters
- Support tickets, complaints and delivery issues for each account
- Contract details: renewal date, prices, terms
- Notes on the people involved: who decides, who uses, who supports you

> **Privacy**: account revenue, prices, contracts and contact names are highly sensitive. Run this workflow through Agency Shield (or another private gateway) so customer names, figures and personal data are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Data Consolidation Agent (`data-consolidation-agent`) | Pulls the account's sales, invoice and order data into one checked set of numbers |
| 2 | Customer Success Manager (`customer-success-manager`) | Scores the account's health, spots risk of leaving and reviews results against their goals |
| 3 | Account Strategist (`sales-account-strategist`) | Maps the people, designs the review meeting and finds growth opportunities |
| 4 | Deal Strategist (`sales-deal-strategist`) | Tests each growth opportunity: is it real, who decides, what could stop it |
| 5 | Executive Summary Generator (`support-executive-summary-generator`) | Writes the one-page internal brief and the follow-up summary for the customer |

## Step by step

```
Day 1-2  GATHER
├── Data Consolidation Agent → one clean set of numbers per account, with gaps flagged
└── Customer Success Manager → health score (green / amber / red) + reasons
    ✋ CHECKPOINT 1 — Owner / account lead checks the numbers and agrees the health score.

Day 3-5  PREPARE
├── Account Strategist → people map, meeting agenda, review pack, growth ideas
└── Deal Strategist → each growth idea tested and ranked; weak ones dropped
    ✋ CHECKPOINT 2 — Owner approves the review pack, what to offer and any price or
                      discount, before anything is shared with the customer.

Day 6-10 MEET & FOLLOW UP
├── Hold the review meeting with the customer (people, not agents)
└── Executive Summary Generator → follow-up summary: what we heard, agreed actions
    ✋ CHECKPOINT 3 — Account lead checks the summary is accurate, then sends it.
```

## Copy-paste prompts

**Step 1 — Data Consolidation Agent**
```
Here is the data for our customer [account name] for the last 4 quarters [attach:
sales, invoices, payments, orders]. Combine it into one table per quarter: revenue,
number of orders, average order size, products or services bought, days to pay,
and credit notes or refunds. Remove duplicates, show totals, and flag anything
that does not add up or is missing. Do not guess missing numbers.
```

**Step 2 — Customer Success Manager**
```
Account: [name, what they buy, contract value, renewal date]. Their goals with us:
[list]. Numbers [paste from Step 1]. Support and complaints [paste]. Relationship
notes [paste]. Give a health score (green / amber / red) with the 3 main reasons.
List the warning signs, what results we delivered against their goals, and the
3 actions that would most improve the relationship this quarter.
```

**Step 3 — Account Strategist**
```
Using this account picture [paste Steps 1-2] and these contacts [list: name/role,
how they feel about us], do three things: (1) map the people — decision maker,
users, supporters, blockers — and who we are missing; (2) design a 60-minute
review meeting agenda that starts with their goals and results, not our sales;
(3) list possible growth opportunities (more volume, new services, other
departments or branches) with the reason each one fits them.
```

**Step 4 — Deal Strategist**
```
Here are growth opportunities for [account] [paste]. For each, check: is there a
real need and budget, who decides, what is the timing, who else they could buy
from, and what could stop it. Score each 1-5 and say whether to raise it in this
meeting, raise it later, or drop it. Be honest: do not keep weak ideas.
```

**Step 5 — Executive Summary Generator**
```
Before the meeting: write a one-page internal brief for our team on [account]
[paste Steps 1-4]: situation, risks, goals for the meeting, what we will and will
not offer. After the meeting: using my notes [paste], write a short, polite
follow-up summary for the customer: what we reviewed, what we heard, agreed
actions with owner and date, and the next review date.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Owner / account lead | The numbers are right and the health score is fair |
| 2 | Owner (+ finance for prices) | What goes in the review pack, what to offer, any discount |
| 3 | Account lead | Follow-up summary is accurate before it is sent to the customer |

## How you know it worked

- Every key account has a review every quarter, on time
- At-risk accounts are spotted early and have a recovery plan
- Renewals are agreed before the deadline, not at the last minute
- Revenue from key accounts holds or grows year on year
- Agreed actions from each review are done before the next one

## Make it yours

- Replace the [brackets] with your own details once, then save the prompts.
- Smaller accounts: run a lighter review twice a year with Steps 1, 2 and 5 only.
- Gulf relationships often depend on personal trust: let the senior person lead the meeting, and keep the pack short.
- Keep each account's past reviews together so next quarter starts from the last agreed actions.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent data-consolidation-agent,customer-success-manager,sales-account-strategist,sales-deal-strategist,support-executive-summary-generator
```
