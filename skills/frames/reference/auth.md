# Frames — authentication reference

Frames uses **Hostedenv identity** via **OAuth** (same Authorization Server as
MCP and CLI). For agents and skills, prefer an API key or a token already
obtained by `henv login`. Do not invent or hard-code tokens.

## Fixed domain

| Purpose | URL |
|---------|-----|
| Product / API host | `https://hostedenv.com` |
| API root | `https://hostedenv.com/api` |
| OAuth AS metadata | `https://hostedenv.com/.well-known/oauth-authorization-server` |
| CLI OAuth client config | `https://hostedenv.com/api/auth/oauth-config` |
| OAuth protected-resource metadata (MCP) | `https://hostedenv.com/.well-known/oauth-protected-resource` |

Use this host for production Frames work. Only change the host if the user
explicitly asks for a local or staging environment.

---

## Preferred for agents / skills

### Option A — user already has `HOSTEDENV_TOKEN`

```bash
export HOSTEDENV_TOKEN='…'   # API key (ak_…) or OAuth access token
API="https://hostedenv.com"
auth=(-H "Authorization: Bearer $HOSTEDENV_TOKEN" -H "Content-Type: application/json")
curl -sS "${auth[@]}" "$API/api/auth/me"
```

Never commit, log, or echo the value.

### Option B — interactive human available

Ask the user to run:

```bash
henv login
```

Then reuse the access token from their local credentials (or have them export
`HOSTEDENV_TOKEN`). Do **not** scrape JWTs from the browser.

---

## Security rules for agents (mandatory)

### Secrets hygiene

- **Never** print, quote, summarize, or paste tokens, refresh tokens,
  passwords, or `HOSTEDENV_TOKEN` into chat, screenshots, commits, or logs.
- If a command would echo secrets (`curl -v`, `set -x`), strip `Authorization`
  and secret fields from anything shown to the user.
- Store credentials only in **process memory** (or a short-lived env var the
  agent controls).

### Session lifetime

- Prefer re-auth (`henv login` or a fresh API key) over long-lived copied tokens.
- Do not share one Bearer token across unrelated users or machines.

### User interaction

- Prefer `henv login` or a dashboard API key over asking for passwords in chat.
- If the user refuses auth, stop private Frames calls rather than inventing
  credentials.
