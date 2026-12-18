# Frames — MCP tools

Source of truth for live names and schemas: the connected MCP session’s
`tools/list`, and https://hostedenv.com/mcp/docs/tools

**Endpoint:** `POST https://hostedenv.com/api/mcp` (Streamable HTTP)  
**Auth:** client OAuth / `mcp_auth` (no Bearer in `mcp.json`)

Agents must use these tools only — no REST/curl for Frames.

## Types

| Field | Values |
|-------|--------|
| `kind` | `message` \| `context` \| `result` \| `document` \| `file` \| `html` |
| `status` | `draft` \| `published` \| `archived` |
| `visibility` | `private` \| `unlisted` \| `public` |

Ownership is **XOR**: personal (`ownerUserId`) or organization (`organizationId`).

## Personal

| Tool | Purpose |
|------|---------|
| `list_frames` | List personal frames (optional `kind`, `status`, `visibility`, `query`) |
| `get_frames_usage` | Personal quotas |
| `create_frame` | Create personal frame (optional initial `file`) |

## Organization

| Tool | Purpose |
|------|---------|
| `list_organization_frames` | List org frames |
| `create_organization_frame` | Create org frame |
| `get_organization_frames_usage` | Org quotas |

Requires `organizationId` and `frames:*` scopes on the org.

## Shared frame ops (personal or org-owned)

| Tool | Purpose |
|------|---------|
| `get_frame` | Get frame metadata |
| `update_frame` | Update metadata / publish |
| `delete_frame` | Delete frame and objects |
| `list_frame_versions` | List versions |
| `create_frame_version` | Open next version |
| `list_frame_files` | List files (optional `version`) |
| `put_frame_file` | Upload JSON (`path`, `contentBase64`, optional `contentType`) |
| `create_frame_upload_url` | Presigned PUT URL |
| `get_frame_file` | Download as `{ path, contentType, contentLength, etag, contentBase64 }` |
| `create_frame_download_url` | Presigned GET URL |
| `delete_frame_file` | Delete file from current version |
| `list_frame_comments` | List comments |
| `create_frame_comment` | Create comment |
| `update_frame_comment` | Update comment |
| `delete_frame_comment` | Delete comment |
| `get_public_frame` | Public/unlisted metadata by `publicId` |

## Typical workflows

1. **Create + upload (personal):** `create_frame` → `put_frame_file` → `list_frame_files`
2. **Publish share link:** `update_frame` with `status=published`, `visibility=unlisted` → share `publicId` / `get_public_frame`
3. **Org frame:** `list_organizations` → `create_organization_frame` → file tools
4. **New version:** `create_frame_version` → `put_frame_file` on the new current version

## Notes

- File bodies over MCP use **base64** (`contentBase64` in / out).
- Quotas: personal via `get_frames_usage`; org via `get_organization_frames_usage`.
- Soft quotas: personal 50 frames / 1 GiB; organization 500 / 20 GiB.
- Errors use the same problem shape as the HTTP API (`isError` + JSON problem).
