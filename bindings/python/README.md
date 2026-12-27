<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Backtest — backtest and live are byte-identical" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/ci.svg)](https://github.com/wickra-lib/wickra-backtest/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-backtest)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/pypi.svg)](https://pypi.org/project/wickra-backtest/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/license.svg)](https://github.com/wickra-lib/wickra-backtest#license)

# Wickra Backtest — Python

---

**Backtest and live — for Python. `pip install wickra-backtest` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

Streaming-native backtester for the [Wickra](https://github.com/wickra-lib/wickra)
indicator library. A strategy is a JSON spec, so the backtest values match a live
run and every other language binding by construction.

## Install

```bash
pip install wickra-backtest
```

CPython 3.9 or newer. PyPI has wheels for Linux (glibc and musl), macOS and
Windows, x86-64 and arm64 each, and the package depends on nothing else.

## Quick start

```python
import wickra_backtest as wbt

spec = {
    "symbol": "BTCUSDT", "timeframe": "1h",
    "indicators": {"fast": {"type": "Ema", "params": [12]},
                   "slow": {"type": "Ema", "params": [26]}},
    "entry": {"cross_above": ["fast", "slow"]},
    "exit":  {"cross_below": ["fast", "slow"]},
    "sizing": {"type": "fixed_fraction", "fraction": 0.95},
}
report = wbt.run(opens, highs, lows, closes, spec=spec)
print(report["metrics"])
```

Lists, `array.array` and NumPy arrays all work as inputs (NumPy is not required).

For live trading, or to look at the equity while a test runs, step through the
bars yourself. `StreamingBacktest` is a context manager and reads the same dict:

```python
with wbt.StreamingBacktest(spec=spec, capital=10_000) as bt:
    for bar in feed:
        bt.step(bar.open, bar.high, bar.low, bar.close, bar.volume, bar.time)
        print(bt.num_trades, bt.latest_equity())
    report = bt.finish()
```

Strategies that read a side feed pass it per bar with
`bt.step(..., feeds={"reference": other_close})`.

## Benchmark

About 1.4 million bars a second, by either path: 709 ns per `step` and 673 ns per
bar in `run`. The strategy's own share is what C needs, some 150 ns; the rest is
Python objects. `python -m benchmarks.throughput` measures it, and
`benchmarks/compare_libraries.py` sets the engine beside other Python
backtesters. Table: [BENCHMARKS.md](https://github.com/wickra-lib/wickra-backtest/blob/main/BENCHMARKS.md#per-binding-throughput--the-cost-of-the-boundary).

## Documentation

- **Python API page:** <https://backtest.wickra.org/api/python>
- **Example:** [`examples/python/backtest.py`](https://github.com/wickra-lib/wickra-backtest/blob/main/examples/python/backtest.py)
- **Every key a spec dict may have:** [STRATEGY_SPEC.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md); six worked strategies: [COOKBOOK.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/COOKBOOK.md)
- **The indicators behind `"type"`:** <https://docs.wickra.org/Indicators-Overview>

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
