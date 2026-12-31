# opendal-executor-compio

[![CI](https://github.com/opendal-contrib/opendal-compio/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/opendal-compio/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/opendal-contrib/opendal-compio/blob/main/LICENSE)
[![crates.io](https://img.shields.io/crates/v/opendal-executor-compio.svg)](https://crates.io/crates/opendal-executor-compio)
[![docs.rs](https://img.shields.io/docsrs/opendal-executor-compio)](https://docs.rs/opendal-executor-compio)

> **Note:** `opendal-executor-compio` is independently developed and released by the community and maintained outside the Apache Software Foundation (ASF). The Apache OpenDAL PMC does not maintain, audit, endorse, provide user support, or handle security/CVE reports for this project. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

`opendal-executor-compio` runs OpenDAL background tasks on a Compio dispatcher and provides timers that
work independently of its task queue.

## Compatibility

| `opendal-executor-compio` | `opendal-core` | Compio | Rust |
| :--- | :--- | :--- | :--- |
| 0.60.0 | 0.60.0 | 0.19 | 1.95+ |

## Use Compio with an operator

Add `opendal-executor-compio` alongside `opendal` or `opendal-core` on native
targets. The Compio executor requires Rust 1.95 or later. To construct a
dispatcher, enable the `dispatcher` feature of `compio` 0.19.

Pass `CompioExecutor` to `Executor::with` when configuring an operator's
`OperationContext`. The example uses `opendal-core` for the core types. The
`opendal` facade also exports those types.

```rust
# fn main() -> std::io::Result<()> {
use std::sync::Arc;

use compio::dispatcher::Dispatcher;
use opendal_core::{Executor, Operator, services::Memory};
use opendal_executor_compio::CompioExecutor;

let dispatcher = Arc::new(Dispatcher::new()?);
let executor = Executor::with(CompioExecutor::new(dispatcher));
let op = Operator::new(Memory::default()).expect("memory operator");
let context = op.context().with_executor(executor);
let op = op.with_context(context);
# drop(op);
# Ok(())
# }
```

The executor schedules background work and supplies timers for `TimeoutLayer`.
The selected service, HTTP transport, and other layers keep their runtime
requirements. `Fs` and the Reqwest HTTP transport require a Tokio runtime
where their futures are polled. `RetryLayer` and `TailCutLayer` also use Tokio
for delays and deadlines on native targets.

The dispatcher is shared with every clone of the executor. Once the last
reference is dropped, the dispatcher closes its submission channel. To wait for
its workers explicitly, keep a dispatcher reference and call `Dispatcher::join`
when you have sole ownership.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/opendal-contrib/opendal-compio/blob/main/LICENSE) and [NOTICE](https://github.com/opendal-contrib/opendal-compio/blob/main/NOTICE).
