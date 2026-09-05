---
name: account-sourcing
description: >-
  Use after icp-definition, or when the user says "build the target account list", "source accounts", "how big is our TAM", "find companies that match our ICP", "clean up this list". Sizes the addressable market, sources the account universe from the available data layer, dedupes, suppresses, and enriches enough to score. Writes workspace/accounts/target-accounts.csv. Enforces credit pre-flight before any bulk enrichment. Builds the list. Requires `icp-definition` to have run, since it sources against those criteria. Not for ranking the list once built (`account-tiering`) or researching one account in depth (`account-research`).
---

# Account Sourcing

Turn the ICP into a clean, deduped, suppressed, enriched list of real companies with a stable account ID, ready to score.

## When to use
- After `icp-definition`, before `account-tiering`
- "How many companies are actually out there?"
- An existing list needs cleaning, deduping, or re-enriching
- Expanding into a new geography or vertical

## Inputs
- Reads: `workspace/program/icp.md`, `workspace/program/charter.md`, `workspace/program/stack.md`
- Needs from user: access to the data layer (see `docs/stack.md`), any existing list or CRM export, the customer list, the open-opportunity list, and the do-not-contact list

## Workflow

### 1. Size the market before you build the list
Three numbers, each with the method written next to it:

- **TAM:** every company that could theoretically buy. Usually a database count against the loosest ICP filters
- **SAM:** the share you can serve, after geography, language, regulatory, and product constraints
- **SOM:** what this program can realistically work in a year, derived from rep capacity, not ambition

If SOM is smaller than the list somebody already built, that is the finding. Say it.

### 2. Choose sources and stack them
Rank by fit for the segment, then combine:
- Firmographic databases for the bulk universe
- Industry lists, association directories, and public rankings for verticals where they exist. These are frequently the highest-quality source and cost nothing
- Customer lookalikes, built from the closed-won list
- Signal sources for trigger-led sourcing (see `signal-engine`)
- CRM history: past opportunities, closed-lost older than 12 months, dormant accounts
- Rep-nominated accounts, capped and required to carry a stated reason

### 3. Normalize on the join key
Pick the account ID and never change it. Company domain is the most durable key across tools. Store the CRM ID alongside it.

Normalize domains before deduping: strip `www`, lowercase, resolve obvious redirects, and decide the rule for subsidiaries and country domains up front. Multi-domain corporates are the number one source of duplicate accounts and the number one cause of two reps calling the same company.

### 4. Dedupe
In this order: exact domain, normalized domain, parent-company rollup, then fuzzy name match reviewed by a human. Never auto-merge on fuzzy name alone.

### 5. Suppress, and treat it as a gate
Remove before enrichment, because suppressed rows cost money to enrich:
- Current customers, unless this is an expansion program
- Open opportunities
- Accounts in another live program phase
- Competitors and their subsidiaries
- Partners and resellers where an outreach would cause a conflict
- Accounts in active support escalation
- The do-not-contact list, including anything legal or the executive team has flagged

Write the suppression list to `workspace/accounts/suppression.csv` and keep it, because it is needed again for ad exclusion audiences.

### 6. Credit pre-flight, before any bulk enrichment
Compute and show the user, before running anything:

```
rows x columns x cost per column = estimated credits
estimated credits vs remaining balance = go / no-go
```

Then **gate before you enrich**: apply every free or cheap filter first, and only enrich the rows that survive. Enriching four thousand rows to keep three hundred is the most common way to burn a quarter of enrichment budget in an afternoon.

Enrich accounts only. Contact-level enrichment happens later, after tiering, and only for the tiers that earn it.

### 7. Enrich the scoring columns
The minimum set `account-tiering` needs: industry, employee count, revenue band, HQ country, funding stage or ownership type, plus whatever the ICP rubric requires. Run providers in a waterfall ordered by cost ascending, stopping at first hit, not in parallel.

### 8. Quality check before handoff
Report, do not hide:
- Fill rate per column. Any column under 70% is unusable for scoring. Say so and either fix the source or drop the criterion
- Rows dropped at each stage, with reasons
- Spot check 20 random rows by hand against the company website. Report what was wrong

## Output
- Writes: `workspace/accounts/target-accounts.csv`, `workspace/accounts/suppression.csv`
- Prints: TAM, SAM, SOM with methods, source mix, funnel from raw to final count with drop reasons, fill rates, and estimated enrichment spend

## Rules & quality bar
- **Pre-flight is mandatory.** No bulk enrichment run without a shown estimate against a shown balance
- **Gate, then enrich.** Cheap filters always run before paid columns
- **Suppression is a gate, not a cleanup step.** It happens before enrichment and its output is kept
- **One join key, chosen once.** Regenerating account IDs breaks every downstream file
- **Report the drops.** A list that went from 4,000 to 280 is fine. A list that went from 4,000 to 280 without an explanation is not trustworthy
- **No invented companies.** Every row traces to a source

## Related skills
- Reads: `icp-definition`
- Hands off to: `account-tiering`
- See also: `signal-engine` for trigger-led sourcing, `data-orchestration` for the routing and hygiene rules, `docs/stack.md` for provider selection
