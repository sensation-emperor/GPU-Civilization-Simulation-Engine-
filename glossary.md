# Glossary (`glossary.md`)

> Terms for `GPU-Civilization-Simulation-Engine-` as proposed. Short — the repo has no code, so most terms are forward-looking.

## Planned-engine terms

- **Compute shader** — a GPU program run outside the graphics pipeline for parallel math; the intended simulation core ([plan.md](plan.md) §3).
- **Vulkan / CUDA / wgpu** — the three candidate runtimes under ADR-001 ([decisions.md](decisions.md)).
- **Ping-pong buffering** — alternating two buffers so the GPU reads the previous state while writing the next ([roadmap.md](roadmap.md) #9).
- **Parity test** — asserting GPU output matches the CPU reference within tolerance ([roadmap.md](roadmap.md) #10).
- **Determinism contract** — the promise that seed → world/replay is reproducible (ADR-003).
- **SplitMix64/PCG** — candidate PRNG families for seeded generation ([roadmap.md](roadmap.md) #5).
- **Headless runner** — CLI simulation mode without GUI ([roadmap.md](roadmap.md) #12).

## Status terms (shared)

- **Placeholder repo** — repository with LICENSE/README only; code planned ([README.md](README.md)).
- **Scope decision** — an ADR-gated choice that must precede implementation ([decisions.md](decisions.md)).
- **Implemented / Planned** — status vocabulary of [plan.md](plan.md) §5.

## Related
- [plan.md](plan.md) · [decisions.md](decisions.md) · [research-log.md](research-log.md)