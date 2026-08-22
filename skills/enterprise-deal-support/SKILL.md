---
name: enterprise-deal-support
description: >-
  Use when the user says "mutual action plan", "MAP", "security review", "procurement", "RFP", "the deal is stalled in legal", "business case", "help sales close this", "late stage support". The marketing motion after an opportunity exists: business case materials, the mutual action plan, and the security, procurement, and RFP work that decides enterprise deals. Writes into the account plan.
---

# Enterprise Deal Support

Enterprise deals are not lost in the first meeting. They are lost in month four, in security review, in procurement, or in a business case the champion could not defend. Marketing usually stops at the opportunity and this is the work that continues.

## When to use
- An opportunity exists at a target account and has gone quiet
- An RFP, a security questionnaire, or a procurement process has landed
- A champion needs material to sell internally
- Multiple deals are stalling at the same stage, which is a systemic problem rather than a deal problem

## Inputs
- Reads: `workspace/accounts/plans/<account>.md`, `workspace/accounts/dossiers/<account>.md`, `workspace/program/battlecards/`, `workspace/program/positioning.md`
- Needs from user: the deal stage, who is involved on their side, what has been sent already, and what the stated blocker is

## Workflow

### 1. Diagnose the stall before producing anything
Stalls have distinct shapes and each needs a different response:

| Symptom | Likely cause | Response |
|---------|-------------|----------|
| Champion has gone quiet | They lost internally, or lost interest | Re-engage a second thread. Do not chase the champion harder |
| "We need to align internally" | An unknown stakeholder is unconvinced | Find out who. This is a committee mapping failure |
| Endless technical questions | Technical evaluator not convinced, or an internal build advocate | Direct technical conversation, not more marketing material |
| Stuck in procurement | Process, not desire | Process help and executive escalation |
| "Revisit next quarter" | Losing to the status quo | The status quo battlecard, and a cost-of-delay case |

Diagnose first. Sending a case study to a deal stalled in procurement wastes everyone's time.

### 2. Build the mutual action plan
The single highest-leverage artifact in enterprise sales. A shared document, agreed with the buyer, working backwards from their required go-live date.

```
MUTUAL ACTION PLAN – <account> – target go-live <date>
Working backwards:
  <date>  Go live
  <date>  Contract signed              Owner: their procurement + our AE
  <date>  Legal review complete        Owner: their legal + our counsel
  <date>  Security review complete     Owner: their infosec + our security
  <date>  Business case approved       Owner: their champion + our AE
  <date>  Executive alignment meeting  Owner: both sponsors
  <date>  Technical validation done    Owner: their eng + our SE
  <date>  Pilot complete               Owner: their team + our CS
OPEN RISKS: <what could slip, and the mitigation>
NEXT REVIEW: <date>
```

Two things make it work: the buyer agrees to it out loud, and it works backwards from **their** date rather than your quarter end. A MAP built around your quarter is a forecast document, and buyers can tell.

### 3. Arm the champion
The champion is selling internally in rooms you are not in. Give them things that work without you present:

- **A one-page internal business case** in their company's language, with their numbers, that they can put their own name on
- **The three questions their CFO will ask, with answers.** They will be asked these and they should not be surprised
- **A short deck they can send**, that makes sense without narration
- **A reference customer** at their level, in their industry, prepared in advance
- **A written answer to the strongest objection**, acknowledging what is true before answering

Test everything with one question: could the champion forward this and have it land without explaining it?

### 4. The business case
Their metrics, their numbers, their finance team's format:
- Current-state cost, quantified with their inputs, not your benchmarks
- Expected change, stated conservatively with the assumptions visible
- Implementation cost, honestly, including their internal effort
- Payback period and the sensitivity around it
- The cost of doing nothing for another year

**Use their numbers.** A business case built from your benchmark data gets discounted the moment their finance team sees an unfamiliar assumption. Ask the champion for the inputs and build it with them.

### 5. Security, compliance, and procurement
Predictable, and it is expensive to be unprepared. Keep a ready kit:
- Completed standard questionnaires (SIG Lite, CAIQ, or the sector equivalent)
- Current certifications and audit reports, with expiry dates
- Architecture and data flow documents, including where data resides
- Subprocessor list, DPA template, standard contractual clauses
- Standard MSA with pre-approved fallback positions on the clauses that always get negotiated
- Named owner and a response SLA for questionnaires

Every week lost to an unprepared security response is a week the deal is exposed to a reorganization or a budget change.

### 6. RFPs
First decide whether to respond at all. Honest signals that you are column fodder: you did not know it was coming, the requirements match a competitor's feature list, no access to stakeholders is offered, and the timeline is short. If three of the four are true, decline politely and stay in the relationship. Declining well has won more deals than answering badly.

If you respond: answer their question rather than pasting your positioning, address the requirement in the first sentence of each answer, and use the response to introduce two or three criteria that favor you.

### 7. Feed the pattern back
When several deals stall at the same stage, that is a program finding, not a deal problem. Route it: a stall at business case means `messaging-hierarchy` did not translate value to a business outcome. A stall at technical validation means `battlecards` needs the internal-build card. A stall at "align internally" means `buying-committee-map` missed a role.

## Output
- Writes: the mutual action plan and business case into `workspace/accounts/plans/<account>.md`. Also writes the reusable kits into `workspace/program/deal-support/`
- Prints: the stall diagnosis, the MAP, the champion enablement checklist, and any pattern across deals

## Rules & quality bar
- **Diagnose before producing material**
- **The MAP works backwards from the buyer's date** and the buyer agrees to it
- **Business cases use their numbers.** Your benchmarks are a fallback, labeled as one
- **Champion material must survive being forwarded without you**
- **Never overclaim in a security questionnaire.** It is discovered in diligence and it ends deals
- **Decline unwinnable RFPs.** Politely, with the relationship intact
- **Pattern stalls route back to the upstream skill**

## Related skills
- Reads: `battlecards`, `positioning-narrative`, `buying-committee-map`, `account-research`
- Pairs with: `exec-engagement` (escalation), `sales-alignment` (the account plan)
- Feeds back into: `messaging-hierarchy`, `buying-committee-map`
