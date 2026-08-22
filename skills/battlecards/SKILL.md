---
name: battlecards
description: >-
  Use when the user says "battlecard", "competitive", "how do we beat [competitor]", "objection handling", "we keep losing to X", "win themes", "competitive positioning". Builds one card per competitive alternative including the status quo and the internal build, with trap-setting questions, honest weaknesses, and objection responses. Writes workspace/program/battlecards/.
---

# Battlecards

Give sellers something they will actually open mid-deal: short, honest, and specific about what to ask rather than what to claim.

## When to use
- After `positioning-narrative`
- Losing to a specific alternative repeatedly, including no-decision
- New competitor entering the segment
- Sales asks for "competitive stuff", which usually means they lost a deal last week

## Inputs
- Reads: `workspace/program/positioning.md` (the alternatives list), `workspace/program/messaging.md`
- Needs from user: win/loss notes, recorded calls where the competitor came up, the competitor's public material, pricing intelligence if it exists and is legitimately obtained, and the sales team's own view

## Workflow

### 1. One card per alternative, including the ones that are not companies
Build a card for the status quo and a card for the internal build. In enterprise these lose more deals than any named vendor, and almost nobody makes a card for them.

### 2. Card structure
Keep it to one screen. A three-page battlecard is a document nobody opens in a live deal.

```
COMPETITOR / ALTERNATIVE
When you see them: <the signal that this is who you are against>
Their pitch in one line: <how they position, fairly stated>
Where they genuinely win: <be honest, sellers already know>
Where they genuinely lose: <specific and provable>

TRAP-SETTING QUESTIONS (ask these, do not make claims)
1. <question that surfaces their weakness without naming them>
2. <question about a downstream cost the buyer has not considered>
3. <question about what happens at scale, at renewal, or at year two>

IF THE BUYER SAYS ... YOU SAY
"<their strongest objection>" -> <response, acknowledging what is true first>
"<the pricing objection>" -> <reframe on total cost or risk>
"<the incumbent objection>" -> <switching cost addressed honestly>

WIN THEME: <the one thing to keep coming back to>
LANDMINES: <what not to say, and why it backfires>
PROOF: <the specific customer story or data point for this matchup>
```

### 3. Trap-setting questions are the core
The most effective competitive selling is a question the buyer answers themselves. A good trap question is genuinely useful to the buyer, does not name the competitor, and surfaces something the alternative handles poorly. If the question only makes sense as an attack, rewrite it.

### 4. The status quo card
The most important one and the one most often missing:

- **When you see it:** timeline vagueness, no budget owner, "we will revisit next quarter", enthusiastic meetings with no next step
- **Where it wins:** zero effort, zero risk, no political capital spent
- **Where it loses:** the compounding cost of the problem, which nobody has quantified for them
- **Trap questions:** what does this cost you per quarter today, what happens if it stays like this for another year, who is accountable for that number
- **Win theme:** the cost of the delay, in their metric
- **Landmine:** urgency manufactured with a discount deadline. Enterprise buyers read it as weakness and it damages the relationship

### 5. The internal build card
- **When you see it:** an engineering-led evaluation, questions about API-only access, a strong technical champion who wants to own it
- **Where it wins:** exact fit, no vendor risk, internal credit
- **Where it loses:** maintenance in year two, opportunity cost of the engineers, the data or coverage you have that they cannot recreate
- **Trap questions:** who maintains it after the person who built it changes teams, what is the roadmap for it competing against your product roadmap, what does it cost to keep the data current
- **Landmine:** telling engineers they cannot build it. They can. The argument is whether they should

### 6. Honesty rules
Every card names where the alternative genuinely wins. Sellers stop trusting a card the first time it tells them something they know is false, and a card that has lost trust is worse than no card. Disqualify openly: if the buyer's requirement is genuinely the competitor's strength, say the deal is not winnable and move the effort.

### 7. Keep them alive
Review quarterly, and immediately after any loss to that alternative. Add a date and an owner to every card. A battlecard with no date is assumed stale, correctly.

## Output
- Writes: `workspace/program/battlecards/<alternative>.md` per card, from `templates/battlecard-template.md`
- Prints: the card list including status quo and internal build, and any alternative that appears in win/loss notes without a card

## Rules & quality bar
- **Status quo and internal build always get cards**
- **One screen per card**
- **Where they win is a required section**, filled honestly
- **Questions over claims.** At least three trap-setting questions per card
- **No unverified claims about a competitor.** Everything traces to public material, a recorded call, or a documented win/loss. Never repeat a rumor in writing
- **No disparagement.** Cards get forwarded. Write every one as though the competitor will read it
- **Date and owner on every card**

## Related skills
- Reads: `positioning-narrative`, `messaging-hierarchy`
- Hands off to: `sales-alignment` (enablement), `enterprise-deal-support` (late-stage), `outbound-cadence` (displacement plays)
