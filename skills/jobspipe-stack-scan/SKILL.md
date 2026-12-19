---
name: jobspipe-stack-scan
description: Detect the technologies a company's website runs (frameworks, CDNs, analytics, payments) by scanning its domain with the JobsPipe API. Use for technographics, sales intelligence, competitor research, or qualifying whether a company uses a specific tool.
---

# JobsPipe tech-stack scan

Scan a domain on demand and get back the technologies its homepage serves, with
a confidence score and the signals behind each detection. It reads the website,
not job postings.

Base URL: `https://api.jobspipe.dev`. Send a `jp_live_` API key as a Bearer
token. Get one free at https://jobspipe.dev/signup (1,000 credits once). In an
MCP client the same scan is the `detect_company_tech_stack` tool.

## Scan

`POST /v1/stack/scan` with `{ "domain": "<domain>" }`. URLs and a leading
`www.` are normalized off. Optional `mode`: `auto` (default, a fast HTTP fetch,
then a headless render if the page is thin), `html`, or `render`.

```bash
curl -s https://api.jobspipe.dev/v1/stack/scan \
  -H "Authorization: Bearer $JOBSPIPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "domain": "stripe.com" }'
```

CLI equivalent (`npm i -g jobspipe-cli`):

```bash
jobspipe stack stripe.com
jobspipe stack vercel.com --mode render
```

## Response shape

```json
{
  "domain": "stripe.com",
  "scanned_at": "2026-11-25T12:00:00.000Z",
  "http_status": 200,
  "detected": [
    {
      "slug": "react",
      "name": "React",
      "categories": ["JavaScript frameworks"],
      "confidence": 100,
      "version": null,
      "signals": [{ "kind": "script", "match": "react.production.min.js" }],
      "website": "https://react.dev",
      "pricing": [],
      "saas": false,
      "oss": true
    }
  ]
}
```

`scanned_at` is when this stack was recorded. A new record is stored only when
the stack changes, so it reads as "unchanged since". A reachable domain with no
recognizable technologies returns an empty `detected` array. A domain the
scanner could not reach returns `http_status: 0`.

## Cost

A scan that detects at least one technology costs 5 credits when it scans the
site live and 3 credits when it is served from cache (a repeat scan of a
recently scanned domain in `auto` mode, cached for about 14 days). A scan that
detects nothing, or fails, costs nothing. Plans bought before 2026-10-22 pay 1
credit per scan.

## Errors

- `400` missing or invalid domain.
- `401` missing or invalid key.
- `402` out of credits. The body carries `upgrade_url` and `checkout_url`, a checkout link the user can open with no sign-in.
- `429` per-second rate limit. Back off and retry.
- `502` the scanner failed. Retry, or try `"mode": "render"`.
- `504` the scan timed out. Retry.

## Try without a key

`POST /v1/sandbox/stack/scan` needs no key. It does not scan: it echoes your
`domain` and returns fixed sample technologies in the real response shape.

## What job postings add

A scan shows what a site serves. For what a company hires for, use
`GET /v1/companies/{key}/technologies` (or `get_company_tech_stack` over MCP),
which grades each technology by evidence from its own job postings. A posting
that names a tool plus a scan that confirms it is a strong buying signal. Full
reference: https://docs.jobspipe.dev/api-reference/stack-scan
