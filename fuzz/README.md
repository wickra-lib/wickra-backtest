# Fuzzing Wickra Backtest

[`cargo-fuzz`](https://rust-fuzz.github.io/book/cargo-fuzz.html) harnesses for
the parsing and execution entry points. Fuzzing requires a nightly Rust
toolchain; on the stable toolchain the same invariants are covered by the
property tests in `crates/wickra-backtest-core/tests/properties.rs`.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01
```

Use this date and not plain `nightly`: it is the compiler `ci.yml` fuzzes with,
so a crash found here is a crash there.

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | The strategy-spec parser with arbitrary input. |
| `run_json` | The unified `run_json` entry point with arbitrary input. |
| `engine_run` | The engine over arbitrary candle sequences. |
| `fill_model` | The execution / fill model over arbitrary candle sequences. |
| `data_loader` | The candle data loaders with arbitrary input. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu run_json
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu engine_run
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu fill_model
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu data_loader
```

None of them stops by itself. CI bounds each of the five to half a minute:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```

A backtest that cannot run has to say so. A spec the parser refuses, a request
with a missing field and a CSV row that is no candle each end in an `Err` with a
message, and no candle sequence makes the engine or the fill model panic.
