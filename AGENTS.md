# Authoring Hostedenv agent skills

This repository is the **public Hostedenv agent plugin** package (skills today;
MCP / multi-client manifests next) for `npx skills` and compatible agents.

## Install (for users)

```bash
npx skills add hostedenv/plugin.hostedenv.com
```

## Layout

```text
skills/<skill-name>/SKILL.md
skills/<skill-name>/reference/
```

Each skill needs YAML frontmatter (`name`, `description`) and a clear body that
agents can follow. Keep `reference/` for API tables and longer details.

Prefer numbered top-level sections in `SKILL.md` (auth → model → workflows →
behavior → links). Put OAuth and endpoint tables in `reference/`.

## Public catalog rules

- No secrets, tokens, internal URLs, or private infra details.
- Do not link or name private Hostedenv repositories.
- Document the public Hostedenv HTTP API at **`https://hostedenv.com/api`**
  (fixed production host unless the skill explicitly covers local/dev).
- Prefer product docs: [hostedenv.com/cli](https://hostedenv.com/cli),
  [hostedenv.com/products/frames](https://hostedenv.com/products/frames),
  [hostedenv.com/frames](https://hostedenv.com/frames).
- Auth for interactive agents/skills/MCP: **Hostedenv OAuth** via
  `/.well-known/oauth-authorization-server` and
  `/.well-known/oauth-protected-resource` (MCP), plus browser
  `/auth/sign-in` / `/auth/sign-up`. Prefer `HOSTEDENV_TOKEN` (API key) or
  `henv login` for agents — never invent tokens or paste secrets in examples.
  Do not name internal vendors (identity provider, database, host) in skill copy.
- Skills that handle auth must include an explicit **agent security** section:
  no leaking tokens/refresh tokens/passwords to chat or logs; prefer hosted
  OAuth / API keys over pasted secrets.
- Product skills (e.g. `frames`) should state that they are **independent
  products on the Hostedenv platform**, not a generic platform admin skill.
