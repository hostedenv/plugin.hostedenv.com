# Frames — API reference

Base: `https://hostedenv.com/api`  
Auth: `Authorization: Bearer <token>` (except public GET)

Success responses return the JSON body directly. Errors use
[RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457)
(`Content-Type: application/problem+json`):

```json
{
  "type": "https://hostedenv.com/problems/forbidden",
  "title": "Forbidden",
  "status": 403,
  "detail": "…",
  "code": "forbidden",
  "instance": "/api/frames",
  "requestId": "…"
}
```

Validation failures may include `errors[]` with `{ field?, code, detail }`.

Authenticate first — see [`auth.md`](./auth.md). Prefer production **device
login** (`POST /auth/device/start` → open URL → poll `/auth/device/token`).
Do **not** use `/cli/auth` or Clerk JWT scraping.

This reference covers **personal Frames** (`/frames`). Do not use
organization-scoped frame paths.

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
| `ownerUserId` | Signed-in owner (personal frames) |
| `organizationId` | `null` for personal frames |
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
| `GET` | `/frames/:frameId` | Get if owned by caller |
| `PATCH` | `/frames/:frameId` | Update if owned by caller |
| `DELETE` | `/frames/:frameId` | Delete frame and all objects |
| `GET` | `/frames/:frameId/versions` | List versions |
| `POST` | `/frames/:frameId/versions` | Open next version (`currentVersion + 1`), optional `{ notes }` |
| `GET` | `/frames/:frameId/files` | List files in `currentVersion` (or `?version=N`) |
| `PUT` | `/frames/:frameId/files` | Upload file via JSON (`{ path, contentBase64, contentType? }`) |
| `POST` | `/frames/:frameId/files` | Create presigned PUT URL (`{ path, contentType?, expiresInSeconds? }`) |
| `GET` | `/frames/:frameId/files/:path` | Download file (optional `?version=N` and `?redirect=1`) |
| `DELETE` | `/frames/:frameId/files/:path` | Delete file from `currentVersion` |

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

---

## Current limitations

- Personal ownership only in this skill.
- No user↔user ACL; sharing is owner + link visibility only.
