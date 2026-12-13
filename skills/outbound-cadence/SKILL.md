---
name: outbound-cadence
description: >-
  Use when the user says "write the cadence", "build the sequence", "outbound emails", "draft the emails", "sequence for these accounts", "step 1 cadence", "cold outreach for ABM". Builds multi-channel cadences by segment with a call task and a social task behind every email, call talking points written alongside the copy, and a review by the person whose name is on the send. Writes workspace/assets/cadences/.
---

# Outbound Cadence

Write the sequence that goes into the sequencer: segment-specific, multi-channel, in the messaging ladder's order, and reviewed by the human whose name is on it.

## When to use
- A play requires outbound (most do)
- Reply rates are poor and the copy is suspected
- A new segment needs its own cadence
- Cadences exist but are email-only

## Inputs
- Reads: `workspace/program/messaging.md` (the ladder and the do-not-say list), `workspace/program/positioning.md`, `workspace/program/buying-committee.md`, `workspace/plays/<play>.md`, `workspace/accounts/dossiers/` for T1
- Needs from user: which segment and which step, the sender (the actual person), the merge fields available in the sequencer, the assets that exist, and the CTA that has been agreed

### If a required input is missing
Stop before writing anything if one of these is missing, and name the skill that produces it:

| Missing | Run first |
|---------|-----------|
| `workspace/program/messaging.md` | `messaging-hierarchy` |
| `workspace/program/positioning.md` | `positioning-narrative` |
| `workspace/program/buying-committee.md` | `buying-committee-map` |
| `workspace/plays/<play>.md` | `play-designer` |

If T1 accounts in the play have no dossier in `workspace/accounts/dossiers/`, name those accounts and point to `account-research`. Write the steps that need no account-level detail, and mark each T1 personalization slot as blocked on research instead of filling it.

## Workflow

### 1. Confirm the segment and the step before writing a word
- **Which segment?** Segments in an ABM program are usually defined by relationship state, not by firmographics. A typical installed-base program has three: never used the product, uses one product but not the relevant one, uses it in a limited way
- **Which step?** Step 1 asks for the meeting directly. Step 2 runs to non-responders with a value-add offer instead. They are different cadences with different tones
- **How many touches over how many days?** Four to six emails over 10 to 15 days is a typical enterprise step 1

### 2. Inventory the assets first
List every asset available, by filename, and what claim each one proves. Pull real numbers and language from them. **Never invent a statistic.** If a claim needs proof and no asset exists, either the claim comes out or the asset goes on the content brief list with an owner.

Check that every asset is actually usable: a video on a personal Loom link is not a usable asset in a customer-facing email, and finding that out at launch costs a week.

### 3. Write to the ladder, not to the product
The order comes from `messaging.md`. The first email addresses the top of the ladder, not the most differentiated feature.

**Email structure that works for enterprise:**
- **Opener:** a pain, an insight, or a question relevant to this person's job. Not who you are
- **Bridge:** one or two sentences connecting the pain to what you do
- **Body:** two or three specifics, written as outcomes rather than features
- **CTA:** something concrete. Offer to pull real data for their specific market, segment, or region. Never a generic "book a demo"

**Length and tone:** five to eight sentences. Conversational, one to one, written as though the sender typed it themselves. Not a templated marketing email with a hook, a transition, and three bullets. The test: would the sender be comfortable if the recipient forwarded it to a colleague saying "this person emailed me"?

### 4. Write the call talking points at the same time, in the same file
Not later. Not by someone else.

A cadence with only the emails written is a single-channel cadence that will report as an email program with a poor reply rate, because the calls either do not happen or happen badly. Each call step gets three or four talking points tied to that email's angle, one question to open with, and one thing to leave behind on a voicemail.

### 5. Write the social step
LinkedIn connection request on day one, no message attached (accept rates are higher without one). A later step can carry a short message referencing something specific and public about them. Never a pitch in a connection request.

### 6. Apply the segment-specific rules
For expansion cadences, both rules from `whitespace-expansion` apply and go at the top of the file so the copywriter cannot miss them:
- Reference the company relationship, **never the individual champion**
- Treat the contact as brand new. No migration language, no version comparison

### 7. Set up the merge fields honestly
List the fields available and use only those. A cadence written against a merge field that does not exist ships with `{{first_name}}` visible in the subject line, and everyone remembers it. Where personalization is needed beyond merge fields, mark the bracketed insert explicitly and note whose job it is to fill.

### 8. Human review by the sender
The person whose name is on the email reads it and edits it before it goes live. Not their manager. Not marketing. Them. If the sender would not say it out loud, it does not send.

### 9. Quality gate
Every email runs through `writing-quality` before it leaves. Then check against the do-not-say list.

## Output
- Writes: `workspace/assets/cadences/<segment>-step-<n>.md` from `templates/cadence-template.md`, with every step (email, call, social), the talking points, the assets per step, and the merge fields
- Prints: the cadence at a glance (day, channel, angle, asset), the assets that do not yet exist, and the review checklist

## Rules & quality bar
- **A call task and a social task behind every email step.** Talking points written in the same document
- **Never invent a statistic.** Every number traces to a named asset
- **No generic demo CTA.** The offer is something specific and useful
- **The sender reviews and edits before launch.** Non-negotiable
- **Expansion cadences never name an individual champion**
- **Five to eight sentences.** Marketing-shaped emails from a personal sender read as automated and get filtered by humans, not just by spam filters
- **`writing-quality` runs on every email**

## Related skills
- Reads: `messaging-hierarchy`, `play-designer`, `whitespace-expansion`, `account-research`
- Hands off to: `sales-alignment` (rep enablement), `abm-measurement` (per-step reporting)
- Gated by: `writing-quality`, optionally `artifact-eval`
