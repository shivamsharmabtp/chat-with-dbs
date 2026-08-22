# glossary.md

Project-specific terms a fresh reader needs. General concepts (Postgres, embeddings, RAG) are out of scope unless we use them unusually. Alphabetical.

| Term | Definition |
| ---- | ---------- |
| **Adherence spine** | The glue layer of the two-layer product model: central memory, daily session, the why, adaptive re-planning, the comeback. See [`vision.md`](./vision.md). |
| **Agentic edit** | The user corrects memory by *telling the app* ("it's a Ford Escape, not the Tesla"); the standard ingest pipeline updates claims and reprojects pages. No direct page editing. See ADR-0008. |
| **Bitemporal** | Every claim tracks two timelines: `valid_at`/`invalid_at` (when true in the user's life) and `recorded_at` (when the app learned it). Enables both "what's true now" and "what did we believe in April". |
| **Claim** | The atomic unit of memory truth: `(subject, predicate, object)` + confidence + status + source event + bitemporal timestamps. Append-only, immutable. Layer 1. See [`memory/README.md`](./memory/README.md). |
| **Daily session** | The app's heartbeat — short, calm, forward-leaning daily check-in that reviews the day as input and adapts tomorrow. See ADR-0007. |
| **Demotion** | Dream-pass collapse of a dead node (no new claims, no links) back into its parent. Inverse of promotion. |
| **Discovery weighting** | Early sessions lean toward learning the user (~70/30 discovery:action at first), shifting toward doing over the first weeks. A ratio shift, never a pure-intake phase — every session returns value. See [`onboarding.md`](./onboarding.md). |
| **Discussion candidates** | Dream output: per-agent queue of proactive topics for the next session (gaps, drift, staleness, cross-domain signals). |
| **Dream pass** | Nightly background worker per active user: identity merges, promotions/demotions, staleness flags, hypothesis mining, trace mining, reprojection. See [`memory/README.md`](./memory/README.md#dream--background-consolidation-nightly-per-active-user). |
| **Evidence floor** | Minimum signal (enough independent episodes, clustered in time, multi-context) before a hypothesis may even be formed. Anti-overfitting. See ADR-0009. |
| **Explore-many-commit-one** | Conversational rule: discuss many plans/approaches (what the user tried, thoughts on alternatives, deeper blockers) but end with a single almost-too-easy next step — the path to the small starting routine. See ADR-0013 / [`onboarding.md`](./onboarding.md). |
| **Hypothesis** | A system-inferred conclusion, quarantined (invisible to retrieval/pages) until graduated through conversation with the user, evidence shown. Statuses: `hypothesis` → `confirmed` / `rejected` (rejected ones retained to prevent re-derivation). |
| **Layer 1 / Layer 2** | Layer 1 = claim spine (source of truth). Layer 2 = wiki node tree (projection the user and agents read). See ADR-0008. |
| **Miss detection** | Automatically flagging a retrieval failure when an agent asks the user something memory already contained. Strongest self-improvement signal. See [`memory/retrieval.md`](./memory/retrieval.md). |
| **Moment of resistance** | The point where the user doesn't want to do the thing (or already stopped) — what the app is famous for handling. See [`vision.md`](./vision.md). |
| **Node** | One page or folder in a user's memory wiki. Body is **projected** (generated from claims), never hand-authored. Tree via `parent_id` (truth) + `ltree` path (fast browse). |
| **Onboarding-as-demonstration** | Trust is earned by *showing* deep listening in the first minutes of the first session, not by explainer screens; explanation is dripped in context; the trust ask follows the demonstrated value. See ADR-0013 / [`onboarding.md`](./onboarding.md). |
| **Pinned core** | Small set of nodes injected into *every* agent turn unconditionally (identity, the why, active plans, safety flags). Tier 0 of retrieval. |
| **Procedural memory** | Claims about *what coaching works on this user* (vs facts about their life). Lives under `/coaching/`. Populated only via the hypothesis lifecycle. |
| **Projection** | Generating a node's readable body by summarizing the claims beneath it. Fix the claim once → every page that renders it updates. |
| **Promotion** | Dream-pass split of an overgrown node into a folder: claims partition into children; the folder body becomes an auto-generated overview linking them. |
| **Reflect-and-confirm loop** | The coach restates the user's fuzzy experience in sharper words and confirms ("exactly that"). Doubles as the ingest surface: a confirmed restatement enters as a stated claim with the confirmation turn as provenance. See [`onboarding.md`](./onboarding.md). |
| **Retention class** | `hot` (default retrieval pool) / `warm` (drill-down only) / `cold` (archived). Demotion path for aging claims and traces. Archive, never delete. |
| **Salience gate** | Ingest filter deciding what becomes a claim. Leans toward remembering: borderline content stored at low confidence with expiry. |
| **Stated vs inferred** | Stated = user said it directly (enters `confirmed`). Inferred = system-derived pattern (enters `hypothesis`). See ADR-0009. |
| **To-clarify list** | Dream output: queue of outdated / conflicting / unsure / hypothesis items, drained naturally in sessions. |
| **Why-chain** | Observability rule: every artifact carries a trace explaining it; any response or belief is walkable back to the original turn text. See [`memory/observability-evals.md`](./memory/observability-evals.md). |
| **Why (the)** | The user's identity-level motivation captured at onboarding; the headline coaching move at resistance moments ("why-reconnection"). |

## Acronyms

| Acronym | Expansion | Notes |
| ------- | --------- | ----- |
| ADR | Architectural Decision Record | [`decisions.md`](./decisions.md) |
| RLS | Row-Level Security | Supabase/Postgres per-user isolation + agent scopes (ADR-0012) |
| RRF | Reciprocal Rank Fusion | Rank-position merge of vector/keyword/entity result lists; no score normalization (ADR-0010) |
| C-SSRS | Columbia Suicide Severity Rating Scale | Basis for the scripted crisis flow (ADR-0001) |
