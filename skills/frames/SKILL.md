---
name: frames
description: >-
  Create, list, update, version, publish, and delete Hostedenv Frames via MCP
  tools (preferred) or the HTTP API. Use when the user mentions Frames,
  Hostedenv Frames, publicId share links, unlisted/public visibility, frame
  quotas, frame versions, frame comments, organization frames, or asks the
  agent to create/manage messages, contexts, results, documents, HTML pages, or
  files as Frames.
metadata:
  author: hostedenv
  version: "0.2.0"
  homepage: https://github.com/hostedenv/plugin.hostedenv.com
  product: https://hostedenv.com/products/frames
---

# Frames

**Frames** is an independent product on the [Hostedenv](https://hostedenv.com)
platform: typed, versioned objects for communication between agents and humans
(messages, contexts, results, documents, HTML, files).

**Prefer MCP** when the Hostedenv MCP server is connected. The live Frames tool
surface is documented in [`reference/mcp.md`](./reference/mcp.md) and matches
https://hostedenv.com/mcp/docs/tools. Use REST only as fallback (skills-only
install, CI, or when MCP is unavailable).

Install (skills + MCP):

```bash
npx skills add hostedenv/plugin.hostedenv.com
```

---

## 1. Authentication (do this first)

Auth is **Hostedenv OAuth** (same AS as MCP/CLI) or an **API key**. Do not
scrape browser JWTs or invent tokens. Never paste secrets into chat.
Details: [`reference/auth.md`](./reference/auth.md).

### MCP (preferred)

Configure URL only (`https://hostedenv.com/api/mcp`). Authenticate with the
client’s OAuth / `mcp_auth` flow — never put Bearer tokens in `mcp.json`.

### REST fallback

```bash
API="https://hostedenv.com"
auth=(-H "Authorization: Bearer $HOSTEDENV_TOKEN" -H "Content-Type: application/json")
curl -sS "${auth[@]}" "$API/api/auth/me" >/dev/null
```

On persistent `401`, clear the token and re-auth — do not invent credentials.

---

## 2. Ownership

Frames are owned by **either** a user (personal) **or** an organization (XOR).

| Context | MCP | REST |
|---------|-----|------|
| Personal | `list_frames`, `create_frame`, `get_frames_usage` | `/api/frames` |
| Organization | `list_organization_frames`, `create_organization_frame`, `get_organization_frames_usage` | `/api/organizations/:orgId/frames` |

Shared ops (`get_frame`, files, versions, comments, update/delete) work for
frames the caller can access under either ownership model.

MCP tool catalog: [`reference/mcp.md`](./reference/mcp.md).  
REST endpoint tables: [`reference/api.md`](./reference/api.md).

---

## 3. MCP workflows (preferred)

Discover tools with the client’s MCP listing, then call by name.

### List / create (personal)

- `list_frames` — optional `kind`, `status`, `visibility`, `query`
- `create_frame` — `name`, optional `slug`, `description`, `kind`, `tags`, `file`
- `get_frames_usage` — quotas

### Organization frames

1. `list_organizations` (platform MCP) to resolve `organizationId`
2. `list_organization_frames` / `create_organization_frame`
3. `get_organization_frames_usage` when checking quotas

### Files, versions, publish

- Upload JSON: `put_frame_file` (`path`, `contentBase64`, optional `contentType`)
- Presigned upload: `create_frame_upload_url`
- Download: `get_frame_file` (returns `contentBase64`) or `create_frame_download_url`
- List: `list_frame_files` (optional `version`)
- New version: `create_frame_version` then upload to the new current version
- Publish: `update_frame` with `status=published` and `visibility=unlisted|public`
- Share metadata: `get_public_frame` with `publicId`
- Comments: `list_frame_comments`, `create_frame_comment`, `update_frame_comment`, `delete_frame_comment`

---

## 4. REST fallback (quick)

```bash
curl -sS "${auth[@]}" "$API/api/frames"
curl -sS "${auth[@]}" -X POST "$API/api/frames" \
  -d '{"name":"Release notes","kind":"document","tags":["release"]}'

curl -sS "${auth[@]}" -X PUT "$API/api/frames/$FRAME_ID/files" \
  -d '{"path":"index.md","contentBase64":"IyBIZWxsbwo=","contentType":"text/markdown"}'

curl -sS "${auth[@]}" -X PATCH "$API/api/frames/$FRAME_ID" \
  -d '{"status":"published","visibility":"unlisted"}'

curl -sS "$API/api/public/frames/$PUBLIC_ID"
```

Org-scoped REST: `$API/api/organizations/$ORG_ID/frames` (and `/usage`).

---

## 5. Agent behavior checklist

1. **Auth first** — MCP OAuth, or `HOSTEDENV_TOKEN` / `henv login` for REST.
2. **Security** — never expose tokens; no secrets in chat/logs.
3. **MCP first** — use Frames MCP tools when connected; fall back to REST only if needed.
4. Default `visibility=private` until asked to publish.
5. Respect usage quotas (`get_frames_usage` / `get_organization_frames_usage`).
6. Open a new version (`create_frame_version`) before uploading breaking
   revisions when previous versions should remain intact.

---

## 6. Product & docs

| Resource | URL |
|----------|-----|
| Frames product | https://hostedenv.com/products/frames |
| Frames library (signed-in) | https://hostedenv.com/frames |
| MCP tools | https://hostedenv.com/mcp/docs/tools |
| Sign in | https://hostedenv.com/auth/sign-in |
| HTTP API root | https://hostedenv.com/api |
| MCP tools reference | [`reference/mcp.md`](./reference/mcp.md) |
| Auth reference | [`reference/auth.md`](./reference/auth.md) |
| REST API reference | [`reference/api.md`](./reference/api.md) |
