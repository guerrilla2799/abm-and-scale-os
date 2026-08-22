---
name: air-cover-ads
description: >-
  Use when the user says "ABM ads", "LinkedIn ads for target accounts", "paid air cover", "matched audiences", "thought leader ads", "creative brief for the campaign", "ads for the account list". Builds account-matched paid programs synchronized to the outbound phase, with exclusion audiences as a launch gate and an offer that matches the phase. Writes workspace/assets/ads/.
---

# Air Cover Ads

Paid media against a named account list. Done properly it lifts reply rates on the same accounts a human is working. Done as brand advertising with better targeting, it spends money and proves nothing.

## When to use
- A play needs air cover, which most T1 and T2 plays do
- "We are running LinkedIn ads and getting nothing from them"
- Before an outbound phase launches, since air cover should lead it
- An event or a launch needs account-level awareness

## Inputs
- Reads: `workspace/accounts/target-accounts.csv`, `workspace/accounts/suppression.csv`, `workspace/program/messaging.md`, `workspace/plays/<play>.md`, `workspace/program/stack.md`
- Needs from user: the budget, the flight dates, who can produce creative, the offer and who fulfils it, and confirmation the ad platform supports matched and excluded company lists

## Workflow

### 1. The three prerequisites, checked before design starts
Fail any of these and the program is advertising, not ABM:

1. **The audience is the named account list**, uploaded and matched. Check the match rate. Below 60% matched, the file needs cleaning before the campaign is worth running
2. **Exclusion audiences work and are uploaded.** Accounts in another program phase, current customers where the offer does not apply, open opportunities, competitors. Confirm the platform supports it and the file exports in the required format, **before** the creative is briefed
3. **The offer matches the phase.** Cold accounts get education and a value-add analysis. Accounts already in a live cadence can be offered the meeting. Serving a cold-start ad to an account a rep is mid-conversation with makes the company look like it does not know its own customers

### 2. Sequence air cover ahead of outbound
Start matched ads roughly two weeks before the cadence launches. The account arrives at the first email having seen the name. That two-week head start is where the measurable reply-rate lift comes from.

### 3. Build the creative brief
Use `templates/creative-brief-template.md`. The fields that matter most:

- **Objective**, stated as pipeline from the named list, not as impressions or leads
- **Audience**, with the firmographics, the titles, and the mindset. Include what they are skeptical of, not just what they want
- **Concepts**, each mapped to one rung of the messaging ladder. Two or three, never five
- **CTA per concept**, value-add over demo
- **Copy rules:** lead with the insight or the credibility stat, not the product. Primary text front-loaded before the platform truncation. Headline works standalone. The do-not-say list applies
- **Design rules:** mobile first, real imagery over generic stock, data visualization where it earns its place, captions on video, alt text everywhere
- **Reviewers in order**, ending with sales sign-off on ICP and messaging accuracy
- **The lean version.** Decide now which concepts and formats ship if you are behind on the date. That decision is far harder to make in launch week

### 4. Format mix
| Format | What it is for | Notes |
|--------|---------------|-------|
| Single image | Reach and frequency, the workhorse | Cheapest to iterate on |
| Thought leader ad | Credibility | Consistently outperforms company-page creative. Needs an executive's authorization and a real point of view. Make this the default, not the extra |
| Document or carousel | Explaining something with steps | High dwell time, expensive to produce |
| Short video | Attention and demonstration | Captions mandatory. Most feed views are muted |
| Conversation or message ad | Direct offer | Use sparingly. Burns goodwill at high frequency |

### 5. Set frequency and rotation
Account-matched audiences are small, so frequency climbs fast. Cap it, rotate creative every three to four weeks, and watch for fatigue in CTR decline rather than in impression count.

### 6. Instrument for the account-level question
The only measurement that proves air cover works: **do exposed accounts reply, meet, and convert at a higher rate than unexposed accounts on the same list?** Set up that comparison before launch. Hold out a control group if the list is large enough. Reporting CTR and cost per click instead is how ad budgets get cut in the next planning cycle.

Report split by concept and by hook variant, so the learning is usable in the cadence copy too.

### 7. Landing pages
Every value-add offer needs a page that delivers on it. One page per offer, matching the ad's language exactly. Personalization by account is the last optimization to add, not the first. A demo CTA on a cold audience converts at a small fraction of a value-add offer, which is the whole argument for the offer.

## Output
- Writes: `workspace/assets/ads/<campaign>-brief.md`, the copy variants, and the audience and suppression specification
- Prints: the prerequisite check results, the concept summary, the format and budget split, and the measurement plan

## Rules & quality bar
- **Exclusion audiences are a launch gate.** Confirmed technically possible before design, uploaded before launch
- **Match rate reported.** Below 60%, clean the file first
- **Air cover leads outbound by roughly two weeks**
- **Offer matches program phase.** No cold demo asks
- **Thought leader ads are the default format**, not a bonus
- **Exposed versus unexposed comparison instrumented before launch**
- **Never report impressions as a success metric.** Account reach of the target list, always
- **All copy runs through `writing-quality`.** Every visual gets a design review before it ships

## Related skills
- Reads: `play-designer`, `messaging-hierarchy`, `account-tiering`
- Pairs with: `outbound-cadence` (the human motion underneath), `field-and-events` (event promotion)
- Measured by: `abm-measurement`
