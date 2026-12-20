# GPU-Civilization-Simulation-Engine-

**R&D placeholder repository** under UnnatSystems Labs for a planned **GPU-accelerated civilization simulation engine**.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Status: placeholder — no source code committed.** Verified (2026-12-20, `main`): the repository contains exactly **two files** — `LICENSE` (MIT, © 2026 sensation-emperor) and this README. There is no code, no CMake/Cargo/CMakeLists manifest, no CI, no docs. This 22-file documentation system records the placeholder state honestly and documents the **scope decision** and **research-informed build plan** so the repo is ready to receive code.

## Current repository state (verified)

| Item | State |
| --- | --- |
| `LICENSE` | ✅ MIT |
| `README.md` | ✅ Placeholder-described |
| Source code / build manifests | ❌ Planned, not committed |
| Tests / CI | ❌ Planned |
| Branches | `main` only (2 commits: init + README showcase) |

## What the engine is intended to be (scope proposal)

A **GPU-accelerated civilization simulation**: tile/world simulation (terrain, resources, population, faction AI) with compute-shader parallelism, likely C++ (Vulkan/Compute or CUDA) or Rust (wgpu) — the technology choice is the **scope decision** recorded in [decisions.md](decisions.md).

**Proposed boundaries (in scope):** offline local simulation harness; deterministic seeded worlds; performance benchmarking vs CPU baseline; minimal headless/Python-visualization output.

**Out of scope unless decided:** multiplayer, live strategy-game gameplay, cloud rendering, asset pipelines, real model-training workloads.

## Key decisions waiting (summary — see [decisions.md](decisions.md))

1. **Language/runtime** — C++ + Vulkan compute; C++ + CUDA; Rust + wgpu; or Python/CUDA hybrid.
2. **Simulation scope v1** — terrain+population demo vs full civ model (tech trees, diplomacy).
3. **Determinism contract** — seeded fixed-point vs float accumulation.
4. **CI scope** — build+unit tests only (GPU tests need self-hosted runners).

## Documentation index (this 22-file system)

README · [plan](plan.md) · [roadmap](roadmap.md) · [changelog](changelog.md) · [play-listing](play-listing.md) · [spec-start](spec-start.md) · [spec-data](spec-data.md) · [spec-ux](spec-ux.md) · [spec-delivery](spec-delivery.md) · [spec-visual](spec-visual.md) · [spec-errors](spec-errors.md) · [spec-i18n](spec-i18n.md) · [spec-backend](spec-backend.md) · [spec-ci](spec-ci.md) · [spec-engine](spec-engine.md) · [security](security.md) · [privacy-policy](privacy-policy.md) · [terms-of-service](terms-of-service.md) · [research-log](research-log.md) · [glossary](glossary.md) · [decisions](decisions.md) · [commits](commits.md)

## License

MIT — see [LICENSE](LICENSE).