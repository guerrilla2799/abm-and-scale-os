---
name: play-designer
description: >-
  Use when the user says "build a play", "what campaign should we run", "design the motion", "1:1 1:few 1:many", "orchestrate the channels", "we need a campaign for these accounts". Turns a signal, segment, or objective into a full play brief with entry criteria, channel sequence, owners, budget cap, success threshold, and a kill rule set before launch. Writes workspace/plays/<play>.md.
---

# Play Designer

A play is a repeatable, multi-channel motion with a defined trigger, a defined audience, and a defined end. This skill turns an idea into one, and refuses to let it launch without a kill rule.

## When to use
- After tiering, messaging, and the signal engine exist
- A signal is firing with nothing to route it to
- "We should do something for these accounts"
- An existing motion needs to be made repeatable

## Inputs
- Reads: `workspace/program/charter.md`, `workspace/accounts/target-accounts.csv`, `workspace/program/messaging.md`, `workspace/program/signals.md`, `docs/plays-library.md`
- Needs from user: which objective the play serves, who can own it, and the budget available

### If a required input is missing
Stop before writing anything. Name the missing file and the skill that produces it:

| Missing | Run first |
|---------|-----------|
| `workspace/program/charter.md` | `abm-program-setup` |
| `workspace/accounts/target-accounts.csv` | `account-sourcing`, then `account-tiering` |
| `tier` column empty in `target-accounts.csv` | `account-tiering` |
| `workspace/program/messaging.md` | `messaging-hierarchy` |
| `workspace/program/signals.md` | `signal-engine` |

Do not write `workspace/plays/<play-name>.md` until none of these inputs is missing.

## Workflow

### 1. Choose the play model first
| Model | Audience size | Personalization | Cost per account | Use when |
|-------|--------------|-----------------|------------------|----------|
| **1:1** | 20 to 50 | Account-specific research, bespoke assets | High | T1, high ACV, named strategic accounts |
| **1:few** | 150 to 400 | Segment-specific, shared assets | Medium | T2, a cluster with a common trigger or profile |
| **1:many** | Everything in ICP | Programmatic | Low | T3, always-on, inbound capture |

Mismatch between the model and the tier is the most common design error. A 1:1 play run at 400 accounts is a 1:few play with an unsustainable workload, and it will quietly degrade in week three.

### 2. Write the brief
Every field is required. An unfilled field is the play's future failure:

```
PLAY NAME
Objective:            <the one thing this moves, tied to the charter>
Model:                1:1 | 1:few | 1:many
Tier:                 T1 | T2 | T3
ENTRY CRITERIA:       <exactly which accounts enter, and on what signal>
EXIT CRITERIA:        <what removes an account: meeting booked, opp created, opted out, no response after N>
AUDIENCE SIZE:        <count today>
SUPPRESSIONS:         <who is excluded and why>
CHANNEL SEQUENCE:     <the timeline, day by day, across every channel>
ASSETS NEEDED:        <each one, with an owner and a due date>
OWNERS:               <marketing owner, sales owner, ops owner>
BUDGET CAP:           <hard number>
HYPOTHESIS:           <what you believe will happen and why>
SUCCESS THRESHOLD:    <the number that means it worked, set now>
KILL CRITERIA:        <the number and the date at which you stop>
MEASUREMENT:          <exactly which fields get read, and from where>
```

### 3. Design the channel sequence as one timeline
Channels reinforce each other when they overlap and waste each other when they do not. Write one timeline across all channels:

```
Day -14  Matched ads begin. Account warms
Day 1    Email 1 from account owner. Call task. LinkedIn connect, no message
Day 3    Email 2, reply on the same thread
Day 5    Call 2 with the talking points from the cadence brief
Day 8    Email 3 with the value-add offer. Ads shift to the offer creative
Day 12   Executive touch on T1 only
Day 15   Break-up email. Account exits to nurture and signal watch
```

Two design rules: air cover starts **before** outbound, not with it, and every email step carries a call task and a social task behind it.

### 4. Set the success threshold and the kill rule before launch
This is the only moment when they can be set unemotionally. After launch, everyone is invested.

- **Success threshold:** the number that means keep going and spend more
- **Kill criteria:** the number and the date at which you stop. "Below 2% reply after 200 accounts touched by Nov 15, we stop and rewrite"
- **The decision maker** for both, named

A play with no kill rule runs until the budget is gone.

### 5. Score it against the alternatives
When choosing between candidate plays, score each 1 to 10 on Impact, Confidence, and Ease, out of 30. Highest total wins. It usually surfaces the same uncomfortable truth: a play you are confident in and can ship next week beats a bigger one you are unsure of and cannot staff.

### 6. Cap concurrent plays
Two to four live at once. Each needs an owner, a weekly check, and somebody willing to kill it. A program running nine plays is running zero plays and producing reports.

### 7. Instrument before launch
Confirm, before anything sends, that you can actually read the numbers in the measurement line. UTMs built, CRM fields present, ad audience named to match the play, and the report built. Instrumenting after launch means the first two weeks are unmeasurable, which is exactly the period you needed.

## Output
- Writes: `workspace/plays/<play-name>.md` from `templates/play-brief-template.md`
- Prints: the brief summary, the timeline, the asset list with owners and dates, and the kill rule

## Rules & quality bar
- **No launch without a kill rule and a success threshold**, both numeric, both dated
- **Model must match tier.** A 1:1 play at scale is not a 1:1 play
- **Air cover leads outbound**, not the reverse
- **Every email step has a call and a social task behind it**
- **Two to four concurrent plays maximum**
- **Instrumentation confirmed before launch**, not after
- **Every asset has a named owner and a date.** Assets without owners are why launches slip

## Related skills
- Reads: `account-tiering`, `signal-engine`, `messaging-hierarchy`
- Hands off to: `outbound-cadence`, `air-cover-ads`, `field-and-events`, `exec-engagement`
- Measured by: `abm-measurement`
- See also: `docs/plays-library.md` for fourteen plays ready to brief
