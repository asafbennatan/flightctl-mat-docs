---
applies-to:
  - "api/grpc/instance/v1/**"
  - "internal/api_server/instanceserver/**"
  - "internal/api_server/middleware/**"
  - "internal/cli/certificate.go"
  - "internal/config/ca/ca.go"
  - "internal/crypto/signer/**"
  - "internal/instance/reporter/**"
  - "internal/service/certificatesigningrequest/**"
  - "internal/service/enrollmentconfig/**"
  - "internal/store/certificatesigningrequest/**"
source: "EDM-4864 design §4.1"
---

# Instance registration uses bootstrap certificates and explicit approval

A child registers with a CSR authenticated by the instance-enrollment bootstrap signer; the bootstrap credential permits only `Register` and `GetRegistration` and never replaces operator approval.
The child polls for the approval state, then uses only its instance-management certificate for the channel.
Separate instance signers and the `instance:` CN namespace keep device and instance credentials from authenticating across their respective ports.

## Considered Options

- Public registration with a one-time token: rejected because an unauthenticated endpoint would let anyone create pending instances.
- Device enrollment certificates: rejected because a certificate held by many machines from an OS image could then register an instance.
- Parent-pushed approval: rejected because approval can take days and would require a long-lived pre-approval connection.

## Consequences

- After approval, the bootstrap certificate and key can be removed from the child configuration.
- If bootstrap material expires or is lost before approval, a replacement can be configured without changing the instance identity.
