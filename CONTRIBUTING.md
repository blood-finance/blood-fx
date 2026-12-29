# Contributing to `blood-fx`

`blood-fx` is a pure, deterministic, zero-capability (`caps: []`) fixed-point foreign-exchange arithmetic and triangulation library.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Zero floating-point operations:** Every FX rate conversion, spread calculation, inversion, and multi-hop composition uses exact `10^9`-scaled `u64` rates and overflow-checked 128-bit widening arithmetic (`std.u64.mul_hi` + `wrapping_mul` + exact 128-by-64 division).
- **Deterministic triangulation:** `find_rate` must remain independent of quote insertion order, enforce strict stale-quote exclusion (`now_unix >= valid_until_unix`), prevent cycles, and tie-break equal-hop paths lexicographically.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --workers 4 --fail-under 85
```

Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers resolve cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
