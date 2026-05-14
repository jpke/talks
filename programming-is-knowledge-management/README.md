# Programming Is Becoming Knowledge Management

A 15-20 min lightning talk on AI-assisted development for technical peers. Orchestrator + sub-agents, compound engineering via skills, spec-driven development, the RAG-vs-grep debate, and the workflows that compound across projects.

**Rendered deck:** [jpke.github.io/talks/programming-is-knowledge-management](https://jpke.github.io/talks/programming-is-knowledge-management/)

## Develop locally

```bash
npm install
npm run dev
```

Slidev opens the deck in your browser with hot reload. Edit `slides.md` and changes appear instantly. Press `?` in the deck for keyboard shortcuts. Press `o` for overview, `p` for presenter mode.

## Build

```bash
npm run build
```

Outputs a static site to `dist/`. CI handles this automatically on push to `main` (see [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml)).

## Export to PDF

```bash
npm run export
```

Requires `playwright-chromium` (installed as a dev dep).

## Files

- **`slides.md`** — the deck source, in Slidev markdown format
- **`speaker-notes.md`** — full talking-points script as a separate reference (inline presenter notes are also embedded in `slides.md` as HTML comments)
- **`package.json`** — Slidev + theme deps

## References

- **Karpathy LLM Wiki Gist** — [gist.github.com/karpathy/442a6bf555914893e9891c11519de94f](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- **OpenSpec** — [openspec.pro](https://openspec.pro) | [github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)
- **Greptile blog (RAG vs grep)** — [greptile.com/blog/semantic-codebase-search](https://www.greptile.com/blog/semantic-codebase-search)
- **"Why Grep Beat Embeddings" (Augment / jxnl)** — [jxnl.co/writing/2025/09/11/why-grep-beat-embeddings-in-our-swe-bench-agent-lessons-from-augment/](https://jxnl.co/writing/2025/09/11/why-grep-beat-embeddings-in-our-swe-bench-agent-lessons-from-augment/)
- **Boris Cherny on Latent Space (May 2025)** — Agentic search beats RAG: *"outperformed everything, by a lot"*
- **Andrew Ng's The Batch** — [deeplearning.ai/the-batch/](https://www.deeplearning.ai/the-batch/)
- **Every** — [every.to](https://every.to) (free newsletter + paid bundle including Monologue and other apps)
- **Monologue** — [every.to/monologue](https://every.to/monologue) (smart dictation that LLM-cleans your stream-of-consciousness before it hits the AI)
