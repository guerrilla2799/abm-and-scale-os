---
name: whitespace-expansion
description: >-
  Use when the user says "expansion", "land and expand", "cross-sell", "upsell", "white space", "sell into the installed base", "new business unit", "we should sell more to existing customers". Builds the installed-base motion: segmenting customers by product and business-unit state, finding untouched stakeholders, and running expansion outreach without tripping the existing champion. Writes workspace/program/whitespace.md.
---

# Whitespace Expansion

Turn the customer base into a target list. It is usually the highest-return, lowest-run motion in B2B, because the logo, the security review, the procurement paperwork, and the proof point are already in place.

## When to use
- Net revenue retention is the priority, or new-logo acquisition is expensive
- A multi-product company where most accounts own one product
- Large accounts with divisions, regions, or business units that do not use you
- "We have 300 customers and no idea where the room to grow is"

## Inputs
- Reads: `workspace/program/charter.md`, `workspace/program/icp.md`, `workspace/program/buying-committee.md`
- Needs from user: the customer list with product ownership per account, usage or seat data if available, org structure at the largest accounts, renewal dates, health or churn-risk flags, and the CS team's view of which accounts are safe to approach

## Workflow

### 1. Segment the installed base by state, not by size
Whitespace has three distinct shapes and they need different messaging:

| Segment | State | Lead with |
|---------|-------|-----------|
| **New business unit** | A division, region, or subsidiary with no usage at all | The product from scratch, as if brand new |
| **Product whitespace** | Owns product A, fits product B | The workflow that spans both, not product B's features |
| **Depth or seat expansion** | Owns the right product, under-deployed | Adoption and the outcome they are missing |

Add a fourth if relevant: **integration or platform expansion**, where they consume you through an API or a partner and have never used the platform.

### 2. The two rules that make or break new-business-unit outreach
Both learned expensively:

**Treat the new contact as completely new.** They have not heard of you. Comparing your current product to the legacy version their colleague in another division uses only confuses someone who has never seen either. No migration language, no version framing, no assumed familiarity.

**Never name the existing champion.** They are frequently a gatekeeper. A parallel conversation in another business unit can read to them as a threat to their scope or budget, and the fastest way to end your conversation is for your email to be forwarded to them with a discouraging note attached. Reference the company relationship instead: "your company already works with us in another part of the business." Almost the same credibility, no traceable individual.

Write both rules into the cadence brief so they survive the handoff to whoever writes the copy.

### 3. Build the whitespace matrix
Accounts down, products or business units across. Cells: owned, in pilot, evaluated and declined with reason, never approached. The never-approached cells are the target list.

This step is usually blocked on data quality rather than analysis. If product ownership is wrong more than 10% of the time, stop and fix the data. Pitching a product to somebody who already owns it costs the relationship, and it is a very hard error to recover from with a customer.

### 4. Find the untouched stakeholders
The list is people who have never been in a conversation with you, not the people already in the CRM. Source them the same way you source net-new contacts, cap at 3 per business unit at director level and above, and check every one against the existing-contact list before it goes into a cadence.

### 5. Align with CS and the account team before anything sends
Non-negotiable. For every account on the list, confirm: is it healthy, is a renewal or escalation in flight, is the account team already working the same expansion, and does CS object. An expansion cadence into an account in an active escalation is a self-inflicted wound.

Record the CS sign-off per account. If sign-off cannot be obtained at scale, the program is not ready and the fix is `sales-alignment`, not more emails.

### 6. Choose the proof point carefully
The best proof point for an expansion account is the account itself, used carefully. "Teams in your company have been doing X" is powerful and it is also the sentence that most often crosses the do-not-name line. Keep it at company level, keep it non-specific about the individual, and get the account team to read it before it sends.

### 7. Set the metric
The primary metric for expansion is **net-new engaged stakeholders per account**, not reply rate. Reply rate is a secondary. An account that goes from one known contact to four is progressing even if the fourth has not replied yet.

## Output
- Writes: `workspace/program/whitespace.md` with the segmentation, the matrix summary, and the rules. Also writes the target rows into `workspace/accounts/target-accounts.csv` flagged as expansion
- Prints: whitespace by segment with account counts, the data quality verdict, the CS sign-off status, and the accounts blocked and why

## Rules & quality bar
- **Never name the existing champion.** Company-level reference only
- **Treat the new contact as brand new.** No migration or version framing
- **CS sign-off per account before send.** No exceptions
- **Fix the ownership data before pitching.** Above a 10% error rate, stop
- **Cap contacts per business unit.** Three, director and above
- **Metric is new engaged stakeholders**, reported per account

## Related skills
- Reads: `buying-committee-map` (the gatekeeper rules), `account-tiering`
- Hands off to: `outbound-cadence` (segment-specific cadences), `sales-alignment` (CS and AM coordination)
- See also: `docs/plays-library.md` plays 7 through 10, `docs/field-notes.md` note 1
