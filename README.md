# surrealdb-wasi-component

Build and run SurrealDB powered WASI components with a shared WIT contract, a guest SDK, and a host adapter.

## Overview

This workspace provides the pieces needed to let a WASI component run SurrealDB queries through a host runtime.

1. `crates/surrealdb-component-sdk` gives guest components a Rust API for query execution.
2. `crates/surrealdb-host-adapter` connects the host runtime to SurrealDB.
3. `wit/` defines the `seamlezz:surrealdb@0.4.0` interface contract.
4. `examples/guest-demo` shows the guest side query and live query flow.

## Workspace Layout

1. `crates/surrealdb-component-sdk`: SDK for guest components that target `wasm32-wasip2`.
2. `crates/surrealdb-host-adapter`: host adapter for Wasmtime component linking.
3. `examples/guest-demo`: guest example that runs query and live query operations.
4. `examples/host-wasmtime`: runnable host example for Wasmtime integration.
5. `wit/README.md`: package information for the WIT contract.

## Architecture

1. Guest code builds a query with the SDK and serializes parameters as CBOR.
2. The host adapter receives the call via generated WIT bindings.
3. The adapter converts CBOR parameters into SurrealDB values.
4. SurrealDB executes the statement set.
5. The adapter serializes each statement result back to normalized CBOR and returns per statement success or error values.

## Quickstart

### Prerequisites

[devenv](https://devenv.sh). `devenv shell` provides Rust with the `wasm32-wasip2` target and `wkg`. CI runs the same commands.

### Common Commands

```bash
devenv shell -- wit-fetch
devenv shell -- format
devenv shell -- format-check
devenv shell -- lint
devenv shell -- tests
devenv shell -- test-examples
devenv shell -- build-host
devenv shell -- build-sdk
devenv shell -- build-demo
devenv shell -- build
devenv shell -- check
```

`test-examples` runs the guest demo through `host-wasmtime` against an in memory SurrealDB engine and fails if query, subscribe, or cancel calls are not observed.

Manual equivalent:

```bash
cargo build -p guest-demo --target wasm32-wasip2
cargo run -p host-wasmtime --features surrealdb-host-adapter/debug-logs -- target/wasm32-wasip2/debug/guest_demo.wasm
```

## Typical Usage Paths

### Build a guest component

1. Add `surrealdb-component-sdk` to your guest crate.
2. Use `query("...").bind("key", value).execute().await`.
3. Parse results with `parse`, `parse_result`, `take`, or `take_result`.
4. Use helper wrappers such as `Datetime`, `RecordId`, `Bytes`, `Decimal`, `Duration`, `Geometry`, `Regex`, and `Uuid` for SurrealDB typed values.

See `crates/surrealdb-component-sdk/README.md`.

### Wire a host runtime

1. Create a `Surreal<Any>` database client and connect it.
2. Define host state and implement your generated `seamlezz::surrealdb::call` host traits.
3. Register WASI and generated bindings with `add_to_linker_async` and `Adapter::add_to_linker`.
4. Instantiate the component with `linker.instantiate_async` and create typed bindings with `Adapter::new`.
5. Call exported guest functions through `store.run_concurrent`.

See `crates/surrealdb-host-adapter/README.md` and `examples/host-wasmtime/src/main.rs`.

## Releases

The crates have no registry release. Pin a commit of this repository:

```toml
surrealdb-component-sdk = { git = "https://github.com/Seamlezz/surrealdb-wasi-component", rev = "<commit>" }
```

A new package version in `wit/world.wit` publishes the WIT package once it reaches `main` (`.github/workflows/release-wit.yml`). `devenv shell -- release-dry-run` builds the package without pushing it.

## License

Apache 2.0.
