# Spec — Start & Build (`spec-start.md`)

> Status: **nothing to run yet** — the repository contains no buildable code. This spec defines the expected build path (post ADR-001) and what "running" will mean.

## 1. Current state

- No manifest, no source, no binary. `git clone` + README is all that exists.

## 2. Expected quickstart (post-decision, per ADR-001)

```bash
git clone https://github.com/sensation-emperor/GPU-Civilization-Simulation-Engine-.git
cd GPU-Civilization-Simulation-Engine-
# runtime-dependent (Vulkan / CUDA / wgpu):
cmake -B build -S . && cmake --build build      # C++ paths
cargo build --release                           # Rust path
./sim --seed 42 --steps 1000                    # headless runner (Phase 3)
```

## 3. Prerequisites (anticipated)

| Runtime | Toolchain | GPU |
| --- | --- | --- |
| Vulkan | CMake 3.20+, C++23 compiler, Vulkan SDK | Any Vulkan-capable |
| CUDA | NVCC + host compiler | NVIDIA |
| wgpu | Rust stable | Any of Vulkan/Metal/DX12/WebGPU |

## 4. Verification criteria (when code exists)

1. `sim --seed 42 --steps 100` produces stable output across runs (determinism contract).
2. GPU parity test equals CPU reference within tolerance.
3. Benchmark prints steps/sec and peak memory.

## 5. Troubleshooting (anticipated)

| Symptom | Likely cause |
| --- | --- |
| No GPU/device at runtime | Headless fallback or clear error (proposed in Phase 2) |
| Driver errors | Vulkan SDK version mismatch; CUDA toolkit vs driver mismatch |
| CI GPU-less | CI covers CPU-only; GPU on self-hosted (ADR-004) |

## 6. First reads

[README.md](README.md) → [decisions.md](decisions.md) (open choices) → [roadmap.md](roadmap.md).