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

All machine traffic uses the `flightctl.instance.v1` gRPC service on a child-initiated `InstanceChannel`, with one envelope for reports, acknowledgements, repair, renewal, grants, and reserved future commands.
The contract is additive within a major and negotiates version and features through metadata; each device or resource change carries a complete resource object as JSON, and the parent maps its metadata into the normal columns while storing spec and status as received so unknown fields inside them survive an older parent.
This avoids an inbound path, supports later parent-to-child control, and keeps the protocol independent of resource schemas.

## Considered Options

- REST/JSON: rejected because a later control phase would need a second protocol and message set.
- Unary report RPCs: rejected because they cannot reuse the child-initiated control path.
- Direction-specific envelope types: rejected because direction is already known and shared messages such as `Error` would be duplicated.
- Typed per-kind resource payloads: rejected because the protocol would mirror every resource field and could not preserve fields unknown to the parent.

## Consequences

- `Command` and `CommandAck` are reserved and are never sent in Phase 1; each side rejects messages of the wrong direction.
- Unknown protobuf fields are ignored. Unknown top-level JSON fields are not stored, while unknown fields inside spec or status are retained.
- The parent can hold a reference it cannot resolve; it must not resolve that reference against a parent-local object.
