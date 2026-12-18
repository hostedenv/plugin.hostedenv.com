# Hostedenv — MCP vs REST

Both surfaces share the **same bearer identity** and business rules. MCP tools
call the same use cases as the REST control plane — they are not a separate API.

## Choose MCP when

- The agent runs inside an MCP-capable client (Cursor, Claude, Codex, etc.).
- The task is **control-plane** work: organizations, members, teams, roles,
  applications, environments, events, solutions, standards, templates, MCP
  catalog entries, integrations.
- You want typed tools (`list_organizations`, `create_application`, …) instead
  of hand-written HTTP.

**Endpoint:** `POST https://hostedenv.com/api/mcp` (Streamable HTTP; clients may
also use supported GET/DELETE flows).

Discover the live tool list from the connected MCP session. Platform reference:
https://hostedenv.com/mcp/docs/tools

## Choose REST when

- The user is working with **Frames** (personal `/api/frames` — use the **`frames`** skill).
- The operation is not exposed as an MCP tool (multipart uploads, product-only
  routes, public share URLs, webhooks, etc.).
- You are in CI, a one-off script, or the user supplied curl against
  `https://hostedenv.com/api/...`.
- MCP is not installed (skills-only install via `npx skills`).

**Base:** `https://hostedenv.com/api`  
**Errors:** RFC 9457 Problem Details (`application/problem+json`).

## Quick matrix

| Area | MCP | REST |
|------|-----|------|
| Current user profile | `get_current_user` | `GET /api/auth/me` |
| Organizations | `list_organizations`, … | `GET/POST /api/organizations`, … |
| Applications / environments | tool families | `/api/organizations/:orgId/...` routes |
| Integrations (GitHub, Slack, …) | integration tools | matching REST routes |
| **Frames** (personal) | not available today | `/api/frames` — **frames skill** |
| Public frame share | — | `GET /api/public/frames/:publicId` (no auth) |

## Agent default

1. If the task mentions **Frames**, load **`frames`** and use REST.
2. Else if MCP is connected and the tool exists, use MCP.
3. Else use REST with `HOSTEDENV_TOKEN` / `henv login`, following
   https://hostedenv.com/docs/api
