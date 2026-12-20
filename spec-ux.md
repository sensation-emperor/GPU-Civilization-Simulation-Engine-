# Spec — UX (`spec-ux.md`)

> Intended user experience (no code yet).

## 1. Primary surface: headless CLI (v1)

```
sim --seed 42 --steps 1000 [--export world.json] [--bench bench.json]
```

- Deterministic, scriptable, CI-friendly.
- Progress to stderr; silence on success.

## 2. Secondary (optional, Phase 3)

- PNG frame export or terminal heatmap of the map.
- Minimal interactive viewer only if scope decision allows (ADR-002).

## 3. UX contract

| Principle | Detail |
| --- | --- |
| Predictable | Seed + steps → identical outputs |
| Verifiable | `--bench` writes machine-readable report |
| Error-clearly | Exit codes + stderr diagnostics ([spec-errors.md](spec-errors.md)) |
| No GUI friction | v1 never requires a window |

## Related
- [spec-errors.md](spec-errors.md) · [roadmap.md](roadmap.md) Phase 3