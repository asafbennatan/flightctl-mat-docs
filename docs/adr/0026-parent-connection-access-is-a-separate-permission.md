---
applies-to:
  - "api/core/v1beta1/openapi.yaml"
  - "deploy/helm/flightctl/templates/flightctl-default-user-roles.yaml"
  - "internal/auth/authz/**"
  - "internal/cli/display/table.go"
  - "internal/cli/get.go"
  - "internal/cli/helpers.go"
  - "internal/service/instance/parentconnection.go"
  - "internal/transport/v1beta1/parentconnection.go"
source: "EDM-4864 design §4.7"
---

# Parent connection access is a separate permission

The child exposes `parentconnection` through its own `parentconnection` permission, granted to organization administrators and administrators.
Operators and viewers are denied explicitly because their default read permissions would otherwise expose the parent URL, errors, certificate expiry, and refused items; organization administrators see only organizations they administer.
This keeps a child-local troubleshooting view from becoming a broad read API.

## Considered Options

- Reuse the default read roles: rejected because operators and viewers would gain access through permissions intended for ordinary resources.

## Consequences

- Generated Helm roles and CLI/UI visibility must follow the same permission boundary.
- The response contains no certificate or private key.
