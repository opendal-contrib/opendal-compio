# opendal-service-compfs

[![CI](https://github.com/opendal-contrib/opendal-compio/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/opendal-compio/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/opendal-contrib/opendal-compio/blob/main/LICENSE)
[![crates.io](https://img.shields.io/crates/v/opendal-service-compfs.svg)](https://crates.io/crates/opendal-service-compfs)
[![docs.rs](https://img.shields.io/docsrs/opendal-service-compfs)](https://docs.rs/opendal-service-compfs)

> **Note:** `opendal-service-compfs` is independently developed and released by the community and maintained outside the Apache Software Foundation (ASF). The Apache OpenDAL PMC does not maintain, audit, endorse, provide user support, or handle security/CVE reports for this project. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

`opendal-service-compfs` provides local filesystem access powered by `compio` for
applications built with Apache OpenDAL™. This crate requires Rust 1.95 or later.

## Compatibility

| `opendal-service-compfs` | `opendal-core` | Compio | Rust |
| :--- | :--- | :--- | :--- |
| 0.60.0 | 0.60.0 | 0.19 | 1.95+ |

## Use with `opendal-core`

Add the crates directly:

```shell
cargo add opendal-core opendal-service-compfs
```

Pass a configured service builder to `Operator::new`:

```rust
use opendal_core::{Operator, OperatorRegistry, Result};
use opendal_service_compfs::{register_compfs_service, Compfs};

fn build_operator(builder: Compfs) -> Result<Operator> {
    Operator::new(builder)
}

fn build_operator_from_uri() -> Result<Operator> {
    register_compfs_service(OperatorRegistry::get());
    Operator::from_uri("compfs:///tmp/data")
}
```

Direct construction through `Operator::new` does not require registration.
Before scheme-driven construction through `Operator::from_uri` or
`Operator::via_iter` with a `compfs://` URI, register the service with
`register_compfs_service(OperatorRegistry::get())`.

Services that send HTTP requests also require an HTTP transport in
`OperationContext`. See the
[`opendal-core` composition example](https://crates.io/crates/opendal-core).

This service is useful when an application wants `compio`-based filesystem I/O.

## Rename

On Linux, `rename_with(...).if_not_exists(true)` atomically moves the source
only when the destination is absent. If the destination exists, the operation
returns `ErrorKind::ConditionNotMatch` and preserves both files.
The option requires kernel and filesystem support for `RENAME_NOREPLACE`.
Otherwise, the operation returns `ErrorKind::Unsupported`.

## Documentation

- [Crate package](https://crates.io/crates/opendal-service-compfs)
- [Rust API documentation](https://docs.rs/opendal-service-compfs)
- [Repository README](https://github.com/opendal-contrib/opendal-compio#readme)

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/opendal-contrib/opendal-compio/blob/main/LICENSE) and [NOTICE](https://github.com/opendal-contrib/opendal-compio/blob/main/NOTICE).
