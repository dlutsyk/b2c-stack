### Instance bug

**Evidence before a fix. A log line or a variable value names the cause.**

A runtime error or wrong behavior on a B2C instance, with an unknown cause. For a production incident with business impact, use the **production-incident** playbook instead.

1. Resolve the target: instance, site, and a fixed UTC time window. If the target or credentials are unclear, read `skill://b2c-mcp-config` (MCP) or `skill://b2c-config` (CLI).
2. Reproduce the failure, or take the reported window. Read `skill://b2c-mcp-logs` (MCP) or `skill://b2c-logs` (CLI). Find the first error, then trace the request by its request ID.
3. If the logs do not show the cause, debug on a sandbox with `skill://b2c-mcp-debugger` (MCP) or `skill://b2c-debug` (CLI). A breakpoint pauses requests, so never set one on production.
4. Write the cause down with the log line or the variable value that proves it. Fix it at the cause. Use the **cartridge-change** playbook for the edit.
5. Deploy the fix, run the same reproduction, and confirm that the error no longer appears in the log.

**Reply:** the cause with its evidence, the fix, and the reproduction result after the fix.
