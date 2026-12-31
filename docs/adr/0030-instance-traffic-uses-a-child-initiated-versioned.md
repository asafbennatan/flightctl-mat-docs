---
applies-to:
  - "api/grpc/instance/v1/**"
  - "api/versioning/**"
  - "internal/api_server/instanceserver/**"
  - "internal/api_server/versioning/**"
  - "internal/instance/reporter/**"
  - "internal/service/instance/**"
source: "EDM-4864 design §4.3"
---

# Instance traffic uses a child-initiated versioned gRPC channel

All machine traffic between child and parent uses the `flightctl.instance.v1` gRPC service on a child-initiated `InstanceChannel`.
One envelope carries reports, acknowledgements, renewal, grants, and reserved commands; the contract is additive within a major version and negotiates version and features through metadata.
The child-initiated stream avoids an inbound path to the child and leaves a path for later parent-to-child control.

## Considered Options

- REST/JSON: rejected because a later control phase would need a second protocol and message set.
- Unary report RPCs: rejected because they cannot reuse the child-initiated control path.

## Consequences

- `Command` and `CommandAck` are reserved and are never sent in Phase 1; each side rejects messages of the wrong direction.
