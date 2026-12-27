---
applies-to:
  - "internal/store/**"
  - "internal/migration/**"
  - "internal/imagebuilder_api/store/**"
  - "internal/service/**"
  - "internal/tasks/**"
source: "EDM-4864 design §4.2"
---

# Objects are identified by UID, not by name

On a parent with child instances, several objects can have the same name, and an object that is deleted and created again under the same name is a different object.
Every named kind therefore has a random `uid`, which never changes, is the primary key alone, and is the target of foreign keys.
References that Flight Control maintains match by UID and store the name next to it; names in URLs, files, and specs stay names, because people write them.

## Considered Options

- Name plus instance as the key: rejected because a replaced object cannot be told apart from the old one, and every table that refers to it needs the instance too.
- `(org_id, uid)` as the key: rejected because the UID is already unique.

## Consequences

- Queries still filter by organization. This is the permission check, because a user can pass any UID.
- The database does not prevent a reference to another organization. Code that writes a reference must look the object up in the same organization.
- A repository link that comes from a spec stays a name, so it applies again when a repository with that name is created.
