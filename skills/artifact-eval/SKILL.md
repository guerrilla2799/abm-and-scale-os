---
name: artifact-eval
description: >-
  Use when a written artifact needs a scored judgment rather than a clean-up, or when the user says "score this", "is this good enough", "evaluate this cadence", "review this messaging doc", "grade this before it goes out". Scores an artifact against a type-specific rubric, returns PASS, REVISE, or FAIL with named weaknesses, then revises and re-scores until it passes. Generation and judgment stay in separate passes.
---

# Artifact Eval

A scored gate for the artifacts that matter. `writing-quality` catches the tells. This decides whether the thing is good enough to ship.

## When to use
- Before a cadence, a positioning doc, a creative brief, or a business case goes to a client or a prospect
- When two drafts need comparing
- When something failed in market and needs diagnosing rather than rewriting

## Inputs
- The artifact, its type, and its intended audience
- Reads: the relevant program files, so the artifact is judged against this program rather than against a generic standard

## Workflow

### 1. Judge before you revise, and keep them separate
The generator never scores its own work in the same pass. Read the artifact fresh, score it, and only then revise. Scoring while holding the intent to defend produces inflated scores every time.

### 2. Run the gates first
Any gate failure is an automatic FAIL regardless of the scores:

| Gate | Fails if |
|------|----------|
| Claim integrity | Any number, customer, or capability that cannot be traced to a source |
| Named-individual rule | Names an existing champion in expansion outreach, or claims a relationship that does not exist |
| Do-not-say list | Contains anything from the program's do-not-say list |
| Writing quality | Any hard fail from `writing-quality` |
| Legal and compliance | Anything the program's constraints prohibit |

### 3. Score the dimensions

**For outbound copy** (email, sequence step, LinkedIn message):
| Dimension | Weight | Full marks |
|-----------|--------|-----------|
| Relevance to this recipient | 25 | Opens with something true about their job or their company, not about you |
| Ladder order | 20 | Leads at the right rung of the messaging ladder for this segment |
| Specificity | 20 | Concrete, named, and checkable. No generic value claims |
| CTA quality | 15 | A specific, useful, low-friction ask. Not a demo request |
| Human register | 10 | Reads as typed by the sender. Passes the forward test |
| Length and structure | 10 | Five to eight sentences, no bullet-heavy marketing shape |

**For a strategy document** (positioning, messaging, ICP, program charter):
| Dimension | Weight | Full marks |
|-----------|--------|-----------|
| Evidence | 25 | Claims are sourced and confidence is labeled |
| Decision usefulness | 25 | A reader can act differently tomorrow because of it |
| Specificity | 20 | No statement that would be true of any company in the category |
| Internal consistency | 15 | Sections do not contradict each other |
| Completeness against the method | 15 | Every required step is present and in order |

**For a creative brief or a play brief:**
| Dimension | Weight | Full marks |
|-----------|--------|-----------|
| Objective clarity | 20 | One objective, tied to the charter, with a number |
| Audience definition | 20 | Specific enough to build an audience from |
| Measurability | 20 | Success threshold and kill rule, both numeric and dated |
| Asset and owner clarity | 20 | Every asset has an owner and a date |
| Constraint honesty | 20 | The lean version, the dependencies, and the risks are named |

### 4. Verdict
- **PASS, 85 or above** with no gate failures. Ship it
- **REVISE, 60 to 84.** Named weaknesses, dimension by dimension, with what would raise each score
- **FAIL, below 60, or any gate failure.** Say whether to rewrite from scratch or fix the specific failure

### 5. Revise surgically
Fix the named weaknesses. Do not rewrite what already scored well. Wholesale rewriting on a REVISE loses whatever was working and frequently scores lower on the second pass.

### 6. Re-score in a fresh pass
Score the revision as though seeing it for the first time. Loop until PASS or until two consecutive revisions fail to raise the score, which means the problem is upstream. Route it: a cadence that cannot pass on relevance usually has a list problem, not a copy problem.

### 7. Log every cycle
Including the failed ones. The failed cycles are the trend data. Record artifact type, date, score, verdict, and what changed. Over a quarter the log shows which dimension consistently scores lowest, and that is where the real fix belongs.

## Output
- The verdict with per-dimension scores and the gate results
- On REVISE or FAIL, the named weaknesses with what would raise each
- On a revision, the revised artifact plus the new score
- A log line in `workspace/measurement/eval-log.md`

## Rules & quality bar
- **Judgment and generation never share a pass**
- **Gate failures override scores.** A beautifully written email with an invented statistic is a FAIL
- **Score against this program's documents**, not against a generic standard
- **Surgical revision.** Fix what was named
- **Two flat revisions means the problem is upstream.** Say which skill to re-run
- **Log every cycle**, including failures

## Related skills
- Runs after: `writing-quality`
- Judges output from: `outbound-cadence`, `air-cover-ads`, `positioning-narrative`, `messaging-hierarchy`, `play-designer`, `enterprise-deal-support`
- Routes failures back to: whichever upstream skill owns the weakness
