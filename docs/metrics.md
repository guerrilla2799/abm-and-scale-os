# Metrics

What to measure in an ABM program, what to stop measuring, and the benchmarks to argue from.

---

## About the numbers

Performance ranges, such as reply rates, click-through rates, conversion rates, and event attendance, are practitioner ranges from ABM programs the author, Brandon Redlinger, ran between 2016 and 2026. They are not external research. Use them to diagnose a program in its first weeks, then replace them with your own baseline once you have 30 to 60 days of data.

Operating thresholds work differently. The 10% research spot check, the 70% field fill floor, the 60% audience match floor, and the 10% ownership-error stop rule don't change with your baseline. If your data misses one, stop and fix the data before you use it.

---

## The account engagement score

The core metric. A weighted composite that moves when the right people at an account do the right things. Points accrue on a rolling 90-day window and decay out of it.

| Activity | Points | Notes |
|----------|--------|-------|
| Ad impression served to the account | 0 | Free. Never scores |
| Ad click | 1 | Capped at 3 per account per period |
| Website visit (non-target persona) | 1 | Capped at 5 |
| Website visit (target persona, identified) | 3 | |
| Pricing or product page visit | 5 | |
| Content download | 5 | |
| Email reply (any) | 8 | |
| Webinar or event attendance | 10 | |
| Meeting held with a non-decision-maker | 15 | |
| New stakeholder engaged (first activity from a new person) | 15 | The multi-threading multiplier |
| Meeting held with an economic buyer or champion | 25 | |
| Executive-to-executive interaction | 25 | |
| Value-add offer fulfilled | 20 | |

**Thresholds:**

| Band | Score | Meaning | Action |
|------|-------|---------|--------|
| Cold | 0 to 9 | No meaningful contact | Air cover and signal watch |
| Warm | 10 to 29 | Something is happening | Increase outbound intensity, add a thread |
| **Engaged** | **30 to 59** | **Handoff threshold** | **Sales commits to an account plan within 5 business days** |
| Hot | 60+ | Multi-threaded and active | Exec engagement, mutual action plan |

Tune the weights to your motion, but tune them **once, in writing, with sales in the room**, then leave them alone for a full quarter. A scoring model changed mid-quarter cannot be trended.

---

## Program-level metrics

### Coverage
- **Account coverage:** share of the target list with at least one engaged stakeholder. Healthy: 60%+ of T1 by end of a 90-day sprint.
- **Thread depth:** average engaged stakeholders per engaged account. Healthy: 3+ for T1, 2+ for T2.
- **Role coverage:** share of T1 accounts with an identified and engaged economic buyer. This is the number that predicts close rate.

### Progression
- **Accounts moved a stage this period**, by tier.
- **Time in stage**, by tier. Rising time-in-stage is the earliest warning that the messaging or the list is wrong.
- **New stakeholders engaged this period.** In an expansion program this is the primary metric, not replies.

### Pipeline
- **Qualified pipeline created inside the named list**, versus outside it. The comparison is the argument.
- **Pipeline coverage:** 3 to 4x the quarterly target for the segment.
- **Win rate, list versus non-list.** If ABM accounts do not win at a higher rate, either the list or the play is wrong.
- **ACV, list versus non-list.** ABM should show up here before it shows up in win rate.
- **Sales cycle length, list versus non-list.** Multi-threaded accounts close faster. If yours do not, check thread depth.

### Efficiency
- **Cost per engaged account.** All-in program cost divided by engaged accounts.
- **Cost per opportunity, list versus non-list.**
- **Enrichment cost per qualified account.** Catches list-building waste early.

---

## Channel benchmarks

Use these ranges to diagnose a program. Results vary by segment, geography, and category maturity, so set targets from your own baseline. [About the numbers](metrics.md#about-the-numbers) explains where the ranges come from.

### Outbound, enterprise, named account list

| Metric | Healthy | Below this means |
|--------|---------|-----------------|
| Open rate (where measurable) | 40 to 60% | Deliverability or subject line problem. Check deliverability first |
| Reply rate, cold enterprise | 2 to 5% | Below 1.5% is a messaging or list problem, in that order |
| Reply rate, warm or installed base | 8 to 15% | Below 5% suggests the relationship framing is wrong |
| Positive reply share | 25 to 40% of replies | Below 20% means you are provoking, not persuading |
| Meeting held from positive reply | 60%+ | Below 40% is a scheduling or qualification failure, not a marketing one |
| Connect rate on calls behind email | 8 to 15% | |
| LinkedIn connection accept, targeted | 30 to 50% | |

### Paid air cover, LinkedIn, matched account list

| Metric | Healthy | Notes |
|--------|---------|-------|
| CTR, single image | 0.40 to 0.80% | Above 1% usually means the audience is too broad, not that the ad is great |
| CTR, thought leader ad | 0.80 to 1.50% | Consistently outperforms company-page creative |
| Cost per click, US enterprise | $12 to $25 | $30+ means audience under 20k or too much competition |
| Landing page conversion, value-add offer | 8 to 20% | A demo CTA on a cold audience converts at 1 to 3%. That is the argument for value-add offers |
| Account reach of target list | 40%+ in 30 days | Below 25%, your matched audience is too small to be worth running |

### Events and field

| Metric | Healthy |
|--------|---------|
| Executive dinner: invite to attend | 15 to 25% of a well-targeted list |
| Executive dinner: attend to next meeting | 40 to 60% |
| Trade show: booth scans that are ICP | 20 to 35% |
| Trade show: scans to qualified meeting | 3 to 8% |
| Pre-booked meetings as share of event pipeline | 60%+ |

That last one is the important one. Event pipeline comes from meetings you booked before you got on the plane. See `field-and-events`.

---

## Metrics to stop reporting

| Metric | Why it misleads at the account level | Report instead |
|--------|-------------------------------------|----------------|
| Impressions | Buys nothing, proves nothing | Account reach of the target list |
| MQLs | Person-level unit in an account-level program | Engaged accounts |
| Form fills | Counts the wrong action from the wrong people | Engaged accounts with a target-persona action |
| Cost per lead | Optimizes toward the cheapest, least qualified audience | Cost per engaged account |
| Click-through rate alone | A great CTR on the wrong accounts is worse than a poor one on the right accounts | CTR filtered to matched target accounts |
| "Influenced pipeline" with no rule | An unfalsifiable number that erodes trust the first time it is questioned | Influenced pipeline with a written attribution rule, reported next to sourced pipeline |
| Email opens as a success metric | Privacy proxies have made this noise | Replies and meetings |

If a metric cannot change a decision, it does not belong on the scorecard.

---

## Attribution, stated plainly

ABM attribution arguments are unwinnable if you try to win them with software. Win them with a written rule agreed in advance:

- **Sourced:** the first touch on the account came from the program, and the account was on the target list before the touch. Marketing claims it.
- **Influenced:** the account had at least N scored engagements from the program before the opportunity was created. Marketing reports it separately and never adds it to sourced.
- **Accelerated:** the opportunity existed, then received a program touch, then moved stage faster than the segment median. Reported as a stage-velocity claim, not a revenue claim.

Write N down. Report the three numbers separately, always, including the quarters where they look bad. The credibility from reporting a bad quarter honestly is worth more than any single good number.

---

## The scorecard

One page, weekly, same shape every week. The numbers in this example are illustrative:

```
TARGET LIST      T1: 42   T2: 180   T3: 1,240
COVERAGE         T1 engaged: 24 (57%)  |  avg threads: 2.8  |  econ buyer engaged: 11 (26%)
MOVEMENT         Accounts advanced: 6  |  New stakeholders: 19  |  New engaged accts: 4
PIPELINE         Qualified pipeline from list: $1.2M  |  Coverage: 3.1x  |  Opps created: 3
PLAYS            Live: 4  |  Above threshold: 2  |  At kill date: 1 (whitespace-BU, decision needed)
SPEND            $18.4k QTD  |  Cost per engaged account: $767  |  vs non-ABM CPO: -22%
RISK             11 T1 accounts still zero-touch. Named list attached.
```

Bring the risk line every week. The program stays credible because you flag the problem before someone else finds it.
