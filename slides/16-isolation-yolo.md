# Slide 16 — Isolation + YOLO Mode

- I run `--dangerously-skip-permissions` (YOLO). Hasn't bitten me yet. Knock on wood.
- If that makes you nervous, safer rungs exist:

### Isolation ladder

1. **VS Code dev container** — isolated environment, still mounts the repo
2. **OrbStack / Lume macOS VM** — no host access
3. **EC2 / DigitalOcean droplet** — fully remote, burn it when done

### Parallel projects

- Separate terminal tabs, separate Claude Code instances per project
- Knowledge-base repos mapped in so each instance has context

---

[<- Previous](15-fake-tests.md) . [Index](../README.md) . [Next ->](17-staying-current.md)
