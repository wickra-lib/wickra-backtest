# Wickra Backtest examples — C#

`Program.cs` runs the EMA cross of [`ema-cross.json`](../ema-cross.json) over
[`sample.csv`](../sample.csv) with the [C# binding](../../bindings/csharp) of this
checkout. The project copies the engine from `target/debug`, so a debug build
comes first:

```bash
cargo build -p wickra-backtest-c
```

## Run

```bash
dotnet run --project examples/csharp -c Release
```

## The examples

| Example | What it does |
|---------|--------------|
| `Program.cs` | `Backtester.Run` over the whole file, then `StreamingBacktest.Step` per bar; exits non-zero if the two reports differ. |
