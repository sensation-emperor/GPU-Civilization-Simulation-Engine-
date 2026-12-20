# Research Log (`research-log.md`)

> Evidence for `GPU-Civilization-Simulation-Engine-`. Part A = audit (trivial). Part B = research informing the open technology decision (ADR-001). Part C = conclusions; Part D = limits.

## Part A — Primary-source audit (2026-12-20)

- Repo: `sensation-emperor/GPU-Civilization-Simulation-Engine-`, `main`, created 2026-06-28, pushed 2026-12-18, PUBLIC, MIT LICENSE (1074 B) + README (726 B). **No code.** 2 commits.
- Languages metric: empty.

## Part B — Web research (runtime-selection groundwork)

- **Vulkan compute shaders** — https://www.khronos.org/vulkan/ — cross-vendor GPU compute; explicit control, broad driver support; boilerplate-heavy.
- **CUDA programming model** — https://developer.nvidia.com/cuda-zone (and docs, https://docs.nvidia.com/cuda/) — mature on NVIDIA; HIP tooling can translate for AMD.
- **wgpu (Rust)** — https://wgpu.rs/ — safe cross-platform GPU abstraction (Vulkan/Metal/DX12/WebGPU); used by Bevy etc. for simulation-adjacent workloads.
- **Compute-shader wave/particle simulation precedents** (Boids/agent sims via Vulkan compute — ecosystem pattern, e.g. Khronos samples https://github.com/KhronosGroup/Vulkan-Samples).
- **Determinism in GPU sims** — float accumulation ordering breaks bit-exact replays; fixed-point or tolerance-testing is the standard workaround (applies to ADR-003).

## Part C — Conclusions applied

1. The runtime choice (ADR-001) is genuinely open; the research above frames the tradeoffs; parity tests should be required regardless of choice.
2. v1 scope (ADR-002) should be terrain+population (demoable, benchmarkable).
3. CI on hosted runners can only do CPU-side tests; GPU runs need self-hosted hardware or nightly manual gates (ADR-004).

## Part D — Limits

- No code to verify; research is pre-decision framing only, current as of 2026-12.

## Related
- [decisions.md](decisions.md) ADR-001..004 · [roadmap.md](roadmap.md) Phase 0.