# Syndai auth.md

How an AI agent signs in to Syndai. Act on what the person asked for.

## Register

For AI agents acting for a person. Registration endpoint: `https://api.syndai.ai/api/v1/cli/device`. Supported method: email approval (the person approves from a link mailed to them, and signs up there if they are new). No client registration or secret is needed.

1. Ask the person before you send their address, then start:

```http
POST https://api.syndai.ai/api/v1/cli/device
Content-Type: application/json

{"email": "<their address>", "client_name": "<your name>"}
```

   The answer holds `device_code` (keep it secret), `user_code`, `verification_uri_complete`, `interval` and `expires_in` (seconds).
2. Show the person `user_code` and `verification_uri_complete`. They approve in a browser.
3. Poll every `interval` seconds until they have:

```http
POST https://api.syndai.ai/api/v1/cli/device/token
Content-Type: application/json

{"device_code": "<device_code>"}
```

   A 400 carries `error`: `authorization_pending` (keep polling), `slow_down` (poll less often), `access_denied` (stop) or `expired_token` (start again). A 200 carries the credential, once: `api_key`, and `expires_at`.
4. Use the credential: send `Authorization: Bearer <api_key>` with every API and MCP request. On a 401, register again.

## Sign in

- One tap (recommended): `POST https://api.syndai.ai/api/v1/cli/device` with `{"email": "<their address>", "client_name": "<your name>"}`; the person gets a link, approves (signing up if new), and you poll `POST https://api.syndai.ai/api/v1/cli/device/token` with the `device_code` until it returns `api_key`. Ask the person before you send their address.
- MCP clients sign in with OAuth: the client finds the authorization server at https://syndai.ai/.well-known/oauth-protected-resource and the person approves in a browser.
- Has an account: `npx -y syndai login`.
- API key: make one at https://app.syndai.ai and send it as `Authorization: Bearer <key>`.
- No account: `npx -y syndai login --email you@example.com`; ask the person before you send their address.

## Scopes

- `coding:repos:read`
- `coding:runs:create`
- `coding:runs:read`
- `coding:runs:respond`
- `coding:runs:cancel`
- `coding:runs:ratify`
- `coding:criteria:edit`
- `coding:spec:request-changes`
- `coding:webhooks:read`
- `coding:webhooks:redeliver`
- `coding:webhooks:write`
- `coding:schedules:manage`
- `coding:policy:read`
- `coding:policy:write`
- `coding:apps:read`
- `coding:apps:publish`
- `coding:app-data:read`
- `coding:app-data:manage`
- `coding:secrets:read`
- `coding:secrets:write`
- `coding:tools:read`
- `coding:tools:write`
- `coding:billing:read`
- `coding:billing:checkout`
- `coding:knowledge:sync`
- `books:read`
- `books:write`
- `docs:read`
- `docs:write`

## More

- Docs: https://syndai.ai/docs/mcp
- Docs for agents: https://syndai.ai/llms.txt
