# Runtime Invocation vs Protocol Replay Boundaries

## Overview

Runtime instrumentation and network replay solve different problems.

The workbench keeps these capabilities separate instead of treating every adapter as a replay provider.

## Network / Protocol Side

Network adapters and replay executors may support:

- observing protocol messages
- inline interception
- payload mutation
- storing artifacts
- replaying protocol messages against supported targets

Examples:

- HTTP replay
- TCP message replay
- protocol-specific session replay (when implemented)

## Runtime Instrumentation Side

Runtime adapters such as Frida are primarily used for:

- function tracing
- argument inspection
- return value observation
- runtime state inspection
- argument or return value mutation
- invoking functions inside a live process when explicitly supported

A runtime invocation is not equivalent to replaying a historical network transaction.

## Why This Separation Matters

A network replay may require:

- session state
- cryptographic context
- serialization format
- protocol sequence handling

A runtime invocation depends on:

- current process state
- object lifetime
- runtime context
- function calling conventions

Both can produce investigation events, but they have different execution models.

## Capability Model

Adapters should expose capabilities rather than a universal replay interface.

Examples:

```
observe.network
observe.runtime
mutate.network.inline
mutate.argument
mutate.return_value
replay.network
invoke.runtime.function
```

The core should only request operations supported by the selected provider.