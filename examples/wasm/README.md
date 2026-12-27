# Wickra Backtest WASM examples

One script, `backtest.cjs`, which runs the [WASM binding](../../bindings/wasm)
under Node. A page that runs the same engine in the browser is a project of its
own: [backtest-live.wickra.org](https://backtest-live.wickra.org), source in
[wickra-backtest-live](https://github.com/wickra-lib/wickra-backtest-live).

## Build

`require` needs the CommonJS form of the module, wasm-pack's `nodejs` target:

```bash
wasm-pack build bindings/wasm --target nodejs --out-dir pkg
```

## Run

```bash
node examples/wasm/backtest.cjs
```

It reads [`sample.csv`](../sample.csv) and [`ema-cross.json`](../ema-cross.json),
backtests the whole series, feeds the bars again one at a time and compares the
two reports. In a browser a WebSocket would deliver those bars; the calls stay
the same, and they are the ones the Node addon has.

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the exports and the npm package.
- [`examples/node/backtest.js`](../node/backtest.js) — the same program on the native addon.
