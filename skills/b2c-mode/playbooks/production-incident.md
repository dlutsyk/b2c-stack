### Production incident

**Read-only until the user says otherwise. Investigation does not authorize remediation.**

Error spikes, failed or late jobs, failed orders, checkout or payment failures, failing external services, slow pages or APIs, and bot or abuse traffic.

1. Read `skill://b2c-production-triage`. Its symptom table names the runbook.
2. Read only the runbook that matches: `skill://b2c-job-health`, `skill://b2c-checkout-triage`, `skill://b2c-order-failure-triage`, `skill://b2c-integration-triage`, `skill://b2c-performance-triage`, `skill://b2c-edge-traffic-triage`. Read `skill://b2c-mcp-scapi` before the first `scapi_search` or `scapi_execute`.
3. Fix the instance, site, and a fixed UTC window first. Ask the user for a missing site, window, or symptom. Do not invent them.
4. Check each evidence source when you first use it. If a source is refused, record an access gap. Never write "no errors" for a source you could not read.
5. Do not rerun a job, change a rule, or roll back code. Propose the action and wait for the user.
6. Hand off with `skill://b2c-production-triage/references/escalation.md` when the incident needs a team or a Support case.

**Reply:** impact, evidence with the window and source, access gaps, and the proposed next action with its owner.
