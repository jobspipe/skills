---
name: jobspipe-mcp
description: Connect the JobsPipe MCP server to Claude Code, Claude, ChatGPT, Cursor, Codex, VS Code or any MCP client to search jobs, look up companies and tech stacks, and save signals as native agent tools. Use when wiring JobsPipe into an agent over the Model Context Protocol instead of raw REST calls.
---

# JobsPipe MCP server

The JobsPipe MCP server speaks Streamable HTTP at:

```
https://mcp.jobspipe.dev/mcp
```

It is a thin layer over the JobsPipe REST API. Every call runs under your
JobsPipe account, so results match the API and usage counts against your plan.

## Sign in or send a key

**OAuth sign-in (default).** Clients that support MCP authorization (Claude and
ChatGPT connectors, Claude Code, Codex, Cursor and others) need only the URL.
With no credentials the server answers `401` with a `WWW-Authenticate` header
that points at `https://mcp.jobspipe.dev/.well-known/oauth-protected-resource`.
The client registers itself, opens a JobsPipe sign-in and consent screen, and
sends the access token as `Authorization: Bearer <token>`. No key to copy.
ChatGPT cannot send an API key, so sign-in is the only route there.

**API key.** For clients without OAuth, scripts and CI, send a `jp_live_` key
(free at https://jobspipe.dev/signup) as `Authorization: Bearer jp_live_...` or
`x-api-key: jp_live_...`. A key is checked when a tool reaches the API, not
when you connect.

## Claude Code

```bash
claude mcp add --transport http jobspipe https://mcp.jobspipe.dev/mcp --scope user
```

Then run `/mcp` and choose **Authenticate** for `jobspipe`. To use a key instead:

```bash
claude mcp add --transport http jobspipe https://mcp.jobspipe.dev/mcp \
  --scope user --header "Authorization: Bearer jp_live_YOUR_KEY"
```

A committed `.mcp.json` can read the key from the environment. `type` is
required whenever an entry has a `url`:

```json
{
  "mcpServers": {
    "jobspipe": {
      "type": "http",
      "url": "https://mcp.jobspipe.dev/mcp",
      "headers": { "Authorization": "Bearer ${JOBSPIPE_API_KEY}" }
    }
  }
}
```

## Cursor

`~/.cursor/mcp.json` or `.cursor/mcp.json`. Leave `headers` out to sign in:

```json
{
  "mcpServers": {
    "jobspipe": {
      "url": "https://mcp.jobspipe.dev/mcp",
      "headers": { "Authorization": "Bearer ${env:JOBSPIPE_API_KEY}" }
    }
  }
}
```

## Other clients

- **Claude (web, desktop, mobile):** Settings, Connectors, Add custom connector, paste the URL, Connect.
- **ChatGPT:** turn on Developer mode, then Settings, Plugins, create a plugin with the URL and OAuth.
- **Codex:** `codex mcp add jobspipe --url https://mcp.jobspipe.dev/mcp`, or `codex mcp login jobspipe` to sign in again.
- **VS Code:** `.vscode/mcp.json` uses `servers`, not `mcpServers`, with `"type": "http"`.
- **Windsurf:** remote servers use `serverUrl`.

Setup for every client: https://docs.jobspipe.dev/ai-agents/mcp

## Tools

The server has about 30 tools. Some are offered only on accounts where a
feature is enabled. The full table, with every parameter, is at
https://docs.jobspipe.dev/ai-agents/mcp#tools

- **Jobs:** `search` and `fetch` (plain-language search and one posting by id, the pair ChatGPT deep research looks for), `search_jobs` (every filter), `search_hiring_companies` (the companies behind a job search).
- **Companies:** `suggest_companies`, `resolve_company`, `get_company_profile`, `search_layoffs` (US WARN Act notices).
- **Technologies:** `detect_company_tech_stack` (scan a domain), `get_company_tech_stack` and `search_companies_by_technology` (from job postings), `resolve_technologies`.
- **Signals:** `create_signal`, `list_signals`, `update_signal`, `delete_signal` (needs `confirm: true`). A signal is a saved search that notifies by email, Slack or a signed webhook.
- **People and lists:** `people_search`, `resolve_people`, `get_person`, `enrich_email`, `enrich_phone`, `list_lists`, `get_list`, where contacts are enabled.
- **Account:** `get_account_info`, `list_pricing_plans`, `upgrade_plan` (returns a Stripe checkout link and charges nothing), `give_feedback`, `hide_offers`, `search_documentation`.

Not every tool is read-only. The signal tools, `give_feedback`, `hide_offers`
and the enrichment tools change your account or can spend credits, and their
MCP annotations say so.

## Credits

A new account gets 1,000 credits once. `search_jobs` costs 1 credit per job
returned, once per job per calendar month. `search` costs 20 credits per call
that returns postings. `detect_company_tech_stack` costs 5 credits for a live
scan that detects something and 3 when served from cache. A call that returns
nothing, or fails, costs nothing. `search_documentation`, `list_pricing_plans`,
`get_account_info` and the signal tools use no credits, and each signal match
delivered costs 1 credit. Prices per tool: https://docs.jobspipe.dev/ai-agents/mcp#tools

## Limits and errors

Only sign-in failures come back as an HTTP status. Everything inside a tool,
including out of credits and rate limits, is a tool result with `isError: true`
and a JSON body. Out of credits carries `checkout_url`, a checkout link to give
the user, and `next_step`. A rate limit carries `retryable: true` and
`retry_after`. When credits run low, results carry a `low_balance` block.

## Other servers

- `https://jobspipe.dev/mcp` is a no-key demo with `search_jobs` (3 rows per call), `list_job_sources` and `list_pricing_plans`.
- `https://docs.jobspipe.dev/mcp` searches the docs with `search_docs` and `list_docs`. No key.

Registry entry: `dev.jobspipe/mcp` in the official MCP registry.
