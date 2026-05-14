# Speaker Notes — Programming Is Becoming Knowledge Management

> Full talking-points script for a 15-20 min lightning talk. Each slide should land in ~1 min unless noted. Notes are deliberately longer than what you'd actually say so you have material to draw from -- don't read verbatim.

## Slide 1 — Title (~0.5 min)

- Quick intro -- who I am, what I do day-to-day, the fact that I've been using AI coding tools daily for about a year now.
- Frame the talk: this isn't a product demo or a pitch. It's the patterns and workflows I've landed on after a lot of trial and error. Some of it will be obvious, some might be new, some you'll disagree with. All fine.
- The title is the thesis: programming is becoming knowledge management. The code is a byproduct of the context you feed your tools. By the end I want you to walk away with a mental model for how to structure that.

## Slide 2 — The Shift (~1 min)

- A year ago I was writing most of my code by hand and using AI for autocomplete and the occasional "write me a function." That's Level 1 -- useful but it's not the game.
- Now most of my time goes to planning, curating context, and reviewing output. I'm not coding less -- I'm coding through agents. The syntax is the easy part. The hard part is giving an agent the right context so it produces something correct on the first try.
- That reframing -- from "I write code" to "I manage the knowledge that produces code" -- is the thread through this entire talk.

*(transition: Before we get into mechanics, one more mental model that makes the rest of this stick.)*

## Slide 3 — Gardener, Not Sculptor (~1 min)

- This is the mental model that unlocked everything else for me. Credit to Dan Shipper at Every who wrote about this -- gardening vs. sculpting.
- The sculptor mental model is what we used to do. You hold the entire design in your head, start with a blank file, and every line you write is a deliberate chip off the marble. The output is exactly what was in your head, because YOU put it there.
- The gardener mental model is what works with AI. The AI is doing the actual generating -- code, tests, docs, implementation. Your job is to set direction, watch what grows, redirect when it goes sideways, and prune ruthlessly. You're cultivating, not carving.
- Most of your value isn't in the chisel strokes anymore. It's in the higher-level work: what should we build, what does "good" look like, does this output align with the goal. Taste, intent, alignment.
- Every slide in the rest of this deck is downstream of this shift. Orchestrator pattern is gardening at the model level. Skills are gardening at the knowledge level. Specs are gardening at the planning level.

*(transition: So what does gardening look like in practice? Let's start with the orchestrator pattern.)*

## Slide 4 — The Orchestrator Pattern (~1 min)

- Here's the mental model. One frontier model sits in my main conversation thread -- that's the orchestrator. It plans, reviews, talks to me. It never touches implementation directly.
- Below it: sub-agents. Workers. They get a brief, they execute, they return results. Think of them as context-less contractors with a well-written SOW.
- The orchestrator's job is to decompose work, dispatch it, and synthesize results. My job is to give the orchestrator good context and make judgment calls it can't make on its own.
- This isn't theoretical -- this is how I work in Claude Code every day. The orchestrator spawns sub-agents for research, implementation, testing, and review in parallel.

## Slide 5 — Tiered Intelligence (The Cost Lever) (~1 min)

- Not every task needs a frontier model. You've got three tiers of intelligence available, and the cost difference is significant.
- Haiku for mechanical work -- renaming variables, formatting, simple transformations. Fast and cheap. You don't pay Opus prices for a rename.
- Sonnet for standard implementation -- writing functions, building features, most day-to-day coding.
- Opus for the hard stuff -- architecture decisions, debugging tricky issues, planning complex workflows.
- The orchestrator itself should be the most capable model you have, because its judgment on task decomposition cascades into everything below it. But the workers? Match them to the job.

*(transition: Now, those sub-agents come in two flavors, and which one you reach for depends on what you're trying to do.)*

## Slide 6 — Two Flavors of Sub-Agent (~1 min)

- Flavor one: generalized, tiered workers. The orchestrator writes them a detailed brief with full context, picks the right model tier, and sends them off to execute. This is your bread and butter for implementation.
- Flavor two: specialized personas. I run a team of six -- strategist, critic, growth, technical, legal, product -- that bring different lenses to the same problem. They're not for execution. They're for exploring the idea space and stress-testing decisions.
- The key insight: use generalized agents when you know *what* to build and need it done. Use persona agents when you're not sure *whether* to build it or *how* to approach it. They'll disagree with each other, and that's the point.

## Slide 7 — The Real Superpower: Uncorrelated Context (~1 min)

- This is the slide that changed how I think about context windows. Sub-agents run in their own context. When one goes on a long search through a codebase, or reads 50 files, or produces verbose output -- that pollution stays in its window, not mine.
- The orchestrator stays sharp longer because it never accumulates the noise of execution. It only sees summaries and results.
- Practical rule: offload anything verbose. Searches, builds, multi-file edits, validation runs -- all of that goes to subs. Your main thread stays lean and focused on decisions.
- This is also a cost lever. A cluttered context window means more tokens per turn, which means higher cost and slower responses. Sub-agents are disposable. Spin them up, get the result, move on.

*(transition: Okay, so you've got the orchestrator pattern. But here's the thing -- none of that compounds unless you capture what you learn. That's where skills come in.)*

## Slide 8 — The Compound Thesis (~1 min)

- There's a concept from the newsletter Every called "compound engineering." The idea is simple: every project should make the next one easier. If you finish a project and the only artifact is the code, you've left value on the table.
- The artifact that compounds isn't the code -- it's the knowledge an agent can load on demand. How to deploy this kind of app. How to structure this kind of test. What pitfalls exist in this domain. That's the stuff that saves you hours on project N+1.
- I store that knowledge in skills -- markdown files with instructions, patterns, and decision logic that an agent loads when it needs them. Think of them as reusable playbooks.

## Slide 9 — The Skill Lifecycle (~1 min)

- Skills aren't static. They have a lifecycle. You pull them from upstream if someone's published something relevant -- but you vet them for safety first. I sometimes have a second model cross-check, since free tiers make second opinions cheap.
- More often, the agent writes its own skill after we've figured something out together. "That deployment workflow we just did? Encode it." Now it's reusable.
- Skills update over time. My TestFlight skill has been through dozens of iterations as I've discovered edge cases. The key is treating them like living documents, not write-once artifacts.
- And you prune. Periodically I have an agent audit the skill library and consolidate. Sprawl is the enemy -- if you have three overlapping skills, an agent will load all three and get confused.

*(transition: Let me make this concrete.)*

## Slide 10 — What This Actually Looks Like (~1 min)

- Example one: I have one TestFlight deployment skill that ships every iOS app in my portfolio. Different apps, different configs, one skill. It handles scheme detection, build numbering, archiving, and upload. I wrote it once and have used it dozens of times.
- Example two: a test-validity skill. I'll come back to this later, but the short version is that agents will write tests that pass for the wrong reasons, and this skill catches them before they land.
- Example three: an iOS landing-page skill. I say "this app needs a marketing page" and it scaffolds the whole thing -- Astro page, privacy policy, terms of service, DNS config -- on a subdomain of my domain.
- The pattern is always the same: figure it out once, encode it, reuse across N projects. That's the compound part.

## Slide 11 — Karpathy's LLM Wiki (~1 min)

- In April 2026, Karpathy published a gist -- it's gotten around 17 million views -- describing a personal "wiki" that an LLM maintains for you.
- Three layers: raw sources go in untouched, the LLM curates them into a structured wiki with cross-links, and a schema file governs how it organizes everything.
- The key idea: instead of re-deriving knowledge from raw sources via RAG every time you ask a question, you compound it. The wiki gets smarter over time because the LLM is actively maintaining it.
- I haven't built mine yet -- it's on the roadmap. But my skill library is the smaller cousin of this idea. Skills are manually curated knowledge that agents load on demand. Karpathy's wiki is the fully automated version.

*(transition: Skills capture what you've learned. But how do you plan the work in the first place? That's theme three.)*

## Slide 12 — Planning Is Where the Leverage Is (~1 min)

- Here's the most expensive mistake I made early on: not planning enough. One round of planning, looks fine, ship it to the agent, and then you watch it go sideways halfway through because it hit an edge case nobody anticipated.
- The fix is iterative planning, and I picked this up from Jeffrey Emanuel. Write a plan, then spin up sub-agents -- or a different model entirely -- to critique it. Loop the critiques back in. Do that three to five rounds.
- Each round is cheap. A few minutes, a few thousand tokens. But by round three or four, the plan has been stress-tested from multiple angles. The implementation agent gets a much cleaner brief, and the first-try success rate goes way up.
- Plans are cheap. Backtracks are expensive. I'd rather spend twenty minutes planning than two hours debugging an agent that went down the wrong path.

## Slide 13 — My SDD Workflow (~1 min)

- I started with a framework called AgentOS for structured planning. It was thorough but way too verbose -- 60-page specs for features that should have been simple.
- I stripped it down to essentials. Now the workflow is: intent (what do I actually want?), shaping questions (what do I need to decide before writing a spec?), requirements, spec, and then an execution plan broken into parallel waves.
- The execution plan is the critical piece. Each task is sized so that a context-less sub-agent can pick it up with just the spec and task description. No ambient knowledge required. Tests get their own wave after implementation, so they test real behavior, not mocked assumptions.
- The whole thing takes maybe 15-20 minutes of planning for a feature that would take a few hours to implement. That ratio has been worth it every single time.

## Slide 14 — The Living Spec (OpenSpec-Style) (~1 min)

- Individual feature specs are useful, but they rot fast. A week later, the spec says one thing and the code says another.
- The fix: delta-merge each feature spec into a domain-organized system spec, then archive the original. The system spec becomes living architecture documentation -- and, critically, load-bearing context for future planning.
- This mirrors a pattern from OpenSpec: feature specs produce `ADDED/MODIFIED/REMOVED` deltas that sync into the system spec. My workflow adds a human approval gate so I can review what's changing in the canonical doc.
- The payoff is that when I start planning the next feature, the agent loads the system spec and already knows the current architecture. No re-discovery, no stale assumptions.

*(transition: While we're on context engineering -- let me address the elephant in the room. Everyone asks about RAG.)*

## Slide 15 — Context Engineering: RAG vs. Agentic Grep (~1.5 min)

- Quick terminology check, because these terms get muddled. "Vector search" and "embedding search" are the same thing. "Semantic search" is the goal, not the method -- you can get semantic results without vectors. "Hybrid" means BM25 plus vectors. Re-ranking is post-retrieval, not retrieval.
- Here's what's interesting: look at the major AI coding tools in 2026. Claude Code, Codex CLI, OpenCode, Kiro -- they all use agentic grep. No vector index. The agent searches the codebase with grep, reads files, searches again. It's simple, it's surprisingly effective, and it doesn't require an indexing step.
- Cursor is the notable outlier -- they built a local vector index with tree-sitter and Turbopuffer. Copilot uses a custom-trained embedding model plus an agent.
- Boris Cherny, who created Claude Code, said on the Latent Space podcast that Anthropic tried RAG internally and dropped it. Agentic search "outperformed everything, by a lot."

## Slide 16 — How Agents Actually Find Code (~1 min)

- The interesting middle ground is Greptile -- a YC company that translates code to natural language before embedding and builds a code graph on top. That's worth watching, especially at monorepo scale where grep gets slow.
- My take: for most projects, point agents at folders and let them grep. Skills plus a living spec beat vector indexes because the knowledge is pre-curated, not retrieved on the fly.

## Slide 17 — Testing Pitfalls: "Tests Passed, Feature Broken" (~1.5 min)

- This one burned me. Agents will happily write tests that assert mocked values or trivial round-trips. You get 100% coverage and zero confidence. The tests pass, the feature is broken, and you don't find out until production.
- The fix is a test-validity skill that asks one question before accepting any test: "What production failure would this test prevent?" If the answer is "none" or "it just checks the mock returns what I told it to return," the test gets rewritten.
- The broader principle: integration tests catch more real bugs than unit tests when the bug lives at a boundary -- database writes, service handoffs, content pipelines. Agents default to unit tests because they're easier to write in isolation. Push back toward integration tests where it matters.
- The skill doesn't ban mocks -- it forces the agent to justify each one.

*(transition: Speaking of isolation...)*

## Slide 18 — Isolation + YOLO Mode (~1 min)

- Full disclosure: I run Claude Code with `--dangerously-skip-permissions`. That's YOLO mode. No permission prompts, no confirmation dialogs. It hasn't bitten me yet. Knock on wood.
- I'm not recommending that for everyone. The safer rungs are: VS Code dev containers, which are isolated but still mount the repo. OrbStack or Lume macOS VMs, where the agent has no host access. Or fully remote -- an EC2 instance or DigitalOcean droplet.
- For parallel projects, I use separate terminal tabs with separate Claude Code instances, each pointed at a different project. Knowledge-base repos get mapped in as read-only context. Clean separation.
- The point isn't which rung you pick. It's that you think about the blast radius before giving an agent write access to your machine.

## Slide 19 — Talk to AI at Thought-Speed (~1 min)

- This one might be the single biggest productivity boost I've added in the last year, and it has nothing to do with the models.
- Typing forces you to edit as you think. You start a sentence, decide it's wrong, backspace, retype. By the time the AI sees your message, you've collapsed three thoughts into one terse line -- and the AI is now guessing at the reasoning behind it.
- Dictation flips that. You talk at the speed you think. You correct yourself out loud. You go on tangents. And then a smart dictation tool -- not the OS-level voice-to-text, but one that runs the transcription through an LLM -- cleans it up before the AI ever sees it. Ums get stripped. "Actually no, scratch that, do X instead" becomes just "do X." Mid-sentence reversals get rewritten.
- I use Monologue, from Every -- same folks behind the "compound engineering" framing I mentioned earlier. The compounding here is similar: less friction means more context shared, which means better outputs.

*(transition: Speaking of Every, that's a good segue to staying current.)*

## Slide 20 — Staying Current (~1 min)

- First rule: use it daily. I have a personal Claude Code subscription and I use it for side projects every day. At work where I can. When a new tool ships -- like OpenCode -- I spin it up on an EC2 instance the same week, just to understand how it works.
- X follows that have been consistently valuable: Andrej Karpathy for big-picture thinking and research. Boris Cherny, who built Claude Code, for the nuts and bolts of agentic coding. Jeffrey Emanuel, who pushes token-maximalist workflows and publishes a lot of skills. Andrew Ng for bridging research and practice.
- Two newsletters I keep coming back to. Every -- which we just mentioned for Monologue and the compound engineering framing -- has a free newsletter that covers AI tooling and model capabilities. They also have a paid bundle that includes Monologue and their other apps. Worth the price if you live in this world. The Batch, from Andrew Ng's DeepLearning.AI, is free, weekly, and the most efficient summary of what's happening in AI. Their courses are good for depth.
- New features worth playing with right now: goals in Claude Code and Codex, where the model keeps working toward an objective across stops. `/loop` and `/schedule` for cron-style agentic work. The open-source heartbeat patterns that are emerging.

*(transition: Let me wrap up.)*

## Slide 21 — Takeaways (~1 min)

- Five things to take home.
- One: the unit of work has moved up a level. It's not code anymore -- it's plans, skills, specs, and context. The code is the output, not the input.
- Two: orchestrator plus tiered sub-agents is the default mental model. One smart model plans; cheaper models execute. Keep your main context window clean.
- Three: compound your knowledge base. The next project should be cheaper than the last because you encoded what you learned into skills the agent can load.
- Four: plan more than you think you should. Plans are cheap. Backtracks are expensive. Iterative planning with multiple rounds of critique pays for itself immediately.
- Five: use it daily. Read the people building these tools. The field moves fast enough that a month off leaves you behind.
- That's it. Happy to take questions.
