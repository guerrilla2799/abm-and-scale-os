---
name: account-research
description: >-
  Use for Tier 1 accounts, or when the user says "research this account", "build a dossier", "brief me before this call", "what's going on at [company]", "run research across the list". Produces an account dossier with a point of view and a recommended opening, and provides a validated research prompt for running it at scale. Writes workspace/accounts/dossiers/<account>.md. Enforces the 5 / 25 / full validation loop on any bulk run. Goes deep on named accounts. To build or rank the list, use `account-sourcing` then `account-tiering`.
---

# Account Research

Produce a dossier that tells a seller what to do, not a summary of the company's About page.

## When to use
- A T1 account entering the program, or an upcoming first meeting
- Bulk research across a tier, run through an agent or an analyst
- Re-briefing before an executive conversation or a renewal

## Inputs
- Reads: `workspace/accounts/target-accounts.csv`, `workspace/program/icp.md`, `workspace/program/buying-committee.md`, `workspace/program/positioning.md` if it exists
- Needs from user: the account, and any internal history (past opportunities, support history, relationships, prior conversations)

## Workflow

### 1. Check internal history first
Before any external research: past opportunities and why they were lost, prior contacts, existing relationships anywhere in the company, support or churn history, and whether anyone in your company knows anyone there. Internal history is the highest-value and most-skipped source, and turning up with a pitch to an account that churned two years ago is unrecoverable.

### 2. Gather external evidence
Every claim carries a source URL and a date. Cover:
- **Business shape:** what they sell, to whom, how they make money, size, structure, ownership
- **Strategy in their own words:** earnings calls, annual reports, analyst days, investor decks, executive interviews, press releases
- **Change:** leadership moves, acquisitions, reorganizations, new markets, layoffs, funding
- **Operating signals:** hiring patterns by function, technology adoption, vendor relationships, job posting language
- **The relevant function:** who leads it, how long they have been there, what they said publicly, how they are structured
- **Competitive context:** who they buy from today in your category, publicly or by inference, and how confident that inference is
- **Timing:** fiscal year end, budget cycle, contract or renewal windows if discoverable

### 3. Write the point of view
This is the part that makes it a dossier instead of a summary. Three to five sentences:
- What is happening at this account that creates a reason to talk now
- Which of their stated priorities your category touches
- What specifically you would open with, and to whom
- What the likely objection is, and the honest answer
- Confidence level, and what would change the recommendation

If the evidence does not support a point of view, say that. "No compelling reason to engage this quarter, recommend signal watch" is a valid and useful output.

### 4. Running it at scale, with the validation loop
For bulk research through an agent, the loop is not optional:

1. **Five rows.** Check every result by hand against a primary source
2. **Twenty-five rows.** Check a sample. Look for a pattern in the failures, not just individual errors
3. **Full list.** Spot check 10% and report the error rate with the results

Every research prompt carries a domain-specific failure mode, and it will be confident. Build the disambiguation into the prompt explicitly. A worked example from a real program:

> At investment management firms, "CIO" almost always means Chief Investment Officer, the person who runs the portfolio, which is not the technology buyer. A prompt asking for "the CIO" returns portfolio managers, with sources, in clean structured output that looks entirely correct.

The fix was an ordered title preference list plus a verification instruction: confirm the person's background is engineering or infrastructure rather than investing, and reject and keep looking if it is not. Three iterations to get right.

Prompt structure that holds up:
```
ROLE: <the analyst persona and their domain>
CONTEXT: <the account and why it is being researched>
DISAMBIGUATION: <the specific way this vertical will fool you>
TASK: <ordered preference list, most-preferred first>
VERIFICATION: <what must be confirmed before returning a result>
RETURN: <exact fields>
FORMAT: <strict JSON>
IF NOT FOUND: return null. Do not guess.
```

That last line prevents the most expensive failure mode, which is a confident wrong answer filling a column nobody re-checks.

### 5. Keep it fresh
Dossiers decay. Stamp every one with a date, refresh T1 quarterly and before any executive meeting, and re-run the signal fields monthly.

## Output
- Writes: `workspace/accounts/dossiers/<account>.md` from `templates/account-dossier-template.md`
- Prints: the point of view, the recommended opening and target person, and the confidence level

## Rules & quality bar
- **Point of view or it does not ship.** A dossier without a recommendation is a Wikipedia page
- **Source URL and date on every external claim.** No exceptions
- **Null beats a guess.** Missing fields are marked missing
- **Internal history before external research.** Always
- **5 / 25 / full on every bulk run**, with the error rate reported alongside the results
- **No inferred private information.** Revenue, headcount, contract values, and renewal dates get marked as estimates with the basis stated

## Related skills
- Reads: `account-tiering`, `buying-committee-map`
- Hands off to: `outbound-cadence` (the opening), `exec-engagement` (the executive brief), `sales-alignment` (the account plan)
- See also: `docs/field-notes.md` note 5
