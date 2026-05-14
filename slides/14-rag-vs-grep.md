# Slide 14 — Context Engineering: RAG vs. Agentic Grep

> *"Outperformed everything, by a lot."* — Boris Cherny, Latent Space podcast, May 2025

### Quick terminology fix

"Vector search" = embedding search. "Semantic search" is the goal, not the method. "Hybrid" = BM25 + vectors. Re-ranking is post-retrieval, not retrieval.

### State of play in 2026

| Tool | Strategy |
|---|---|
| Claude Code | Agentic grep (no index) |
| Codex CLI | Agentic grep (RAG proposed, unshipped) |
| OpenCode | Agentic grep + LSP |
| Kiro | Agentic + steering files |
| Copilot | Custom-trained embedding RAG + agent |
| Cursor | Local vector index (tree-sitter + Turbopuffer) |

### The interesting middle ground

**Greptile** (YC W24) — translates code to natural language before embedding, builds a code graph on top. Function-level embeddings + code graph. Worth watching for monorepo scale.

```mermaid
flowchart LR
    subgraph RAG["Vector RAG"]
        R1["Index codebase<br/>at open"] --> R2["Embed query"]
        R2 --> R3["Top-k similar chunks"]
        R3 --> R4["Stuff into prompt"]
    end
    subgraph Grep["Agentic grep"]
        G1["Model reads<br/>directory listing"] --> G2["Grep / glob / read"]
        G2 --> G3["Follow leads<br/>iteratively"]
        G3 --> G2
    end
```

**My take:** point agents at folders, let them grep. Skills + a living spec beat vector indexes for most work.

---

[<- Previous](13-living-spec.md) . [Index](../README.md) . [Next ->](15-fake-tests.md)
