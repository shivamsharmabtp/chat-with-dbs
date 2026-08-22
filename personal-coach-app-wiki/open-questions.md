# open-questions.md

Undecided items that need an answer before they block work. Decide them by appending to [`decisions.md`](./decisions.md) and removing from here.

> **2026-06-10:** Memory-section questions largely resolved by ADR-0008…0012 — resolved items moved to the bottom for the record.

## Stack & infra

- **Hosting (app tier):** Where do the Express API + worker run? Must support long-running background work — pure serverless disfavored by the streaming design (ADR-0014). (DB tier is decided: Supabase, ADR-0012.)
- **LLM provider mix:** Single (OpenAI or Anthropic) or multi-provider routing (cheap small for classification/extraction, frontier for emotional turns)? Note ADR-0010/0011 already assume model tiering for extraction vs coaching turns. Now TS-scoped per ADR-0014: agent loop via Vercel AI SDK vs custom.

## Product
- **Notifications model:** Push (proactive nudges) — when, what cadence, what categories, user controls.
- **Pricing:** Free / freemium / paid. Mental-health LLM cost on frontier models adds up fast; free tier needs a cap.
- **Launch jurisdiction:** US-only (simplest), India (DPDP + Hindi), EU (GDPR Article 9 for health data), other?
- **First-session beats** (opened 2026-08-01): exact ~60s framing copy; beat ordering; when per-agent micro-activations fire relative to the base session. See [`onboarding.md`](./onboarding.md).
- **Session model details** (opened 2026-08-01): target heartbeat length (working assumption: minutes, not an hour — an hour is at most a ceiling for optional deep domain blocks); are deep blocks scheduled or ad-hoc; is there any daily structure/cap (the in-moment safety valve must survive whatever cap exists).
- **Normalization content provenance** (parked 2026-08-01): when the coach normalizes an experience with facts/stats ("lots of people hit a post-lunch dip"), what may it cite and from what source (curated library vs model knowledge)? Raised as a passing example in discussion; deliberately not designed yet.

## Memory

- **Profile table vs claims:** does the structured `profile` table survive, or do typed facts collapse into claims (with the pinned core covering fast access)? (Opened by ADR-0008.)
- **User export format:** Markdown bundle? JSON? Both? (Related: optional nightly markdown export, `pushback.md` #2.)
- **Eval-tuned parameters** (not blocking — calibrated once suites exist, per ADR-0011): hypothesis evidence floors, salience gate thresholds, node promotion/demotion thresholds, retrieval token budget (~3–4k start), junk-ratio target, staleness windows per category.

## Safety & policy

- **Clinical advisory board:** Worth retaining one (paid, monthly) for safety review and referral-out network? Strongly recommended; not yet committed.
- **Minor users:** Allow 13–17? Different scope? Banned? (Big regulatory & ethical impact.)
- **Crisis: human handoff:** Direct to 988 / iCall / NIMH helpline (jurisdiction-dependent), or also a paid on-call human option?

## Per-agent — to be answered when designing each agent

- **Mental Health agent:** Final list of internal modes; specific CBT/DBT/MI workflows shipped as tools; what the UI surface looks like beyond chat.
- **Trainer:** Programming engine (rule-based vs LLM-generated); exercise library scope; integration with wearables (Apple Health, Whoop, Garmin).
- **Dietician:** Food database (USDA, Open Food Facts, custom); barcode scanning; integration with grocery delivery / meal-kit services.
- **All agents:** Activation flow — base + micro structure (see [`pushback.md` #3](./pushback.md#3-activation-chat-per-agent-with-central-memory-this-is-redundant)).

---

## Resolved (for the record)

| Was | Resolved by |
| --- | ----------- |
| Embedding scope: every page, summaries, or hybrid? | Node bodies + folder overviews, not individual claims — ADR-0010/0012 |
| Vector dimensions / embedding model | `text-embedding-3-small` default, swappable — ADR-0012 |
| Dream/lint cadence | Nightly per active user (activity-triggered allowed) — ADR-0008/0011 |
| Token budget per turn for memory context | Hard cap, start ~3–4k, eval-tuned — ADR-0010 |
| Versioning: soft or hard? | Hard by construction: claims append-only + `node_version` snapshots — ADR-0008/0011 |
| Hosting (DB tier) | Supabase — ADR-0012 |
| Language: Python or TypeScript? | TypeScript everywhere — ADR-0014 |
| Mobile or web first? | Web first as a thin client; mobile later on the same backend — ADR-0014 |
