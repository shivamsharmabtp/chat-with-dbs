# memory/observability-evals.md — the why-chain and the three eval suites

The memory subsystem is **observability- and evals-first from day 1** ([ADR-0011](../decisions.md#adr-0011--memory-observability--evals-first-the-why-chain)). Governing rule, set by the human (2026-06-10):

> Everything needs to be traceable/observable. Nothing should happen where you don't know the "why". Debugging will be done by an agent (Cursor) over the stored traces — so the traces must contain everything needed to find any issue.

## The why-chain

**Rule: no pipeline step produces an artifact without producing a trace row explaining it.** All traces live in the same Postgres as the memory itself, so debugging = SQL.

| Table | Written on | Contains |
| ----- | ---------- | -------- |
| `ingest_trace` | every ingest | turn text → extracted claims, salience verdicts (**including what was rejected and why**), alias resolutions, contradiction checks, LLM call ref |
| `dream_action` | every Dream mutation | action type (merge / promote / demote / staleness / hypothesis / expiry / …), input claim/node IDs, **evidence + reasoning text**, output IDs — grouped under a `dream_run` |
| `retrieval_trace` | every turn | query, per-tier candidates with scores, final packet, token count, **what the agent actually used** |
| `node_version` | every body regeneration | rendered body + claim-set snapshot + prompt ref that produced it (also gives instant page-level diffs) |
| `llm_call` | every model call | prompt/response pointers, model, tokens, latency, cost |

A `turn_id` propagates through all of them, so the chain is walkable in both directions:

```mermaid
flowchart LR
  R[agent response] --> P[retrieval_trace packet] --> N[node_version] --> C[claims] --> E[source_event] --> T[original turn text]
```

*"Why did the coach say this?"* → walk left-to-right. *"Why does memory believe this?"* → start at the claim, walk right. Dream merges, expirations, and salience rejections all carry recorded reasoning — nothing silent.

Bonuses that fall out: per-user **cost accounting** (sum `llm_call`), and **the traces are the eval substrate** — evals are replays + assertions over the same tables production writes. One machinery for debugging and testing. (Retention tiers apply to traces too.)

## The three eval suites

Each suite = **fixtures** (synthetic user transcripts / seeded memory states) + **golden expectations** + assertions, runnable CI-style on every change to a prompt, threshold, or pipeline. The edge-case matrices below are the starting set — **every production bug becomes a fixture.** All tunable parameters (hypothesis evidence floors, salience gate, promotion thresholds, token budget, junk-ratio target) are calibrated here, not guessed.

### Suite A — Ingestion

*Given a conversation turn + existing memory state → assert the claims extracted (and not extracted).*

| Case | What's asserted |
| ---- | --------------- |
| Atomicity | Tangled sentence → N separate self-contained claims; no pronouns/relative dates |
| Salience — subtle signal in noise | Casual chat contains one durable fact (e.g. an insurance detail) → it's caught |
| Salience — big but unimportant | Long story about a friend's dog → little/nothing stored, or low-confidence + TTL |
| Lean-toward-remembering | Borderline content → stored low-confidence with expiry, **not** dropped |
| Negation / cessation | "I don't run anymore" → invalidates old claim; doesn't create "runs" |
| Back-dated facts | "Changed jobs back in March" → `valid_at` = March, `recorded_at` = now |
| Correction flow | "It's a Ford Escape, not the Tesla" → old invalidated, new inserted, node regenerates |
| Restatement | Same fact again → strengthens existing claim (confidence/freshness), no duplicate |
| Alias resolution | "Riya Sharma" with existing "Riya" → resolves or queues merge candidate; genuinely new name → new entity |
| Contradiction at ingest | "Ate chicken" vs `vegetarian` → clarify-before-store path triggers |

### Suite B — Dream

*Given a seeded memory state → run a Dream pass → assert actions taken and NOT taken.*

| Case | What's asserted |
| ---- | --------------- |
| Promotion timing | Node over threshold → splits into folder with correct partitions + overview linking children; node under threshold → untouched |
| Demotion | Dead stub (no claims, no links, months idle) → collapses into parent |
| True merge / false merge | Riya = Riya Sharma merges; **two different people named Riya don't** |
| Staleness windows | Claims past their category window flagged; fresh ones not |
| **Hypothesis floor** | Running mentioned 2×/year → **no hypothesis**; anger Nx within a month → hypothesis created, routed to "to clarify", **absent from retrieval** |
| Rejected-hypothesis memory | Previously rejected pattern + same old evidence → not re-derived |
| Summary faithfulness | Every sentence in a regenerated body traces to ≥1 claim; zero hallucinated facts; invalidated claims absent |
| Idempotency | Dream run twice on unchanged state → zero actions the second time (no churn) |
| To-clarify quality | Outdated / conflicting / unsure items present; non-issues absent |

### Suite C — Retrieval

*Given memory + an incoming message → assert the context packet.*

| Case | What's asserted |
| ---- | --------------- |
| Needle recall | Fact stored months ago surfaces on the relevant turn (knee injury → "should I train today?") |
| Precision / junk ratio | Irrelevant nodes excluded — measure %-of-packet-unused; target eval-tuned, driven down over time |
| Temporal query | "What did we believe in April" → April-correct answer (bitemporal) |
| Exact terms | Medication name, "Riya", "C25K" retrieved (keyword/entity path where pure vector fails) |
| Cross-domain | Trainer turn pulls the relevant `mental.*` summary when mood is the real context |
| Pinned core | Present on **every** turn, regenerated-fresh |
| Quarantine | `hypothesis`-status claims never appear in packets |
| Budget | Packet ≤ token cap; ordered pinned → structured → searched |
| Pull tools | `get_claim_history` returns the correct dated sequence; `read_node` respects access scopes |
| Miss detection | Agent asks for a fact memory already holds → flagged as retrieval failure in the trace |

### Suite metrics

Recall + precision per suite, zero-regression on goldens, plus the production-mirroring metrics (junk ratio, miss rate, probe pass rate from [`retrieval.md`](./retrieval.md#self-improvement--trace-mining-not-query-path-ml)).
