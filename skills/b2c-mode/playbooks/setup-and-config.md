### Setup and config

**Fix the target first. A wrong target makes every later result wrong.**

A first setup, credentials, wrong target, or missing access, for the `b2c` CLI, the B2C MCP, or a sandbox.

1. New to B2C Commerce: read `skill://b2c-onboarding`.
2. Credentials, instances, and defaults: read `skill://b2c-config` (CLI) or `skill://b2c-mcp-config` (MCP). Inspect the configuration with masked output. Never print a secret.
3. MCP tool choice or a missing tool: read `skill://b2c-mcp-server`.
4. A full sandbox or realm setup: read `skill://b2c-setup`. A new Storefront Next project: read `skill://sfnext-project-setup`.
5. Confirm with `config_inspect` (MCP) or `b2c setup inspect` (CLI) that the resolved target is the one the user means.

**Reply:** the resolved target, what you configured, and the access that is still missing.
