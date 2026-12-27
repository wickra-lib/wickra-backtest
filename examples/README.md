# Wickra Backtest examples

`ema-cross.json` is a fast/slow EMA crossover with a trailing stop;
`sample.csv` is a small synthetic OHLCV series.

## Rust — `examples/rust/`

| Example | What it does |
| --- | --- |
| `src/main.rs` | Run the shared EMA-cross strategy from Rust, both ways. |

## C / C++ — `examples/c/`

Five programs from three sources, run by `ctest` with a golden replay:

```bash
cargo build -p wickra-backtest-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `cpp_smoke.cpp` | C++ example for the wickra-backtest C ABI, through the optional RAII wrapper (`wickra_backtest.hpp`). |
| `example.c` | Minimal C example for the wickra-backtest C ABI. |
| `example_cpp.cpp` | C++ build of the minimal C example. |
| `streaming.c` | Streaming example for the wickra-backtest C ABI. |
| `streaming_cpp.cpp` | C++ build of the streaming example, from the same source as the C target. |

## C# — `examples/csharp/`

| Example | What it does |
| --- | --- |
| `Program.cs` | Run the shared EMA-cross strategy from C#, both ways. |

## Go — `examples/go/`

## R — `examples/r/`

## Java — `examples/java/`

## Python — `examples/python/`

## Node.js — `examples/node/`

## WASM — `examples/wasm/`

`backtest.cjs` loads the `nodejs` build of the module; the page that runs the
engine in a browser is [backtest-live.wickra.org](https://backtest-live.wickra.org).

## Example datasets

All ten programs read the two files at the top of this directory, `sample.csv`
and `ema-cross.json`. `strategies/` has six more specs, explained in the
[cookbook](../docs/COOKBOOK.md); the inputs and reports the tests compare are in
[`../golden/`](../golden).

## One example per language

Each directory holds one runnable program that does the same thing: read
`sample.csv` and `ema-cross.json`, run the whole series at once, then feed the
same bars one at a time and check that the two reports agree. That check is the
point -- a live loop is the streaming path with a socket in place of the file, so
a backtest is not a separate model of the strategy.

| Language | Run it | Needs |
|---|---|---|
| Python | `python examples/python/backtest.py` | `maturin develop` in `bindings/python` |
| Node | `node examples/node/backtest.js` | `npm run build` in `bindings/node` |
| WASM | `node examples/wasm/backtest.cjs` | `wasm-pack build bindings/wasm --target nodejs --out-dir pkg` |
| R | `Rscript examples/r/backtest.R` | `R CMD INSTALL bindings/r` |
| Rust | `cargo run -p wickra-backtest-examples` | nothing |
| Go | `cd examples/go && go run .` | the C ABI staged under `bindings/go/lib/<goos>_<goarch>/` |
| C# | `dotnet run --project examples/csharp` | `cargo build -p wickra-backtest-c` |
| Java | `mvn -f examples/java compile exec:exec` | `cargo build -p wickra-backtest-c`, then `mvn -f bindings/java install` |

Every one of them prints the same numbers, because they share one engine --
and every one of them exits non-zero if its two reports disagree. CI runs all
ten, each in the job that has just built that language's binding, so an
example that stops working fails the build rather than waiting for a reader
to try it.
