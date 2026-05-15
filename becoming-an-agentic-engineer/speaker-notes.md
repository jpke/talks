# Speaker Notes — Becoming an Agentic Engineer

> Full talking-points script for a 15-20 min lightning talk. Each slide should land in ~1 min unless noted.

## Slide 1 — Title (~0.5 min)

- Quick intro -- who I am, what I do day-to-day, the fact that I've been using AI coding tools daily for about a year now.
- Frame: this isn't a product demo or a pitch. It's the patterns and workflows I've landed on after a lot of trial and error. Some will be obvious, some might be new, some you'll disagree with. All fine.
- The title borrows Karpathy's term -- "agentic engineer," from his Sequoia Ascent talk earlier this year. It's the role I've been growing into all year: less writing code, more directing the work, shaping the output, and managing context. By the end I want you to have a mental model for how to do the same.

## Slide 2 — The Shift (~1 min)

- Karpathy framed it well at Sequoia Ascent (April 2026): "The programmer is increasingly not just a code writer, but an orchestrator of agents."
- A year ago I was writing most of my code by hand and using AI for autocomplete and the occasional "write me a function." That was the old default.
- Now most of my time goes to planning, shaping intent, curating context, and reviewing output. The syntax is the easy part. The hard part is being a good director.
- That reframing -- from "I write code" to "I direct the work that produces code" -- is the thread through this entire talk.

*(transition: That's the macro shift. Here's how I've internalized it as a personal operating goal.)*

## Slide 3 — North Star: Agent-First Mindset (~1 min)

- What "agent-first" means in practice: every time I sit down to work, I ask "can the agent do this?" before doing it myself. The answer is yes more often than my instinct says, and the gap between my instinct and reality is where the productivity is hiding.
- Talk, don't type. Dictation gives me roughly the speed of thought, which means I can share full context with the agent in the time it would take to compose a terse one-line prompt. More on this later.
- Plan together, then unleash. Work *with* the agent on intent, ask it to surface trade-offs, iterate on the plan. When the plan is good, let it run, and check in at inflection points -- things that cost money, things that are hard to reverse -- not every implementation step.
- Compound the setup. The goal isn't just to ship today's project. It's to make every project make the next one easier. Skills, specs, and structured context are how that happens. We'll dig into each.
- Trenton Bricken at Anthropic put it well on the Dwarkesh "How Does Claude 4 Think?" episode (May 2025): "Be lazier -- figure out the way the agent can do the things that are toilsome." In the same breath he says you have to first critically think about what you're currently doing and what an AI could be better at. That mindset matters more than any specific tool.

*(transition: One more mental model before we get into mechanics.)*

## Slide 4 — Be the Gardener (~1 min)

- This is the mental model that unlocks everything else. Credit to Dan Shipper at Every who wrote about it -- gardening vs. sculpting.
- The sculptor mental model is what we used to do. Hold the entire design in your head, start with a blank file, and every line is a deliberate chip off the marble. The output is exactly what was in your head, because YOU put it there.
- The gardener mental model is what works with AI. The AI is doing the actual generating -- code, tests, docs, implementation. Your job is to set direction, watch what grows, shape it when it goes sideways, and prune ruthlessly. You're cultivating, not carving.
- Shipper's framing of the *allocation economy* sharpens this: in a knowledge economy you got paid for what you knew; in an allocation economy you get paid for how well you portion out intelligence as a resource. The output is downstream of the allocation decisions.
- Every slide in the rest of this deck is downstream of this shift. Orchestrator pattern is gardening at the model level. Skills are gardening at the knowledge level. Specs are gardening at the planning level.

*(transition: That also surfaces a new problem -- one you only notice after the old bottleneck is gone.)*

## Slide 5 — The New Bottleneck (~1 min)

- Once you cross the threshold where the AI is doing most of the implementation, the old bottleneck disappears -- and a new one immediately takes its place.
- A year ago, my limiting factor was implementation speed. How fast could I write the code, debug it, ship it. AI tools removed that constraint almost entirely. Which is great -- except that what's left is now harder. I can start more projects than I can review and finish. I can spin up more work than I have judgment to evaluate.
- The constraint moved from "can I build this?" to "should I build this, and in what order?" That's the line worth internalizing.
- Decision-making and review become the new constraint. Everything in the rest of this deck -- skills, specs, context engineering, dictation, verification surfaces -- reads as a response to that constraint, not the old one.

*(transition: If decision-making is the bottleneck, the first lever is how you actually share context with the agent.)*

## Slide 6 — Talk to AI at Thought-Speed (~1.5 min)

- This might be the single biggest productivity boost I've added all year, and it has nothing to do with the models themselves.
- Typing forces editing as you think. You start a sentence, decide it's wrong, backspace, retype. The AI ends up seeing a terse line with all the reasoning collapsed out -- and now it has to guess at the intent.
- Dictation flips that. You talk at the speed you think. You correct yourself out loud, go on tangents. A smart dictation tool -- one that runs the transcription through an LLM, not the OS-level voice-to-text -- cleans it up before the AI ever sees it. Ums get stripped. "Actually no, scratch that, do X instead" becomes just "do X."
- I use Monologue, from Every -- same folks behind the "compound engineering" framing earlier.
- Brain-dump to AI. The bigger shift is that *talking is becoming the whole interface*. You describe the work; the agent runs it -- dispatches sub-agents, calls tools, executes.

*(transition: Talking is the interface. Now the question -- who actually does the work? That's the orchestrator pattern.)*

## Slide 7 — The Orchestrator Pattern (~1 min)

- Here's the mental model. One frontier model sits in my main conversation thread -- that's the orchestrator. It plans, reviews, converses with me. It never touches implementation directly.
- Below it: sub-agents. Workers. They get a brief, they execute, they return results. Think of them as context-less contractors with a well-written SOW.
- The orchestrator's job is to decompose work, dispatch it, and synthesize results. My job is to give the orchestrator good context and make judgment calls it can't make on its own.
- This isn't theoretical -- this is how I work in Claude Code every day. The orchestrator spawns sub-agents for research, implementation, testing, and review in parallel.

## Slide 8 — Tiered Intelligence (The Cost Lever) (~1 min)

- Not every task needs a frontier model. You've got three tiers of intelligence available, and the cost difference is significant.
- Haiku for mechanical work -- renaming variables, formatting, simple transformations. Fast and cheap. You don't pay Opus prices for a rename.
- Sonnet for standard implementation -- writing functions, building features, most day-to-day coding.
- Opus for the hard stuff -- architecture decisions, debugging tricky issues, planning complex workflows.
- The orchestrator itself should be the most capable model you have, because its judgment on task decomposition cascades into everything below it. But the workers? Match them to the job.

*(transition: Now, those sub-agents come in two flavors, and which one you reach for depends on what you're trying to do.)*

## Slide 9 — Two Flavors of Sub-Agent (~1 min)

- Flavor one: generalized, tiered workers. The orchestrator writes them a detailed brief with full context, picks the right model tier, and sends them off to execute. This is your bread and butter for implementation.
- Flavor two: specialized personas. I run a team of six -- strategist, critic, growth, technical, legal, product -- that bring different lenses to the same problem. They're not for execution. They're for exploring the idea space and stress-testing decisions.
- The key insight: use generalized agents when you know *what* to build and need it done. Use persona agents when you're not sure *whether* to build it or *how* to approach it. They'll disagree with each other, and that's the point.
- Both patterns exist: run them as separate sub-agents (parallel, uncorrelated context) or have the orchestrator adopt personas in-context (cheaper, lossier).

## Slide 10 — Sub-Agents: Why Uncorrelated Context Wins (~1 min)

- Boris Cherny, who created Claude Code, put it well on the Every / AI & I podcast (May 2025): "the value is actually the uncorrelated context windows where you have these two context windows that don't know about each other."
- That's the *why* behind the orchestrator pattern. Sub-agents run in their own context window -- when one goes on a long search through a codebase, reads 50 files, or produces verbose output, that pollution stays in its window, not the orchestrator's.
- But it's not just about scalability. Different context windows produce different angles on the problem -- different views, different blind spots, different recommendations. That's part of why running the same question through a few subs surfaces things one model wouldn't catch alone.
- Practical rule: offload anything verbose. Searches, builds, multi-file edits, validation runs -- all of that goes to subs. The main thread stays lean and focused on decisions.
- This is also a cost lever. A cluttered context window means more tokens per turn, which means higher cost and slower responses. Sub-agents are disposable. Spin them up, get the result, move on.

*(transition: Okay, so you've got the orchestrator pattern. But here's the thing -- none of that compounds unless you capture what you learn. That's where skills come in.)*

## Slide 11 — The Compound Thesis (~1 min)

- There's a concept from the newsletter Every called "compound engineering." The idea is simple: every project should make the next one easier. If you finish a project and the only artifact is the code, you've left value on the table.
- The artifact that compounds isn't the code -- it's the knowledge an agent can load on demand. How to deploy this kind of app. How to structure this kind of test. What pitfalls exist in this domain. That's the stuff that saves you hours on project N+1.
- Skills are how repeatable patterns get stored -- markdown files with instructions, patterns, and decision logic that an agent loads when it needs them. Think of them as reusable playbooks.

## Slide 12 — The Skill Lifecycle (~1 min)

- Skills aren't static. They have a lifecycle. You pull them from upstream if someone's published something relevant -- but you vet them for safety first. I sometimes have a second model cross-check, since free tiers make second opinions cheap.
- More often, the agent writes its own skill after we've figured something out together. After working with an agent to figure out a pattern, tell it to encode the workflow as a reusable skill. "That deployment workflow we just did? Encode it." Now it's reusable.
- Skills update over time. My TestFlight skill has been through dozens of iterations as I've discovered edge cases. The key is treating them like living documents, not write-once artifacts.
- And you prune. Periodically I have an agent audit the skill library and consolidate. Minimize sprawl -- if you have three overlapping skills, an agent will load all three and get confused.

*(transition: Let me make this concrete with what my actual skill library looks like.)*

## Slide 13 — Example Skills (~1 min)

- Example one: a TestFlight + App Store Connect shipping pipeline that deploys every iOS app in the portfolio. Different apps, different configs, one skill set. Scheme detection, build numbering, archiving, upload -- all encoded once.
- Example two: a test-validity skill. I'll come back to this later, but the short version is that agents will write tests that pass for the wrong reasons, and this skill catches them before they land.
- Example three: a code-quality-review skill -- language-agnostic systematic review pass on a diff or directory.
- Example four: an excalidraw-diagram skill -- generates diagram JSON the agent can lay out and refine. Worth crediting the upstream: Cole Medin (coleam00) published this; my local copy is a fork.
- Others worth knowing about: playwright-cli, video-montage, gemini-image-gen, render-course-video, iphone-mirroring.
- The pattern is always the same: figure it out once, encode it, reuse across N projects.
- Skills are valuable enough that people sell them. Jeffrey Emanuel runs Jeffrey's Skills.md -- a paid subscription with 70+ Claude Code skills. Proof that accumulated agent-consumable knowledge has real market value.

## Slide 14 — Extending the Agent: CLIs, MCPs, Skills (~1.5 min)

- Skills are one way to extend an agent, but they sit on a spectrum with two cousins: CLIs and MCPs. Worth grounding the differences because the tradeoffs change how much you can stack before the context window stops working.
- CLIs are the lightest weight. You write a script with good --help output, hand it to the agent, and the agent figures out usage on demand. Zero startup cost. The agent only pulls usage info when it actually needs to call the tool.
- MCPs -- Model Context Protocol servers -- are the heaviest. By default, all the tool schemas get loaded into context at startup. A typical setup with five MCP servers can eat 50,000+ tokens before you've sent your first message. There's a benchmark that measured MCP at roughly 35x the token overhead of equivalent CLI tools, with reliability dropping as task complexity went up.
- Skills sit in the middle but lean toward CLI-like leanness: the registry holds just the name and a one-line description (a few dozen tokens), and the agent pulls the full markdown body only when it decides the skill is relevant. That's why my skill folder can have 40-plus skills and barely cost anything in context.
- My default: reach for a CLI or a skill first. Use an MCP only when the protocol's actual features matter -- persistent connections, auth handshakes, server-side state, hosted services.
- Caveat worth naming so the talk ages well: Anthropic shipped MCP Tool Search in 2026, which adds lazy-loading to MCP. The bloat critique is becoming less universal -- but most servers still ship eager, so it's the default behavior you'll hit.

*(transition: Beyond skills, there's a bigger question -- how do you organize the *broader* context an agent needs?)*

## Slide 15 — File-System Context (~1.5 min)

- Beyond skills, there's a bigger question: how do you organize the *broader* context an agent needs? Two approaches worth knowing.
- My current approach. Two private repos plus per-project repos. The Vault is the truly private one -- personal profile, sensitive notes, anything I wouldn't want leaving my machine. Only local agents touch it. The Briefcase is less sensitive -- business plans, project context, research, writing. Still private, but I'm comfortable letting a remote agent (cloud Claude, OpenClaw, etc.) read it. That distinction matters a lot when you start running agents outside your laptop.
- Each project gets its own repo. Code lives there. When the agent needs cross-project context -- "how does this relate to the rest of the portfolio?" -- it reads from the Briefcase.
- Skills live in their own version-controlled folder, symlinked into ~/.claude/skills so every project has access. Once I have more skills or share them across teams, I'll move to plugins -- Claude Code's official mechanism for distributing skills + agents + commands together.
- The other approach worth knowing: Karpathy's LLM Wiki (April 2026 gist). The key insight isn't the schema or the three layers -- it's that the knowledge lives in the file system as markdown an LLM curates and an agent can grep through *or* click through like a navigable wiki. Three layers: a /raw folder for source material, a /wiki folder of LLM-curated cross-linked pages, and a schema/constitution file that governs how the LLM maintains everything.
- The shape is the same in both approaches: agent-grep over curated markdown, partitioned by sensitivity and audience. The LLM Wiki adds an LLM doing the curation; my version still has me doing most of it manually.

*(transition: Once context is organized this way, the big debate is how the agent should pull from it.)*

## Slide 16 — Context Engineering: RAG vs. Agentic Grep (~1.5 min)

- The quote is from Boris Cherny on the Latent Space podcast (May 2025). Boris created Claude Code. Anthropic A/B-tested two approaches internally: build a vector RAG index over the codebase, or just let the agent iteratively grep / glob / read files. Agentic search beat vector RAG decisively. They dropped RAG.
- Look at the major AI coding tools in 2026: Claude Code, Codex CLI, OpenCode, Kiro -- all agentic grep, no vector index. The agent searches with grep, reads files, searches again. Simple, surprisingly effective, no indexing step.
- Cursor is the notable outlier -- they built a local vector index with tree-sitter and Turbopuffer. Copilot uses a custom-trained embedding model plus an agent.
- Quick terminology, since these get muddled: "vector search" = "embedding search". "Semantic search" is the goal, not the method. "Hybrid" = BM25 + vectors. Re-ranking is post-retrieval, not retrieval.

## Slide 17 — How Agents Actually Find Code (~1 min)

- Point agents at folders, let them grep.
- Worth a look: mgrep from Mixedbread AI -- semantic, multimodal grep across code, images, and PDFs.
- Skills plus a living spec have worked well for me -- the knowledge is pre-curated, not retrieved on the fly. Your mileage may vary at larger scale.

*(transition: Context is where the agent reads from. Design is where new work starts.)*

## Slide 18 — Design to Code (~1 min)

- Another shift: the design phase moved up the stack too. You no longer start in Figma and translate to code by hand.
- Claude Design launched in April 2026 from Anthropic. Prompt it -- "iOS settings screen for a meditation app" -- and you get a polished mockup you can refine conversationally. The killer feature for agentic coding: it exports a handoff bundle with design intent alongside the assets, so when Claude Code picks it up the agent has context, not just pixels.
- Google AI Studio is the competing option at aistudio.google.com -- free tier, Gemini-powered. I use it to mock up front-end UIs from a prompt.
- Both work for two scenarios: starting a new app from a prompt, and refreshing the UI on something you already shipped.

*(transition: Design feeds into planning -- which is where the leverage lives.)*

## Slide 19 — Iterative Planning (~1 min)

- Here's the most expensive mistake I made early on: not planning enough. One round of planning, looks fine, ship it to the agent, and then you watch it go sideways halfway through because it hit an edge case nobody anticipated.
- The fix is iterative planning, and I picked this up from Jeffrey Emanuel (agent-flywheel.com). Write a plan, then spin up sub-agents -- or a different model entirely -- to critique it. Loop the critiques back in.
- Multiple critique rounds before writing any code -- iterate until additional rounds stop surfacing significant findings (convergence). Each round is cheap. A few minutes, a few thousand tokens. But by round three or four, the plan has been stress-tested from multiple angles. The implementation agent gets a much cleaner brief, and the first-try success rate goes way up.
- Plans are cheap. Backtracks are expensive. I'd rather spend twenty minutes planning than two hours debugging an agent that went down the wrong path.
- More planning up front leads to smoother implementation, higher first-try success rate.

## Slide 20 — Journey into Spec-Driven Development (~1 min)

- I started with a framework called AgentOS for structured planning. It was thorough but way too verbose -- 60-page specs for features that should have been simple.
- I stripped it down to essentials. Now the workflow is: intent (what's actually needed?), shaping questions (what do I need to decide before writing a spec?), requirements, spec, and then an execution plan broken into parallel waves.
- The execution plan is the critical piece. Each task is sized so that a context-less sub-agent can pick it up with just the spec and task description. No ambient knowledge required. Tests get their own wave after implementation, so they test real behavior, not mocked assumptions.
- The whole thing takes maybe 15-20 minutes of planning for a feature that would take a few hours to implement. That ratio has been worth it every single time.

## Slide 21 — The Living Spec (OpenSpec-Style) (~1 min)

- Individual feature specs are useful, but they rot fast. A week later, the spec says one thing and the code says another.
- The fix: the system spec becomes living architecture documentation -- and, critically, load-bearing context for future planning. Feature specs get delta-merged into the system spec, then archived.
- This mirrors a pattern from OpenSpec: feature specs produce `ADDED/MODIFIED/REMOVED` deltas that sync into the system spec. My workflow adds a *mandatory* shaping-questions gate and a *mandatory* human approval gate so I can review what's changing in the canonical doc. (OpenSpec's explore phase is optional; mine isn't.)
- The payoff is that when I start planning the next feature, the agent loads the system spec and already knows the current architecture. No re-discovery, no stale assumptions.

*(transition: Specs handle the *intent* side. The other half is verifying what comes back. That starts with tests.)*

## Slide 22 — Testing Pitfalls: "Tests Passed, Feature Broken" (~1.5 min)

- This one burned me. Agents will happily write tests that assert mocked values or trivial round-trips. You get 100% coverage and zero confidence. The tests pass, the feature is broken, and you don't find out until production.
- The fix is a test-validity skill that asks one question before accepting any test: "What production failure would this test prevent?" If the answer is "none" or "it just checks the mock returns what I told it to return," the test gets rewritten.
- Cross-evaluation: have a separate sub-agent -- ideally different model or different harness (e.g., Gemini CLI critiquing Claude Code) -- give a fresh set of eyes on the work. Same agent reviewing its own work tends to rubber-stamp it; an outsider catches what the main thread missed.
- Especially worth doing for test sufficiency, security review, and edge-case coverage. The cost is a few minutes of token use; the value is catching a class of bugs that would otherwise ship.

*(transition: Tests are one verification loop. They're not the only one -- and increasingly not even the most important.)*

## Slide 23 — Closing the Loop: Verification Surfaces (~1.5 min)

- Tests are one verification loop -- but they're not the only one, and increasingly not even the most important. The bigger unlock is giving the agent ways to *see* what it built, not just check that bytes match a spec.
- Browser automation closes the loop for web work. Playwright CLI is the workhorse -- the agent writes a script, navigates the rendered app, screenshots, asserts. Claude Code's Chrome extension (Claude for Chrome, in research preview) lets the agent drive the actual browser interactively -- click, fill forms, read the DOM.
- iOS work: a simulator skill that launches the simulator, taps coordinates, swipes, screenshots, asserts on visual output. The agent verifies a screen looks right -- not me reloading the simulator twenty times.
- The principle: every verification surface the agent can drive itself is one fewer surface where I have to be the feedback loop. Unit tests verify code-to-spec; verification surfaces verify *the app actually works as a product.* You need both.

*(transition: One more thing about giving agents power -- you also need to think about what they're allowed to touch.)*

## Slide 24 — Isolation + Permission Limits (~1.5 min)

- Full disclosure: I run Claude Code with `--dangerously-skip-permissions` on my personal machine. That's YOLO mode. No permission prompts, no confirmation dialogs. It hasn't bitten me yet, knock on wood.
- I'm not recommending that for everyone, and I definitely don't recommend it near anything production-facing. Risky for production. There are two axes to think about: process isolation and permission scope.
- Process isolation rungs: VS Code dev containers isolate the agent but still mount the repo. OrbStack or Lume macOS VMs give the agent no host access. A separate machine (e.g. Mac mini) gives you physical isolation and an always-on agent host. Or go fully remote -- EC2 or DigitalOcean droplet, and you can tear it down when you're done.
- Hard guardrails for production: read-only cloud credentials for anything touching prod data. Scoped GitHub PATs -- repo-limited. Least-privilege IAM. The pattern: don't rely on the agent to behave; enforce constraints at the credential level.
- The point isn't which rung you pick. It's that you think about blast radius before handing an agent write access to anything that matters.

## Slide 25 — Staying Current (~1 min)

- Daily use; try out new tools as they ship. I have a personal Claude Code subscription and I use it for side projects every day. At work where I can. When a new tool ships, I spin it up on an EC2 instance the same week, just to understand how it works.
- X follows that have been consistently valuable: Andrej Karpathy for big-picture thinking and research. Boris Cherny, who built Claude Code, for the nuts and bolts of agentic coding. Jeffrey Emanuel, who pushes token-maximalist workflows and publishes a lot of skills. Andrew Ng for bridging research and practice.
- Newsletters: Every, The Batch, AI Daily Brief, TLDR.
- Claude Code alternatives worth running: OpenClaw, Hermes Agent from Nous Research. Good to understand what's possible outside the Anthropic ecosystem.
- Play with new features and approaches: /goal, /loop, /schedule. Emerging trend: agent-centric onboarding -- machine setup, account provisioning, repo access, first PR -- all by talking to an agent.
- One emerging tech to watch: Thinking Machines Lab (Mira Murati's company) just released their *Interaction Models* in May 2026 -- natively multimodal audio/video/text agents that respond in real time with 200ms micro-turns. The key architectural shift: when a task needs deeper reasoning, the interaction model delegates to a background model that runs asynchronously and streams results back. No more VAD-plus-Whisper-plus-LLM-plus-TTS scaffolding -- it's all one trained system. Closed research preview right now; worth watching for wider release later this year.

*(transition: Quick pricing reality check before we close.)*

## Slide 26 — AI Coding Subscriptions (~1.5 min)

- Quick pricing tour, because "which sub do I buy?" is the question I get most.
- Claude Code: Pro $20 is the daily-driver entry. Max $100 is 5x usage; Max $200 is 20x. The $200 tier is where the multiplier vs. the raw API gets interesting -- roughly 10x+ of equivalent API spend for the subscription price. Opus-heavy users see even more value.
- ChatGPT / Codex: Plus $20 includes Codex CLI. Pro $100 and Pro $200 give 5x and 20x Codex usage respectively. Pro $100 lands around 5-7x of equivalent API value because Codex pricing per token is lower than Claude's.
- So the answer to "what's the best deal" depends on the model you live in. **Opus-heavy work: Claude Max $200.** **Codex-heavy work: ChatGPT Pro $100.** Both roughly the same dollar tier, both strong multiples of API equivalent.
- GitHub Copilot at $10 Pro is the cheapest serious entry -- watch the June 2026 billing change that moves to usage-based credits.
- Cursor Pro $20 is the IDE tab champion. Kiro at $19/$38 is credit-based and bets on spec-driven mode. Droid (Factory AI) at $20/$100/$200 is a multi-model harness -- pay tokens across Claude / Codex / Kimi from one subscription.
- Model providers (Anthropic, OpenAI) discount their own subs heavily vs. raw API pricing. Wrappers (Copilot, Cursor, Kiro, Droid) pass through model costs and can't undercut as deeply.

*(transition: Let me wrap up.)*

## Slide 27 — Takeaways (~1 min)

- Five things to take home.
- One: the unit of work has moved up a level. It's not code anymore -- it's plans, skills, specs, and context. The code is the output, not the input.
- Two: orchestrator plus tiered sub-agents is the default mental model. One smart model plans; cheaper models execute. Keep your main context window clean.
- Three: compound your knowledge base. The next project should be cheaper than the last because you encoded what you learned into skills the agent can load.
- Four: plan more than you think you should. Plans are cheap. Backtracks are expensive. Iterative planning with multiple rounds of critique pays for itself immediately.
- Five: use it daily. Follow the people building these tools. The field moves fast enough that a month off leaves you behind.
- That's it. Happy to take questions.
