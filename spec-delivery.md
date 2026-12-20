# Spec — Delivery (`spec-delivery.md`)

> Intended delivery model (no artifacts yet).

| Aspect | Intended |
| --- | --- |
| Distribution | GitHub source; tagged releases with binaries per platform once Phase 2 lands |
| Build | CMake (C++ paths) or Cargo (Rust path) per ADR-001 |
| Dependencies | Pinned (vcpkg baseline / Cargo.lock) |
| Releases | Semantic tags + changelog + benchmark report artifact |
| Hosting | None — local engine |

Reproducibility is the contract: a clean checkout + pinned toolchain must reproduce builds and (CPU-side) simulation outputs.

## Related
- [spec-start.md](spec-start.md) · [roadmap.md](roadmap.md) Phase 3