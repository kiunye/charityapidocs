# MCP Server

CharityAPI.org runs a [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server so Claude and other MCP-compatible agents can look up US nonprofit data directly, without you writing any glue code. MCP support is in alpha.

Endpoint: `POST https://api.charityapi.org/mcp`

The server speaks JSON-RPC 2.0 over HTTP and supports MCP protocol versions `2026-07-28`, `2025-11-25` and `2025-06-18`. Tools are available through the `tools/list` and `tools/call` methods. `GET /mcp` returns `405`; the endpoint is POST-only.

## Connecting

### Claude Code with OAuth

```shell
claude mcp add --transport http charityapi https://api.charityapi.org/mcp
```

Claude Code opens your browser to authorize access to your CharityAPI account. Click "Authorize" once; tokens refresh automatically after that. Restart Claude Code and the tools are available. You need a free [CharityAPI account](https://api.charityapi.org/signup).

### Claude Code with an API key

If your agent cannot open a browser, authenticate with a key instead. There is no authorization step.

```shell
claude mcp add --transport http charityapi https://api.charityapi.org/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Keep the key out of shared configuration and treat it like a password.

### Other clients

Any client that supports remote (Streamable HTTP) MCP servers can connect to `https://api.charityapi.org/mcp`, either with an `Authorization: Bearer` header or through the OAuth flow below.

## OAuth

The server supports OAuth 2.0 authorization code flow with PKCE and dynamic client registration, so compliant clients can connect with no manual setup.

Purpose | URL
------- | ---
Authorization server metadata (RFC 8414) | `https://api.charityapi.org/.well-known/oauth-authorization-server`
Protected resource metadata (RFC 9728) | `https://api.charityapi.org/.well-known/oauth-protected-resource`
Dynamic client registration (RFC 7591) | `POST https://api.charityapi.org/mcp/register_client`
Authorization endpoint | `https://api.charityapi.org/mcp/authorize`
Token endpoint | `POST https://api.charityapi.org/mcp/token`

Setting | Value
------- | -----
Grant types | `authorization_code`, `refresh_token`
Response types | `code`
PKCE | Required; `S256`
Scopes | `api:read`, `api:write`
Token endpoint authentication | `none`, `client_secret_post`, `client_secret_basic`
Access token lifetime | 1 hour
Refresh token lifetime | 90 days

Access tokens start with `cat_` and refresh tokens with `crt_`. Send the access token as `Authorization: Bearer cat_...`. A refresh token sent as a Bearer token is rejected with `REFRESH_TOKEN_NOT_ALLOWED`. A user can revoke an authorization at any time, after which requests fail with `OAUTH_AUTHORIZATION_REVOKED`. See [Errors](errors.html).

OAuth access is rate limited to 100 requests/minute per user; see [Rate Limits](main.html#rate-limits).

## Tools

The server exposes six read-only tools.

Tool | Arguments | What it returns
---- | --------- | ---------------
search_nonprofits | `query` (required, at least 3 characters), `state`, `city`, `limit` (default 10, max 25) | Summary rows for matching organizations
get_nonprofit | `ein` (required) | The full IRS record, with the same fields as [Get Nonprofit Organization By EIN](organizations.html)
check_deductibility | `ein` (required) | Whether the organization is a public charity, and its IRS deductibility code
list_nonprofits_added_since | `since` (required, `YYYY-MM-DD`), `cursor`, `limit` (default 50, max 100) | Organizations first seen on or after a date, oldest first
get_ntee_code | `code` (required, e.g. `A01`) | The meaning of an [NTEE code](ntee_codes.html)
get_my_usage | none | How you are authenticated, your rate limit and, for API keys, your request count

When `list_nonprofits_added_since` returns a `next_cursor`, pass it back as `cursor` with the same `since` to get the next page.

## Example

Calling a tool directly over HTTP:

<!-- tabs-open -->
### curl
```shell
curl -X POST "https://api.charityapi.org/mcp" \
  -H "Authorization: Bearer keyhere" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "check_deductibility",
      "arguments": { "ein": "474262060" }
    }
  }'
```
<!-- tabs-close -->

## Try it out

Once connected, ask your agent things like:

- "Is EIN 47-4262060 a registered public charity?"
- "Find food banks in Phoenix, AZ."
- "What does NTEE code K30 mean?"
