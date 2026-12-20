# Spec — Errors (`spec-errors.md`)

> Intended error contract (no code yet).

| Exit code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Usage error (bad flags/seed) |
| 2 | Initialization/device error (no GPU when required) |
| 3 | Simulation failure (parity/invariant violation) |
| 4 | Export/write failure |

Principles: failures never silent (stderr diagnostics + optional `--log file`); CLI must document exit codes in `--help`; determinism violations abort rather than degrade.

## Related
- [spec-ux.md](spec-ux.md) · [spec-engine.md](spec-engine.md) §5