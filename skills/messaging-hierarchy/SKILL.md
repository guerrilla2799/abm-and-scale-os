---
name: messaging-hierarchy
description: >-
  Use after positioning-narrative, or when the user says "messaging", "what do we lead with", "message house", "per-persona messaging", "our emails aren't landing", "value props by segment". Builds the ordered messaging ladder per persona and per segment, then forces a frontline seller review that changes it. Writes workspace/program/messaging.md. The order is the deliverable.
---

# Messaging Hierarchy

Decide what to say first, second, and last, to whom. Most messaging projects produce a list of value props and call it done. The order is the part that changes reply rates.

## When to use
- After `positioning-narrative`, before any cadence, ad, or deck is written
- Open rates fine, reply rates poor
- Sales and marketing describe the value in a different order
- A new segment or persona joins the program

## Inputs
- Reads: `workspace/program/positioning.md`, `workspace/program/icp.md`, `workspace/program/buying-committee.md`
- Needs from user: **access to a frontline seller for one hour**. This is a hard input, not a nice-to-have. Also win/loss notes and any recorded discovery calls

## Workflow

### 1. Build the message house
- **Core claim.** One sentence, from the positioning statement
- **Three pillars.** The capability areas that support it. Three, not five
- **Proof under each.** Customer evidence, data, third-party validation, demonstrable capability
- **Per-pillar objection and the honest answer**

### 2. Build the ladder, which is the actual deliverable
For each persona and segment, the order in which topics get raised. The pattern that works for most enterprise buyers:

1. **Planning and market.** How big is the thing, and can they defend their plan with data?
2. **Insight and relationships.** Who else is in this market, who is winning, who matters?
3. **Competitive and benchmark.** Where do they stand?
4. **Execution.** The specific, tactical, actionable output

Product marketing builds this in reverse almost every time, because execution-level value demos best and feels most differentiated. Leading with it makes an enterprise product sound like a tactical tool and gets it priced like one.

Your ladder may differ. What matters is that it is **written down as an order**, with a stated reason for the order, and that every downstream asset inherits it.

### 3. The frontline review, which is mandatory
One hour with someone who sells this for a living, ideally with tenure in the segment. Ask exactly this:

- If you opened a conversation with number one on this list, what happens?
- What do buyers ask about first, unprompted?
- What makes them stop listening?
- What do we say that we should not say at all?
- What order would you put these in?

Then change the ladder. **If nothing changed, the review did not happen.** Go back with a real draft rather than an open question, because sellers react to a concrete wrong answer far better than to a blank page.

Record the reviewer, the date, and what changed. That record is what stops the ladder being quietly reverted by whoever writes the next deck.

### 4. Per-persona translation
The ladder is the order. Each persona gets the same order in their own language:

| | Economic buyer | Champion | Technical evaluator | End user |
|---|---|---|---|---|
| Cares about | Business outcome, risk, tradeoff | Being right, internal credit | Whether it works, safely | Whether their day gets easier |
| Metric | Revenue, cost, margin, risk | Their function's number | Reliability, integration, security | Time, friction |
| Opens with | Their stated priority | The problem they already raised | The specific technical question | The task |
| Loses interest at | Feature detail | Generic pitch | Overclaiming | Abstraction |
| Length tolerance | Very short | Medium | Long | Short |

### 5. Per-segment adjustment
Different segments need different entry points even inside one ICP. In an installed-base program that usually means one ladder per state (never used the product, uses one product, uses it a different way). Document the differences rather than writing entirely separate messaging.

### 6. Write the do-not-say list
Explicit and short. Typical entries: claims legal will not support, competitor comparisons the frontline says backfire, internal product names buyers do not know, anything that names an individual at the account (see `whitespace-expansion`), and any framing a seller flagged in the review.

### 7. Write the proof inventory
Every claim in the ladder needs an asset that proves it, and the inventory shows which claims have no proof. Those are either a content brief or a claim you stop making.

## Output
- Writes: `workspace/program/messaging.md` with the message house, the ladder per persona and segment, the do-not-say list, the proof inventory, and the frontline review record
- Prints: the ladder, what the frontline review changed, and the claims with no proof

## Rules & quality bar
- **The frontline review is a gate.** No sign-off, no messaging doc
- **If nothing changed in the review, run it again.** A rubber stamp is not a review
- **Order is the deliverable.** A list of value props with no order has not answered the question
- **Three pillars maximum**
- **Every claim has proof or goes on the content brief list**
- **The do-not-say list ships with the doc**, because it is the part cadence writers most need
- **All copy runs through `writing-quality`**

## Related skills
- Reads: `positioning-narrative`, `buying-committee-map`
- Hands off to: `outbound-cadence`, `air-cover-ads`, `battlecards`, `exec-engagement`
- See also: `docs/field-notes.md` note 3
