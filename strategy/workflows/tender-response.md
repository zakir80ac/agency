# 📑 Workflow: Win a Tender or RFP

> **Business need**: Sales & bids | **Time**: 5-15 working days per tender | **Agents**: 7 | **Human checkpoints**: 3

---

## When to use it

A government entity, semi-government company or large client has published a tender (RFP / RFQ / EOI) and you must decide quickly whether to bid, then submit a complete, compliant and competitive response before the deadline.

**Trigger**: a new tender document arrives, or a client asks for a proposal with a formal scoring sheet.

## What you get at the end

- A go / no-go decision with reasons, made in the first 1-2 days
- A compliance matrix: every requirement in the tender mapped to where your response answers it
- A priced, proofread technical and commercial response, ready to submit
- A short lessons-learned note after the result is announced

## What you need before you start

- The full tender pack (main document, appendices, clarification notes, scoring criteria)
- Your company profile, past project references, CVs of key staff, certificates and licences
- Your cost data or rate card, and your target margin
- The submission deadline and the portal or delivery method

> **Privacy**: tender documents, prices and CVs are confidential. Run this workflow through Agency Shield (or another private gateway) so pricing, client names and personal data stay on your own systems and are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Proposal Strategist (`sales-proposal-strategist`) | Reads the tender, builds the compliance matrix, recommends go / no-go |
| 2 | Legal Document Review (`legal-document-review`) | Flags risky terms: penalties, liability, payment terms, IP, termination |
| 3 | Sales Engineer (`sales-engineer`) | Writes the technical solution and method statement |
| 4 | Pricing Analyst (`specialized-pricing-analyst`) | Builds the price, checks margin and the price-to-win range |
| 5 | Document Generator (`specialized-document-generator`) | Assembles one consistent, branded submission |
| 6 | Reality Checker (`testing-reality-checker`) | Scores the draft against the tender's own criteria before you submit |
| 7 | Executive Summary Generator (`support-executive-summary-generator`) | Writes the one-page summary for decision makers and the lessons note |

## Step by step

```
Day 1-2  QUALIFY
├── Proposal Strategist → compliance matrix + go / no-go recommendation
└── Legal Document Review → risk list (red / amber / green) on the contract terms
    ✋ CHECKPOINT 1 — Owner decides: bid or not bid. Stop here if no.

Day 3-8  WRITE & PRICE (in parallel)
├── Sales Engineer → technical response, method statement, project plan, team
└── Pricing Analyst → cost build-up, margin, payment schedule, assumptions
    ✋ CHECKPOINT 2 — Owner approves the price and any risky terms you accept.

Day 9-12 ASSEMBLE & CHECK
├── Document Generator → one submission in the required format and order
└── Reality Checker → scores it like an evaluator would; lists gaps to fix
    ✋ CHECKPOINT 3 — Final sign-off by an authorised signatory, then submit.

After the result
└── Executive Summary Generator → win / loss note: what scored well, what to reuse
```

## Copy-paste prompts

**Step 1 — Proposal Strategist**
```
Here is a tender pack [attach]. Our company: [one paragraph]. Build a compliance
matrix (requirement | mandatory? | where we answer it | owner | status). Then give
a go / no-go recommendation using: fit with our experience, chance of winning,
margin potential, risk, and effort. End with the 5 questions we should send as
clarifications before the clarification deadline [date].
```

**Step 2 — Legal Document Review**
```
Review the contract terms in this tender [attach]. List every clause about
penalties, liquidated damages, liability caps, payment terms, guarantees/bonds,
IP ownership, termination and governing law. Rate each red / amber / green for a
company of our size and say what we could propose instead. This is a first
review; we will confirm with our lawyer.
```

**Step 3 — Sales Engineer**
```
Using the compliance matrix [paste] and our references [paste], write the
technical response section by section in the order the tender asks for. For each
scored criterion, answer it directly in the first sentence, then give evidence.
Mark any requirement we cannot fully meet.
```

**Step 4 — Pricing Analyst**
```
Here is our cost data [paste] and the scope [paste]. Build the price in the
tender's price schedule format. Show cost, margin, contingency and assumptions.
Give a low / target / high price and what each means for our chance of winning
and our margin.
```

**Step 5 — Document Generator**
```
Assemble the final submission from these parts [paste]. Follow the tender's
required structure and file naming exactly. Make terms, names, numbers and dates
consistent across all sections. Produce a checklist of every document and
signature the tender asks for.
```

**Step 6 — Reality Checker**
```
Act as the evaluation committee. Score this draft [paste] against the tender's
scoring criteria [paste]. For each criterion give a score, the evidence you
found, and the single change that would raise the score most. List anything
mandatory that is missing — missing items usually mean disqualification.
```

**Step 7 — Executive Summary Generator**
```
Write a one-page summary of our bid for the decision makers [paste key facts].
After the result: write a short lessons-learned note — what scored well, what
lost points, and what we should reuse or change next time.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Owner / business lead | Bid or no-bid |
| 2 | Owner + finance | Final price and accepted risks |
| 3 | Authorised signatory | Submission is complete and correct |

## How you know it worked

- Go / no-go decided within 2 days of receiving the tender
- Zero disqualifications for missing documents
- Win rate and average technical score tracked per tender
- Reusable library of answers grows after every bid

## Make it yours

- Replace the step prompts' [brackets] with your own details once, then save them.
- Small bids: skip steps 2 and 6 and let one person check the draft.
- Recurring framework tenders: keep the last submission as the starting draft.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent sales-proposal-strategist,legal-document-review,sales-engineer,specialized-pricing-analyst,specialized-document-generator,testing-reality-checker,support-executive-summary-generator
```
