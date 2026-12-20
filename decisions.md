# Decisions (`decisions.md`)

> Architecture/decision records for `GPU-Civilization-Simulation-Engine-`. All open — the repo is a placeholder; these are the decisions that must be made before code lands. Status: ⏳ Pending (open) · 🔬 Proposed.

## ADR-001 — Language & GPU runtime (PENDING — blocking)
- **Context:** GPU-accelerated civilization simulation.
- **Options:**
  - **C++23 + Vulkan compute** — broadest hardware reach, explicit memory control, steepest boilerplate, Windows/Linux CI via FXC/GLSLC in CI containers.
  - **C++20 + CUDA** — fastest path on NVIDIA, ecosystem (thrust/cub easing), locks out AMD/Intel until HIP translation.
  - **Rust + wgpu** — memory safety, compute-shader abstraction over Vulkan/Metal/DX12, smaller CI images, younger ecosystem for this workload.
- **Recommendation:** ⚠️ pending; research notes in [research-log.md](research-log.md) B.1–B.3. Deterministic-model parity tests matter more than the runtime choice.

## ADR-002 — v1 simulation scope (PENDING)
- **Options:** (a) terrain + resources + population dynamics (recommended v1, demo + benchmark); (b) full civ model (tech, diplomacy, combat — multi-month).
- **Recommendation:** (a) — v1 proves the GPU thesis; (b) can layer later.

## ADR-003 — Determinism contract (PENDING)
- **Options:** fixed-point math (bit-exact determinism across GPUs) vs seeded float (close-enough; simpler).
- **Recommendation:** seeded float for v1 with tolerance-based parity tests; document the tradeoff; fixed-point only if exact replays become a requirement.

## ADR-004 — CI posture (PROPOSED)
- CPU-only CI (build + parity/unit tests on ubuntu) + GPU runs on self-hosted runner or nightly manual trigger. No hosted GPU runners in this portfolio's past usage.

## ADR-005 — Placeholder honesty (ACCEPTED)
- The repo must never imply implementation before code exists — the README and this doc set state the placeholder status plainly.

## Decision index

| ADR | Topic | Status |
| --- | --- | --- |
| 001 | Language/runtime | ⏳ |
| 002 | v1 scope | ⏳ |
| 003 | Determinism | ⏳ |
| 004 | CI posture | 🔬 |
| 005 | Placeholder honesty | ✅ |

## Related
- [roadmap.md](roadmap.md) Phase 0 · [research-log.md](research-log.md)