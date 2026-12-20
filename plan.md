# Plan — `GPU-Civilization-Simulation-Engine-`

> Scope, objectives, boundaries, and status for a placeholder R&D repo. The plan is a **contract for the intended project**, with the current state (empty) stated first.

## 1. Current state (verified)

- 2 files on `main`: `LICENSE` (MIT) + `README.md`. No code, manifest, tests, or CI.
- 2 commits (2026-06-28 init; 2026-12-18 README showcase).

## 2. Original vision

A GPU-accelerated civilization simulation engine: simulate terrain, resources, population, and faction behavior at civilization scale, with compute-shader parallelism achieving interactive simulation rates — an R&D showcase of GPU-compute engineering.

## 3. Objectives (proposed)

1. Deterministic, seeded world simulation (terrain-gen, resources, population dynamics).
2. Compute-shader core: simulation steps offloaded to GPU (Vulkan/CUDA/wgpu per ADR-001).
3. Benchmark harness proving GPU-vs-CPU speedup.
4. Headless output + optional visualization (renderer or data export).
5. Tests for the CPU-model parity (golden-path determinism).

## 4. Boundaries (proposed)

**In scope:** local offline simulation harness, benchmarking, minimal visualization.
**Out of scope (decision required to add):** shipped game, multiplayer, cloud, asset pipelines.

## 5. Requirements & status (all ❌ planned unless noted)

| # | Requirement | Status |
| --- | --- | --- |
| R1 | Build manifest (CMake/Cargo) | ❌ |
| R2 | Deterministic PRNG + world gen | ❌ |
| R3 | Compute-shader simulation core | ❌ |
| R4 | CPU reference implementation (parity tests) | ❌ |
| R5 | Benchmark harness | ❌ |
| R6 | Headless runner / CLI | ❌ |
| R7 | Tests | ❌ |
| R8 | CI | ❌ |
| R9 | Visualization (optional) | ❌ |
| R10 | LICENSE | ✅ MIT |
| R11 | README | ✅ placeholder |

## 6. Success criteria for this documentation set

All 22 files on `main`; the placeholder state is unambiguous; the scope decision and build plan are actionable; nothing falsely claims implementation.

## 7. Related

- [decisions.md](decisions.md) (open ADRs) · [roadmap.md](roadmap.md) · [research-log.md](research-log.md)