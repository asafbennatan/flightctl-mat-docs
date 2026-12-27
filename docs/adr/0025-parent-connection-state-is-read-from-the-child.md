---
applies-to:
  - "api/core/v1beta1/openapi.yaml"
  - "internal/cli/display/table.go"
  - "internal/cli/get.go"
  - "internal/cli/helpers.go"
  - "internal/config/config.go"
  - "internal/instance/reporter/**"
  - "internal/migration/**"
  - "internal/service/instance/parentconnection.go"
  - "internal/store/model/instance_export_state.go"
  - "internal/transport/v1beta1/parentconnection.go"
source: "EDM-4864 design §5 IC-24"
---

# Parent connection state is read from the child database

`parentconnection` is a child-local read model: the reporter persists connection state, last acknowledged report time, errors, grants, and refused items in `instance_export_state`, and the API only reads that state.
The API derives `Connected` or `Disconnected` from the last acknowledgement and configured report interval when asked, so the answer remains correct when the parent is unreachable or the reporter has stopped.
The endpoint never contacts the parent.

## Considered Options

- A live parent query: rejected because it fails precisely when connectivity is broken and the operator needs the diagnostic information.
- In-memory reporter state: rejected because it disappears when the reporter stops and cannot serve the API independently.

## Consequences

- The CLI and UI consume the same read-only model; configuration is the only way to change the connection.
