### Site data and access

**Validate before import. Export before overwrite.**

Site archives, metadata, custom objects, Page Designer content, Business Manager users and roles, Account Manager, and SLAS clients.

1. Resolve the target instance. State whether it is a sandbox, staging, or production.
2. Read the skill for the job, and only that one: `skill://b2c-site-import-export` (archives), `skill://b2c-import-set-migrations` (ordered, idempotent migrations), `skill://b2c-metadata` (attributes, object types, preferences as XML), `skill://b2c-object-types` (live object definitions), `skill://b2c-custom-objects`, `skill://b2c-content` (Page Designer export), `skill://b2c-bm-users-roles`, `skill://b2c-am`, `skill://b2c-slas`.
3. For data that SCAPI cannot write, such as promotion discount rules, read `skill://b2c-mcp-site-import`, which `site_archive_import` requires.
4. Validate the archive or the XML first. Export the current data that the change overwrites.
5. On staging or production, ask before an import, a role change, or a client change.
6. After the write, read the data back or read the job log, and compare it with the intent.

**Reply:** the target, what was written, and the read-back that proves it.
