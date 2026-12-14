# 🔗 Business Workflow Templates

A single agent answers a question. A **workflow** finishes a job. Each template here chains 5-7 agents into one complete business process, with the order of work, copy-paste prompts, and the points where **a person must approve** before anything is sent, signed, published or paid.

## Pick a workflow by business need

| Business need | Workflow | Time | Use it when |
|---|---|---|---|
| Sales & bids | [Win a tender or RFP](tender-response.md) | 5-15 working days per tender | A tender or formal request for proposal arrives |
| Customer retention & growth | [Key account review](key-account-review.md) | 5-10 working days per account, every quarter | You want to keep and grow your biggest customers |
| Growth & expansion | [Enter a new market](enter-a-new-market.md) | 4-8 weeks from first research to launch plan | Selling in another GCC country or to a new segment |
| Marketing & brand | [Monthly content calendar](monthly-content-calendar.md) | 3-5 working days each month | A month of on-brand posts in English and Arabic |
| Customer service | [Resolve a customer complaint](resolve-a-customer-complaint.md) | 1-5 working days per complaint, plus a monthly review | A complaint arrives and you want it fixed for good |
| Cash & collections | [Collect overdue invoices](collect-overdue-invoices.md) | 2-4 weeks per collection cycle | Customers pay late |
| Reporting & governance | [Monthly management report](monthly-management-report.md) | 3-5 working days each month | One clear pack for the owner or board |
| Procurement & suppliers | [Choose a supplier](choose-a-supplier.md) | 2-6 weeks per purchase | Buying something important or switching vendor |
| Legal & contracts | [Review a contract](review-a-contract.md) | 2-7 working days per contract | Before you sign any contract |
| People & HR | [Onboard a new employee](onboard-a-new-employee.md) | 90 days from signed offer | Someone accepted your offer |
| Risk & compliance | [Approve a new AI tool](approve-a-new-ai-tool.md) | 3-10 working days per tool | Staff want a new AI tool or automation |
| Operations & process | [Write a policy or SOP](write-a-policy-or-sop.md) | 1-3 weeks per policy or SOP | Know-how lives only in people's heads |
| Leadership & management | [Weekly management meeting](weekly-management-meeting.md) | 45-60 minutes per week | A short meeting that ends in decisions |

Bigger, multi-week programmes (MVP build, campaign launch, month-end close, hiring) are in [`../runbooks/`](../runbooks/).

## How every template is laid out

1. **When to use it** and the trigger that starts it
2. **What you get** at the end
3. **What you need** before you start
4. **The agents**: who does which step
5. **Step by step**: the order of work, with ✋ checkpoints
6. **Copy-paste prompts**: fill in the [brackets]
7. **How you know it worked**: the measures to track
8. **Install line** to load just that team into Claude Code

## Running a workflow

- **In Claude.ai**: open a Project per workflow, add the agents' instructions as project files, then run the prompts in order. Paste each step's output into the next step.
- **In Claude Code**: install the team with the line at the bottom of the template, then ask, for example: *"Run the collect-overdue-invoices workflow on this aged-receivables export."*
- **Automated**: [`workflows.json`](../workflows.json) lists every workflow's steps and agents in a machine-readable form for tools that deploy teams.

## Ground rules

- **Agents prepare; people decide.** Never skip a checkpoint.
- **Keep confidential data private.** Run workflows that touch prices, contracts, staff or customer data through Agency Shield or another private gateway.
- **Confirm legal, tax and regulatory points** with a qualified professional. The templates never replace your lawyer or accountant.

## Make your own

Copy [TEMPLATE.md](TEMPLATE.md), fill in the brackets, and keep it next to these. Good candidates are jobs you repeat every week or month.
