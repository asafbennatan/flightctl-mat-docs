---
applies-to:
  - "api/grpc/instance/v1/**"
  - "internal/instance/reporter/**"
  - "internal/api_server/instanceserver/**"
  - "internal/api_server/versioning/**"
source: "EDM-7214"
---

# Unsupported instance protocol versions use structured status details

When a child requests a `flightctl-api-version` that the parent does not serve, the parent returns gRPC `UNIMPLEMENTED` with an `UnsupportedVersion` details message containing the requested and supported versions.
Structured details keep the version-negotiation contract typed and testable across parent and child implementations; free-form status messages and metadata would require clients to parse unstable strings.

## Considered Options

- Free-form `UNIMPLEMENTED` status message: rejected because clients must parse human-readable text and the format is not versioned.
- Response metadata: rejected because it is less discoverable and remains stringly typed.

## Consequences

- `api/grpc/instance/v1/instance.proto` defines `UnsupportedVersion`; the parent and test server return it, and the child decodes it and stops reporting.
- New fields in `UnsupportedVersion` are additive within `flightctl.instance.v1`.
