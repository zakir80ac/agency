# ✍️ Workflow: Review a Contract Before Signing

> **Business need**: Legal & contracts | **Time**: 2-7 working days per contract | **Agents**: 5 | **Human checkpoints**: 3

---

## When to use it

Someone has sent you a contract to sign: a client agreement, a supplier contract, an office lease, a partnership agreement or an NDA (non-disclosure agreement). You want to understand what you are agreeing to, spot the risks, and ask for better terms before you sign, then hand a clean, focused file to your lawyer.

**Trigger**: any contract arrives for signature, or an existing contract is about to renew.

## What you get at the end

- A plain-English summary: who does what, for how much, for how long, and how it ends
- A risk list, red / amber / green, with the clauses that need attention
- A compliance and data check: licences, approvals and personal-data terms to confirm
- A money check: total value, payment timing, penalties and cash impact
- A marked-up version (redline: the contract with your suggested changes shown) and a cover note to the other side

## What you need before you start

- The full contract, including all schedules and attachments, in an editable copy if possible
- Who the other party is, and your role (client, supplier, tenant, partner)
- What was agreed verbally or by email that should be in the contract
- Your limits: the maximum risk, price and length of commitment you can accept

> **Privacy**: contracts contain names, prices and confidential terms. Run this workflow through Agency Shield (or another private gateway) so contract text and party details stay on your own systems and are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Legal Document Review (`legal-document-review`) | Summarises the contract and flags risky clauses: liability, termination, penalties, renewal, disputes |
| 2 | Legal Compliance Checker (`support-legal-compliance-checker`) | Checks for licences, approvals and regulatory points to confirm with your lawyer |
| 3 | Data Privacy Officer (`data-privacy-officer`) | Checks clauses about personal data: who holds it, where, for how long, breach duties |
| 4 | Chief Financial Officer (`chief-financial-officer`) | Checks the money terms: value, payment timing, guarantees, penalties, cash impact |
| 5 | Document Generator (`specialized-document-generator`) | Produces the redlined contract and a cover note to the other side |

## Step by step

```
Day 1     UNDERSTAND
└── Legal Document Review → plain-English summary + risk list (red / amber / green)
    ✋ CHECKPOINT 1 — Owner decides: go ahead and negotiate, sign as is
                     (low-risk only), or walk away.

Day 2-3   CHECK (in parallel)
├── Legal Compliance Checker → licences, approvals, regulatory points
├── Data Privacy Officer → personal-data terms (skip if no personal data)
└── Chief Financial Officer → money terms and cash impact
    ✋ CHECKPOINT 2 — Owner chooses which changes to ask for and which
                     risks to accept.

Day 3-5   REDLINE & SEND
└── Document Generator → redlined contract + cover note (English / Arabic)
    You send it to your lawyer, then to the other side

After negotiation
    ✋ CHECKPOINT 3 — Lawyer confirms the final version, then the authorised
                     signatory signs. Nothing is signed or paid before this.
```

## Copy-paste prompts

**Step 1 — Legal Document Review**
```
Review this contract [attach]. We are the [client / supplier / tenant / partner].
First, summarise it in plain English: parties, what each must do, price, length,
renewal, how either side can end it. Then list every clause about liability,
indemnities (promises to cover the other side's losses), penalties, termination,
exclusivity, IP, confidentiality, disputes and governing law. Rate each red /
amber / green for a business of our size and say why. Also compare with what we
agreed by email [paste]. This is a first review; our lawyer will confirm.
```

**Step 2 — Legal Compliance Checker**
```
This contract [attach] is for [type of deal] in [Qatar / other country].
List the licences, registrations or approvals either side may need, any
government-entity requirements if the client is a ministry or semi-government
company, and any language requirements (for example an Arabic version). Do not
quote specific laws or articles; list the questions we must confirm with our
lawyer.
```

**Step 3 — Data Privacy Officer**
```
Review the data clauses in this contract [attach]. We will share or receive
[type of personal data]. Tell me: who controls the data, where it is stored,
who can access it, sub-contractors, security duties, breach notice, and return
or deletion at the end. Suggest the missing clauses we should ask for. We will
confirm local requirements with our lawyer.
```

**Step 4 — Chief Financial Officer**
```
Here are the money terms in this contract [paste]. Calculate the total value in
QAR over the full term including renewals. Check payment timing against our
cash position [paste], any guarantees or bonds we must provide, penalty
exposure in the worst case, and currency risk. Say which terms we should
negotiate and what is acceptable.
```

**Step 5 — Document Generator**
```
Using the original contract [attach] and our agreed changes [paste list],
produce a DOCX with tracked changes and a short comment explaining each change.
Then write a polite cover note in English and Arabic to [other party] listing
our requested changes in order of importance.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Owner / business lead | Negotiate, sign as is, or walk away |
| 2 | Owner + finance | Which changes to ask for and which risks to accept |
| 3 | Lawyer, then authorised signatory | Final version is right; sign |

## How you know it worked

- You understand every contract you sign before you sign it
- Lawyer time is shorter because they get a focused risk list, not a raw document
- No surprise renewals, penalties or payment terms in the first year
- A growing library of approved clauses you reuse in the next negotiation

## Make it yours

- Replace the step prompts' [brackets] with your own details once, then save them.
- Simple NDA: run step 1 only and let one person check it.
- Office lease: give step 4 the rent, service charges and deposit, and ask about the cost of ending early.
- Keep a list of terms you never accept, and paste it into step 1 every time.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent legal-document-review,support-legal-compliance-checker,data-privacy-officer,chief-financial-officer,specialized-document-generator
```
