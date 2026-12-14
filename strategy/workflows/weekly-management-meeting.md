# 🗓️ Workflow: Run the Weekly Management Meeting

> **Business need**: Leadership & management | **Time**: 45-60 minutes per week (plus a one-time setup of about 1 week) | **Agents**: 5 | **Human checkpoints**: 2

---

## When to use it

Your weekly management meeting runs long, wanders between topics, and ends without clear decisions. The same problems come back every week because nobody owns the actions. You want a short, decision-focused meeting where everyone reads the numbers first and the time is spent deciding.

**Trigger**: every week, 1-2 working days before the meeting (for example, every Wednesday for a Sunday meeting).

## What you get at the end

- A 2-page pre-read pack every week: sales pipeline, cash, operations, and open actions
- A short agenda that lists only the decisions needed this week
- Clean meeting notes: decisions, actions with owner and due date, open questions
- One action tracker that carries over week to week, so nothing is forgotten
- A monthly view of which actions are late and which issues keep coming back

## What you need before you start

- Your CRM or sales list (open deals, values, stages, expected close dates)
- Your cash position: bank balance, money due in and out in the next 4-8 weeks
- 3-5 operations numbers you care about (orders delivered, complaints, stock, staff absence)
- Last week's action list, if you have one
- The meeting day, time, attendees and who chairs

> **Privacy**: sales figures, client names, salaries and cash balances are confidential. Run this workflow through Agency Shield (or another private gateway) so client names, amounts and staff details are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Pipeline Analyst (`sales-pipeline-analyst`) | Summarises the sales pipeline: what moved, what is stuck, what is at risk this month |
| 2 | Finance Tracker (`support-finance-tracker`) | Summarises cash: balance, money due in and out, overdue invoices, warning signs |
| 3 | Chief of Staff (`specialized-chief-of-staff`) | Builds the pre-read pack and agenda; turns updates into decisions the owner must make |
| 4 | Meeting Notes Specialist (`project-management-meeting-notes-specialist`) | Turns rough notes or a transcript into decisions, actions, owners, dates and open questions |
| 5 | Project Shepherd (`project-management-project-shepherd`) | Keeps the action tracker, chases owners, and flags late or repeating items |

## Step by step

```
2 days before  PREPARE THE NUMBERS (in parallel)
├── Pipeline Analyst → 1-paragraph sales summary + top 3 deals at risk
└── Finance Tracker → cash summary + overdue invoices + 4-8 week outlook

1 day before  BUILD THE PACK
└── Chief of Staff → 2-page pre-read + agenda of decisions needed
    ✋ CHECKPOINT 1 — Chair approves the agenda and sends the pack to
       attendees. Rule: no one presents what is already in the pack.

Meeting day (45-60 min)  DECIDE
└── People discuss and decide. Someone takes rough notes or records the call.

Same day  RECORD & FOLLOW UP
├── Meeting Notes Specialist → decisions, actions, owners, dates, open questions
└── Project Shepherd → updates the tracker; reminds owners mid-week
    ✋ CHECKPOINT 2 — Chair confirms the notes are correct before they are
       shared. Actions without an owner and a date are not accepted.
```

## Copy-paste prompts

**Step 1 — Pipeline Analyst**
```
Here is our sales pipeline export [attach or paste: deal, client, value in QAR,
stage, expected close date, last activity]. Compare it with last week [paste or
"no data"]. In under 150 words: total pipeline, what moved forward, what went
backward or went quiet for 14+ days, and the 3 deals most at risk this month,
each with one suggested action. End with one question the management team
should answer.
```

**Step 2 — Finance Tracker**
```
Here is our cash data [paste: bank balance, invoices due to us with dates,
bills and salaries due with dates]. In under 150 words: cash today, expected
cash in 4 and 8 weeks, overdue invoices over [amount] QAR with days overdue, and
any week where cash looks tight. Flag anything the owner must decide this week
(delay a payment, chase a client, draw on credit).
```

**Step 3 — Chief of Staff**
```
Build this week's management pre-read from: the sales summary [paste], the cash
summary [paste], these operations numbers [paste], and the open action list
[paste]. Keep it to 2 pages. Then write an agenda of no more than 5 items, each
phrased as a decision ("Decide whether to..."), with the owner presenting it and
minutes allowed. Put anything that is just information in the pack, not the
agenda.
```

**Step 4 — Meeting Notes Specialist**
```
Here are the rough notes / transcript from our management meeting on [date]
with [attendees] [paste]. Produce: decisions made, action items (task | owner |
due date), and open questions. Only include what was actually said. Mark any
action that has no owner or no date as "[needs owner]" or "[needs date]".
```

**Step 5 — Project Shepherd**
```
Here is our action tracker [paste] and this week's new actions [paste]. Update
the tracker: mark done, add new, and list overdue items with how many weeks late.
Flag any issue that has appeared in 3 or more meetings. Draft a short, polite
mid-week reminder for each owner with open actions.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Meeting chair (owner or general manager) | Agenda and pre-read are right; pack goes out |
| 2 | Meeting chair | Notes and actions are accurate before they are shared |

## How you know it worked

- The meeting finishes on time, most weeks in under 60 minutes
- Every agenda item ends with a decision or a clear "decide by [date]"
- More than 80% of actions are done by their due date
- Fewer issues come back week after week

## Make it yours

- Replace the step prompts' [brackets] with your own details once, then save them.
- Very small teams: merge steps 1 and 2 into one short numbers summary.
- Add a monthly version with the profit and loss statement and a review of late actions.
- Record the meeting only if everyone agrees, and delete recordings once the notes are approved.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent sales-pipeline-analyst,support-finance-tracker,specialized-chief-of-staff,project-management-meeting-notes-specialist,project-management-project-shepherd
```
