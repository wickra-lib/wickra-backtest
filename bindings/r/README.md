<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Backtest — backtest and live are byte-identical" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/ci.svg)](https://github.com/wickra-lib/wickra-backtest/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-backtest)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/license.svg)](https://github.com/wickra-lib/wickra-backtest#license)

# Wickra Backtest — R

---

**Backtest and live — for R. `install.packages("wickrabacktest", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

R binding for the [wickra-backtest](https://github.com/wickra-lib/wickra-backtest) engine. Compiled C glue
calls the stable **C ABI** via `.Call`, so the results are byte-identical to the
Rust, Python, Node.js, WASM, C#, Java and Go bindings: one engine kernel behind
every language.

## Install

From r-universe:

```r
install.packages("wickrabacktest", repos = "https://wickra-lib.r-universe.dev")
```

R compiles the `.Call` glue; the engine comes ready-made, fetched by `configure`
from the wickra-backtest release that matches the package version.

`WKBT_INC` and `WKBT_LIB` replace that download with an engine of your own. Such a
library has to be found again when R loads the package (`PATH` on Windows,
`LD_LIBRARY_PATH` / `DYLD_LIBRARY_PATH` elsewhere):

```bash
export WKBT_INC="$PWD/bindings/c/include"
export WKBT_LIB="$PWD/target/debug"
export PATH="$PATH:$PWD/target/debug"        # Windows: dll on PATH

R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R
```

### Requirements

- R 4.x with a toolchain (Rtools on Windows, the standard build tools elsewhere)

### Building from this repository (contributors)

```bash
cargo build -p wickra-backtest-c           # debug   -> target/debug
cargo build -p wickra-backtest-c --release # release -> target/release
```

## Quick start

```r
library(wickrabacktest)

open  <- c(100, 102, 104, 98)
high  <- c(101, 103, 104, 98)
low   <- c(100, 102,  99, 97)
close <- c(101, 103,  99, 97)

spec <- paste0(
  '{"symbol":"x","timeframe":"1h","indicators":{},',
  '"entry":{"gt":[{"price":"close"},100]},',
  '"exit":{"lt":[{"price":"close"},100]},',
  '"sizing":{"type":"fixed_qty","qty":1}}'
)

report <- backtest_run(open, high, low, close, spec = spec, capital = 10000)
cat(report)  # BacktestReport JSON
```

- `backtest_run(open, high, low, close, volume = NULL, time = NULL, spec, capital = 10000)`
- `backtest_version()`

`volume`/`time` default to zeros / `0..n-1`. The returned JSON is the same
`BacktestReport` as every other binding; an invalid spec or mismatched inputs
raise an R error, and no panic crosses the FFI boundary.

A live session steps through the bars as they come. Over a finished history keep
to `backtest_run`: from R it is more than twenty times faster.

```r
bt <- backtest_stream_new(spec, capital = 10000)
for (i in seq_along(bar_close)) {
  backtest_stream_step(bt, bar_open[i], bar_high[i], bar_low[i], bar_close[i])
  cat(backtest_stream_num_trades(bt), backtest_stream_latest_equity_json(bt), "
")
}
report <- backtest_stream_finish_json(bt)
```

The handle carries a finalizer, so a run dropped without
`backtest_stream_finish_json()` or `backtest_stream_free()` still releases its
native memory. `time` defaults to the number of bars fed so far, and `volume` to
zero. Strategies reading a side feed drive the run with
`backtest_stream_step_json()`, passing `{"candle": ..., "feeds": ...}` per bar;
using a finished run raises an error.

## Benchmark

`backtest_run` needs 161 ns per bar, as fast as Go or C#, because the vectors
cross into Rust once. `backtest_stream_step` needs 3 527 ns, nearly all of it in
the interpreter: enough for a live feed, not for a parameter sweep. Measured by
`benchmarks/throughput.R`; more in
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-backtest/blob/main/BENCHMARKS.md#per-binding-throughput--the-cost-of-the-boundary).

## Documentation

- **R API page:** <https://backtest.wickra.org/api/r>
- **Example:** [`examples/r/backtest.R`](https://github.com/wickra-lib/wickra-backtest/blob/main/examples/r/backtest.R)
- **How to write `spec`:** [STRATEGY_SPEC.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md)
- **Package builds:** <https://wickra-lib.r-universe.dev/wickrabacktest>

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-backtest/blob/main/SECURITY.md>.

## Disclaimer

Not a trading system. Backtest results are deterministic transforms of the input
data — they are not financial advice and are not indicative of future
performance. Any use in a live trading context is at your own risk. The software
is provided **as is**, without warranty of any kind; see the license files for
the full terms.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-backtest/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-backtest/blob/main/LICENSE-MIT) at your option.
