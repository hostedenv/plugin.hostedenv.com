# Frames — MCP tools

Source of truth for live names and schemas: the connected MCP session’s
`tools/list`, and https://hostedenv.com/mcp/docs/tools

**Endpoint:** `POST https://hostedenv.com/api/mcp` (Streamable HTTP)  
**Auth:** client OAuth / `mcp_auth` (no Bearer in `mcp.json`)

Prefer these tools over REST whenever MCP is connected. They call the same use
cases as `/api/frames` and `/api/organizations/:orgId/frames`.

## Personal

| Tool | Mirrors |
|------|---------|
| `list_frames` | `GET /api/frames` (optional filters: `kind`, `status`, `visibility`, `query`) |
| `get_frames_usage` | `GET /api/frames/usage` |
| `create_frame` | `POST /api/frames` |

## Organization

| Tool | Mirrors |
|------|---------|
| `list_organization_frames` | `GET /api/organizations/:orgId/frames` |
| `create_organization_frame` | `POST /api/organizations/:orgId/frames` |
| `get_organization_frames_usage` | `GET /api/organizations/:orgId/frames/usage` |

Requires `organizationId` and `frames:*` scopes on the org.

## Shared frame ops (personal or org-owned)

| Tool | Mirrors |
|------|---------|
| `get_frame` | `GET /api/frames/:frameId` |
| `update_frame` | `PATCH /api/frames/:frameId` |
| `delete_frame` | `DELETE /api/frames/:frameId` |
| `list_frame_versions` | `GET /api/frames/:frameId/versions` |
| `create_frame_version` | `POST /api/frames/:frameId/versions` |
| `list_frame_files` | `GET /api/frames/:frameId/files` |
| `put_frame_file` | `PUT /api/frames/:frameId/files` (`path`, `contentBase64`, optional `contentType`) |
| `create_frame_upload_url` | `POST /api/frames/:frameId/files` (presigned PUT) |
| `get_frame_file` | download as `{ path, contentType, contentLength, etag, contentBase64 }` |
| `create_frame_download_url` | presigned GET (like `?redirect=1`) |
| `delete_frame_file` | `DELETE /api/frames/:frameId/files/:path` |
| `list_frame_comments` | `GET /api/frames/:frameId/comments` |
| `create_frame_comment` | `POST /api/frames/:frameId/comments` |
| `update_frame_comment` | `PATCH /api/frames/:frameId/comments/:commentId` |
| `delete_frame_comment` | `DELETE /api/frames/:frameId/comments/:commentId` |
| `get_public_frame` | `GET /api/public/frames/:publicId` (public/unlisted metadata) |

## Typical MCP workflows

1. **Create + upload (personal):** `create_frame` → `put_frame_file` → `list_frame_files`
2. **Publish share link:** `update_frame` with `status=published`, `visibility=unlisted` → share `publicId` / `get_public_frame`
3. **Org frame:** `list_organizations` → `create_organization_frame` → file tools
4. **New version:** `create_frame_version` → `put_frame_file` on the new current version

## Notes

- File bodies over MCP use **base64** (`contentBase64` in / out).
- Quotas: personal via `get_frames_usage`; org via `get_organization_frames_usage`.
- Errors use the same problem shape as the HTTP API (`isError` + JSON problem).
