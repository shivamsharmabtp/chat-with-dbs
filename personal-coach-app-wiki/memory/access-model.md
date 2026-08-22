# memory/access-model.md — cross-agent permissions

The central memory's power *and* its risk: every agent can in principle see everything. Without a model, the dietician sees therapy session notes, the trainer sees crisis flags, the (future) financial advisor sees medications. Some of that is good cross-domain signal; some of it is a privacy violation users will feel viscerally.

This page defines the **lightweight model** — chosen over a heavy per-domain access matrix because at MVP, simpler is right. Heavy can come later.

## The default

- **Default reads: all agents can read all wiki pages and the profile.** Cross-domain signal is the product.
- **Default writes: each agent writes only to its domain.** A trainer can't silently update `/mental/baseline.md`; it can write to `/physical/` and `/lifestyle/`. (See per-agent write scopes below.)
- **The episodic log is read-all, write-own.** Each agent writes its own session events; any agent can read another's (the trainer wants to know the mental-health session 2 days ago flagged high stress).

## Per-agent write scopes (launch)

| Agent | Owns writes to | Reads | Notes |
| ----- | -------------- | ----- | ----- |
| Mental Health | `/mental/**`, `/personal/identity.md`, `/events/*` (mental events) | All | Owns crisis flags; can write a "user disclosed X" event to `/events/` |
| Physical Trainer | `/physical/**`, `/lifestyle/schedule.md` (workout slots only), `/events/*` (injuries, big training events) | All | |
| Dietician | `/nutrition/**`, `/lifestyle/kitchen.md`, `/events/*` (dietary changes) | All | |

**`/personal/`** is shared-write — any agent can update the foundational person-facts (`bio.md`, `relationships/**`, `work/**`) because they all collect that info during their flows. Identity-resolution (per [`hard-problems.md` #1](./hard-problems.md#1-identity--the-same-thing-gets-written-under-different-names)) keeps it consistent.

**`/events/`** is shared-write — any agent can add timeline anchors. The Dream worker keeps it ordered and deduplicated.

## User-facing privacy controls (the simple set)

The user gets exactly these controls in v1. More can be added later if real users ask.

### 1. Per-domain visibility toggles
A small list in settings: *"Show this to the [Trainer / Dietician / ...]?"* — toggleable per top-level domain.

Example: user toggles off `/mental/` visibility to Trainer. Now the trainer's reads are filtered to exclude `/mental/`. The trainer might notice "I don't have full context here" — that's by design.

Defaults: everything visible to everything except — `/mental/sessions/**` (the per-session detailed notes) is **off by default** for non-mental-health agents. Other agents see mental-health *summaries* (`/mental/baseline.md`, `/mental/patterns.md`) but not the raw session content. This is the single hand-tuned default that matches user expectations.

### 2. Private mode for mental health
A single toggle: *"Private mode."* When ON:
- All new mental-health writes go to a **sandboxed sub-wiki** that only the Mental Health agent sees.
- Sync to the main wiki requires explicit user OK ("Want me to save this so your other coaches know?").
- Pre-existing mental-health pages are NOT migrated; they stay where they were unless the user moves them.

Why this exists: mental-health disclosures are different. Some users will absolutely want their dietician to know they're managing depression; some will absolutely not. Both are valid. The default (sessions hidden but summaries shared) covers the middle; private mode covers the cautious end.

### 3. Crisis override
A user-visible policy stated up front (in onboarding and in the privacy page):

> If the safety subsystem detects crisis signals, *any* agent the user is talking to can read the most-recent mental-health context regardless of privacy settings, and the safety / crisis flow activates. This is non-negotiable for user safety.

This is the one exception to the user-control rule. Stated openly, in plain language, with the rationale. Users have not complained about this kind of override when it's transparent; they complain when it's hidden.

### 4. "What we know about you" — the transparency surface
Not a privacy control, but a privacy *feature*: a browsable in-app view of the central wiki (see [`pushback.md` #2](../pushback.md#2-postgres--pgvector-only-loses-the-transparency-feature-of-karpathys-pattern)). The user can read any page, see the source events that populated it, request deletion, and see freshness per claim. Without this, the lightweight model above is opaque — and users distrust opacity. With it, the lightweight model is trustworthy.

## What we are NOT building at MVP (and what would trigger it)

- **Per-page ACLs.** Overkill. Users don't want to manage per-page settings. *Triggered if:* real users ask for finer control than per-domain toggles.
- **Multi-account / shared / family wikis.** No. Single user, single account. *Triggered if:* product pivots.
- **Audit log of agent reads.** Not at MVP — agents read on every turn; the log would be huge and uninteresting. *Triggered if:* regulatory requirement (e.g. EU MDR if positioning shifts), or a real privacy incident.
- **Differential privacy / noise injection.** Not relevant at this scale. *Triggered if:* aggregating across users for ML — out of scope.

## How this is enforced

Mechanically (later, when implementing):
- Read tools (`get_wiki_page`, `search_wiki`, `get_profile_field`) take the calling agent's identity and filter results against the user's visibility config.
- Write tools (`upsert_wiki_page`, `add_event`, `add_edge`) check the agent's write scope; a scope violation throws (no silent failures).
- Private-mode mental-health writes go to a separate logical wiki namespace; sync events are explicit user-confirmed actions.

## Open questions

- Should the user be told *which* agents have read a given page in the last week (a soft audit trail)? Could be a tile on the transparency page. Useful, or creepy?
- Should we offer "redacted summaries" — a third tier between "full visibility" and "no visibility" — where, e.g., the trainer sees `/mental/baseline.md` with specific names/details masked? Probably over-engineering at MVP, but worth noting.
