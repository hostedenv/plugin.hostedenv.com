# Hostedenv — MCP scope

Plugin agents operate **only through MCP tools**. Do not use REST/curl as a
fallback for in-scope work.

## Endpoint

`POST https://hostedenv.com/api/mcp` (Streamable HTTP)

Auth: client OAuth / `mcp_auth`. Never put Bearer tokens in `mcp.json`.

Live catalog: https://hostedenv.com/mcp/docs/tools

## In scope

| Domain | Examples |
|--------|----------|
| Organizations | `list_organizations`, `create_organization`, … |
| Members & invitations | `list_members`, `create_invitation`, … |
| Teams | `list_teams`, `add_team_member`, … |
| Frames | `list_frames`, `create_frame`, `put_frame_file`, … (see **frames** skill) |

## Out of scope (for this plugin)

Account profile tools, roles/scopes, applications, environments, solutions,
standards, templates, MCP catalog, integrations, multipart logo upload,
webhooks, and chat streaming are **not** exposed on MCP today.

If the user asks for those, say they are outside the current MCP plugin scope —
do not invent REST workflows from these skills unless the user explicitly asks
to work outside the plugin.

## Agent default

1. Require a connected, authenticated Hostedenv MCP session.
2. Use MCP tools for orgs / members / teams / Frames.
3. For Frames product detail, load **`frames`** (`reference/mcp.md`).
