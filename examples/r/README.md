# Wickra Backtest examples — R

`backtest.R` loads the installed `wickrabacktest` package, runs
[`ema-cross.json`](../ema-cross.json) over [`sample.csv`](../sample.csv) with
`backtest_run`, then with `backtest_stream_step` for each row, and stops with an
error if the two reports disagree. The package from r-universe will do; to try
the [binding](../../bindings/r) of this checkout, install it against your own
engine:

```bash
cargo build -p wickra-backtest-c --release
export WKBT_INC="$PWD/bindings/c/include" WKBT_LIB="$PWD/target/release"
R CMD INSTALL bindings/r
```

## Run

The script opens its files relative to the repository root, so start it there:

```bash
Rscript examples/r/backtest.R
```
