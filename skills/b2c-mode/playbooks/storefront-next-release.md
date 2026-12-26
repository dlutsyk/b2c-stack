### Storefront Next release

**Name the target before anything leaves the machine.**

Project setup, configuration, build and deploy, security headers, SEO, performance, and the pre-launch audit of a Storefront Next storefront.

1. Read the project's `AGENTS.md` and `docs/README-*.md`.
2. Read the skill for the job, and only that one: `skill://sfnext-project-setup`, `skill://sfnext-configuration`, `skill://sfnext-deployment`, `skill://sfnext-security`, `skill://sfnext-seo`, `skill://sfnext-performance`, `skill://sfnext-site-audit`, `skill://sfnext-accessibility`.
3. For Managed Runtime projects, environments, variables, or logs, read `skill://b2c-mrt`. To move a storefront between instances, read `skill://b2c-storefronts`.
4. Before a deploy, read `skill://sfnext-quality-gates` and run the gates. Do not deploy on a red gate.
5. Name the target Managed Runtime environment. Ask before a push to a shared environment (staging or production).
6. After a deploy, request the deployed URL and read the Managed Runtime logs. For a pre-launch review, run the audit that `skill://sfnext-site-audit` describes.

**Reply:** the target, what was built or deployed, and the evidence from the deployed URL or logs.
