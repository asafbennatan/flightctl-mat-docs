---
applies-to:
  - "api/grpc/instance/v1/**"
  - "internal/instance/projection/**"
  - "internal/instance/reporter/**"
  - "internal/api_server/instanceserver/**"
  - "internal/service/federateddevice/**"
  - "internal/store/model/federateddevice.go"
  - "internal/store/federateddevice/**"
source: "EDM-4864 design §4.2, §4.3, §4.5"
---

# Instance reports carry allowlisted flattened device projections

A child reports only devices, and each report entry is an allowlisted flattened projection rather than a full Device object.
The projection carries the fingerprint, name, source instance and organization, labels, status, and allowlisted fleet, catalog, and repository display records.
The parent stores the projection as received and never resolves its references against parent-local objects.
Credentials, encrypted fields, and rendered configuration are excluded, and the parent rejects a projection that contains a forbidden field.

## Considered Options

- Full Device objects plus their referenced objects: rejected because it turns the report into object-graph synchronization, exposes credentials and encrypted fields, and reintroduces same-name collisions on the parent.

## Consequences

- Unresolved references remain unresolved; the parent does not fill them in from same-named local objects.
- Repository URLs are sanitized before they leave the child.
- Unknown optional fields are ignored so a newer child can add display data without breaking an older parent.
