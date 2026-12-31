# opendal-compio

[![CI](https://github.com/opendal-contrib/opendal-compio/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/opendal-compio/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/opendal-contrib/opendal-compio/blob/main/LICENSE)

> **Note:** `opendal-compio` is independently developed and released by the community and maintained outside the Apache Software Foundation (ASF). The Apache OpenDAL PMC does not maintain, audit, endorse, provide user support, or handle security/CVE reports for this project. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

Compio runtime services, executor, and Cyper HTTP transport for Apache OpenDAL™.

## Crates

| Crate | crates.io | docs.rs | Path |
| :--- | :--- | :--- | :--- |
| `opendal-service-compfs` | [crates.io](https://crates.io/crates/opendal-service-compfs) | [docs.rs](https://docs.rs/opendal-service-compfs) | [`services/compfs`](./services/compfs) |
| `opendal-executor-compio` | [crates.io](https://crates.io/crates/opendal-executor-compio) | [docs.rs](https://docs.rs/opendal-executor-compio) | [`executors/compio`](./executors/compio) |
| `opendal-http-transport-cyper` | [crates.io](https://crates.io/crates/opendal-http-transport-cyper) | [docs.rs](https://docs.rs/opendal-http-transport-cyper) | [`http-transports/cyper`](./http-transports/cyper) |

## Compatibility

| Crate | Version | `opendal-core` | Rust |
| :--- | :--- | :--- | :--- |
| `opendal-service-compfs` | 0.60.0 | 0.60.0 | 1.95+ |
| `opendal-executor-compio` | 0.60.0 | 0.60.0 | 1.95+ |
| `opendal-http-transport-cyper` | 0.60.0 | 0.60.0 | 1.95+ |

## Development

```shell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
```

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/opendal-contrib/opendal-compio/blob/main/LICENSE) and [NOTICE](https://github.com/opendal-contrib/opendal-compio/blob/main/NOTICE).
