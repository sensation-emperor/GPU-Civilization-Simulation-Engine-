# Security (`security.md`)

> Threat review for `GPU-Civilization-Simulation-Engine-`: **no code exists, so the surface is minimal today; the contract for when code lands is the value.**

## 1. Current state

- Zero code → zero attack surface. Supply chain = none.

## 2. Forward security contract (when code lands)

| # | Area | Requirement |
| --- | --- | --- |
| S1 | Network | No listeners; no outbound calls (fully offline simulation) |
| S2 | Supply chain | Pinned deps (vcpkg baseline/Cargo.lock); review pinned versions on a schedule |
| S3 | Inputs | Seed/CLI only — validate ranges (reject absurd sizes/steps); no file parsing beyond own exports |
| S4 | Weights/assets | None (no models, no downloaded assets) |
| S5 | GPU safety | Bounds-checked buffers; compute dispatches size-limited by device caps; no OOB writes accepted even on malformed drivers-inflicted paths |
| S6 | Reporting | Add `SECURITY.md` (GitHub private advisories) when the first code commit lands |

## 3. Posture

Placeholder: no risk. Code: local-only + pinned deps keeps it low; the parity/invariant tests double as safety nets.

## Related
- [privacy-policy.md](privacy-policy.md) · [spec-engine.md](spec-engine.md)