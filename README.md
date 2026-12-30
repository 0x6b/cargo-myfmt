# cargo-myfmt

A `cargo` subcommand that runs `cargo +nightly fmt` with a personal `rustfmt.toml` config, without keeping that config in the project tree.

It writes the embedded config to a temporary file, invokes `cargo +nightly fmt -- --config-path <tempfile>`, then removes it. In a Git repository, it adds Rust files marked `linguist-generated` or `linguist-vendored` to rustfmt's existing `ignore` list. Either attribute alone or with `=true` excludes a file. Nested `.gitattributes` files can override each attribute independently.

## Install

```sh
cargo install --path .
```

## Usage

```sh
cargo myfmt              # format the current crate
cargo myfmt -- --check   # extra args are forwarded to rustfmt
```

Requires the nightly toolchain (`rustup toolchain install nightly`) since the embedded config uses unstable options.

## Config

The default `rustfmt.toml` is embedded in `src/main.rs`. If the workspace root has `rustfmt.toml` or `.rustfmt.toml`, local values override the embedded defaults and missing values fall back to the embedded config.

## License

MIT. See [LICENSE](LICENSE) for detail.
