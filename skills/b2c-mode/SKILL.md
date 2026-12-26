---
name: b2c-mode
description: Router for Salesforce B2C Commerce work. Matches a task to one playbook and names the few skills to read. Use for /b2c-mode or when the session routing says so.
disable-model-invocation: true
---

# B2C mode

Every skill of this plugin sets `disable-model-invocation: true`, so no skill description is in the session context. To use a skill, read `skill://<name>`. Read a file inside it at `skill://<name>/<path>`.

## Rules

- Project instructions win. `AGENTS.md`, `CLAUDE.md`, and the project's docs and rules override any skill. A skill that suggests a test style or a command the project forbids loses.
- Load in layers. Read the playbook first. Then read only the leaf skills the current step needs. Open a skill's `references/` file only for the part you use. Never read a whole collection.
- Copy the playbook steps into the todo list. A step you skip stays in the list with a one-line `skip: <reason>`.
- Name the target before a write: instance, site, and whether it is a sandbox, staging, or production. Reads and sandbox work proceed. Ask before a write on staging or production. Investigation does not authorize a fix.
- Verify on the real artifact: the gate commands of the project, the deployed endpoint, the log after the run, or the page in a browser. Say what you did not verify.

## Playbooks

Match the task to one playbook and read `playbooks/<name>.md`.

| Task | Playbook |
| --- | --- |
| Server-side cartridge work: SFRA or classic controllers, ISML, hooks, jobs, services, Custom API | `cartridge-change` |
| Build or call SCAPI: Shopper, Admin, Custom API, SLAS auth | `scapi-integration` |

No playbook fits: read `catalog.md` in this folder, pick the one closest skill, and read it.
