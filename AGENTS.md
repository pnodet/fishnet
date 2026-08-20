# AGENTS.md

## Cursor Cloud specific instructions

`fishnet` is a single Rust CLI (no server/database): a client that performs
distributed Stockfish analysis for lichess.org. Build/run/test commands are the
standard Cargo ones; see `README.md` and `doc/install.md` for the canonical
"from source" instructions. Notes below are the non-obvious gotchas for this
environment.

### Toolchain & dependencies (handled by the startup/update script)
- Requires **Rust >= 1.95** (Cargo edition 2024, uses the `cfg_select!` std
  macro). The base image ships an older Rust, so the update script installs the
  latest stable via `rustup` and sets it as default.
- Requires the **git submodules** `Stockfish` and `Fairy-Stockfish` to be
  checked out (the `build.rs` script compiles them). The update script runs
  `git submodule update --init`. If you ever see `build.rs` panic with
  "Directory Stockfish/src does not exist", the submodules are missing.
- Building the engines needs a C++ compiler (`g++`) and `make`, both already in
  the base image. `sccache` is optional (not installed); `build.rs` falls back
  to the plain compiler when it is absent.

### Building
- `cargo build` also compiles Stockfish + Fairy-Stockfish from the submodules
  via `build.rs`. **Always set `RUSTFLAGS="-C target-cpu=native"`** for local
  dev builds: it makes `build.rs` build only the one engine variant matching
  this CPU (~1 min). Without it, `build.rs` compiles many SIMD variants
  (avx512, bmi2, avx2, sse41, ...) and the build takes far longer.
- Avoid `--release` for iterative work: release builds additionally run
  profile-guided optimization (PGO) on the engines, which is much slower.

### Lint / format
- `cargo clippy --all-targets` (also honor `RUSTFLAGS="-C target-cpu=native"` so
  the engine build step is not re-triggered for many variants).
- `rustfmt.toml` uses nightly-only options (`imports_granularity`,
  `group_imports`). `cargo fmt --check` on stable prints "unstable features are
  only available in nightly" warnings and skips those rules but still passes.
  To fully apply the project's import formatting, use `cargo +nightly fmt`.

### Testing
- `cargo test` runs the unit tests (currently 4, including
  `assets::tests::test_prepare_assets`, which extracts and validates the
  bundled engines). Fast; no network required.

### Running the client
- `./target/debug/fishnet --no-conf` starts the client: it prepares the bundled
  engines, detects CPU features, and connects to `https://lichess.org/fishnet`.
- **A valid fishnet KEY is required to actually receive analysis batches.**
  Anonymous (no-key) `acquire` requests return HTTP 404, so without a key the
  client just backs off and stays idle. Get a key at
  https://lichess.org/get-fishnet and pass it via `--key <KEY>`, `--key-file`,
  the `KEY` env var (see `scripts/docker-entrypoint.sh`), or `fishnet.ini`.
- To exercise the engine directly (as the workers do internally) without a key,
  run the compiled Stockfish over UCI. The engine binaries are embedded in the
  fishnet binary and extracted to a temp dir at runtime; you can also pull them
  out of `target/debug/build/fishnet-*/out/assets.ar.zst`
  (`zstd -d` then `ar x`). They are built with `-DNNUE_EMBEDDING_OFF`, so set
  `setoption name EvalFile value <path to nn-*.nnue>` before `go`. When driving
  the engine over a pipe, keep stdin open until the search finishes (e.g. append
  a `sleep`), otherwise EOF triggers `quit` and aborts the search (0 nodes).
