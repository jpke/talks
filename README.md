# Programming Is Becoming Knowledge Management

**A 15-20 min lightning talk on AI-assisted development — tips, patterns, and the workflows that compound**

---

The job has moved from writing syntax to curating context. Orchestration, skills, specs, and knowledge bases are the new unit of work — the code is a byproduct. This deck walks through the patterns that have actually compounded over a year of daily AI-assisted development: how to structure an orchestrator + sub-agent workflow, how to build a reusable skill library, and how spec-driven planning pays for itself on the first project. Audience is technical peers who are already using AI tools and want to push further.

## How to use this deck

This is a click-through markdown deck. Start at slide 1. Each slide has prev/next navigation at the bottom. The speaker notes live in [speaker-notes.md](speaker-notes.md) and cover what to actually say on each slide.

## Table of Contents

### Open

- [Slide 1 — Title](slides/01-title.md) — Talk title, speaker, framing
- [Slide 2 — The Shift](slides/02-shift.md) — From writing syntax to curating context for agents

### Theme 1: The Orchestrator Pattern

- [Slide 3 — The Orchestrator Pattern](slides/03-orchestrator-picture.md) — Orchestrator at top, sub-agents fanning out below
- [Slide 4 — Tiered Intelligence](slides/04-tiered-intelligence.md) — Match model tier to task complexity (Haiku / Sonnet / Opus)
- [Slide 5 — Sub-Agent Flavors](slides/05-sub-agent-flavors.md) — Generalized pools vs. specialized personas
- [Slide 6 — Uncorrelated Context](slides/06-uncorrelated-context.md) — Subs run in their own context window; pollution stays contained

### Theme 2: Compound Engineering via Skills

- [Slide 7 — The Compound Thesis](slides/07-compound-thesis.md) — Every project should make the next one easier
- [Slide 8 — The Skill Lifecycle](slides/08-skill-lifecycle.md) — Pull, write, update, prune — how skills stay sharp
- [Slide 9 — Skill Examples](slides/09-skill-examples.md) — TestFlight deploys, test validity checks, landing page scaffolds
- [Slide 10 — Karpathy's LLM Wiki](slides/10-karpathy-llm-wiki.md) — The natural next step: an LLM-maintained knowledge base

### Theme 3: Spec-Driven Development + Iterative Planning

- [Slide 11 — Planning Is the Leverage](slides/11-planning-leverage.md) — More upfront planning = cheaper, faster, higher first-try success
- [Slide 12 — SDD Workflow](slides/12-sdd-workflow.md) — Intent to shaping questions to spec to parallel execution waves
- [Slide 13 — The Living Spec](slides/13-living-spec.md) — Delta-merge feature specs into a system spec that becomes load-bearing context
- [Slide 14 — RAG vs. Agentic Grep](slides/14-rag-vs-grep.md) — Why most AI coding tools chose grep over vector search

### Sprinkles

- [Slide 15 — Fake Tests](slides/15-fake-tests.md) — Agents write tests that pass for the wrong reasons; how to catch them
- [Slide 16 — Isolation + YOLO Mode](slides/16-isolation-yolo.md) — Permission models from reckless to bulletproof
- [Slide 17 — Staying Current](slides/17-staying-current.md) — Who to follow, what to read, and the daily-use rule

### Close

- [Slide 18 — Takeaways](slides/18-takeaways.md) — Five things to take home

---

## References

- **Karpathy LLM Wiki Gist** — [gist.github.com/karpathy/442a6bf555914893e9891c11519de94f](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- **OpenSpec** — [openspec.pro](https://openspec.pro) | [github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)
- **Greptile blog (RAG vs grep)** — [greptile.com/blog/semantic-codebase-search](https://www.greptile.com/blog/semantic-codebase-search)
- **"Why Grep Beat Embeddings" (Augment / jxnl)** — [jxnl.co/writing/2025/09/11/why-grep-beat-embeddings-in-our-swe-bench-agent-lessons-from-augment/](https://jxnl.co/writing/2025/09/11/why-grep-beat-embeddings-in-our-swe-bench-agent-lessons-from-augment/)
- **Boris Cherny on Latent Space (May 2025)** — Agentic search beats RAG: *"outperformed everything, by a lot"*
- **Andrew Ng's The Batch** — [deeplearning.ai/the-batch/](https://www.deeplearning.ai/the-batch/)
- **Every / Compound Engineering** — framing for skills-as-compounding-knowledge

---

[Start -->](slides/01-title.md)
