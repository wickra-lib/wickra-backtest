# Wickra Backtest — C / C++ examples

A backtest in one call, the same backtest bar by bar, and both again from C++.
`example.c` and `streaming.c` include only
[`wickra_backtest.h`](../../bindings/c/include/wickra_backtest.h); `cpp_smoke.cpp`
uses the RAII layer
[`wickra_backtest.hpp`](../../bindings/c/include/wickra_backtest.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-backtest-c --release
```

CMake finds the result in `target/release/`: `libwickra_backtest.so` or `.dylib`,
on Windows `wickra_backtest.dll` with its import library
`wickra_backtest.dll.lib`.

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/example.c -I bindings/c/include -L target/release -lwickra_backtest -lm -o example
LD_LIBRARY_PATH=target/release ./example        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/example.c -I bindings/c/include target/release/wickra_backtest.dll -lm -o example.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `cpp_smoke.cpp` | C++ example for the wickra-backtest C ABI, through the optional RAII wrapper (`wickra_backtest.hpp`). |
| `example.c` | Minimal C example for the wickra-backtest C ABI. |
| `example_cpp.cpp` | C++ build of the minimal C example. |
| `streaming.c` | Streaming example for the wickra-backtest C ABI. |
| `streaming_cpp.cpp` | C++ build of the streaming example, from the same source as the C target. |

## Usage shape

A batch run has no handle: `wickra_backtest_run` takes the arrays and the spec and
hands back one report string to release. A stream has one, and it ends in one of
two ways: `finish_json` returns the report and takes the handle with it, `free`
drops the run. [`bindings/c/README.md`](../../bindings/c/README.md) lists all
twelve exports.
