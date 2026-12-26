# NOTICE

The skills under `skills/` (except `skills/b2c-mode`) are copies of work by Salesforce, Inc. from [SalesforceCommerceCloud/b2c-developer-tooling](https://github.com/SalesforceCommerceCloud/b2c-developer-tooling), Apache License 2.0, copyright (c) 2024 Salesforce, Inc. The license text is in `LICENSE`. The copied commit is in `.upstream-sha`.

Sources in that repository:

- `skills/b2c`, `skills/b2c-cli`, `skills/b2c-ops`, `skills/b2c-agentic`, `skills/storefront-next`
- `packages/b2c-dx-mcp/skills`
- `packages/b2c-dx-mcp/vendor/cap-dev/skills`

## Changes to the copied files

`scripts/sync-upstream.mjs` makes these changes:

- Adds `disable-model-invocation: true` to the frontmatter of each `SKILL.md`.
- Rewrites `skill://<collection>/<name>` and `<collection>:<name>` references to `skill://<name>`, and `skill://index` to `skill://b2c-mode/catalog.md`.
- Drops each skill's `evals/` folder.

## Original files

`skills/b2c-mode` (router, playbooks, and the generated `catalog.md`), `omp/`, and `scripts/` are by Dmytro Lutsyk, under Apache-2.0.
