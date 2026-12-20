# Spec — Engine (`spec-engine.md`)

> The intended engine design — **no code exists yet**; this spec is the design contract the first implementation must satisfy (ADR-002/003).

## 1. Proposed architecture

```
main() → parse args (seed, steps, output)
  → WorldGen (deterministic PRNG: SplitMix64/PCG) → tiles/actors
  → SimulationStep (CPU reference; Phase 1) ←→ SimulationStep (GPU compute; Phase 2)
  → StateStore (ping-pong buffers) → Exporter (JSON/CSV) / optional viz
```

## 2. Simulation model (v1 proposal, ADR-002)

- Grid world (2D city/terrain layer): terrain types, resources per tile.
- Population dynamics: growth/carrying-capacity per region.
- Optional minimal faction expansion (seeded policy).
- Step function must be **pure** (state-in → state-out) to enable parity.

## 3. Determinism contract (ADR-003)

- Seeded float math with documented accumulation ORDER;
- GPU math must match CPU within tolerance (not bit-exact) for v1;
- Golden fixtures stored for regression (seed 42, N steps, hashed output).

## 4. Benchmark contract (roadmap #11)

- Metrics: steps/sec (CPU vs GPU), peak memory, determinism check bit (0/1).
- Output: JSON report committed to a `benchmarks/` dir on release.

## 5. Test matrix (when code exists)

1. WorldGen determinism: same seed → identical world (hash compare).
2. CPU step invariants: mass/energy conservation (if modeled).
3. Parity: GPU vs CPU within tolerance across seeds 1..5.
4. Long-run: 10k steps no alloc growth (memory profile).
5. CLI: exit codes, bad-seed handling, export checksums.

## Related
- [plan.md](plan.md) §5 · [decisions.md](decisions.md) ADR-002/003 · [roadmap.md](roadmap.md) Phase 1–2