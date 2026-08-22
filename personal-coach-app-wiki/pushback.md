# pushback.md — live disagreements with the chosen direction

The human is the decider; the LLM disagrees here and is recording it so the disagreement isn't forgotten. Each item: what was chosen, why I'd argue against it, and what I'd propose instead.

If the human revisits any of these later, the rationale is here.

---

## 1. "User picks agent" — real frictions and a soft-routing compromise

> **2026-06-08 update:** The follow-through goal ([ADR-0007](./decisions.md#adr-0007--app-goal-follow-through-coach-two-layer-model)) **reinforces this pushback**. The **daily session** is now the primary surface, and "getting your life together" is inherently cross-domain — so a one-agent-at-a-time picker fights the core. ADR-0003 is flagged "under tension" pending the technical/UX discussion.

**Chosen:** [ADR-0003](./decisions.md#adr-0003--user-picks-the-agent-no-router). User opens the app, picks an agent (Mental Health / Trainer / Dietician), talks to that agent directly.

**Why I'd argue against:**

1. **Self-classification is hard for the actual problems.** "I haven't been sleeping" — is that mental, physical, or nutritional? "I'm tired all the time" — same. In practice, problems are often two or three domains at once. Asking the user to classify forces them to know the answer before they ask the question.
2. **Therapeutic alliance is fragile.** In mental-health especially, switching "people" for related problems breaks the felt sense of being known. "Tell the trainer about your stress so they can program around it" feels different than "tell your coach."
3. **Friction.** Every interaction starts with a picker. Compare to the one-box ergonomics of ChatGPT — that's the bar for "I'll open this when I have 90 seconds."
4. **Cross-domain insights are lost.** The Trainer never gets the chance to notice that the user's recent journal entries suggest a deload week is the right call.

**What I'd propose instead:**

A **soft-routing compromise**, *additive* to "user picks agent" — does not require building a Concierge agent:

- The home screen has the per-agent picker (as planned).
- It also has a **one-box "talk to your coach"** input. On first turn, a tiny classifier picks the right agent and opens that surface. Like a generic search bar.
- Inside any agent, if the user's message clearly belongs elsewhere, the active agent shows a soft inline nudge: *"This sounds more like a sleep question — want me to hand off to your Trainer?"* User retains full control; one tap accepts.
- Zero orchestration. Just a classifier + a nudge.

**Cost to add:** small. **Cost to retrofit later:** medium (UI changes, classifier built, nudge UI patterns). Worth thinking about before v1 ships.

---

## 2. "Postgres + pgvector only" — loses the transparency feature of Karpathy's pattern

> **2026-06-10 update: adopted.** [ADR-0008](./decisions.md#adr-0008--memory-two-layer-model--claims-truth--projected-wiki-tree-view) makes the user-browsable wiki view core to the design, and goes further than proposed here: the user not only *sees* the memory, they correct it **agentically** (tell the app "this is the new reality" → the standard claim pipeline updates everything), and every sensitive inferred conclusion is confirmed *with* them before becoming true ([ADR-0009](./decisions.md#adr-0009--memory-hypothesis-lifecycle-for-inferred-conclusions)). The nightly markdown-export idea below remains optional/open (user export format, see [`open-questions.md`](./open-questions.md)).

**Chosen:** [ADR-0005](./decisions.md#adr-0005--storage-postgres--pgvector-only). Wiki pages stored as Postgres rows with pgvector for retrieval. No filesystem, no markdown files on disk.

**Why I'd argue against (partly):**

Karpathy's pattern has two distinct value props that get conflated:

1. **Compounding knowledge** (wiki grows over time, doesn't re-derive everything per query). **Postgres delivers this fine.**
2. **Human transparency** ("open Obsidian, see what the LLM thinks about you, click around the graph, catch hallucinations"). **Postgres does NOT deliver this** out of the box — the user has no way to see what's stored about them.

This second value prop matters more for a personal-coach app than for a research wiki, because the user is the subject of the data. "What do you think about me?" is a question users *will* ask, and silent opacity is what gets mental-wellness apps in the news. (Mozilla's 2026 audit of 32 mental-health apps: 25 failed basic privacy/transparency standards.)

A secondary concern: LLM tools are most natural at file ops. A wiki-via-DB needs custom tools for every read/write — slightly more friction at the agent layer, slightly less general-purpose.

**What I'd propose instead:**

Keep Postgres + pgvector as the source of truth. **Additively** ship a **"What we know about you"** view in-app that renders the central wiki as browsable, plain-language markdown pages, organized by domain. User can read, export, request deletion of any page, and see freshness/source for any claim.

This gives you Karpathy's transparency value at modest UI cost without giving up the DB's transactional and operational simplicity.

Optional second move: a nightly export job that materializes the wiki as actual markdown files into a private S3 bucket or git repo, for backup and for the user's data-export rights under GDPR / DPDP / CCPA. Easy if you do it from day one, painful to add at year two when there are 100k users.

---

## 3. "Activation chat per agent" — with central memory, this is redundant

> **2026-06-08 update:** Effectively adopted in direction. [ADR-0007](./decisions.md#adr-0007--app-goal-follow-through-coach-two-layer-model) sets onboarding as a single warm intro that captures the **why** + produces a **small starting routine**, with per-agent micro-activations on top — the two-tier structure proposed below.
>
> **2026-08-01 update: shape fixed.** [ADR-0013](./decisions.md#adr-0013--onboarding-convince-by-demonstration-reflective-listening-first) blends the base tier into the first session's conversation (demonstration-first, reflect-and-confirm loop); micro-activations read memory first and follow the same style. See [`onboarding.md`](./onboarding.md).

**Chosen:** [ADR-0006](./decisions.md#adr-0006--activation-chat-per-agent-on-onboarding). Each agent runs its own intro chat when first activated.

**Why I'd argue against:**

Central memory (ADR-0004) means facts are stored once. Per-agent activations will overlap massively on the shared facts (age, occupation, sleep baseline, dietary preferences, stress baseline, big life events). The user ends up doing N onboarding chats that repeat themselves — exactly the friction central memory was supposed to eliminate.

Concretely: imagine the user activates Trainer first, answers 12 questions, then activates Mental Health two weeks later. The mental-health agent already knows their job, schedule, sleep, exercise — but if it has its own standalone activation, it'll ask all of those again because the activation flow is local to the agent, not aware of what's already in memory.

**What I'd propose instead:**

Two-tier onboarding:

1. **Base onboarding** at app start. ~5 minutes. Broad high-signal questions across all domains — designed to bootstrap the central memory with enough that any agent activated later has *something*. Friendly, conversational, can be paused/resumed. Output: a populated base profile.
2. **Per-agent micro-activation** on first open of each agent. 1–2 minutes max. The agent **reads central memory first**, then asks only the gaps it specifically needs (Trainer: injuries, equipment access, training history; Dietician: intolerances, kitchen access, cooking time; Mental Health: current top stressors, prior therapy experience, what brought them to the app).

The user never repeats themselves. Each agent feels like it already knows them (because it does). Net onboarding time is *less* than per-agent activation, despite there being a base step.

---

## 4. (Watch list — not a disagreement yet) "Tons of tools per agent"

Not pushing back, just flagging: "tons of tools" is the right instinct but the wrong slogan. The thing that matters is **right tools per agent**, with each tool encoding real field knowledge. A workout-generator tool that doesn't model recovery isn't a workout tool. A meal-plan tool that doesn't honor intolerances is a liability. As we design specific agents, the criterion is: *does this tool encode something a non-expert user wouldn't know?* If yes, build it. If no, it's just a prompt — collapse it.

Worth a separate discussion when we design any specific agent.
