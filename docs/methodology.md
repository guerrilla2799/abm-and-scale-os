# Methodology

The operating model behind the skills. Read this once and the rest of the repo stops looking like a pile of markdown.

---

## 1. ABM is an account selection problem wearing a campaign costume

Every failed ABM program I have seen failed at the list, not at the creative. The list was built from a saved CRM view nobody had pruned in two years, or from a firmographic filter that matched 4,000 companies when the team could work 150, or from whoever the AEs happened to name in a meeting.

So the front of this system is heavier than the back. Four of the twenty-three skills exist purely to produce a defensible target account list, and the orchestrator will not let you build plays until that list exists.

The test for a finished list: **a rep can look at any account on it and say why it is on there in one sentence, and a different rep would give the same sentence.**

---

## 2. Fit and Intent are different axes and must be scored separately

A large, perfect-profile account with no reason to move this quarter is not the same as a mid-size account whose new CIO started six weeks ago. Collapsing them into one "score" destroys the information you needed.

- **Fit** is structural. Industry, size, revenue band, geography, business model, tech stack, ownership. It changes slowly.
- **Intent** is temporal. Funding, leadership change, hiring velocity, competitive contract expiry, public initiative, product usage. It decays.

Composite equals Fit plus Intent, and the tier comes off the composite. But the two component scores stay visible, because they route to different plays. High Fit and low Intent is a nurture and signal-watch account. Low Fit and high Intent is usually a distraction that will waste a quarter.

**Calibrate thresholds to your list, not to a textbook.** If the maximum composite anyone in your list scores is 7 out of 10, a "T1 equals 8 or higher" rule produces an empty Tier 1 and a program that never starts. Score the list first, look at the distribution, then set the cut lines so Tier 1 is a number of accounts your team can genuinely work. That is usually 20 to 50 accounts per rep for 1:1, not 200.

---

## 3. Tier is a budget decision, not a compliment

Tiering exists so that finite, expensive effort lands where it converts. The tiers in this system are defined by what an account *gets*, not by how much you like it:

| Tier | Model | What the account gets | Rough capacity |
|------|-------|----------------------|----------------|
| T1 | 1:1 | Custom research dossier, named exec sponsor, bespoke asset or offer, personal outbound from the account owner, event invitation, air cover | 20 to 50 per rep |
| T2 | 1:few | Segment-level research, segment-specific cadence, segment-matched ads, group offers and webinars | 150 to 400 per rep |
| T3 | 1:many | Programmatic nurture, always-on ads, inbound routing when they raise a hand | Everything else that fits ICP |

If your T1 treatment and your T2 treatment look the same, you do not have tiers. You have a list with colors on it.

---

## 4. Multi-threading is the mechanic, not a metric

Enterprise deals die single-threaded. The champion leaves, the budget moves, the project gets reprioritized, and the deal was only ever one person deep.

Concrete rules the skills enforce:

- **A contact target per account, per tier.** Three to five named stakeholders for T1, two to three for T2. Not "as many as we can find."
- **Role coverage, not headcount.** One economic buyer, one champion, one technical evaluator, one end-user voice beats four people with the same title.
- **New stakeholders as the unit of progress.** In an expansion motion the primary success metric is net-new engaged stakeholders per account, not replies.
- **Know your gatekeepers.** In an installed-base program, the existing champion is often the person most likely to shut down a parallel conversation. See `whitespace-expansion`.

---

## 5. Say things in the right order

Enterprise buyers do not want your feature list, and they especially do not want it first. The messaging ladder that works for most enterprise programs, from a real one:

1. **Market and planning.** How big is the thing you are trying to size, and can you defend your plan with data?
2. **Insight and relationships.** Who else is in this market, who is winning, who matters?
3. **Competitive and benchmark.** Where do you stand against them?
4. **Execution and leads.** Here are the specific opportunities to act on.

Almost every product marketing team builds the deck in reverse order, because execution-level value is easiest to demo. The single most valuable hour in a messaging project is the one where a frontline seller tells you what order their buyers will actually accept. `messaging-hierarchy` is built around forcing that hour to happen.

---

## 6. Air cover is only air cover if it is synchronized

Paid social for an ABM program is not brand advertising with better targeting. It works when three things are true:

- The ad audience is the same named account list the humans are working, uploaded and matched.
- The accounts already in a different phase of the program are **suppressed** from the audience, so a live outbound account is not also being served a cold-start ad.
- The offer matches the phase. Early-phase air cover offers education and a value-add analysis. It does not offer a demo, because nobody in your target list wants a demo yet.

The measurement follows from that: marketing owns engagement, sales owns conversion, and the shared metric is qualified pipeline from the named list.

---

## 7. Value-add offers beat meeting requests

"Book a demo" asks a stranger for thirty minutes and offers a product pitch. A value-add offer asks for the same thirty minutes and offers them something they can use whether or not they buy: a market sizing snapshot for their segment, a benchmark against their peer set, a competitive analysis on one product line, a data audit.

Three properties make one work:
1. **It is specific to them.** Their trade, their region, their peer set, their category.
2. **It is genuinely useful unpacked from your product.** If it only makes sense as a product tour, it is a demo with a hat on.
3. **It is bounded.** Someone must be able to fulfil it in under two hours, or sales will stop offering it by week three.

The failure mode is giving away the whole product for free. Decide in advance where the line sits, with whoever owns product, before the offer ships.

---

## 8. The handoff is a definition problem

The most common source of sales and marketing conflict in ABM is not lead quality. It is that "engaged account" was never defined in writing, so marketing counts an account as delivered and sales does not.

`sales-alignment` forces four written definitions before a program launches:
- What counts as an **engaged account** (a numeric threshold, not a feeling)
- What sales commits to do with one, and **in what timeframe**
- What happens when they do not
- Who owns the account record between the two functions

---

## 9. Measure the account, not the lead

Lead-level metrics mislead in ABM because the unit of value is the account. The metrics that survive contact with a board:

- **Coverage.** What share of the target list has an engaged stakeholder, and how many stakeholders deep.
- **Account engagement score.** A weighted composite that moves when the *right* people at the account do the *right* things.
- **Progression.** How many accounts moved a stage this period.
- **Pipeline from list.** Qualified pipeline created inside the named target list, versus outside it.
- **Program efficiency.** Cost per engaged account and per opportunity, against the same numbers for non-ABM demand.

And the metrics that are lies at the account level: impressions, MQLs, form fills, cost per click, "influenced pipeline" with no attribution rule written down. `abm-measurement` has the full list and what to replace each with.

---

## 10. Ninety days, one objective

Every program in this system runs in ninety-day sprints with one primary objective, explicit success gates, and a kill criterion set before launch instead of argued about after. Days 1 to 30 build the foundation, 31 to 60 validate in market, 61 to 90 concentrate on what worked. Nothing gets planned more than one sprint ahead, because the sprint one data changes the sprint two plan every single time.

---

## Influences and credits

- **April Dunford**, *Obviously Awesome* – the five-step positioning sequence used in `positioning-narrative`, including the insistence on competitive alternatives before differentiators.
- **First Round Capital's PMF Method** – the product-market-fit level model used to decide whether a company is ready for an ABM program at all.
- **ITSMA / Momentum ITSMA** – the original 1:1, 1:few, 1:many tiering vocabulary.
- **The Challenger Sale**, Dixon and Adamson – commercial insight framing behind the messaging ladder.
- **MEDDICC** – the qualification vocabulary behind the buying committee roles.
- **Everyone who has ever told a marketer their sequence was too long.** The frontline validation loop in `messaging-hierarchy` exists because of them.

Where a framework is borrowed it is named. Where a rule comes from a program that actually ran, it is in [field-notes.md](field-notes.md) with the identifying detail removed.
