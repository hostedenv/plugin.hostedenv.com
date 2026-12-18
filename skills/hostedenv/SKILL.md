---
name: hostedenv
description: >-
  Authenticate to Hostedenv (OAuth, API keys, henv login) and choose between
  MCP tools and the public HTTP API. Use when the user mentions Hostedenv,
  hostedenv.com, HOSTEDENV_TOKEN, henv login, control plane, organizations,
  environments, applications, Hostedenv MCP, or /api/mcp — before platform admin
  work. For Frames objects, switch to the frames skill.
metadata:
  author: hostedenv
  version: "0.1.0"
  homepage: https://github.com/hostedenv/plugin.hostedenv.com
  platform: https://hostedenv.com
---

# Hostedenv (platform)

[Hostedenv](https://hostedenv.com) is the control plane for organizations,
applications, environments, solutions, standards, integrations, and related
platform APIs. **This skill is platform-wide** — not a single product surface.

**Frames** is a separate product on the same platform. Use the **`frames`**
skill for personal Frames (`/api/frames`). MCP today covers the control plane,
not Frames — see [`reference/mcp-vs-rest.md`](./reference/mcp-vs-rest.md).

Install the full plugin (skills + MCP config):

```bash
npx skills add hostedenv/plugin.hostedenv.com
```

---

## 1. Authentication (do this first)

Hostedenv uses one identity layer for MCP, REST, and the CLI. Details:
[`reference/auth.md`](./reference/auth.md).

```bash
API="https://hostedenv.com"
```

### Agent recipe

1. **Interactive IDE clients (Cursor, Claude, Codex with plugin):** configure MCP
   URL only (`https://hostedenv.com/api/mcp`). Run the client’s OAuth /
   `mcp_auth` flow — **never** put Bearer tokens in `mcp.json`.
2. **Scripts / skills / curl:** if `HOSTEDENV_TOKEN` is set and
   `GET $API/api/auth/me` succeeds, reuse it.
3. Otherwise ask the user to run `henv login` or create an API key in account
   settings, then set `HOSTEDENV_TOKEN` (never echo the value).
4. REST calls use Bearer:

```bash
auth=(-H "Authorization: Bearer $HOSTEDENV_TOKEN" -H "Content-Type: application/json")
curl -sS "${auth[@]}" "$API/api/auth/me"
```

5. On persistent `401`, stop and re-auth — do not invent credentials.

---

## 2. MCP vs REST

| Prefer | When |
|--------|------|
| **MCP** (`https://hostedenv.com/api/mcp`) | IDE agents listing/invoking control-plane tools (orgs, apps, envs, members, integrations, catalog, etc.) |
| **REST** (`https://hostedenv.com/api`) | Frames, bespoke payloads, endpoints without MCP tools, CI scripts, or when the user already has curl examples |

Decision tree and scope tables: [`reference/mcp-vs-rest.md`](./reference/mcp-vs-rest.md).

After MCP is connected, discover tools with the client’s MCP listing flow before
calling platform mutations.

---

## 3. Quick platform checks (REST)

```bash
curl -sS "${auth[@]}" "$API/api/auth/me"
curl -sS "${auth[@]}" "$API/api/organizations"
```

MCP equivalents include `get_current_user` and `list_organizations` when the
MCP session is authenticated.

---

## 4. Agent behavior checklist

1. **Auth first** — OAuth via MCP client, or `HOSTEDENV_TOKEN` / `henv login` for REST.
2. **Security** — never expose tokens, refresh tokens, or API keys in chat,
   commits, or logs. See [`reference/auth.md`](./reference/auth.md).
3. **Right surface** — control plane via MCP; Frames via **`frames`** skill + REST.
4. **Public host** — use `https://hostedenv.com` unless the user explicitly
   requests local/dev (`http://localhost:3000`).
5. **Errors** — REST returns RFC 9457 Problem Details; treat `401` as re-auth.

---

## 5. Docs

| Resource | URL |
|----------|-----|
| Platform | https://hostedenv.com |
| HTTP API | https://hostedenv.com/api |
| MCP docs | https://hostedenv.com/mcp/docs |
| CLI | https://hostedenv.com/cli |
| Frames product | https://hostedenv.com/products/frames |
| Auth reference | [`reference/auth.md`](./reference/auth.md) |
| MCP vs REST | [`reference/mcp-vs-rest.md`](./reference/mcp-vs-rest.md) |
| Frames skill | [`../frames/SKILL.md`](../frames/SKILL.md) |
