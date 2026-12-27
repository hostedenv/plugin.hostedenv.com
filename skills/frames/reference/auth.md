# Frames — authentication reference

Frames uses **Hostedenv MCP OAuth** (same Authorization Server as the platform
MCP). Agents authenticate only via the MCP client — never with curl Bearer
headers from these skills.

## Fixed domain

| Purpose | URL |
|---------|-----|
| Product host | `https://hostedenv.com` |
| Frames public CDN | `https://public.hostedenv.com` |
| MCP endpoint | `https://hostedenv.com/api/mcp` |
| OAuth AS metadata | `https://hostedenv.com/.well-known/oauth-authorization-server` |
| OAuth protected-resource metadata (MCP) | `https://hostedenv.com/.well-known/oauth-protected-resource/api/mcp` |

Use this host for production Frames work. Only change the host if the user
explicitly asks for a local or staging environment.

---

## Agent auth

1. Ensure the Hostedenv MCP server is configured (URL only).
2. Run the client’s OAuth / `mcp_auth` flow.
3. Call Frames MCP tools — see [`mcp.md`](./mcp.md).

If MCP is unavailable, stop and ask the user to connect it. Do not switch to
REST from this skill.

---

## Security rules for agents (mandatory)

### Secrets hygiene

- Never print, quote, or paste tokens, refresh tokens, passwords, or API keys
  into chat, screenshots, commits, or logs.
- Never put Bearer tokens in `mcp.json`.

### Failure handling

- On auth failure / `401`, re-auth via the MCP client.
- If the user declines auth, stop — do not invent credentials.
