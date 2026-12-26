### Cartridge change

**Understand the code that exists, then change it where it lives.**

Server-side B2C Commerce work in SFRA, SiteGenesis, or custom cartridges.

1. Map the code before you edit. Read `skill://b2c-project` for endpoints, middleware, and hooks from source. Look up a Script API class with `skill://b2c-docs`.
2. Read the skill for each part of the change, and only those: `skill://b2c-controllers`, `skill://b2c-isml`, `skill://b2c-forms`, `skill://b2c-hooks`, `skill://b2c-webservices`, `skill://b2c-custom-job-steps`, `skill://b2c-custom-objects`, `skill://b2c-metadata`, `skill://b2c-custom-caches`, `skill://b2c-logging`, `skill://b2c-page-designer`, `skill://b2c-business-manager-extensions`, `skill://b2c-localization`, `skill://b2c-querying-data`, `skill://b2c-ordering`, `skill://b2c-custom-api-development`.
3. Name the data shape and the files the change touches before you edit. Follow the cartridge's existing pattern.
4. If the code handles shopper data, authentication, payment, or a site import, read `skill://b2c-security` and check the change against it.
5. Deploy to a development instance with the **deploy-and-instances** playbook. Exercise the endpoint, then read the log for errors.
6. With no instance access, say that verification was static only.

**Reply:** what changed, how you exercised it on the instance, and what you did not verify.
