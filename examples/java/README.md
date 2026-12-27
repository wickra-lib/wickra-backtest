# Wickra Backtest examples — Java

A small Maven project around one class,
`org.wickra.backtest.examples.Backtest`: it reads
[`sample.csv`](../sample.csv) and [`ema-cross.json`](../ema-cross.json), calls
`Backtester.run`, repeats the run with a `StreamingBacktest`, and exits non-zero if
the reports differ. It takes `org.wickra:wickra-backtest` from your local Maven
repository, so install the [Java binding](../../bindings/java) there first:

```bash
cargo build -p wickra-backtest-c
mvn -f bindings/java install
```

## Run

JDK 22 or newer; the pom passes `--enable-native-access=ALL-UNNAMED` and the
library directory to the JVM:

```bash
mvn -f examples/java compile exec:exec
```
