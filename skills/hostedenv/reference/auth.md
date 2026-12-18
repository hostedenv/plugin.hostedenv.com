# Hostedenv — authentication reference

Plugin agents authenticate **only through MCP OAuth** (`mcp_auth` / client
consent). Do not use Bearer tokens in `mcp.json`, scrape browser JWTs, or invent
credentials.

## Fixed domain

| Purpose | URL |
|---------|-----|
| Product host | `https://hostedenv.com` |
| MCP endpoint | `https://hostedenv.com/api/mcp` |
| OAuth AS metadata | `https://hostedenv.com/.well-known/oauth-authorization-server` |
| OAuth protected-resource metadata (MCP) | `https://hostedenv.com/.well-known/oauth-protected-resource/api/mcp` |
| Sign in | `https://hostedenv.com/auth/sign-in` |
| Sign up | `https://hostedenv.com/auth/sign-up` |

Use production URLs unless the user explicitly asks for local/dev.

---

## MCP client pattern

- Configure **URL only** (`type: "http"`, no headers, no env secrets in repo config).
- Client discovers OAuth via protected-resource metadata and runs consent.
- Access token audience includes `/api/mcp`.

Example `mcp.json` (committed plugin config is already URL-only):

```json
{
  "mcpServers": {
    "hostedenv": {
      "type": "http",
      "url": "https://hostedenv.com/api/mcp"
    }
  }
}
```

---

## Security rules for agents (mandatory)

- Never print, quote, or paste tokens, refresh tokens, passwords, or API keys
  into chat, screenshots, commits, or logs.
- Do not commit Bearer headers or `HOSTEDENV_TOKEN` into plugin repos or skill
  examples as an agent workflow.
- If the user refuses auth or MCP is disconnected, stop private calls — do not
  invent credentials and do not fall back to REST from these skills.
- On `401 Unauthorized`, re-auth via the MCP client; challenges may point at
  protected-resource metadata.
