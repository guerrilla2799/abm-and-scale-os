---
name: data-orchestration
description: >-
  Use when the user says "the data is a mess", "duplicate accounts", "routing", "how do we wire this up", "CRM hygiene", "suppression list", "our tools don't talk", "swap tools", "we're burning enrichment credits". Defines the join keys, the routing logic, the suppression architecture, and the hygiene routine that keeps an ABM program from quietly breaking. Writes workspace/program/stack.md and routing rules.
---

# Data & Orchestration

The plumbing. It is invisible when it works, and it is the reason programs silently degrade when it does not.

## When to use
- During setup, before the first list is built
- Duplicate accounts, misrouted leads, or reps working the same company
- Adding or swapping a tool
- Enrichment spend is climbing without an obvious cause
- Every quarter, as a scheduled audit

## Inputs
- Reads: `workspace/program/stack.md`, `workspace/accounts/target-accounts.csv`, `workspace/accounts/suppression.csv`
- Needs from user: admin visibility into the CRM, the enrichment tool, the sequencer, and the ad platform, or someone who has it

## Workflow

### 1. Fix the join key first
Everything downstream depends on this. Pick one account identifier, use it everywhere, and never regenerate it.

- **Company domain, normalized**, is the most durable key across tools. Lowercase, strip `www`, decide the rule for country domains and subsidiaries once and write it down
- Store the CRM account ID alongside it as the system-of-record key
- Contacts join to accounts on that key, never on company name

**The subsidiary rule needs an explicit decision:** does the German subsidiary of a global parent count as one account or two? There is no universally correct answer. There is only a written one. Undecided, it produces duplicate accounts, two reps on the same company, and an argument at the QBR.

### 2. Define the field schema
The minimum set for an ABM program, defined once, populated everywhere:

| Field | Owner | Values |
|-------|-------|--------|
| `account_id` | Ops | The join key. Immutable |
| `crm_account_id` | Ops | The system-of-record ID. Required before any account is worked, so nothing is built on a list that cannot be reconciled |
| `source_system`, `source_detail`, `sourced_date`, `sourced_by` | Ops | Provenance. Where this account came from and on what query. Without it you cannot tell a hand-added favour from a scored account, and you cannot re-run the sourcing |
| `tier` | Marketing, with sales input | T1, T2, T3, or null |
| `tier_rationale` | Marketing | Free text, one line |
| `fit_score`, `intent_score`, `composite` | Marketing | Numeric |
| `owner` | Sales | User |
| `program_stage` | Shared | Not started, researching, engaged, meeting, opportunity, won, lost, nurture |
| `engagement_score` | Marketing | Numeric, rolling 90 days |
| `suppression_reason` | Ops | Enum, null if not suppressed |
| `last_touch_date`, `last_touch_type` | System | |
| `play` | Marketing | Which play the account is in |

Enum values, not free text, on everything except the rationale. Free text fields become unqueryable within a quarter.

### 3. Build the suppression architecture
Suppression is not a one-time list. It is a maintained table with a reason per row, and it feeds three places: the enrichment build, the sequencer, and the ad exclusion audiences.

| Reason | Refreshed | Feeds |
|--------|-----------|-------|
| Current customer | Nightly from CRM | Ads, sequencer, unless expansion program |
| Open opportunity | Nightly | Sequencer |
| In another program phase | Weekly | Ads, sequencer |
| Competitor or partner | Quarterly, manual | Everything |
| Active support escalation | Weekly from support | Everything |
| Opted out or do-not-contact | Real time | Everything, permanently |
| Recently touched, under 30 days | Rolling | Sequencer |

The failure that costs the most: an account in a live outbound conversation also receiving a cold-start ad. Test the exclusion path by picking three accounts and verifying they are actually excluded, rather than trusting that the sync ran.

### 4. Write the routing rules
One table, one owner, no exceptions:

| Input | Condition | Route to | SLA |
|-------|-----------|----------|-----|
| Inbound form | Account on target list, T1 or T2 | Account owner, direct | Same day |
| Inbound form | ICP match, not on list | SDR queue, and add to list | 1 day |
| Inbound form | Not ICP | Nurture | n/a |
| Signal fires | Per the signal engine routing table | Named owner | Per signal |
| Engagement score crosses threshold | Any | Account owner, alert | 5 days |
| Event scan | ICP match | Sourcing, then tiering | Weekly batch |

Route on **account ownership**, not on lead round-robin. Round-robin routing in an ABM program hands an engaged target account to whoever is next in a queue, which defeats the entire point.

### 5. Set the hygiene routine
| Frequency | Task |
|-----------|------|
| Weekly | Dedupe scan on new records. Check suppression sync ran. Check SLA breaches |
| Monthly | Field fill-rate report. Any scoring field under 70% is escalated, not tolerated. Refresh intent scores and decay old signals |
| Quarterly | Full audit. Re-verify a 20-row sample by hand. Re-check the subsidiary rule. Review enrichment spend per qualified account. Delete signals that produced nothing |

### 6. Control enrichment spend
Three rules, applied without exception:
- **Pre-flight every bulk run.** Rows times columns times unit cost, against the remaining balance, shown before execution
- **Gate before you enrich.** Cheap filters first. Only enrich rows that survive
- **Contacts last.** Contact-level data is the expensive layer and it goes after the account qualifies

Track cost per qualified account monthly. It is the number that catches waste before the balance does.

### 7. Keep the adapter layer clean
When a tool is swapped, only `workspace/program/stack.md` changes. Skills read capabilities, not product names. If a play brief hard-codes a vendor's feature, move that detail into the stack file so the play survives the next procurement cycle.

## Output
- Writes: `workspace/program/stack.md` including the field schema, routing table, suppression architecture, and hygiene calendar
- Prints: the join key decision including the subsidiary rule, the routing table, the suppression sources, and any field under 70% fill

## Rules & quality bar
- **One join key, decided once, never regenerated**
- **The subsidiary rule is written down.** Undecided means duplicates
- **Enums, not free text**, on every operational field
- **Suppression is a maintained table with reasons**, feeding three destinations, and the exclusion path gets tested rather than trusted
- **Route on account ownership, never round-robin**
- **Pre-flight before every bulk enrichment. Gate before enriching. Contacts last**
- **A scoring field under 70% fill is escalated**, not quietly used anyway

## Related skills
- Serves: every other skill in the repo
- Reads: `account-sourcing`, `signal-engine`, `account-tiering`
- See also: `docs/stack.md`
