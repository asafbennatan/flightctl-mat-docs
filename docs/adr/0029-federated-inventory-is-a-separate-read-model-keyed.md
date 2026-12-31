---
applies-to:
  - "internal/store/model/federateddevice.go"
  - "internal/store/federateddevice/**"
  - "internal/store/migrations/**"
  - "internal/migration/**"
  - "internal/instance/projection/**"
  - "internal/instance/reporter/**"
  - "internal/instance/localprojection/**"
  - "internal/api_server/instanceserver/**"
  - "internal/service/instance/**"
  - "internal/service/federateddevice/**"
  - "internal/api_server/federateddevice.go"
  - "internal/tasks/**"
  - "api/core/v1beta1/openapi.yaml"
  - "cmd/flightctl/get_federateddevices.go"
source: "EDM-4864 design §4.1, §4.2, §4.3"
---

# Federated inventory is a separate read model keyed by organization and fingerprint

The parent keeps local and remote devices in a dedicated `all_devices` table instead of adding an instance dimension to the existing `devices` table.
The existing `devices` table, Device API, and background workers stay unchanged, and the federated inventory is exposed through a separate read-only `FederatedDevice` surface.
The primary key is `(org_id, fingerprint)`: the fingerprint is derived from the agent public key, so a device has the same identity on every instance and no UID migration is needed.

## Considered Options

- Existing tables with an instance column and UID identity: rejected because it requires a global UID migration and every local query must exclude child rows.
- One table per child instance: rejected because cross-child sorting and pagination become a merge across tables and every schema change must fan out to all of them.

## Consequences

- A local projection path is required: a trigger records changed device keys and a projection worker writes local rows into `all_devices`.
- Workers never read `all_devices`; only the instance service and the local projection worker write it, and only the federated read surface reads it.
- The same fingerprint reported by several instances is one row, while the same name with different fingerprints stays distinct.
