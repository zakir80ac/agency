# 🤝 Workflow: Choose a Supplier

> **Business need**: Procurement & suppliers | **Time**: 2-6 weeks per purchase | **Agents**: 6 | **Human checkpoints**: 3

---

## When to use it

You need to buy something important: goods, a service, or a software system. You want to compare suppliers fairly, avoid surprises after you sign, and make sure the supplier can be trusted with your data and your money.

**Trigger**: a new purchase above [QAR amount], a current supplier contract coming up for renewal, or a supplier who keeps letting you down.

## What you get at the end

- A clear list of requirements: what you need, by when, and what "good" looks like
- A shortlist of 3-5 suppliers and a request for quotation (RFQ: a standard request so every supplier prices the same thing)
- A scoring sheet that compares quotes on total cost, quality, delivery and risk
- Due-diligence findings, including data-security checks for any software or IT supplier
- A negotiation plan, a reviewed contract, and a recommendation ready for approval

## What you need before you start

- A short description of what you need and why
- Your budget range in QAR and the date you need it by
- Names of suppliers you already know, and any past quotes
- For software: what data the system will hold (customer, staff, financial) and who will use it
- Your standard purchase terms, if you have them

> **Privacy**: budgets, quotes and supplier terms are commercially sensitive. Run this workflow through Agency Shield (or another private gateway) so prices and supplier names stay on your own systems and are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Supply Chain Strategist (`supply-chain-strategist`) | Writes requirements, finds and qualifies suppliers, drafts the RFQ, plans the negotiation |
| 2 | Pricing Analyst (`specialized-pricing-analyst`) | Compares quotes on total cost, not just headline price; sets the target price for negotiation |
| 3 | Data Privacy Officer (`data-privacy-officer`) | For suppliers who handle personal data: checks where data is stored, who can see it, and the data terms in the contract |
| 4 | Compliance Auditor (`security-compliance-auditor`) | For software and IT suppliers: checks security certificates and controls, lists gaps |
| 5 | Legal Document Review (`legal-document-review`) | Reviews the supplier's contract: liability, payment, termination, penalties, renewal |
| 6 | Chief Financial Officer (`chief-financial-officer`) | Checks the deal against cash and budget; gives a final buy / don't-buy recommendation |

## Step by step

```
Week 1    DEFINE & SHORTLIST
└── Supply Chain Strategist → requirements, long list, shortlist of 3-5, RFQ
    ✋ CHECKPOINT 1 — Owner approves the requirements, shortlist and RFQ
                     before anything is sent to suppliers.

Week 2-3  COMPARE & CHECK (in parallel)
├── Pricing Analyst → total-cost comparison and scoring sheet
├── Data Privacy Officer → data-handling check (if personal data is involved)
└── Compliance Auditor → security check (software and IT suppliers only)

Week 3-5  NEGOTIATE & CONTRACT
├── Supply Chain Strategist → negotiation plan for the top 1-2 suppliers
└── Legal Document Review → contract risks, red / amber / green
    ✋ CHECKPOINT 2 — Owner picks the preferred supplier and the terms to accept.

Week 5-6  APPROVE
└── Chief Financial Officer → cash and budget check, final recommendation
    ✋ CHECKPOINT 3 — Authorised signatory approves, after your lawyer has
                     checked the contract. Only then sign and pay any deposit.
```

## Copy-paste prompts

**Step 1 — Supply Chain Strategist**
```
We need to buy [what] for [purpose], budget around [QAR range], needed by
[date]. Write a one-page requirements list (must-have / nice-to-have). Suggest
how to find suppliers in Qatar and abroad, and how to check them (licences,
references, financial strength, local presence). Draft an RFQ in English and
Arabic that asks every supplier to price the same scope, delivery, warranty and
payment terms. Known suppliers: [list].
```

**Step 2 — Pricing Analyst**
```
Here are the quotes we received [attach]. Put them in one table on the same
basis: price, delivery and installation, training, support, renewals, currency,
and any hidden or extra costs. Calculate total cost over [3] years. Score each
supplier on cost [40%], quality [25%], delivery [20%], risk [15%]. Suggest a
fair target price for negotiation.
```

**Step 3 — Data Privacy Officer**
```
This supplier will handle [type of personal data: customer / staff / patient]
for us. Review their answers and documents [attach]. Tell me: where the data
will be stored (country), who at the supplier can access it, whether they use
sub-contractors, how they report a data breach, and how we get our data back
or deleted at the end. List what the contract must say. We will confirm local
legal requirements with our lawyer.
```

**Step 4 — Compliance Auditor**
```
This software supplier [name] will hold [data] and be used by [number] staff.
Review their security documents [attach: certificates, questionnaire answers].
Check: certificates and whether they are current, login security, backups,
encryption, access control, and incident response. List gaps as high / medium /
low and the questions we should send back.
```

**Step 5 — Legal Document Review**
```
Review this supplier contract [attach]. We are the buyer. List every clause
about price changes, payment, delivery and penalties, warranties, liability
limits, auto-renewal, termination, data, and governing law. Rate each red /
amber / green for a business of our size and suggest wording we could ask for.
This is a first review; we will confirm with our lawyer.
```

**Step 6 — Chief Financial Officer**
```
Here is the recommended supplier, the scoring sheet, the risk findings and the
negotiated terms [paste]. Check the deal against our budget [paste] and cash
position [paste]. Is the payment schedule affordable? What is the cost of
switching later? Give a clear buy / don't-buy recommendation with the main
trade-off.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Owner / business lead | Requirements, shortlist and RFQ before suppliers are contacted |
| 2 | Owner | Preferred supplier and the terms you accept |
| 3 | Authorised signatory (after lawyer review) | Sign the contract and release any payment |

## How you know it worked

- Every supplier quoted the same scope, so the comparison was fair
- The chosen supplier delivers on time and on budget in the first 6 months
- No surprise costs, renewals or data issues after signing
- You have a supplier file you can reuse at renewal time

## Make it yours

- Replace the step prompts' [brackets] with your own details once, then save them.
- Small, low-risk purchases: skip steps 3, 4 and 6 and get three quotes.
- Physical goods only: skip step 4; keep step 3 only if the supplier sees personal data.
- Government clients may require approved suppliers: check their list first.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent supply-chain-strategist,specialized-pricing-analyst,data-privacy-officer,security-compliance-auditor,legal-document-review,chief-financial-officer
```
