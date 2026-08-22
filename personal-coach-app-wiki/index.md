# index.md — wiki catalog

Every page in the wiki, with a one-line summary. Update this whenever you add or split a page.

## Top-level

| Page | Summary |
| ---- | ------- |
| [`README.md`](./README.md) | Human orientation; how to use this wiki in a new chat |
| [`AGENTS.md`](./AGENTS.md) | Roster of agents — current and planned. (Note: on this case-insensitive filesystem `AGENTS.md` and `agents.md` are the same file; the roster lives here.) |
| [`log.md`](./log.md) | Chronological session log |
| [`vision.md`](./vision.md) | The follow-through goal, who it's for, the two-layer model (domain substance + adherence spine), and the daily-session loop |
| [`onboarding.md`](./onboarding.md) | Onboarding & early sessions: demonstration-first trust, the reflect-and-confirm loop, discovery weighting, explore-many-commit-one |
| [`glossary.md`](./glossary.md) | Project-specific terms (claim, projection, hypothesis, pinned core, why-chain, …) |
| [`decisions.md`](./decisions.md) | ADR-style decisions made so far, with rationale (ADR-0001…0014) |
| [`pushback.md`](./pushback.md) | Where the LLM argues against the human's chosen direction, with proposals |
| [`open-questions.md`](./open-questions.md) | Undecided items (+ resolved-for-the-record table) |

## memory/ — the app's central cross-agent memory subsystem

| Page | Summary |
| ---- | ------- |
| [`memory/README.md`](./memory/README.md) | The two-layer model (claims + projected wiki tree), diagram, operations (ingest/query/lint/dream), storage on Supabase |
| [`memory/taxonomy.md`](./memory/taxonomy.md) | Starter domain/subdomain skeleton (incl. `/coaching/` procedural memory) and extension pattern |
| [`memory/hard-problems.md`](./memory/hard-problems.md) | Identity, Level, Relationship, Staleness, Overfitting — explicit policies |
| [`memory/retrieval.md`](./memory/retrieval.md) | The read path: four tiers, packet assembly, write-for-read co-design, self-improving trace loop |
| [`memory/observability-evals.md`](./memory/observability-evals.md) | Why-chain trace tables + the three eval suites (ingestion / dream / retrieval) with edge-case matrices |
| [`memory/access-model.md`](./memory/access-model.md) | Cross-agent permissions, private domains, crisis override |

## External (not in this folder but worth knowing about)

| Artifact | Where | Summary |
| -------- | ----- | ------- |
| Initial architecture canvas | `canvases/mental-health-agent-design.canvas.tsx` | First-pass research + topology canvas (predates current direction; see `pushback.md` for what's changed) |
| Karpathy LLM-Wiki gist | https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f | Source pattern for this wiki and inspiration for the app's memory subsystem |
