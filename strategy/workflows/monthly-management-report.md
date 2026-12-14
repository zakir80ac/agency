# 📊 Workflow: Monthly Management Report

> **Business need**: Reporting & governance | **Time**: 3-5 working days each month | **Agents**: 7 | **Human checkpoints**: 3

---

## When to use it

You or your board need one clear picture of the business every month: sales, cash, operations, risks and the decisions waiting. Today the numbers sit in different spreadsheets and systems, and the report takes too long or does not get done.

**Trigger**: the month closes, or the board or partners ask for a regular update.

## What you get at the end

- One trusted set of numbers, with duplicates and mismatches fixed
- A short report pack: sales, cash, operations KPIs (key performance indicators: the few numbers that show how the business is doing), risks and decisions needed
- A one-page summary on top that the owner can read in five minutes
- The right version delivered to the right people, with a record of who received it

## What you need before you start

- Sales data for the month (invoices, orders or CRM export)
- Bank balances, the profit and loss statement, and unpaid customer and supplier invoices
- Your budget or targets for the month
- Two or three operations numbers you care about (for example: orders delivered on time, staff headcount, customer complaints)
- The list of people who receive the report, and what each may see

> **Privacy**: financial results, salaries and customer data are confidential. Run this workflow through Agency Shield (or another private gateway) so your numbers stay on your own systems and are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Data Consolidation Agent (`data-consolidation-agent`) | Merges sales numbers from different files into one trusted set; removes duplicates and flags gaps |
| 2 | FP&A Analyst (`finance-fpa-analyst`) | Compares actuals with budget, explains the differences, updates the forecast |
| 3 | Financial Analyst (`finance-financial-analyst`) | Analyses cash flow, margins and working capital; shows what the numbers mean |
| 4 | Analytics Reporter (`support-analytics-reporter`) | Builds the KPI dashboard and trend charts, with data-quality notes |
| 5 | Chief of Staff (`specialized-chief-of-staff`) | Collects risks, open issues and decisions needed from each team lead |
| 6 | Executive Summary Generator (`support-executive-summary-generator`) | Writes the one-page summary on top of the pack |
| 7 | Report Distribution Agent (`report-distribution-agent`) | Sends each reader the right version and logs every delivery |

## Step by step

```
Day 1-2  GATHER & CHECK THE NUMBERS
├── Data Consolidation Agent → one clean data set; list of gaps and mismatches
└── Chief of Staff → asks each team lead for risks, issues, decisions needed
    ✋ CHECKPOINT 1 — Finance lead or accountant confirms the numbers are
                     complete and match the books. Fix gaps before going on.

Day 2-4  ANALYSE (in parallel)
├── FP&A Analyst → budget vs actual, reasons for big differences, new forecast
├── Financial Analyst → cash, margins, money owed to and by us
└── Analytics Reporter → KPI dashboard and 12-month trends

Day 4    WRITE
└── Executive Summary Generator → one-page summary: what happened, why, what next
    ✋ CHECKPOINT 2 — Owner reviews the whole pack and agrees the decisions
                     list and the message. Nothing goes out before this.

Day 5    SEND
└── Report Distribution Agent → prepares the send list and versions per reader
    ✋ CHECKPOINT 3 — Owner approves who receives which version, then send.
```

## Copy-paste prompts

**Step 1 — Data Consolidation Agent**
```
Here are this month's data files [attach: sales export, invoice list, other].
Merge them into one table: date | customer | product/service | amount (QAR) |
salesperson | branch. Remove duplicates (same invoice in two files, same customer
spelled two ways). List every gap or mismatch you found and which file it came
from. Give totals for the month and year to date.
```

**Step 2 — FP&A Analyst**
```
Here are this month's results [paste] and our budget [paste]. Show budget vs
actual for revenue, gross margin, main costs and profit. For every difference
bigger than [10%], explain the likely reason in one sentence and say whether it
is timing or permanent. Update the forecast for the rest of the year.
```

**Step 3 — Financial Analyst**
```
Here are our bank balances, profit and loss, and unpaid customer and supplier
invoices [paste]. Explain in plain English: how much cash we have, how many
months it covers, how fast customers are paying us, and any warning signs.
State every assumption you make.
```

**Step 4 — Analytics Reporter**
```
Build a one-page KPI dashboard from this data [paste]. KPIs: [sales, gross
margin, cash, overdue invoices, plus 2-3 operations numbers]. Show this month,
last month, same month last year and a 12-month trend. Mark any number where
the data quality is weak.
```

**Step 5 — Chief of Staff**
```
Draft a short message to each team lead [list names/roles] asking for: top
achievement this month, top problem, any risk the owner should know, and any
decision they need from the owner by [date]. Then combine their replies [paste]
into one risks-and-decisions list, ranked by urgency.
```

**Step 6 — Executive Summary Generator**
```
Write a one-page summary of this month's report pack [paste]. Structure:
headline in one sentence, 3 things that went well, 3 that need attention, cash
position, and the decisions needed from the owner or board with a deadline for
each. Plain English, no jargon.
```

**Step 7 — Report Distribution Agent**
```
Here is the final report pack [attach] and our readers [list: name | role |
what they may see]. Prepare the send list: the full pack for the board, a
version without salaries for managers, and the summary only for [others].
Draft the cover message in English and Arabic. Log who receives what.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Finance lead / accountant | The numbers are complete and match the books |
| 2 | Owner | The report is accurate and the decisions list is right |
| 3 | Owner | Who receives which version; then it is sent |

## How you know it worked

- The report goes out by the same working day every month
- The board spends its time on decisions, not on questioning the numbers
- Decisions from last month's report are tracked and closed
- Preparing the pack takes fewer hours each month

## Make it yours

- Replace the step prompts' [brackets] with your own details once, then save them.
- Small business: skip steps 3 and 7 and send the pack yourself.
- During Ramadan, agree an earlier or later report date with the board in advance.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent data-consolidation-agent,finance-fpa-analyst,finance-financial-analyst,support-analytics-reporter,specialized-chief-of-staff,support-executive-summary-generator,report-distribution-agent
```
