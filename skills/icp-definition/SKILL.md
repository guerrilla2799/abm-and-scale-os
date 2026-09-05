---
name: icp-definition
description: >-
  Use after abm-program-setup, or when the user says "define the ICP", "who should we target", "build the ideal customer profile", "our targeting is too broad", . Builds a three-dimensional ICP (firmographic, trigger, behavioral) with a 10-point scoring rubric a rep can apply unaided, plus explicit anti-ICP. Writes workspace/program/icp.md. Defines the criteria only, and pulls no companies. To source the list against them use `account-sourcing`, and to rank a list you already have use `account-tiering`.
---

# ICP Definition

Produce an ICP precise enough that two different people scoring the same account get the same answer, and honest enough to exclude accounts the company would like to win but cannot.

## When to use
- Right after `abm-program-setup`
- The list is too broad, the reps disagree about who to target, or win rates vary wildly by account type
- Entering a new segment, vertical, or geography
- Re-running after a quarter of real data (recommended at least annually)

## Inputs
- Reads: `workspace/program/charter.md`
- Needs from user, ideally: closed-won and closed-lost account lists with ACV and cycle length, churn list, current customer list, win/loss notes, three to five customer conversations
- Works without data, less well. Say so explicitly if the ICP is being built on opinion, and mark it as a hypothesis to validate

## Workflow

### 1. Start from evidence, not aspiration
If closed-won data exists, look for what the best accounts share. The best accounts, not the biggest. Rank by a blend of ACV, cycle speed, retention, and expansion, then look at the top decile.

Ask specifically: what is true of the accounts that closed fast and stayed, that is not true of the ones that closed slow or churned? That question produces a sharper ICP than any framework.

### 2. Build all three dimensions
An ICP with only firmographics is a market segment, not an ICP.

**Firmographic (who they are, structurally)**
Industry and sub-vertical, employee band, revenue band, geography, ownership (PE, VC, public, family), business model, regulatory environment, tech stack markers.

**Trigger (why now)**
The event that makes the pain urgent this quarter. Leadership change, funding, hiring in the relevant function, a regulatory deadline, a competitive contract expiry, a public initiative, an acquisition, a system migration, a new office or market.

**Behavioral and psychographic (how they buy)**
Relationship to the status quo, build-versus-buy bias, risk posture, committee size, procurement rigor, whether they run pilots, who typically initiates, and how they evaluate.

### 3. Write the anti-ICP
Explicitly name who is not a fit and why. This is what stops list creep. Common entries: below a size floor where the product is overkill, above a size ceiling where the sales cycle is unsurvivable, industries with a regulatory blocker, companies with a competing internal build, accounts with a relationship that makes them off limits.

### 4. Build the 10-point scoring rubric
Two points each on five criteria, applied per account:

| Criterion | 2 points | 1 point | 0 |
|-----------|----------|---------|---|
| Target industry or vertical | Core vertical | Adjacent | Outside |
| Size band (employees or revenue) | Inside band | Within 25% of band | Outside |
| Trigger event present, last 90 days | Strong trigger | Weak or older trigger | None |
| Budget authority identifiable | Named, findable | Function exists | Unclear |
| Competitive alternative confirmed | Known incumbent or a status quo you can beat | Suspected | Unknown |

**8 to 10:** pursue now. **5 to 7:** qualify before investing. **Below 5:** pass, and say why in one line.

Adapt the criteria to the business, keep it to five, keep it to 2 points each, and keep it applicable by a rep in under two minutes without asking marketing.

### 5. Define the personas inside the account
Two to four, no more. For each: title variants, what they own, what they are measured on, the pain in their words, what they care about in a vendor, what makes them say no, and where they go for information. Full committee mapping happens in `buying-committee-map`.

### 6. Mark confidence
Label every element as **evidence-backed**, **inferred**, or **hypothesis**. Hypotheses get a validation plan and a date. This one habit is what keeps an ICP doc honest a quarter later.

## Output
- Writes: `workspace/program/icp.md`
- Prints: the one-paragraph ICP statement, the anti-ICP, the scoring rubric, and the list of hypotheses to validate

## Rules & quality bar
- **Three dimensions or it is not done.** Firmographic-only ICPs produce lists nobody can prioritize
- **The anti-ICP is mandatory.** An ICP that excludes nobody excludes nothing
- **The rubric must be rep-applicable.** If a seller cannot score an account in two minutes without help, simplify it
- **Never inflate the evidence.** If it comes from three customer calls, say three customer calls. Marked hypotheses are a feature
- **Best accounts, not biggest accounts.** The largest logo is frequently the worst ICP evidence in the file

## Related skills
- Reads: `abm-program-setup`
- Hands off to: `account-sourcing` (uses the firmographics as filters), `account-tiering` (uses the rubric), `buying-committee-map` (extends the personas), `positioning-narrative` (uses "who cares most")
