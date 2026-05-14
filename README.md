# Talks

A collection of presentations. Source lives here; rendered decks deploy automatically to **[jpke.github.io/talks](https://jpke.github.io/talks/)** via GitHub Actions on every push to `main`.

## Index

- **[Becoming an Agentic Engineer](https://jpke.github.io/talks/programming-is-knowledge-management/)** — 15-20 min lightning talk on AI-assisted development. Lessons from a year of working through agents: orchestrator + sub-agents, compound engineering via skills, spec-driven development, and the RAG-vs-grep debate. ([source](programming-is-knowledge-management/))

## How this repo works

Each talk lives in its own subfolder and is built with [Slidev](https://sli.dev). The GitHub Actions workflow at [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) builds every talk on push and deploys the combined site to GitHub Pages.

To work on a talk locally:

```bash
cd <talk-folder>
npm install
npm run dev
```

That opens the deck in your browser with hot reload.

## One-time setup (already done)

GitHub Pages is configured to deploy from GitHub Actions. If this ever needs to be reset: repo Settings → Pages → Source → "GitHub Actions".
