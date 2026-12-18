# Hostedenv — MCP vs REST

Both surfaces share the **same bearer identity** and business rules. MCP tools
call the same use cases as the REST API — they are not a separate backend.

## Current MCP scope

The public MCP server exposes **tools only** for:

| Domain | Examples |
|--------|----------|
| Organizations | `list_organizations`, `create_organization`, … |
| Members & invitations | `list_members`, `create_invitation`, … |
| Teams | `list_teams`, `add_team_member`, … |
| Frames | `list_frames`, `create_frame`, `put_frame_file`, … |

Full catalog: https://hostedenv.com/mcp/docs/tools

Account profile, roles/scopes, applications, environments, solutions,
standards, templates, MCP catalog, and integrations are **REST-only** until
promoted to MCP.

## Choose MCP when

- The agent runs inside an MCP-capable client (Cursor, Claude, Codex, etc.).
- The task is in the current scope: **organizations**, **members**, **teams**,
  or **Frames** (personal or organization).
- You want typed tools instead of hand-written HTTP.

**Endpoint:** `POST https://hostedenv.com/api/mcp` (Streamable HTTP; clients may
also use supported GET/DELETE flows).

Discover the live tool list from the connected MCP session before mutating.

## Choose REST when

- The operation is not in the MCP catalog (roles, apps, environments,
  integrations, multipart logo upload, webhooks, chat streaming, etc.).
- You are in CI, a one-off script, or the user supplied curl against
  `https://hostedenv.com/api/...`.
- MCP is not installed (skills-only install via `npx skills`).

**Base:** `https://hostedenv.com/api`  
**Errors:** RFC 9457 Problem Details (`application/problem+json`).

## Quick matrix

| Area | MCP | REST |
|------|-----|------|
| Organizations | `list_organizations`, … | `GET/POST /api/organizations`, … |
| Members / invitations | `list_members`, `create_invitation`, … | `/api/organizations/:orgId/members`, … |
| Teams | `list_teams`, `add_team_member`, … | `/api/organizations/:orgId/teams`, … |
| Frames (personal + org) | `list_frames`, `create_organization_frame`, file/version/comment tools | `/api/frames`, `/api/organizations/:orgId/frames`, … |
| Public frame share | `get_public_frame` | `GET /api/public/frames/:publicId` |
| Current user / account | — (not in MCP) | `GET/PATCH /api/auth/me` |
| Apps / environments / integrations | — (not in MCP) | matching REST routes |

## Agent default

1. If MCP is connected and the tool exists, **prefer MCP**.
2. For Frames workflows, load the **`frames`** skill (MCP-first, REST fallback).
3. Else use REST with `HOSTEDENV_TOKEN` / `henv login`, following
   https://hostedenv.com/docs/api
