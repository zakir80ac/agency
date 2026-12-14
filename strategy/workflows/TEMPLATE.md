# [emoji] Workflow: [Name of the business job]

> **Business need**: [Sales / Money / People / ...] | **Time**: [how long] | **Agents**: [number] | **Human checkpoints**: [number]

---

## When to use it

[Two or three sentences: the situation and the problem this workflow solves.]

**Trigger**: [the event that starts it, e.g. "a new tender arrives", "the 1st working day of the month"]

## What you get at the end

- [Deliverable 1]
- [Deliverable 2]
- [Decision or result]

## What you need before you start

- [Documents, data exports, access]
- [Last period's figures or examples to compare with]

> **Privacy**: [What is confidential here.] Run this workflow through Agency Shield (or another private gateway) so confidential details stay on your own systems and are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | [Agent name] (`[slug]`) | [What it produces] |
| 2 | [Agent name] (`[slug]`) | [What it produces] |
| 3 | [Agent name] (`[slug]`) | [What it checks or delivers] |

Find agents in [START-HERE.md](../../START-HERE.md) or the catalogue (`docs/catalog.html`). The slug is the agent's file name without `.md`.

## Step by step

```
[Stage 1 name]
├── [Agent] → [output]
└── [Agent] → [output]
    ✋ CHECKPOINT 1 — [Who] decides [what].

[Stage 2 name]
└── [Agent] → [output]
    ✋ CHECKPOINT 2 — [Who] approves before anything is sent, signed or paid.
```

## Copy-paste prompts

**Step 1 — [Agent]**
```
[Context about your business] [attach or paste inputs]
Produce [exact deliverable] in [format]. End with [questions / risks / next steps].
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | [Role] | [Decision] |

## How you know it worked

- [Measurable result, e.g. "invoices paid within 45 days"]

## Make it yours

- [How to shorten it for small jobs, or extend it for big ones]

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent [slug1],[slug2],[slug3]
```
