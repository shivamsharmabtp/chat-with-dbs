# personal-coach-app-wiki — project wiki

A discussion knowledge base for the **personal coach** app: a personal AI coach that delivers real mental, physical, and nutritional coaching *and* — because it knows your whole life — keeps you **following through** on it. Two layers: domain substance + an adherence spine (central memory + a daily-session heartbeat). Financial and career planned (advisory, later). See [`vision.md`](./vision.md).

This wiki is meta — it's *not* the app's user-memory system. It's the persistent context for **planning and building the app**, so any new chat can be brought up to speed without re-deriving everything we've already discussed.

Built using [Karpathy's LLM-wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): I (the human) think, decide, and direct; the LLM does the bookkeeping — drafting pages, cross-referencing, flagging staleness, integrating new info.

## How to use this in a new chat

Paste this whole folder (or attach key files) at the start of the chat. Tell the new agent:

> "Read `personal-coach-app-wiki/README.md`, then `AGENTS.md` for conventions, then `index.md` for the map. We're continuing the project."

That's it. The agent will pull what it needs.

## Entry points

| Want | Read |
| ---- | ---- |
| The 30-second product pitch | [`vision.md`](./vision.md) |
| How onboarding & the first sessions earn trust | [`onboarding.md`](./onboarding.md) |
| The map of the wiki | [`index.md`](./index.md) |
| Project terms explained | [`glossary.md`](./glossary.md) |
| What's been decided | [`decisions.md`](./decisions.md) |
| Where I disagree with current direction | [`pushback.md`](./pushback.md) |
| Open questions | [`open-questions.md`](./open-questions.md) |
| What was discussed and when | [`log.md`](./log.md) |
| The agents we're building | [`agents.md`](./agents.md) |
| The cross-agent memory subsystem | [`memory/README.md`](./memory/README.md) |
| How memory is read per turn | [`memory/retrieval.md`](./memory/retrieval.md) |
| Memory observability + eval suites | [`memory/observability-evals.md`](./memory/observability-evals.md) |

## External artifacts

- Research + initial architecture canvas: `canvases/mental-health-agent-design.canvas.tsx` (in the Cursor workspace, not in this folder)
- Karpathy LLM-Wiki gist: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
