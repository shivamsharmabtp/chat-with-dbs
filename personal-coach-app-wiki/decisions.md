# decisions.md — architectural decisions

ADR-style. Append new decisions at the bottom. When a decision is reversed, mark the old one `Superseded by ADR-NNNN` and write the new one.

When this file grows past ~500 lines, split: move each ADR to `decisions/NNNN-slug.md` and turn this file into an index.

---

## ADR-0001 — Wellness scope, not clinical

**Status:** Accepted (2026-05-26)

**Context:** Mental-health agent could position anywhere from "supportive companion" to "diagnose and treat conditions." Each position has very different legal, ethical, and engineering implications.

**Decision:** Position the app as a **wellness coach with peer-support flavor that uses therapist-derived techniques**. The app does not diagnose, treat, prescribe, or replace a licensed professional. It escalates to human help on crisis signals.

**Consequences:**
- The mental-health agent uses CBT / DBT-skills / ACT / MI / mindfulness — all evidence-based but delivered as self-help, not therapy.
- The app must implement a safety subsystem: pre-response classifier, crisis flow modeled on C-SSRS, scope guards, privacy posture. Non-negotiable.
- All marketing must avoid clinical framing.
- Trauma, complex PTSD, psychosis, severe depression, eating disorders, substance use disorders: out of scope — refer out.

---

## ADR-0002 — Text-first, voice-ready

**Status:** Accepted (2026-05-26)

**Context:** Voice unlocks deeper interactions (speaking aloud activates different processing than typing) but ships harder. Building voice-first delays everything; building text-only and bolting on voice later forces a rewrite.

**Decision:** **Text-first at launch.** Architecture must not preclude voice: agents are modality-agnostic (text in, text out), responses stream token-by-token from day one, STT/TTS will sit as transport adapters outside the agent.

**Consequences:**
- All agent responses stream. No buffered responses, ever.
- The UI is built for text but designed so a microphone button and a TTS player drop in without touching the agent layer.
- Voice is a Phase-2 deliverable, not a v1 feature.

---

## ADR-0003 — User picks the agent (no router)

**Status:** Accepted (2026-05-26) **with reservations** — see [`pushback.md`](./pushback.md#1-user-picks-agent-real-frictions-and-a-soft-routing-compromise). **Under tension as of 2026-06-08:** the follow-through goal ([ADR-0007](#adr-0007--app-goal-follow-through-coach-two-layer-model)) makes the **daily session** the primary surface — and it is inherently cross-domain ("get your life together"), not one-agent-at-a-time. A picker fights that. To be revisited in the technical/UX discussion; the goal docs no longer assume "user picks the agent" as the main entry point.

**Context:** The research canvas proposed a Concierge-router topology where a thin classifier routes user messages to specialists. Human prefers a simpler model: user explicitly selects which agent they want to talk to, and talks to that agent directly. Agents differentiate via tools, knowledge bases, and UI rather than via orchestration.

**Decision:** **User picks the agent.** No router. No invisible orchestrator. Each agent is its own surface, with its own UI and toolset, that the user opens deliberately.

**Consequences:**
- Lowest possible engineering complexity at launch. No routing logic, no orchestrator graph, no merging.
- Per-agent UI surfaces become much more important — the agent's "place" is its product surface, not just its prompt.
- **Trade-offs the LLM wants on record** (see `pushback.md`):
  - Forces the user to self-classify ("is this mental or physical?"). Often unclear and often both.
  - Breaks alliance for cross-domain problems ("I'm tired" can be sleep, nutrition, mood — user shouldn't have to choose).
  - Adds a step before every interaction.
- LLM's compromise proposal (not adopted): user-picks-by-default, but the active agent can softly suggest "this sounds more like a sleep question — want me to ask the trainer?" Cheap to add later; doesn't lock in router architecture now.

---

## ADR-0004 — Central, cross-agent memory

**Status:** Accepted (2026-05-26)

**Context:** Memory could be per-agent (each agent has its own store) or central (one store, all agents read/write). Per-agent is simpler. Central is the moat — the dietician knows you're stressed; the trainer knows you started SSRIs; the therapist knows your sleep is wrecked. None of that works if memory is siloed.

**Decision:** **One central memory per user, shared across all agents.** Per-agent write scopes (each agent owns specific domains it can write to). Per-agent read defaults: read everything. User-overridable per-domain privacy toggles. See [`memory/access-model.md`](./memory/access-model.md).

**Consequences:**
- Onboarding can be unified — facts gathered once, used everywhere (see ADR-0006 caveat).
- Cross-agent intelligence becomes possible: the trainer can see today's mood from the journal entry and suggest a lighter session.
- A privacy model becomes mandatory at launch (not v2). Lightweight model defined in [`memory/access-model.md`](./memory/access-model.md).
- The memory subsystem is the highest-leverage piece of the app — design carefully, see all of `memory/`.

---

## ADR-0005 — Storage: Postgres + pgvector only

**Status:** Accepted (2026-05-26), **amended by ADR-0012** (2026-06-10: Supabase chosen as the Postgres host; ltree added for the tree). The transparency reservation in [`pushback.md` #2](./pushback.md#2-postgres--pgvector-only-loses-the-transparency-feature-of-karpathys-pattern) is **resolved/adopted**: the user-browsable memory view + agentic user edits are now part of the core design (ADR-0008).

**Context:** Karpathy's LLM-wiki pattern stores knowledge as markdown files on disk for human readability, git versioning, and Obsidian browsing. Human chose to store the wiki content directly in **Postgres** (rows of TEXT) with **pgvector** for retrieval — no filesystem, no separate vector DB.

**Decision:** **Postgres + pgvector.** Wiki pages are rows; embeddings sit alongside; relationships are foreign keys / a join table; structured facts are typed columns. One database, transactional, deployable to any Postgres host (Supabase, RDS, Neon, Heroku).

**Consequences:**
- Engineering simplicity: one DB, ACID, easy multi-tenancy, no file-system management.
- **Trade-offs the LLM wants on record** (see `pushback.md`):
  - User loses Karpathy's "look at what your coach thinks about you in Obsidian" transparency — opaque box.
  - LLM tools are trained on file ops (`read_file`, `edit_file`); custom DB tools are slightly less natural.
  - No free git history of how the user model evolved.
- LLM's compromise proposal (not yet adopted): keep Postgres as source of truth, but expose a **"What we know about you"** in-app browsable view that renders the wiki as user-readable markdown pages. Restores transparency without giving up DB benefits. Cheap to add.

---

## ADR-0006 — Activation chat per agent on onboarding

**Status:** Accepted (2026-05-26) **with reservations** — see [`pushback.md`](./pushback.md#3-activation-chat-per-agent-with-central-memory-this-is-redundant). **Refined by ADR-0013** (2026-08-01): the base onboarding blends into the first session as conversation (no separate flow); these activations become micro-activations on top.

**Context:** When a user activates a new agent in their app, the agent runs an introduction chat so it knows enough to be useful from the first real session.

**Decision:** **Each agent has its own activation chat** that runs the first time the user opens that agent.

**Consequences:**
- Per-agent specificity: each agent asks exactly what it needs to start.
- **Trade-off the LLM wants on record** (see `pushback.md`):
  - With central memory (ADR-0004), per-agent activations will overlap heavily on shared facts (age, occupation, sleep, baseline stress) — user repeats themselves N times.
  - Friction grows linearly with agents activated.
- LLM's compromise proposal (not yet adopted): **one shared onboarding** at app-start (~5 min, broad high-signal questions) writes the base profile to central memory; each agent does a **micro-activation** (1–2 min) on first open that only asks its specific gaps.

---

## ADR-0007 — App goal: a follow-through coach (two-layer model)

**Status:** Accepted (2026-06-08)

**Context:** The app could be framed as a roster of specialist agents (trainer / therapist / dietician) that share memory — a *feature list*. Discussion clarified that this undersells the real job and lands the app in the crowded, commoditized, high-abandonment "wellness content" category. The actual job-to-be-done is **follow-through**: people already know what to do; they can't stick to it through the messiness of real life.

**Decision:** The app's core goal is to **help users follow through on living well** — to break the `plan → slip → guilt → "fuck it" → coast → restart` cycle. It is built as **two layers that need each other**:

1. **Domain coaching + tracking (the substance):** real, evidence-based physical-training, nutrition, and mental-wellness work, each with depth, tools, tracking, and UI.
2. **The adherence + integration spine (the glue):** central memory, a **daily session** (the heartbeat), the **why**, **adaptive re-planning**, and the **comeback** (slip = signal, not sin).

What the app is *famous for* is the **moment of resistance** — when the user doesn't want to do the thing — handled in the daily session (primary) or in-moment (safety valve), with the **why** as the headline coaching move. Full picture in [`vision.md`](./vision.md).

**Consequences:**
- Domain depth is **in** (not a thin wrapper), but the differentiator and moat live in the spine — so the spine is designed first-class, and domains arrive with depth over time (sequenced, not all at launch).
- The **daily session** becomes the central interaction loop. This is now the app's heartbeat — see [`vision.md` → How it runs](./vision.md#how-it-runs--the-loop). It puts ADR-0003 ("user picks the agent") under tension (flagged there).
- **Onboarding produces a deliberately small starting routine**, never an ambitious plan — building an over-optimized timetable would recreate the exact failure the app exists to fix. This aligns with the two-tier onboarding the LLM proposed against ADR-0006.
- **Proactivity and near-zero friction are load-bearing**, not polish — they're what keep the "closed loop" (needing discipline to use the discipline app) from biting.
- Success is measured by the user's life going well (did the routine stick / did they improve), **not** screen time — accepted with the retention-paradox tension on record.
- Financial/career are **demoted to later** (advisory, episodic — not daily-routine shaped); voice is **later** (text-first, same behavior across modalities). Neither is built now, but neither is foreclosed.

---

## ADR-0008 — Memory: two-layer model — claims (truth) + projected wiki tree (view)

**Status:** Accepted (2026-06-10)

**Context:** The memory design held two unreconciled models: the page/wiki tree (Karpathy pattern, [`memory/taxonomy.md`](./memory/taxonomy.md)) and the claim-first model ([`memory/hard-problems.md`](./memory/hard-problems.md) #2). Research on 2026 agent-memory systems (Zep/Graphiti temporal knowledge graphs, Mem0, the write–manage–read survey literature) shows the SOTA is the synthesis of both: atomic time-stamped facts as the substrate, readable structure as a projection.

**Options considered.**

1. **Pages as truth (pure Karpathy)** — hand-edited markdown pages. Pros: simple, transparent. Cons: re-introduces all four hard problems (identity, level, relationship, staleness); no clean edit log.
2. **Claims only (pure knowledge graph)** — facts + edges, no wiki. Pros: rigorous. Cons: nothing browsable for the user or agents; loses the wiki transparency surface entirely.
3. **Two layers (chosen)** — claims as source of truth, wiki tree projected from them.

**Decision:** Memory is **two layers**:

1. **Claim spine (Layer 1 — source of truth).** Every fact is an atomic claim `(subject, predicate, object)` + `confidence` + `source_event` + **bitemporal timestamps**: `valid_at`/`invalid_at` (true in the user's life) and `recorded_at` (when the app learned it). Claims are **append-only and immutable** — change = invalidate old + insert new. The claim log *is* the edit log; "what did we believe in April" is a query, not a feature.
2. **Wiki node tree (Layer 2 — projection).** Nodes (pages/folders) in a tree: `parent_id` is the source of truth for structure (FK integrity), an `ltree` path is the denormalized fast-browse index. A node's **body is generated by summarizing the claims beneath it** — never hand-authored (pinnable sections allowed later if needed). Seeded from the [`taxonomy.md`](./memory/taxonomy.md) skeleton. When a node outgrows a threshold, the Dream pass **promotes** it to a folder: claims partition into child nodes, the folder body becomes an auto-generated overview linking its children. Dead stubs **demote** back into the parent.

Supporting policies adopted with it:

- **User edits are agentic.** The user corrects memory by telling the app ("it's a Ford Escape, not the Tesla") — the same ingest pipeline runs (invalidate + insert + reproject). No special edit mode. This, plus the browsable wiki view, adopts [`pushback.md` #2](./pushback.md#2-postgres--pgvector-only-loses-the-transparency-feature-of-karpathys-pattern).
- **Salience gate at ingest, leaning toward remembering.** Not everything becomes a claim; borderline content is stored at `confidence: low` with an expiry, promoted if it recurs, expired if not.
- **Retention tiers.** `hot` (default retrieval pool) → `warm` (drill-down only) → `cold` (archived/exported). Demotion by Dream pass. Archive, never delete.
- **Procedural memory is a first-class claim category** ("what works on this user": responds well to why-reconnection, hates lighter-plan offers) under a `/coaching/` domain — the compounding moat for the moment of resistance (ADR-0007). Its inference is governed by ADR-0009.

**Rationale:** Fixing truth at the claim level makes identity merges, staleness, contradictions, and edit history *structural* instead of janitorial; projecting bodies means a fact corrected once updates every page that renders it; the tree stays the human- and agent-facing surface the product needs.

**Consequences:**
- The four hard problems get mechanical solutions (see updated [`memory/hard-problems.md`](./memory/hard-problems.md)).
- Node bodies must be regenerated (and re-embedded) whenever their claims change — Dream-pass work.
- Build, don't buy: Mem0/Zep/Letta don't provide a user-browsable projected wiki; memory is the moat (ADR-0004), so it stays in-house. We borrow Graphiti's bitemporal/invalidate-don't-delete ideas, not its service or graph DB.

---

## ADR-0009 — Memory: hypothesis lifecycle for inferred conclusions

**Status:** Accepted (2026-06-10)

**Context:** Pattern-derived conclusions ("user has anger issues", "user loves running", procedural-memory findings) risk the **single-signal overfitting** failure (the "YouTube algo" problem: one weak observation instantly becomes truth and changes behavior). Equally bad: concluding from signals too sparse or too spread out (running mentioned twice in a year ⇒ practically useless).

**Decision:** Inferred conclusions are a **separate claim class with a quarantined lifecycle**:

1. **Stated vs inferred.** Stated claims (user said it directly) enter as `confirmed`. System-derived patterns enter as `hypothesis` — **never treated as truth, invisible to retrieval and node bodies** until graduated.
2. **Evidence floor before a hypothesis may even form:** enough independent episodes, clustered in time, from more than one context. (Anger several times within a month → hypothesis; running mentioned twice a year → nothing.) Exact thresholds are eval-tuned parameters, not hardcoded guesses.
3. **Graduation through conversation, with evidence shown.** The agent raises the hypothesis naturally and **presents the supporting evidence** ("I've noticed frustration come up on these three occasions — does that feel accurate?"). Confirm → `confirmed` (that conversation is the `source_event`). Reject → `rejected`, **retained** so Dream can't re-derive the same conclusion from the same evidence. Nuanced → the refined version is stored.
4. **Sensitivity split.** Low-stakes preferences (prefers morning workouts) may auto-graduate on strong evidence; anything identity-adjacent or sensitive (mood/anger patterns, health, relationships) **always requires user confirmation**, regardless of signal strength.
5. Hypotheses route through the Dream pass's **"to clarify" list** (outdated / conflicting / unsure / hypothesis items), drained naturally in sessions.

**Consequences:**
- Transparency is built into the lifecycle: the user has seen and confirmed every sensitive conclusion before it influences coaching — answers the procedural-memory visibility question by construction.
- Dream gains a hypothesis-mining job with outcome-signal detection (e.g. "coach tried X at resistance moment → user followed through 24h later").
- The eval suite must include both threshold directions (no-hypothesis-from-sparse-signal AND hypothesis-from-clustered-signal) — see [`memory/observability-evals.md`](./memory/observability-evals.md).

---

## ADR-0010 — Memory: four-tier retrieval with agentic pull; deliberately simple search

**Status:** Accepted (2026-06-10)

**Context:** Retrieval quality criteria set by the human: dynamic, on-demand, self-improving, maximum relevant / minimum irrelevant, fast, cheap. Ingest, dream, storage, and retrieval are designed hand in hand. Explicit constraint: **no heavy "data science"** — simple vector search is the maximum; "dynamic" means the agent can smartly dig deeper on demand.

**Decision:** Each turn's context is assembled by a **budgeted four-tier stack, cheapest first** (full design: [`memory/retrieval.md`](./memory/retrieval.md)):

- **Tier 0 — pinned core** (always injected, ~0ms): identity, the why, active plans, safety flags. Never depends on retrieval luck.
- **Tier 1 — deterministic SQL** (~10ms): agent's home subtree via ltree, recent events, active plan, its procedural claims. Addressable beats searchable.
- **Tier 2 — simple hybrid search**: pgvector similarity + plain Postgres `tsvector` keyword match + entity/alias match, merged by rank (RRF). **No reranker, no cross-encoder, no learned scoring.**
- **Tier 3 — agentic pull tools** (mid-turn, on demand): `read_node`, `list_children`, `get_claim_history`, `search_memory` — the agent digs deeper when it needs to.

An **assembler** dedups across tiers, orders pinned → structured → searched, cuts to a hard token budget (start ~3–4k, eval-tuned), and attaches provenance (node path + freshness) to every snippet.

**Consequences:**
- Tier 0 is load-bearing for cost, speed, and the "instantly warm" session feel — not an extra.
- Write-for-read co-design rules bind ingest to retrieval (self-contained claims, summaries written as retrieval targets, shallow predictable paths) — see [`memory/retrieval.md`](./memory/retrieval.md).
- Self-improvement comes from trace mining (ADR-0011), not from ML in the query path. A reranker may be reconsidered only if evals prove the simple stack insufficient.

---

## ADR-0011 — Memory: observability- and evals-first; the why-chain

**Status:** Accepted (2026-06-10)

**Context:** Human requirement, verbatim spirit: *"everything needs to be traceable/observable; nothing should happen where you don't know the 'why'"* — debugging will be done by an agent (Cursor) over the stored traces, so the traces must be complete. Also: the whole architecture should be testing/eval-first from day 1; ChatGPT-style memory failed partly for lack of this.

**Decision:**

1. **Why-chain rule:** no pipeline step produces an artifact without a trace row explaining it. Trace tables (same Postgres): `ingest_trace`, `dream_action` (grouped under `dream_run`, each with evidence + reasoning text), `retrieval_trace` (per-tier candidates, final packet, **what the agent actually used**), `node_version` (body + claim-set snapshot per regeneration), `llm_call` (prompt/response refs, model, tokens, latency, cost). A `turn_id` correlates everything; the chain is walkable in both directions (response → packet → nodes → claims → source events → turn text).
2. **Three eval suites — ingestion, dream, retrieval** — fixtures + golden expectations, runnable CI-style on every prompt/threshold/pipeline change. Production traces are the eval substrate (evals = replays + assertions over the same tables); every production bug becomes a fixture. Full edge-case matrices: [`memory/observability-evals.md`](./memory/observability-evals.md).
3. **Self-improving retrieval** is implemented as nightly trace mining (utility scores, miss detection — "agent asked the user something memory already knew" is an automatically detectable retrieval failure — and QA probe testing), with trace logging designed in from day one and mining jobs allowed to come post-launch.

**Consequences:**
- All tunable parameters (hypothesis thresholds, salience gate, promotion thresholds, token budget, junk-ratio target) are calibrated by evals, not guessed.
- Per-user cost accounting falls out of `llm_call` for free.
- Trace volume is accepted (single-user-scale corpora; retention tiers apply to traces too).

---

## ADR-0012 — Memory: Supabase as the platform; embedding default

**Status:** Accepted (2026-06-10) — amends ADR-0005

**Context:** ADR-0005 fixed Postgres + pgvector; the host was open. Human direction: Supabase. Research confirms Postgres + pgvector + `ltree` on Supabase is a documented production pattern for hierarchical agent memory, and Supabase Row-Level Security maps naturally onto the per-user isolation and per-agent scopes in [`memory/access-model.md`](./memory/access-model.md).

**Decision:** **Supabase** hosts the memory subsystem: Postgres (claims, nodes, traces, profile, plans) + `pgvector` (embeddings) + `ltree` (tree paths) + RLS (isolation/scopes). Embeddings default: **OpenAI `text-embedding-3-small`** — best-documented default, ~$0.02/1M tokens (pennies at per-user volumes), no 512-token input limit. (Supabase's native `gte-small` in Edge Functions is the known zero-cost fallback; English-only, 512-token cap.) Embeddings regenerate atomically with node summaries, so the model is swappable later.

**Consequences:**
- One database, one connection string, one backup/export/deletion path (GDPR/DPDP/CCPA) — consistent with ADR-0005's simplicity rationale.
- Access-model enforcement can lean on RLS rather than only app-level checks (mechanics at implementation time).
- Resolves the stack/infra "hosting" open question for the DB tier (app hosting still open).

---

## ADR-0013 — Onboarding: convince by demonstration; reflective listening first

**Status:** Accepted (2026-08-01) — refines ADR-0006 and the onboarding bullet of ADR-0007

**Context:** The app's promises (whole-picture understanding, compounding memory, no half-baked quick-patch advice) require the user to trust and invest — share honestly, keep showing up — *before* the payoff is visible. Discussion (2026-08-01) asked how onboarding earns that investment, starting from two instincts: a creative onboarding flow that sells the vision (how it works, why whole-picture, data safety), and first sessions focused on knowing the user, kept non-interrogative through intelligent listening.

**Options considered.**

1. **Explainer onboarding** (screens/manifesto before the first conversation) — Pros: sets expectations, sells the differentiators. Cons: every screen sheds users; "we understand you deeply" is an unproven claim at that point; the trust ask precedes any delivered value.
2. **Intake phase** (first sessions purely for getting to know the user) — Pros: maximally seeded memory. Cons: user gives everything and gets nothing back (the highest-dropout pattern); self-report is weaker data than observed plan-vs-reality; contradicts ADR-0007's small-starting-routine-in-the-first-conversation.
3. **Demonstration-first conversational onboarding (chosen)** — onboarding *is* the first minutes of the first session. Pros: value lands before the trust ask; the mechanism sells itself; the same conversation feeds memory. Cons: concentrates quality pressure on first-session conversation design — now a first-class, eval-able artifact.

**Decision.**

1. **No separate onboarding flow.** ~60 seconds of conversational framing (what this is; the one-line privacy promise incl. the browsable-memory view of ADR-0008 and the crisis override per `memory/access-model.md`; permission to just talk) opens the first session — then the session *demonstrates*.
2. **The reflect-and-confirm loop is the default early-session mechanic:** restate the user's fuzzy experience sharper than they said it; confirm; the confirmed restatement enters memory as a **stated claim** with the confirmation turn as `source_event` (ADR-0009). Conversation style and ingest are one mechanism.
3. **Explain-in-context, not front-loaded:** privacy detail at the first sensitive disclosure; whole-picture rationale at the first cross-domain connection; the trust ask lands after the demonstrated-listening moment.
4. **Early sessions are discovery-weighted with a ratio shift** — knowing:doing starts high and flips over the first weeks. Never a pure intake phase; every session returns value and ends with one small commitment (**explore-many-commit-one**, feeding ADR-0007's small starting routine).
5. **Hypotheses are voiced but held open** in conversation ("could be X, could also be Y — I'd rather watch it for a few days than guess") — the conversational surface of ADR-0009. Single-signal → single-fix advice is rejected as the quick-patch failure in coach clothes.

**Rationale.** Trust-then-ask beats ask-then-trust (the notification-permission-on-first-launch lesson); one felt "exactly that" moment converts harder than any explainer; and the loop that feels best conversationally is also the highest-provenance write path for memory — style and substance reinforce instead of trading off.

**Consequences:**
- New wiki page [`onboarding.md`](./onboarding.md) holds the first-session beats, the reflect-and-confirm loop, and the style guards; first-session copy/beat design becomes a designed, eval-able artifact (open items in [`open-questions.md`](./open-questions.md)).
- The ingestion eval suite gains confirmation-turn fixtures (restatement confirmed → stated claim; nuanced → refined claim) — see [`memory/observability-evals.md`](./memory/observability-evals.md) Suite A.
- ADR-0006's per-agent activations are formally micro-activations on top of this base (status annotated there).
- Session-model specifics raised in the same discussion (heartbeat length, optional deep blocks, any daily cap) stay open — logged in [`open-questions.md`](./open-questions.md).

---

## ADR-0014 — App tier stack: TypeScript / Node / Express monorepo; thin clients; backend-owned streaming

**Status:** Accepted (2026-08-21)

**Context:** DB tier was decided (Supabase, ADR-0012) but the app tier was open: language (Python vs TypeScript), framework, and how frontend and backend divide the work. Human's driving requirement: **the backend is the product; frontends are replaceable viewers.** Concretely: if the user sends a message and reloads the page, the AI response must keep streaming unaffected — the UI merely re-subscribes to state the backend owns (Firestore/Supabase-style). A phone app later must ride the same backend. Secondary requirement: modular architecture — each module with its own code, docs, and tests; some generic enough to reuse in later projects.

**Options considered.**

1. **Next.js full-stack** — Pros: one framework, fast to start, good DX. Cons: mixes the view and the brain; serverless-shaped runtime fights long-lived background AI runs, cron workers (Dream pass), and a future non-web client; a separate backend would get built eventually anyway.
2. **Python backend (FastAPI + LangGraph)** — Pros: LangGraph is the strongest agent-orchestration tooling today. Cons: two languages across the stack; more glue; slower for a solo builder; the agent graph here isn't complex enough to need it (and ADR-simplicity direction says start simple).
3. **Node + Hono/Fastify** — Pros: modern, fast. Cons: human explicitly rejected experimenting — smaller/younger ecosystems add risk without need.
4. **Node + Express 5 + separate React client (chosen)** — Pros: boring, biggest ecosystem, everything compatible; clean brain/view split; one language end-to-end with shared types. Cons: more moving parts than Next.js on day one; Express brings less out of the box than a batteries framework.

**Decision.**

1. **Language: TypeScript everywhere.** One language front and back, shared types across the boundary. (Resolves the Python-vs-TypeScript open question.)
2. **Backend: Node + Express 5.** The backend owns *everything* — agents, memory, LLM calls, plans, sessions, background jobs. Deliberately boring choice: largest community, oldest ecosystem, no experimentation tax.
3. **Frontend: React + Vite, a dumb screen.** Renders state, sends intents. No business logic. Web ships first; a phone app later talks to the same backend. **Not** Next.js — no app logic may live in the frontend tier.
4. **Backend-owned, reload-safe streaming.** Message flow: client POSTs the message → API acks immediately → backend runs the AI in the background, appending the growing response to a Supabase row → clients subscribe via Supabase Realtime. Reload = re-read + re-subscribe; the generation never depends on a connected client. Token writes are **batched (~150–250 ms)**, never per-token (write volume, cost).
5. **Monorepo: pnpm workspaces.** Shape:
   - `apps/api` — Express server; wiring only, kept thin.
   - `apps/web` — React + Vite client.
   - `apps/worker` — background jobs: memory post-processing / Dream pass (ADR-0008), the cron that initiates the daily session.
   - `packages/*` generic (reusable-by-design): `logger`, `db`, `llm`, `auth`, `config`.
   - `packages/*` app-specific: `memory`, `plans`, `sessions`, `safety`, `agents`.
   Each package has its own `src/`, `tests/`, `README.md` (package README covers the package; this wiki stays the big-picture home).
6. **Typed APIs between all modules — no natural-language inter-module contracts.** Human's initial instinct (agent modules talking to each other in plain English/prompts) is rejected after discussion: prompt-shaped boundaries are untypeable, untestable, nondeterministic, and cost latency+tokens per hop. Instead: **LLM fuzziness lives *inside* a module; every module's public surface is typed functions returning typed results.** (E.g. `memory` may use a prompt internally to decide what to retrieve, but exposes `query(...) → typed packet`.) This is also what makes ADR-0011's why-chain traceable — real edges to trace.
7. **Dependency rules:** generic packages never import app-specific packages (`db` must not know what a "plan" is); `apps/api` holds no domain logic — if real thinking appears there, it moves into a package.
8. **No premature reuse:** packages are split now for clean edges, but nothing is published/versioned "for future projects" until a second project actually exists.

**Rationale.** The reload-safe streaming requirement alone forces a backend that outlives any client connection — that, plus the future phone app and the cron-initiated daily session (proactivity is load-bearing, ADR-0007), rules out frontend-owned logic. Within Node, Express is the lowest-risk path for a solo builder; TypeScript wins over Python because one language + shared types beats better orchestration tooling the app doesn't yet need.

**Consequences:**
- Resolves open questions: **language** (TypeScript) and **web-vs-mobile-first** (web first as the first thin client; mobile later on the same backend). **App-tier hosting still open** (must support long-running background work — pure serverless is disfavored by the streaming design).
- Supabase Realtime becomes part of the app contract (not just storage) — the client's subscription surface.
- Agent-framework question narrows to the TS ecosystem (Vercel AI SDK vs custom loop) — still open under the LLM-provider-mix question.
- The `apps/worker` + typed-module shape is where later sub-agents/post-processing land when need arises — the architecture leaves room without building it now.
