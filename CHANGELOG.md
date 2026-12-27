# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs say what this repository has.** The example READMEs described
  other files and commands than the ones there; Node.js 22 is required, not 18;
  the npm WebAssembly package is wasm-pack's bundler build.
- **Dependency updates from Dependabot (#191-#195):** `@napi-rs/cli` 3.11.1 and
  `es-toolkit` 1.54.0 in the Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0,
  `exec-maven-plugin` 3.7.0, and twelve GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230 and
  `pin-project-lite` 0.2.19:** `cargo deny check` failed on the advisories of
  `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the yanked
  `serde` 1.0.229.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
  The jar is no longer attached to the page as well; it lives on Maven
  Central with its signatures.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and Go 1.27, and
ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 84 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. No manifest changed.
- **Dependabot's monthly updates** (GitHub Actions, Cargo, Maven, npm, NuGet): 8
  pull requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; use setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **url 2.5.9** in the lockfile, for RUSTSEC-2026-0592: a stack overflow in
  `Url::origin()` on nested `blob:` URLs.
- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.
- **parquet 59.3.3** in the lockfile, for RUSTSEC-2026-0595: Bloom filters were
  written as plaintext when writing encrypted Parquet.
- **Assessed as not affecting this project:** RUSTSEC-2026-0543. chrono is
  flagged unmaintained, not vulnerable; it reaches this graph only through
  arrow-array in the optional parquet stack, and arrow has no chrono-free
  release. Remove when arrow drops it.

## [0.2.1] - 2026-10-28

A maintenance release: the engine, its bindings and its results are unchanged.
It ships the security fixes in the dependency tree.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release; the `2.0` requirement already admitted it. It adds `RunningDrawdown`
  and updates `MaxDrawdown` in amortised O(1) with the same values; nothing here
  computes differently.
- **The ecosystem list quotes the backtest registry's count** (495) for the
  products that resolve indicators through it, rather than the core's 514.

### Fixed

- **`central-publishing-maven-plugin` 0.12.0** for the Java binding. Since
  early October the GitHub runners carry Maven 3.10.0, which writes
  `maven-metadata-local.xml` and `_remote.repositories` into the staging
  directory; 0.11.0 bundles them, and Central rejects the deployment with
  "Bundle has content that does NOT have a .pom file".

### Security

- **zstd-sys 2.1.2.** RUSTSEC-2026-0410: on wasm32 the allocator shim zstd-sys
  hands the C library did not check for allocation failure and wrote decoded
  data over the bottom of linear memory. The lock moves to the patched release;
  nothing in the code changes.
- **Thirteen zstd advisories assessed as not affecting this project**
  (RUSTSEC-2026-0391, -0395 to -0406). zstd reaches the graph only through
  parquet 59, which calls nothing but the `zstd::bulk` API -- one-shot
  `compress2` / `decompress` -- with zstd's default features off, so zstd runs
  with no features and zstd-safe with only `std`. The flaws sit in the stream
  encoders and decoders, the `experimental`, `seekable`, `zstdmt` and
  `zdict_builder` code paths, and legacy-frame streaming. The fixes need zstd
  0.14 and zstd-safe 8, which parquet 59 cannot take; the exceptions in
  `deny.toml` and `osv-scanner.toml` carry the reasoning per advisory and go
  with the move to parquet 60.
- **rustls 0.23.46** in the lockfile, for RUSTSEC-2026-0346 to RUSTSEC-2026-0349:
  TLS secrets in the `Debug` output of client session values, application data
  sent to the outer server after an ECH rejection, Brotli certificate
  decompression allocating before authentication, and a ServerHello downgrade to
  classical key exchange.
- **rustls-webpki 0.103.16 and webpki-roots 1.0.10** in the lockfile, for
  RUSTSEC-2026-0382 and RUSTSEC-2026-0381: certificates chaining through the
  distrusted emSign intermediates are refused.

## [0.2.0] - 2026-10-06

Built on wickra 2.0, the formula-audit release of the indicator core. The
indicators wickra corrected compute their published definitions in strategies
too; a spec that uses none of them backtests exactly as before.

### Changed

- **wickra-core 2.0.** The indicators the audit corrected -- among them Keltner,
  Psar / SarExt, Rvi, Inertia, Kvo, the Hilbert family and MAMA, the DeMark and
  candlestick patterns -- return the values of their published definitions.
  wickra's changelog lists every one, with the warmup changes and new defaults.
- **`EstimatedLeverageRatio` is a pair indicator.** wickra-core 2.0 computes
  CryptoQuant's ratio from open interest and the exchange's coin reserve, which
  no derivatives tick carries. The registry feeds it like the other pair
  indicators: the bar close is the open interest, the reference series the
  exchange reserve.

## [0.1.9] - 2026-09-27

A maintenance release: the engine, its bindings and its results are unchanged.
The strategy-spec schema moves to schemars 1.x and still describes exactly the
specs it did.

### Changed

- **schemars 1.x generates the strategy-spec schema.** `schemars` moves from
  0.8.22 to 1.2.2; `strategy_spec_schema()` asks for draft 07 explicitly, since
  1.x would otherwise emit draft 2020-12 (`$defs`, `prefixItems`) and change the
  contract editors and validators read. `schema/strategy_spec.schema.json` is
  regenerated: it describes the same specs -- equal once the textual changes are
  set aside, which are single-value `enum` written as `const`, descriptions
  keeping the line breaks of their doc comments, and `required` in another
  order. The shipped example specs agree with it
  (`scripts/check_example_specs.py`). The Dependabot hold on schemars stays,
  with its comment rewritten: the next version is the same deliberate step.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

### Fixed

- **A release can be finished by a re-run once Maven Central has the bundle.**
  The Java job looks the version up on repo1.maven.org before deploying and
  skips the deploy when it is there, building the jar instead. Central can take
  longer to publish than the plugin polls for; the deploy then fails after the
  bundle was accepted, the jobs behind it -- build provenance and the GitHub
  Release -- are skipped, and a re-run used to fail on the duplicate.

## [0.1.8] - 2026-09-23

A maintenance release: the engine, its bindings and its results are unchanged.
It publishes the refreshed dependency tree and toolchain pins.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release; the `1.0` requirement already admitted it.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 105 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. No manifest changed.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `icu_collections`, `icu_locale_core`, `icu_normalizer`, `icu_normalizer_data`,
  `icu_properties`, `icu_properties_data`, `icu_provider`, `wasip2`,
  `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

## [0.1.7] - 2026-09-17

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but `System.loadLibrary` only ever searched
  `java.library.path`, so a Maven Central consumer got a jar it could not load
  without pointing the JVM at a library it had to build itself. `NativeLoader`
  now resolves in wickra's order: `java.library.path` first (an explicit
  `-Djava.library.path=<dir>` always wins), the bundled copy extracted to a
  temporary file, then every `target/release` or `target/debug` up the tree
  from the working directory and the class's own location.

### Changed

- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **The repository spells shared things the way the family does.** A cross-repo
  scan lined the 24 wickra-lib repositories up and this one differed in: junit
  6.1.2 and the Maven compiler and surefire plugins one line behind (6.1.3 /
  3.16.0 / 3.6.0 now), `Microsoft.NET.Test.Sdk` 18.8.1 and
  `xunit.runner.visualstudio` 3.1.5 where the family tests with 18.9.0 / 4.0.0,
  `@napi-rs/cli` at ^3.7.4 against the family's ^3.9.0, the C example's
  `CMAKE_CXX_STANDARD` 14 where the family builds with 17, and the Go and Java
  binding jobs testing only the newest toolchain -- a `go 1.23` / `release 22`
  floor row on ubuntu now runs alongside stable / 25, so the floor the manifests
  promise is what CI proves. The fuzz job runs the family's pinned
  `nightly-2026-07-01` and the example job's `dotnet-version` reads `8.0.x`.

## [0.1.6] - 2026-09-15

### Security

- **rustls 0.23.45.** RUSTSEC-2026-0285: rustls accepted TLS 1.3 handshake
  messages sent at the wrong encryption level. The lock moves to the
  patched release; nothing in the code changes.

## [0.1.5] - 2026-09-13

### Fixed

- **The R package builds for WebAssembly on r-universe.** `configure`
  refused the wasm target outright, so the `wasm-release` job was red on every
  build. The r-universe wasm image ships cargo and emscripten, so `configure`
  now builds the C ABI staticlib from the release tag's source for
  `wasm32-unknown-emscripten` right there and links it into the package
  object, the way wickra and wickra-verify already did.

## [0.1.4] - 2026-09-02

### Fixed

- **The r-universe deploy went red on every release bump, and the docs described
  why as if it were normal.** `bindings/r/configure` downloads the C ABI from the
  release named by `DESCRIPTION: Version`. The registry tracked this repository's
  default branch, where a bump lands before the release it names is built, so
  every build of a bump commit resolved a 404. Measured over the last fourteen
  commits on `main`: the three release bumps are the only red ones, and the
  middle of them was spared only because the builder did not happen to pick that
  commit up.

  Retrying longer was never the answer. 0.1.1 lost its GitHub release to a failed
  wasm publish, so the version on `main` never gained one at all and the registry
  stayed red until 0.1.2 replaced it.

  The registry now carries `"branch": "*release"` for this package, so r-universe
  resolves the most recent GitHub release instead. `release.yml` drafts a release,
  attaches every asset, and publishes it only once all eight publish jobs have
  succeeded -- so a tag becomes visible to the registry with its assets already in
  place, and a release that never completes leaves the previous one in service.

  `CONTRIBUTING.md` and `scripts/check_r_abi_skew.py` both stated the old
  behaviour as a standing fact and now state this one. The skew check itself is
  unchanged and still warns: main being ahead of the last release is a
  release-readiness signal, it just no longer breaks anything while it waits.

  The registry is a separate repository, so nothing in this release changes what
  this package installs. It changes when r-universe builds it.

## [0.1.3] - 2026-09-02

### Changed

- **The lockfile pinned `wickra-core` 1.0.0 while crates.io served 1.0.4.** The
  requirement in `Cargo.toml` is `1.0`, so nothing had to move for the newer core
  to be admissible -- the gap was the lockfile alone, and a lockfile only advances
  when something asks it to. `cargo update -p wickra-core` closes it in a two-line
  diff; the workspace tests and clippy pass unchanged against the newer core. This
  clears the one stale-lock finding this repository carried in the org-wide version
  snapshot.

### Fixed

- **The Java benchmarks resolved a version that stopped existing two releases
  ago.** `bindings/java/benchmarks/pom.xml` declared `0.1.0` for both its own
  artefact and the `org.wickra:wickra-backtest` dependency it builds against,
  while the project moved to 0.1.1 and then 0.1.2. `scripts/check_version_sync.py`
  runs on every push and passed throughout, because the file was not in its
  touchpoint list -- a check can only fail on a file its list names, so a missing
  entry is silent rather than wrong. Both occurrences now track the release and
  the file is checked, at the same count as `examples/java/pom.xml` beside it.

- **The publish gate refused a tag whose CI had not finished yet.** It required a
  `ci.yml` run on the tagged commit with conclusion `success`; a run still in
  progress reports `pending`, which the check treated exactly like a failure. A
  tag pushed shortly after its merge -- with CI still queued behind this run's own
  build jobs -- was therefore refused for having "no successful ci.yml run", on a
  commit that was green half an hour later. v0.1.2 hit this on its first attempt
  and published unchanged on a rerun.

  The step now waits for that run to settle, bounded to 45 minutes, and says what
  it is waiting on. Anything genuinely red still fails on the spot, so a broken
  commit is refused as fast as before -- only the undecided case waits.
  `timeout-minutes` on the job moves from 10 to 60 to outlive that wait.

## [0.1.2] - 2026-09-01

### Fixed

- **`npm publish` was handed a path npm read as a repository.** The wasm publish
  step passed the packed tarball as a bare relative path
  (`dist/wickra-backtest-wasm-<version>.tgz`). npm parses an argument of that
  shape as the `owner/repo` GitHub shorthand rather than as a file, so it ran
  `git ls-remote ssh://git@github.com/dist/...` and exited with code 128 before
  reaching the registry. A leading `./` marks it as a path; the step now
  publishes `./$tarball`.

  This is what broke 0.1.1. The step had never run under a tag -- `release.yml`
  executes only on `v*` -- and the publish jobs are independent of one another,
  so crates.io, PyPI, npm, NuGet and Maven Central published while
  `wasm-publish` failed. `github-release` needs every publish job, so it was
  skipped: **0.1.1 has no GitHub release and no C ABI archives, and
  `wickra-backtest-wasm` was never published at that version.** Because
  r-universe resolves the C ABI from the release matching `DESCRIPTION`, its R
  builds have been failing on a 404 ever since. Use 0.1.2.

## [0.1.1] - 2026-08-31

### Added

- A gate between building and publishing in `release.yml`. Every publish job now
  waits on it, and it opens only for a pushed `refs/tags/v*` whose commit has a
  successful `ci.yml` run and nothing red. Previously four publish chains fired
  in parallel and `cargo-publish` waited on nothing at all, so crates.io could
  take a version while the wheels were still compiling. `wasm-publish` was split
  into `wasm-build` and `wasm-publish` so its build sits before the gate and npm
  receives the same tarball the release page attaches.
- `go-mirror` builds and tests the assembled module before pushing it. The
  mirror repository has no CI, so a wrongly assembled tree previously went
  public and surfaced when someone else's `go get` broke.
- Build provenance now covers the NuGet package, the Java jar and the six C ABI
  archives, not only the crates, wheels and sdist.
- CodeQL analyses the C#, Java, Go and C/C++ surfaces, with the config file that
  excludes the napi-generated FFI glue. Example code is deliberately included.
- `actionlint.yml` lints the workflows themselves -- shell errors in `run:`,
  unknown keys, undefined action inputs -- with a checksum-pinned binary.
- `codspeed.yml` measures the benches under instrumentation and reports
  regressions on the pull request. The bench crate aliases `criterion` to
  `codspeed-criterion-compat`, without which the run reports nothing.
- CI job `semver`: `cargo-semver-checks` against the last published release of
  each of the four published crates.
- CI job `python-wheel-container-smoke`: builds the manylinux and musllinux
  wheels and imports them, the musl one inside a musl container. That path was
  previously first exercised at the tag.
- `scripts/check_example_specs.py` holds `schema/strategy_spec.schema.json`
  against the seven shipped strategy specs. The Rust test proved they parse;
  nothing proved the published schema still described the same DSL.
- `examples/c/golden_test.c` asserts golden parity through the C ABI, the
  surface all nine other bindings go through and the only one that had no golden
  test of its own. The case list is generated by CMake from the fixture
  directory rather than hand-kept.
- `osv-scanner` runs in CI beside `cargo-deny`, covering the npm, maven, nuget
  and go lockfiles that `cargo-deny` cannot see.
- `version` and `date-released` in `CITATION.cff`.
- `timeout-minutes` on the five jobs that lacked it and inherited GitHub's
  six-hour default.
- `docs/README.md`, the signpost that says where the rest of the documentation
  lives. Without it `docs/` held three real documents and nothing pointing at
  backtest.wickra.org, which is how a second documentation tree starts in a
  repository that already has a site.
- The Java jar is attached to the GitHub Release. `java-publish` stages the
  native libraries for all six platforms into the binding's resources, deploys
  to Maven Central, and now also uploads the packaged jar, so the release page
  carries the same file Maven Central received. It was the only published
  artefact with nothing on the page to match it -- `v0.1.0` shipped wheels,
  sdist, `.node` binaries, npm tarballs, `.crate` files, SBOMs and the `.nupkg`,
  and nothing from Maven Central. The sources and javadoc jars stay on Maven
  Central, where a build tool resolves them on demand.

### Changed

- Branch protection is enabled on `main`: linear history, no force-push, no
  deletion.
- Action pins raised to the family version: `codeql-action` v4.37.9,
  `setup-java` v6.0.0, `r-lib/actions/setup-r` v2.13.0, `action-gh-release`
  v3.0.3, `taiki-e/install-action` v2.87.1. Each SHA is the commit the tag points
  at rather than the tag object.
- `ci.yml` builds only pull requests targeting `main`.
- `wickra-backtest-cli` is built on docs.rs with all features, like the other
  three published crates.

### Fixed

- The cross-library benchmark, which had failed on three consecutive nights
  without anyone noticing -- `bench.yml` only runs on a schedule. Its lockfile
  was compiled on Windows, so `pexpect` (which `ipython` needs only where
  `sys_platform != "win32"`) never entered it; on the ubuntu runner pip found it
  unpinned and `--require-hashes` refused the whole install, so not one
  benchmark ran. The lock is now resolved with `--python-platform linux`, which
  also drops the Windows-only `colorama` and `tzdata` from a file that only ever
  installs on Linux.

- The version inside `packages[""]` in `bindings/node/package-lock.json`, which
  stayed on 0.1.0 while every other declaration moved. A lockfile states the
  root package's version twice and only the first is what a bump rewrites, so
  the second drifts on its own. `scripts/check_version_sync.py` now holds both
  records, and the citation version alongside them -- it had no rule for either,
  which is why a bump could leave them behind and still pass.

### Removed

- The `RUSTSEC-2024-0436` ignore in `deny.toml`. `paste` is no longer in
  `Cargo.lock`, and `cargo-deny` reported the suppression as matching nothing.
- The tag fallback in `github-release`, which resolved the newest existing tag
  on a non-tag event. The gate now refuses those refs outright.

## [0.1.0] - 2026-08-28

### Added

- Tests for `wickra-backtest-cli`, which had none: twelve unit tests beside the
  source for the argument and output helpers, and eleven that run the built
  `wkbt` binary -- argument parsing, the mutually exclusive transform group,
  every output file, the exit codes and error messages, and that `--stream`
  produces byte-identical output to the batch path from the command line.

- `LICENSES/MIT.txt` and `LICENSES/Apache-2.0.txt`: the SPDX-named copies licence
  scanners look for, so the `MIT OR Apache-2.0` expression every manifest
  declares resolves to the texts without guessing which root file is which. The
  licence-copy check covers them, so they cannot drift from the root pair.

- `SUPPORT.md` leads with the documentation and says what support actually is:
  one maintainer, best effort, no service-level agreement. The bug section now
  names the reproducer this engine needs -- the spec, the bars, the binding --
  rather than asking generically for details.

- `ARCHITECTURE.md` gains a navigation table, what is deliberately out of scope,
  the performance characteristics, the stability commitments and the known sharp
  edges. The stability section names the strategy spec as the real public
  contract -- it is what a caller writes in every language, and the committed
  JSON Schema is what stops it changing unnoticed.

- `GOVERNANCE.md` answers the questions it previously left open: how a change
  gets in, how someone becomes a maintainer, and what happens to the project if
  the maintainer stops -- which matters here because a tag publishes to six
  registries in one run that cannot be undone halfway.

- `SECURITY.md` gains the sections a security review looks for: what a reporter
  should expect, what is in scope, an evidence-backed assurance case, how secrets
  are handled, the support timeline, and the remediation policy.

- CI runs `R CMD check` on the built tarball, which is what r-universe runs
  before it will serve the package. `R CMD INSTALL` compiles and loads the
  package but checks nothing, so an undocumented export, a codoc mismatch or a
  test that only resolves from the repository root was invisible here.

- A long-form pull-request template for changes that touch the engine, the C ABI
  or several bindings, carrying the checklists those need: streaming and batch
  agreeing, look-ahead, re-blessing the golden corpus, and regenerating the C
  header along with its vendored copy. The default template and CONTRIBUTING now
  say how to reach it, since GitHub offers no picker.

- A throughput harness for each of the eight non-Rust bindings, under
  `bindings/<lang>/benchmarks/`. All eight run the shared example strategy over
  the same deterministic series, so the numbers are comparable: one engine, and
  the difference between two rows is what that language charges to reach it.
  BENCHMARKS.md gains the measured table.

- A CI job for the cross-library benchmark. The "versus other libraries" section
  of BENCHMARKS.md was the one claim here that reading the code cannot check, and
  nothing ran the harness that produces it. Peers install from a new hash-locked
  `.github/requirements/bench.txt`, and the job fails if either peer does not
  import -- the harness treats an unimportable library as absent and would
  otherwise report a comparison of one.

- Dependabot watches every manifest that has an external dependency: the
  hash-locked CI tooling, the Java example's `org.json`, the fuzz harness's
  `libfuzzer-sys` (its own workspace, so neither the cargo entry nor `cargo deny`
  reached it), and the Go example's module. Version-update PRs are disabled for
  the CI requirements -- security updates are not -- because those two files are
  resolved per target Python by `scripts/update-lockfiles.sh` and a direct edit
  drops the 3.9 backports.

- Retry wrappers around the setup actions in `release.yml`, matching the ones
  `ci.yml` already had. The Windows CDN flake that occasionally hangs
  `actions/setup-node` reaches five runners in the Node build matrix, and a
  release run is the one least worth re-driving: by the time it fails, earlier
  jobs may already have published.

- CI packs what a release publishes. The four crates are packaged and verified
  the way `cargo publish` does, the npm tarball is checked for its entry points
  and native binary, and the NuGet package is packed. None of that ran before the
  tag, so a packaging fault could only appear mid-release, with earlier packages
  already published.

- `artifacts` and `version` scripts for the Node binding. `napi version` rewrites
  the six platform packages' versions, which a release currently edits by hand;
  the release workflow now moves the downloaded binaries through `npm run
  artifacts` so CI and a maintainer run the same command.

- The NuGet package carries the project icon and an XML documentation file, so it
  shows a tile on nuget.org and every summary on its public API reaches callers
  as IntelliSense instead of stopping at the repository boundary.

- A drift guard for the Python type stub. `__init__.pyi` is hand-written and was
  checked by nothing: the completeness test read the module surface and never the
  stub. Five tests now compare the two -- declared names, class members, which
  members are properties, and parameter names, order, keyword-only-ness and
  whether a default exists. Stub drift is a type-checker error in someone else's
  project, so it has to fail here instead.

- The Python package declares what it supports and where it lives: per-version
  classifiers for the whole abi3-py39 range, `3 :: Only`, and Homepage, Issues
  and Changelog URLs beside the Repository one. Wheels are stripped.
- pytest configuration for the Python binding, with `filterwarnings = ["error"]`
  so a DeprecationWarning out of PyO3 fails the suite in the release that
  announces the removal rather than the one that performs it.

- CI runs all ten language examples. Each one runs in the job that has just built
  that language's binding -- Python after the wheel is installed, Node after the
  native module is built, Go and C# and Java and R after the C ABI is -- so the
  example is exercised against the code the same job produced. `gofmt` now covers
  `examples/go` as well as the binding.

- `bindings/c/include/wickra_backtest.hpp`: an optional header-only C++ layer
  over the C ABI. C++ already reached every export through the `extern "C"`
  header; what it lacked was the ownership. The ABI hands out a stream handle and
  a heap string per JSON-returning call, and `finish` consumes the handle rather
  than borrowing it -- so `Stream` carries a `release()` and `String` an `out()`
  that frees the previous bar's value. Ships in the C ABI release tarball beside
  the header it wraps.
- `examples/c/cpp_smoke.cpp`, plus C++ builds of the two C examples. The CMake
  project now enables CXX and runs five ctest cases instead of two, so the C++
  reach is compiled on every CI run.

- The R package ships generated documentation: twelve `.Rd` pages under
  `bindings/r/man`, plus a package-level topic, produced by roxygen from the
  comments that were already there. `R CMD check` reports `Status: OK` where it
  previously warned on every export -- the check r-universe runs before it will
  serve the package.

- Doctests: the facade's front page and the two entry points a caller actually
  reaches for -- `run` and `StreamingBacktest::new` -- now carry runnable
  examples, so the documented API is compiled and executed rather than only read.
  Each shows the same spec run both ways and asserts the two agree.

- The release flow in `CONTRIBUTING.md` now names the three places that say this
  project is unreleased and do not update themselves: the README's Status
  section, its hand-written status badge, and the repository description. The
  seventeen registry badges beside that one are generated and flip on their own.

- A comparison table in the README covering the backtesters this project is
  measured against, on axes that can be checked: languages, engine model, whether
  a strategy is data or code, whether order-book and funding feeds are
  first-class inputs, and the latest published release. Release dates were read
  from PyPI rather than recalled.

- A Testing section in the README: the per-layer inventory, what the shared
  golden corpus actually pins across the ten languages, and what "parity" means
  precisely -- the reports are compared byte for byte rather than to a tolerance,
  which holds only because the corpus names indicators that use IEEE arithmetic
  alone. A case built on a transcendental indicator would need a tolerance, and
  that is now a stated property of the corpus rather than an accident.

- `scripts/check_r_abi_skew.py`, run by CI on every pull request: it asserts that
  the R wrapper links against the C ABI of the version `DESCRIPTION` names. R is
  the one binding whose native half comes from a published release rather than
  from the tree, so no other job sees that pairing -- r-universe does, days
  later. `CONTRIBUTING.md` now also documents that R is published by registering
  the package with the organisation's r-universe registry, not by the tag.

- The README opens with an install command and a runnable example showing the
  same spec run both ways, and the language table carries an install command and
  an example link per binding rather than a quickstart pointer.

- `scripts/update-lockfiles.sh`, which regenerates the Rust, Node and Python
  lockfiles in one place.

- `BacktestReport` carries `symbol` and `timeframe`, echoed from the spec, so a
  stored report says what it is a report of. They are labels rather than
  guarantees: the engine reads whatever candles it is given and does not check
  them against either. `schema_version` stays at 1 -- nothing has been released,
  so no report of the earlier shape exists to distinguish from this one.

- `scripts/check_version_sync.py`: asserts that every version declaration agrees,
  and with `--previous` that none still carries the version being replaced. CI
  runs it on every pull request. The version lives in twenty-odd places across six
  package managers, and a bump that misses one ships a package pinning a binary
  that was never published -- a failure that surfaces on a user's machine, after
  the tag is irreversible.
- A `Releasing` section in `CONTRIBUTING.md`: the touchpoints, the audit, the
  ordering, what a `v*` tag publishes, and why the first release is `v0.1.0`
  rather than a bump.

- `StreamingBacktest.stepJson` on the WASM binding: it could previously carry only
  a reference series (`stepWithRef`), so a strategy reading a derivatives,
  order-book, trade or cross-section feed was unreachable from the browser.
- Runnable examples for Rust, Go, C# and Java under `examples/`, completing one
  per language alongside the existing C pair. The Rust example is a workspace
  member, so it compiles and lints with everything else.
- Runnable examples for Python, Node, WASM and R under `examples/`, each reading
  the same `sample.csv` and `ema-cross.json`, running the series both ways and
  checking the two reports agree. `SUPPORT.md` pointed at "the runnable examples"
  when only the C ones existed.
- A completeness guard for the WASM binding, which had none, and exact-set
  assertions in the Python and Node guards. They compared against a list of names
  that had to exist, so a binding growing a method no other binding has passed
  silently -- and that is a portability lie, since the premise is that one
  strategy runs everywhere. Both directions now fail.
- Streaming golden parity in every reach: the shared cases (`golden/cases/`) are
  now also driven one bar at a time and asserted against the same canonical
  reports (`golden/expected/`) the batch path produces -- in the Rust core, and in
  the Python, Node, WASM, C#, Go, Java and R bindings. The streaming tests
  deliberately have no `WICKRA_BLESS` of their own: a streaming run that needed
  its own baseline would mean the two paths had diverged, which is what this pins
  shut.
- A C example driving the streaming handle (`examples/c/streaming.c`), built and
  run as a second CTest case. It reads the trade count and latest equity point
  between bars, then runs the same bars through the batch entry point and exits
  non-zero if the two reports differ -- so the claim that streaming and batch
  agree is checked from a foreign C consumer, not only from inside Rust.
- R: a streaming reach over the C ABI's handle (`backtest_stream_new` / `_step` /
  `_step_json` / `_equity_json` / `_latest_equity_json` / `_num_trades` /
  `_finish_json` / `_free`). The handle is an externalptr with a registered
  finalizer, so a run dropped without finishing or freeing still releases its
  native memory, and clearing the pointer on finish makes releasing twice a
  no-op rather than a double free.
- Java: a `StreamingBacktest` class over the C ABI's streaming handle (`step` /
  `stepJson` / `equityJson` / `latestEquityJson` / `numTrades` / `isFinished` /
  `finishJson` / `close`), implementing `AutoCloseable`. `finishJson` releases the
  handle too, so a try-with-resources `close` after it is a no-op rather than a
  double free.
- Go: a `StreamingBacktest` type over the C ABI's streaming handle (`Step` /
  `StepSimple` / `StepJSON` / `EquityJSON` / `LatestEquityJSON` / `NumTrades` /
  `IsFinished` / `FinishJSON` / `Close`). `Close` is explicit and idempotent, and
  composes with `FinishJSON`; there is no finalizer, because Go's own contract
  for a resource-holding value is a deferred `Close`, not a cleanup that may or
  may not run.
- C#: a `StreamingBacktest` class over the C ABI's streaming handle (`Step` /
  `StepJson` / `EquityJson` / `LatestEquityJson` / `NumTrades` / `IsFinished` /
  `FinishJson`), implementing `IDisposable` with a finalizer as a backstop, since
  the handle owns Rust-side memory the GC cannot reclaim. Using a finished run
  throws `ObjectDisposedException`.
- Node: a `StreamingBacktest` class (`step` / `stepJson` / `equityJson` /
  `latestEquityJson` / `numTrades` / `isFinished` / `finishJson` / `close`), with
  the regenerated `index.js` and `index.d.ts`. Reporting methods return JSON
  strings the way `run` already does, rather than mirroring the whole report
  shape in napi objects; `volume` defaults to 0 and `time` to the bar index.
- Python: a `StreamingBacktest` class (`step` / `step_json` / `equity` /
  `latest_equity` / `num_trades` / `finish` / `close`, plus context-manager
  support), typed in `__init__.pyi`. `step` takes an optional `feeds` mapping so a
  strategy reading a reference, derivatives, order-book, trade or cross-section
  feed can be driven bar by bar, and `time` defaults to the bar index the way
  `run` defaults it to `range(len)`.
- C ABI: an opaque streaming handle (`wickra_backtest_stream_new` / `_step` /
  `_step_json` / `_equity_json` / `_latest_equity_json` / `_num_trades` /
  `_finish_json` / `_free`), each wrapped in `catch_unwind` like the batch entry
  points. This unblocks bar-by-bar streaming for every binding that goes through
  the C ABI — C, C++, C#, Go, Java and R — which until now could only run a
  whole series at once.
- `StepFeeds` and `StepRequest`: the per-bar counterparts to `RunRequest`, so a
  streaming caller supplies one bar's `reference` / `deriv` / `orderbook` /
  `trades` / `cross_section` as one JSON document instead of a per-language
  argument list that grows with every new feed.
- `StreamingBacktest::new_owned` — a streaming backtest that owns its spec, so the
  handle carries no borrow and can be held across `step`s indefinitely (the
  borrowing `new` is unchanged).
- WASM: a `StreamingBacktest` handle (`step` / `stepJson` / `equityJson` /
  `latestEquityJson` / `numTrades` / `isFinished` / `finishJson` / `close`) that
  drives the engine bar-by-bar in the browser — the same kernel and the same
  values as the batch `run`. The surface matches the Node binding's, since both
  are consumed from JavaScript.
- Workspace scaffold: `wickra-backtest-core` (engine core), `wickra-backtest-data`
  (loaders) and the `wickra-backtest` facade, depending on `wickra-core`.
- `BacktestError` error type and crate `version()` helpers.
- `Candle` input type with conversion to `wickra-core` and derived prices.
- Microstructure feed input types (`TradePrint`, `OrderBook` + `Level`,
  `DerivativesTick`, `TradeSide`): serde-friendly, validated value types with
  `to_core()` conversions into the `wickra-core` trade / order-book / derivatives
  inputs — the data foundation for the trade-flow, order-book and derivatives
  indicators.
- The data-driven `StrategySpec` DSL (`spec.rs`): indicators, entry/exit/short
  conditions, the `Operand`/`Condition` expression trees, sizing, costs,
  slippage, risk and execution models, with `parse`/`validate` and structural
  reference checking.
- Engine MVP: a minimal hand-written indicator registry (`Sma`/`Ema`/`Rsi`/`Atr`)
  behind a uniform `EvalIndicator`, rule evaluation (`rules.rs`), long-only
  portfolio accounting (`portfolio.rs`), performance metrics (`metrics.rs`), the
  `BacktestReport` (`report.rs`) and the event-driven loop (`engine.rs`) with
  `run`/`run_with_capital`. Look-ahead bias is structurally prevented
  (signal-on-close, fill-on-next-open); fixed fee + fixed-bps slippage and
  close-based stop/target are modelled.

- Python binding (`wickra-backtest`, PyO3 + maturin, abi3-py39): `wickra_backtest.run(open, high, low, close, …, spec=…)`
  runs a strategy spec over OHLCV arrays (lists or NumPy) and returns the report
  as a dict. A CI job builds and tests it on Linux/macOS/Windows.
- Node.js binding (`wickra-backtest`, napi-rs): `run(open, high, low, close, volume, time, specJson, capital?)`
  returns the report as a JSON string. The same strategy is byte-identical to the
  Rust and Python results.
- WASM binding (`wickra-backtest-wasm`, wasm-bindgen): `run(...)` over
  `Float64Array`s returns the report JSON — **backtest in the browser**, with the
  same kernel and values as the Rust/Python/Node bindings (four-language parity).
- C ABI (`wickra-backtest-c`): a cdylib/staticlib exposing
  `wickra_backtest_run(...) -> int` (report written to `*out_json`, freed with
  `wickra_backtest_free_string`), `wickra_backtest_version()`, with a
  cbindgen-generated `wickra_backtest.h` and a C example that also compiles as
  C++ (the header is `extern "C"`). This is the hub for the Go / C# / Java / R
  bindings. No panic crosses the boundary; the FFI round-trip is byte-identical
  to the other bindings — this is the C and C++ language reach, giving
  ten-language parity (Rust, Python, Node.js, WASM, C, C++, C#, Go, Java, R).
- C# binding (`Wickra.Backtest`, P/Invoke over the C ABI): `Backtester.Run(open,
  high, low, close, …, spec, capital)` returns the report JSON. xUnit round-trip
  test is byte-identical to the other bindings (five-language parity).
- Java binding (`org.wickra:wickra-backtest`, Foreign Function and Memory API over
  the C ABI): `Backtester.run(open, high, low, close, …, spec, capital)` returns
  the report JSON. JUnit round-trip test is byte-identical to the other bindings
  (six-language parity). FFM is stable since Java 22 — no preview flags.
- Go binding (`github.com/wickra-lib/wickra-backtest-go`, cgo over the C ABI):
  `wickrabacktest.Run(open, high, low, close, …, spec, capital)` returns the
  report JSON. The `go test` round-trip is byte-identical to the other bindings
  (seven-language parity); cgo links directly against the shared library.
- R binding (`wickrabacktest`, compiled C glue calling the C ABI via `.Call`):
  `backtest_run(open, high, low, close, …, spec, capital)` returns the report
  JSON. A base-R round-trip test is byte-identical to the other bindings
  (eight-language parity). The header and library paths are supplied through the
  `WKBT_INC` / `WKBT_LIB` environment variables.
- Data loaders (`wickra-backtest-data`): CSV (`time,open,high,low,close[,volume]`,
  optional header), JSON Lines and JSON-array candle files, dispatched by extension.
- Documentation: a strategy spec reference (`docs/STRATEGY_SPEC.md`) covering the
  full DSL — operands, conditions, sizing, costs, slippage, risk and execution —
  and a cookbook (`docs/COOKBOOK.md`) of six ready-to-run strategies (RSI mean
  reversion, MACD trend long/short, Bollinger breakout, Donchian breakout,
  funding carry and order-book imbalance). The strategies live under
  `examples/strategies/` and an `example_specs` test parses and validates every
  one, so the documented examples can never drift from the engine.
- Property tests (`tests/properties.rs`, proptest): the parser and engine never
  panic on any input — `StrategySpec::parse` and `run_json` always return a
  `Result` for arbitrary text, the engine tolerates arbitrary candles (NaN, ±inf,
  inverted high/low), and the data loaders tolerate arbitrary text. This guards
  the promise that no strategy input can crash the backtester.
- cargo-fuzz targets (`fuzz/`, nightly): `spec_parse`, `run_json`, `engine_run`,
  `fill_model` and `data_loader` libfuzzer harnesses for the parse and execution
  entry points. They mirror the property tests above, which prove the same
  never-panic invariants on the stable toolchain.
- Alternative-chart bar transforms (`to_renko`, `to_kagi`, `to_pnf`): rebuild a
  candle stream into Renko bricks, Kagi segments or Point-and-Figure columns
  using `wickra-core`'s `BarBuilder` types (so the bars match live Wickra), each
  emitted as a synthetic candle with the bar's edge prices and a sequential
  timestamp. The CLI gains `--renko BOX`, `--kagi REVERSAL` and `--pnf
  BOX:REVERSAL`, mutually exclusive with each other and the resample options, so
  `wkbt run` can backtest a strategy on price-driven bars instead of time bars.
- Binance importer: `parse_binance_klines` (always available, parses the
  Binance `klines` REST response — OHLCV-as-strings, millisecond open times) and
  `fetch_klines(symbol, interval, limit)` behind the `binance` feature, which
  fetches candles over HTTP. The `wkbt fetch` subcommand (also behind `binance`)
  writes them to CSV / JSON / JSON Lines. The parser is unit-tested offline; the
  fetch was verified end-to-end against the live API.
- Streaming entry point `run_stream` and the `wkbt --stream` mode: drive the
  engine one bar at a time and emit the equity curve incrementally (the live
  path), with a report byte-identical to the batch runner.
- Apache Parquet loading behind the `parquet` feature (`load_parquet`, dispatched
  for `.parquet` files): reads `time, open, high, low, close[, volume]` columns
  (matched case-insensitively, integer or floating-point). The CLI gains a
  matching `parquet` feature so `wkbt run --data history.parquet` works. The
  arrow / parquet stack is heavy, so it is opt-in rather than always compiled.
- Resampling (`wickra-backtest-data`): `resample_by_count` aggregates fixed groups
  of bars (e.g. five 1-minute into one 5-minute) and `resample_by_interval`
  buckets by a timestamp interval (`floor(time / interval)`). Each bucket opens at
  the first open, closes at the last close, takes the extreme high/low and sums
  volume.
- `wkbt` command-line backtester (`wickra-backtest-cli`): `wkbt run --data … --spec …
  [--capital N] [--resample-count N | --resample-interval I] [--report …]
  [--trades …] [--equity …]` prints a metrics summary and optionally writes the
  report (JSON) and trade/equity streams (JSON Lines); `--resample-*` aggregates
  the data to a coarser timeframe first. `wkbt schema` prints the strategy-spec
  JSON Schema.
- Registry expansion to ~26 indicators: single-output (`Wma`, `Dema`, `Tema`,
  `Hma`, `Roc`, `Mom`, `Cmo`, `Trix`, `Trima`, `Kama`, `Cci`, `WilliamsR`,
  `Mfi`, `Vwap`, `Obv`) and multi-output (`Macd`, `Bollinger`, `Stochastic`,
  `Adx`, `Aroon`, `Keltner`, `Donchian`) whose named fields are referenced in
  the spec as `"name.field"` (e.g. `macd.signal`, `bb.upper`, `adx.plus_di`).
  `EvalIndicator` now exposes named fields.

- Trailing stop (`trailing_stop_pct`): exits intrabar when price retraces past
  the trailed favourable extreme since entry (side-aware).
- `examples/` (an EMA-crossover spec + a sample CSV) and a README quickstart.
- A criterion throughput benchmark (`wickra-backtest-bench`) and `BENCHMARKS.md`
  documenting ~1.7M bars/second on one core.
- JSON Schema for the strategy spec: `strategy_spec_schema()` emits a draft-07
  schema (generated from the spec types with schemars), committed as
  `schema/strategy_spec.schema.json` for editor/tooling validation. A test pins
  the committed file to the generated schema.
- Unified JSON entry point (`run_json` / `RunRequest`): a single JSON document
  bundles the spec, candles, capital and any optional per-bar feeds (reference,
  derivatives, order book, trades, cross-section); `run_json` deserializes it,
  threads the present feeds through the engine and returns the report JSON. This
  is the uniform surface the language bindings wrap, so every binding can run any
  feed combination by passing one JSON string. Each feed must match the candle
  count. The entry point is now exposed through every binding — Python
  `run_json`, Node.js `runJson`, WASM `run_json`, C `wickra_backtest_run_json`,
  C# `RunJson`, Go `RunJSON`, Java `runJson` and R `backtest_run_json` — each
  with a round-trip test, so any feed combination is reachable from all ten
  languages by passing one request document instead of marshalling variable
  per-bar feed arrays across the FFI.
- Sortino and Calmar ratios in the metrics: Sortino is the per-bar mean return
  over the downside deviation (only returns below zero are penalised), and
  Calmar is the total return divided by the maximum drawdown. Both complete the
  documented report schema alongside Sharpe.
- Streaming API (`StreamingBacktest`): feed bars one at a time with `step` and
  finalize with `finish`. The historical `run` / `run_with_capital` is exactly
  this fed from a slice, so backtest and live share one code path — pointing
  `step` at a live feed turns the same engine into the live bot. A test asserts
  the streamed report is identical to the batch report.
- Golden parity corpus (`golden/`): shared strategy cases (price threshold, EMA
  crossover, RSI mean reversion, MACD long/short) and the canonical report each
  must produce. The Rust integration test (`tests/golden.rs`) is the anchor
  (`WICKRA_BLESS=1` regenerates the expected reports); the Go, Node.js and
  Python bindings assert their output against the same reports — byte-for-byte
  for the JSON-returning bindings, value-for-value for Python. This pins
  cross-language equality and is regression-proof. **All ten language reaches**
  are wired in and verified against the same reports: Rust, Go, Node.js, Python,
  C and C++ (through the C ABI), C#, Java, WASM and R.
- Feed golden parity corpus (`golden/requests/`, `golden/expected_json/`): five
  request bundles that each drive a microstructure feed path — derivatives
  funding, top-of-book imbalance, cumulative volume delta, advance-decline
  breadth and a pairwise correlation reference series — through the unified
  `run_json` entry point. The Rust integration test (`tests/golden_json.rs`) is
  the anchor (`WICKRA_BLESS=1` regenerates the expected reports), and all ten
  language reaches assert their own `run_json` output against the same reports.
  This pins cross-language equality for the feed paths, not just the plain OHLCV
  path — the microstructure differentiator is now regression-proof end to end.

- `EvalIndicator` now requires `Sync` as well as `Send`. Every indicator already
  satisfied it, so nothing was excluded; the bound lets a streaming run be held
  by a Python object without opting out of thread safety.

- Intrabar stop / target fills are now gap-aware: a stop still fills at its level
  when price trades through it intrabar, but if the bar *opens* beyond the level
  (a gap), the fill is the open — the worse price for a stop or trailing stop,
  the better price for a take-profit — instead of the unreachable level the bar
  never traded at. This makes gapped exits conservative rather than optimistic; a
  long stop fills at `min(level, open)`, a long target at `max(level, open)`, and
  a short is the mirror. The golden corpus is unchanged (its cases do not gap
  through a level).
- Spread and volume-impact slippage: the `spread` model moves the fill by the
  order book's half-spread relative to the mid (needs an order-book feed), and
  `volume_impact` by `coef * order_qty / bar_volume`. Both are now applied
  per-fill (slippage is computed at fill time from the bar's feeds instead of a
  fixed scalar), completing the three slippage models. `fixed_bps` is unchanged.
- Maker / taker fees: a resting limit-order fill now pays `costs.maker_bps`
  (it provides liquidity), while market and stop fills pay `costs.taker_bps`.
  Previously `maker_bps` was unused and every fill paid the taker fee.
- Liquidation: with `risk.liquidation` set, a leveraged position is force-closed
  intrabar at its bankruptcy price (where account equity reaches zero,
  `-cash / qty`) — checked against the bar's adverse extreme, after stop-loss /
  take-profit. Only bites above 1x leverage; the trade's reason is
  `"liquidation"`. Completes the perpetual trio (leverage + funding +
  liquidation).
- Perpetual funding cost: `costs.funding` charges funding to an open position
  each bar from the derivatives feed (`payment = qty * mark_price * funding_rate`
  — longs pay when the rate is positive, shorts receive), reflected in `cash`,
  equity and `fees_paid`. Requires a derivatives feed; default off.
- Cross-section (market-breadth) feed: the registry now includes the 15
  cross-section (`Input = CrossSection`) breadth indicators (advance/decline and
  ratio, McClellan oscillator / summation, TRIN, breadth thrust, new highs/lows,
  high-low index, up/down volume, …), fed a per-bar market panel of
  `CrossSectionMember`s. `run_with_cross_section(spec, candles, sections,
  capital)` drives the feed; `CrossSection` / `CrossSectionMember` are new data
  types. The `above_ma` / `on_buy_signal` member flags are not settable through
  wickra-core's non-exhaustive `Member`, so the two indicators reading them
  (`PercentAboveMa`, `BullishPercentIndex`) see them as `false`. Registry: 480 →
  **495** — the complete backtestable wickra-core catalog (the remaining types
  are bar-builders and profile outputs, not single-value indicators).
- Trade-quote feed: the registry now includes the 3 trade-quote
  (`Input = TradeQuote`) indicators (effective spread, realized spread, Kyle's
  lambda), fed each bar trade paired with the prevailing mid (the order book's
  mid if an order-book feed is present, else the bar close). Registry: 477 →
  **480** — every single-instrument, pairwise and microstructure-feed indicator
  is now registered (only the multi-asset cross-section family remains).
- Trade feed: the registry now includes the 8 trade-flow (`Input = Trade`)
  indicators (cumulative volume delta, trade imbalance, signed volume, VPIN,
  Amihud illiquidity, Roll measure, PIN, trade-sign autocorrelation), fed the
  bar's trades. The `TradeIn` wrapper replays each bar's trades in order and
  returns the value after the last; `run_with_trades(spec, candles, trades,
  capital)` takes one trade list per bar. Registry: 469 → **477**.
- Order-book feed: the registry now includes the 7 order-book
  (`Input = OrderBook`) indicators (top-of-book / full-depth imbalance,
  microprice, quoted spread, depth slope, order-flow imbalance), fed the bar's
  order-book snapshot. The per-bar feeds are now bundled in a `Feeds` struct;
  `run_with_orderbook` (and `StreamingBacktest::step_with_feeds(candle, &Feeds)`)
  drive a backtest with an order-book feed. Registry: 462 → **469**.
- Derivatives feed: the registry now includes the 17 derivatives
  (`Input = DerivativesTick`) indicators (funding rate, open-interest delta /
  momentum, long-short ratio, taker buy/sell ratio, perpetual premium, …), fed
  the bar's derivatives tick. `EvalIndicator::update` now takes a `BarInput`
  context (candle + optional reference + optional derivatives tick) instead of
  loose arguments; `run_with_deriv` (and `StreamingBacktest::step_with_feeds`)
  drive a backtest with a per-bar derivatives feed. Without a feed the
  derivatives indicators yield nothing. Registry: 445 → **462**.
- Pairwise indicators: the registry now includes all 24 pairwise
  (`Input = (f64, f64)`) indicators — 19 scalar-output (correlation, beta, spread
  z-score, variance ratio, …) and 5 multi-output (cointegration, Kalman hedge
  ratio, lead-lag cross-correlation, relative strength, spread Bollinger bands)
  whose fields are addressed as `"name.field"` — all fed `(close,
  reference_close)`. `run_with_ref` (and `StreamingBacktest::step_with_ref`)
  supply a reference price series whose per-bar close is the second input;
  `EvalIndicator::update` gained a `reference: Option<f64>` argument that
  single-instrument indicators ignore. Without a reference a pairwise indicator
  yields nothing. Registry: 421 → **445**.
- Close-to-close execution: `execution.fill_timing` of `"close"` fills market
  orders on the signalling bar's own close (same bar) instead of the next bar's
  open. It is an opt-in, deliberately optimistic mode — the fill uses the very
  close that produced the signal, which is not tradeable live — so the default
  stays `next_open` (look-ahead-free). Validation rejects it together with
  limit/stop orders or `latency_bars` (both next-bar concepts).
- Volume-participation partial fills: with `execution.partial_fills` and
  `execution.max_participation`, an entry fills at most `max_participation *
  bar_volume` (immediate-or-cancel — the unfilled remainder is cancelled), so a
  strategy can't assume unlimited liquidity. Validation requires
  `max_participation` when `partial_fills` is set; the default is off.
- Execution latency: `execution.latency_bars` delays every order by that many
  bars before it becomes eligible to fill (on top of the look-ahead-free
  next-bar fill). A limit/stop order only starts checking its level once the
  latency has elapsed. The default is 0 (fill at the next bar).
- Limit and stop entry orders: `execution.order_type` of `"limit"` / `"stop"`
  rests an order at a percent offset from the signal bar's close
  (`limit_offset_pct` / `stop_offset_pct`). A limit fills when a later bar trades
  through it (at the level, or the open if it gaps past); a stop fills on the
  breakout; otherwise the order keeps working (good-till-filled) without being
  re-decided. A limit/stop without its offset, or `"stop_limit"`, is rejected by
  validation. Market orders (the default) are unchanged.
- Leverage and position sizing: `risk_per_trade` sizing is now implemented
  (quantity sized so a stop-loss hit loses `risk_pct` of equity, requires
  `risk.stop_loss_pct`), and every order's notional is capped by `max_leverage`
  and `max_position_pct`. **Without `max_leverage` the cap is 1x equity — no
  leverage by default** — so `fixed_cash` / `fixed_qty` orders can never exceed
  what the account funds; set `max_leverage` to trade on margin.
- `vol_target` sizing is now implemented: the position notional is scaled so the
  position's per-bar return volatility approximates `target_vol`, from the
  realized volatility of close-to-close returns over `lookback` bars
  (`notional = equity * target_vol / realized_vol`, then capped by the leverage
  limits). No position is taken until `lookback` bars of history exist — all five
  sizing models are now supported.
- Registry expanded from a curated ~26 indicators to **421**, generated by
  `tools/gen_registry.py` directly from the wickra-core indicator sources (the
  `Indicator` impls, `new` signatures and Output structs) joined with the golden
  manifests for default parameters: **336 scalar** (`Input = f64` fed the close,
  or `Input = Candle`) and **85 multi-output** indicators whose named fields are
  referenced in the spec as `"name.field"`, plus friendly aliases (`Macd`,
  `Bollinger`). Pairwise `(f64, f64)`, cross-section, derivatives, trade,
  order-book and quote inputs are structurally out of scope for a
  single-instrument bar backtester and are not registered. `registry.rs` is now
  a generated file; a build-all test constructs every indicator with valid
  defaults, and an engine test drives a backtest with a generated indicator
  (`Alma`) that was never in the original registry.
- Execution depth: the portfolio is now signed (long **and** short positions),
  and stop-loss / take-profit are checked **intrabar** against each bar's OHLC and
  fill at the level (conservative stop-before-target ordering) instead of at the
  next close. Short entries/exits use `short_entry` / `short_exit`.

### Changed

- The metadata audit's forbidden substring is the shorter pre-migration owner
  path, which subsumes the backtester-specific one it replaced and additionally
  catches a stale link to the sibling indicator repository -- the one every
  binding README and badge points at. The literal strings live in
  `repo-metadata.toml`; spelling them here would trip the very check they
  configure, which is how this entry got rewritten.

- `BacktestReport`, `EquityPoint` and `Trade` derive `PartialEq`. `Metrics`
  already did, so a caller could compare a report's metrics but not the report
  holding them -- an odd gap in a library whose central claim is that two runs
  produce the same report.

- The cross-library benchmark in `BENCHMARKS.md` now reports vectorbt, which was
  an em dash because it had not been installed for the run. Measuring it changed
  the conclusion: vectorbt is faster than this engine on batch throughput, by
  roughly 1.2x at 10,000 bars and 5.9x at 100,000. All three libraries were
  re-measured together at two sizes so the rows are comparable, and the section
  now says what the ranking means rather than implying one.

- CI installs its Python dev tooling from hash-locked requirements under
  `.github/requirements/` with `--require-hashes`, so the toolchain is pinned
  rather than being whatever the index served that morning. Regenerate them with
  `./scripts/update-lockfiles.sh`.

- The engine's per-bar loop is split into named phases -- fill the working order,
  record the bar, apply intrabar exits, charge funding, mark equity, decide the
  next action -- so `step_with_feeds` reads as the six-line list that its order
  actually is. The order was already the correctness argument; it was stated in
  comment headings inside a 267-line body, and is now stated in code. No
  behaviour changes: the bodies moved verbatim and the golden corpus is
  byte-identical.

- `SECURITY.md` names an exact supported version rather than the `0.1.x`
  wildcard, matching the reference repository. The wildcard left the file
  half-owned: a patch bump did not touch it, a minor bump did, and nothing said
  which. It is now a tracked version declaration like any other.

- Documented why the equity curve and trade list are not bounded the way bar
  history now is, on `StreamingBacktest` and in `BENCHMARKS.md`: `finish` computes
  every metric over the whole series, so dropping points would narrow the report
  rather than shrink it. An equity point is 16 bytes -- a year of 1-minute bars is
  about 8 MB -- and a live consumer reading `latestEquity` per bar never needs the
  accumulated copy.

- `EvalIndicator` now requires `Sync` as well as `Send`. Every indicator already
  satisfied it, so nothing was excluded from the registry; the bound is what lets
  a streaming run be owned by a Python object without opting out of thread
  safety. It lives in `tools/gen_registry.py`, since `registry.rs` is generated
  and an edit made in place is lost on the next run.

### Fixed

- The Python 3.9 CI row no longer pins a vulnerable pytest. It could only ever
  pin 8.4.2 -- pytest 9.x requires Python 3.10, and the fix for
  GHSA-6w46-j5rx-g56g has no 8.x backport -- so the row now installs no pytest
  and runs the part of the suite that never needed one: the golden-corpus and
  completeness checks, which are what the floor interpreter is there to verify.
  The error-path tests use `pytest.raises` and run on 3.10 and up, where the
  whole suite runs as before.

- The DCO section in CONTRIBUTING said "sign off every commit", which read as
  binding on everyone and was honoured by nothing but Dependabot. It now says
  what it actually governs -- commits submitted by pull request -- and that the
  trailer is checked at review rather than by a bot.

- `fuzz/` ignores what cargo-fuzz writes into it. The root `.gitignore` anchors
  its `target` rule to the repository root, so `fuzz/target` was never covered,
  and neither were the corpus, the crash artifacts, the coverage output or the
  lockfile this detached crate resolves for itself.

- The four published crates, the Python wheel and the sdist ship the licence
  texts. They declared `MIT OR Apache-2.0` and carried neither document, because
  the files live at the repository root and every one of these packages is built
  from a subdirectory. `scripts/check_license_copies.py` derives the locations
  from the workspace, so a new publishable crate starts requiring them.

- The homepage every package declares is now the same URL. Twelve slots named the
  repository and two named the project site; `repo-metadata.toml` already calls
  that site `docs_url`, so it moves to the Documentation slot in the Python
  metadata and joins the R package's URL list, where it was missing.

- Every link in the binding READMEs is absolute. These are the long descriptions
  PyPI, NuGet, pkg.go.dev and r-universe render, and a link like
  `../../docs/COOKBOOK.md` resolves on GitHub and is dead on all four --
  invisibly, since the file it names does exist here.
  `scripts/check_readme_links.py` now fails on a relative one.

- `bindings/c/README.md` documented three of the twelve C ABI exports. The whole
  streaming surface -- eight functions, and the reason the C++ wrapper exists --
  appeared only in the generated header, including the asymmetry between `finish`
  (which consumes the handle) and `free` (which does not). The README now covers
  every export, and `scripts/check_binding_surface.py` fails if it stops doing so.

- All seven npm packages -- `wickra-backtest`, its six platform packages, and
  `wickra-backtest-wasm` -- declared `MIT OR Apache-2.0` and shipped neither
  licence text. The texts are staged into each package at publish time, and the
  release now checks what npm would actually pack before it publishes: a name
  missing from `files` is dropped silently, which is how this went unnoticed.

- The Python wheel shipped a `__pycache__` directory when built from a tree that
  had run the test suite: a `.pyc` pinned to whichever interpreter did the build,
  inside a wheel that claims 3.9 upwards. maturin now excludes it.

- `R CMD check` failed outright on `bindings/r/tests/golden.R`: it reads the
  shared corpus at the repository root, which does not exist inside a built
  tarball. CI runs it from the root and passed; r-universe runs `R CMD check` and
  would not have. It is excluded from the tarball, where it never belonged --
  the other two test files build their own data and travel fine.
- `bindings/r/DESCRIPTION` claimed there was no automatic download, contradicting
  `configure`, which has fetched and staged the released C ABI since the R
  packaging work landed.

- The published crates carry `readme`, so crates.io renders one instead of a bare
  metadata page, and the three library crates set `docs.rs all-features` plus
  `doc_cfg`, so the Parquet reader and the Binance importer are documented rather
  than silently absent.
- `wickra-backtest` forwards `parquet` and `binance` to the data crate. Without
  them the facade re-exported `data` with both loaders compiled out and no way to
  enable them, so anyone using the facade had to depend on `wickra-backtest-data`
  directly.
- `cargo doc --workspace` could not run: the C binding's library is named for the
  artefact it produces and collided with the facade's in rustdoc's output path.
  It opts out of rustdoc, since its documentation is the generated header. Three
  broken intra-doc links surfaced once the command worked, and are fixed.

- The README advertised the indicator library's live demo and sent readers to its
  sites, while this project's own site and in-browser demo -- live for weeks --
  appeared once, as a badge. It also listed itself among the projects its core
  powers, and every binding README carried the core's banner text. All now point
  at this project.

- The release WASM build failed in `wasm-opt`: the bundled binaryen validates with
  most post-MVP features off and rejected its own input once the compiler emitted
  `memory.copy` for the bounded-history ring buffer. `bindings/wasm/Cargo.toml`
  now enables exactly the six features the module reports using -- all standard,
  all supported by the runtimes this package targets -- so the optimisation pass
  is kept rather than switched off.

- The R job installs `jsonlite`, which `bindings/r/tests/golden.R` needs to read
  the shared case corpus. That file had never been executed by any workflow, so
  its dependency had never been required; wiring it into CI is what surfaced it.
  Declared in the package's `Suggests` rather than left implicit.

- `js-yaml` moves to 4.3.2, past the fix for GHSA-5p4m-2wfm-xmqj (quadratic CPU
  consumption resolving `!!omap`). It reaches the tree through `@napi-rs/cli`, a
  build-time dependency of the Node binding, so nothing shipped to users was
  exposed -- but a patch inside the existing range costs nothing, and the frozen
  napi major is untouched.

- `links.yml` described a non-blocking link check running on pull requests in
  `ci.yml`. No such job existed -- the comment came from the reference repository,
  where it does. Added, pinned and non-blocking, so the description is true.
- `lychee.toml` now excludes the CHANGELOG's own release links. They 404 between
  the release commit landing and the tag being pushed, and that gap is deliberate:
  a tag is irreversible, so it waits for a human. Same reasoning as the registry
  URLs the file already excluded.

- A streaming run could price a bar against a feed that bar did not carry. The
  batch entry points reject a spec whose costs need an order book or a
  derivatives tick the run does not supply, but a streaming caller has no
  up-front moment to check, so `step()` with a `spread` slippage spec priced every
  fill at zero slippage and reported a cheaper strategy than the one described.
  The same requirement is now applied per bar, which is the standard the batch
  path already holds: it requires a book for every candle, not merely for some.

- **The engine retained every bar of a run.** `StreamingBacktest` kept the full
  per-bar history so any rule could look back arbitrarily, and allocated a fresh
  `String` key for every indicator value on every bar. A live loop is a run that
  never ends, so both grew without limit; `BENCHMARKS.md` advertised ten years of
  minute bars three lines above admitting it. The window is now sized to what the
  strategy's rules can actually reach -- the deepest `prev` / `rising` / `falling`
  / cross, or the vol-target lookback -- and the keys are shared `Arc<str>` built
  once per indicator instead of rebuilt per bar. No reported value moves: the
  golden corpus is byte-identical.

- The WASM streaming class named its members differently from the Node one, even
  though both are consumed from JavaScript: `step` took a JSON candle rather than
  scalars, and the accessors dropped the `Json` suffix their JSON-string returns
  imply. Moving between the two packages meant relearning the surface. They now
  match, and `check_binding_surface.py` recognises the class spelling instead of
  reporting the whole reach as missing.

- The Node package exported the streaming class under two names, `StreamingBacktest`
  and `StreamingBacktestNode`. Naming the Rust struct for JS directly, rather than
  via `js_name` on a differently named struct, drops the duplicate: napi emits a
  second runtime export for the Rust name otherwise. The reference binding in the
  main wickra repo carries these aliases as types only, never at run time.

- `bindings/r/tests/golden.R` was executed by no workflow, so the R binding's
  golden parity went unverified while every other binding checked it. `ci.yml`
  now runs it alongside the other R test files. It passes as written -- it had
  simply never been wired in.

- **A run could price a strategy against a feed it did not carry, and say
  nothing.** `costs.slippage: spread` with no order book charged zero slippage on
  every fill; `costs.funding: true` with no derivatives feed charged no funding at
  all. Both produced a complete, plausible report — of a cheaper strategy than the
  one described. The batch entry points and `run_json` know their feeds up front
  and now reject the combination, naming which feed is missing and what it would
  have cost. `StreamingBacktest` deliberately does not check: its caller supplies
  feeds bar by bar, so whether a book will arrive is not knowable when the handle
  is built.

- **`ref_symbol` was documented as something it is not.** "Optional reference
  symbol for pair indicators" reads as the way to give a pairwise indicator its
  second series — it is not. The reference is passed with the request, through
  `RunRequest.reference` or `run_with_ref`, and the symbol string is never
  resolved by anything. A user following the documentation would have set the
  field, run the backtest, and got an indicator that produced no values. It, along
  with `symbol` and `timeframe`, is now documented as what it is: metadata
  recording what the spec was written for. The engine does not fetch data, so
  there is nothing for it to resolve these against — the mistake was the wording,
  not the fields.

- **`spec_version` was parsed and never checked**, so `{"spec_version": 999}` ran
  as if it were version 1. A field whose entire purpose is forward-compatibility
  that is not enforced is worse than no field: it tells a future format it will be
  noticed, and then reads it anyway while ignoring whatever that format added —
  producing a run that looks successful and answers a different question than the
  spec asked. A version above what the build understands is now rejected, naming
  the version it saw and the range it reads. Older versions stay readable, because
  the DSL only grows within a version.

- **`IndicatorSpec.feed` was described as load-bearing by five documents and read
  by no code.** The strategy-spec guide, the microstructure guide twice, the
  cookbook and a shipped example all declare it; the only reference in the source
  was the field's own definition. `"feed": "trade"` on an order-book indicator was
  accepted in silence, and the indicator then consumed whatever it was wired to,
  producing no values and therefore no trades — a wrong answer that looks like a
  strategy that simply never triggered. The registry now exposes `feed_of`,
  generated from the same table as `build` so the two cannot disagree, and
  `validate` rejects a spec whose declared feed contradicts its indicator, naming
  both. The field is optional now rather than defaulting to `kline`: omitted means
  the indicator decides, which is the honest default, and `Feed` gained the three
  families it was missing (`trade_quote`, `derivatives`, `cross_section`) so every
  indicator has a feed that can be named at all.

- **The committed JSON Schema advertised an order type the engine refused.**
  `OrderType::StopLimit` was declared, listed in `schema/strategy_spec.schema.json`
  as a valid value and documented in `docs/STRATEGY_SPEC.md`, while `validate()`
  rejected it unconditionally with "not supported yet" — so a schema-validating
  editor green-lit a spec the engine would not run, and `ROADMAP.md` counted "all
  order types" as done. It is implemented now: the stop arms a limit, and the fill
  requires both that the stop is touched and that the limit is reachable in the
  same bar. That second condition is the point of the order — a bar that gaps
  past the limit does not fill, where a plain stop fills at the open — and it is
  what the tests pin, including the side-by-side comparison against `Stop` on the
  same bar. A stop-limit spec must now carry both offsets; carrying one is
  rejected with a message naming the missing field.

- **Two issue templates covered a repository with ten bindings and a JSON rule
  DSL.** A bug in a backtester is usually "this number is wrong", which needs a
  spec, a slice of data and a hand-computed expectation — none of which the old
  form asked for. There are now seven: bug and feature in short and detailed
  forms, documentation, question, and performance regression. The detailed bug
  form asks for a cross-binding comparison, because all ten go through one engine
  and a disagreement is a marshalling bug rather than an engine one; the detailed
  feature form asks whether the change adds a C ABI export, because that is a
  change to every binding at once. The two existing templates were converted to
  the same style rather than left beside the new ones in a different one.

- **The coverage job's own output was untracked noise.** `cargo llvm-cov` writes
  `lcov.info` to the repository root and scatters `*.profraw` while
  instrumenting, and neither was ignored — so running the command CI runs left a
  dirty tree, which is how a generated file eventually gets committed by
  accident. Both are ignored now, along with `.pytest_cache/`, `Thumbs.db` and
  `*.swp`; the first two were the counterparts of rules the file already had for
  the other platform.

- **`CONTRIBUTING.md` never explained the sign-off it requires.** The `DCO` file
  sits in the repository root and every contribution is made under it, but
  nothing told a contributor to pass `-s`, what the trailer looks like, or that
  the name and email must match the author. The guide also gave one Rust command
  block for a repository with eight bindings, no project layout, and no lockfile
  policy — so which `package-lock.json` is committed, and why, was folklore. All
  four are now written down. The per-binding commands are the ones CI actually
  runs, checked against the workflow rather than written from memory, which
  caught three of my own that were plausible and wrong.

- **`SECURITY.md` documented neither how to verify a release nor how advisories
  are triaged**, although the release workflow produces build provenance
  attestations, the README carries a provenance badge, and `osv-scanner.toml`
  exists precisely as the exploitability record. A reader had a signed artifact
  and no instruction for checking it, and a suppressed advisory with no stated
  policy behind it. "Verifying releases" now names what carries provenance and
  how to check it, and "Vulnerability exploitability (VEX)" names the two files
  that hold the record — `deny.toml` and `osv-scanner.toml` — and states that an
  advisory is never suppressed to make a counter reach zero. `osv-scanner.toml`
  now cross-references that section, as the indicator repository's does.

- **Four manifests disagreed with `repo-metadata.toml`, the file that exists to
  stop exactly that.** CODEOWNERS assigned `@kingchenc` where the metadata states
  in its own comment that `github` is "the org @-mention slug used in CODEOWNERS
  and prose" and `handle` is the separate natural-person credit; it is now
  `@wickra-lib`. `Cargo.toml` listed `authors = ["kingchenc"]` without the email
  the same file defines. `repo-metadata.toml` itself was missing `docs_url`,
  `discussions` and `codecov_repo` although the README carries a codecov badge and
  both URLs resolve. And `bindings/node/package.json` described its build targets
  with napi 2's `name` / `triples` keys under `@napi-rs/cli` 3.x, which reads
  `binaryName` / `targets` — not cosmetic, since `release.yml` runs
  `npx napi artifacts`, which reads that block. The package also gained the `bugs`
  field npm shows on the package page.

- **The R package could not be installed by anyone but CI.** `src/Makevars`
  required `WKBT_INC` and `WKBT_LIB` to be set before `R CMD INSTALL`, pointing at
  a locally built C ABI — while `release.yml` prints an r-universe install command
  for users who have neither. A `configure` and `configure.win` now download the
  `wickra-backtest-c-<triple>.tar.gz` release asset matching the package version,
  stage the header and library into `src/`, and bundle the library into the
  installed package; `install.libs.R` places it beside the package object and the
  Unix rpath (`$ORIGIN` / `@loader_path`) resolves it. The environment variables
  still work as a developer override, and that path is now self-contained too.
  Verified by installing with the override and then loading the package with both
  variables unset: `backtest_version()` answers from the bundled library.

- **The R package declared a different licence from the rest of the repository.**
  `bindings/r/DESCRIPTION` said `License: MIT + file LICENSE` while `Cargo.toml`,
  `package.json`, `pyproject.toml`, the `.csproj`, `CITATION.cff` and both root
  LICENSE files all say `MIT OR Apache-2.0`. An R user reading the manifest would
  have concluded the Apache option was not on offer. It is now
  `MIT + file LICENSE | Apache License 2.0`. The author was `"Wickra"`, an
  organisation, where `repo-metadata.toml` states the handle to credit in package
  manifests is a natural person; the copyright line in `bindings/r/LICENSE` said
  the same and now matches. `URL`, `BugReports` and `SystemRequirements` were
  missing entirely — the last one matters most, because building this package
  needs `WKBT_INC` and `WKBT_LIB` pointing at a locally built C ABI and nothing
  said so.

- **The catalogue guard would not have noticed ninety-five indicators going
  missing.** `registry_has_full_catalog` asserted `ALL_SPECS.len() >= 400` against
  a catalogue of 495, so the test it exists to be could fail only after a fifth of
  the registry vanished. It now asserts the exact count. The floor was written by
  `tools/gen_registry.py`, which regenerates the whole file, so fixing it only in
  the generated output would have lasted until the next run — the generator now
  emits the number it counted, and the check fails on a single missing entry
  (verified by removing one).

- **The roadmap understated the project.** Two entries sat under "Planned" that had
  already shipped: the Binance historical importer (`fetch_klines` behind the
  `binance` feature, wired to `wkbt fetch`) and the nightly fuzz targets. The fuzz
  entry also named four targets where five exist — it omitted `run_json` — and all
  five are built and run for 30 s each in CI. Both are now under "Done" with what
  actually shipped. Roadmap drift usually flatters a project; this one did the
  opposite, which is the less common way to be wrong about your own code.

- **Both crate front pages announced themselves as unfinished scaffolding.**
  `wickra-backtest-core` and `wickra-backtest` opened with
  `Status: **scaffold** (handoff-20, Phase 0). The public surface below is the
  intended shape; modules are filled in over Phases 1–5.` — the text docs.rs puts
  at the top of the page, describing a state the code left long ago. The core also
  promised that live execution "will live in a separate `wickra-bot`", a crate
  that does not exist and is not planned: live execution is the same engine driven
  one bar at a time through `StreamingBacktest`, which is the actual reason
  "backtest == live" holds. And `examples/README.md` said the spec runs from every
  language binding "once those land" — all ten landed.

- **The facade crate could not name half of what it hands back.** `wickra-backtest`
  re-exported nineteen items from the core by hand, and the list had drifted:
  `BacktestReport` was exported while `Metrics`, the type of its own `.metrics`
  field, was not; `StreamingBacktest` was exported while `Feeds`, which
  `step_with_feeds` takes, was not; `run_json` — described in the README as the
  entry point every binding wraps — was absent from the crate named after the
  library; and no spec type was exported at all, so a `StrategySpec` could only be
  reached by parsing JSON, never built from typed parts. Twenty-seven names were
  missing. It is now `pub use wickra_backtest_core::*;`, the same glob the
  indicator facade uses, which cannot drift. The facade also gains its first six
  tests, naming exactly the types that were missing so a narrowing back to a list
  stops compiling.

- **The link checker walked more than links and excluded less than it thought.**
  `lychee.toml` set no `scheme`, so `mailto:`, `file:` and `tel:` URIs were
  followed alongside real external links; it is now restricted to http and https.
  It had no `timeout`, so a host that never answers could hold the job open; that
  is 20 seconds now. And it hand-wrote `^https?://localhost` and
  `^https?://127\.0\.0\.1` where `exclude_all_private = true` does the job
  properly — the two patterns missed `10.0.0.0/8`, `172.16.0.0/12`,
  `192.168.0.0/16` and `::1` entirely.

- **The supply-chain gate never looked at the optional dependency trees.**
  `deny.toml` had no `[graph]` section, so `cargo deny` scanned default features
  only — while every exception the file defines exists for a crate that appears
  *only* through an optional feature: `tiny-keccak` via `parquet`,
  `webpki-roots` via `binance`, and the `paste` advisory-ignore likewise via
  `parquet`. Deleting both license exceptions and re-running still reported
  "licenses ok", which is the proof: those crates were not in the graph at all,
  and neither the exceptions nor the licences of the two feature stacks were ever
  evaluated. With `all-features = true` the same deletion now produces a
  rejection. `allow-wildcard-paths` and an explicit `allow-registry` were added
  alongside, matching the indicator repository.

- **Two clippy lints were switched off globally that the code did not need off.**
  `many_single_char_names` was allowed workspace-wide; exactly one function
  tripped it, and the project's own convention is to give maths-heavy code
  descriptive names rather than to silence the lint, so `compare` and its twin
  `binary` now take `lhs` / `rhs` / `predicate` instead of `a` / `b` / `f`.
  `too_many_lines` was likewise global; one function exceeds it, and it now
  carries a local allow that says why. `float_cmp` is allowed instead — this
  engine compares floats deliberately, and the indicator library beside it makes
  the same exception. `clippy.toml` no longer raises
  `too-many-arguments-threshold` to 8: the four functions above the default are
  FFI argument lists that already carry their own allow, so the global loosening
  only hid whatever came next.

- **The workspace defined no build profiles at all**, so release artifacts were
  built without LTO and — more seriously — the panic strategy for four cdylibs was
  whatever the default happened to be. Cargo refuses `panic` in a per-package
  profile, so the workspace `[profile.release]` is the only place that setting can
  live: the Python, Node, WASM and C ABI libraries are all built with it. The C ABI
  wraps every entry point in `catch_unwind` and pyo3 and napi turn a caught panic
  into a language-level exception; under `abort` none of that can run and a panic
  reaching an FFI boundary would take the host process down instead of raising.
  `panic = "unwind"` is now stated with that reasoning rather than inherited by
  luck, alongside `lto = "fat"`, `codegen-units = 1` and `strip`, plus the bench
  and dev profiles.

- **The workspace had no `[workspace.lints.rust]` block**, so `unsafe_code`,
  `unused_must_use`, `unreachable_pub` and `missing_debug_implementations` were
  unenforced across all nine crates while the clippy set beside them was strict.
  The four lints are now set, with `unsafe_code = "forbid"`. The two crates that
  cannot live under a forbid opt out and restate the same set locally rather than
  losing every lint with it: the C ABI, which is the FFI boundary and needs
  `unsafe`, and the Node binding, whose `#[napi]` macro expands to
  `#[allow(unsafe_code)]` — a forbid cannot be lifted, so that one uses `deny`,
  which the macro can override while hand-written unsafe still has to be argued
  for. Turning the block on immediately found seven types with no `Debug`
  implementation, including `StreamingBacktest` itself; six are derives, and the
  streaming handle has a hand-written one because it holds
  `Box<dyn EvalIndicator>`, which no derive can reach.

- **Nothing held the ten language reaches to the C ABI.** Each binding has its own
  suite and the golden corpus compares *values*, so a binding that never grew a
  method has no test to fail — the WASM streaming handle, which no other language
  can reach, sat there unreported. `scripts/check_binding_surface.py` now derives
  the contract from `bindings/c/include/wickra_backtest.h` and checks each
  language's public surface for it, spelled the way that language spells it
  (`run_json` → Node's `runJson`, Go's `RunJSON`, R's `backtest_run_json`), and
  runs as a `binding-surface` CI job. It matches *declarations*, not occurrences:
  a first version searched the raw text and let a renamed Go export pass because
  its own doc comment still named it. A binding that is ahead of the ABI is
  reported as a note rather than a failure, which is how the WASM streaming gap
  now shows up on every run until it is closed.

- **The fuzz job ran on a rolling `nightly`.** A smoke test whose toolchain
  changes underneath it fails on days that have nothing to do with this code, and
  a job that fails at random stops being read. It is pinned to the same dated
  nightly the indicator repository uses, to be bumped deliberately. The
  `cargo-fuzz` install gained the fail-fast timeout it was missing, and a
  build-every-target step now precedes the five runs: `fuzz run <target>` compiles
  only the target it runs, so a sixth target added later and forgotten in the run
  list would never be built against the core API at all.

- **Four of the five Python versions this project ships were never tested.**
  `pyproject.toml` declares `requires-python = ">=3.9"` and `release.yml` builds
  abi3-py39 wheels, so a single wheel serves 3.9 through 3.13 — while CI ran the
  binding on 3.12 alone. The matrix is now three operating systems by
  `3.9 / 3.11 / 3.12 / 3.13`, twelve checks instead of three, matching the
  indicator repository. An abi3 wheel is exactly the case where testing one
  interpreter proves the least: the whole point is that the same binary is loaded
  by all of them.

- **`ci.yml` carried none of the hardening the rest of the repository already
  had.** The workflow had no `env:` block at all, while this repo's own
  `release.yml` carries the network-retry block verbatim and `bench.yml` carries
  half of it — so the one workflow running 15 jobs across three operating systems,
  the one most exposed to a registry or CDN blip, was the only one left bare. It
  now has the same block as the indicator repo, including `RUSTFLAGS: "-D
  warnings"` (verified: the workspace builds and tests clean under it). Every job
  gained the 30-minute backstop that caps a wedged run instead of leaving it to
  GitHub's six-hour default, all 14 cache restores are now `continue-on-error`
  with a 6-minute cap because a cache is an optimisation and must never block a
  job, and `setup-python` and `setup-node` are wrapped in the wait-and-retry the
  Windows CDN flake requires.

- **Every `rust-cache` pin named a version it does not point at.** All 19 uses
  across `ci.yml`, `release.yml` and `bench.yml` pinned `e18b497` with the comment
  `# v2`. That commit carries no tag at all — it is an untagged master commit, 45
  behind the `v2` tip — so the comment was never true for it, and because
  Dependabot cannot map an untagged SHA to a version it would never have opened a
  bump either. The pin is now `6323deb`, commented with the exact release it is,
  `# v2.9.2`, matching the indicator repository. Every other pinned action was
  checked the same way and all of them resolve to the commit their comment names;
  the one remaining floating comment, `lychee-action # v2`, is now `# v2.9.0`. A
  floating major is accurate only until the tag moves, and then it silently
  becomes a false claim a reviewer has no way to spot.

[Unreleased]: https://github.com/wickra-lib/wickra-backtest/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-backtest/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-backtest/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-backtest/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-backtest/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.9...v0.2.0
[0.1.9]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-backtest/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-backtest/releases/tag/v0.1.0
