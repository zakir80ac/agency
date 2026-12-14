# 📘 Workflow: Write a Policy or SOP

> **Business need**: Operations & process | **Time**: 1-3 weeks per policy or SOP | **Agents**: 7 | **Human checkpoints**: 3

---

## When to use it

Something important in your business is done "the way Ahmed does it", and only Ahmed knows. Or a client, auditor or new manager asks for a written procedure. You want to turn how you really work into a clear standard operating procedure (SOP) or policy, in English and Arabic, and make sure people actually follow it.

**Trigger**: a mistake that happened because steps were not written down, a key person going on leave, a tender or audit asking for procedures, or a new law or rule you must follow.

## What you get at the end

- A map of how the process works today, including the exceptions and problem points
- A clear SOP or policy: purpose, scope, roles, step-by-step instructions, records to keep
- A legal and compliance check of the draft
- A bilingual English / Arabic version, laid out for print and screen
- A short training session and a quick quiz or practical check
- A named owner and a review date

## What you need before you start

- The process or topic, and why you need it written now
- 1-3 people who do the work today and can describe it (a short interview is enough)
- Any existing notes, forms, templates, emails or checklists used for this work
- Any rules you must follow (from a client contract, a regulator, your licence, insurance)
- Your company letterhead or document template

> **Privacy**: real examples often contain customer names, prices or staff details. Replace them with made-up examples, or run this workflow through Agency Shield (or another private gateway) so names and numbers are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Operations Manager (`operations-manager`) | Maps the current process, finds waste and single points of failure, agrees the owner |
| 2 | Workflow Architect (`specialized-workflow-architect`) | Writes every path: normal case, exceptions, what to do when something fails, hand-offs |
| 3 | Technical Writer (`engineering-technical-writer`) | Turns the map into a plain-language SOP or policy people can follow step by step |
| 4 | Legal Compliance Checker (`support-legal-compliance-checker`) | Checks the draft against the rules and contracts you listed; flags gaps |
| 5 | Language Translator (`language-translator`) | Translates the approved English into an Arabic draft, marked for review by a fluent Arabic reader (and a certified translator or lawyer for binding policies) |
| 6 | Document Generator (`specialized-document-generator`) | Assembles the final branded bilingual document from the approved English and the Arabic draft |
| 7 | Corporate Training Designer (`corporate-training-designer`) | Designs a short training session and a check that people can do it |

## Step by step

```
Week 1  CAPTURE HOW WE WORK
├── Operations Manager → current process map, problems, proposed owner
└── Workflow Architect → full step tree: normal path, exceptions, failures
    ✋ CHECKPOINT 1 — Process owner confirms: "Yes, this is how it should work."

Week 2  WRITE & CHECK
├── Technical Writer → SOP or policy draft in plain English
└── Legal Compliance Checker → gaps against the rules; red / amber / green
    ✋ CHECKPOINT 2 — Owner (and lawyer, for red items) approves the
       English text. Do not translate until the English is final.

Week 3  TRANSLATE, PUBLISH & TRAIN
├── Language Translator → Arabic translation draft + glossary of key terms
├── Document Generator → final English / Arabic document on your template
└── Corporate Training Designer → 20-40 minute session + quiz / practical check
    ✋ CHECKPOINT 3 — A fluent Arabic reader checks the Arabic; the owner
       signs and publishes it with a review date.
```

## Copy-paste prompts

**Step 1 — Operations Manager**
```
We want to write down how we do [process, e.g. "approving supplier payments"].
Here is how it works today, from the people who do it [paste notes or interview
answers]. Map the current steps, who does each, how long it takes, and where
work waits or gets redone. Flag anything only one person knows. Propose one
owner for this process and 2-3 simple measures to tell if it is working.
```

**Step 2 — Workflow Architect**
```
Using this process map [paste], write the full step tree. For each step: who
does it, what they need, what they produce, and what happens next. Add every
exception (missing information, amount over limit, person on leave, system down)
and what to do in each case. List the hand-offs between people or teams and what
must be passed on.
```

**Step 3 — Technical Writer**
```
Turn this step tree [paste] into a [SOP / policy] for staff who are busy and may
speak English as a second language. Use: purpose, scope, roles, numbered steps
starting with a verb, a "what if" section for exceptions, records to keep, and a
one-page quick-reference version. Short sentences. Explain any term the first
time it appears. Keep it easy to translate into Arabic.
```

**Step 4 — Legal Compliance Checker**
```
Review this draft [paste] against these rules and obligations [paste or list:
client contract clauses, licence conditions, insurance terms, regulator
guidance]. List any gap, conflict or missing record, rated red / amber / green,
with the change you suggest. Do not invent specific laws or article numbers;
mark anything we must confirm with our lawyer.
```

**Step 5 — Language Translator**
```
Translate this approved English [SOP / policy] [paste] into clear Modern
Standard Arabic. Keep numbers, amounts, names, roles and defined terms exact,
and use our glossary [paste, if any]. Flag anything ambiguous instead of
guessing. Mark the result "translation draft — for review" and list the key
terms you used so we can add them to our glossary. If this policy is legally
binding, add a review-needed note for a certified translator or lawyer.
```

**Step 6 — Document Generator**
```
Build the final document on our template [attach or describe] from this
approved English text [paste] and this Arabic translation draft [paste]. Do not
change the wording of either. Produce a DOCX for editing and a PDF for
publishing, with English and Arabic side by side (Arabic right-to-left). Keep
the "translation draft — for review" mark until the Arabic is approved. Add a
document number, version, owner, approval date and next review date.
```

**Step 7 — Corporate Training Designer**
```
Design a [20-40] minute training session on this SOP [paste] for [who: e.g.
finance team and branch managers]. Include: the 3 things people must remember,
a walkthrough of one real-style example, 5 quiz questions or one practical task,
and what a manager should check in the first month. Offer it in English and
Arabic.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Process owner | The mapped process is how it should work |
| 2 | Owner (+ lawyer for red items) | The English text is final and compliant |
| 3 | Fluent Arabic reviewer + owner | Arabic is accurate; the document is published with a review date |

## How you know it worked

- New staff can do the task from the SOP without asking the old expert
- Fewer repeat mistakes in this process (count them before and after)
- Everyone who must follow it has passed the quiz or practical check
- The document is reviewed on its review date, not only after something goes wrong

## Make it yours

- Replace the step prompts' [brackets] with your own details once, then save them.
- Simple, low-risk tasks: skip steps 2 and 4 and write a one-page checklist.
- Policies (rules people must follow) need more legal care than SOPs (how-to steps): always run step 4 for policies.
- Keep all SOPs in one shared folder with the same template and numbering.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent operations-manager,specialized-workflow-architect,engineering-technical-writer,support-legal-compliance-checker,language-translator,specialized-document-generator,corporate-training-designer
```
