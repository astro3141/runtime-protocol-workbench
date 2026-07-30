# Architecture Draft

## Design goals

1. Keep the core independent from Frida, mitmproxy, or any future replacement.
2. Represent observations by meaning rather than by the source tool's native object model.
3. Preserve raw artifacts so events can be reparsed after adapters or schemas change.
4. Reuse mutation recipes between live interception and replay where capabilities permit.
5. Make unsafe replay difficult by default.

## High-level components

```text
┌─────────────────────────────────────────────────────────────┐
│                        Workbench UI                          │
│ Runs │ Timeline │ Event detail │ Artifact │ Diff │ Replay  │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                         Core API                            │
│ Event service │ Query │ Correlation │ Mutation │ Replay    │
│ Target policy │ Artifact store │ Audit                       │
└──────────────┬───────────────────────┬───────────────────────┘
               │                       │
       normalized events        execution requests
               │                       │
┌──────────────▼────────────┐  ┌───────▼──────────────────────┐
│        Adapters           │  │          Executors           │
│ network / runtime / logs  │  │ TCP / HTTP / runtime action │
└───────────────────────────┘  └──────────────────────────────┘
```

## Core boundaries

The core must not import tool-specific SDKs.

Allowed:

```text
adapters/mitmproxy -> import mitmproxy
adapters/frida     -> import frida
```

Forbidden:

```text
core/events        -> import mitmproxy
core/replay        -> import frida
```

Tool-specific metadata belongs in `producer` and `provider_data`. Timeline rendering, search, correlation, and mutation logic should primarily use normalized fields.

## Capabilities

Adapters and executors may expose capabilities rather than conforming to one oversized interface.

Example capability names:

```text
observe.network
observe.runtime
intercept.network
mutate.network.inline
mutate.argument
mutate.return_value
replay.network.single_message
replay.network.session
invoke.runtime.function
```

The core should reject unsupported operations before execution.

## Event flow

```text
native tool event
    ↓
adapter normalization
    ↓
raw artifact storage + normalized event storage
    ↓
query / timeline / correlation
    ↓
optional mutation recipe
    ↓
capable live adapter or replay executor
    ↓
new child run and comparison events
```

## Mutation recipe

Recipes describe intent without naming a provider.

```json
{
  "recipe_version": 1,
  "target_kind": "network_payload",
  "operations": [
    {
      "operation": "replace_bytes",
      "offset": 12,
      "expected_hex": "01",
      "value_hex": "00"
    }
  ]
}
```

A mitmproxy adapter might apply it to a live intercepted message. A TCP replay executor might apply the same operation to a stored artifact before transmission.

## Replay model

A replay execution is always stored as a new run with a reference to its source run and source event.

```text
source run
  └── source event
        └── replay case
              └── replay execution
                    └── child run
```

The first milestone supports only a single payload against a local mock target. Stateful sequence recipes and session variable extraction are deferred.

## Storage direction

A small initial implementation can use SQLite with WAL mode:

```text
runs
connections
events
artifacts
mutation_recipes
replay_cases
replay_executions
comparisons
```

Large payloads should be content-addressed by SHA-256 and referenced from events.

## Security boundary

Replay and live mutation are active operations. The policy layer must be part of the core rather than an optional UI convention.

Minimum controls:

- localhost-only default target
- allowlisted target profiles
- disabled remote profiles by default
- connection and read timeouts
- maximum payload and response sizes
- immutable audit entries
- guarded byte replacements
- secret redaction hooks
