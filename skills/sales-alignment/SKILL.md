---
name: sales-alignment
description: >-
  Use when the user says "sales alignment", "handoff", "SLA", "sales says the leads are bad", "joint account planning", "enablement", "reps aren't using it", "marketing and sales aren't aligned". Writes the four definitions a program needs before launch, builds the joint account plan, and designs the enablement that makes reps actually run the plays. Writes workspace/program/sla.md and account plans.
---

# Sales Alignment

Most ABM friction is not a lead quality problem. It is that "engaged account" was never defined in a number, so each function used its own definition and both are annoyed.

## When to use
- Before any program launches. This is a launch gate, not a later improvement
- "Sales says the accounts are bad"
- Reps are not running the cadences, or are rewriting them badly
- A new segment, a new team, or a new sales leader

## Inputs
- Reads: `workspace/program/charter.md`, `workspace/accounts/target-accounts.csv`, `docs/metrics.md`
- Needs from user: **the sales leader in the room**. Also the current lead or account routing rules, CRM stage definitions, and rep capacity

## Workflow

### 1. Write the four definitions
Nothing launches until these four exist in a shared document with a sales signature on them.

**1. What counts as an engaged account.** A number on the engagement model, not a feeling. "An account is engaged at a score of 30 or higher, which requires at least one target-persona action plus one of: a reply, a meeting, or a fulfilled offer."

**2. What sales commits to do with one, and by when.** "Within five business days: research the account, attempt three contacts across two channels, and log an account plan or a documented reason not to pursue."

**3. What happens when the commitment is missed.** Not a punishment. A process. "Unworked engaged accounts return to marketing nurture after 10 business days and are reported in the weekly scorecard by owner." Reporting by owner is what makes it real.

**4. Who owns the account record between functions.** Who can change the tier, who can remove an account, who can add one, and what evidence is required.

### 2. Build the joint account plan for T1
Written **with** the rep, not for them. A plan the rep did not help build does not get used.

```
ACCOUNT
Why this account, in one sentence
Current state: relationship, history, incumbent
BUYING COMMITTEE: name, role covered, status, next step, owner
COVERAGE HOLES: which roles are missing and how we get to them
THE PLAY: which play, at what stage
MARKETING COMMITMENTS: <asset, ad, event, offer> with dates
SALES COMMITMENTS: <outreach, meeting, exec touch> with dates
RISKS: what kills this
NEXT REVIEW: date
```

Both sides have commitments with dates on the same page. That symmetry is the point.

### 3. Set the review cadence
| Cadence | Who | What |
|---------|-----|------|
| Weekly, 15 minutes | Program owner plus the reps on the list | Accounts that moved, accounts stuck, next actions |
| Monthly, 45 minutes | Plus sales leadership | SLA compliance both directions, play performance, list changes |
| Quarterly | Plus executives | Program QBR, tier recalibration, budget |

Keep the weekly at fifteen minutes. It is a standup on accounts, not a pipeline review, and the moment it becomes a pipeline review sellers stop coming.

### 4. Build enablement that survives contact with a rep
Reps do not read documents. They use things that are in front of them at the moment of work.

- **A one-page play card per live play.** What it is, which accounts, what to say, what to send, what to do next
- **Talking points inside the sequencer**, on the call step, not in a wiki
- **A five-minute walkthrough recorded**, not a 45-minute training session
- **Live practice.** Have reps run the pitch back. What they say when asked to explain it is what your messaging actually is
- **The do-not-say list**, short and visible

If reps are not running a play, the cause is almost always one of three things: they do not believe it will work, it takes too long, or they were never actually shown how. Diagnose which before adding more enablement.

### 5. Fix the incentive misalignment before it bites
Ask directly: does running this play help the rep hit their number this quarter? If the answer is no, they will not run it, and no amount of enablement changes that. Fix the compensation, the credit, or the play. Common cases: expansion into a new business unit that credits a different rep, or an account that is not in the rep's territory.

### 6. Close the feedback loop visibly
Set up one channel where reps report what is landing and what is not, and then **show them what changed because of their feedback**. A feedback channel where nothing visibly changes goes silent in three weeks, and it does not come back.

## Output
- Writes: `workspace/program/sla.md` with the four definitions and the review cadence, `workspace/accounts/plans/<account>.md` per T1 account, and the play cards
- Prints: the four definitions, the review calendar, the SLA compliance report shape, and any incentive misalignment found

## Rules & quality bar
- **The four definitions exist before launch.** This is a gate
- **Numeric thresholds, not adjectives.** "Engaged" is a number
- **Account plans are built with the rep**, in the room
- **Both sides have dated commitments** on the same page
- **SLA compliance is reported in both directions**, including where marketing missed
- **Enablement lives where the work happens**, not in a wiki
- **Check the incentive before building more enablement**

## Related skills
- Reads: `account-tiering`, `buying-committee-map`, `play-designer`
- Pairs with: `abm-measurement` (SLA reporting), `enterprise-deal-support` (late-stage)
- See also: `docs/field-notes.md` note 10
