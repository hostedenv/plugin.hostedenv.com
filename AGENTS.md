# Authoring the Hostedenv agent plugin

This repository is the **public Hostedenv multi-client plugin** package:
skills, root `mcp.json`, and client manifests for Cursor (`.cursor-plugin`),
Claude Code (`.claude-plugin`), and Codex (`.codex-plugin`), plus installs via
`npx skills`.

## Install (for users)

```bash
npx skills add hostedenv/plugin.hostedenv.com
```

See [README.md](./README.md) for the full Cursor / Claude / Codex / MCP matrix.

## Layout

```text
.cursor-plugin/plugin.json
.claude-plugin/plugin.json
.codex-plugin/plugin.json
mcp.json
assets/logo.png
skills/<skill-name>/SKILL.md
skills/<skill-name>/reference/
```

## Public catalog rules

- No secrets, tokens, internal URLs, or private infra in committed files.
- Do not name internal vendors (identity, database, hosting) in skill copy.
- **`mcp.json` is URL-only** — no `headers`, env secrets, or API keys.
- Document production API at **`https://hostedenv.com/api`** and MCP at
  **`https://hostedenv.com/api/mcp`** unless a skill explicitly covers local/dev.
- Prefer product docs: [hostedenv.com/cli](https://hostedenv.com/cli),
  [hostedenv.com/mcp/docs](https://hostedenv.com/mcp/docs),
  [hostedenv.com/products/frames](https://hostedenv.com/products/frames).
- Auth: Hostedenv OAuth via well-known AS + MCP protected-resource metadata;
  browser `/auth/sign-in` / `/auth/sign-up`; API keys and `henv login` for
  agents. Never invent tokens or paste secrets in examples.
- Skills that handle auth must include an **agent security** section.
- **Product skills** (e.g. `frames`) state they are independent products on the
  platform, not generic admin.
- **Platform skill** (`hostedenv`) covers MCP auth and scope; defer Frames
  workflows to `frames`.
- Keep MCP scope accurate: today **organizations, members, teams, frames** only.
- Plugin skills are **MCP-only** for agent workflows — no REST/curl fallback.
  Document real Frames tools in `skills/frames/reference/mcp.md`.

## Manifest rules

- Required: `name` (`hostedenv`, lowercase kebab-case).
- All paths **relative** to repo root; no `..` or absolute paths.
- Keep `version` in sync across the three `plugin.json` files when releasing.
- Point all clients at `"skills": "./skills/"` and `"mcpServers": "./mcp.json"`.
- Skills require YAML frontmatter: `name`, `description` (optional `metadata`).
- Prefer numbered top-level sections in `SKILL.md`; put tables in `reference/`.

## Changing MCP or skills

1. Update `mcp.json` only when the public MCP URL or server key changes.
2. When hostedenv.com MCP tool scope changes, update `hostedenv` + `frames`
   skills and `reference/mcp-scope.md` / `frames/reference/mcp.md` in the
   same change.
3. Add product skills under `skills/<name>/`; use `hostedenv` for cross-cutting auth.
4. Parse all `plugin.json` + `mcp.json` before release.
5. Do not add marketplace IDs until submissions are approved.

## License

MIT — see [LICENSE](./LICENSE).
