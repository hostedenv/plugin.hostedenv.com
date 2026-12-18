---
name: frames
description: >-
  Create, list, update, version, publish, and delete personal Frames via the
  Hostedenv HTTP API. Use when the user mentions Frames, Hostedenv Frames,
  publicId share links, unlisted/public visibility, frame quotas, frame
  versions, or asks the agent to create/manage messages, contexts, results,
  documents, HTML pages, or files as Frames.
metadata:
  author: hostedenv
  version: "0.5.1"
  homepage: https://github.com/hostedenv/plugin.hostedenv.com
  product: https://hostedenv.com/products/frames
---

# Frames

**Frames** is an independent product on the [Hostedenv](https://hostedenv.com)
platform: typed, versioned objects for communication between agents and humans
(messages, contexts, results, documents, HTML, files).

It uses Hostedenv identity and HTTP APIs, but it is its own product surface —
not a generic Hostedenv admin skill. Prefer Frames endpoints and product docs
over unrelated platform APIs.

This skill covers **personal Frames only** (`/api/frames` owned by the signed-in
user). Do not use organization-scoped frame routes.

Install:

```bash
npx skills add hostedenv/plugin.hostedenv.com
```

---

## 1. Authentication (do this first)

Auth is **Hostedenv OAuth** (same AS as MCP/CLI) or an **API key**. Do not
scrape browser JWTs or invent tokens. Never paste secrets into chat.
Details: [`reference/auth.md`](./reference/auth.md).

```bash
API="https://hostedenv.com"
```

### Agent recipe (required before private Frames calls)

1. If `HOSTEDENV_TOKEN` is already set and `GET $API/api/auth/me` works, reuse it.
2. Otherwise ask the user to run `henv login` or create an API key in Minha conta,
   then set `HOSTEDENV_TOKEN` (never echo the value).
3. Call with Bearer only:

```bash
auth=(-H "Authorization: Bearer $HOSTEDENV_TOKEN" -H "Content-Type: application/json")
curl -sS "${auth[@]}" "$API/api/auth/me" >/dev/null
```

4. On persistent `401`, clear the token and re-auth — do not invent credentials.

---

## 2. Ownership

Frames in this skill are **personal**: the signed-in user is the owner
(`ownerUserId`). List and create against `$API/api/frames` only.

Do **not** call `/api/organizations/:orgId/frames` or invent an `orgId`.

Endpoint tables and payloads: [`reference/api.md`](./reference/api.md).

---

## 3. Quick workflows

### List / create

```bash
curl -sS "${auth[@]}" "$API/api/frames"
curl -sS "${auth[@]}" -X POST "$API/api/frames" \
  -d '{"name":"Release notes","kind":"document","tags":["release"]}'
```

### Files (versioned paths)

Files live under `frames/{frameId}/v{version}/{relativePath}`. Uploads target
`currentVersion`; use `?version=N` on `GET` to read an older version.

```bash
curl -sS "${auth[@]}" -X PUT "$API/api/frames/$FRAME_ID/files" \
  -d '{"path":"index.md","contentBase64":"IyBIZWxsbwo=","contentType":"text/markdown"}'

curl -sS "${auth[@]}" -X POST "$API/api/frames/$FRAME_ID/files" \
  -d '{"path":"report.pdf","contentType":"application/pdf"}'

curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/files"
curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/files/index.md"
curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/files/index.md?version=1"
```

### Versions / publish / delete / usage

```bash
curl -sS "${auth[@]}" -X POST "$API/api/frames/$FRAME_ID/versions" \
  -d '{"notes":"v2 layout update"}'

curl -sS "${auth[@]}" "$API/api/frames/$FRAME_ID/versions"
curl -sS "${auth[@]}" -X PATCH "$API/api/frames/$FRAME_ID" \
  -d '{"status":"published","visibility":"unlisted"}'
curl -sS "${auth[@]}" -X DELETE "$API/api/frames/$FRAME_ID"
curl -sS "${auth[@]}" "$API/api/frames/usage"
```

### Public / unlisted share (no auth)

```bash
curl -sS "$API/api/public/frames/$PUBLIC_ID"
```

---

## 4. Agent behavior checklist

1. **Auth first** — `HOSTEDENV_TOKEN` or ask the user to run `henv login`.
2. **Security** — never expose tokens/refresh tokens; no secrets in chat/logs.
   See [`reference/auth.md`](./reference/auth.md) security rules.
3. Use **personal** `/api/frames` only — never org-scoped frame routes.
4. Default `visibility=private` until asked to publish.
5. Respect `/api/frames/usage` quotas.
6. Open a new version (`POST /api/frames/:frameId/versions`) before uploading
   breaking revisions when previous versions should remain intact.

---

## 5. Product & docs

| Resource | URL |
|----------|-----|
| Frames product | https://hostedenv.com/products/frames |
| Frames library (signed-in) | https://hostedenv.com/frames |
| Sign in | https://hostedenv.com/auth/sign-in |
| HTTP API root | https://hostedenv.com/api |
| Auth reference | [`reference/auth.md`](./reference/auth.md) |
| API reference | [`reference/api.md`](./reference/api.md) |
