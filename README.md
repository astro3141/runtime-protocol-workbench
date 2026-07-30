# Runtime Protocol Workbench

> **Status:** early design scaffold / proof-of-concept planning

A tool-agnostic workbench for collecting, correlating, mutating, and replaying runtime instrumentation and network protocol events.

The project is intended for authorized security testing, protocol analysis, and debugging workflows where network observations and in-process runtime observations need to be investigated together.

## Why this exists

Dynamic analysis commonly splits into separate tools:

- a proxy or network interceptor observes and mutates traffic;
- a runtime instrumentation tool observes functions, objects, memory, and cryptographic boundaries;
- replay scripts reproduce selected requests;
- analysts manually correlate timestamps and payloads across all of them.

Runtime Protocol Workbench aims to provide one investigation model above those tools without making any single collector—such as mitmproxy or Frida—a permanent dependency of the core.

## Core idea

```text
Network adapter ───────┐
                       ├── Normalized events ── Timeline / Search / Diff
Runtime adapter ───────┘             │
                                     ├── Mutation recipes
Replay executor ─────────────────────┘
```

Adapters produce normalized events. The core stores and correlates them. Mutation recipes describe tool-neutral changes. Executors apply those recipes either inline or during replay when supported.

## Planned capabilities

- Unified runs and timelines for network and runtime events
- Raw artifact preservation alongside normalized metadata
- Hex, text, and parsed-field views
- Tool-neutral mutation recipes
- Inline interception through capable adapters
- Custom TCP and HTTP replay executors
- Original-versus-replay comparison
- Replaceable adapters and capability discovery
- Safety controls for replay targets and sensitive artifacts

## Initial adapters

The first experiments may use:

- **mitmproxy** for network interception and inline mutation
- **Frida** for runtime instrumentation

These are implementation adapters, not the identity of the project.

## Non-goals

- Deterministic process replay such as `rr`
- Automatic inference of arbitrary protocol state machines
- Credential harvesting or unauthorized access
- Shipping target-specific proprietary protocol definitions
- Replacing specialized proxies, debuggers, or instrumentation engines

## Proposed event example

```json
{
  "schema_version": 1,
  "event_id": "evt-01JXYZ...",
  "run_id": "run-demo-login-01",
  "timestamp_ns": 1785375001118000000,
  "source_kind": "instrumentation",
  "event_type": "function.enter",
  "summary": "Response parser entered",
  "correlation": {
    "connection_id": "conn-7",
    "parent_event_id": null
  },
  "producer": {
    "name": "frida",
    "adapter": "rpw-frida",
    "adapter_version": "0.0.1"
  },
  "data": {
    "module": "demo-client",
    "symbol": "parse_response",
    "thread_id": 4120
  }
}
```

See [`docs/event-schema.md`](docs/event-schema.md) for the draft contract.

## First vertical slice

The first useful demonstration should stay deliberately small:

1. Import one mock network event.
2. Import one mock runtime event into the same run.
3. Display both in a timestamp-ordered timeline.
4. Clone a stored payload.
5. Apply a guarded byte replacement.
6. Replay it only against a local mock TCP service.
7. Store and diff the response as a child run.

No production target support is planned for the first milestone.

## Repository layout

```text
runtime-protocol-workbench/
├── README.md
├── LICENSE
├── SECURITY.md
├── docs/
│   ├── architecture.md
│   └── event-schema.md
└── examples/
    ├── mock-network-event.json
    ├── mock-runtime-event.json
    └── mock-mutation-recipe.json
```

## Safety principles

- Localhost-only replay by default
- Explicit target allowlists
- Dry-run support
- Guarded mutations using expected original bytes
- Payload hashes and execution audit records
- Size and timeout limits
- No real customer traffic, credentials, hostnames, or proprietary protocol mappings in the public repository

## Project maturity

This repository currently establishes the problem statement, boundaries, and initial data contracts. APIs and schemas may change substantially before the first tagged release.

## License

MIT. See [`LICENSE`](LICENSE).
