---
applies-to:
  - "api/grpc/instance/v1/**"
  - "internal/api_server/instanceserver/**"
  - "internal/instance/reporter/**"
  - "internal/service/instance/**"
  - "internal/store/instance/**"
  - "internal/store/instancesync/**"
  - "internal/store/model/instance_grant.go"
  - "internal/store/model/instance_sync.go"
  - "internal/store/model/instance_sync_org.go"
  - "internal/transport/v1beta1/instance.go"
source: "EDM-4864 design §4.5"
---

# Only explicitly granted organizations are reported

A child may report an organization only after the parent maps it to an existing parent organization in a grant; the child's proposed organization list is discovery data and never creates or changes a grant.
The parent resolves every reported item's child organization through the grant table and refuses ungranted items, while the child stops sending an organization after its grant is removed.
This keeps organization mapping and tenancy under explicit operator control.

## Considered Options

- Create a missing parent organization at approval: rejected because the reservation cannot be verified or repaired, and an IdP name difference would leave an invisible organization.

## Consequences

- A newly discovered child organization is visible for approval and in connection status, but no data is sent for it until an operator grants it.
