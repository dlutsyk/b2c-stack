---
name: b2c-mode
description: Router for Salesforce B2C Commerce and Storefront Next work. Matches a task to one playbook and names the few skills to read. Use for /b2c-mode or when the session routing says so.
disable-model-invocation: true
---

# B2C mode

Every skill of this plugin sets `disable-model-invocation: true`, so no skill description is in the session context. To use a skill, read `skill://<name>`. Read a file inside it at `skill://<name>/<path>`.

## Rules

- Project instructions win. `AGENTS.md`, `CLAUDE.md`, and the project's docs and rules override any skill. A skill that suggests a test style or a command the project forbids loses.
- Load in layers. Read the playbook first. Then read a router skill if the playbook names one. Then read only the leaf skills the current step needs. Open a skill's `references/` file only for the part you use. Never read a whole collection.
- Copy the playbook steps into the todo list. A step you skip stays in the list with a one-line `skip: <reason>`.
- Check access before the first B2C call. The tools are the B2C MCP (`config_inspect`, `logs_search`, `scapi_search`, `webdav_get`, and others) or the `b2c` CLI (`npx @salesforce/b2c-cli`). Prefer the MCP and fall back to the CLI. With neither, name the missing access and stop that line of work. To mount the MCP for this session, in omp run `o2ctl mcp mount b2c-dx-mcp -- npx -y @salesforce/b2c-dx-mcp@latest`; in Claude Code run `claude mcp add b2c-dx-mcp -- npx -y @salesforce/b2c-dx-mcp@latest`.
- The MCP tools `scapi_search`, `scapi_execute`, `cip_query`, and `site_archive_import` each need their skill read first: `skill://b2c-mcp-scapi`, `skill://b2c-mcp-cip`, `skill://b2c-mcp-site-import`.
- Name the target before a write: instance, site, and whether it is a sandbox, staging, or production. Reads and sandbox work proceed. Ask before a write on staging or production: code activation, a job run, a data import, replication, an eCDN rule change, a deletion, or a change to an Account Manager or SLAS client. Investigation does not authorize a fix.
- Verify on the real artifact: the gate commands of the project, the deployed endpoint, the log after the run, or the page in a browser. Say what you did not verify.

## Playbooks

Match the task to one playbook and read `playbooks/<name>.md`.

| Task | Playbook |
| --- | --- |
| Feature, fix, or refactor in a Storefront Next project | `storefront-next-change` |
| Storefront Next config, deploy, security, SEO, performance, or pre-launch audit | `storefront-next-release` |
| Server-side cartridge work: SFRA or classic controllers, ISML, hooks, jobs, services, Custom API | `cartridge-change` |
| A runtime error or wrong behavior on an instance, cause unknown | `instance-bug` |
| Deploy code, manage sandboxes, sites, files, MRT, eCDN, or replication | `deploy-and-instances` |
| Production incident, failed jobs or orders, checkout failures, slow or abused storefront | `production-incident` |
| Site archives, metadata, custom objects, users and roles, SLAS or Account Manager clients | `site-data-and-access` |
| Build or call SCAPI: Shopper, Admin, Custom API, SLAS auth | `scapi-integration` |
| Sales, traffic, or API analytics with CIP or the Metrics API | `analytics` |
| Agentic Commerce Search (ACS) onboarding and tests | `agentic-search` |
| Commerce App Package (CAP) authoring, validation, and submission | `commerce-app-package` |
| New to B2C, first setup, credentials, or wrong target | `setup-and-config` |

No playbook fits: read `catalog.md` in this folder, pick the one closest skill, and read it.
