# Workspace

Everything the skills read and write lives here, as plain text on your machine. In a clone of this repo, it's gitignored by default.

```
workspace/
├── program/                  The program's operating documents
│   ├── charter.md            Objective, motion, budget, team, constraints, sprint gates
│   ├── icp.md                Three-dimensional ICP + the 10-point scoring rubric
│   ├── tiering.md            Thresholds, calibration note, and what each tier gets
│   ├── buying-committee.md   Roles, contact caps, gatekeeper and do-not-name rules
│   ├── signals.md            Trigger taxonomy, decay windows, signal-to-play routing
│   ├── whitespace.md         Installed-base segmentation and expansion rules
│   ├── positioning.md        The five steps, the statement, the narrative arc
│   ├── messaging.md          The ladder, per persona and segment, + do-not-say list
│   ├── battlecards/          One card per alternative, including status quo
│   ├── exec-sponsors.md      Sponsor pairings, responsibilities, touch history
│   ├── sla.md                The four definitions and the review cadence
│   ├── stack.md              Tools by layer, field schema, routing, suppression
│   └── deal-support/         Security kit, procurement kit, standard responses
│
├── accounts/
│   ├── target-accounts.csv   The list. Scored, tiered, owned. See templates/target-accounts-schema.csv
│   ├── suppression.csv       Who is excluded and why. Feeds ads and the sequencer
│   ├── dossiers/             One per T1 account. <account>.md
│   └── plans/                Joint account plans, built with the rep. <account>.md
│
├── plays/                    One brief per play. Entry, exit, threshold, kill rule
│
├── assets/
│   ├── cadences/             <segment>-step-<n>.md
│   ├── ads/                  Creative briefs, copy variants, audience specs
│   └── events/               Event plans with the go/no-go arithmetic
│
└── measurement/
    ├── engagement-model.md   The weighted model and the engaged threshold
    ├── attribution-rule.md   Sourced, influenced, accelerated. Written in advance
    ├── scorecard-<date>.md   One per week, same shape every week
    └── eval-log.md           Every artifact-eval cycle, including the failures
```

## Rules

**One workspace per program.** If you run programs for more than one company, keep them separate. Account lists, pricing detail, and dossiers from one client must never end up in another client's context.

**Keep it out of git.** In a clone of this repo, `.gitignore` excludes everything here except this README and the `.gitkeep` files. A copied workspace isn't covered, so add `workspace/` to the `.gitignore` of any git project you copy it into. Before pushing a fork, check:

```bash
git status --porcelain | grep workspace
```

**The account ID is the join key.** Chosen once in `account-sourcing`, never regenerated. Every file joins on it.

**Files are the interface.** Skills read and write these paths. If a skill says something is missing, create it by running the skill that owns it rather than writing it by hand. The orchestrator (`abm-and-scale-os`) will tell you which one.

## Starting fresh

This needs the skills installed globally (Option 2 in `INSTALL.md`). Copy from a fresh clone, so no other program's files come along:

```bash
mkdir -p ~/programs/<client>
cp -R workspace docs templates ~/programs/<client>/
```

Then run `claude` from `~/programs/<client>` and start with `abm-program-setup`. If that folder is a git repo, add `workspace/` to its `.gitignore` first.
