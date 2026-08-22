---
name: exec-engagement
description: >-
  Use when the user says "executive sponsor", "exec engagement", "C-level outreach", "get to the economic buyer", "executive briefing", "EBR", "board-level relationship", "our CEO should reach out". Builds the executive-to-executive motion for T1 accounts: sponsor pairing, briefing programs, and the business reviews that keep strategic accounts. Writes workspace/program/exec-sponsors.md.
---

# Executive Engagement

The motion that reaches economic buyers and keeps strategic accounts through reorganizations. It is slow, low volume, and disproportionately determines which large deals close.

## When to use
- T1 accounts are engaged at practitioner level and stalled below the buyer
- A large deal needs air cover from above
- A strategic customer lost its executive sponsor
- Planning an executive briefing program or a set of business reviews

## Inputs
- Reads: `workspace/accounts/target-accounts.csv` (T1 only), `workspace/accounts/dossiers/`, `workspace/program/buying-committee.md`, `workspace/program/positioning.md`
- Needs from user: which of your executives are genuinely available and how much time they will give, per month, in writing

## Workflow

### 1. Be honest about executive capacity first
The most common failure is a program designed around executive time nobody agreed to. Ask directly: how many hours per month, from which executives, and what is the standing commitment. Then design a program that fits inside that number.

Two hours a month, reliably delivered, beats a program designed for eight that produces nothing after week three.

### 2. Pair sponsors
Every T1 account gets a named executive on your side matched to a named executive on theirs. Match by function and by level. A CFO wants to talk to a CFO. A VP of Engineering will not get a CIO to take a meeting reliably.

Write the pairing down, with what the sponsor is responsible for: an introduction, an ongoing relationship, a quarterly touch, or an escalation path. A sponsor with no stated responsibility is a name on a slide.

### 3. Write the executive outreach properly
Executive-to-executive email is a different form. It is short, it is specific, and it does not sell.

**What works:**
- Three to five sentences, maximum
- Something specific about their business that shows real attention, ideally from their own public words
- One observation or point of view worth their time, that has nothing to do with buying
- An offer of a peer conversation, not a meeting about your product
- No attachment, no link, no deck, no calendar link

**What kills it:** any sentence a rep could have written, any mention of a demo, a marketing signature block, or a first line about who you are.

New executives are the highest-yield version of this. Someone in role under four months is rebuilding their stack and their vendor list, and is measurably more responsive than someone settled. See the new-executive play in `docs/plays-library.md`.

### 4. Executive briefing program
For accounts where a peer conversation has landed, a structured briefing is the next step. Format that works: half a day, at your office or theirs, three or four of their people and three or four of yours, agenda built around their stated priorities, at most one product segment, and a roadmap conversation under NDA where appropriate.

The briefing is not a pitch with better catering. If the agenda is your slides in order, it is a pitch and the executive will not come back.

Follow-up within 48 hours with what was agreed, in writing, from your executive.

### 5. Executive business reviews for customers
Quarterly or semi-annual, for strategic accounts. Structure:
- Results delivered against the goals set last time, including where you missed
- Their business context and what changed
- Where the relationship should go next, including risks
- Roadmap alignment
- Explicit agreement on what happens before the next one

**Bring the misses.** An EBR that only presents good news is a presentation, and executives stop attending presentations. The credibility from naming a miss and what you did about it is what makes the next one a real conversation.

### 6. Keep the relationship warm between touches
The unglamorous part that makes the difference: a relevant article sent with two sentences of thought, an introduction to a peer with no ask attached, an invitation to a dinner, a note when they get promoted or their company is in the news. Two useful touches a quarter with nothing asked for.

Track it. A sponsor who has not touched their account in four months is not a sponsor.

### 7. The escalation path
Written down before it is needed: when a deal stalls or a customer escalates, who calls whom, at what level, and within how long. Executive escalation improvised in a crisis is slow, and slow is the problem.

## Output
- Writes: `workspace/program/exec-sponsors.md` with the pairing table, responsibilities, touch history, capacity commitment, and the escalation path. Also writes briefing and EBR agendas into the account plans
- Prints: the pairing table with coverage holes, sponsors with no touch in 90 days, and the accounts with no executive relationship

## Rules & quality bar
- **Get the capacity commitment in writing first.** Design inside it
- **Match by function and level.** Mismatched pairings do not get meetings
- **Executive emails are three to five sentences with no product in them.** If a rep could have written it, rewrite it
- **Every sponsor has a stated responsibility and a touch cadence**, tracked
- **EBRs include the misses**
- **No fabricated familiarity.** Do not claim a relationship or a shared connection that does not exist. Executives check
- **All copy runs through `writing-quality`**

## Related skills
- Reads: `buying-committee-map`, `account-research`, `account-tiering`
- Pairs with: `field-and-events` (dinners and briefings), `enterprise-deal-support` (late-stage escalation)
- Feeds: `abm-measurement` (executive interactions score highest in the engagement model)
