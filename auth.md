# Syndai auth.md

How an AI agent signs in to Syndai. Ask the person before you act for them.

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
