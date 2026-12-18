# Frames — REST API reference

Base: `https://hostedenv.com/api`  
Auth: `Authorization: Bearer <token>` (except public GET)

**Prefer MCP** when connected — see [`mcp.md`](./mcp.md). This page is the REST
fallback for scripts, CI, and skills-only installs.

Success responses return the JSON body directly. Errors use
[RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457)
(`Content-Type: application/problem+json`).

Authenticate first — see [`auth.md`](./auth.md). Prefer `HOSTEDENV_TOKEN`
(API key) or `henv login` (OAuth). Do not scrape browser JWTs.

---

## Types

| Field | Values |
|-------|--------|
| `kind` | `message` \| `context` \| `result` \| `document` \| `file` \| `html` |
| `status` | `draft` \| `published` \| `archived` |
| `visibility` | `private` \| `unlisted` \| `public` |

### Frame object

| Field | Notes |
|-------|--------|
| `id` | UUID |
| `ownerUserId` | Set for personal frames; `null` when org-owned |
| `organizationId` | Set for org frames; `null` when personal |
| `createdByUserId` | Always set (audit) |
| `name`, `slug`, `description` | |
| `kind`, `status`, `visibility` | enums above |
| `publicId` | Opaque share token |
| `currentVersion` | int (starts at `1`) |
| `storageBytes` | Total storage across versions (quota) |
| `tags` | string[] |
| `createdAt`, `updatedAt` | ISO timestamps |

### FrameVersion

| Field | Notes |
|-------|--------|
| `id`, `frameId`, `version` | |
| `storageKey` | Versioned prefix `frames/{frameId}/v{version}/` |
| `contentType`, `byteSize`, `checksum`, `notes` | |
| `createdByUserId`, `createdAt` | |

---

## Personal endpoints

| Method | Path | Notes |
|--------|------|-------|
| `GET` | `/frames` | List mine. Query: `q`, `kind`, `status`, `visibility` |
| `POST` | `/frames` | Create personal frame (optional initial `file`) |
| `GET` | `/frames/usage` | `{ context, frameCount, storageBytes, quotas }` |
| `GET` | `/frames/:frameId` | Get if authorized |
| `PATCH` | `/frames/:frameId` | Update if authorized |
| `DELETE` | `/frames/:frameId` | Delete frame and all objects |
| `GET` | `/frames/:frameId/versions` | List versions |
| `POST` | `/frames/:frameId/versions` | Open next version, optional `{ notes }` |
| `GET` | `/frames/:frameId/files` | List files (`?version=N` optional) |
| `PUT` | `/frames/:frameId/files` | Upload JSON (`path`, `contentBase64`, `contentType?`) |
| `POST` | `/frames/:frameId/files` | Presigned PUT URL |
| `GET` | `/frames/:frameId/files/:path` | Download (`?version=N`, `?redirect=1`) |
| `DELETE` | `/frames/:frameId/files/:path` | Delete from `currentVersion` |
| `GET` | `/frames/:frameId/comments` | List comments (`?version=N`) |
| `POST` | `/frames/:frameId/comments` | Create comment |
| `PATCH` | `/frames/:frameId/comments/:commentId` | Update comment |
| `DELETE` | `/frames/:frameId/comments/:commentId` | Delete comment |

## Organization endpoints

| Method | Path | Notes |
|--------|------|-------|
| `GET` | `/organizations/:orgId/frames` | List org frames (same query filters) |
| `POST` | `/organizations/:orgId/frames` | Create org frame |
| `GET` | `/organizations/:orgId/frames/usage` | Org quotas |

Shared frame ops still use `/frames/:frameId/...` after create.

### Create body

```json
{
  "name": "string (2–160)",
  "slug": "optional-kebab",
  "description": "optional",
  "kind": "message",
  "tags": ["optional"],
  "file": {
    "path": "index.md",
    "contentBase64": "optional",
    "contentType": "text/markdown"
  }
}
```

Defaults on create: `kind=message`, `status=draft`, `visibility=private`,
`currentVersion=1`.

### Update body (at least one field)

```json
{
  "name": "…",
  "slug": "…",
  "description": "…",
  "status": "published",
  "visibility": "unlisted",
  "tags": ["…"]
}
```

---

## Public endpoint

| Method | Path | Auth |
|--------|------|------|
| `GET` | `/public/frames/:publicId` | none |

Returns a **subset** of fields when `visibility` is `unlisted` or `public` and
not archived. Otherwise `404`.

---

## Quotas (soft)

| Context | maxFrames | maxStorageBytes |
|---------|-----------|-----------------|
| Personal | 50 | 1 GiB |
| Organization | 500 | 20 GiB |

---

## Current limitations

- Ownership is user **or** organization (XOR); no dual ownership.
- No user↔user ACL; sharing is owner + link visibility only.
