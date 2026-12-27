---
applies-to:
  - "internal/instance/reporter/**"
  - "internal/migration/**"
  - "internal/store/model/encryption.go"
  - "internal/store/model/instance_identity.go"
  - "internal/tasks/encryption_migration_resources.go"
source: "EDM-4864 design §4.1"
---

# Child instance identity and keys live in the database

The child generates its instance identity with the same random UUIDv4 scheme as object UIDs, generates a private key once, and stores them with the CSR and certificate in `instance_identity`; the private key is encrypted as a protected database field.
The identity does not derive from the public key, so it survives key replacement after revocation or expiry, and the private key is never sent to the parent.
Database persistence makes the identity survive restarts, upgrades, and restores, while an empty database intentionally creates a new instance.

## Considered Options

- Files in a state directory: rejected because they require another persistent volume and are absent from database backups, forcing registration and approval after a restore.
- A hash of the public key: rejected because the identity would change whenever the key changes.

## Consequences

- Encryption-key rotation must include the instance private key.
- A restored copy contains the same identity and must have `instanceReporting` disabled before it runs beside the original.
