# Lifecycle

The stage-by-stage map of an ABM program and which skill owns each stage.

```
FOUNDATION            INTELLIGENCE          NARRATIVE            PLAYS              OPERATE
─────────────         ─────────────         ─────────────        ─────────────      ─────────────
program-setup    →    buying-committee  →   positioning     →    play-designer  →   sales-alignment
icp-definition        account-research      messaging-hier.      outbound-cadence   data-orchestration
account-sourcing      signal-engine         battlecards          air-cover-ads      enterprise-deal-support
account-tiering       whitespace-exp.                            field-and-events   abm-measurement
                                                                 exec-engagement
                        ↑                                              │
                        └──────────── signals re-enter, plays re-fire ─┘

               writing-quality + artifact-eval gate every written output
                     abm-and-scale-os orchestrates the whole loop
```

---

## Stage 1 – Foundation (days 1 to 30)

**Goal:** a defensible target account list and a written program charter.

| Skill | Produces | Gate to leave the stage |
|-------|----------|------------------------|
| `abm-program-setup` | `workspace/program/charter.md` | Objective, motion, budget, team, and constraints written down and agreed |
| `icp-definition` | `workspace/program/icp.md` | Three-dimensional ICP with a scoring rubric a rep can apply without you |
| `account-sourcing` | `workspace/accounts/target-accounts.csv` (raw) | Universe sourced, deduped, suppressed, enriched enough to score |
| `account-tiering` | Same file, scored | T1 count is a number the team can genuinely work. Thresholds calibrated to the real distribution |

**Do not skip:** the suppression pass. Existing customers, open opportunities, active accounts in another program, competitors, and partners all have to come out before anyone touches the list.

---

## Stage 2 – Account intelligence (days 15 to 45, overlapping)

**Goal:** know who decides, what is happening at the account, and where the whitespace sits.

| Skill | Produces | Gate |
|-------|----------|------|
| `buying-committee-map` | `workspace/program/buying-committee.md` | Roles named, contact targets per tier set, gatekeeper rule written |
| `account-research` | `workspace/accounts/dossiers/<account>.md` | Every T1 account has a dossier with a point of view, not a summary |
| `signal-engine` | `workspace/program/signals.md` | Trigger taxonomy, decay windows, and a signal-to-play routing table |
| `whitespace-expansion` | `workspace/program/whitespace.md` | Installed-base segments defined by product and business-unit state |

**Do not skip:** validating a sample of research output by hand before you scale it. Five rows, then twenty-five, then the whole list. Research agents are confidently wrong in ways that are only visible on a spot check.

---

## Stage 3 – Narrative and assets (days 20 to 50, overlapping)

**Goal:** know what to say, in what order, to whom.

| Skill | Produces | Gate |
|-------|----------|------|
| `positioning-narrative` | `workspace/program/positioning.md` | Competitive alternatives include "do nothing." Differentiators survive a hostile read |
| `messaging-hierarchy` | `workspace/program/messaging.md` | A frontline seller has reviewed the order and changed at least one thing |
| `battlecards` | `workspace/program/battlecards/` | Every card has a trap-setting question and an honest weakness |

**Do not skip:** the frontline review. If nobody who sells for a living has told you your order is wrong, the review did not happen.

---

## Stage 4 – Plays (days 30 to 90)

**Goal:** the account list and the narrative become things that go into market.

| Skill | Produces | Gate |
|-------|----------|------|
| `play-designer` | `workspace/plays/<play>.md` | Entry criteria, exit criteria, owner, budget cap, and a kill rule |
| `outbound-cadence` | `workspace/assets/cadences/` | Segment-specific, channel-mixed, with a human review from the sender |
| `air-cover-ads` | `workspace/assets/ads/` | Audience matched to the named list, suppressions confirmed, offer matches phase |
| `field-and-events` | `workspace/assets/events/` | Pre, at, and post motion defined with named owners before the event is booked |
| `exec-engagement` | `workspace/program/exec-sponsors.md` | Each T1 account has a named exec on both sides |

**Do not skip:** the kill rule. Every play gets a threshold and a date at which you stop, decided before it launches.

---

## Stage 5 – Operate and measure (continuous)

| Skill | Produces | Cadence |
|-------|----------|---------|
| `sales-alignment` | `workspace/program/sla.md`, account plans | Weekly account review, monthly SLA check |
| `data-orchestration` | `workspace/program/stack.md`, routing rules | Continuous. Audit monthly |
| `enterprise-deal-support` | Mutual action plans, security and procurement kits | Per deal |
| `abm-measurement` | `workspace/measurement/` | Weekly scorecard, monthly review, quarterly QBR |
| `abm-and-scale-os` | Next best action | Weekly, every Monday |

---

## The weekly loop

Once the program is live, the orchestrator runs a fixed weekly cadence:

1. **Refresh signals.** New triggers on the list since last week, decayed triggers dropped.
2. **Re-tier if warranted.** An account whose intent score jumped gets promoted, and picks up the treatment for its new tier.
3. **Coverage check.** Which T1 accounts still have zero engaged stakeholders, and what is the next thread to pull.
4. **Play health.** Which plays are above and below their success threshold, and which have hit their kill date.
5. **Account review with sales.** Ten to fifteen minutes on the accounts that moved and the ones that did not.
6. **Next best action.** One prioritized list for the week.

---

## Where a program usually stalls

| Symptom | Real cause | Skill to re-run |
|---------|-----------|-----------------|
| The list keeps growing and nothing ships | No tier capacity constraint | `account-tiering` |
| Good open rates, no meetings | Wrong messaging order or a demo-shaped CTA | `messaging-hierarchy` |
| Meetings that go nowhere | Single-threaded, wrong persona | `buying-committee-map` |
| Sales says the accounts are bad | The engaged-account definition was never written | `sales-alignment` |
| Ads spend, no pipeline | Audience not matched to the named list, or no outbound underneath | `air-cover-ads` |
| Program cannot prove value | Lead metrics reported at an account-level program | `abm-measurement` |
| Everything is a Tier 1 | Thresholds set from a textbook, not from the distribution | `account-tiering` |
