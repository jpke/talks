# Slide 12 — My SDD Workflow

- Started with AgentOS — too verbose. Stripped it to essentials.
- Now:

### The pipeline

1. **Intent** — what do I actually want?
2. **Shaping questions** — agent asks clarifying questions before committing
3. **Requirements + spec** — locked down before any code
4. **Execution plan** — broken into **parallel waves** of sub-agent tasks
5. **Tests as their own wave** — after implementation, not interleaved

- Each task is sized for a context-less sub-agent — self-contained, with clear inputs/outputs

---

[<- Previous](11-planning-leverage.md) . [Index](../README.md) . [Next ->](13-living-spec.md)
