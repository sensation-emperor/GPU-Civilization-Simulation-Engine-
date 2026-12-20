# Spec — CI (`spec-ci.md`)

> CI for `GPU-Civilization-Simulation-Engine-`: **none exists** (no workflows, no tests, no code). This spec defines the intended CI shape per ADR-004.

## 1. Current state

- `.github/`: absent. Zero workflows; zero actions history.

## 2. Intended CI (post-code, Phase 1 #7)

```yaml
on: [push, pull_request]
jobs:
  build-test:                     # CPU-only on hosted runners
    runs-on: ubuntu-latest
    steps: checkout → install toolchain (per ADR-001) → build →
           run unit tests → run parity test (CPU vs CPU-reference)
  gpu-bench:                      # self-hosted runner when available; nightly/manual
    runs-on: [self-hosted, gpu]
    steps: build → parity (GPU vs CPU) → benchmark → upload report
```

## 3. Why CPU-only on hosted runners

- GitHub-hosted runners have no reliable GPU; Vulkan/CUDA tests need real hardware (ADR-004).
- CPU parity tests + determinism tests catch most regressions cheaply.

## 4. Success criteria

PRs build + unit/parity green ≤ 15 min; a benchmark artifact exists for tagged releases.

## Related
- [roadmap.md](roadmap.md) #7/#11 · [decisions.md](decisions.md) ADR-004