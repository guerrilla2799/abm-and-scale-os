---
name: account-tiering
description: >-
  Use after account-sourcing, or when the user says "tier the accounts", "score the list", "which accounts are Tier 1", "T1 T2 T3", "prioritize the target list", "everything is a tier 1". Scores Fit and Intent separately, computes a composite, calibrates thresholds to the list's real distribution, and assigns tiers sized to actual team capacity. Writes tiers and scores back to workspace/accounts/target-accounts.csv. Ranks a list that already exists. To set the criteria use `icp-definition`, and to build the list use `account-sourcing`. Both run first.
---

# Account Tiering

Turn a clean account list into a prioritized one, with tier definitions that mean something because they are defined by what an account gets, not by how much anyone likes it.

## When to use
- After `account-sourcing`
- "Everything is a Tier 1" (the most common symptom of no real tiering)
- Quarterly re-tiering, or after a material change in the list or the signal set
- An account's intent score jumped and it needs promoting mid-quarter

## Inputs
- Reads: `workspace/accounts/target-accounts.csv`, `workspace/program/icp.md`, `workspace/program/charter.md`, `workspace/program/signals.md` if it exists
- Needs from user: rep capacity (how many accounts can one seller genuinely work at 1:1 intensity), and the number of sellers

## Workflow

### 1. Score Fit and Intent separately, always
Collapsing them into one number destroys the information you need to route the account.

**Fit, 0 to 5.** Structural, slow-moving. Built from the ICP firmographics. Example shape:
```
+2  revenue or employee band in the core range
+1  ownership type or funding stage matches
+1  relevant tech or stack signal present
+1  vertical is core rather than adjacent
```

**Intent, 0 to 5.** Temporal, decaying. Built from the trigger taxonomy in `signal-engine`. Example shape:
```
+2  relevant executive started in role within 12 months
+2  hiring aggressively in the relevant function
+1  vendor or system modernization in motion
```

**Composite = Fit + Intent**, 0 to 10. Keep all three columns visible in the file.

### 2. Score the whole list first. Do not set thresholds yet
This is the step everybody skips.

### 3. Calibrate thresholds to the actual distribution
Plot the composite distribution. Then set the cut lines so that:
- **T1 count is at or below rep capacity.** 20 to 50 accounts per seller for genuine 1:1 treatment
- **T2 count** fits 1:few capacity, roughly 150 to 400 per seller
- **T3** is everything else that clears the ICP floor

If the textbook threshold produces an empty T1, the threshold is wrong, not the list. If it produces 400 T1 accounts, same. Write a calibration note directly next to the thresholds:

> Thresholds calibrated to this list's distribution on <date>. Max observed composite = 7, so the standard 8+ cut would produce an empty T1. Recalibrate when the list changes materially.

Without that note, the next person "fixes" your thresholds back to the textbook and breaks the program.

### 4. Handle the diagonal cases explicitly
| Fit | Intent | Meaning | Route |
|-----|--------|---------|-------|
| High | High | The program's reason to exist | T1, work now |
| High | Low | Right company, wrong quarter | T2 nurture plus signal watch. Promote the moment a trigger fires |
| Low | High | Something is happening at a company you cannot serve well | Usually a distraction. T3 or drop. Say no out loud |
| Low | Low | Not your market | Drop from the list, not to T3 |

### 5. Define what each tier gets
The tier is meaningless until this table is filled in for this program specifically:

| | T1 (1:1) | T2 (1:few) | T3 (1:many) |
|---|---|---|---|
| Research | Full dossier | Segment brief | None |
| Contacts | 3 to 5, role-mapped | 2 to 3 | Inbound only |
| Outbound | Personal, from the account owner | Segment cadence | None |
| Air cover | Matched ads plus thought leader ads | Matched ads | Always-on nurture |
| Offer | Bespoke analysis | Segment offer or group session | Content |
| Events | Dinner or one-to-one briefing | Webinar or roundtable | None |
| Exec | Named sponsor both sides | None | None |

If T1 and T2 rows look the same, there are no tiers.

### 6. Assign owners and write back
Every T1 and T2 account gets a named owner. Write `fit_score`, `intent_score`, `composite`, `tier`, `tier_rationale`, and `owner` back to the CSV.

### 7. Set the re-tier cadence
Intent decays. Re-score intent monthly, re-score fit quarterly, and allow mid-quarter promotion on a strong trigger. Demotion waits for the quarter boundary so reps are not whiplashed.

## Output
- Writes: scores, tier, rationale, and owner into `workspace/accounts/target-accounts.csv`. Also writes the tier treatment table into `workspace/program/tiering.md`
- Prints: the distribution histogram in text, the chosen thresholds with the calibration note, tier counts against capacity, and the diagonal-case list

## Rules & quality bar
- **Score first, threshold second.** Always
- **T1 count is bounded by capacity, not by score.** A Tier 1 nobody can work is a list, not a tier
- **Fit and Intent stay as separate visible columns.** The composite alone cannot route an account
- **Every tier assignment carries a one-line rationale.** A rep must be able to read it and agree
- **Low Fit plus high Intent gets refused explicitly.** These accounts are seductive and they eat quarters
- **Write the calibration note.** It is the difference between a model that survives and one that gets reverted

## Related skills
- Reads: `account-sourcing`, `icp-definition`, `signal-engine`
- Hands off to: `buying-committee-map` and `account-research` for T1, `play-designer` for everything
- See also: `docs/methodology.md` sections 2 and 3
