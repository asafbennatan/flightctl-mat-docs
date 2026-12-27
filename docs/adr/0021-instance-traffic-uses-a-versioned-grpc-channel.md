---
applies-to:
  - "api/grpc/instance/v1/**"
  - "api/versioning/**"
  - "internal/api_server/instanceserver/**"
  - "internal/api_server/versioning/**"
  - "internal/instance/reporter/**"
  - "internal/service/instance/**"
  - "internal/store/**"
source: "EDM-4864 design §4.3"
---

# Instance traffic uses a versioned gRPC channel with opaque payloads

All machine traffic uses the `flightctl.instance.v1` gRPC service on a child-initiated `InstanceChannel`, with one envelope for reports, acknowledgements, repair, renewal, grants, and reserved future commands; the contract is additive within a major and negotiates version and features through metadata.
On an upsert, each device or non-event resource change carries its resource object after the §4.2 exclusions as JSON, and the parent maps metadata into the normal columns while storing spec and status as received; a tombstone leaves `object_json` empty and uses the envelope and `SyncMeta`.
The envelope and `SyncMeta` are authoritative for identity, routing, and attribution, duplicate values must match on an upsert, and the child-initiated stream avoids an inbound path while supporting later parent-to-child control.

## Considered Options

- REST/JSON: rejected because a later control phase would need a second protocol and message set.
- Unary report RPCs: rejected because they cannot reuse the child-initiated control path.
- Typed per-kind resource payloads: rejected because the protocol would mirror every resource field and could not preserve fields unknown to the parent.

## Consequences

- `Command` and `CommandAck` are reserved and are never sent in Phase 1; each side rejects messages of the wrong direction.
- Unknown top-level JSON fields and metadata fields without columns are dropped; unknown fields inside spec or status are retained but omitted from the typed API projection.
- For devices, `service_conditions_json` is authoritative over any copy in `object_json.status`.
- Unresolved references stay unresolved; never resolve them against parent-local objects.
