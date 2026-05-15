---
theme: seriph
title: Becoming an Agentic Engineer
info: |
  ## A 15-20 min lightning talk on AI-assisted development
  Insights from a year of working through agents.
class: text-center
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
mdc: true
---

# Becoming an Agentic Engineer

*Insights from a year of AI-assisted development*

<div class="pt-12">
  <span class="opacity-70">JP Earnest -- May 2026</span>
</div>

<!--
Quick intro -- who I am, what I do day-to-day, the fact that I've been using AI coding tools daily for about a year now.

Frame the talk: this isn't a product demo or a pitch. It's the patterns and workflows I've landed on after a lot of trial and error. Some of it will be obvious to you, some of it might be new, and some of it you'll disagree with. All of that is fine.

The title borrows Karpathy's term, "agentic engineer," from his Sequoia Ascent talk earlier this year. It's the role I've been growing into all year -- less writing code, more directing the work, shaping the output, and managing context. By the end I want you to have a mental model for how to do the same.
-->

---
layout: default
---

# The Shift

> *"The programmer is increasingly not just a code writer, but an orchestrator of agents."*

<div class="text-sm opacity-70 -mt-2">

-- Andrej Karpathy · Sequoia Ascent, April 2026 · *(founding member of OpenAI; former Director of AI / Autopilot at Tesla; now Eureka Labs)*

</div>

<div class="mt-8">

- **Before:** development work was largely writing syntax
- **Now:** planning, taste, shaping intent, supervising output

</div>

<!--
Karpathy framed this perfectly at Sequoia Ascent earlier this year. The new default is that you are not writing code directly 99% of the time. You are orchestrating agents who do, and acting as oversight.

A year ago I was writing most of my code by hand and using AI for autocomplete and the occasional "write me a function." That's the old default. Now most of my time goes to planning, shaping intent, curating context, and reviewing output. The syntax is the easy part. The hard part is being a good director.

That reframing -- from "I write code" to "I direct the work that produces code" -- is the thread through this entire talk.

Transition: That's the macro shift. Here's how I've internalized it as a personal operating goal.
-->

---
layout: default
---

# North Star: Agent-First Mindset

<div class="mt-4">

- **Do as much as possible *through* agents** -- direct, don't implement
- **Talk, don't type** -- dictation as the primary input
- **Plan together, then unleash** -- iterate with the agent on intent + trade-offs; check in at inflection points, not every step
- **Compound the setup** -- skills, specs, and context build on each other so each project bootstraps the next

</div>

<div class="mt-6 text-sm opacity-70">

> *"Be lazier -- figure out the way the agent can do the things that are toilsome."*
> <span class="block">-- Trenton Bricken (Anthropic), [Dwarkesh Podcast: "How Does Claude 4 Think?"](https://www.dwarkesh.com/p/sholto-trenton-2), May 2025</span>

</div>

<!--
That's the macro shift. Here's how I've internalized it as a personal operating goal: agent-first mindset.

What that means in practice: every time I sit down to work, I ask "can the agent do this?" before doing it myself. The answer is yes more often than my instinct says, and the gap between my instinct and reality is where the productivity is hiding.

Talk, don't type. Dictation gives me roughly the speed of thought, which means I can share full context with the agent in the time it would take me to compose a terse one-line prompt. More on this later.

Plan together, then unleash. Work *with* the agent on intent, ask it to surface trade-offs, iterate on the plan. When the plan is good, let it run, and check in at inflection points -- things that cost money, things that are hard to reverse -- not every implementation step.

Compound the setup. The goal isn't just to ship today's project. It's to make every project make the next one easier. Skills, specs, and structured context are how that happens. We'll dig into each.

There's a quote that captures this from Trenton Bricken at Anthropic on the Dwarkesh AMA: critically think about what you're doing, ask what an AI could be better at, and try it. Be willing to find out. That mindset matters more than any specific tool.

Transition: One more mental model before we get into mechanics.
-->

---
layout: default
---

# Be the Gardener

> *Steer growth. Prune ruthlessly.*

<div class="mt-8">

- **The AI generates the substance** -- you set direction, shape, prune
- Your job: high-level intent, taste, alignment checks
- Value now comes from how well you **allocate intelligence** -- not from what you personally produce

</div>

<div class="mt-8 text-sm opacity-70">

Credit: Dan Shipper / Every -- ["Seeing Creativity Like a Language Model"](https://every.to/chain-of-thought/seeing-creativity-like-a-language-model) (the *allocation economy*)

</div>

<!--
This is the mental model that unlocks everything else. Credit to Dan Shipper at Every who wrote about it -- gardening vs. sculpting.

The sculptor mental model is what we used to do as engineers. You hold the entire design in your head, you start with a blank file, and every line you write is a deliberate chip off the marble. The output is exactly what was in your head, because YOU put it there.

The gardener mental model is what works with AI. The AI is doing the actual generating -- producing the code, the tests, the docs, the implementation. Your job is to set direction, watch what grows, shape it when it goes sideways, and prune ruthlessly. You're cultivating, not carving.

Shipper's framing of the *allocation economy* sharpens this: in a knowledge economy you got paid for what you knew; in an allocation economy you get paid for how well you portion out intelligence as a resource. The output is downstream of the allocation decisions.

Every slide in the rest of this deck is downstream of this shift in mindset. Orchestrator pattern is gardening at the model level. Skills are gardening at the knowledge level. Specs are gardening at the planning level.

Transition: That also surfaces a new problem -- one you only notice after the old bottleneck is gone.
-->

---
layout: default
---

# The New Bottleneck

> *From "can I build this?" to "should I build this, and in what order?"*

<div class="mt-8">

- AI gives enough leverage to start more projects than you can **review and finish**
- Implementation speed is no longer the gating factor
- **Decision-making and review** is now the constraint

</div>

<!--
Once you cross the threshold where the AI is doing most of the implementation, the old bottleneck disappears -- and a new one immediately takes its place.

A year ago, my limiting factor was implementation speed. How fast could I write the code, debug it, ship it. AI tools removed that constraint almost entirely. Which is great -- except that what's left is now harder. I can start more projects than I can review and finish. I can spin up more work than I have judgment to evaluate. The constraint moved from "can I build this?" to "should I build this, and in what order?"

That's the line worth internalizing. Decision-making and review become the constraint. Everything in the rest of this deck -- skills, specs, context engineering, dictation, verification surfaces -- reads as a response to that constraint, not the old one. Most of it is about removing friction from the *decision-making* layer, not the typing layer.

Transition: If decision-making is the bottleneck, the first lever is how you actually share context with the agent.
-->

---
layout: default
---

# Talk to AI at Thought-Speed

> *Brain-dump to AI.*

<div class="mt-6">

- Typing forces editing-as-you-think -- you lose half the context
- Smart dictation (**[Monologue](https://every.to/monologue)** from Every) LLM-cleans transcription: strips ums, rewrites corrections
- Result: more context shared per turn, no edit penalty

</div>

<div class="mt-4">

### Talking *is* the interface

- Describe the work; the agent runs it -- dispatches sub-agents, calls tools, executes

</div>

<!--
This might be the single biggest productivity boost I've added in the last year, and it has nothing to do with the models themselves.

Typing forces you to edit as you think. You start a sentence, decide it's wrong, backspace, retype. By the time the AI sees your message, you've collapsed three thoughts into one terse line -- and the AI is now guessing at the reasoning behind it.

Dictation flips that. You talk at the speed you think. You correct yourself out loud. You go on tangents. And then a smart dictation tool -- one that runs the transcription through an LLM, not the OS-level voice-to-text -- cleans it up before the AI ever sees it. Ums get stripped. "Actually no, scratch that, do X instead" becomes just "do X." Mid-sentence reversals get rewritten.

The bigger shift is that talking is increasingly the *whole* interface. The agent does the implementation, calls tools, dispatches sub-agents. You describe what you want and the agent runs the work. There was a viral X thread recently about a new engineer at a ~100-person company who was onboarded entirely by talking to an agent -- the agent set up his machine, his accounts, his repos. That's where this is heading.

Transition: Talking is the interface. Now the question -- who actually does the work? That's the orchestrator pattern.
-->

---
layout: default
---

# The Orchestrator Pattern

- One frontier model in the main thread = **orchestrator** (Opus 4.7 / equivalent)
- It plans, reviews, delegates -- never does the grunt work itself
- Sub-agents = workers: they execute, research, implement
- Persona subs bring different lenses to the same problem

<img src="./assets/diagrams/orchestrator.png" class="mx-auto max-h-64" alt="Orchestrator fans out to tiered worker subs and persona subs" />

<!--
Here's the mental model. One frontier model sits in my main conversation thread -- that's the orchestrator. It plans, reviews, converses with me. It never touches implementation directly.

Below it: sub-agents. Workers. They get a brief, they execute, they return results. Think of them as context-less contractors with a well-written SOW.

The orchestrator's job is to decompose work, dispatch it, and synthesize results. My job is to give the orchestrator good context and make judgment calls it can't make on its own.

This isn't theoretical -- this is how I work in Claude Code every day. The orchestrator spawns sub-agents for research, implementation, testing, and review in parallel.
-->

---
layout: default
---

# Tiered Intelligence (The Cost Lever)

> *Don't pay Opus prices for a rename.*

<div class="mt-10">

<v-click>

- **Haiku** -- trivial / mechanical (file renames, formatting, boilerplate)

</v-click>
<v-click>

- **Sonnet** -- standard implementation (feature work, test writing, refactors)

</v-click>
<v-click>

- **Opus** -- complex problem-solving: architecture, debugging, planning

</v-click>

</div>

<div class="mt-10">

Match model tier to task complexity; let the orchestrator decide.

</div>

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

- e.g. Strategist, Critic, Technical, etc.
- Same problem, different lenses -- disagree by design
- Use for **exploring the idea space**

#### Two ways to run them

- **Separate sub-agents** -- parallel, uncorrelated context
- **In-context personas** -- orchestrator adopts each role (cheaper, lossier)

</div>

<!--
Flavor one: generalized, tiered workers. The orchestrator writes them a detailed brief with full context, picks the right model tier, and sends them off to execute. This is your bread and butter for implementation.

Flavor two: specialized personas. I run a team of six -- strategist, critic, growth, technical, legal, product -- that bring different lenses to the same problem. They're not for execution. They're for exploring the idea space and stress-testing decisions.

The key insight: use generalized agents when you know what to build and need it done. Use persona agents when you're not sure whether to build it or how to approach it. They'll disagree with each other, and that's the point.
-->

---
layout: default
---

# Sub-Agents: Why Uncorrelated Context Wins

> *"The value is actually the uncorrelated context windows where you have these two context windows that don't know about each other."*

<div class="text-sm opacity-70 -mt-2">

-- Boris Cherny (creator of Claude Code) · [Every / AI & I podcast, May 2025](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it)

</div>

<div class="mt-6">

- Sub-agents run in their own context window -- pollution doesn't leak back
- **Different angles, not just less noise:** each sub forms its own view of the problem
- **Offload anything verbose:** searches, builds, multi-file edits, validation
- Working-memory management -- keep the orchestrator's context clean

</div>

<!--
This is the slide that changed how I think about context windows. Sub-agents run in their own context. When one goes on a long search through a codebase, or reads 50 files, or produces verbose output -- that pollution stays in its window, not mine.

The orchestrator stays sharp longer because it never accumulates the noise of execution. It only sees summaries and results.

Practical rule: offload anything verbose. Searches, builds, multi-file edits, validation runs -- all of that goes to subs. Your main thread stays lean and focused on decisions.

This is also a cost lever. A cluttered context window means more tokens per turn, which means higher cost and slower responses. Sub-agents are disposable. Spin them up, get the result, move on.

Transition: Okay, so you've got the orchestrator pattern. But here's the thing -- none of that compounds unless you capture what you learn. That's where skills come in.
-->

---
layout: default
---

# The Compound Thesis

> *Every project should make the next one easier.*

<div class="mt-10">

- The artifact that compounds isn't code -- it's the **knowledge an agent can load on demand**
- Skills are how repeatable patterns get stored

</div>

<div class="mt-10 text-sm opacity-70">

Credit: Dan Shipper + Kieran Klaassen / Every -- ["Compound Engineering"](https://every.to/chain-of-thought/compound-engineering-how-every-codes-with-agents) · [Plugin repo](https://github.com/EveryInc/compound-engineering-plugin)

</div>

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
- **Codify after the fact:** after working with an agent to figure out a pattern, tell it to encode the workflow as a reusable skill
- **Periodically prune and consolidate** -- have an agent do it; minimize sprawl

<!--
Skills aren't static. They have a lifecycle. You pull them from upstream if someone's published something relevant -- but you vet them for safety first. I sometimes have a second model cross-check, since free tiers make second opinions cheap.

More often, the agent writes its own skill after we've figured something out together. "That deployment workflow we just did? Encode it." Now it's reusable.

Skills update over time. My TestFlight skill has been through dozens of iterations as I've discovered edge cases. The key is treating them like living documents, not write-once artifacts.

And you prune. Periodically I have an agent audit the skill library and consolidate. Sprawl is the enemy -- if you have three overlapping skills, an agent will load all three and get confused.

Transition: Let me make this concrete with what my actual skill library looks like.
-->

---
layout: default
---

# Example Skills

- **iOS shipping pipeline** (TestFlight + App Store Connect API) -- one skill set ships every app in the portfolio
- **Test-validity skill** -- catches "tests that pass for the wrong reasons" (mocked values, trivial round-trips)
- **Code-quality-review** -- language-agnostic systematic review pass on a diff or directory
- **Excalidraw-diagram** ([upstream](https://github.com/coleam00/excalidraw-diagram-skill) by Cole Medin) -- generate diagram JSON the agent can lay out and refine

<div class="mt-3">

**Others:** playwright-cli · video-montage · gemini-image-gen · render-course-video · iphone-mirroring

</div>

<div class="mt-3">

### The pattern

Figure it out once. Encode it. Reuse across N projects.

</div>

<div class="mt-3 text-xs opacity-70">

Skills are valuable enough that people sell them: [Jeffrey's Skills.md](https://jeffreys-skills.md/) -- 70+ Claude Code skills on a paid subscription.

</div>

<!--
Example one: I have one TestFlight deployment skill that ships every iOS app in my portfolio. Different apps, different configs, one skill. It handles scheme detection, build numbering, archiving, and upload. I wrote it once and have used it dozens of times.

Example two: a test-validity skill. I'll come back to this in the sprinkles section, but the short version is that agents will write tests that pass for the wrong reasons, and this skill catches them before they land.

Example three: an iOS landing-page skill. I say "this app needs a marketing page" and it scaffolds the whole thing on a subdomain of my landing-page host -- Astro page, privacy policy, terms of service, DNS config.

The pattern is always the same: figure it out once, encode it, reuse across N projects. That's the compound part.
-->

---
layout: default
---

# Extending the Agent: CLIs · MCPs · Skills

<div class="text-sm leading-tight mt-4">

| | Loaded into context | Setup cost | Best for |
|---|---|---|---|
| **CLI** | Lazy (`--help` on demand) | Medium | Repeatable workflows the agent invokes via shell |
| **MCP** | Eager (all tool schemas at startup) | High | Persistent connections, auth, server-side state |
| **Skill** | Lazy (name + 1-line desc; full body on demand) | Easy | Encoded patterns, decision logic, prompts |

</div>

<div class="mt-6">

- **MCPs bloat context fast** -- one ~5-server setup measured at **~55K tokens** before the first turn ([35x the overhead of equivalent CLIs](https://www.mindstudio.ai/blog/mcp-vs-cli-agentic-workflows-token-overhead-reliability))
- **Skills and CLIs both stay lean** -- the agent reads them only when relevant
- Reach for a CLI or skill; use an MCP only when the protocol's persistent connection / auth / state is actually needed

</div>

<div class="mt-2 text-xs opacity-70">

Anthropic's *MCP Tool Search* (2026) adds lazy-loading -- so "MCP = bloat" is becoming less universal. But most servers still ship eager.

</div>

<!--
Skills are one way to extend an agent, but they sit on a spectrum with two cousins: CLIs and MCPs. Worth grounding the differences because the tradeoffs change how much you can stack before the context window stops working.

CLIs are the lightest weight. You write a script with good --help output, hand it to the agent, and the agent figures out usage on demand. Zero startup cost. The agent only pulls usage info when it actually needs to call the tool.

MCPs -- Model Context Protocol servers -- are the heaviest. By default, all the tool schemas get loaded into context at startup. A typical setup with five MCP servers can eat 50,000+ tokens before you've sent your first message. There's a benchmark that measured MCP at roughly 35x the token overhead of equivalent CLI tools, with reliability dropping as task complexity went up.

Skills sit in the middle but lean toward CLI-like leanness: the registry holds just the name and a one-line description (a few dozen tokens), and the agent pulls the full markdown body only when it decides the skill is relevant. That's why my skill folder can have 40-plus skills and barely cost anything in context.

My default: reach for a CLI or a skill first. Use an MCP only when the protocol's actual features matter -- persistent connections, auth handshakes, server-side state, hosted services. There's a saying that's been going around: MCPs are the hands, skills are the brain, CLIs are the shell.

Caveat worth naming so the talk ages well: Anthropic shipped MCP Tool Search in 2026, which adds lazy-loading to MCP. The bloat critique is becoming less universal -- but most servers still ship eager, so it's the default behavior you'll hit.

Transition: Beyond skills, there's a bigger question -- how do you organize the *broader* context an agent needs?
-->

---
layout: default
---

# File-System Context

### Current approach

- **Vault** -- personal profile · local agents only
- **Briefcase** -- business plans, project context, research, writing · safe for remote agents (cloud Claude, OpenClaw, etc.)
- **Project repos** -- one per app · point back to the Briefcase for cross-project context
- **Skills folder** -- version-controlled, symlinked into `~/.claude/skills` so every project picks them up

<div class="mt-4">

### Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

- Markdown that an **LLM curates** and an agent can `grep` or click through
- Three layers: `/raw` source material · `/wiki` LLM-curated cross-linked pages · a schema/constitution file

</div>

<!--
Beyond skills, there's a bigger question: how do you organize the *broader* context an agent needs?

Karpathy published a gist in April 2026 describing a personal "wiki" maintained by an LLM. The key insight isn't the schema or the three layers -- it's that the knowledge lives on disk as markdown that agents can grep through. No vector RAG, no embedding index. Just curated text, structured for an agent to navigate.

That clicked for me because I'd already been heading in that direction with a lower-tech version. Two private repos plus per-project repos:

The Vault is the truly private one -- personal profile, sensitive notes, anything I wouldn't want leaving my machine. Only local agents touch it.

The Briefcase is less sensitive -- project context, research, writing drafts, business notes. It's still private, but I'm comfortable letting a remote agent (cloud Claude, an EC2 instance, OpenClaw on a remote box) read it. That distinction matters a lot when you start running agents outside your laptop.

Each project gets its own repo. Code lives there. When the agent needs cross-project context -- "how does this relate to the rest of the portfolio?" -- it reads from the Briefcase.

Skills live in their own version-controlled folder, symlinked into ~/.claude/skills so every project has access. That's worked for me at small scale; once you have many skills or share them across teams, you'd want to package them as plugins -- Claude Code's official mechanism for distributing skills + agents + commands together. I'm planning to move there.

The shape is the same as Karpathy's wiki: agent grep over curated markdown, partitioned by sensitivity and audience.

Transition: Once context is organized this way, the big debate is how the agent should pull from it.
-->

---
layout: default
---

# Context Engineering: RAG vs. Agentic Grep

> *"Outperformed everything, by a lot."*

<div class="text-sm opacity-70 -mt-2">

-- Boris Cherny (creator of Claude Code) on Anthropic's internal test of letting an agent iteratively `grep` + `read` the codebase vs. building a vector RAG index. **Agentic search won decisively.** Latent Space, May 2025.

</div>

<div class="mt-8">

**Agentic grep:** Claude Code is the canonical example (Anthropic confirmed dropping RAG). Most newer agentic CLIs (Codex, OpenCode, Kiro) appear to follow the same pattern.

**Vector RAG:** Cursor (local index, tree-sitter + Turbopuffer) · Copilot (custom embedding model + agent)

</div>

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

Point agents at folders, let them grep.

<div class="text-xs opacity-70 mt-2">

Worth a look: **[mgrep](https://github.com/mixedbread-ai/mgrep)** (Mixedbread AI) -- semantic, multimodal grep across code, images, and PDFs.

</div>

<!--
The interesting middle ground is Greptile -- a YC company that translates code to natural language before embedding and builds a code graph on top. That's worth watching, especially at monorepo scale where grep gets slow.

My take: point agents at folders and let them grep. Skills plus a living spec have been good enough for me -- the knowledge is pre-curated, not retrieved on the fly. Your mileage may vary at larger scale.

Transition: Context is where the agent reads from. Design is where new work starts.
-->

---
layout: default
---

# Design to Code

> *Mockups are now an LLM call away from production code.*

<div class="mt-6">

- **[Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs)** (Anthropic, April 2026) -- prompt -> mockup -> a **handoff bundle** for Claude Code that carries design intent, not just pixels
- **[Google AI Studio](https://aistudio.google.com/)** -- prompt -> mockup UI for a front-end app · Gemini-powered, free tier

</div>

<div class="mt-6 text-sm opacity-70">

Works for **new builds** and **UI refreshes**: design with prompts, hand the code to your agent to wire into the app.

</div>

<!--
Another shift: the design phase moved up the stack too. You no longer need to start in Figma and translate to code by hand.

Claude Design launched in April 2026 from Anthropic. You prompt it -- "iOS settings screen for a meditation app" -- and you get a polished mockup that you can refine conversationally. The killer feature for agentic coding: it exports a handoff bundle that includes design intent alongside the assets, so when Claude Code picks it up, the agent has context, not just pixels.

Google Stitch is the competing option, inside Google AI Studio. Free tier, Gemini-powered, generates interactive multi-screen prototypes. Exports HTML/CSS or pushes to Figma.

Both work for two scenarios: starting a new app from a prompt, and refreshing the UI on something you already shipped. I've used Claude Design to mock up new app concepts and then handed the bundle to Claude Code to do the SwiftUI implementation. Saves a lot of design-to-code translation friction.

Transition: Design feeds into planning -- which is where the leverage lives.
-->

---
layout: default
---

# Iterative Planning

- One round of planning, looks fine, ship it to implementation...
  - ...implementation surfaces problems, agent backtracks expensively
- **Iterative planning** (credit: [Jeffrey Emanuel](https://agent-flywheel.com/complete-guide)): once a plan is written, spin up sub-agents (or different models, or a different harness) to critique it, then loop the fixes in
- **Multiple critique rounds** before writing any code -- iterate until additional rounds stop surfacing significant findings (convergence)

<div class="mt-8 text-center">

*More planning up front → smoother implementation, higher first-try success rate.*

</div>

<!--
Here's the most expensive mistake I made early on: not planning enough. One round of planning, looks fine, ship it to the agent, and then you watch it go sideways halfway through because it hit an edge case nobody anticipated.

The fix is iterative planning, and I picked this up from Jeffrey Emanuel. Write a plan, then spin up sub-agents -- or a different model entirely -- to critique it. Loop the critiques back in. Do that three to five rounds.

Each round is cheap. A few minutes, a few thousand tokens. But by round three or four, the plan has been stress-tested from multiple angles. The implementation agent gets a much cleaner brief, and the first-try success rate goes way up.

Plans are cheap. Backtracks are expensive. I'd rather spend twenty minutes planning than two hours debugging an agent that went down the wrong path.
-->

---
layout: default
---

# Journey into Spec-Driven Development

- Started with AgentOS -- too verbose. Stripped it to essentials.

<div class="mt-8">

### The workflow

1. **Intent** -- what's actually needed?
2. **Shaping questions** -- agent asks clarifying questions before committing
3. **Requirements + spec** -- locked down before any code
4. **Execution plan** -- broken into **parallel waves** of sub-agent tasks
5. **Tests as their own wave** -- after implementation, not interleaved

</div>

<div class="mt-4 text-sm opacity-70">

Each task is sized for a context-less sub-agent -- self-contained, clear inputs and outputs.

</div>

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

- **System spec** = living architecture documentation + load-bearing context for future planning
- Feature specs get **delta-merged** into the system spec, then archived
- `/spec` borrows from [OpenSpec](https://openspec.pro): delta-spec synced into the system spec, then archived
- **Adds beyond OpenSpec:** *mandatory* shaping-questions gate · *mandatory* human approval gate · tiered sub-agent task sizing · parallel execution waves · tests as their own wave

<img src="./assets/diagrams/living-spec.png" class="mx-auto max-h-56" alt="Living spec lifecycle: intent to delta-specs to sync to archive, with living architecture feeding future planning" />

<!--
Individual feature specs are useful, but they rot fast. A week later, the spec says one thing and the code says another.

The fix: delta-merge each feature spec into a domain-organized system spec, then archive the original. The system spec becomes living architecture documentation -- and, critically, load-bearing context for future planning.

This mirrors a pattern from OpenSpec: feature specs produce ADDED/MODIFIED/REMOVED deltas that sync into the system spec. My workflow adds a human approval gate so I can review what's changing in the canonical doc.

The payoff is that when I start planning the next feature, the agent loads the system spec and already knows the current architecture. No re-discovery, no stale assumptions.

Transition: Specs handle the *intent* side. The other half is verifying what comes back. That starts with tests.
-->

---
layout: default
---

# Testing Pitfalls: "Tests Passed, Feature Broken"

- Agents write tests against mocked values or trivial round-trips -- 100% coverage, 0% confidence
- **Counter:** a test-validity skill that asks *"what production failure would this test prevent?"* before accepting it

<div class="mt-8">

### Cross-evaluation

A **separate sub-agent** -- ideally different model or different harness (e.g., Gemini CLI critiquing Claude Code) -- assesses the work with a fresh set of eyes.

</div>

<!--
This one burned me. Agents will happily write tests that assert mocked values or trivial round-trips. You get 100% coverage and zero confidence. The tests pass, the feature is broken, and you don't find out until production.

The fix is a test-validity skill that asks one question before accepting any test: "What production failure would this test prevent?" If the answer is "none" or "it just checks the mock returns what I told it to return," the test gets rewritten.

Integration tests catch more real bugs than unit tests when the bug lives at a boundary -- database writes, service handoffs, content pipelines. Agents default to unit tests because they're easier to write in isolation. Push back toward integration tests where it matters.

One more pattern that's saved me: have a SECOND agent review the work. Different context window at minimum -- different model is better -- different harness entirely is best. I'll use Gemini CLI to critique Claude Code's output because the failure modes don't overlap. Same agent reviewing its own work tends to rubber-stamp it; an outsider catches what's correlated in your main thread.

Especially worth doing for test sufficiency, security review, and edge-case coverage. The cost is a few minutes of token use; the value is catching a class of bugs that would otherwise ship.

Transition: Tests are one verification loop. They're not the only one -- and increasingly not even the most important.
-->

---
layout: default
---

# Closing the Loop: Verification Surfaces

> *Give the agent eyes on what it built.*

<div class="mt-6">

- **Tests** verify code matches spec (unit + integration; the foundation)
- **Browser automation** -- [Playwright CLI](https://playwright.dev/docs/cli), Claude Code's [Chrome extension](https://www.anthropic.com/news/claude-for-chrome) -- the agent navigates the rendered app, takes screenshots, clicks buttons, fills forms
- **iOS Simulator** -- driveable via skill: launch, tap, swipe, screenshot · agent verifies visual + functional correctness without you in the loop

</div>

<div class="mt-4 text-sm opacity-70">

More verification surfaces the agent can drive itself = less time *you* spend being the feedback loop.

</div>

<!--
Tests are one verification loop -- but they're not the only one, and increasingly not even the most important. The big productivity unlock here is giving the agent ways to *see* what it built, not just check that the bytes match a spec.

For web work, browser automation closes the loop. Playwright CLI is the workhorse -- the agent writes a script, navigates the rendered app, screenshots, asserts. Claude Code also has a Chrome extension now (Claude for Chrome, in research preview) that lets the agent drive the actual browser interactively -- click buttons, fill forms, read the DOM. That changes what "done" feels like, because the agent can verify visually before handing back to me.

For native iOS work, I run a simulator skill -- the agent launches the simulator, taps coordinates, swipes, screenshots, and asserts on visual output. Means I can ask for a feature, the agent builds it, and the agent itself confirms the screen looks right -- not me reloading the simulator twenty times.

API and log surfaces are the third class. The agent calls its own endpoints, reads its own structured logs, watches a dashboard. Same idea: closing the feedback loop without me as the human-in-the-middle.

The bigger principle here: every verification surface the agent can drive itself is one fewer surface where I have to be the feedback loop. Unit tests are necessary, but they verify code-to-spec; they don't verify "the app actually works as a product." That second loop is where verification surfaces earn their keep.

Transition: One more thing about giving agents power -- you also need to think about what they're allowed to touch.
-->

---
layout: default
---

# Isolation + Permission Limits

YOLO (`--dangerously-skip-permissions`) is fine for a personal sandbox. Risky for production.

### Process isolation

1. **Dev container** (VS Code) -- isolated, still mounts the repo
2. **macOS VM** (OrbStack / Lume) -- no host access
3. **Separate machine** (e.g. Mac mini) -- physical isolation, always-on
4. **EC2 / droplet** -- remote, tear down when done

<div class="mt-6">

### Hard guardrails (production)

- **Read-only cloud creds** for agents touching prod data
- **Scoped GitHub PATs** -- repo-limited
- **Least-privilege IAM**

</div>

<!--
Full disclosure: I run Claude Code with --dangerously-skip-permissions on my personal machine. That's YOLO mode. No permission prompts, no confirmation dialogs. It hasn't bitten me yet, knock on wood.

I'm not recommending that for everyone, and I definitely don't recommend it near anything production-facing. There are two separate axes to think about: process isolation and permission scope.

Process isolation: VS Code dev containers isolate the agent but still mount the repo. OrbStack or Lume macOS VMs give the agent no host access. Or go fully remote -- EC2 or DigitalOcean droplet, and you can tear it down when you're done.

Permission limits are the other axis, and they matter even more for production. Read-only credentials for anything touching prod data. Scoped GitHub PATs -- fine-grained tokens limited to specific repos or branches. Least-privilege IAM roles where the agent gets exactly what the task needs and nothing more. The pattern: don't rely on the agent to behave; enforce constraints at the credential level.

The point isn't which rung you pick. It's that you think about blast radius before handing an agent write access to anything that matters.
-->

---
layout: default
---

# Staying Current

**Daily use; try out new tools as they ship.**

<div class="mt-4">

**Follow on X:** Andrej Karpathy · Boris Cherny · Jeffrey Emanuel · Andrew Ng

</div>

<div class="mt-4">

**Newsletters:** [Every](https://every.to) · [The Batch](https://www.deeplearning.ai/the-batch/) · [AI Daily Brief](https://aidailybrief.beehiiv.com/) · [TLDR](https://tldr.tech/)

</div>

<div class="mt-4">

**Claude Code alternatives:** [OpenClaw](https://github.com/openclaw) · [Hermes Agent](https://github.com/NousResearch/hermes-agent)

</div>

<div class="mt-4 text-sm opacity-70">

**Play with new features + approaches:** `/goal` · `/loop` · `/schedule` · agent-centric onboarding (machine setup, provisioning, repo access -- all by talking to an agent)

</div>

<div class="mt-2 text-sm opacity-70">

**Emerging tech to watch:** Thinking Machines' [Interaction Models](https://thinkingmachines.ai/blog/interaction-models/) (May 2026) -- natively multimodal real-time conversation, with deeper reasoning offloaded to an async background model

</div>

<!--
First rule: use it daily. I have a personal Claude Code subscription and I use it for side projects every day. At work where I can. When a new tool ships -- like OpenCode -- I spin it up on an EC2 instance the same week, just to understand how it works.

X follows that have been consistently valuable: Andrej Karpathy for big-picture thinking and research. Boris Cherny, who built Claude Code, for the nuts and bolts of agentic coding. Jeffrey Emanuel, who pushes token-maximalist workflows and publishes a lot of skills. Andrew Ng for bridging research and practice.

Two newsletters I keep coming back to. Every -- which we just mentioned for Monologue and the compound engineering framing -- has a free newsletter that covers AI tooling and model capabilities. They also have a paid bundle that includes Monologue and their other apps. Worth the price if you live in this world. The Batch, from Andrew Ng's DeepLearning.AI, is free, weekly, and the most efficient summary of what's happening in AI. Their courses are good for depth.

New features worth playing with right now: goals in Claude Code and Codex, where the model keeps working toward an objective across stops. /loop and /schedule for cron-style agentic work. The open-source heartbeat patterns that are emerging.

Transition: Quick pricing reality check before we close.
-->

---
layout: default
---

# AI Coding Subscriptions

<div class="text-xs leading-tight">

| Tool | Entry | Heavy | Notable value |
|---|---|---|---|
| **Claude Code** | $20 | $100 / $200 | **Max $200 ≈ 10x+ API value** (Opus-heavy users see more) |
| **ChatGPT / Codex** | $20 | $100 / $200 | **Pro $100 ≈ 5-7x API value** (Codex-heavy) |
| **Copilot** | $10 | $39 | Cheapest entry; usage-based June '26 |
| **Cursor** | $20 | $60 / $200 | Best IDE tab completions |
| **Kiro** (AWS) | $19 | $38 | Spec-driven IDE, credit-based |
| **Droid** (Factory) | $20 | $100 / $200 | Multi-model in one harness |

</div>

<div class="mt-4 text-xs opacity-70">

Model providers (Anthropic, OpenAI) discount their own subs heavily vs. raw API pricing. Wrappers (Copilot, Cursor, Kiro, Droid) pass through model costs and can't undercut as deeply.

</div>

<!--
Quick pricing reality check, since "which sub do I buy?" is the question I get most often.

Claude Code Pro at $20 is what I run -- chat plus agentic coding in one subscription. Step up to Max $100 if you hit limits regularly, or $200 if you're really heavy. The price scales with usage caps: 5x on Max $100, 20x on Max $200.

ChatGPT Plus at $20 includes Codex CLI -- they share the same credit pool. Pro at $200 gets you the full OpenAI model stack plus 5x Codex usage. Hard to justify unless you specifically want o3 and breadth.

GitHub Copilot is cheapest entry at $10 Pro. Pro+ at $39 unlocks the frontier models -- Claude, GPT-4.1, Gemini. Watch the June 2026 billing change -- they're moving to usage-based credits, so monthly costs may shift.

Cursor Pro at $20 is the best pure-editor experience. Tab completions are still best in the business. Pro+ at $60 if you're burning through model credits, Ultra at $200 if you're really maxing out.

Kiro Pro at $19, Pro+ at $38. Their differentiator is the spec-driven mode central to the IDE. Credit-based; credits go fast in agent loops.

If you want one subscription that covers general AI use plus agentic coding: Claude Max $100. Cheapest serious entry: Copilot Pro $10. If you live in your IDE and want the best tab completion plus agent mode: Cursor Pro $20.

Transition: Let me wrap up.
-->

---
layout: default
---

# Takeaways

<v-click>

- The unit of work has moved up one level: from **code** to **plans, skills, specs, context**

</v-click>
<v-click>

- Orchestrator + tiered sub-agents = the default mental model

</v-click>
<v-click>

- Compound your knowledge base -- the next project should be cheaper than the last

</v-click>
<v-click>

- Plan more than you think you should. Plans are cheap; backtracks are expensive.

</v-click>
<v-click>

- Use it daily. Follow the people building it and building with it.

</v-click>

<!--
Five things to take home.

One: the unit of work has moved up a level. It's not code anymore -- it's plans, skills, specs, and context. The code is the output, not the input.

Two: orchestrator plus tiered sub-agents is the default mental model. One smart model plans; cheaper models execute. Keep your main context window clean.

Three: compound your knowledge base. The next project should be cheaper than the last because you encoded what you learned into skills the agent can load.

Four: plan more than you think you should. Plans are cheap. Backtracks are expensive. Iterative planning with multiple rounds of critique pays for itself immediately.

Five: use it daily. Follow the people building these tools. The field moves fast enough that a month off leaves you behind.

That's it. Happy to take questions.
-->
