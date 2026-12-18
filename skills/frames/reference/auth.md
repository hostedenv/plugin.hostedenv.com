# Frames — authentication reference

Frames uses **Hostedenv identity**. Prefer **device login** for agents, skills,
and curl. Do **not** use the Hostedenv **CLI loopback** OAuth (`/cli/auth`,
`/api/auth/cli/*`). Do not invent or hard-code tokens.

## Fixed domain

| Purpose | URL |
|---------|-----|
| Product / API host | `https://hostedenv.com` |
| Device login (browser) | `https://hostedenv.com/auth/device` |
| API root | `https://hostedenv.com/api` |
| OAuth protected-resource metadata (MCP) | `https://hostedenv.com/.well-known/oauth-protected-resource` |

Use this host for production Frames work. Only change the host if the user
explicitly asks for a local or staging environment.

---

## Preferred: device login (production — curl / agents / skills)

Live on `https://hostedenv.com`. No Clerk JWT scraping. No API key required for
interactive use.

### 1. Start

```bash
curl -sS -X POST https://hostedenv.com/api/auth/device/start \
  -H "Content-Type: application/json" \
  -d '{"clientName":"frames-skill"}'
```

Response shape:

```json
{
  "deviceCode": "dc_…",
  "userCode": "ABCD-1234",
  "verificationUri": "https://hostedenv.com/auth/device",
  "verificationUriComplete": "https://hostedenv.com/auth/device?user_code=ABCD-1234",
  "interval": 2,
  "expiresIn": 600
}
```

### 2. Open the browser URL

Tell the user to open `verificationUriComplete` (or open it for them). They
sign in if needed and click **Autorizar**.

### 3. Poll until approved

```bash
curl -sS -X POST https://hostedenv.com/api/auth/device/token \
  -H "Content-Type: application/json" \
  -d "{\"deviceCode\":\"$DEVICE_CODE\"}"
```

- `202` + `{ "status": "pending" }` → wait `interval` seconds and retry
- `200` + `{ "status": "approved", "token", "sessionId", "user" }` → done
- `400` denied / expired / consumed → stop and restart from step 1

### 4. Call Frames

```bash
API="https://hostedenv.com"
auth=(-H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json")
curl -sS "${auth[@]}" "$API/api/auth/me"
curl -sS "${auth[@]}" "$API/api/frames"
```

### 5. Refresh

```bash
curl -sS -X POST https://hostedenv.com/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d "{\"sessionId\":\"$SESSION_ID\"}"
```

On `401`, try refresh **once**; if it fails, clear credentials and re-run device
login.

Keep `token` / `sessionId` / `deviceCode` in memory only — never print them.

---

## Fallback: user-supplied token

Only when the user already has a token (CI / headless):

```bash
export HOSTEDENV_TOKEN='…'
```

Never commit, log, or echo the value. Prefer device login whenever a human can
approve in the browser.

---

## Do not use (CLI loopback only)

These exist for the Hostedenv CLI local callback, **not** for skills / agents:

- `https://hostedenv.com/cli/auth`
- `POST /api/auth/cli/authorize`
- `POST /api/auth/cli/exchange`

Avoid asking the user to run DevTools snippets or paste Clerk JWTs.

---

## Legacy: oauth/complete

`POST /api/auth/oauth/complete` with a Clerk session JWT remains for in-browser
apps. Skills should **not** depend on it.

---

## Security rules for agents (mandatory)

### Secrets hygiene

- **Never** print, quote, summarize, or paste `token`, `sessionId`, `deviceCode`,
  passwords, or `HOSTEDENV_TOKEN` into chat, screenshots, commits, or logs.
- If a command would echo secrets (`curl -v`, `set -x`), strip `Authorization`
  and secret fields from anything shown to the user.
- Store credentials only in **process memory** (or a short-lived env var the
  agent controls).

### Session lifetime

- Prefer re-auth (device login) over long-lived copied tokens.
- Refresh at most once per `401`; then clear and re-auth.
- Do not share one Bearer token across unrelated users or machines.

### User interaction

- Send humans to **`verificationUriComplete`** — one confirm click.
- Never ask for passwords or raw tokens in chat when device login is available.
- If the user refuses auth, stop private Frames calls rather than inventing
  credentials.
