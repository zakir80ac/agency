# 🗓️ Workflow: Plan a Monthly Content Calendar

> **Business need**: Marketing & brand | **Time**: 3-5 working days each month | **Agents**: 7 | **Human checkpoints**: 3

---

## When to use it

You want to post regularly on social media and LinkedIn, in English and Arabic, without scrambling every day. You need one month of posts planned, written, designed and scheduled ahead of time. Everything must look and sound like your brand and respect local culture and the local calendar (for example Ramadan, Eid, National Day or school holidays).

**Trigger**: around the 20th of each month, to prepare the next month. Start earlier before Ramadan or a big national occasion.

## What you get at the end

- A one-page plan for the month: goals, content themes and key dates
- A posting calendar: date, platform, topic, format and language for every post
- Finished captions in English and Arabic, and LinkedIn posts ready to publish
- A design brief (or visuals) for every image, carousel or short video
- A brand and culture check on every post before it is scheduled

## What you need before you start

- Your brand guide (logo, colours, tone of voice), even if it is only one page
- Your business goals for next month (a launch, an offer, an event, more leads)
- Which platforms you use (for example Instagram, LinkedIn, X, TikTok) and how often you want to post
- Last month's results, if you have them (best and worst posts)
- Key dates for the month: religious and national occasions, your own events, industry days

> **Privacy**: plans for launches, offers and prices are confidential until they are public. Run this workflow through Agency Shield (or another private gateway) so unreleased plans, customer names and photos of people are masked before anything reaches an outside AI.

## The agents

| Step | Agent (slug) | Job in this workflow |
|------|--------------|----------------------|
| 1 | Social Media Strategist (`marketing-social-media-strategist`) | Sets the month's goals, themes, platform mix and key dates |
| 2 | Content Creator (`marketing-content-creator`) | Builds the editorial calendar and writes the core posts and captions |
| 3 | LinkedIn Content Creator (`marketing-linkedin-content-creator`) | Writes the LinkedIn posts for the owner and the company page |
| 4 | Instagram Curator (`marketing-instagram-curator`) | Plans the Instagram grid, Reels, Stories and carousels |
| 5 | Visual Storyteller (`design-visual-storyteller`) | Writes the design brief for each visual and short video |
| 6 | Language Translator (`language-translator`) | Adapts captions between English and Arabic; a native Arabic speaker checks the result |
| 7 | Brand Guardian (`design-brand-guardian`) | Checks every post for brand consistency, tone and cultural fit |

## Step by step

```
Day 1     PLAN
└── Social Media Strategist → monthly plan: goals, 3-4 themes, key dates, posting rhythm
    ✋ CHECKPOINT 1 — Owner approves the plan, the key dates and anything to avoid.

Day 2-3   CREATE (in parallel)
├── Content Creator → full calendar + captions for all platforms
├── LinkedIn Content Creator → LinkedIn posts (owner profile + company page)
├── Instagram Curator → grid plan, Reels and Stories ideas, carousel outlines
└── Visual Storyteller → design brief per post (image, layout, text on image)

Day 4     LOCALISE & CHECK
├── Language Translator → Arabic and English versions of every caption
└── Brand Guardian → brand, tone and culture check; list of fixes
    ✋ CHECKPOINT 2 — A native Arabic speaker reviews the Arabic captions.
    ✋ CHECKPOINT 3 — Owner gives final approval, then posts are scheduled.

During the month
└── Review weekly: pause or change posts if events change the mood.
```

## Copy-paste prompts

**Step 1 — Social Media Strategist**
```
Our business: [one paragraph]. Audience: [who, which country]. Platforms:
[list] and how often: [posts per week]. Next month's goals: [list]. Key dates
next month: [list, e.g. Ramadan, Eid, National Day, our events]. Build a monthly
plan: 3-4 content themes, the mix per platform, and a rhythm that fits the
calendar (for example quieter, respectful content in Ramadan, posting times that
fit changed daily routines). List any dates where we should not post promotions.
Do not invent dates: mark any date I must confirm.
```

**Step 2 — Content Creator**
```
Using this monthly plan [paste], build the posting calendar as a table: date |
platform | theme | topic | format | language | call to action. Then write each
caption in English. Keep captions short, useful and in this tone: [describe].
Avoid slang, jokes or images that could be disrespectful during religious or
national occasions.
```

**Step 3 — LinkedIn Content Creator**
```
Write [number] LinkedIn posts for next month: [number] for the owner's profile and
[number] for the company page. Topics from the plan: [paste]. The owner's voice:
[describe or paste 2 past posts]. Each post: a strong first line, one clear idea,
a real example from our business [add], and a simple question or call to action.
No hashtag spam: 3 hashtags maximum.
```

**Step 4 — Instagram Curator**
```
Plan next month's Instagram from this calendar [paste]. Give: the grid order
(so it looks good as a whole), [number] Reels ideas with a 3-line script each,
Stories ideas per week (polls, questions, behind the scenes), and carousel
outlines slide by slide. Keep it modest and suitable for a Gulf audience.
```

**Step 5 — Visual Storyteller**
```
For each post in this calendar [paste], write a short design brief: what the
image or video shows, layout, text on the image in English and Arabic (Arabic
reads right to left), colours from our brand [paste], and the size per platform.
Avoid imagery that could be culturally insensitive. Mark posts where we should
use our own photos instead of stock images.
```

**Step 6 — Language Translator**
```
Adapt these captions [paste] into [Arabic / English] for a Gulf audience.
Keep the meaning, warmth and call to action, not a word-for-word copy. Use Modern Standard Arabic unless I ask for
Gulf dialect. Use correct greetings for occasions (for example Ramadan and Eid)
and flag anything that may sound odd or offensive. A native speaker will check
before we publish.
```

**Step 7 — Brand Guardian**
```
Check this month's content [paste calendar, captions and design briefs] against
our brand guide [paste]. For each post: on brand yes/no, tone issues, visual
issues, and any cultural or religious sensitivity for an audience in [country].
Also check that nothing promotional clashes with sensitive dates. Give a short
list of fixes, most important first.
```

## Human checkpoints

| # | Who | Decides |
|---|-----|---------|
| 1 | Owner / marketing lead | Monthly plan, key dates and topics to avoid |
| 2 | Native Arabic speaker | Arabic captions are correct, natural and respectful |
| 3 | Owner | Final approval of every post before it is scheduled or published |

## How you know it worked

- The next month is fully scheduled before the month starts
- Posts go out on time, in both languages, with no last-minute rush
- No complaints or embarrassing mistakes about language or culture
- Engagement (comments, shares, enquiries) is tracked and improves month by month
- The best posts are reused as templates next month

## Make it yours

- Replace the [brackets] with your own details once, then save the prompts.
- Keep a yearly key-dates list and paste it into Step 1 each month (confirm dates every year, as some follow the moon).
- One platform only: skip the agents you do not need (for example Step 3 or Step 4).
- Small team: let the Content Creator write the brief in Step 5 and skip the Visual Storyteller.

**Install this team (Claude Code):**
```bash
./scripts/install.sh --tool claude-code --agent marketing-social-media-strategist,marketing-content-creator,marketing-linkedin-content-creator,marketing-instagram-curator,design-visual-storyteller,language-translator,design-brand-guardian
```
