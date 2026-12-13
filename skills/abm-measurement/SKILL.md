---
name: abm-measurement
description: >-
  Use when the user says "how do we measure this", "ABM metrics", "the scorecard", "attribution", "prove ABM is working", "QBR", "engagement score", "what do we report to the board". Builds the account engagement model, the weekly scorecard, the attribution rule, and the quarterly program review. Writes workspace/measurement/. Replaces lead-level metrics with account-level ones.
---

# ABM Measurement

Measure the account, not the lead. Then report it the same way every week, including the weeks it looks bad.

## When to use
- During setup, before launch, so instrumentation exists in week one
- "How do we prove this is working?"
- Preparing a QBR or a board update
- An attribution argument is underway

## Inputs
- Reads: `workspace/accounts/target-accounts.csv`, `workspace/plays/`, `workspace/program/charter.md`, `docs/metrics.md`
- Needs from user: what data is actually available from the CRM, the MAP, the ad platform, and the sequencer. Design to what exists, not to what would be ideal

## Workflow

### 1. Build the account engagement model
Weighted points, rolling 90 days, decaying out. The starting model is in `docs/metrics.md`. Tune the weights to the motion, but tune them **once, with sales in the room, in writing**, then leave them alone for a full quarter. A model changed mid-quarter cannot be trended, and an untrendable metric is not a metric.

The two weights that matter most:
- **A new stakeholder engaging scores high.** It is the multi-threading behavior the program exists to produce
- **Impressions score zero.** Always

### 2. Set the engaged threshold and connect it to the SLA
The threshold is the handoff trigger from `sales-alignment`. One number, in both documents, meaning the same thing.

### 3. Instrument before launch
Confirm you can actually read every metric you plan to report:
- CRM fields exist and are populated
- UTMs are built and consistent
- Ad audience names map to plays
- Sequencer step reporting is accessible
- The exposed-versus-unexposed comparison for air cover is set up, with a control group if the list is large enough

Instrumenting after launch means the first two weeks are unmeasurable, which is the period you most needed.

### 4. Build the weekly scorecard
One page, the same shape every week:

```
TARGET LIST      T1: n   T2: n   T3: n
COVERAGE         T1 engaged: n (n%)  |  avg threads: n  |  econ buyer engaged: n (n%)
MOVEMENT         Accounts advanced: n  |  New stakeholders: n  |  New engaged: n
PIPELINE         Qualified pipeline from list: $n  |  Coverage: n x  |  Opps created: n
PLAYS            Live: n  |  Above threshold: n  |  At kill date: n
SPEND            $n QTD  |  Cost per engaged account: $n  |  vs non-ABM CPO: n%
RISK             <the problem you want them to hear from you first>
```

**Bring the risk line every week.** The program keeps its credibility by flagging its own problems before somebody else finds them.

### 5. Write the attribution rule and stop arguing
Three definitions, agreed in advance, reported separately, never added together:

- **Sourced.** The first touch on the account came from the program and the account was on the target list before the touch
- **Influenced.** The account had at least N scored engagements from the program before the opportunity was created. N is written down
- **Accelerated.** The opportunity existed, received a program touch, then moved stage faster than the segment median. Reported as a velocity claim, not a revenue claim

Report all three separately, always, including the quarters they look bad. Reporting a bad quarter honestly buys more credibility than any single good number, and it is the only thing that makes the good numbers believable.

### 6. Kill the metrics that mislead
Replace, do not just delete. The full mapping is in `docs/metrics.md`: impressions become account reach of the target list, MQLs become engaged accounts, cost per lead becomes cost per engaged account, and unfalsifiable "influenced pipeline" becomes influenced pipeline with a written rule reported next to sourced.

### 7. Run the play scorecard
Per live play, against the threshold and the kill criteria set at design time:

| Play | Accounts entered | Engaged | Meetings | Opps | Cost | vs threshold | Kill date |
|------|-----------------|---------|----------|------|------|--------------|-----------|

When a play hits its kill date below threshold, kill it. The rule was set unemotionally at design time precisely so it could be honored now, and a program that never kills a play is not running experiments.

### 8. The quarterly program review
Structure that works with executives:
1. **The objective set last quarter, and whether it was hit.** First slide, no preamble
2. **The list:** what changed, tier recalibration, what came off and why
3. **Coverage and progression** against the targets
4. **Pipeline and efficiency**, list versus non-list, which is the comparison that makes the argument
5. **Plays:** what worked, what was killed, what was learned
6. **What we got wrong**, and what changed as a result
7. **Next quarter's single objective**, with its gates and its budget ask

Section 6 is not optional. It is what separates a program review from a marketing presentation.

Write the outline to `workspace/measurement/qbr-<YYYY>-Q<n>.md`, one file per quarter.

## Output
- Writes: `workspace/measurement/engagement-model.md`, `workspace/measurement/scorecard-<date>.md`, `workspace/measurement/attribution-rule.md`, and `workspace/measurement/qbr-<YYYY>-Q<n>.md` (the quarterly review outline from step 8)
- Prints: the weekly scorecard, the play scorecard with kill recommendations, and the coverage holes by name

## Rules & quality bar
- **Account-level metrics only.** No MQLs, no impressions, no cost per lead on an ABM scorecard
- **The engagement model is fixed for a full quarter** once agreed
- **Instrumentation confirmed before launch**
- **Attribution rule written in advance**, three numbers reported separately, never summed
- **The risk line ships every week**
- **Plays that hit their kill date below threshold get killed**
- **Report bad quarters plainly.** No reframing a miss as a learning without also stating the miss
- **Never invent a number.** Unavailable data is reported as unavailable

## Related skills
- Reads: every skill that produces activity
- Pairs with: `sales-alignment` (SLA compliance both directions), `play-designer` (thresholds and kill rules)
- See also: `docs/metrics.md` for the full model and benchmarks
