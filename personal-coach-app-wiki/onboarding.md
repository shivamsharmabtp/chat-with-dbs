# onboarding.md — onboarding & the early sessions

How the app earns the user's trust and investment in its first minutes and first weeks. Decided in [ADR-0013](./decisions.md#adr-0013--onboarding-convince-by-demonstration-reflective-listening-first); refines [ADR-0006](./decisions.md#adr-0006--activation-chat-per-agent-on-onboarding) and the onboarding bullet of [ADR-0007](./decisions.md#adr-0007--app-goal-follow-through-coach-two-layer-model). The two-tier structure from [`pushback.md` #3](./pushback.md#3-activation-chat-per-agent-with-central-memory-this-is-redundant) (one base onboarding + per-agent micro-activations) stands — this page fixes the *shape and mechanics* of the base tier and the sessions that follow.

## The problem

Everything the app promises — whole-picture understanding, compounding memory, no half-baked quick-patch advice — pays off only **if the user is ready to trust and invest**: share honestly, keep showing up, let the picture build. That investment can't be demanded up front, and the two classic onboarding shapes both fail at earning it:

- **Explainer flow** (screens / manifesto / permission asks before the first conversation): every screen sheds users, and "we understand you deeply" is an unproven claim at that point.
- **Intake phase** ("the first sessions are about getting to know you"): the user gives everything and gets nothing back — the highest-dropout pattern there is. And self-report is weaker data than watching plan-vs-reality anyway.

**The decision: convince by demonstration, not exposition.** Onboarding is not a separate flow — it is the first minutes of the first session, and the first session's job is to *prove* the deep-listening mechanism, then let the explanation and the trust ask ride on that proof.

## First session — the beats

```mermaid
flowchart TB
  F["1 · Framing (~60s, conversational)
  what this is · privacy promise incl. crisis override · permission to just talk"]
  D["2 · Demonstrate — reflect-and-confirm
  target: one 'exactly that' moment within ~10 min"]
  E["3 · Explain-in-context (dripped)
  privacy detail at first sensitive disclosure
  whole-picture rationale at first cross-domain link"]
  W["4 · Capture the why
  identity-level motivation → pinned core"]
  C["5 · Explore many, commit to one
  → the deliberately small starting routine"]
  F --> D --> E --> W --> C
```

1. **Framing (~60 seconds, in conversation).** What the app is (a coach for following through that builds a whole picture of you over time), the one-line privacy promise — you can see and correct everything it knows (the browsable memory view, [ADR-0008](./decisions.md#adr-0008--memory-two-layer-model--claims-truth--projected-wiki-tree-view)) — including the crisis override stated plainly up front (required by [`memory/access-model.md`](./memory/access-model.md)), and permission to just talk. No feature tour, no slides.
2. **Demonstrate (the conversion moment).** The user talks about their life and what brought them here; the coach runs the reflect-and-confirm loop (below). Target: within ~10 minutes the user experiences at least one *"oh — that's exactly it, I've never put it that way"* moment. That moment converts harder than any explainer.
3. **Explain-in-context (dripped, never front-loaded).** Each rationale is delivered when it's live: first sensitive disclosure → the privacy detail ("this stays yours — you can see, correct, and delete what I keep"); first cross-domain connection → the whole-picture rationale ("this is why I care about your sleep and your job, not just your workouts").
4. **The why.** Captured per ADR-0007 — the identity-level motivation, not just schedule facts. Seeds the Tier-0 pinned core ([`memory/retrieval.md`](./memory/retrieval.md)).
5. **One small commitment.** Explore-many-commit-one (below): the conversation may tour options and history, but it ends with a single deliberately small, almost-too-easy next step — never an ambitious plan.

**Sequencing rule:** the trust ask ("the more I know, the better this gets — and here's how it's protected") lands *after* the demonstrated-listening moment, never before. Same reason apps that ask for notification permission on first launch get instant denies.

## The reflect-and-confirm loop — the core early mechanic

People are often short of words for what's actually going on. The coach's default move: restate what the user said, sharper and better-arranged than they said it, then confirm.

> **user:** fuzzy account of an experience
> **coach:** reflection in better words (+ optional gentle normalization)
> **user:** "yes, exactly that" / "no, more like…"
> → the confirmed restatement enters memory as a stated claim

- **Grounded technique, not vibes:** this is motivational interviewing's complex reflection (MI is already in the mental-health agent's modality list — this generalizes it into the coach's default early-session mode), plus affect labeling — naming a state precisely is itself regulating.
- **Memory synergy (load-bearing):** a confirmed restatement is exactly a **stated claim** ([ADR-0009](./decisions.md#adr-0009--memory-hypothesis-lifecycle-for-inferred-conclusions)) with clean provenance — the confirmation turn is the `source_event`. The conversational style and the claim spine are one mechanism seen from two sides: the nicer the conversation feels, the better the memory gets. See [`memory/README.md` → INGEST](./memory/README.md#ingest--write-new-info-into-memory).
- **Reflection ≠ diagnosis.** Reflections mirror and organize what the user said; they never smuggle in conclusions. Inferred patterns still ride the hypothesis lifecycle (ADR-0009).

## Conversational style guards

- **Hypotheses voiced, held open.** When the coach has a mid-conversation hunch ("could be the lunch — could also be sleep catching up with you"), it offers it as curiosity and keeps it visibly open: *"I'd rather watch it with you for a few days than guess."* This is ADR-0009's stated-vs-inferred discipline surfacing in conversation — and "I don't know yet, let's find out together" is itself a differentiator against quick-advice chatbots. Single-signal → single-fix is explicitly rejected: that's the quick-patch failure wearing coach clothes.
- **Explore many, commit to one.** Talking through multiple plans and routines — what the user has tried, what they think of the alternatives, whether something deeper needs addressing first — is encouraged: it's MI-style evocation and it's high-signal for memory. But the session's *output* is one small next step (ADR-0007's small starting routine). Options are conversation; commitment is singular.
- **Never an audit.** The review-as-input tone rules from [`vision.md`](./vision.md) apply from minute one.

## Early sessions — discovery-weighted, never an intake phase

- The first sessions lean toward knowing the user (roughly 70/30 discovery:action to start), flipping toward doing over the first weeks. **Ratio shift, not phase gate** — no session is purely questions, and every session ends with something of value: a reflection that lands, a small insight, the next small step.
- The best user-model data comes from watching plan-vs-reality (slips, resistance moments, what worked) — the small routine started in session one *generates* the knowing. Interviews alone produce unreliable self-report.
- **Suggestions are earned per-topic, not unlocked by a phase switch.** As the picture deepens, proactive ideas, findings, and deeper questions arrive through the existing machinery — per-agent discussion candidates and hypothesis graduation with evidence shown (ADR-0009) — so the coach starts suggesting exactly where it has earned the right to, while still listening everywhere else.
- **Micro-activations** ([`pushback.md` #3](./pushback.md#3-activation-chat-per-agent-with-central-memory-this-is-redundant) / ADR-0006): when the user first opens a domain agent, it reads central memory first and asks only its genuine gaps — in the same reflect-and-confirm style.

## Minimum the first session must capture

Just enough for the pinned core to make session two feel instantly warm ([`memory/retrieval.md`](./memory/retrieval.md)): an identity sketch, the **why**, the starting commitment, safety-relevant flags, plus whatever surfaced naturally. Everything else accrues.

## Open items

See [`open-questions.md`](./open-questions.md): exact framing copy and beat ordering, micro-activation timing relative to the base session, session-model details (heartbeat length, deep blocks, caps), and normalization-content provenance (parked).
