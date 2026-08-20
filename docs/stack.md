# The stack

The skills are written against a specific reference stack so they are runnable without translation. Every layer has documented substitutes, and every layer has a no-budget path, because most teams running ABM for the first time are doing it without a platform purchase.

---

## Layers

### 1. Account and contact data

| | |
|---|---|
| **Reference** | Clay, as the orchestration layer over multiple providers |
| **Swaps** | Apollo (cheap, broad, weaker firmographics), ZoomInfo (strong US firmographics, expensive, contract-locked), Ocean.io (lookalike sourcing), LinkedIn Sales Navigator (best for people, worst for export), Crunchbase and PitchBook (funding and ownership) |
| **No budget** | Sales Navigator lists exported by hand plus public company sites. Slow, works fine for 100 accounts |
| **What the skills need from this layer** | Domain, company name, industry, employee count, revenue band, HQ country, funding stage, ownership type |

A note on waterfalls: enrichment is cheapest when you run providers in sequence and stop at the first hit, not in parallel. Order providers by cost ascending and coverage descending for your geography. For EU contact data, put the EU-strong providers first or you pay twice for the same miss.

### 2. Signals and intent

| | |
|---|---|
| **Reference** | Predictleads (funding, hiring, tech adoption, news), UserGems or Champify (job changes into and out of your customer base) |
| **Swaps** | 6sense or Demandbase (third-party intent plus account identification, real money), Bombora (topic intent), G2 Buyer Intent (category-specific, high signal for software), Common Room (community and social signals) |
| **No budget** | Google Alerts on the named account list, LinkedIn company page follows, a weekly manual sweep of the T1 list, SEC and press-release feeds for public companies |
| **What the skills need** | A trigger type, a date, and a source URL. That is it. `signal-engine` does the rest |

Third-party intent is the layer most often bought first and used least. Buy it after you have a working play that a signal can fire, not before.

### 3. CRM

| | |
|---|---|
| **Reference** | HubSpot or Salesforce |
| **Swaps** | Pipedrive, Attio, Close |
| **No budget** | A spreadsheet with a stable account ID column. Genuinely viable up to a few hundred accounts |
| **What the skills need** | A durable account ID, a tier field, an owner field, a stage field, and the ability to export |

The account ID is the join key for the entire system. Pick it once, never regenerate it, and make sure your enrichment tool and your CRM agree on it.

### 4. Sequencer

| | |
|---|---|
| **Reference** | Salesloft or Outreach |
| **Swaps** | Apollo sequences, HubSpot Sequences, Smartlead or Instantly (higher volume, lower deliverability ceiling), Lemlist |
| **No budget** | Gmail plus a shared tracker plus discipline. Caps out fast but proves the messaging |
| **What the skills need** | Multi-step, multi-channel steps (email, call task, social task), merge fields, reply detection, and per-step reporting |

For ABM the sequencer must support a **call task and a social task behind every email**, not email-only. If it cannot, the cadence design in `outbound-cadence` degrades to a drip and the numbers go with it.

### 5. Marketing automation and nurture

| | |
|---|---|
| **Reference** | HubSpot, Marketo, or Pardot |
| **Swaps** | Customer.io, Braze, ActiveCampaign |
| **No budget** | A monthly, manually sent segment email |
| **What the skills need** | Suppression by account, list sync from CRM, and engagement data flowing back |

### 6. Paid air cover

| | |
|---|---|
| **Reference** | LinkedIn Campaign Manager, using matched company lists plus Thought Leader Ads |
| **Swaps** | Meta (works better than people expect for SMB-adjacent B2B), StackAdapt or programmatic display for account-matched banner, Reddit and X for developer audiences |
| **No budget** | Organic founder and exec posting against the same narrative, plus employee amplification |
| **What the skills need** | Company-list matching, exclusion audiences, and reporting split by concept and hook |

Two hard requirements: your account list must be uploadable as a **matched audience**, and accounts in another phase of the program must be uploadable as an **exclusion audience**. If your ad platform cannot do both, it cannot run ABM air cover.

### 7. Research

| | |
|---|---|
| **Reference** | An LLM research agent (Claygent inside Clay, or a Claude Code research skill) with a validated prompt |
| **Swaps** | Perplexity for one-off depth, a human analyst for T1 dossiers, an offshore research team for volume |
| **No budget** | Thirty minutes per T1 account, by hand, by the account owner |
| **What the skills need** | Structured JSON out, with a source URL per claim |

**The validation loop is not optional.** Run a research prompt on five rows and check every result by hand. Then twenty-five. Then the full list. Research agents fail in category-specific ways that only show up on inspection, and the failures are confident. See `account-research` for a worked example of a disambiguation rule that took three iterations to get right.

### 8. Web and content

| | |
|---|---|
| **Reference** | Your existing CMS plus a landing page tool that supports personalization tokens |
| **Swaps** | Webflow, Framer, Unbounce, HubSpot landing pages, RollWorks or Mutiny for account personalization |
| **No budget** | One good non-personalized landing page per offer. Personalization is the last thing to add, not the first |

---

## The adapter principle

Every skill reads the stack from `workspace/program/stack.md` and writes tool-neutral instructions plus a tool-specific appendix. If you swap a layer, edit that one file. Do not edit the skills.

The file looks like this:

```markdown
## Stack
| Layer | Tool | Notes |
|---|---|---|
| Enrichment | Clay | 40k credits/mo, Apollo + PDL waterfall |
| CRM | Salesforce | Account ID = SFDC 18-char |
| Sequencer | Salesloft | Cadences owned by sales ops, request via #revops |
| MAP | Pardot | Suppression list synced nightly |
| Ads | LinkedIn CM | Matched company lists, 2 exclusion audiences live |
| Signals | Predictleads + manual | Weekly sweep Mondays |
```

---

## Buy order

If you are starting from nothing and adding one tool at a time, this is the order that produces value soonest:

1. **A sequencer.** Nothing else matters if you cannot run a multi-channel cadence and see per-step data.
2. **An enrichment and list-building layer.** This is where the account selection quality comes from.
3. **CRM discipline** (not necessarily a new CRM). Tier, owner, and stage fields that are actually maintained.
4. **Paid air cover**, once you have a play that outbound is running underneath it.
5. **Signal and job-change data.** The cheapest real intent you can buy.
6. **Third-party intent platforms.** Last. They are the most expensive and the most dependent on everything above being in place.

Teams routinely reverse items 1 and 6 and then wonder why the platform did not work.

---

## Credit and cost discipline

Enrichment spend gets out of hand quietly. Three rules:

- **Pre-flight every bulk run.** Rows times columns times cost per column, computed before you press run, against your remaining balance.
- **Gate before you enrich.** Run the cheap firmographic filter first and only enrich the rows that survive it. Enriching 4,000 rows to keep 300 is the single most common way to burn a quarter of credits in an afternoon.
- **Never enrich contacts before the account qualifies.** Contact-level data is the expensive layer. It goes last.
