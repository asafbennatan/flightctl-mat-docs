---
applies-to:
  - "api/grpc/instance/v1/**"
  - "internal/instance/projection/**"
  - "internal/instance/reporter/**"
  - "internal/api_server/instanceserver/**"
  - "internal/service/federateddevice/**"
  - "internal/store/model/federateddevice.go"
  - "internal/store/federateddevice/**"
source: "EDM-4864 design §4.1, §4.2, §4.3"
supersedes: ["0031"]
---

# Instance projections carry only fleet association context

A child reports an allowlisted flattened projection containing its fingerprint, name, source instance and organization, labels, status, optional flattened fleet association, and report token.
The projection no longer carries catalog or repository display records: those objects belong to the child's local graph, while the parent needs only fleet context and must not resolve child references.
This keeps the report free of credentials and rendered configuration and removes reference-resolution behavior from the federated inventory.

## Considered Options

- Full Device objects and their referenced objects: rejected because object-graph synchronization exposes credentials and encrypted fields and reintroduces same-name collisions on the parent.
- Flattened fleet, catalog, and repository display records: dropped because the parent only needs fleet context and must not resolve or display child catalog and repository references.

## Consequences

- Projection fields 8 and 9 and the names `catalog_refs_json` and `repository_refs_json` remain reserved and are never reused.
- The projection retains a flattened fleet association (`name`, `template_version`, and `source_instance`) as display-only context; the parent never resolves it against same-named parent objects.
- Unknown optional fields remain ignored so a newer child can add optional data without breaking an older parent.
