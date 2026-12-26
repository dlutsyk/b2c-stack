### SCAPI integration

**Read the contract from the docs, not from memory.**

Code or tools that call SCAPI: Shopper APIs, Admin APIs, Custom APIs, and SLAS authentication.

1. Pick the API family and read its skill: `skill://b2c-scapi-shopper` (headless storefronts), `skill://b2c-scapi-admin` (backend sync with ERP, OMS, or WMS), `skill://b2c-custom-api-development` (new endpoints), `skill://b2c-slas-auth-patterns` (login, sessions, passkeys).
2. Run one real request and check the status code and the response shape against the documented contract.

**Reply:** the endpoints used, the real request result, and any scope or permission gap.
