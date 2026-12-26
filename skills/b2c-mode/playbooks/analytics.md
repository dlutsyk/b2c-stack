### Analytics

**Bound every query. State the window and the source.**

Sales, merchandising, traffic, and API analytics with CIP or the Metrics API.

1. Read `skill://b2c-mcp-cip` (MCP) or `skill://b2c-cip` (CLI) for reports and SQL. Read `skill://b2c-mcp-cip` before the first `cip_query`.
2. For request volume, latency, error rate, and cache metrics, read `skill://b2c-metrics`. The Metrics API is in closed beta. If it answers 403 or 404, record an access gap and continue.
3. Fix the site, the UTC window, and the comparison window before you query. Bound the result size.
4. Check that a number answers the question that the user asked. Name what limits it, such as the time zone, a missing dimension, or sparse data.

**Reply:** the answer with the window and the source, the comparison, and the limits of the data.
