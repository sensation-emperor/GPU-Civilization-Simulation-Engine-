# Spec — Data (`spec-data.md`)

> Intended data structures for the engine (no code yet — forward contract).

## 1. World state (proposed)

| Type | Contents |
| --- | --- |
| `Tile` | terrain type, resources, population, moisture/temperature fields |
| `Actor/Faction` | seeded policy params, position, population count |
| `RNGState` | per-seed PRNG state (SplitMix64/PCG) for reproducible streams |

## 2. Storage

- In-memory grid (SoA layout preferred for GPU: separate float arrays per field).
- Exports: JSON/CSV snapshots; benchmark JSON reports.
- No database, no network, no personal data — synthetic worlds only.

## 3. Privacy classification

None — no data collection, no PII, no telemetry. See [privacy-policy.md](privacy-policy.md).

## 4. Data-quality contract

- Determinism: same seed → same world + same step sequence (hash-stable) per ADR-003.
- Numeric tolerance for GPU-vs-CPU parity documented in [spec-engine.md](spec-engine.md).

## Related
- [spec-engine.md](spec-engine.md) · [decisions.md](decisions.md) ADR-003