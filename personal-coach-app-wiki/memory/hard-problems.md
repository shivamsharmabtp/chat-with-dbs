# memory/hard-problems.md — the five problems and their policies

The LLM-Wiki pattern looks elegant in a gist and falls apart in practice on specific failure modes. Three surfaced explicitly in Karpathy's gist comment thread (from people who actually built implementations and ran them for weeks); Staleness is mentioned in the gist itself; Overfitting (#5, added 2026-06-10) came from our own discussion. None of them are optional to solve.

This page declares the **policy** for each. Policies are *what the Dream worker enforces and what the agents follow*; implementation is later.

> **2026-06-10:** With [ADR-0008](../decisions.md#adr-0008--memory-two-layer-model--claims-truth--projected-wiki-tree-view) (two-layer claim + wiki model), the claim-first approach in #2 is no longer just a policy aspiration — it **is** the storage model. All five policies below now have structural backing rather than depending on janitorial discipline.

---

## 1. Identity — the same thing gets written under different names

**Problem.** The user mentions "my manager Riya" on Monday, then "my boss Riya Sharma" on Friday. Two pages get created. The agent doesn't know they're the same person. After a month: 3–5 partially-overlapping pages for the same entity, no canonical view, contradictions go unnoticed because each page is internally consistent.

(Reported in the gist thread by `timfong888`: "duplicate pages 'Cognitive Dissonance Marketing' and 'Cognitive Dissonance and Urgency' from the same book.")

**Policy.**

1. **Every entity has a stable internal ID** (UUID), never the human name. Pages are *indexed* by ID; the visible filename is the most-recent canonical label.
2. **Aliases are first-class.** Each entity carries a list of all names/spellings it's been called. Mentions of any alias resolve to the canonical ID.
3. **On every ingest involving a named thing, the agent runs an alias-resolution check**: does this name (or any name within edit-distance N) already resolve to an existing entity? If yes, ingest into that entity. If "close but uncertain," surface a low-confidence merge candidate event for the Dream worker.
4. **Dream worker handles ambiguous merges.** Nightly, it reviews merge candidates: high-similarity pairs get auto-merged (with a `merged-from` audit trail); medium-similarity pairs get surfaced to the user as a proactive question ("I notice 'Riya' and 'Riya Sharma' may be the same person — confirm?").
5. **Merges are reversible.** The merge event is stored; the un-merge is one click for the user (or one tool call for the agent if the user disputes).

---

## 2. Level — life-themes and tactical findings end up at the same depth

**Problem.** "User wants to be more disciplined" (life-scale theme) ends up at the same level in the graph as "User skipped Tuesday's run because of a headache" (one-off tactical fact). Importance disappears. The agent treats them as equally weighted context.

(Reported by `timfong888`: "Life-scale themes ('Personal AGI') end up at the same level as tactical findings ('Urgency Trigger').")

**Policy.** Adopt the **claim-first model** suggested by `andrii` in the thread (and noted as the more elegant approach). **Updated 2026-06-10: adopted as the actual storage model in [ADR-0008](../decisions.md#adr-0008--memory-two-layer-model--claims-truth--projected-wiki-tree-view)** — claims are Layer 1 (source of truth), pages are Layer 2 (projections).

1. **Claims are the base unit, not pages.** Every ingested fact is recorded as a **claim**: `(subject, predicate, object, source, timestamp, confidence)`. Stored densely in Postgres.
2. **Concepts emerge from claim aggregation.** When N claims cluster on the same entity/topic, a **concept page** is auto-created or promoted. Many claims → heavyweight concept → its own page with cross-links. Few claims → stays as a lightweight inline note on the parent page.
3. **Levels are derived, not declared.** A page's "level" is a function of how many claims aggregate to it and how many other pages link to it. Hub pages are heavy; orphan pages are light.
4. **Promotion / demotion is automated.** Dream worker promotes a stub to a full page when it crosses a threshold; demotes a page back to a stub when claims stop arriving and links go to zero.
5. **Life-themes get a tag, not a level.** A "life theme" (`/personal/identity.md`, `/mental/baseline.md`) is structurally identified by being a `README.md`-equivalent at a domain root + having `theme: true` in its metadata. Always heavyweight, always retrieved first when the agent loads context for that domain.

---

## 3. Relationship — link types are lost as generic "related"

**Problem.** Pages get linked, but the link type isn't typed — "similar", "contains", "contradicts", "caused-by" all collapse to one generic edge. The graph is useful for navigation but useless for reasoning. The agent can't ask "what contradicts what I'm about to say?" because contradiction is indistinguishable from similarity.

(Reported by `timfong888`: "Concepts get linked as 'related,' but the type is lost.")

**Policy.**

1. **Typed edges from day one.** The wiki edge table has a `type` column. No generic "related." Allowed types (initial set):
   - `is-a` — taxonomic (e.g. "Riya is-a Person")
   - `has` — composition (e.g. "user has-a sleep-baseline-page")
   - `prefers` / `avoids` — preference signals
   - `caused-by` / `causes` — causal (often soft, with confidence)
   - `correlates-with` — observed pattern, not causal
   - `contradicts` — explicit contradiction, surfaces on next lint
   - `superseded-by` — supersession with timestamp; old version retained, new version canonical
   - `references` — soft mention without stronger semantics (use sparingly; default tries to upgrade)
2. **Confidence per edge.** Every edge carries a confidence value (`high` / `medium` / `low`) and a source pointer. Low-confidence edges show up in lint for review.
3. **Edge creation is policy-driven, not LLM whim.** Agents don't free-form invent edge types. They call an `add_edge(source, target, type, confidence, source_event)` tool that enforces the allowed set; new types require explicit human approval in `decisions.md`.
4. **Contradictions surface immediately.** A new ingest that creates a `contradicts` edge with an existing claim triggers an inline lint event: the agent stops the ingest and asks the user to disambiguate before either claim is stored authoritatively.

---

## 4. Staleness — the wiki rots if no one actively maintains it

**Problem.** Claims that were true 6 months ago are not true today (job, weight, relationship status, medication, goals). Putting "remember to update" in the schema does not work — Karpathy's gist mentions lint as periodic; thread comment from `dtmoura` explicitly: *"Just putting a 'remember to update...' in claude.md wont do it."* The wiki accumulates outdated truth and starts giving wrong context.

**Policy.** The **Dream cycle** is non-optional and runs nightly per user.

1. **Staleness windows are typed by claim category.**
   - `bio.dob` — never stale
   - `bio.location` — 12 months default
   - `work.employer` — 6 months default
   - `mental.baseline_stressors` — 4 weeks default
   - `physical.weight` — 4 weeks default
   - `nutrition.targets` — 8 weeks default
   - Per-claim override allowed (the agent can mark a fact as "ephemeral, expires in 1 week" or "long-lived, 5 years").
2. **Every claim has a `confirmed_at` and a `staleness_check_due`.** Dream worker scans nightly for claims past their `staleness_check_due` and either:
   - **Soft confirm** — for low-impact claims, just demote confidence one tier and continue.
   - **Surface for re-confirmation** — for high-impact claims (employment, medications, relationship status, big goals), push to the next-session "discussion candidates" queue for the relevant agent. The agent asks naturally at the next sensible moment.
3. **Contradictions reset the clock.** A new ingest that supersedes an existing claim creates a `superseded-by` edge, marks the old claim with an `expired_at` timestamp, and the new claim becomes canonical.
4. **Archive, never delete.** Stale and superseded claims are demoted through **retention classes** (`hot` → `warm` → `cold`, per ADR-0008): still queryable for historical context ("what was the user's job last year?") but excluded from default retrieval. With bitemporal claims (`valid_at`/`invalid_at` + `recorded_at`), supersession is just setting `invalid_at` — history reconstruction is a query.
5. **Dream produces discussion candidates as output.** This is the link to the "conversation partner, not answering machine" pillar — the proactive topics queue per agent is populated from staleness flags, drift, cross-domain signals, and goal-progress gaps. See [`memory/README.md`](./README.md).

---

## 5. Overfitting — weak signals become "truth" (added 2026-06-10)

**Problem.** The system derives a conclusion from too little evidence and immediately treats it as fact — the "YouTube algo" failure: open one video, the algorithm decides you love that content. For a coach the stakes are worse: one offhand remark becomes "user has anger issues" or "user loves running," silently shaping coaching. The dual failure: concluding from signals that are **too few** or **too spread out** (running mentioned twice in a year = practically useless), and acting on *any* inferred conclusion the user never sanctioned.

**Policy.** The **hypothesis lifecycle** ([ADR-0009](../decisions.md#adr-0009--memory-hypothesis-lifecycle-for-inferred-conclusions)):

1. **Stated ≠ inferred.** Direct user statements enter as `confirmed`. System-derived patterns enter as `hypothesis` — never treated as truth, **invisible to retrieval and node bodies** until graduated.
2. **Evidence floor** before a hypothesis may even form: enough independent episodes, clustered in time, from more than one context (thresholds eval-tuned). Below the floor → nothing is concluded at all.
3. **Graduation through conversation, evidence shown.** The agent raises it naturally and presents the supporting episodes; the user confirms / rejects / nuances. Rejected hypotheses are **retained** so Dream can't re-derive them from the same evidence (anti-nag).
4. **Sensitivity split.** Low-stakes preferences may auto-graduate on strong evidence; anything identity-adjacent or sensitive (mood/anger patterns, health, relationships) always requires user confirmation.
5. Hypotheses surface only via the Dream pass's **"to clarify" list** and per-agent discussion candidates.

---

## Summary policy — the LLM's job vs the human's

- The agents (during normal conversation) write claims and edges, resolve identities at ingest, and respect the edge-type whitelist.
- The Dream worker (background) handles all dedup-and-merge, level promotion/demotion, contradiction surfacing, staleness flagging, hypothesis mining (above the evidence floor only), and the proactive-topic + "to clarify" queues.
- The human (the user) confirms ambiguous merges, resolves contradictions when surfaced, updates stale facts when asked, and confirms/rejects hypotheses (shown with their evidence). They do not edit the wiki directly — **corrections are agentic**: the user tells the app, and the standard ingest pipeline updates claims and reprojects pages (ADR-0008).
