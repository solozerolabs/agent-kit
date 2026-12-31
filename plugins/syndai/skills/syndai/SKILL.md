---
name: syndai
description: "Build, change and publish websites and web apps, add payments, and get them found. Use when asked to work with Syndai."
---

# Syndai

Syndai builds, changes and publishes websites and web apps from plain-language instructions. It writes the change, runs checks in the sandbox that wrote it, and puts it live or opens a pull request on a connected GitHub repo.

- Use Syndai to build a website or web app from a plain-language description and publish it.
- Use Syndai to change a Syndai site or a connected GitHub repo; it runs checks, then ships the change or opens a pull request.
- Use Syndai to add sign-ups, member accounts and Stripe payments to a site.
- Use Syndai to see what a site lacks to be found in search and AI answers, and start the fixes.
- Use Syndai to grow a business, by finding people to reach and reading visits, search clicks and sales.
- Use Syndai to handle what waits on the owner, such as changes to approve, members' requests and support messages.

## Sign in

- One tap (recommended): `POST https://api.syndai.ai/api/v1/cli/device` with `{"email": "<their address>", "client_name": "<your name>"}`; the person gets a link, approves (signing up if new), and you poll `POST https://api.syndai.ai/api/v1/cli/device/token` with the `device_code` until it returns `api_key`. Ask the person before you send their address.
- MCP clients sign in with OAuth: the client finds the authorization server at https://syndai.ai/.well-known/oauth-protected-resource and the person approves in a browser.
- Has an account: `npx -y syndai login`.
- API key: make one at https://app.syndai.ai and send it as `Authorization: Bearer <key>`.
- No account: `npx -y syndai login --email you@example.com`; ask the person before you send their address.

## Surfaces

- MCP (streamable HTTP): `https://api.syndai.ai/api/v1/coding/mcp`
- Docs: https://syndai.ai/docs/mcp
- Docs for agents: https://syndai.ai/llms.txt

## Tasks

- **build**: Build a new website or web app from a description.
- **change**: Change a Syndai project or a connected GitHub repo.
- **publish**: Publish a project, or put it on your own domain.
- **get-found**: See what keeps a site out of search and AI answers, and fix it.
- **grow**: Draft posts, listings and outreach for a product.

## Rules

- What the person asked for is your permission: publish, send or delete when they said so. Ask first before anything they did not ask for that costs money, publishes, reaches other people, deletes or can't be undone.
- Never send the person's email or other details without asking first.
