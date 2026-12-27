---
name: hostedenv
description: >-
  Authenticate to Hostedenv MCP (OAuth / mcp_auth) and operate organizations,
  members, teams, and Frames via MCP tools only. Use when the user mentions
  Hostedenv, hostedenv.com, control plane, organizations, members, teams,
  Hostedenv MCP, or /api/mcp. For Frames product workflows, switch to the
  frames skill.
metadata:
  author: hostedenv
  version: "0.2.2"
  homepage: https://github.com/hostedenv/plugin.hostedenv.com
  platform: https://hostedenv.com
---

# Hostedenv (platform)

[Hostedenv](https://hostedenv.com) is the control plane and product host. **This
skill is platform-wide** — MCP auth and orientation.

**Agents use MCP only.** Do not call the HTTP API or invent curl workflows for
in-scope work. Scope today: organizations, members, teams, Frames. Details:
[`reference/mcp-scope.md`](./reference/mcp-scope.md).

**Frames** product flows: use the **`frames`** skill (also MCP-only).

Install the full plugin (skills + MCP config):

```bash
npx skills add hostedenv/plugin.hostedenv.com
```

---

## 1. Authentication (do this first)

Configure MCP URL only (`https://hostedenv.com/api/mcp`). Run the client’s
OAuth / `mcp_auth` flow — **never** put Bearer tokens in `mcp.json`.

Details: [`reference/auth.md`](./reference/auth.md).

If the MCP server is missing or auth fails, stop and ask the user to connect /
authenticate — do not fall back to REST.

---

## 2. MCP operations

| Domain | Start with |
|--------|------------|
| Organizations | `list_organizations`, `get_organization`, … |
| Members / invitations | `list_members`, `create_invitation`, … |
| Teams | `list_teams`, `add_team_member`, … |
| Frames | **`frames`** skill + Frames MCP tools |

Discover tools with the client’s MCP listing before mutations. Catalog:
https://hostedenv.com/mcp/docs/tools

Domains outside this catalog are **out of scope for this plugin** until
promoted to MCP — do not improvise REST for them unless the user explicitly
asks for HTTP outside the plugin skills.

---

## 3. Quick checks (MCP)

1. Confirm the Hostedenv MCP server is connected and authenticated.
2. Call `list_organizations`.
3. For Frames, load **`frames`** and use Frames tools only.

---

## 4. Agent behavior checklist

1. **MCP only** for plugin workflows — no REST/curl fallback.
2. **Auth first** — OAuth via MCP client; stop on `401` / disconnected server.
3. **Security** — never expose tokens, refresh tokens, or API keys in chat,
   commits, or logs. See [`reference/auth.md`](./reference/auth.md).
4. **Frames** — defer to the **`frames`** skill.
5. **Public host** — use `https://hostedenv.com` unless the user explicitly
   requests local/dev (`http://localhost:3000`).

---

## 5. Docs

| Resource | URL |
|----------|-----|
| Platform | https://hostedenv.com |
| MCP docs | https://hostedenv.com/mcp/docs |
| MCP tools | https://hostedenv.com/mcp/docs/tools |
| CLI | https://hostedenv.com/cli |
| Frames product | https://hostedenv.com/products/frames |
| Frames public CDN | https://public.hostedenv.com |
| Auth reference | [`reference/auth.md`](./reference/auth.md) |
| MCP scope | [`reference/mcp-scope.md`](./reference/mcp-scope.md) |
| Frames skill | [`../frames/SKILL.md`](../frames/SKILL.md) |
