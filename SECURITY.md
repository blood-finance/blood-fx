# Security Policy (`blood-fx`)

> **Pre-Alpha / Unaudited:** `blood-fx` is experimental and has not undergone an independent security audit.

## Security Scope

High-priority issues for `blood-fx` include:
- Silent integer overflow, underflow, truncation, or rounding errors in 128-bit widening arithmetic or minor-unit conversions
- Acceptance of zero, negative, malformed, or overflowing rate strings in `parse_scaled_rate`
- Validation bypasses for crossed (`bid > ask`), zero-bid, same-currency, or expired (`now_unix >= valid_until_unix`) quotes
- Non-deterministic triangulation path selection, infinite loops on cyclic quote graphs, or inclusion of stale quotes
- Any accidental capability creep out of `caps: []` or introduction of floating-point arithmetic

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
