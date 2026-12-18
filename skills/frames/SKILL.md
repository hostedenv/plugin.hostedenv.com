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
  homepage: https://github.com/hostedenv/skills.hostedenv.com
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
npx skills add hostedenv/skills.hostedenv.com
```

---

## 1. Authentication (do this first)

Production auth is **device login** on `https://hostedenv.com` (curl-friendly).
Do **not** use `/cli/auth`, `henv`, DevTools JWT scraping, or
`/api/auth/oauth/complete`. Do not invent tokens or paste secrets into chat.
Details: [`reference/auth.md`](./reference/auth.md).

```bash
API="https://hostedenv.com"
```

### Agent recipe (required before private Frames calls)

1. If `HOSTEDENV_TOKEN` is already set and `GET $API/api/auth/me` works, reuse it.
2. Otherwise:

```bash
# Start — never echo deviceCode/token
START=$(curl -sS -X POST "$API/api/auth/device/start" \
  -H "Content-Type: application/json" \
  -d '{"clientName":"frames-skill"}')
DEVICE_CODE=$(printf '%s' "$START" | jq -r .deviceCode)
VERIFY_URL=$(printf '%s' "$START" | jq -r .verificationUriComplete)

# Open the URL for the user (or tell them to open it and click Autorizar)
open "$VERIFY_URL" 2>/dev/null || true

# Poll until approved (202 pending → keep waiting)
while true; do
  RES=$(curl -sS -w "\n%{http_code}" -X POST "$API/api/auth/device/token" \
    -H "Content-Type: application/json" \
    -d "{\"deviceCode\":\"$DEVICE_CODE\"}")
  HTTP=$(printf '%s' "$RES" | tail -n1)
  BODY=$(printf '%s' "$RES" | sed '$d')
  STATUS=$(printf '%s' "$BODY" | jq -r .status)
  if [ "$HTTP" = "200" ] && [ "$STATUS" = "approved" ]; then
    TOKEN=$(printf '%s' "$BODY" | jq -r .token)
    SESSION_ID=$(printf '%s' "$BODY" | jq -r .sessionId)
    break
  fi
  if [ "$STATUS" != "pending" ]; then
    echo "device login failed: $STATUS" >&2
    break
  fi
  sleep 2
done

auth=(-H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json")
curl -sS "${auth[@]}" "$API/api/auth/me" >/dev/null
```

3. Keep `TOKEN` / `SESSION_ID` / `DEVICE_CODE` in memory only — never print them.
4. On `401`, `POST $API/api/auth/refresh` once with `{"sessionId":"$SESSION_ID"}`;
   if that fails, clear secrets and restart device login.

Headless fallback only when the user already exported `HOSTEDENV_TOKEN`
(API key / CI). Prefer device login whenever a human can approve in the browser.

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

1. **Auth first** — device login
   (`POST /api/auth/device/start` → open URL → poll `/api/auth/device/token`).
   Never `/cli/auth`. No `henv` required.
2. **Security** — never expose `token` / `sessionId` / `deviceCode`; no secrets
   in chat/logs. See [`reference/auth.md`](./reference/auth.md) security rules.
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
| Device login | https://hostedenv.com/auth/device |
| HTTP API root | https://hostedenv.com/api |
| Auth reference | [`reference/auth.md`](./reference/auth.md) |
| API reference | [`reference/api.md`](./reference/api.md) |
