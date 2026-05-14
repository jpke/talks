# Slide 13 — The Living Spec (OpenSpec-Style)

- Feature specs get **delta-merged** into a domain-organized system spec, then archived
- That system spec = living architecture documentation + load-bearing context for future planning
- My `/spec-workflow` mirrors [OpenSpec](https://openspec.pro) ([GitHub](https://github.com/Fission-AI/OpenSpec)):
  - `ADDED / MODIFIED / REMOVED` delta-specs
  - Sync deltas into `specs/system/`
  - Archive the feature folder
- Adds: human approval gate + native Claude Code sub-agent parallel waves

```mermaid
flowchart LR
    A["Intent"] --> B["Shaping<br/>questions"]
    B --> C["Feature spec<br/>+ delta-specs<br/>ADDED / MODIFIED / REMOVED"]
    C --> D["Execution<br/>parallel sub-agent waves"]
    D --> E["Sync deltas →<br/>system spec"]
    E --> F["Archive<br/>feature folder"]
    E --> G["specs/system/<br/>living architecture"]
    G -."feeds future planning".-> A
```

---

[<- Previous](12-sdd-workflow.md) . [Index](../README.md) . [Next ->](14-rag-vs-grep.md)
