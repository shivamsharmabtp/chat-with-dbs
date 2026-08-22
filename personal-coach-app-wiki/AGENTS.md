# agents.md — agent roster

Each agent is a specialist with its own tools, knowledge base, UI surfaces, and onboarding flow. They share one central memory (see [`memory/README.md`](./memory/README.md)).

**Where the agents sit in the product.** Per [ADR-0007](./decisions.md#adr-0007--app-goal-follow-through-coach-two-layer-model), the agents are the **domain layer (the substance)** — the real training, nutrition, and mental-wellness work. They exist *in service of* the **adherence spine (the glue):** the central memory, the **daily session** (the app's heartbeat), and the coaching that gets the user through the moment of resistance. The agents provide something real and trackable to do; the spine keeps the user doing it and lets the domains share one memory. Full picture in [`vision.md`](./vision.md).

When a single agent grows past the size of its section here, promote it to its own file (`agents/<name>.md`) and link from here.

## Active (launch scope)

### Mental Health agent
**Scope:** stress, mood, sleep psychology, rumination, anxiety patterns, journaling, habit-of-mind work. Wellness coach + peer support, not clinician. Escalates to human help on crisis signals.

**Modalities used:** CBT, DBT skills, ACT, motivational interviewing, mindfulness, journaling, positive psychology. (Detailed modality table is in the research canvas.)

**Internal modes (proposed in the canvas, still relevant under user-picks-agent):**
- Listen (default empathic mode)
- CBT (thought records, reframes)
- Journal (prompted writing)
- Skills (DBT / mindfulness drills)
- Psychoeducation (explains a concept)
- Crisis (involuntary; triggered by the safety classifier, never improvised)

**Hard requirement:** safety subsystem — pre-response classifier on every inbound turn, scripted C-SSRS-derived crisis flow, scope guards, privacy posture. Non-negotiable. See [`decisions.md` ADR-0001](./decisions.md#adr-0001--wellness-scope-not-clinical).

**Status:** scoped; full design in research canvas; modes/tools/UI TBD here.

### Physical Trainer agent
**Scope:** workouts, programming, form cues, recovery, mobility, return-from-injury (non-clinical), sleep-as-recovery.

**Field foundations:** progressive overload, recovery science, periodization, common injury mechanics. Tools should encode evidence-based programming, not vibes.

**Status:** placeholder; not designed yet.

### Dietician agent
**Scope:** day-to-day eating, meal planning, macros, intolerances/allergies, ethical preferences (veg/vegan/halal), hydration, supplements (non-medical), eating-around-training.

**Field foundations:** evidence-based nutrition (macro adequacy, energy availability, fiber/satiety), not fad diets. Defers to a clinician for clinical nutrition (diabetes, eating disorders, etc.).

**Status:** placeholder; not designed yet.

## Planned (post-launch)

### Financial Advisor agent
Budgeting, cash flow, savings rates, basic investing literacy, behavioral finance. Not securities advice. Jurisdiction-sensitive (different rules in US/India/EU).

### Career Coach agent
Role direction, skill gap planning, negotiation, performance reviews, networking, role transitions.

## Cross-cutting requirements (all agents)

- **Serve the daily session.** The **daily session is the app's heartbeat** ([ADR-0007](./decisions.md#adr-0007--app-goal-follow-through-coach-two-layer-model)). Each agent feeds it: it surfaces what to do today, reviews slips as *input* (not audit), and adapts tomorrow's plan. Domain sessions (the actual workout, meal guidance, wellness session) are invoked as the routine and the daily session call for them.
- **Use central memory.** No agent has its own private DB. They read/write the shared store (with per-agent write scopes — see [`memory/access-model.md`](./memory/access-model.md)).
- **Onboarding stays small.** Onboarding learns *enough to start* + captures the **why**, and produces a **deliberately small starting routine** — never an ambitious plan (that recreates the over-planning failure the app exists to fix). Direction: one shared base onboarding feeding per-agent micro-activations — see [`pushback.md` #3](./pushback.md#3-activation-chat-per-agent-with-central-memory-this-is-redundant) and ADR-0006/0007. Shape fixed by ADR-0013: the base tier blends into the first session's conversation (demonstration-first, reflect-and-confirm loop); micro-activations read central memory first, ask only genuine gaps, in the same style — see [`onboarding.md`](./onboarding.md).
- **Domain UI + tracking, not just chat.** Each agent ships a domain-specific UI surface (cards, charts, plans, trackers) *with real tracking* that complements the chat.
- **Proactive topics queue.** Each agent maintains "topics it would like to bring up" — populated by wiki gaps, staleness, cross-domain signals, and goal-progress drift, surfaced through the daily session. Proactivity is load-bearing, not polish (it's what keeps the closed loop from biting) — but bad proactivity (nagging) is worse than none.
