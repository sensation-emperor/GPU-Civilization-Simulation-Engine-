# Roadmap — `GPU-Civilization-Simulation-Engine-`

> From placeholder to first simulation. **Phase 0 is the scope decision** — the repo cannot be built until the language/runtime and v1 scope are chosen (ADR-001/002).

## Phase 0 — Decisions (blocking)

| # | Item | Note |
| --- | --- | --- |
| 1 | Choose language/runtime (ADR-001): C++20/23 + Vulkan compute, C++ + CUDA, or Rust + wgpu | Each has different CI/portability profiles; research in [research-log.md](research-log.md) |
| 2 | Define v1 simulation scope (ADR-002): terrain+resources+population (recommended) vs full civ (tech/diplomacy) | Full civ is months of work; demo first |
| 3 | Determinism contract (ADR-003): fixed-point or seeded float | Drives parity tests (R4) |

## Phase 1 — Foundation

| # | Item | Notes |
| --- | --- | --- |
| 4 | Project scaffold: manifest, module layout, license headers | vcpkg/Cargo per ADR-001 |
| 5 | Deterministic PRNG (SplitMix64/PCG) + seeded world-gen | Golden tests for determinism |
| 6 | CPU reference sim of the v1 model | Parity target |
| 7 | CI: build + unit tests (CPU-only) | GPU tests later on self-hosted runners |

## Phase 2 — GPU core

| # | Item |
| --- | --- |
| 8 | Compute-shader port of the simulation step |
| 9 | Buffer/state management + ping-pong double buffering |
| 10 | Parity test: GPU output == CPU output (within tolerance) |
| 11 | Benchmark harness (steps/sec vs CPU; memory footprint) |

## Phase 3 — Output & polish

| # | Item |
| --- | --- |
| 12 | Headless CLI (seed, steps, export JSON/CSV) |
| 13 | Optional visualization (window or screenshot export) |
| 14 | Docs refresh, release tag, benchmark report |

## Deferred (needs decision)

- Game-style interactivity, multiplayer, cloud rendering.

## Dependency view

```
Phase 0 (decisions) ──► Phase 1 (CPU foundation + CI) ──► Phase 2 (GPU core) ──► Phase 3 (output)
```

## Related
- [plan.md](plan.md) · [decisions.md](decisions.md) · [spec-ci.md](spec-ci.md)