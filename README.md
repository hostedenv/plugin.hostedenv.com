# plugin.hostedenv.com

Official **Hostedenv** multi-client agent plugin: MCP for the control plane,
platform and product **skills**, and installs for Cursor, Claude Code, Codex,
and the open [skills](https://skills.sh/) CLI.

- **Platform:** https://hostedenv.com
- **MCP:** https://hostedenv.com/api/mcp
- **Package:** `hostedenv/plugin.hostedenv.com`

## Install matrix

| Surface | Skills | MCP | How to install |
|---------|--------|-----|----------------|
| **Cursor** | yes | yes | Clone this repo and enable the plugin from `.cursor-plugin/` (or copy/symlink into `~/.cursor/plugins/local/hostedenv/`). Authenticate MCP via OAuth when prompted. Marketplace listing is a follow-up. |
| **Claude Code** | yes | yes | Point Claude Code at this directory (`.claude-plugin/plugin.json`). OAuth on first MCP use. Marketplace listing is a follow-up. |
| **Codex** | yes | yes | Install from this repo via `.codex-plugin/plugin.json` (see Codex plugin docs). Marketplace listing is a follow-up. |
| **npx skills** | yes | no | `npx skills add hostedenv/plugin.hostedenv.com` — skills only; add MCP separately if needed. |
| **MCP only** | no | yes | Merge root [`mcp.json`](./mcp.json) into your client MCP config. URL only — authenticate via client OAuth. |

### npx skills (quick)

```bash
npx skills add hostedenv/plugin.hostedenv.com
npx skills add hostedenv/plugin.hostedenv.com --list
npx skills add hostedenv/plugin.hostedenv.com --all
npx skills update
```

### MCP snippet (any client)

From [`mcp.json`](./mcp.json):

```json
{
  "mcpServers": {
    "hostedenv": {
      "type": "http",
      "url": "https://hostedenv.com/api/mcp"
    }
  }
}
```

Do **not** put API keys or Bearer headers in committed config. Auth:
https://hostedenv.com/mcp/docs/authentication · Connect:
https://hostedenv.com/mcp/docs/connect

### Local Cursor (dev)

```bash
git clone https://github.com/hostedenv/plugin.hostedenv.com.git
mkdir -p ~/.cursor/plugins/local
ln -s "$(pwd)/plugin.hostedenv.com" ~/.cursor/plugins/local/hostedenv
```

Then reload Cursor and authenticate the Hostedenv MCP server.

## Skill catalog

| Skill | Description |
|-------|-------------|
| [`hostedenv`](./skills/hostedenv/) | Platform MCP auth; scope = orgs, members, teams, frames |
| [`frames`](./skills/frames/) | **Frames** — MCP only (personal + org) |

## Repository layout

```text
.cursor-plugin/plugin.json
.claude-plugin/plugin.json
.codex-plugin/plugin.json
mcp.json
assets/logo.png
skills/
  hostedenv/
    SKILL.md
    reference/   # auth, mcp-scope
  frames/
    SKILL.md
    reference/   # mcp tools, auth
AGENTS.md
```

## MCP scope (current)

Organizations · members/invitations · teams · frames (full service).  
**Plugin agents are MCP-only** — no REST fallback in skills.  
Catalog: https://hostedenv.com/mcp/docs/tools

Authoring rules: [AGENTS.md](./AGENTS.md).

## Related

- MCP product: https://hostedenv.com/products/mcp
- MCP docs: https://hostedenv.com/mcp/docs
- Frames: https://hostedenv.com/products/frames
- Frames public CDN: https://public.hostedenv.com
- CLI: https://hostedenv.com/cli

## Marketplace (follow-up)

Cursor, Claude, and Codex marketplace IDs are **not** invented here. After each
submission is approved, document the one-liner install (`/add-plugin`, etc.) in
this README.

## License

[MIT](./LICENSE)
