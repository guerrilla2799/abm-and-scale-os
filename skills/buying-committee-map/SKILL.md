---
name: buying-committee-map
description: >-
  Use after account-tiering, or when the user says "map the buying committee", "who are the stakeholders", "we keep getting single-threaded", "who else should we be talking to", "multi-thread this account". Defines the roles that decide and block, sets per-account contact targets by tier, names gatekeepers, and produces a per-account thread plan. Writes workspace/program/buying-committee.md.
---

# Buying Committee Map

Define who has to be involved for a deal to happen, how many of them you go after per tier, and which of them will try to stop you.

## When to use
- After tiering, before cadences are written
- Deals stall late, or die when one person leaves
- "We had a great first call and then nothing"
- Any expansion motion into an account that already has a relationship

## Inputs
- Reads: `workspace/program/icp.md` (personas), `workspace/accounts/target-accounts.csv`, win/loss notes if available
- Needs from user: recent deal histories (who was actually in the room), the org shape at a typical account, and any known political dynamics

## Workflow

### 1. Map the roles, not the titles
Titles vary by company. Roles do not.

| Role | What they own | What they need from you | How you lose them |
|------|--------------|------------------------|-------------------|
| **Economic buyer** | The budget and the tradeoff against other spending | A business case in their language, and evidence of low risk | Talking features, or never reaching them at all |
| **Champion** | Wants the change, will sell it internally | Ammunition, a narrative they can repeat, and personal credit | Making them look bad, or going around them |
| **Technical evaluator** | Whether it works and whether it is safe | Detail, honesty about limits, a real trial | Overclaiming. They will find it |
| **End user** | Daily use, adoption after purchase | Whether their job gets easier | Ignoring them until after the sale |
| **Blocker** | A competing priority, a competing vendor, a competing internal build | To not be surprised or embarrassed | Surprising them |
| **Gatekeeper** | Controls access, formally or informally | Respect for their scope | Going around them visibly |
| **Procurement and security** | Process, risk, terms | Predictability and paperwork done right | Arriving unprepared at the last minute |

One person can hold several roles. In a small company the economic buyer and champion are frequently the same person, which is a risk, not a convenience.

### 2. Name the gatekeepers explicitly
This is the step that changes outcomes, especially in installed-base expansion.

The existing champion at a customer account is often the person most likely to shut down a conversation in another business unit, because a parallel deal can read as a threat to their scope or budget. Write down, per account type:
- Who is likely to be a gatekeeper
- Whether they should be approached first, in parallel, or not at all
- **Who is never to be named in outreach**

In expansion motions the standing rule is: reference the company relationship, never the individual. "Your company already works with us" carries almost the same credibility and cannot be traced back to someone who will feel outflanked.

### 3. Set contact targets by tier
A cap, not a floor. Reps have a finite number of real conversations per week, and nine contacts per account produces nine shallow touches instead of three real threads.

| Tier | Contacts per account | Required role coverage |
|------|---------------------|------------------------|
| T1 | 3 to 5 | Economic buyer, champion candidate, technical evaluator |
| T2 | 2 to 3 | Champion candidate plus one adjacent role |
| T3 | Inbound only | n/a |

Choose by role coverage, not by title match. Three people covering authority, evaluation, and daily use beat six people with similar titles in one department.

### 4. Set the sequencing rule
Decide, per motion, whether to go top-down (executive first, referred downward), bottom-up (user or practitioner first, referred upward), or parallel. State the rule and the reason. Parallel is the default for enterprise, with a 5 to 10 day stagger so it does not look like a blast.

### 5. Build the per-account thread plan for T1
For each T1 account: the named people found, the role each covers, the coverage holes, who is contacted first, and what the referral ask is at each step. Store in the account plan.

### 6. Define thread depth as a tracked metric
Engaged stakeholders per engaged account is a primary program metric, especially in expansion. Set the target (3+ for T1) and report it weekly. See `abm-measurement`.

## Output
- Writes: `workspace/program/buying-committee.md`, and a thread plan section in each `workspace/accounts/plans/<account>.md`
- Prints: the role map, the contact caps, the gatekeeper rules including the do-not-name list, and the T1 coverage holes

## Rules & quality bar
- **The gatekeeper section is mandatory.** A committee map without it is a wish list
- **Caps are caps.** Adding more contacts to a stalled account is the wrong move. Adding the missing role is the right one
- **Role coverage beats headcount.** Report coverage by role, never by contact count alone
- **Never name an existing individual champion in expansion outreach.** Company-level reference only
- **No invented org charts.** If a role cannot be found at an account, that is a documented coverage hole, not a guess

## Related skills
- Reads: `account-tiering`, `icp-definition`
- Hands off to: `account-research` (find the actual people), `outbound-cadence` (per-persona messaging), `sales-alignment` (the account plan), `exec-engagement` (the economic buyer thread)
