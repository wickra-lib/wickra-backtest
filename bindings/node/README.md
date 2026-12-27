<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Backtest — backtest and live are byte-identical" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/ci.svg)](https://github.com/wickra-lib/wickra-backtest/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-backtest)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/npm.svg)](https://www.npmjs.com/package/wickra-backtest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-backtest/license.svg)](https://github.com/wickra-lib/wickra-backtest#license)

# Wickra Backtest — Node.js

---

**Backtest and live — for Node.js. `npm install wickra-backtest` — prebuilt native binary, no system dependencies.**

Node.js binding for the [wickra-backtest](https://github.com/wickra-lib/wickra-backtest) engine, built with
napi-rs. It runs a strategy spec over OHLCV arrays and returns the report as a
JSON string — byte-identical to the Rust, Python, WASM, C#, Java, Go, C/C++ and
R bindings: one engine kernel behind every language.

## Install

```bash
npm install wickra-backtest
```

npm adds one optional package with the engine for your machine, for example
`wickra-backtest-linux-x64-gnu` or `wickra-backtest-win32-arm64-msvc`; there are
six of them.

### Requirements

- Node.js 22 or newer (`engines` in `package.json`)

### Building from this repository (contributors)

**Build.**

```bash
cd bindings/node
npm install
npm run build      # compiles the Rust addon and regenerates index.js / index.d.ts
```

**Test.**

```bash
npm test
```

## Quick start

```js
const { run } = require('.'); // or: import { run } from 'wickra-backtest'

const open  = [100, 102, 104, 98];
const high  = [101, 103, 104, 98];
const low   = [100, 102,  99, 97];
const close = [101, 103,  99, 97];
const volume = [0, 0, 0, 0];
const time   = [0, 1, 2, 3];

const spec = JSON.stringify({
  symbol: 'x', timeframe: '1h', indicators: {},
  entry: { gt: [{ price: 'close' }, 100] },
  exit:  { lt: [{ price: 'close' }, 100] },
  sizing: { type: 'fixed_qty', qty: 1 },
});

const report = JSON.parse(run(open, high, low, close, volume, time, spec, 10_000));
console.log(report.metrics);
```

`run(open, high, low, close, volume, time, specJson, capital?)` returns the
`BacktestReport` as a JSON string (`symbol`, `timeframe`, `metrics`, `trades`,
`equity`, `fees_paid`, `initial_capital`); `capital` defaults to 10,000. An
invalid spec throws.

For strategies that use microstructure feeds, `runJson(requestJson)` takes one
request bundle (candles + spec + optional order-book / trade / derivatives /
cross-section / reference feeds) and returns the same report JSON:

```js
const { runJson } = require('.');
const report = JSON.parse(runJson(JSON.stringify({ capital: 1000, spec, candles, books })));
```

See the [microstructure guide](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/MICROSTRUCTURE.md) for the feed shapes.

`StreamingBacktest` runs the spec for a live loop. It is also the faster way in
from Node (see [Benchmark](#benchmark)), so a long history may go through it too:

```js
const { StreamingBacktest } = require('.');

const bt = new StreamingBacktest(specJson, 10000);
for (const bar of feed) {
  bt.step(bar.open, bar.high, bar.low, bar.close, bar.volume, bar.time);
  console.log(bt.numTrades, JSON.parse(bt.latestEquityJson()));
}
const report = JSON.parse(bt.finishJson());
```

`volume` defaults to 0 and `time` to the number of bars fed so far. Strategies
that read a side feed drive the run with `stepJson` instead, passing
`{ candle, feeds }` per bar. `finishJson()` ends the run; `close()` discards one
without producing a report.

## Benchmark

Node is the one binding whose batch path is the slow one: 395 ns per bar for
`run`, 291 ns for `step`. Six JavaScript arrays have to be converted for the
batch, which costs more than 100 000 calls with plain numbers.
`node benchmarks/throughput.js` shows it on your machine;
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-backtest/blob/main/BENCHMARKS.md#per-binding-throughput--the-cost-of-the-boundary)
has all languages.

## Documentation

- **API page:** <https://backtest.wickra.org/api/node>, types in [`index.d.ts`](https://github.com/wickra-lib/wickra-backtest/blob/main/bindings/node/index.d.ts)
- **Example:** [`examples/node/backtest.js`](https://github.com/wickra-lib/wickra-backtest/blob/main/examples/node/backtest.js) reads a CSV, runs it both ways and exits non-zero if the reports differ
- **Spec reference and recipes:** [STRATEGY_SPEC.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md), [COOKBOOK.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/COOKBOOK.md)
- **In the browser** use [`wickra-backtest-wasm`](https://www.npmjs.com/package/wickra-backtest-wasm) instead of this addon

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
