# Frames — MCP tools

Source of truth for live names and schemas: the connected MCP session’s
`tools/list`, and https://hostedenv.com/mcp/docs/tools

**Endpoint:** `POST https://hostedenv.com/api/mcp` (Streamable HTTP)  
**Auth:** client OAuth / `mcp_auth` (no Bearer in `mcp.json`)

Agents must use these tools only — no REST/curl for Frames.

## Types

| Field | Values |
|-------|--------|
| `kind` | `text` \| `markdown` \| `rich_text` \| `web_app` |
| `status` | `draft` \| `published` \| `archived` |
| `visibility` | `private` \| `unlisted` \| `public` |

Frame kinds:
- `text`: Plain text
- `markdown`: Markdown document
- `rich_text`: Rich Text (HTML)
- `web_app`: Web App (HTML + JSON API / SQLite)

Ownership is **always a specific user** (`ownerUserId`). Organizations never
own frames.

## User frames

| Tool | Purpose |
|------|---------|
| `list_frames` | List the caller’s frames (optional `kind`, `status`, `visibility`, `query`) |
| `get_frames_usage` | User quotas |
| `create_frame` | Create a user-owned frame (optional `kind`, default `text`, and optional initial `file`) |

## Frame ops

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

1. **Create + upload:** `create_frame` → `put_frame_file` → `list_frame_files`
2. **Publish share link:** `update_frame` with `status=published`, `visibility=unlisted` → share `https://hostedenv.com/frames/{frameId}` and `publicId` / `get_public_frame`
3. **New version:** `create_frame_version` → `put_frame_file` on the new current version

## Notes

- File bodies over MCP use **base64** (`contentBase64` in / out).
- Published and unlisted files are served from `https://public.hostedenv.com/frames/{frameId}/v{version}/{path}`.
- Agent file access stays on MCP (`get_frame_file` / `create_frame_download_url`).
- Quotas via `get_frames_usage` (soft: 50 frames / 1 GiB per user).
- Errors use the same problem shape as the HTTP API (`isError` + JSON problem).
