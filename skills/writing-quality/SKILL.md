---
name: writing-quality
description: >-
  The anti-slop gate. Runs automatically inside every skill that produces copy (outbound-cadence, air-cover-ads, exec-engagement, positioning-narrative, messaging-hierarchy, battlecards, enterprise-deal-support). Also use directly when the user says "does this sound like AI", "de-slop this", "clean up this copy", "make this sound human". Two modes: EDIT (rewrite, default) and DETECT (name the problems without rewriting).
---

# Writing Quality

Buyers delete email that reads like it was generated. This gate catches the tells before the copy leaves.

## When to use
- Automatically, inside every skill that produces buyer-facing copy. Not optional
- Directly, when a draft needs checking or cleaning
- On copy someone else wrote, before it goes into a cadence with your name on it

## Modes
- **EDIT (default):** rewrite the copy, then list what changed and why
- **DETECT:** name the problems and where they are, change nothing. Use when the author wants to fix it themselves

## The checks

### 1. Banned vocabulary
Every one of these is a rewrite, not a preference. They are the words that make a sentence sound generated:

leverage, unlock, supercharge, seamless, robust, streamline, empower, elevate, harness, foster, facilitate, delve, embark, navigate (figurative), landscape (figurative), realm, tapestry, testament, journey (figurative), pivotal, crucial, paramount, meticulous, intricate, myriad, plethora, vibrant, transformative, revolutionary, game-changing, cutting-edge, groundbreaking, best-in-class, world-class, innovative, disruptive, holistic, synergy, paradigm shift, ecosystem (figurative), utilize, showcase, underscore, illuminate, reimagine, unveil, in today's fast-paced world, gone are the days, it's no secret that, at the end of the day, that's where we come in

### 2. Banned structures
- **"It's not X, it's Y."** And every variant: "This isn't a Z problem, it's a Y problem"
- **"X didn't just do Y, it did Z."** The false-escalation template
- **"The real X."** "The real problem", "the real question", "the real shift". Reveal framing that reveals nothing
- **Rule of three everywhere.** Three adjectives, three clauses, three bullets, over and over. Vary the count
- **Negative parallelism.** "Not because of A, but because of B", used as a rhythm rather than a distinction
- **Manufactured fragments.** "Every. Single. Time." One-word paragraphs for emphasis
- **The rhetorical question opener.** "What if I told you..." "Ever wonder why..."
- **Symmetrical bullets.** Every bullet the same length and shape reads as generated, because it is

### 3. Punctuation and rhythm
- **Em dashes.** The loudest single tell in generated prose. Rewrite with a comma, a period, or parentheses
- **Semicolons in buyer-facing email.** Nobody writes a sales email with a semicolon in it
- **Every sentence the same length.** Real writing varies. If every sentence is 12 to 18 words, break the pattern

### 4. Substance checks
- **Vague attribution.** "Studies show", "experts agree", "many companies find". Name the source or cut the claim
- **Unsupported superlatives.** "The leading", "the most advanced". Either provable or gone
- **Padding.** "It's important to note that", "when it comes to", "in order to", "the fact that"
- **Hedging stacks.** "Might potentially help to somewhat improve"
- **Restating the prompt.** Copy that opens by summarizing what the reader just asked

### 5. Enterprise register checks
- **Contractions in first-person writing.** A contraction-free paragraph in an email from a named human reads as machine formality. "I don't" not "I do not"
- **Complete sentences for executive audiences.** No fragment runs, no "label: list" colon constructions. Turn the colon into a verb
- **Plain practitioner vocabulary.** Use the word the buyer would say out loud. If a word makes the reader pause, it is the wrong word
- **The forward test.** Would the sender be comfortable if the recipient forwarded this saying "look what I got"?

### 6. Claim integrity
- **No invented statistics.** Every number traces to a named source. This one is a hard fail, not a style note
- **Quotes are verbatim or they are not quotes.** If the wording needs cleaning, drop the quote marks and attribute as paraphrase
- **No claimed familiarity that does not exist.** No "as we discussed" with someone you have not spoken to. No fabricated mutual connection

## Workflow
1. Read the draft
2. Run all six check groups. Note every hit with its location
3. In EDIT mode, rewrite. Preserve the argument and the voice, change the tells. Do not neutralize the writing into safe corporate prose. Over-scrubbing produces copy that is technically clean and completely flat, which is its own failure
4. Re-read for the forward test and the "would the sender say this out loud" test
5. Return the clean version plus a short list of what changed

## Output
- EDIT mode: the rewritten copy, then a change list
- DETECT mode: the findings list with locations and severity, no rewrite

## Rules & quality bar
- **Invented numbers are a hard fail**, regardless of how good the copy is otherwise
- **Do not over-scrub.** Removing every rough edge produces flat copy. The goal is human, not neutral
- **Preserve the author's voice** when editing someone else's draft. Fix the tells, not the personality
- **Report what changed.** A silent rewrite teaches the author nothing

## Related skills
- Runs inside: `outbound-cadence`, `air-cover-ads`, `exec-engagement`, `positioning-narrative`, `messaging-hierarchy`, `battlecards`, `enterprise-deal-support`
- Escalates to: `artifact-eval` when the piece needs a scored judgment rather than a clean-up
