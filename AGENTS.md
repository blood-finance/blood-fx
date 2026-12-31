# `blood-fx` — Agent & Contributor Guide

Exact fixed-point multi-currency FX quoting, spread markup, and rational triangulation (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_fx.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `rate.blood` — Scaled integer FX rates, ISO 4217 minor units, and 128-bit directional rounding
- `triangulate.blood` — Exact rational multi-hop currency triangulation with zero intermediate float drift
- `fx_tests.blood / bench_tests.blood` — Rounding, triangulation, overflow, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and zero IEEE-754 floats.
- Reject zero/negative rates, same-currency arbitrage inconsistencies, and overflow cleanly.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
