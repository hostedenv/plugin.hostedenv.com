---
name: frames
description: >-
  Create, list, update, version, publish, and delete Hostedenv Frames via MCP
  tools only. Use when the user mentions Frames, Hostedenv Frames, publicId
  share links, unlisted/public visibility, frame quotas, frame versions, frame
  comments, organization frames, or asks the agent to create/manage messages,
  contexts, results, documents, HTML pages, or files as Frames.
metadata:
  author: hostedenv
  version: "0.2.1"
  homepage: https://github.com/hostedenv/plugin.hostedenv.com
  product: https://hostedenv.com/products/frames
---

# Frames

**Frames** is an independent product on the [Hostedenv](https://hostedenv.com)
platform: typed, versioned objects for communication between agents and humans
(messages, contexts, results, documents, HTML, files).

**Agents use MCP only** for Frames. Do not call the HTTP API, invent curl
workflows, or fall back to REST. Tool catalog:
[`reference/mcp.md`](./reference/mcp.md) · live list:
https://hostedenv.com/mcp/docs/tools

Install the plugin (skills + MCP):

```bash
npx skills add hostedenv/plugin.hostedenv.com
```

---

## 1. Authentication (do this first)

Configure MCP URL only: `https://hostedenv.com/api/mcp`. Authenticate with the
client’s OAuth / `mcp_auth` flow. Never put Bearer tokens in `mcp.json`. Never
paste secrets into chat.

Details: [`reference/auth.md`](./reference/auth.md).

If MCP is not connected or auth fails, stop and ask the user to authenticate —
do not switch to REST.

---

## 2. Ownership

Frames are owned by **either** a user (personal) **or** an organization (XOR).

| Context | MCP tools |
|---------|-----------|
| Personal | `list_frames`, `create_frame`, `get_frames_usage` |
| Organization | `list_organization_frames`, `create_organization_frame`, `get_organization_frames_usage` |

Shared ops (`get_frame`, files, versions, comments, update/delete) work for
frames the caller can access under either ownership model.

Full catalog: [`reference/mcp.md`](./reference/mcp.md).

---

## 3. MCP workflows

Discover tools with the client’s MCP listing, then call by name.

### List / create (personal)

- `list_frames` — optional `kind`, `status`, `visibility`, `query`
- `create_frame` — `name`, optional `slug`, `description`, `kind`, `tags`, `file`
- `get_frames_usage` — quotas

### Organization frames

1. `list_organizations` to resolve `organizationId`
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

## 4. Agent behavior checklist

1. **MCP only** — never use REST/curl for Frames in this skill.
2. **Auth first** — OAuth via the MCP client; stop on `401` / missing connection.
3. **Security** — never expose tokens; no secrets in chat/logs.
4. Default `visibility=private` until asked to publish.
5. Respect usage quotas (`get_frames_usage` / `get_organization_frames_usage`).
6. Open a new version (`create_frame_version`) before uploading breaking
   revisions when previous versions should remain intact.

---

## 5. Product & docs

| Resource | URL |
|----------|-----|
| Frames product | https://hostedenv.com/products/frames |
| Frames library (signed-in) | https://hostedenv.com/frames |
| MCP tools | https://hostedenv.com/mcp/docs/tools |
| Sign in | https://hostedenv.com/auth/sign-in |
| MCP tools reference | [`reference/mcp.md`](./reference/mcp.md) |
| Auth reference | [`reference/auth.md`](./reference/auth.md) |
