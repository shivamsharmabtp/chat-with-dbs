# memory/taxonomy.md — starter domain skeleton

The pre-defined wiki structure the memory subsystem starts each user with. Mirrors Karpathy's idea that a wiki without a skeleton degenerates into a flat bag of notes — but the skeleton is just a *seed*; pages and folders grow as the user lives in the app.

> **2026-06-10:** Under [ADR-0008](../decisions.md#adr-0008--memory-two-layer-model--claims-truth--projected-wiki-tree-view), these "pages" are **nodes whose bodies are projected from claims** — the taxonomy seeds the *tree structure*, not hand-authored content. Domain overviews double as **pinned-core** candidates for retrieval ([`retrieval.md`](./retrieval.md)).

## Top-level domains (launch scope)

```
/
├── personal/         identity, relationships, work, life context
├── mental/           mood, stress, coping, journals
├── physical/         body, fitness, sleep, recovery
├── nutrition/        eating habits, preferences, plans
├── lifestyle/        schedule, hobbies, environment
├── coaching/         procedural memory — what works on THIS user (added 2026-06-10)
└── events/           significant life events (timeline anchors)
```

Each top-level domain has a `README.md` ("overview of this domain for this user") and grows files/folders beneath.

## Starter pages under each domain

### `/personal/`
- `bio.md` — name, age, location, language(s), occupation, education
- `relationships/` — partner, family, close friends, kids, pets (one page each as they emerge)
- `work/` — employer, role, manager, peers, projects (one page per long-lived entity)
- `identity.md` — values, beliefs, gender, religion if shared, personality observations

### `/mental/`
- `baseline.md` — typical mood, energy, current life stressors
- `stressors.md` — recurring sources of stress with severity
- `coping.md` — what helps (techniques the user has found useful)
- `goals.md` — current mental-health goals the user is working on
- `sessions/` — one file per significant journaling / conversation session, dated
- `patterns.md` — observed patterns (sleep ↔ mood, work crunch ↔ rumination, etc.)

### `/physical/`
- `body.md` — height, weight, body composition, age
- `health.md` — conditions, medications, allergies, injuries (current + historical)
- `fitness.md` — training history, current capacity, goals
- `workouts/` — one file per workout block or significant session
- `sleep.md` — typical pattern, current quality
- `recovery.md` — soreness, fatigue, stress-on-body signals

### `/nutrition/`
- `preferences.md` — likes/dislikes, intolerances, allergies, ethics (veg / vegan / halal / kosher)
- `targets.md` — current macro / calorie targets if any
- `meals/` — significant meal-log entries (not every meal; the meaningful ones)
- `supplements.md` — what user takes and why
- `kitchen.md` — cooking time, equipment, who cooks

### `/lifestyle/`
- `schedule.md` — typical day/week, working hours, commute
- `hobbies.md`
- `environment.md` — home, neighborhood, climate
- `travel.md` — frequent travel patterns, current trips

### `/coaching/` (procedural memory — the moat for the moment of resistance)
- `what-works.md` — confirmed strategies ("responds well to why-reconnection when skipping workouts")
- `what-backfires.md` — confirmed anti-patterns ("offering a lighter plan feels patronizing")
- `engagement.md` — channels/timing that land (morning check-ins > evening)
- Populated **only** through the hypothesis lifecycle ([ADR-0009](../decisions.md#adr-0009--memory-hypothesis-lifecycle-for-inferred-conclusions)): the Dream pass mines outcome signals, quarantines them as hypotheses, and they graduate only above the evidence floor (sensitive ones via user confirmation). The daily session reads this domain *first* at resistance moments.

### `/events/`
- Timeline-anchored single files per event: `2026-03-15-job-change.md`, `2026-04-02-breakup.md`, etc.
- Big life events that other domains will refer back to.

## When a page grows

If `/personal/work/` would become unwieldy with one giant `work.md`, split into `work/README.md` + `work/current-role.md` + `work/manager.md` + per-project files. Same rule as the discussion wiki (see root [`AGENTS.md`](../AGENTS.md)).

If `/mental/stressors.md` accumulates too many stressors, split into `/mental/stressors/README.md` + per-stressor files.

The skeleton is what we ship; the depth/width is the user.

## Extension pattern — adding new domains

When the financial advisor or career coach ships, add a top-level domain with the same shape:

### `/finance/` (planned)
- `bio.md` — income, currency, jurisdiction, account types
- `goals.md` — savings rate, retirement, debt payoff, big purchases
- `accounts/` — one file per account class (bank, brokerage, retirement, etc.)
- `recurring.md` — fixed expenses, subscriptions
- `events/` — financial events (raise, layoff, big purchase) — link back to `/events/`

### `/career/` (planned)
- `bio.md` — current role, level, employer, tenure
- `aspirations.md` — direction, target roles
- `skills.md` — current strengths, gaps, what's being developed
- `narrative.md` — how the user tells their career story (résumé/LinkedIn narrative)
- `events/` — promotions, transitions, reviews — link back to `/events/`

The pattern: each domain has a `bio.md` or `baseline.md` (foundational facts), a goals/aspirations page, time-series subfolders, and a links-back-to-`/events/` discipline so the timeline stays coherent.

## What does NOT go in the taxonomy

- **Chat transcripts.** Those live in the episodic log, not the wiki. The wiki holds *extracted, synthesized* facts.
- **Wearable data.** Raw time-series stays in its own append-only store; the wiki holds **summaries and patterns** the dream-pass extracts ("user's resting HR trended up after starting new role in March").
- **Anything an agent could re-derive cheaply.** If it can be computed from profile + log + a small prompt at query time, don't pre-write it.
