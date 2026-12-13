---
name: abm-and-scale-os
description: >-
  The front door and orchestrator. Use when the user says "what should I do next", "program status", "weekly review", "where are we", "run the ABM loop", "abm-and-scale-os", or opens a session with no specific skill in mind. Reads the workspace, reports program state, and routes to the right skill. Runs the weekly operating cadence.
---

# ABM & Scale OS

The orchestrator. It reads the program state, tells you what is true, and routes you to the skill that moves the program.

## When to use
- Starting any session without a specific task in mind
- The Monday weekly review
- "Where are we?" or "what should I do next?"
- Onboarding someone to a program already in flight

## Inputs
- Reads everything in `workspace/`: `program/`, `accounts/`, `plays/`, `measurement/`
- Needs from user: nothing, if the workspace exists. If `program/charter.md` is missing, route straight to `abm-program-setup` and stop

## Workflow

### 1. Read the state
Check what exists and what does not:

| File | If missing |
|------|-----------|
| `program/charter.md` | Route to `abm-program-setup`. Stop here. Nothing else can run |
| `program/icp.md` | Route to `icp-definition` |
| `accounts/target-accounts.csv` | Route to `account-sourcing` |
| `tier` column populated | Route to `account-tiering` |
| `program/messaging.md` | Route to `messaging-hierarchy` before any copy work |
| `program/signals.md` | Route to `signal-engine` before `play-designer`, which reads `signals.md` |
| `program/sla.md` | Route to `sales-alignment`. Warn that launching without it is the top cause of program friction |
| `plays/` empty | Route to `play-designer` |

Report the state plainly. Do not offer to build downstream work on a missing foundation.

### 2. Print the status block
```
PROGRAM      <objective> | Sprint <n>, day <n> of 90 | Next gate: <date>
LIST         T1: n  T2: n  T3: n  | Last tiered: <date> | Last signal sweep: <date>
COVERAGE     T1 engaged: n (n%) | Avg threads: n | Econ buyer engaged: n
PLAYS        Live: <names> | Above threshold: n | At kill date: <names>
BLOCKED      <items waiting on someone, with who and since when>
```

### 3. Recommend the next best action
One prioritized list, three to five items, each with the skill that runs it. Priority order:

1. **Anything blocking a launch.** A missing SLA, an unconfirmed exclusion audience, an asset with no owner
2. **Anything past its SLA.** Engaged accounts nobody worked, signals nobody actioned
3. **Kill decisions due.** A play at its kill date is a decision, not a task
4. **T1 coverage holes.** Named accounts with zero engaged stakeholders
5. **The next foundation piece**, if the foundation is incomplete
6. **New work**, last. New plays before the current ones are healthy is how programs sprawl

Name accounts and plays specifically. "Follow up on stalled accounts" is not an action. "These four T1 accounts have had no touch in 21 days: <names>" is.

### 4. Run the weekly cadence
On the weekly review, in this order:

1. **Refresh signals.** New triggers since last week, decayed ones dropped. Route new ones per the signal engine table
2. **Re-tier where warranted.** Promote accounts whose intent jumped. They pick up their new tier's treatment immediately. Demotions wait for the quarter boundary
3. **Coverage check.** T1 accounts with zero engaged stakeholders, by name, with the next thread to pull for each
4. **Play health.** Each live play against its threshold and kill date. Make the kill decisions rather than deferring them
5. **SLA check, both directions.** Engaged accounts not worked, and marketing commitments not delivered. Report both
6. **Update the scorecard.** Write it to `workspace/measurement/`, including the risk line
7. **Next best action for the week**

### 5. Keep the sprint honest
Report which sprint the program is in and how many days remain to the gate. At the gate, evaluate against the criteria set at setup and say plainly whether it was met. Then plan one sprint, not three.

### 6. Route, do not do everything yourself
The orchestrator's job is state and routing. When work needs doing, name the skill and hand off. It writes the scorecard and the status block. It does not write cadences.

## Output
- Prints: the status block, the recommended next actions with the skill for each, and the blocked list
- On the weekly review: writes `workspace/measurement/scorecard-<date>.md`

## Rules & quality bar
- **No foundation, no downstream work.** Missing charter means route to setup and stop
- **Name specifics.** Accounts, plays, people, dates. Never a generic recommendation
- **Kill decisions are surfaced as decisions**, with the number and the date attached
- **SLA is reported in both directions**, including where marketing missed
- **Three to five next actions.** A list of fifteen is a list of zero
- **New work is the lowest priority** until the live plays are healthy

## Related skills
- Routes to: all of them
- Reads: everything in `workspace/`
- See also: `docs/lifecycle.md` for the stage map and the stall diagnosis table
