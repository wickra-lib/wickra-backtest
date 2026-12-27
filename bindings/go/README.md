<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Backtest — backtest and live are byte-identical" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/ci.svg)](https://github.com/wickra-lib/wickra-backtest/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-backtest)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-backtest-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/license.svg)](https://github.com/wickra-lib/wickra-backtest#license)

# Wickra Backtest — Go

---

**Backtest and live — for Go. `go get github.com/wickra-lib/wickra-backtest-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

Go binding for the [wickra-backtest](https://github.com/wickra-lib/wickra-backtest) engine. It calls the
stable **C ABI** through cgo, so the results are byte-identical to the Rust,
Python, Node.js, WASM, C# and Java bindings: one engine kernel behind every
language.

## Install

```bash
go get github.com/wickra-lib/wickra-backtest-go
```

Import that module, not this directory: a release copies the sources there
together with `wickra_backtest.h` and the compiled engine for six platforms
(`lib/linux_amd64`, `lib/darwin_arm64`, `lib/windows_amd64` …), which are not in
git here. A Windows program needs `wickra_backtest.dll` beside the executable or
on `PATH`; elsewhere the binary carries the path.

### Requirements

- Go 1.23+ with cgo enabled and a C compiler (GCC/Clang/MinGW)

### Building from this repository (contributors)

**Build the native library.** The cgo directives in `backtest.go` link against `lib/<goos>_<goarch>/`, so build
the C ABI crate and stage the library into the directory for your platform:

```bash
cargo build -p wickra-backtest-c --release
# Linux x64:   cp target/release/libwickra_backtest.so    bindings/go/lib/linux_amd64/
# macOS arm64: cp target/release/libwickra_backtest.dylib bindings/go/lib/darwin_arm64/
# Windows x64: cp target/release/wickra_backtest.dll      bindings/go/lib/windows_amd64/
```

**Run the tests.**

```bash
cd bindings/go
go test ./...                              # Linux/macOS (rpath resolves the lib)
PATH="$PWD/lib/windows_amd64:$PATH" go test ./...   # Windows: dll on PATH
```

## Quick start

```go
import wickrabacktest "github.com/wickra-lib/wickra-backtest-go"

open  := []float64{100, 102, 104, 98}
high  := []float64{101, 103, 104, 98}
low   := []float64{100, 102, 99, 97}
close := []float64{101, 103, 99, 97}

spec := `{"symbol":"x","timeframe":"1h","indicators":{},` +
    `"entry":{"gt":[{"price":"close"},100]},` +
    `"exit":{"lt":[{"price":"close"},100]},` +
    `"sizing":{"type":"fixed_qty","qty":1}}`

report, err := wickrabacktest.RunSimple(open, high, low, close, spec, 10_000)
if err != nil {
    log.Fatal(err)
}
fmt.Println(report) // BacktestReport JSON
```

- `RunSimple(open, high, low, close, spec, capital)` — zero volume, `0..n` timestamps
- `Run(open, high, low, close, volume, time, spec, capital)` — full control (`volume`/`time` may be `nil`)

The returned JSON is the same `BacktestReport` as every other binding. An invalid
spec or mismatched inputs return an `error` wrapping the engine message; no panic
crosses the FFI boundary.

To trade the strategy instead of testing it, open a stream with the same spec and
call `Step` whenever your exchange connection delivers a closed bar:

```go
bt, err := wickrabacktest.NewStreamingBacktest(spec, 10_000.0)
if err != nil {
	return err
}
defer bt.Close()

for _, bar := range feed {
	if err := bt.Step(bar.Open, bar.High, bar.Low, bar.Close, bar.Volume, bar.Time); err != nil {
		return err
	}
}
report, err := bt.FinishJSON()
```

`StreamingBacktest` owns a native handle, so `Close` must be called -- normally
with `defer`. `FinishJSON` also releases it, and `Close` afterwards is a no-op, so
the two compose. `StepSimple` uses zero volume and the bar index as its
timestamp, mirroring `RunSimple`. Strategies reading a side feed drive the run
with `StepJSON`, passing `{"candle": ..., "feeds": ...}` per bar.

## Benchmark

One cgo call per bar brings streaming to 216 ns, against 148 ns in C; a batch run
crosses once and stays at 155 ns per bar. `go run ./benchmarks` repeats the
measurement, and
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-backtest/blob/main/BENCHMARKS.md#per-binding-throughput--the-cost-of-the-boundary)
sets it beside the other languages.

## Documentation

- **Go API page:** <https://backtest.wickra.org/api/go>
- **Example:** [`examples/go/backtest.go`](https://github.com/wickra-lib/wickra-backtest/blob/main/examples/go/backtest.go), a module of its own that `replace`s this binding with the checkout
- **Strategy language:** [STRATEGY_SPEC.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md), with recipes in [COOKBOOK.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/COOKBOOK.md)
- **Released module:** <https://pkg.go.dev/github.com/wickra-lib/wickra-backtest-go>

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
