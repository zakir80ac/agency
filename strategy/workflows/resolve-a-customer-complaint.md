# 🎧 Workflow: Resolve a Customer Complaint

> **Business need**: Customer service | **Time**: 1-5 working days per complaint, plus a monthly review | **Agents**: 6 | **Human checkpoints**: 3

---

## When to use it

A customer is unhappy and has told you so: by phone, WhatsApp, email, a review or in person. You want to reply quickly and politely in their language (Arabic or English), fix the problem, decide fairly on any compensation, and make sure the same problem does not happen again.

**Trigger**: a complaint arrives, a bad review is posted, or the same problem is reported by more than one customer.

## What you get at the end

- A calm first reply sent within hours, in the customer's language and the right tone
- A clear fix plan: what went wrong, who fixes it, and by when
- A compensation decision (or a reasoned "no") that is fair and consistent with past cases
- A root-cause note: why it happened and what you changed so it stops
- A monthly view of complaints: how many, what type, how fast you solved them, and what keeps repeating

## What you need before you start

- The complaint itself (message, screenshot, call notes) and the customer's history with you
- The order, invoice, booking or contract it relates to
- Your current policy on refunds, replacements, discounts or goodwill gestures (even if it is informal)
- Your past complaints list, if you keep one (a simple spreadsheet is enough)

> **Privacy**: complaints contain names, phone numbers, order details and sometimes personal stories. Run this workflow through Agency Shield (or another private gateway) so customer details are masked before anything reaches an outside AI, and keep the original records on your own systems.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Customer Service (`customer-service`) | Reads the complaint, calms the situation, drafts the first reply and gathers the facts |
| 2 | Language Translator (`language-translator`) | Turns the reply into natural Arabic or English in the right tone; a native speaker checks the result |
| 3 | Support Responder (`support-support-responder`) | Builds the fix plan and the follow-up messages until the case is closed |
| 4 | Customer Success Manager (`customer-success-manager`) | Weighs the customer's value and risk of leaving, and proposes compensation options |
| 5 | Feedback Synthesizer (`product-feedback-synthesizer`) | Groups this complaint with similar ones and finds the root cause |
| 6 | Analytics Reporter (`support-analytics-reporter`) | Tracks complaint numbers, response times and repeats every month |

## Step by step

```
Hour 0-4  RESPOND
├── Customer Service → first reply draft + list of facts still needed
└── Language Translator → reply in Arabic and/or English, matched to the customer's tone
    ✋ CHECKPOINT 1 — Owner or team lead reads and approves the reply before it is sent.

Day 1-3   FIX & DECIDE
├── Support Responder → fix plan, owner, deadline, follow-up messages
└── Customer Success Manager → compensation options with cost and reasoning
    ✋ CHECKPOINT 2 — Owner decides the compensation (or none) and approves the
                      closing message to the customer.

Day 3-5   STOP THE REPEAT
└── Feedback Synthesizer → root cause + the one change that prevents it
    ✋ CHECKPOINT 3 — Owner agrees the process change and who makes it.

Every month
└── Analytics Reporter → complaint report: volume, type, speed, repeats, trend
```

## Copy-paste prompts

**Step 1 — Customer Service**
```
A customer has complained. Here is the message [paste] and their history with us
[paste: how long a customer, past orders, past issues]. Our business: [one line].
Write a short, warm first reply that: thanks them, says sorry for the experience
without admitting fault we have not checked, says what we will do next, and gives
a time when we will update them. Then list the facts we still need to check
before we can decide anything.
```

**Step 2 — Language Translator**
```
Translate this reply [paste] into [Arabic / English]. Keep it polite and
respectful, suitable for a [formal / friendly] customer in [Qatar / country].
Use Modern Standard Arabic unless I ask for Gulf dialect. Do not translate word
for word: keep the meaning and warmth. Flag any phrase that could sound cold or rude in the other language.
A native speaker will check it before we send.
```

**Step 3 — Support Responder**
```
Here is the complaint [paste] and the facts we checked [paste]. Write a fix plan:
what went wrong, what we will do, who does it, and by when. Then draft the
follow-up messages: one progress update and one closing message confirming it is
solved and asking if they are satisfied. Keep each message under 80 words.
```

**Step 4 — Customer Success Manager**
```
Customer: [type, how long with us, yearly spend, chance they leave]. Problem:
[summary]. Our usual policy: [paste or describe]. Past similar cases and what we
gave: [paste]. Propose 2-3 compensation options (for example: refund, replacement,
discount on next order, free service, a sincere apology only). For each give the
cost, how fair it looks to the customer, and whether it sets a precedent we can
afford. Recommend one. The owner will decide.
```

**Step 5 — Feedback Synthesizer**
```
Here is this complaint [paste] and our complaints from the last [3] months
[paste list]. Group similar complaints. For this one, find the most likely root
cause (people, process, product, supplier or communication). Ask "why" until you
reach something we can change. Suggest the one smallest change that would stop it
happening again, and how we would check it worked.
```

**Step 6 — Analytics Reporter**
```
Here is our complaints log for [month] [paste: date, channel, type, time to first
reply, time to solve, compensation given, repeat yes/no]. Produce a one-page
report: total complaints, top 3 types, average reply and solve times,
compensation cost, repeats, and the trend versus last month. End with the 3 things
to fix first.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Owner / team lead (native speaker checks language) | First reply is accurate, polite and safe to send |
| 2 | Owner | Compensation amount (or none) and the closing message |
| 3 | Owner + the person who runs that process | The process change that stops repeats |

## How you know it worked

- Every complaint gets a first reply the same working day
- Most complaints are closed within 5 working days
- Compensation is consistent: similar problems get similar answers
- The same complaint type falls month after month
- Fewer bad reviews, and more customers who stay after a complaint

## Make it yours

- Replace the [brackets] with your own details once, then save the prompts.
- Write your compensation policy in a few lines and paste it into Step 4 every time.
- Small, simple complaints: do Steps 1-3 only and log the case for the monthly report.
- Public complaints (social media, reviews): reply briefly in public and move the details to a private message.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent customer-service,language-translator,support-support-responder,customer-success-manager,product-feedback-synthesizer,support-analytics-reporter
```
