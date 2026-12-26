### SCAPI integration

**Read the contract from the schema, not from memory.**

Code or tools that call SCAPI: Shopper APIs, Admin APIs, Custom APIs, and SLAS authentication.

1. Pick the API family and read its skill: `skill://b2c-scapi-shopper` (headless storefronts), `skill://b2c-scapi-admin` (backend sync with ERP, OMS, or WMS), `skill://b2c-custom-api-development` (new endpoints), `skill://b2c-slas-auth-patterns` (login, sessions, passkeys).
2. Read the OpenAPI contract with `skill://b2c-scapi-schemas`. For a Custom API on an instance, check that it is registered with `skill://b2c-scapi-custom`.
3. For calls from the MCP, read `skill://b2c-mcp-scapi` before `scapi_search` or `scapi_execute`. Run a write only after you state the target.
4. In a Storefront Next project, wire the client with `skill://sfnext-scapi`.
5. Run one real request and check the status code and the response shape against the schema.

**Reply:** the endpoints used, the real request result, and any scope or permission gap.
