---
applies-to:
  - "cmd/flightctl-periodic/**"
  - "internal/config/config.go"
  - "internal/instance/reporter/**"
  - "internal/periodic_checker/server.go"
source: "EDM-4864 design §4.1"
---

# The instance reporter is a loop in flightctl-periodic

The instance reporter runs as a dedicated long-lived loop started by `flightctl-periodic`, alongside rather than inside the periodic task consumers.
It owns the outbound parent connection and reuses the existing process and database deployment; a periodic task would permanently occupy a consumer, while a separate binary would add deployment surface.
Its startup, shutdown, configuration, and store wiring therefore belong to the periodic server, not a new service.

## Considered Options

- A periodic task: rejected because the open connection would occupy one of the task consumers permanently.
- A dedicated reporter binary: rejected because it adds a deployment unit and Helm/quadlet surface without isolating anything the existing process cannot provide.

## Consequences

- The reporter reads the child's `all_devices` table, which contains local devices and devices learned from downstream instances; neighboring periodic tasks remain `LocalOnly`.
- Missing or invalid reporter configuration disables reporting without affecting local operations.
