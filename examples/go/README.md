# Wickra Backtest examples — Go

`backtest.go` tests the EMA cross of [`ema-cross.json`](../ema-cross.json) on
[`sample.csv`](../sample.csv), once as a batch and once bar by bar, and fails if
the reports are not the same. Its `go.mod` replaces the published module with
[`bindings/go`](../../bindings/go), so the engine has to lie in that directory's
`lib/`; for Linux x86-64:

```bash
cargo build -p wickra-backtest-c --release
mkdir -p bindings/go/lib/linux_amd64
cp target/release/libwickra_backtest.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```
