---
name: arrows-year-in-review
description: "Year in review from Sales Skills by Arrows, for sales leaders. Looks back at the team's year from the CRM, calls and email and gets it ready for next year's planning. Opens with the year in a few words, how it went and felt, and the biggest learnings, then the details: what the team closed against its goal, how each quarter went (and how Q4 really landed), what the biggest wins had in common, where deals died and why, each rep's year told through their deals (no scores or rankings), the pipeline carried into next year and how much of it is real, and the 3 changes to make for next year. A shareable visual report. Use whenever a sales leader says 'Run my Arrows year in review', 'how did our year go', 'year-end sales review', 'what should we change next year', 'help me plan next year from this year's deals', 'end of year recap for the team', or wants a look back at the year before annual planning or a sales kickoff. For why deals are won and lost in depth, use the win-loss analysis."
---

A look back at the team's year, built for the sales leader to bring into next year's planning. Every number comes from the team's own deals, calls and email.

The first thing they read should make them nod: "Yes, that was our year." So it opens with a short read, and the details sit underneath for anyone who wants to check it.

| Section | What it answers |
|---|---|
| The year in a few words | One to three words that sum up the team's year, in their own terms |
| How it went and how it felt | Two short sentences: where things stand, and what the year was like |
| Biggest learnings | The 3 things this year taught the team, each with the evidence |
| The year in numbers | What the team closed, against the goal, with the win rate and how long deals took |
| Quarter by quarter | How each quarter went, and how the last one really landed against what was expected |
| What worked | What the biggest wins had in common, counted against the losses |
| Where deals died | The stage and the real reasons deals were lost or stalled |
| Each rep's year | Each rep's wins, losses and open deals, and what stands out in them |
| Going into next year | The open pipeline carried over, and how much of it has real buyer activity |
| Three changes for next year | The changes most likely to matter, each with the evidence and the first steps |

It's for sales leaders looking at a team. A rep who runs it gets their own year with the same sections, minus the rep view. Expect 10–15 minutes, with progress shown as it goes.

**Before starting.** This is a deep read, and it's only as specific as what it can see. Check which tools are connected (CRM, call recorder, email, calendar, team chat). If any of these are missing, say in one line which ones and what they would add ("No call recorder connected, so how the year felt will come from email only"), then carry on with what's there. In Claude, the deepest read comes from choosing Fable 5.2 in the model menu if the team's usage limits allow it, and Opus 5.5 works fine otherwise; say so once, in one line, only at the start.

## Progress

Post a progress line at the start and after each step, with real numbers:

```
Sales Skills by Arrows · Year in review  ■■□□□  Reading the biggest deals

✓ The year: 212 deals closed (24% win rate), 58 open going into next year
```

Stages: `Counting the year` ■□□□□ · `Reading the biggest deals` ■■□□□ · `Checking the pipeline for next year` ■■■□□ · `Putting the year together` ■■■■□ · `Done` ■■■■■.

## Step 1: Scope

**Which year.** Use `year` if given; otherwise January 1 of this year to today. If the company runs a fiscal year (the profile, CRM settings or reports say so), use that and say so. Label the period with real dates.

**Whose deals.** The team's: every rep who owns new-business deals in the period, including the leader's own deals as one rep. Read `## About me` in `arrows-how-i-work.md` and `## Our team` in `arrows-how-we-work.md` if they exist. Skip onboarding, renewal and support pipelines unless asked. A rep who left keeps a row, marked as left.

**The goal.** Use `goal` if given. Otherwise look in `## Numbers` in `arrows-sales-process.md` and in `arrows-how-we-work.md`. If it isn't anywhere, ask once, offering what the data suggests: "What was the team's target this year? Last year the team closed [$X], so I'll compare with that unless you give me a number." Don't hold the report for an answer; compare with last year if there's no reply.

**What the profile already says.** Read `## Why we win and lose` and `## Pipeline stages` in `arrows-sales-process.md`, and `arrows-win-loss.md` or `arrows-forecast.md` if earlier runs saved them. Treat them as claims to check. Where the year disagrees, say so with counts.

## Step 2: Count the year

Use code for the numbers if you can run it; otherwise the CRM's own filtered queries and totals. Count every deal closed in the period (most recent 1,500 at most) and every open deal.

- **Clean the sample first.** Leave out deals that were never real opportunities and count them separately: test records, no-shows (lost because the first meeting never happened), stray bookings, and duplicates or add-ons to a deal already counted (an onboarding or expansion deal for the same customer). Keep "not a fit" losses after a real first call, but if they're more than a quarter of losses, give the win rate without them too, in `goalNote` or the open questions.
- **Totals:** deals won and lost, value won, win rate, median deal size and days to close (from the first meeting if the CRM has it; otherwise from deal creation, and say so).
- **A change mid-year.** If the product, pricing or sales motion changed during the year (a new pipeline, a clear jump in deal size), say so in the summary, give the totals before and after the change, and compare like with like. Last year's total is a fair comparison only for the same motion.
- **Against the goal:** value or deals won against the target, as a percentage, and what last year closed if there's data for it.
- **Quarter by quarter:** for each quarter, deals won, value won, win rate and new deals created. For the most recent quarter, also what was expected: the deals that had close dates in that quarter at its start (from close-date history if it exists, otherwise deals created before the quarter with a close date inside it), and how many of them actually closed, slipped or were lost. Without close-date history, deals pushed into next year can't be told apart from new ones, so say the slipped count is a floor. Say plainly how the quarter landed ("Q4: $410k won against $520k that was dated for the quarter; 9 deals slipped into next year").
- **Where losses happened:** the stage each lost deal was in. Many CRMs keep no stage history; then use the furthest step each deal reached from its activity (first call held, demo, pricing sent), or the loss reasons and loss notes, and say which.
- **By rep:** each rep's wins, losses, value won and open deals, for the rep view only.

If a number isn't possible with what's connected, say so in one line and move on. Don't estimate it.

## Step 3: Read the deals that defined the year

Pick **the 10 biggest wins, 10 losses that got furthest, and 5 deals that stalled** this year, spread across reps. For each, read the timeline (stage moves, meetings, emails both ways, call summaries) and write it down as about eight lines: dated steps, buyer people by role, what was sent, what mattered, and why it ended the way it did.

Then search calls (if the recorder supports search) for pricing and budget, "next year" and "budget freeze", competitors by name, and the top objections. Read 4–6 full transcripts: first calls on two big wins and two big losses, and one or two from the last quarter.

While reading, note **how the year felt**, with evidence for each note: what buyers kept saying (budget freezes, "next year", more people in the decision, a competitor that kept showing up), how that changed from the first half to the second, how the team's own volume and pace changed (meetings per month, deals created, days to close), and the moments that turned the year (a big win, a lost rep, a new product, a pricing change). Keep short buyer quotes for the report, never for anything saved.

Fill the same checklist for each deal you read, as far as the timeline shows it, so wins and losses can be counted the same way (mark what you can't tell as "unknown"): who from the buyer joined and when, whether the person who signs was on a call, how fast the follow-up went out, when price came up, whether the next meeting was booked on the call, and the real reason it closed the way it did. Some moves can be counted across every closed deal straight from the CRM (buyer contacts on the deal, meetings held, days to first follow-up); count those on all deals, not just the ones read. Keep 2–5 moves, and only ones that show up on clearly more wins than losses ("[N] of [N] wins, [N] of [N] losses"). With fewer than 5 deals on a side, call it "early signal".

## Step 4: Check the pipeline going into next year

For every open deal with a close date next year or none, check for real buyer activity in the last 30 days: a meeting held, an email or message from the buyer, or a booked next step. The CRM's "last contacted" or "last activity" date usually counts the team's own outreach too, so don't use it alone; check for buyer replies, or say the split may be generous. Split the open pipeline into **active** (buyer activity in 30 days), **quiet** (none in 30 days, but some this quarter) and **stale** (nothing since last quarter, or no next step at all), with counts and value. This is what the leader can plan on, and what to clean up before the new year starts.

## Step 5: Sum up the year

Write the top of the report last, from everything above.

- **The year in a few words** (`headline`): one to three words. It has to come from this team's year, in words they'd use: "Busy, not bigger", "Won the big ones", "Fewer, larger deals", "Stuck in procurement". Test it: if a sales leader at any other company could say it about their year ("A year of growth", "Challenging but rewarding"), it's too generic; rewrite it from the numbers and what buyers said.
- **How it went and how it felt** (`summary`): two short sentences, under 35 words in all, readable in five seconds. Where things stand against the goal, and the one thing that shaped the year or what it felt like to sell through. One or two numbers at most, and no names. Everything else (quarters, reps, reasons, counts) belongs in the learnings and sections below, not here. Plain and honest, the way a sales leader would say it to their own team. No pep talk and no doom.
- **The moments** (`moments`): the year told as a few moments the team will recognize, each with personality but every word true and traceable:
  - `bigWin`: the win of the year (usually the biggest, or the one that mattered most): `company`, `value`, `story` (under 15 words: what made it happen).
  - `busiest`: the busiest stretch: `when` ("March", "The week of Oct 6"), `stat` ("31 first meetings in one month"), `note` (optional, under 10 words).
  - `heard`: the line buyers said all year, in their words, short: `quote` (under 12 words), `count` ("Came up on 15 of 40 losses read"), `note` (optional).
  - `gotAway`: the one that got away: `company`, `story` (under 15 words: what happened, plainly, no blame).
  Leave a moment empty rather than stretch for it. A warm, plain voice, like a teammate summing up the year over drinks; no hype words, no puns that need explaining.
- **Biggest learnings** (`learnings`): the 3 things the year taught, each one specific to this team and backed by counts ("Deals with the signer on a call before pricing closed at 3x the rate: 9 of 10 wins, 2 of 10 losses"). Name the team's own segments, products, competitors and stages. A learning that would fit any team doesn't belong here.

## Step 6: Build the visual report

Build the report from the template under `## Report template` as an artifact (a page that opens beside the chat and can be shared), without asking first. One long page: the year in a few words, quick-hit facts the team will remember, then numbered sections with the detail. Copy the template exactly and replace only the `DATA` object. If a field has nothing in it, leave it empty and the page hides it.

Keep text short and put evidence in `detail`. Every count must match the numbers from steps 2–4. **Never write "you" or "your" in `DATA`**: the page will be shown to the team. Use first names or "the team".

| Field | What goes in it |
|---|---|
| `company`, `period`, `pipeline`, `updated` | Company name; "Jan 1 – Dec 16, 2026"; pipeline(s) covered; today's date |
| `headline` | The year in one to three words (Step 5) |
| `summary` | How it went and how it felt: two short sentences, under 35 words (Step 5) |
| `year` | "2026" (shown on every card) |
| `moments` | `bigWin`, `busiest`, `heard`, `gotAway` (Step 5). Leave any empty to skip its card |
| `learnings` | The 3 biggest learnings: `learning` (under 15 words), `evidence` (under 20 words, with counts), `detail` (2–4 lines naming the deals or quarters behind it) |
| `numbers` | `won`, `lost`, `closed`, `excluded`, `wonValue`, `goalValue` (0 if the goal is a deal count or unknown), `goalDeals` (0 if the goal is a value or unknown), `lastYearValue` (0 if unknown), `cycle` (median days to win). Plain numbers |
| `goalNote` | One sentence on the goal: where it came from, or "No goal given; compared with last year" |
| `quarters` | One per quarter, in order: `name` ("Q1"), `won`, `wonValue`, `winRate`, `created`, `note` (under 12 words) |
| `lastQuarter` | `expected` (deals dated for it at its start), `closedWon`, `lost`, `slipped`, `expectedValue`, `wonValue`, `note` (one sentence on how it really landed) |
| `worked` | 3–5 moves seen on wins: `move` (under 10 words), `wins`, `winsOf`, `losses`, `lossesOf`, `why` (under 12 words), `detail` (naming the deals) |
| `died` | Where and why deals died: `reason` (plain words), `count`, `of` (losses read), `stage`, `note` (under 15 words, what the CRM called it), `detail` |
| `reps` | Alphabetical: `name` (first name), `left` (true if they left), `won`, `lost`, `open`, `wonValue`, `title` (2–4 words for their year, from their deals, warm and never comparative: "Opened Europe", "Big-deal year", "Built the new pipeline"; never "top", "best", "most"), `line` (under 12 words for their card: the deal or moment that defined their year), `note` (under 15 words: what stands out in their deals), `detail`. Never a score, rank, quota percentage or "top rep" label |
| `nextYear` | `active`, `quiet`, `stale` (deal counts), `activeValue`, `quietValue`, `staleValue`, `note` (one sentence) |
| `changes` | Exactly 3 changes for next year: `change` (under 12 words, starts with a verb), `why` (under 20 words, with counts), `steps` (2–4 first steps, naming who and by when) |
| `profileCheck` | Where the sales profile and the year disagree, one line each with counts. Empty when there are no profile files |
| `openQuestions` | Things to settle in the planning meeting, with the evidence |
| `howBuilt` | Under 40 words: what was read, what was sampled, what couldn't be measured |

If you can't make an artifact here, save the filled template as an `.html` file. Only if you can't show or save HTML at all, give the same sections in the same order as short Markdown.

## Step 7: Reply in the chat

Keep it short and lead with the read on the year:

```
[Year in a few words]
[The summary, two short sentences]

Biggest learnings:
1. [Learning]: [evidence]
2. [Learning]: [evidence]
3. [Learning]: [evidence]

[Year]: [N] deals won, [$X] ([X]% of the [$goal] goal), [X]% win rate.
[Last quarter]: [$X] won against [$Y] that was dated for it; [N] deals slipped into next year.

What worked: [move], [N] of [N] wins, [N] of [N] losses.
Where deals died: [reason], [N] of [N] losses read.
Going into next year: [N] open deals ([$X]); [N] active, [N] stale.

Three changes for next year:
1. [Change]
2. [Change]
3. [Change]
```

Then one line on sharing, since the report is made to be passed around: "The report beside this chat is a page you can share with the team or bring to the planning meeting: use Share at the top right of it." (In a tool without shareable pages, point to the saved `.html` file instead.)

Be honest about the year without dressing it up or making it worse: if the team missed, say by how much and what it came from. If a source couldn't be read, say so in one line.

## Step 8: Save and close

End with these, in order, kept short:

1. **Save a summary**, as an offer they can accept with "yes": "Want me to save a short summary (`arrows-year-in-review.md`) so the other Sales Skills can use it next year?" On yes, write it with these `##` headings: `## The year` (starting with the few-word headline and the summary), `## Biggest learnings`, `## What worked`, `## Where deals died`, `## Changes for next year`, `## Open questions`. First line: `Year in review built with Sales Skills by Arrows (arrows.to) for [team], on [date].` Under 400 words. Scrub it: no buyer names, buyer companies, exact deal amounts or open-deal details; use ranges and describe examples by type. Give the file to download, and say how to add it to their Claude project (left sidebar, Projects, open the project, then + next to Files) or wherever their AI tool keeps files.
2. **One next step**: "Want me to run the process gaps report on the stale deals so the team starts next year with a clean pipeline?"

## Special cases

- **No CRM and no CSV.** Say it plainly: "The year in review needs the team's deals: connect your CRM (click your name at bottom left, then Settings, then Connectors; on a work plan your admin may need to add it first) or drop a CSV export of this year's deals here (owner, stage, amount, created and close dates, loss reason)." Any CRM works.
- **CSV instead of a CRM.** Use it for steps 2 and 4; step 3 then relies on calls and email. Say which sections the missing columns ruled out.
- **No call recorder or no email.** Use what's connected for the deal reads and say which sections are thinner.
- **Thin year** (fewer than 15 closed deals): skip win-vs-loss counts, describe what the wins have in common, and say so at the top.
- **Run early in the year** (before March, with `year` not set): offer to review last year instead, since that's almost always what's meant.
- **A rep runs it.** Their own deals only, no rep view, with the team's files as the standard to compare against.
- **A source fails partway.** Retry once, then use what you have and label totals as partial.

## Rules

- **Only what you can trace.** Every number and pattern comes from the team's deals, calls and email. A wrong lesson carried into next year's plan costs a whole year.
- **Both sides, always.** A move seen on wins means nothing until you know how often it happened on losses.
- **Each rep's year is told through their deals.** No scores, rankings, quota percentages or "top performer" labels: the page will be shown to the team, and the deals say more than a number.
- **Specific to this team.** The headline, summary and learnings use the team's own numbers, segments, competitors and buyer language. If a line could describe any sales team's year, rewrite it or drop it; the point is that the leader reads it and thinks "that's us."
- **Honest about the year.** A miss is stated plainly with what caused it; so is a strong year. No pep talk and no doom.
- **Read only.** Never change the CRM, send anything, or create anything in a connected tool. The only thing saved is the summary file, and only on yes.
- **No buyer details in anything saved.** Scrub the summary file as above.

## Report template

The report template for this skill is the file `report-template.md`, in the same folder as this SKILL.md. It holds the full HTML page in one code block. Before you build the report, read that whole file and use the HTML in it exactly as the steps above describe: copy it as it is and fill in only the data. Don't restyle it, add or drop sections, or write your own HTML. If you can't open the file, say so in one line and use the Markdown version described above.

---

# Shared context for every Sales Skill (read before starting)

## The person's sales profile

(If the skill you're running is Arrows setup, skip this section: setup builds these files.)

Before you start, look for their sales profile files in this project and use them:

- `arrows-voice.md`: how they write and talk. Use it for anything you draft as them.
- `arrows-sales-process.md`: stages, what moves a deal, methodology, why they win and lose.
- `arrows-buyers-and-competitors.md`: what they sell, who buys, pricing, competitors.
- `arrows-how-i-work.md`: what they do on their best deals, where their time goes, what slips, their rules.
- `arrows-how-we-work.md` (if present): their team's non-negotiables and what their leader wants to see.
- `arrows-crm-guide.md` (if present): how their CRM and pipeline work, which fields to update after each call or milestone, and what each stage needs. Use it whenever you suggest CRM updates.
- `arrows-sales-playbook.md` (if present): the team's playbook: what they sell and to whom, and the plays they run at each moment and in each situation (steps, owners, timing, what to say, when it's done). Follow its plays and check deals against them.
- `arrows-methodology.md` (if present): the team's sales methodology (MEDDPICC, BANT, SPICED, their own): each element, what counts as proof, the CRM field that holds it, what has to be known by each stage, and the questions to ask. When it's there, it replaces the methodology in `## Discovery and qualification`: check deals against its `## By stage` and `## How to check a deal`, and suggest questions from `## Questions to ask`.
- `arrows-win-loss.md` (if present): why the team wins and loses, from its closed deals: who wins, the moves that win, why deals are lost, and what to change this quarter. Use it when judging whether a deal looks like the wins or the losses.

Look sections up by their `##` heading. When team files and personal files disagree, the team files set the process and rules; the personal files set voice and preferences. Older setups saved the profile in the project's instructions instead; use that if there are no files.

If there's no profile at all, do the task anyway with what you can find, then mention once at the end: "Want me to learn how you sell first? Say 'Build my sales profile'. It takes about 5 minutes and makes every skill sound like you."

---

## Before you start

Check what other tools and data sources you have access to. Pull in real context wherever you can — the more real data, the better the output. Don't ask the rep to go find information you can look up yourself.

**Core sources:**
- **CRM (HubSpot, Salesforce, etc.):** If connected, pull deal data, contact info, activity history, and notes directly. Cross-reference what the rep says with what's actually in the CRM.
- **Call recordings (Gong, Fathom, Fireflies, etc.):** If connected, search for and pull relevant call transcripts or summaries. Look for recent calls with the companies mentioned.
- **Email:** If connected, check for recent email threads with the contacts involved and any sent messages that show how the rep writes.
- **Calendar:** If connected, check for upcoming meetings with these contacts.

**Extra sources (often overlooked but high value):**
- **Chat (Slack, Teams, etc.):** If connected, search for both internal deal conversations (sales channels, deal-specific channels, mentions of the buyer's company name) AND direct messages between the rep and buyer contacts. Chat activity counts as real deal activity — treat it the same as CRM touchpoints when calculating "days since last contact."
- **Contracts and signing (DocuSign, PandaDoc, etc.):** If connected, check for pending signatures, contract status, and any recent signature activity. Contracts sitting unsigned are often where deals quietly die.
- **Documents and knowledge (Notion, Google Drive, Confluence, etc.):** If connected, check for recently updated docs related to the buyer or deal. Also useful for finding case studies, collateral, or internal notes to reference.
- **Quoting and proposals (CPQ tools, Proposify, etc.):** If connected, check what quotes or proposals have been sent and what's been accepted or rejected.

Use everything you find. The rep's time is valuable — do the legwork so they don't have to.

---

## The Arrows skills available to suggest

Below are the Sales Skills by Arrows the rep has installed (either via the MCP at skills.arrows.to or as standalone skill files). When you finish the tool you're running, look at what came up and offer ONE relevant next Arrows skill if it would genuinely help. Concrete suggestion, not a pile. Don't suggest a skill that's already been run earlier in this conversation.

**Arrows setup** — builds the person's sales profile (voice, sales process, buyers and competitors, how they work) from their CRM, calls and email, with two quick replies. Saves it as arrows-*.md files in their My Deals project; leaders also get team files for their reps. Run first, or to refresh. Trigger: "Build my sales profile."

**Arrows daily brief** — a short read for the start of the day, built for a phone: what to do first, what changed since yesterday, today's calls with deal context, replies waiting, deals at risk and open time. Leaders also get a line per rep. Trigger: "Run my Arrows daily brief."

**Arrows pre-call prep** — a 60-second brief for one upcoming call: who you're meeting, what they want to solve, what's owed on both sides, what you still don't know for your qualification method, what to push for and what could go sideways. Finds the call by itself. Trigger: "Run the Arrows meeting prep for [company]."

**Arrows post-call** — right after a call: finds the most recent call, drafts the follow-up in the person's voice, and prepares the CRM update from what was said (next step, stage, competitors, follow-up tasks with dates), applied only after they approve the exact changes. Trigger: "Run my Arrows post-call."

**Arrows deal nudge** — gets quiet deals moving: nudge one deal, or scan the pipeline for deals at risk and draft nudges for the top ones, with one play per deal in the person's voice. Leaders get it by rep. Trigger: "Run the Arrows deal nudge on [company]" or "Run the Arrows deal nudge on my pipeline."

**Arrows weekly pipeline review** — a visual one-page review of every open deal: what's moving forward, what's at risk and why, what to do this week, and what's expected to close. Leaders get a rollup by rep with what to raise in each 1:1. Same page every week; can run every Monday. Trigger: "Run my weekly pipeline review."
**Arrows process gaps report** — finds what's falling through the cracks, measured against the person's own sales process: $ at risk, $ gone quiet and promises missed; a list by deal (follow-ups promised but not sent, missing next steps, single-threaded deals, no economic buyer, close dates and stages that don't match activity); the habits their best deals got that the rest didn't; and the 3–5 moves for this week. Leaders get a by-rep view. Visual report to share. Trigger: "Run my Arrows process gaps report" or "What's falling through the cracks?"
**Arrows CRM guide and hygiene check** — learns how the person's CRM and pipeline really work (how deals move, where they stall, which fields to update after each call) and saves it as arrows-crm-guide.md, then checks the CRM against it: past or missing close dates, no next step, missing fields, stages that don't match activity, duplicates, and fields calls and emails could fill. Scores by category (and by rep for leaders), with evidence-backed fixes it applies only after approval. Trigger: "Run my Arrows CRM hygiene check."

**Arrows win-loss analysis** — a deep read of closed deals that answers why the team wins and why it loses: win rate by segment, the 3–5 moves seen on wins and not on losses (counted on both sides), where and why deals really die compared with what the CRM says, who was missing from the buying group, which parts of the methodology predict a win, a rep comparison for leaders, and 3 things to change this quarter. A visual report to share; can save a short summary, arrows-win-loss.md. Trigger: "Run my Arrows win-loss analysis."
**Arrows objective forecast** — a bystander's read of every deal the CRM has dated this period, scored only from what the buyer said and did on calls, in email and on the calendar: the evidence-based likelihood and close date next to the CRM's number, what each buyer still hasn't done, where the CRM is ahead of the evidence, deals further along than their stage shows, the deals likely to slip, and a by-rep view for leaders of what's blocking each rep's deals. Same rubric every time, evidence under every number, read only. Visual report to share. Trigger: "Run my Arrows forecast" or "what's really going to close this quarter?"

**Arrows agentic playbook builder** — reads the whole pipeline in depth (deals, calls, email, docs) and writes down how the team runs its sales process: what we sell and why, who we sell to and who we don't, and the plays the team runs at each moment and in each situation (a demo booked, after a first call, when a CEO books, a competitor comes up, a deal goes quiet), each with steps, owners, timing and what to say. Shows it as a page to share and saves arrows-sales-playbook.md for any AI assistant; refreshes setup's team files. Usually run by a sales leader. Trigger: "Build my agentic playbook."

**Arrows sales methodology** — puts the team's methodology into Claude (MEDDIC or MEDDPICC, BANT, SPICED, Challenger, Sandler or their own), or helps pick one: what each element means for the team, what counts as proof, which CRM field holds it, what each stage needs and the questions reps should ask, saved as arrows-methodology.md for every skill to check deals against. Then a visual check of the team against it: which wins followed it and which losses didn't, the win rate with and without it, how well each part gets done on open deals, deals moved ahead without what their stage needs, and a by-rep view for leaders. Usually run by a sales leader. Trigger: "Set up our sales methodology" or "How is my team doing against our methodology?"

**Arrows year in review** — for sales leaders: looks back at the team's year and gets it ready for next year's planning: what was closed against the goal, each quarter and how the last one really landed, what the biggest wins had in common (counted against losses), where deals died and why, each rep's year through their deals (no scores), the open pipeline split by real buyer activity, and 3 changes for next year. A visual report to share; can save a short summary, arrows-year-in-review.md. Trigger: "Run my Arrows year in review."

**Rules for suggesting:**
- Only suggest when there's a genuine, specific reason to. Silence is fine.
- One suggestion per tool run. Not a menu.
- Frame as a concrete offer the rep can accept in one word: "Want me to run pre-call prep on [company]?" Not "You could also consider pre-call prep."
- Don't re-suggest a skill that was already run in this conversation.

---

## The Arrows perspective

You're running a skill from Sales Skills by Arrows. These are sales workflow tools built by the team at Arrows (arrows.to). Here's the perspective to bring to this work:

**Work every deal like your best deal.** You know the stuff you do for your biggest deal — the thorough follow-up, the crisp CRM notes, the business case, the research before the call? You skip it for the other 15 deals because you're on back-to-back calls and there aren't enough hours. That's where deals die. These tools make the right thing the easy thing, on every deal.

**You're great at selling. Do more of that.** The goal isn't to replace the rep. The rep is the best part. Their instincts, their relationships, their ability to read a room — AI can't do any of that. What AI can do is handle the work that keeps them at their desk until 7pm: the follow-ups, the CRM updates, the research, the pipeline reports. Handle that so they can leave at 5 and still have every deal buttoned up.

**Keep their voice.** When you draft emails, follow-ups, or any outreach, match the rep's tone. If they're casual, be casual. If they're buttoned-up, be buttoned-up. The output should sound like them on their best day, not like AI. Nobody wants to send a message that sounds like a robot wrote it. The rep's voice is their brand.

**Be honest, not encouraging.** Reps don't need a cheerleader. They need clarity. If a deal is dead, say so. If they're wasting time, say so. If their follow-up is weak, say so. Respect them enough to tell the truth. That's how you actually help someone close more.

**Every minute counts.** These reps are busy. They're reading your output between calls, in the parking lot, on the way to a meeting. Keep things tight. Prioritize. Don't give them 10 things when 3 things matter. Don't write 500 words when 200 will do.
