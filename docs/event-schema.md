# Normalized Event Schema — Draft v1

This document defines the first tool-neutral event envelope. It is intentionally small and expected to evolve.

## Event envelope

| Field | Required | Description |
|---|---:|---|
| `schema_version` | yes | Normalized event schema version |
| `event_id` | yes | Globally unique event identifier |
| `run_id` | yes | Investigation or execution run identifier |
| `timestamp_ns` | yes | Unix epoch timestamp in nanoseconds |
| `source_kind` | yes | Broad source category |
| `event_type` | yes | Semantic event name |
| `summary` | yes | Human-readable one-line description |
| `direction` | no | Logical direction such as `client_to_server` |
| `correlation` | yes | Common relationship identifiers |
| `producer` | yes | Tool and adapter provenance |
| `data` | yes | Event-specific normalized data |
| `provider_data` | no | Tool-native metadata retained for diagnostics |
| `artifact_refs` | no | References to raw payloads or related files |

## Source kinds

Initial values:

```text
network
instrumentation
replay
system
import
```

The core should not special-case specific tool names such as `frida` or `mitmproxy` as source kinds.

## Event types

Initial semantic names:

```text
connection.open
connection.close
message.received
message.parsed
message.mutated
message.forwarded
function.enter
function.leave
state.changed
replay.connect
replay.send
replay.receive
replay.error
```

Adapters may add namespaced experimental event types, but broadly useful events should be promoted into the normalized vocabulary.

## Correlation object

```json
{
  "connection_id": "conn-7",
  "transaction_id": "tx-19",
  "parent_event_id": "evt-parent",
  "trace_id": null,
  "thread_id": 4120
}
```

All properties are optional, but the `correlation` object itself is required so its shape can evolve consistently.

## Producer object

```json
{
  "name": "mitmproxy",
  "tool_version": "unknown",
  "adapter": "rpw-mitmproxy",
  "adapter_version": "0.0.1"
}
```

The producer object provides provenance. Core behavior should generally depend on capabilities and normalized fields rather than `producer.name`.

## Artifact reference

```json
{
  "artifact_id": "artifact-sha256-...",
  "role": "original_payload",
  "media_type": "application/octet-stream",
  "sha256": "...",
  "size": 128
}
```

Suggested artifact roles:

```text
original_payload
mutated_payload
runtime_buffer
request
response
process_log
```

## Compatibility rules

- Unknown fields must be preserved when possible.
- Unknown event types must remain queryable even if the UI has no specialized renderer.
- Adapters must record their own version.
- Raw artifacts should be retained when permitted so normalized events can be rebuilt.
- Breaking envelope changes require an incremented `schema_version`.
