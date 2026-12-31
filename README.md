<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-fx — Scaled integer FX conversion, 128-bit rounding & exact rational triangulation" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Scaled integer FX conversion, 128-bit rounding &amp; exact rational triangulation.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-94.56%25-238636?style=flat-square" alt="Mutation kill rate 94.56%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production host `needs {}` · zero floating-point operations |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint · 14/14 VM & `-O3` native · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (2,039 cases, 34 corpus, **765 edges** observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **94.56%** (139/147 viable killed, 8 survived, **0 unviable**, 0 timeouts; 100% in `rate.blood`) |
| **Native `-O3` Speed** | `bench_convert_100_fx`: **9.15 µs/iter** (~91.5 ns/conversion across 0/2/3-decimal pairs & 4 rounding modes) · `bench_triangulate_aud_eur`: **0.69 µs/iter** (2-hop `AUD -> USD -> EUR` on 6-quote book) |

## Features (`v0.1.0`)

- **Exact 128-Bit Fixed-Point FX Arithmetic (`rate.blood`):**
  - `RATE_SCALE = 1_000_000_000` (`10^9` pip scale), `CurrencySpec { code, minor_decimals }` (`0..=4` supporting JPY `0`, USD/EUR/AUD `2`, KWD `3`, CLF `4`), `RoundingMode` (`Floor`, `Ceil`, `HalfUp`, `HalfEven` banker's rounding), `FxRate`, and `TwoWayQuote`.
  - Exact widening multiplication `mul_u64_wide(a, b) -> Wide128` (`std.u64.mul_hi` + `wrapping_mul`), exact 128-by-64 unsigned division `div_rem_u128_by_u64`, and overflow-checked rounded division `div_round_u128_by_u64` (overflow-free across the full `1..=u64::MAX` divisor range, including high-bit divisors `>= 2^63`).
  - Strict rate codecs: `parse_scaled_rate(raw)` parses `"1.543250000"`, `"150"`, or `"0.00665"` into exact `10^9`-scaled `u64` while rejecting empty, zero, signed, whitespace, `> 9` decimal places, malformed dots/non-digits, and `u64` overflow; `format_scaled_rate(rate_scaled)` formats canonical 9-decimal text with lossless roundtrip for all positive rates.
  - `convert_minor_units(amount_minor, base_decimals, quote_decimals, rate_scaled, rounding)` converts across any `0..=4` minor-unit currency pair in a single exact 128-bit multiply-and-divide (`10^(9 + base_decimals - quote_decimals)`), verified against Python `decimal.Decimal` reference vectors.
  - Quote helpers: `validate_fx_rate`, `validate_two_way_quote` (rejecting invalid currency codes, `base == quote`, `bid == 0`, `bid > ask`, and `now_unix >= valid_until_unix`), overflow-free `mid_rate`, exact `spread_bps` (`round_half_even((ask - bid) * 10_000 / mid)`), `invert_rate`, and `compose_rates`.
- **Deterministic Multi-Hop Triangulation (`triangulate.blood`):**
  - `FxBook` (`new`, `len`, `is_empty`, `add_rate`, `add_two_way_quote`, `remove_rate`) storing validated market quotes keyed by directed `(base_ccy, quote_ccy)` pair with **latest-write-wins replacement** semantics (newer quotes supersede older quotes regardless of rate direction or expiry).
  - `find_rate(book, from_ccy, to_ccy, now_unix, max_hops, rounding) -> TriangulatedRate` supports identity (`0` hops), direct 1-hop, inverted 1-hop, and 2-hop / 3-hop+ cross-currency triangulation (up to `MAX_TRIANGULATION_HOPS = 8`).
  - Composes forward and inverted hops as an exact multi-limb unsigned rational product and applies `rounding` **once** at the end of the path (avoiding premature inverse rounding and intermediate double-rounding, so cancelling factors like `0.6 / 0.6` yield exact `1.000000000`).
  - Guarantees strict stale-quote exclusion (`now_unix >= valid_until_unix`), direct-over-inverted preference, per-path cycle protection with bounded BFS frontier (so an overflowing or underflowing prefix never suppresses valid alternative prefixes through a shared intermediate currency), and insertion-order-independent lexicographic hop tie-breaking across distinct directed pairs.

## Install

```sh
blood pkg add github:blood-finance/blood-fx@v0.1.0 --name blood_fx
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_fx"
        source: .Git {
            url: "https://github.com/blood-finance/blood-fx"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_fx
```

## Quick Example

```blood
namespace demo

pub fn convert_aud_to_eur(amount_aud_cents: u64, now_unix: u64) -> u64 fails { blood_fx.Error } {
    let book: blood_fx.FxBook = blood_fx.FxBook.new()
    book.add_rate(blood_fx.FxRate {
        base_ccy: "AUD",
        quote_ccy: "USD",
        rate_scaled: blood_fx.parse_scaled_rate("0.654321000")?,
        valid_until_unix: now_unix + 60,
    })?
    book.add_rate(blood_fx.FxRate {
        base_ccy: "EUR",
        quote_ccy: "USD",
        rate_scaled: blood_fx.parse_scaled_rate("1.085246000")?,
        valid_until_unix: now_unix + 60,
    })?

    let cross: blood_fx.TriangulatedRate = blood_fx.find_rate(
        book,
        "AUD",
        "EUR",
        now_unix,
        2,
        blood_fx.RoundingMode.HalfEven,
    )?
    blood_fx.convert_minor_units(amount_aud_cents, 2u8, 2u8, cross.rate_scaled, blood_fx.RoundingMode.HalfEven)?
}
```

> Star `blood-fx` to keep exact 128-bit pip arithmetic and single-rounding multi-hop FX triangulation handy.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_fx.bench_convert_100_fx` | **9,149.2 ns/iter** | 9,192.0 ns/iter | 1.7 MiB | 100 exact 128-bit conversions (`USD->JPY`, `JPY->USD`, `USD->KWD`, `AUD->EUR`) across all 4 rounding modes |
| `blood_fx.bench_triangulate_aud_eur` | **692.9 ns/iter** | 708.7 ns/iter | 1.8 MiB | Deterministic 2-hop `AUD -> USD -> EUR` exact-rational triangulation with stale-quote exclusion, unrounded inversion & lexicographic ordering on 6-quote book |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
