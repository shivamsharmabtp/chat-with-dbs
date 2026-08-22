# vision.md

## What we're building

A **personal AI coach** that delivers real physical-training, nutrition, and mental-wellness guidance — and, because it knows your whole life, actually keeps you **following through** on it instead of abandoning it like everything else.

It is two things at once: a capable specialist coach in each domain, *and* the connective layer that makes the work stick. Neither half alone is the product (see ["The two layers"](#the-two-layers)).

Launch domains: mental, physical, nutrition. Planned (advisory, later): financial, career. Designed to grow.

## The core insight

Most people already know *what* to do. They know how to exercise, they know the answers to their mental loops, they know they should sleep better or prep or study. **Knowledge isn't the bottleneck — follow-through is.**

Plans break against real life: moods swing, days go sideways, and after a slip or two you say "fuck it" and coast on job-food-sleep until you feel bad enough to crawl back. That cycle —

> plan → slip → guilt → "fuck it" → coast → restart

— is the enemy the app exists to break.

## Who it's for

Working professionals and college students, roughly **20–40 years old**. People who:

- Already use apps for work but treat their inner life as an afterthought.
- Want guidance but can't (or don't want to) see a coach/therapist for every domain.
- Are comfortable talking to an LLM but tired of starting from zero every conversation — and, more importantly, tired of *starting over* every few weeks.

## The two layers

The app is **two layers that need each other**:

1. **Domain coaching + tracking (the substance).** Real, evidence-based work in each field, with its own depth, tools, and UI — not just a chat box:
   - **Physical:** programming (progressive overload, periodization, recovery, mobility, non-clinical return-from-injury), form cues, workout tracking, capacity-aware sessions.
   - **Nutrition:** meal planning, macros, intolerances/allergies/ethics, hydration, supplements — *with* day-to-day tracking, not just advice.
   - **Mental wellness:** sessions using therapist-derived techniques (CBT, DBT skills, ACT, motivational interviewing, mindfulness, journaling), mood/pattern tracking, psychoeducation.

2. **The adherence + integration spine (the glue).** Central memory, the daily session, the why, adaptive re-planning, the comeback — what makes the work *continue* and lets the domains talk to each other.

**Why neither alone is the product:**

- *Domain layer alone* = a workout app + a meal tracker + a therapy-skills app. All commoditized, all individually abandonable — the market graveyard.
- *Spine alone* = a "stick to your plan" coach with nothing concrete to stick to. Thin; it'd just point you at other apps.
- *Together* = the domains give you something real and trackable to do; the spine keeps you doing it, adapts it to your life, and makes the domains share one memory (the trainer knows your sleep tanked, the dietician knows you started an SSRI, the wellness session knows you skipped training because of a work crunch). **That cross-domain follow-through is the thing no standalone app can copy.**

## What it's famous for

The domain content is the substance, but the **differentiator** is the **moment of resistance** — the point where you don't want to do the thing, or have already stopped. A mature coach reads the situation and picks the right move from a repertoire:

- re-anchor the **why** (the most-used move — reconnect the action to who you're trying to become),
- **lighten or adjust the plan**,
- **motivate you to just start now**,
- **surface a hidden blocker** you hadn't named,
- or **remove a pre-task friction** so next time is easier.

The why is the headline tool; the brand is the *moment*, not any single technique.

## How it runs — the loop

- **Onboarding (once, blended into the first session — see [`onboarding.md`](./onboarding.md)):** no explainer flow. ~60 seconds of framing, then the coach **demonstrates** deep listening — the reflect-and-confirm loop: restating your fuzzy experience sharper than you said it, until "exactly that" — explains itself in context (privacy at the first sensitive disclosure, whole-picture at the first cross-domain link), learns *enough to start* — especially the **why / who you're trying to become** — and ends by exploring many options but committing to a **deliberately small, almost-too-easy starting routine**, never an ambitious life plan. (Generating a comprehensive optimized timetable from one conversation would just rebuild the over-planned thing everyone abandons — the exact failure the app exists to fix.) The early sessions stay **discovery-weighted**: the knowing:doing ratio shifts toward doing over the first weeks — never an interrogation, and every session gives value back.
- **Daily session (the heartbeat):** short, calm, warm, **forward-leaning**. It reviews the day only in service of setting up tomorrow — review-as-*input*, never an audit or confessional. It turns slips into signal ("you skipped the run — let's not make this about guilt, let's figure out what got in the way and change tomorrow so it's easier") and adapts the plan. The daily session *is* the adaptive-replanning engine, running on a daily clock.
- **Domain sessions (the depth):** the actual workouts, meal guidance/logging, and mental-wellness sessions live here — invoked as the routine and the daily session call for them.
- **In-moment (safety valve):** you can always talk to it whenever you want — but the app never *depends* on you reaching out at your lowest moment.
- **Memory (the moat):** seeded shallow at onboarding, deepened by every session, compounding into something only-yours. See [`memory/README.md`](./memory/README.md).

## The three differentiators

1. **Why-reconnection** — re-grounding you in meaning/identity when you drift, not just checkmarks and streaks.
2. **Adaptive re-planning** — the plan (and your body's capacity today) bends to your life instead of breaking and taking your motivation with it.
3. **The comeback** — being genuinely *best-in-class at the shameless restart*. Most apps punish lapses; this one specializes in re-entry. **Slip = signal, not sin.**

## Non-negotiable principles

- The **daily session must be the easiest, most rewarding habit the user has ever kept** — you leave it clearer and lighter, never audited. (It's a daily habit, for people who are bad at daily habits; if it feels like homework, it dies.)
- **Proactivity is load-bearing**, not polish — the app reaching out is what removes the need for the initiative the user doesn't have, and keeps the loop from quietly requiring the very discipline it's meant to supply.
- **Friction near zero** — one tap, talk, done. (This is the real case for voice later: at the moment of lowest willpower, a 2-second voice note is the only thing you'll actually do.)
- **Start under capacity** — always begin smaller than the user thinks they can handle; let success compound.
- **Warm, non-judgmental tone** — firm on the comeback, gentle on the lapse. Tone *is* the product.

## Positioning

A **wellness coach** with peer-support flavor that uses techniques derived from real disciplines (CBT, motivational interviewing, sports science, sports nutrition). Not a clinician. The product never diagnoses, prescribes, or replaces a licensed professional, and escalates to human help when risk signals appear. See [`decisions.md` ADR-0001](./decisions.md#adr-0001--wellness-scope-not-clinical).

## Scope

- **Now (routine-shaped, full depth):** physical, mental, nutrition — the daily-cadence stuff routines are made of.
- **Later (advisory, episodic):** financial, career, and others — they touch overall wellbeing but aren't daily-routine shaped, so they arrive later, possibly in a different interaction shape. Kept in mind, not built.
- **Voice:** text-first now, voice later, and the app should **behave the same in either mode**. Voice is a friction-reducer that amplifies the core, not the core itself. See [`decisions.md` ADR-0002](./decisions.md#adr-0002--text-first-voice-ready).

## Out of scope / what it refuses to be

- A **clinical/therapy** product (diagnosis, treatment, medication advice). See ADR-0001.
- **Just an adherence app** — it has real domain depth, not only "stick to your plan" sessions.
- **Five mediocre standalone apps bolted together** — the shared memory and the one coach are what make it whole.
- An **over-planner** — it will not hand you an ambitious timetable you'll abandon.
- A **nag** — bad proactivity is worse than none.
- **Cross-account / multi-user / family coaching** — single user, single account.
- **Voice-first at launch** — text-first, voice-ready. See ADR-0002.

## Tensions we knowingly hold

- **The retention paradox:** a great coach reduces your need for it. We optimize for your life going well (did the routine stick, did you improve), not for screen time.
- **The closed loop** ("you need discipline to use the discipline app") — resolved by making the daily session app-initiated, calm-timed, and near-frictionless, so it never depends on initiative the user doesn't have.
