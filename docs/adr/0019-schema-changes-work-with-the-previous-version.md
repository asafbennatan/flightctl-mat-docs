---
applies-to:
  - "internal/store/**"
  - "internal/migration/**"
  - "internal/imagebuilder_api/store/**"
source: "EDM-4864 design §4.2"
---

# Schema changes work with the previous version still running

During a Helm upgrade the previous API runs until the migration has finished, and after a failed upgrade the previous version runs again on the new schema.
A schema change must therefore keep the previous version working: new columns are nullable or have a default, and triggers add what the previous version does not write.
Large tables are changed after the schema transaction, in small batches, so that requests are not blocked.

## Considered Options

- Stop all services during the upgrade: rejected because it changes the documented procedure, and a failed upgrade could not return to the previous version.
- Fill large tables in the schema transaction: rejected because it blocks all requests that use devices, for 23 s with 100,000 devices.
- Fill them in the background after the upgrade: rejected because the new code would need a second way to find objects until this is finished.

## Consequences

- A compatibility trigger stays until direct upgrades from the versions that need it are no longer supported.
- After a successful upgrade, the only way back is a backup.
