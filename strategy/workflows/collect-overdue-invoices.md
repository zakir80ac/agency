# 💰 Workflow: Collect Overdue Invoices

> **Business need**: Cash & collections | **Time**: 2-4 weeks per collection cycle | **Agents**: 6 | **Human checkpoints**: 3

---

## When to use it

Customers owe you money past the due date, and cash is getting tight. You want to get paid faster without damaging good relationships, and you want to know which unpaid invoices need a firm push, which need a phone call from you, and which may never come in.

**Trigger**: your overdue balance grows two months in a row, one large invoice passes 60 days, or you run a monthly collections review.

## What you get at the end

- An aged-receivables list: who owes what, for how long, sorted by risk and size
- A reminder plan per customer, from a polite nudge to a firm final notice, in English and Arabic
- A short escalation file for the few accounts that need a lawyer or a formal demand
- A cash forecast showing when the money is likely to arrive, and what happens if it does not

## What you need before you start

- Your list of unpaid invoices from your accounting system (customer, invoice number, amount in QAR, invoice date, due date)
- The payment terms in each customer's contract or purchase order
- Notes on any disputes, partial payments or promises to pay
- Your current cash position and main payments due in the next 90 days (salaries, rent, suppliers)

> **Privacy**: customer names, amounts and bank details are confidential. Run this workflow through Agency Shield (or another private gateway) so customer and financial data stay on your own systems and are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Bookkeeper & Controller (`finance-bookkeeper-controller`) | Checks the unpaid list against the books, builds the aged-receivables report, flags errors and disputes |
| 2 | Account Strategist (`sales-account-strategist`) | Maps who to contact at each customer (finance, approver, decision maker) and how important the relationship is |
| 3 | Customer Success Manager (`customer-success-manager`) | Writes the reminder sequence, from polite to firm, matched to each customer's history |
| 4 | Legal Document Review (`legal-document-review`) | Reads the contract terms for the escalated accounts: late-payment clauses, dispute steps, what you can claim |
| 5 | FP&A Analyst (`finance-fpa-analyst`) | Turns expected payments into a cash forecast with best / likely / worst cases |
| 6 | Executive Summary Generator (`support-executive-summary-generator`) | Writes a one-page collections summary for the owner, with decisions needed |

## Step by step

```
Day 1-2   CLEAN THE LIST
├── Bookkeeper & Controller → aged list (0-30 / 31-60 / 61-90 / 90+ days),
│                             errors fixed, disputes separated
└── Account Strategist → right contact per customer + relationship value
    ✋ CHECKPOINT 1 — Owner confirms the list: which invoices to chase, which
                     to hold (disputes, key relationships), which to call personally.

Day 3-5   PREPARE THE REMINDERS
├── Customer Success Manager → reminder sequence per customer (nudge → firm →
│                              final notice), English and Arabic
└── Legal Document Review → contract check for 90+ day or high-value accounts
    ✋ CHECKPOINT 2 — Owner or finance lead approves every message before it is
                     sent. Nothing goes to a customer without this approval.

Week 2-4  SEND, TRACK, FORECAST
├── You send the approved reminders and log every reply and promise to pay
└── FP&A Analyst → cash forecast based on real promises, updated weekly
    ✋ CHECKPOINT 3 — Owner decides on escalation: formal demand, lawyer,
                     payment plan, or write-off. Check with your lawyer first.

End of cycle
└── Executive Summary Generator → one-page summary: collected, still open, next steps
```

## Copy-paste prompts

**Step 1 — Bookkeeper & Controller**
```
Here is our list of unpaid invoices [attach] and our payment terms [paste].
Build an aged-receivables report: customer | invoice | amount (QAR) | due date |
days overdue | bucket (0-30, 31-60, 61-90, 90+). Flag any invoice that looks wrong
(duplicate, already paid, wrong amount, missing PO). Separate invoices the customer
has disputed [paste notes]. Show totals per bucket and the top 10 by amount.
```

**Step 2 — Account Strategist**
```
For each customer on this overdue list [paste], tell me who we should contact
(accounts payable, the person who approved the purchase, a senior decision maker),
how important the relationship is to us (repeat business, size, strategic value),
and whether the owner should call personally instead of sending a reminder.
Our notes on each customer: [paste].
```

**Step 3 — Customer Success Manager**
```
Write a reminder sequence for each customer group [paste list with history]:
1) friendly nudge on the due date, 2) clear reminder at 15 days, 3) firm notice
at 30 days, 4) final notice at 45 days. Keep each message short, polite and
specific (invoice number, amount in QAR, due date, how to pay). Give English and
Arabic versions. For government clients, use formal wording and ask which
approval step the invoice is waiting on. Avoid sending during [Ramadan / Eid dates]
unless the amount is critical.
```

**Step 4 — Legal Document Review**
```
Review the contract or purchase order for these overdue accounts [attach].
List what it says about payment terms, late-payment charges, suspension of
service, dispute steps and governing law. Tell me what options the contract
gives us. This is a first review; we will confirm with our lawyer before
taking any formal action.
```

**Step 5 — FP&A Analyst**
```
Here is the aged list [paste], promises to pay [paste], and our cash position
and payments due in the next 90 days [paste]. Build a weekly cash forecast with
best / likely / worst cases for collections. Show the week where cash is
tightest and how much we must collect by then to stay safe.
```

**Step 6 — Executive Summary Generator**
```
Write a one-page collections summary for the owner [paste results]. Include:
total overdue at start and now, amount collected, top 5 open accounts, cash
outlook, and the 3 decisions the owner needs to make this week.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Owner / business lead | Which invoices to chase, hold, or call about personally |
| 2 | Owner or finance lead | Approves every reminder before it is sent to a customer |
| 3 | Owner + lawyer | Escalation, payment plan, or write-off |

## How you know it worked

- Average days to get paid goes down month by month
- The 90+ day bucket shrinks
- No good customer complains about the tone of a reminder
- You see cash shortfalls weeks ahead, not on payroll day

## Make it yours

- Replace the step prompts' [brackets] with your own details once, then save them.
- Few customers: skip step 2 and let the owner decide who to call.
- Recurring use: run steps 1 and 5 every month; save the approved reminders as templates.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent finance-bookkeeper-controller,sales-account-strategist,customer-success-manager,legal-document-review,finance-fpa-analyst,support-executive-summary-generator
```
