# Becoming an Agentic Engineer

A 15-20 min lightning talk on AI-assisted development for technical peers. Lessons from a year of working through agents: the orchestrator + sub-agent pattern, compound engineering via skills, spec-driven development, the RAG-vs-grep debate, and the gardener mental model that ties it all together.

Title borrows Andrej Karpathy's term from his [Sequoia Ascent 2026 talk](https://karpathy.bearblog.dev/sequoia-ascent-2026/).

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

## Diagrams

Diagrams are pre-rendered to PNG (instead of inline Mermaid) so they always display regardless of browser/extension quirks. Sources live in `assets/diagrams/*.mmd`; rendered images sit alongside them as `*.png`.

To regenerate the PNGs after editing a `.mmd` source:

```bash
npm run diagrams
```

This uses `@mermaid-js/mermaid-cli` (installed as a dev dep) to re-render every diagram.

## Files

- **`slides.md`** — the deck source, in Slidev markdown format
- **`speaker-notes.md`** — full talking-points script as a separate reference (inline presenter notes are also embedded in `slides.md` as HTML comments)
- **`style.css`** — global style overrides (currently hides Slidev's stuck goto-dialog in dev mode)
- **`assets/diagrams/`** — `.mmd` sources + pre-rendered `.png` diagrams
- **`package.json`** — Slidev + theme deps + mermaid-cli for diagram rendering

## References

- **Karpathy LLM Wiki Gist** — [gist.github.com/karpathy/442a6bf555914893e9891c11519de94f](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- **OpenSpec** — [openspec.pro](https://openspec.pro) | [github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)
- **Greptile blog (RAG vs grep)** — [greptile.com/blog/semantic-codebase-search](https://www.greptile.com/blog/semantic-codebase-search)
- **"Why Grep Beat Embeddings" (Augment / jxnl)** — [jxnl.co/writing/2025/09/11/why-grep-beat-embeddings-in-our-swe-bench-agent-lessons-from-augment/](https://jxnl.co/writing/2025/09/11/why-grep-beat-embeddings-in-our-swe-bench-agent-lessons-from-augment/)
- **Boris Cherny on Latent Space (May 2025)** — Agentic search beats RAG: *"outperformed everything, by a lot"*
- **Andrew Ng's The Batch** — [deeplearning.ai/the-batch/](https://www.deeplearning.ai/the-batch/)
- **Every** — [every.to](https://every.to) (free newsletter + paid bundle including Monologue and other apps)
- **Monologue** — [every.to/monologue](https://every.to/monologue) (smart dictation that LLM-cleans your stream-of-consciousness before it hits the AI)
- **Dan Shipper / Every** — "gardener vs. sculptor" framing for working with AI ([every.to](https://every.to))
