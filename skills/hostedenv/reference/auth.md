# Hostedenv — authentication reference

One Authorization Server powers MCP, REST, and the `henv` CLI. Prefer OAuth in
IDE MCP clients; prefer API keys or `henv login` for scripts and skills.

## Fixed domain

| Purpose | URL |
|---------|-----|
| Product / API host | `https://hostedenv.com` |
| API root | `https://hostedenv.com/api` |
| MCP endpoint | `https://hostedenv.com/api/mcp` |
| OAuth AS metadata | `https://hostedenv.com/.well-known/oauth-authorization-server` |
| OAuth protected-resource metadata (MCP) | `https://hostedenv.com/.well-known/oauth-protected-resource/api/mcp` |
| CLI OAuth client config | `https://hostedenv.com/api/auth/oauth-config` |
| Sign in | `https://hostedenv.com/auth/sign-in` |
| Sign up | `https://hostedenv.com/auth/sign-up` |

Use production URLs unless the user explicitly asks for local/dev.

---

## Client patterns

### MCP (Cursor, Claude, Codex, manual `mcp.json`)

- Configure **URL only** (`type: "http"`, no headers, no env secrets in repo config).
- Client discovers OAuth via protected-resource metadata and runs consent.
- Access token audience includes `/api/mcp`.

### REST / skills / shell

**Option A — `HOSTEDENV_TOKEN`**

```bash
export HOSTEDENV_TOKEN='…'   # API key (ak_…) or OAuth access token
API="https://hostedenv.com"
auth=(-H "Authorization: Bearer $HOSTEDENV_TOKEN" -H "Content-Type: application/json")
curl -sS "${auth[@]}" "$API/api/auth/me"
```

**Option B — `henv login`**

Ask the user to run `henv login`, then reuse credentials locally or export
`HOSTEDENV_TOKEN`. Do not scrape browser session JWTs.

**Option C — API key**

User creates a key in account settings; same Bearer header as Option A.

---

## Security rules for agents (mandatory)

- Never print, quote, or paste tokens, refresh tokens, passwords, or API keys
  into chat, screenshots, commits, or logs.
- Do not commit `HOSTEDENV_TOKEN` or bearer headers into plugin repos or examples.
- Prefer `henv login` or dashboard API keys over passwords in chat.
- If the user refuses auth, stop private calls — do not invent credentials.
- On `401 Unauthorized`, re-auth; MCP clients may return a challenge pointing at
  `/.well-known/oauth-protected-resource/api/mcp`.
