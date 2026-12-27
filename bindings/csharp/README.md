<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Backtest — backtest and live are byte-identical" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/ci.svg)](https://github.com/wickra-lib/wickra-backtest/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-backtest)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/nuget.svg)](https://www.nuget.org/packages/Wickra.Backtest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/license.svg)](https://github.com/wickra-lib/wickra-backtest#license)

# Wickra Backtest — C#

---

**Backtest and live — for C#. `dotnet add package Wickra.Backtest` — prebuilt native library, no system dependencies.**

C# binding for the [wickra-backtest](https://github.com/wickra-lib/wickra-backtest) engine. It calls the stable
**C ABI** through P/Invoke, so the results are byte-identical to the Rust,
Python, Node.js, WASM, Java, Go, C/C++ and R bindings: one engine kernel behind
every language.

## Install

```bash
dotnet add package Wickra.Backtest
```

The package holds `wickra_backtest` for six runtime identifiers (win, linux and
osx, x64 and arm64), and `dotnet` copies the one your app runs on to its output.

### Requirements

- .NET 8 or later. A project that references the source instead of the package
  also needs `wickra_backtest`, built as below.

### Building from this repository (contributors)

**Build the native library.**

```bash
cargo build -p wickra-backtest-c          # debug   -> target/debug
cargo build -p wickra-backtest-c --release # release -> target/release
```

The test project copies the native library next to the test assembly; for your
own app, ensure `wickra_backtest.dll` / `.so` / `.dylib` is on the load path.

**Test.**

```bash
dotnet test Wickra.Backtest.Tests/Wickra.Backtest.Tests.csproj
```

## Quick start

```csharp
using Wickra.Backtest;

double[] open  = { 100.0, 102.0, 104.0, 98.0 };
double[] high  = { 101.0, 103.0, 104.0, 98.0 };
double[] low   = { 100.0, 102.0,  99.0, 97.0 };
double[] close = { 101.0, 103.0,  99.0, 97.0 };

string spec =
    "{\"symbol\":\"x\",\"timeframe\":\"1h\",\"indicators\":{}," +
    "\"entry\":{\"gt\":[{\"price\":\"close\"},100]}," +
    "\"exit\":{\"lt\":[{\"price\":\"close\"},100]}," +
    "\"sizing\":{\"type\":\"fixed_qty\",\"qty\":1}}";

string reportJson = Backtester.Run(open, high, low, close, spec: spec, capital: 10_000.0);
Console.WriteLine(reportJson);
```

`Backtester.Run(open, high, low, close, volume?, time?, spec, capital)` returns
the `BacktestReport` JSON string. `volume`/`time` default to zeros / `0..n`. An
invalid spec throws `InvalidOperationException`; no panic crosses the boundary.

For a live loop, `StreamingBacktest` takes the same `spec` string and one bar per
`Step`; here `feed` may be the array above or a WebSocket reader:

```csharp
using var bt = new StreamingBacktest(spec, capital: 10_000.0);
foreach (var bar in feed)
{
    bt.Step(bar.Open, bar.High, bar.Low, bar.Close, bar.Volume, bar.Time);
    Console.WriteLine($"{bt.NumTrades} {bt.LatestEquityJson()}");
}
string reportJson = bt.FinishJson();
```

`StreamingBacktest` owns a native handle, so dispose it -- `using`, `Dispose()`,
or `FinishJson()`, which ends the run and releases it. `volume` defaults to 0 and
`time` to the number of bars fed so far. Strategies reading a side feed drive the
run with `StepJson`, passing `{ "candle": ..., "feeds": ... }` per bar. Using a
finished run throws `ObjectDisposedException`.

## Benchmark

P/Invoke is nearly free here: `Step` costs 162 ns per bar and `Backtester.Run`
158 ns, 14 and 5 ns above C on the same 100 000 bars. Run
`benchmarks/Benchmarks.csproj` for your machine; the full table is in
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-backtest/blob/main/BENCHMARKS.md#per-binding-throughput--the-cost-of-the-boundary).

## Documentation

- **API page:** <https://backtest.wickra.org/api/csharp>
- **Example:** [`examples/csharp/Program.cs`](https://github.com/wickra-lib/wickra-backtest/blob/main/examples/csharp/Program.cs) runs an EMA cross both ways and compares the two reports
- **Writing the spec:** the [field reference](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md) and six commented strategies in the [cookbook](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/COOKBOOK.md)
- **Source and issues:** <https://github.com/wickra-lib/wickra-backtest>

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
