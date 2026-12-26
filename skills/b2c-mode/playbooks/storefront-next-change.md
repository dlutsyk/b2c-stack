### Storefront Next change

**Project instructions first. Skills fill the gaps.**

A feature, fix, or refactor inside a Storefront Next project: routes, components, loaders, actions, extensions.

1. Read the project's `AGENTS.md` and the `docs/README-*.md` file for the area. They win over any skill.
2. Read `skill://sfnext-overview` once. Its table names the skill for each area.
3. Read the area skill for each part of the change, and only those: `skill://sfnext-routing`, `skill://sfnext-data-fetching`, `skill://sfnext-scapi`, `skill://sfnext-components`, `skill://sfnext-state-management`, `skill://sfnext-revalidation`, `skill://sfnext-page-designer`, `skill://sfnext-extensions`, `skill://sfnext-i18n`, `skill://sfnext-theming`, `skill://sfnext-authentication`, `skill://sfnext-analytics-consent`, `skill://sfnext-commerce-features`, `skill://sfnext-hybrid-storefronts`. Add `skill://sfnext-accessibility` or `skill://sfnext-performance` when the change affects them.
4. Name the data shape and the files the change touches before you edit. Reuse the existing components, hooks, and `@/lib` helpers.
5. Edit. Add the locale strings and tests that the project's test rules ask for. `skill://sfnext-testing` is guidance only, and the project's test rules override it.
6. Read `skill://sfnext-quality-gates`. Run the gate commands from the project's `package.json`, and fix what they report.
7. For a UI change, open the page in a browser and exercise the change. If you cannot, say so.

**Reply:** what changed and why, the gates you ran with their results, and what you did not verify.
