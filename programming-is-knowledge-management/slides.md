---
theme: seriph
title: Programming Is Becoming Knowledge Management
info: |
  ## A 15-20 min lightning talk on AI-assisted development
  Tips, patterns, and the workflows that compound.
class: text-center
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
mdc: true
---

# Programming Is Becoming Knowledge Management

*Tips and tricks from a year of AI-assisted development*

<div class="pt-12">
  <span class="opacity-70">JP -- May 2026</span>
</div>

<!--
Quick intro -- who I am, what I do day-to-day, the fact that I've been using AI coding tools daily for about a year now.

Frame the talk: this isn't a product demo or a pitch. It's the patterns and workflows I've landed on after a lot of trial and error. Some of it will be obvious to you, some of it might be new, and some of it you'll disagree with. All of that is fine.

The title is the thesis: programming is becoming knowledge management. The code is a byproduct of the context you feed your tools. By the end I want you to walk away with a mental model for how to structure that.
-->

---
layout: center
---

# The Shift

> *"You're not coding less -- you're coding through agents."*

- The job used to be writing syntax
- Now: planning, taste, curating context for agents that write the syntax
- This deck = my workflow + the patterns that actually compound

<!--
A year ago I was writing most of my code by hand and using AI for autocomplete and the occasional "write me a function." That's Level 1 -- it's useful but it's not the game.

Now most of my time goes to planning, curating context, and reviewing output. I'm not coding less -- I'm coding through agents. The syntax is the easy part. The hard part is giving an agent the right context so it produces something correct on the first try.

That reframing -- from "I write code" to "I manage the knowledge that produces code" -- is the thread through this entire talk.

Transition: Before we get into mechanics, one more mental model that makes the rest of this stick.
-->

---
layout: center
---

# Gardener, Not Sculptor

> *Steer growth. Prune ruthlessly. Don't carve from marble.*

- The sculptor mental model: hold the full vision, execute precisely, every chip intentional
- The gardener mental model: **the AI generates the substance** -- you set direction, redirect, prune
- Your job: high-level intent, taste, alignment checks -- not the chisel strokes
- Credit: Dan Shipper / Every -- a framing that's stuck with me

<!--
This is the mental model that unlocked everything else for me. Credit to Dan Shipper at Every who wrote about this -- gardening vs. sculpting.

The sculptor mental model is what we used to do as engineers. You hold the entire design in your head, you start with a blank file, and every line you write is a deliberate chip off the marble. The output is exactly what was in your head, because YOU put it there.

The gardener mental model is what works with AI. The AI is doing the actual generating -- producing the code, the tests, the docs, the implementation. Your job is to set direction, watch what grows, redirect when it goes sideways, and prune ruthlessly. You're cultivating, not carving.

Practically, this means most of your value isn't in the chisel strokes anymore. It's in the higher-level work: what should we build, what's "good" look like, does this output align with the goal. Taste, intent, alignment. The AI handles the substance.

Every slide in the rest of this deck is downstream of this shift in mindset. Orchestrator pattern is gardening at the model level. Skills are gardening at the knowledge level. Specs are gardening at the planning level.

Transition: So what does gardening look like in practice? Let's start with the orchestrator pattern.
-->

---
layout: default
---

# The Orchestrator Pattern

- One frontier model in the main thread = **orchestrator** (Opus 4.7 / equivalent)
- It plans, reviews, talks to me -- never does the grunt work itself
- Sub-agents = workers: they execute, research, implement
- Persona subs bring different lenses to the same problem

<img src="./assets/diagrams/orchestrator.png" class="mx-auto max-h-64" alt="Orchestrator fans out to tiered worker subs and persona subs" />

<!--
Here's the mental model. One frontier model sits in my main conversation thread -- that's the orchestrator. It plans, reviews, talks to me. It never touches implementation directly.

Below it: sub-agents. Workers. They get a brief, they execute, they return results. Think of them as context-less contractors with a well-written SOW.

The orchestrator's job is to decompose work, dispatch it, and synthesize results. My job is to give the orchestrator good context and make judgment calls it can't make on its own.

This isn't theoretical -- this is how I work in Claude Code every day. The orchestrator spawns sub-agents for research, implementation, testing, and review in parallel.
-->

---
layout: default
---

# Tiered Intelligence (The Cost Lever)

> *Don't pay Opus prices for a rename.*

<v-click>

- **Haiku** -- trivial / mechanical (file renames, formatting, boilerplate)

</v-click>
<v-click>

- **Sonnet** -- standard implementation (feature work, test writing, refactors)

</v-click>
<v-click>

- **Opus** -- gnarly architecture, debugging, planning

</v-click>

- Match model tier to task complexity; let the orchestrator decide

<!--
Not every task needs a frontier model. You've got three tiers of intelligence available, and the cost difference is significant.

Haiku for mechanical work -- renaming variables, formatting, simple transformations. Fast and cheap. You don't pay Opus prices for a rename.

Sonnet for standard implementation -- writing functions, building features, most day-to-day coding.

Opus for the hard stuff -- architecture decisions, debugging tricky issues, planning complex workflows.

The orchestrator itself should be the most capable model you have, because its judgment on task decomposition cascades into everything below it. But the workers? Match them to the job.

Transition: Now, those sub-agents come in two flavors, and which one you reach for depends on what you're trying to do.
-->

---
layout: two-cols
---

# Two Flavors of Sub-Agent

### Generalized + Tiered

- Haiku / Sonnet / Opus pools
- Orchestrator briefs them with full context for a specific task
- Use these for **execution**

::right::

<div class="pt-12">

### Specialized Personas

- Strategist, Critic, Growth, Technical, Legal, Product
- Same problem, different lenses -- they disagree with each other by design
- Use these for **exploring the idea space**

</div>

<!--
Flavor one: generalized, tiered workers. The orchestrator writes them a detailed brief with full context, picks the right model tier, and sends them off to execute. This is your bread and butter for implementation.

Flavor two: specialized personas. I run a team of six -- strategist, critic, growth, technical, legal, product -- that bring different lenses to the same problem. They're not for execution. They're for exploring the idea space and stress-testing decisions.

The key insight: use generalized agents when you know what to build and need it done. Use persona agents when you're not sure whether to build it or how to approach it. They'll disagree with each other, and that's the point.
-->

---
layout: default
---

# The Real Superpower: Uncorrelated Context

- Sub-agents run in their own context window
- Pollution doesn't leak back to the orchestrator
- Orchestrator stays sharp longer, costs less per turn
- **Offload anything verbose:** searches, builds, multi-file edits, validation
- Think of it as memory management -- the orchestrator is your main thread, subs are your worker threads

<!--
This is the slide that changed how I think about context windows. Sub-agents run in their own context. When one goes on a long search through a codebase, or reads 50 files, or produces verbose output -- that pollution stays in its window, not mine.

The orchestrator stays sharp longer because it never accumulates the noise of execution. It only sees summaries and results.

Practical rule: offload anything verbose. Searches, builds, multi-file edits, validation runs -- all of that goes to subs. Your main thread stays lean and focused on decisions.

This is also a cost lever. A cluttered context window means more tokens per turn, which means higher cost and slower responses. Sub-agents are disposable. Spin them up, get the result, move on.

Transition: Okay, so you've got the orchestrator pattern. But here's the thing -- none of that compounds unless you capture what you learn. That's where skills come in.
-->

---
layout: center
---

# The Compound Thesis

> *Every project should make the next one easier.*

- Credit: Every / "Compound Engineering"
- The artifact that compounds isn't code -- it's the **knowledge an agent can load on demand**
- Skills are how I store that knowledge
- Code is the output. Skills, specs, and curated context are the assets.

<!--
There's a concept from the newsletter Every called "compound engineering." The idea is simple: every project should make the next one easier. If you finish a project and the only artifact is the code, you've left value on the table.

The artifact that compounds isn't the code -- it's the knowledge an agent can load on demand. How to deploy this kind of app. How to structure this kind of test. What pitfalls exist in this domain. That's the stuff that saves you hours on project N+1.

I store that knowledge in skills -- markdown files with instructions, patterns, and decision logic that an agent loads when it needs them. Think of them as reusable playbooks.
-->

---
layout: default
---

# The Skill Lifecycle

- **Pull from upstream** when relevant -- vet for safety first (a second model cross-check is cheap)
- **Have the agent write its own** skill, sometimes inspired by upstream
- **Skills evolve** as I figure things out: TestFlight workflow, Swift patterns, security checks, ASO metadata, reusable implementation patterns
- **Periodically prune and consolidate** -- have an agent do it; sprawl is the enemy

<!--
Skills aren't static. They have a lifecycle. You pull them from upstream if someone's published something relevant -- but you vet them for safety first. I sometimes have a second model cross-check, since free tiers make second opinions cheap.

More often, the agent writes its own skill after we've figured something out together. "That deployment workflow we just did? Encode it." Now it's reusable.

Skills update over time. My TestFlight skill has been through dozens of iterations as I've discovered edge cases. The key is treating them like living documents, not write-once artifacts.

And you prune. Periodically I have an agent audit the skill library and consolidate. Sprawl is the enemy -- if you have three overlapping skills, an agent will load all three and get confused.

Transition: Let me make this concrete.
-->

---
layout: default
---

# What This Actually Looks Like

- **TestFlight skill** -- one skill now ships every iOS app in the portfolio. Auto-detects scheme, bumps build, archives, uploads.
- **Test-validity skill** -- catches "tests that pass for the wrong reasons" (mocked values, trivial round-trips, false coverage)
- **iOS landing-page skill** -- spins up `<app>.<my-domain>.com` end-to-end: Astro pages, subdomain config, privacy policy, terms

### The pattern

Figure it out once. Encode it. Reuse across N projects.

<!--
Example one: I have one TestFlight deployment skill that ships every iOS app in my portfolio. Different apps, different configs, one skill. It handles scheme detection, build numbering, archiving, and upload. I wrote it once and have used it dozens of times.

Example two: a test-validity skill. I'll come back to this in the sprinkles section, but the short version is that agents will write tests that pass for the wrong reasons, and this skill catches them before they land.

Example three: an iOS landing-page skill. I say "this app needs a marketing page" and it scaffolds the whole thing on a subdomain of my landing-page host -- Astro page, privacy policy, terms of service, DNS config.

The pattern is always the same: figure it out once, encode it, reuse across N projects. That's the compound part.
-->

---
layout: default
---

# Karpathy's LLM Wiki

> *"Share ideas, not apps."*

- April 2026 -- Karpathy published a personal "wiki" maintained by an LLM, not a human
- Source: [karpathy/llmwiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (~17M views)
- Three layers:
  - `/raw` -- immutable source material
  - `/wiki` -- LLM-curated markdown with cross-links
  - Schema / constitution file -- governs how the LLM organizes and updates
- Compounds knowledge instead of re-deriving via RAG every session
- I haven't built mine yet -- on the roadmap. Skills are the smaller cousin of this idea.

<!--
In April 2026, Karpathy published a gist -- it's gotten around 17 million views -- describing a personal "wiki" that an LLM maintains for you.

Three layers: raw sources go in untouched, the LLM curates them into a structured wiki with cross-links, and a schema file governs how it organizes everything.

The key idea: instead of re-deriving knowledge from raw sources via RAG every time you ask a question, you compound it. The wiki gets smarter over time because the LLM is actively maintaining it.

I haven't built mine yet -- it's on the roadmap. But my skill library is the smaller cousin of this idea. Skills are manually curated knowledge that agents load on demand. Karpathy's wiki is the fully automated version.

Transition: Skills capture what you've learned. But how do you plan the work in the first place? That's theme three.
-->

---
layout: default
---

# Planning Is Where the Leverage Is

- One round of planning, looks fine, ship it to implementation...
- ...implementation surfaces problems, agent backtracks expensively
- **More planning up front = cheaper, faster, higher first-try success rate**
- Iterative planning (credit: Jeffrey Emanuel): once a plan is written, spin up sub-agents (or different models, or a different harness) to critique it, then loop the fixes in
- 3-5 critique rounds before writing any code

<!--
Here's the most expensive mistake I made early on: not planning enough. One round of planning, looks fine, ship it to the agent, and then you watch it go sideways halfway through because it hit an edge case nobody anticipated.

The fix is iterative planning, and I picked this up from Jeffrey Emanuel. Write a plan, then spin up sub-agents -- or a different model entirely -- to critique it. Loop the critiques back in. Do that three to five rounds.

Each round is cheap. A few minutes, a few thousand tokens. But by round three or four, the plan has been stress-tested from multiple angles. The implementation agent gets a much cleaner brief, and the first-try success rate goes way up.

Plans are cheap. Backtracks are expensive. I'd rather spend twenty minutes planning than two hours debugging an agent that went down the wrong path.
-->

---
layout: default
---

# My SDD Workflow

- Started with AgentOS -- too verbose. Stripped it to essentials.

### The pipeline

1. **Intent** -- what do I actually want?
2. **Shaping questions** -- agent asks clarifying questions before committing
3. **Requirements + spec** -- locked down before any code
4. **Execution plan** -- broken into **parallel waves** of sub-agent tasks
5. **Tests as their own wave** -- after implementation, not interleaved

- Each task is sized for a context-less sub-agent -- self-contained, with clear inputs/outputs

<!--
I started with a framework called AgentOS for structured planning. It was thorough but way too verbose -- 60-page specs for features that should have been simple.

I stripped it down to essentials. Now the workflow is: intent (what do I actually want?), shaping questions (what do I need to decide before writing a spec?), requirements, spec, and then an execution plan broken into parallel waves.

The execution plan is the critical piece. Each task is sized so that a context-less sub-agent can pick it up with just the spec and task description. No ambient knowledge required. Tests get their own wave after implementation, so they test real behavior, not mocked assumptions.

The whole thing takes maybe 15-20 minutes of planning for a feature that would take a few hours to implement. That ratio has been worth it every single time.
-->

---
layout: default
---

# The Living Spec (OpenSpec-Style)

- Feature specs get **delta-merged** into a domain-organized system spec, then archived
- That system spec = living architecture documentation + load-bearing context for future planning
- My `/spec-workflow` mirrors [OpenSpec](https://openspec.pro) ([GitHub](https://github.com/Fission-AI/OpenSpec)):
  - `ADDED / MODIFIED / REMOVED` delta-specs
  - Sync deltas into `specs/system/`
  - Archive the feature folder
- Adds: human approval gate + native Claude Code sub-agent parallel waves

<img src="./assets/diagrams/living-spec.png" class="mx-auto max-h-56" alt="Living spec lifecycle: intent to delta-specs to sync to archive, with living architecture feeding future planning" />

<!--
Individual feature specs are useful, but they rot fast. A week later, the spec says one thing and the code says another.

The fix: delta-merge each feature spec into a domain-organized system spec, then archive the original. The system spec becomes living architecture documentation -- and, critically, load-bearing context for future planning.

This mirrors a pattern from OpenSpec: feature specs produce ADDED/MODIFIED/REMOVED deltas that sync into the system spec. My workflow adds a human approval gate so I can review what's changing in the canonical doc.

The payoff is that when I start planning the next feature, the agent loads the system spec and already knows the current architecture. No re-discovery, no stale assumptions.

Transition: While we're on context engineering -- let me address the elephant in the room. Everyone asks about RAG.
-->

---
layout: default
---

# Context Engineering: RAG vs. Agentic Grep

> *"Outperformed everything, by a lot."* -- Boris Cherny, Latent Space podcast, May 2025

<div class="text-sm">

**Quick terminology fix:** "Vector search" = embedding search. "Semantic search" is the goal, not the method. "Hybrid" = BM25 + vectors. Re-ranking is post-retrieval, not retrieval.

</div>

| Tool | Strategy |
|---|---|
| Claude Code | Agentic grep (no index) |
| Codex CLI | Agentic grep (RAG proposed, unshipped) |
| OpenCode | Agentic grep + LSP |
| Kiro | Agentic + steering files |
| Copilot | Custom-trained embedding RAG + agent |
| Cursor | Local vector index (tree-sitter + Turbopuffer) |

<!--
Quick terminology check, because these terms get muddled. "Vector search" and "embedding search" are the same thing. "Semantic search" is the goal, not the method -- you can get semantic results without vectors. "Hybrid" means BM25 plus vectors. Re-ranking is post-retrieval, not retrieval.

Here's what's interesting: look at the major AI coding tools in 2026. Claude Code, Codex CLI, OpenCode, Kiro -- they all use agentic grep. No vector index. The agent searches the codebase with grep, reads files, searches again. It's simple, it's surprisingly effective, and it doesn't require an indexing step.

Cursor is the notable outlier -- they built a local vector index with tree-sitter and Turbopuffer. Copilot uses a custom-trained embedding model plus an agent.

Boris Cherny, who created Claude Code, said on the Latent Space podcast that Anthropic tried RAG internally and dropped it. Agentic search "outperformed everything, by a lot."
-->

---
layout: default
---

# How Agents Actually Find Code

<div class="mt-4">
  <div class="text-sm opacity-70 mb-1">Vector RAG</div>
  <img src="./assets/diagrams/rag.png" class="mx-auto mb-4 max-h-20" alt="Vector RAG: index codebase, embed query, top-k chunks, stuff into prompt" />
  <div class="text-sm opacity-70 mb-1">Agentic grep</div>
  <img src="./assets/diagrams/grep.png" class="mx-auto max-h-20" alt="Agentic grep: list directory, grep / read, follow leads (looping)" />
</div>

**My take:** point agents at folders, let them grep. Skills + a living spec beat vector indexes for most work.

<div class="text-xs opacity-70">

Middle ground: **Greptile** (YC W24) -- NL-translates code before embedding + code graph. Watch for monorepo scale.

</div>

<!--
The interesting middle ground is Greptile -- a YC company that translates code to natural language before embedding and builds a code graph on top. That's worth watching, especially at monorepo scale where grep gets slow.

My take: for most projects, point agents at folders and let them grep. Skills plus a living spec beat vector indexes because the knowledge is pre-curated, not retrieved on the fly.
-->

---
layout: default
---

# Testing Pitfalls: "Tests Passed, Feature Broken"

- Agents will happily write tests that assert mocked values or trivial round-trips
- Result: 100% coverage, 0% confidence
- **Counter:** a test-validity skill that asks *"what production failure would this test prevent?"* before accepting it
- Integration tests > unit tests when the bug lives at boundaries (DB writes, service handoffs, content pipelines)
- The skill doesn't ban mocks -- it forces the agent to justify each one

<!--
This one burned me. Agents will happily write tests that assert mocked values or trivial round-trips. You get 100% coverage and zero confidence. The tests pass, the feature is broken, and you don't find out until production.

The fix is a test-validity skill that asks one question before accepting any test: "What production failure would this test prevent?" If the answer is "none" or "it just checks the mock returns what I told it to return," the test gets rewritten.

The broader principle: integration tests catch more real bugs than unit tests when the bug lives at a boundary -- database writes, service handoffs, content pipelines. Agents default to unit tests because they're easier to write in isolation. Push back toward integration tests where it matters.

Transition: Speaking of isolation...
-->

---
layout: default
---

# Isolation + YOLO Mode

- I run `--dangerously-skip-permissions` (YOLO). Hasn't bitten me yet. Knock on wood.
- If that makes you nervous, safer rungs exist:

### Isolation ladder

1. **VS Code dev container** -- isolated environment, still mounts the repo
2. **OrbStack / Lume macOS VM** -- no host access
3. **EC2 / DigitalOcean droplet** -- fully remote, burn it when done

### Parallel projects

- Separate terminal tabs, separate Claude Code instances per project
- Knowledge-base repos mapped in so each instance has context

<!--
Full disclosure: I run Claude Code with --dangerously-skip-permissions. That's YOLO mode. No permission prompts, no confirmation dialogs. It hasn't bitten me yet. Knock on wood.

I'm not recommending that for everyone. The safer rungs are: VS Code dev containers, which are isolated but still mount the repo. OrbStack or Lume macOS VMs, where the agent has no host access. Or fully remote -- an EC2 instance or DigitalOcean droplet.

For parallel projects, I use separate terminal tabs with separate Claude Code instances, each pointed at a different project. Knowledge-base repos get mapped in as read-only context. Clean separation.

The point isn't which rung you pick. It's that you think about the blast radius before giving an agent write access to your machine.
-->

---
layout: default
---

# Talk to AI at Thought-Speed

> *The unedited version of your thinking is the version AI needs.*

- Typing forces you to edit as you go -- that's slow, and you lose half the context
- Dictation matches the speed of thought. You ramble, you correct yourself, you trail off -- and the tool cleans it up before it hits the AI
- I use **[Monologue](https://every.to/monologue)** (from Every) for personal projects: it runs transcription through an LLM that strips ums, rewrites mid-sentence corrections, tightens phrasing
- Output: your raw intent + reasoning, in a form the AI can actually use
- Hidden compounding effect: you share **3x the context** you'd have patience to type -- every downstream response gets better

<!--
This one might be the single biggest productivity boost I've added in the last year, and it has nothing to do with the models.

Typing forces you to edit as you think. You start a sentence, decide it's wrong, backspace, retype. By the time the AI sees your message, you've collapsed three thoughts into one terse line -- and the AI is now guessing at the reasoning behind it.

Dictation flips that. You talk at the speed you think. You correct yourself out loud. You go on tangents. And then a smart dictation tool -- not the OS-level voice-to-text, but one that runs the transcription through an LLM -- cleans it up before the AI ever sees it. Ums get stripped. "Actually no, scratch that, do X instead" becomes just "do X." Mid-sentence reversals get rewritten.

I use Monologue, from Every -- same folks behind the "compound engineering" framing I mentioned earlier. The compounding here is similar: less friction means more context shared, which means better outputs.

Transition: Speaking of Every, that's a good segue to staying current.
-->

---
layout: default
---

# Staying Current

### The daily-use rule

Use it daily. Personal Claude Code sub + at work where you can. Spin up new tools when they ship.

### X follows

- **Andrej Karpathy** -- big-picture AI thinking, LLM Wiki
- **Boris Cherny** -- Claude Code creator, context engineering insights
- **Jeffrey Emanuel** -- token-maximalist workflows, lots of skills
- **Andrew Ng** -- fundamentals, courses, industry perspective

### Newsletters

- **[Every](https://every.to)** -- free newsletter + paid bundle (includes Monologue + sharp practitioners)
- **[The Batch](https://www.deeplearning.ai/the-batch/)** -- free weekly summary from DeepLearning.AI; courses for depth

### New features to play with

- **Goals** (Claude Code + Codex) -- model works toward an objective across stops
- **`/loop` and `/schedule`** -- cron-style agentic work
- Open-source heartbeat patterns

<!--
First rule: use it daily. I have a personal Claude Code subscription and I use it for side projects every day. At work where I can. When a new tool ships -- like OpenCode -- I spin it up on an EC2 instance the same week, just to understand how it works.

X follows that have been consistently valuable: Andrej Karpathy for big-picture thinking and research. Boris Cherny, who built Claude Code, for the nuts and bolts of agentic coding. Jeffrey Emanuel, who pushes token-maximalist workflows and publishes a lot of skills. Andrew Ng for bridging research and practice.

Two newsletters I keep coming back to. Every -- which we just mentioned for Monologue and the compound engineering framing -- has a free newsletter that covers AI tooling and model capabilities. They also have a paid bundle that includes Monologue and their other apps. Worth the price if you live in this world. The Batch, from Andrew Ng's DeepLearning.AI, is free, weekly, and the most efficient summary of what's happening in AI. Their courses are good for depth.

New features worth playing with right now: goals in Claude Code and Codex, where the model keeps working toward an objective across stops. /loop and /schedule for cron-style agentic work. The open-source heartbeat patterns that are emerging.

Transition: Let me wrap up.
-->

---
layout: center
---

# Takeaways

<v-click>

- The unit of work has moved up one level: from **code** to **plans, skills, specs, context**

</v-click>
<v-click>

- Orchestrator + tiered subs = the default mental model

</v-click>
<v-click>

- Compound your knowledge base -- the next project should be cheaper than the last

</v-click>
<v-click>

- Plan more than you think you should. Plans are cheap; backtracks are expensive.

</v-click>
<v-click>

- Use it daily. Read the people building it.

</v-click>

<!--
Five things to take home.

One: the unit of work has moved up a level. It's not code anymore -- it's plans, skills, specs, and context. The code is the output, not the input.

Two: orchestrator plus tiered sub-agents is the default mental model. One smart model plans; cheaper models execute. Keep your main context window clean.

Three: compound your knowledge base. The next project should be cheaper than the last because you encoded what you learned into skills the agent can load.

Four: plan more than you think you should. Plans are cheap. Backtracks are expensive. Iterative planning with multiple rounds of critique pays for itself immediately.

Five: use it daily. Read the people building these tools. The field moves fast enough that a month off leaves you behind.

That's it. Happy to take questions.
-->
