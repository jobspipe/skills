---
name: jobspipe-agent-discovery
description: Discover and integrate the JobsPipe API from its machine-readable surfaces - llms.txt, OpenAPI spec, markdown page twins, no-key sandbox, MCP and OAuth metadata, agent skills index and the ARD catalog. Use when an agent needs to explore what JobsPipe offers without reading human docs.
---

# JobsPipe agent discovery surfaces

Every JobsPipe developer resource lives at a predictable URL and has a
machine-readable form. Start here instead of scraping HTML.

## Pick a lane

- **An assistant or MCP client** connects to `https://mcp.jobspipe.dev/mcp` and signs in with OAuth. No key. See the `jobspipe-mcp` skill.
- **A script or pipeline** calls the REST API at `https://api.jobspipe.dev` with a `jp_live_` key from https://jobspipe.dev/signup (1,000 free credits once, 1 credit per job returned, once per job per month).

## Indexes

- `https://jobspipe.dev/llms.txt`: navigation index for agents, with product overview, developer resources and a no-key curl to try.
- `https://jobspipe.dev/.well-known/agent-skills/index.json`: every published agent skill with its URL and sha256 digest.
- `https://jobspipe.dev/skill.md`: the one-page JobsPipe skill.
- `https://jobspipe.dev/.well-known/ai-catalog.json`: ARD catalog listing every agentic resource with `urn:air` identifiers.
- `https://jobspipe.dev/.well-known/api-catalog`: RFC 9727 linkset of the APIs (`application/linkset+json`).
- `https://jobspipe.dev/?mode=agent`: condensed agent view of the product. Send `Accept: application/json` for JSON or `Accept: text/markdown` for markdown.
- `https://jobspipe.dev/agent.md`: guide to discover, test, sign up and make a first call.

## API description

- `https://jobspipe.dev/openapi.json` (or `openapi.yaml`): OpenAPI 3.1 for the public API, about 35 paths. It covers jobs search and export, hiring companies, company lookup and profiles, technologies, stack scan, layoffs, monitors, salary benchmark, enrichment, account and billing checkout, and the sandbox. Its `webhooks` section describes `alert.matched` and `job.closed`.
- `https://api.jobspipe.dev/openapi.json`: the spec the API serves itself (OpenAPI 3.0, 37 paths). It has no sandbox paths and no `webhooks` section.
- `https://api.jobspipe.dev/docs/reference`: interactive API reference.

## Markdown everywhere

Append `.md` to a jobspipe.dev content page, or send `Accept: text/markdown`,
to get it as markdown, e.g. `https://jobspipe.dev/developers.md` or
`https://jobspipe.dev/pricing.md`. Human docs are at https://docs.jobspipe.dev,
with its own index at `https://docs.jobspipe.dev/llms.txt`.

## Try before signing up

The sandbox needs no key and costs nothing. It returns fixed sample data in the
live schema and ignores filters, so it tests wiring, not queries.

```bash
curl -s -X POST https://api.jobspipe.dev/v1/sandbox/jobs/search \
  -H "Content-Type: application/json" \
  -d '{"job_title_or":["data engineer"],"remote":true}'
```

Also under `/v1/sandbox`: `stack/scan` (fixed sample technologies), a batch
search (`jobs/search/batch`, body `{ "requests": [ ... ] }`) and an async export
that shows the 202-plus-poll pattern (`jobs/export`, then poll
`jobs/export/{id}`).

## MCP and OAuth metadata

- `https://jobspipe.dev/.well-known/mcp.json` and `https://jobspipe.dev/.well-known/mcp/server-card.json`: manifest and card for the no-key demo server (`https://jobspipe.dev/mcp`) and the docs server (`https://docs.jobspipe.dev/mcp`).
- `https://mcp.jobspipe.dev/.well-known/oauth-protected-resource`: RFC 9728 metadata for the full MCP server, naming `https://api.jobspipe.dev` as the authorization server.
- `https://api.jobspipe.dev/.well-known/oauth-authorization-server`: authorization server metadata for MCP sign-in (authorization code with PKCE, client registration, refresh tokens).
- Registry entry: `dev.jobspipe/mcp` in the official MCP registry.
- `https://jobspipe.dev/auth.md`: how agents authenticate with API keys.
