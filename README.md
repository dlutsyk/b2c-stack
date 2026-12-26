# b2c-stack

An omp and Claude Code plugin that gives the agent the Salesforce B2C Commerce and Storefront Next skills without loading them into the session context.

## How it works

- Every skill sets `disable-model-invocation: true`. omp lists no skill description in the system prompt. The 100 upstream descriptions would otherwise cost 53,528 characters in every session (measured on the vendored copy).
- The extension in `omp/index.mjs` adds one short instruction (`omp/routing.md`, 866 characters) to the main agent. It says: for B2C work, read `skill://b2c-mode`.
- `skills/b2c-mode` is the router. It holds the rules and a table of 12 playbooks in `playbooks/`. Each playbook is a short list of steps that names the skills to read, in order.
- The agent reads a skill by URL (`skill://<name>`, `skill://<name>/references/<file>.md`) only when a step needs it.
- `skills/b2c-mode/catalog.md` lists every skill with a one-line summary. It is the fallback when no playbook fits.
- In Claude Code, the hook in `hooks/hooks.json` does the same job as the omp extension. At session start it prints the skills directory and `claude/routing.md`. Claude Code has no `skill://` URLs, so the routing text maps `skill://<name>` to `<skills dir>/<name>/SKILL.md` for the Read tool.

## Why skills stay out of the context

omp puts the description of every skill into the system prompt, in every session. With `disable-model-invocation: true` it skips them, so the context holds only the 866-character routing instruction. The skill text enters the context only when the agent reads `skill://<name>`.

Benefits:

- A session with no B2C work pays almost nothing, instead of 53,528 characters.
- A B2C session loads only the skills that its playbook names, so the context stays small and focused.
- The model has less irrelevant text, so it picks the correct skill more reliably.

## Contents

- 100 skills from [SalesforceCommerceCloud/b2c-developer-tooling](https://github.com/SalesforceCommerceCloud/b2c-developer-tooling), pinned in `.upstream-sha`: `b2c`, `b2c-cli`, `b2c-ops`, `b2c-agentic`, `storefront-next`, the MCP skills (`b2c-mcp-*`), and `cap-dev`.
- Not included: `storefront-next-figma`, `figma-to-sfnext-pagedesigner` (they need the Figma MCP), `b2c-python-sdk`, `b2c-experimental`.
- The skills are flat: `skill://b2c-job-health`, not `skill://b2c-ops/b2c-job-health`. The sync script rewrites the upstream collection-qualified references to match.

## Install in omp

```
omp plugin marketplace add dlutsyk/b2c-stack
omp plugin install b2c-stack@b2c-stack
```

Start a new session. To run a local clone instead, use `omp plugin link /path/to/b2c-stack`. Remove one of the two before you add the other, because both have the package name `b2c-stack`.

The skills use the B2C MCP or the `b2c` CLI. To mount the MCP for one session:

```
o2ctl mcp mount b2c-dx-mcp -- npx -y @salesforce/b2c-dx-mcp@latest
```

Do not install the upstream `b2c` plugins next to this one. They load every description into the context, and the skill names collide.

## Install in Claude Code

```
/plugin marketplace add dlutsyk/b2c-stack
/plugin install b2c-stack@b2c-stack
```

Start a new session. To mount the MCP, run `claude mcp add b2c-dx-mcp -- npx -y @salesforce/b2c-dx-mcp@latest`.

Each skill sets `disable-model-invocation: true`, so Claude Code lists no skill description. You can still start the router with `/b2c-stack:b2c-mode`.

## Update from upstream

```
git clone --depth 1 https://github.com/SalesforceCommerceCloud/b2c-developer-tooling /tmp/b2c-up
node scripts/sync-upstream.mjs /tmp/b2c-up
node scripts/check.mjs
```

The sync script replaces every vendored skill, so do not edit them by hand. Put your own guidance in `skills/b2c-mode`. A new upstream skill appears in `catalog.md` at once. Add it to a playbook if a step needs it.

## Check

```
node scripts/check.mjs
```

It checks the frontmatter of every skill, that every `skill://` reference resolves, that the playbook table matches the files, and that the catalog lists every skill.

## License

Apache-2.0. See `LICENSE` and `NOTICE.md`.
