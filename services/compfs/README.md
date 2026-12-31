# Apache OpenDAL™ Compfs Service

[![CI](https://github.com/opendal-contrib/opendal-compio/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/opendal-compio/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/opendal-contrib/opendal-compio/blob/main/LICENSE)

> **Note:** This project is maintained by the Apache OpenDAL™ PMC as a community-supported out-of-tree component under `opendal-contrib`. It is developed and released independently outside the Apache Software Foundation (ASF) release process. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

`opendal-service-compfs` provides local filesystem access powered by `compio` for
applications built with Apache OpenDAL™. The crate and the `opendal`
`services-compfs` feature require Rust 1.95 or later.


## Use with `opendal-core`

Add the split crates directly:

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

fn register_for_uri() {
    register_compfs_service(OperatorRegistry::get());
}
```

`register_for_uri` is only needed for scheme-driven construction through
`Operator::from_uri` or `Operator::via_iter`.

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

- [Service configuration and examples](https://opendal.apache.org/services/compfs)
- [Rust API documentation](https://docs.rs/opendal-service-compfs)
- [Apache OpenDAL documentation](https://opendal.apache.org/docs/)

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/opendal-contrib/opendal-compio/blob/main/LICENSE) and [NOTICE](https://github.com/opendal-contrib/opendal-compio/blob/main/NOTICE).
