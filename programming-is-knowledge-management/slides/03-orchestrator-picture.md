# Slide 3 — The Orchestrator Pattern

- One frontier model in the main thread = **orchestrator** (Opus 4.7 / equivalent)
- It plans, reviews, talks to me — never does the grunt work itself
- Sub-agents = workers: they execute, research, implement
- Persona subs bring different lenses to the same problem

```mermaid
flowchart TD
    O["Orchestrator (Opus 4.7)<br/>plans / reviews / talks to me"] --> H["Haiku sub<br/>trivial + mechanical"]
    O --> S["Sonnet sub<br/>standard implementation"]
    O --> X["Opus sub<br/>gnarly debugging + planning"]
    O -."persona lens".-> P1["Strategist"]
    O -."persona lens".-> P2["Critic"]
    O -."persona lens".-> P3["Technical"]
    O -."persona lens".-> P4["Legal"]
```

---

[<- Previous](02-shift.md) . [Index](../README.md) . [Next ->](04-tiered-intelligence.md)
