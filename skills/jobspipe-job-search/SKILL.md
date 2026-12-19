---
name: jobspipe-job-search
description: Search live, normalized job postings from 30+ ATS feeds and job boards (Workday, Greenhouse, Lever, Ashby, LinkedIn, Indeed) via the JobsPipe API. Use when an agent needs open roles, hiring signals, sourcing data, salary ranges, or location-filtered job listings.
---

# JobsPipe job search

Search live job postings from 30+ sources, normalized into one JSON schema.

An assistant or MCP client should connect to the MCP server at
`https://mcp.jobspipe.dev/mcp` and sign in instead of using a key. See the
`jobspipe-mcp` skill. Scripts and pipelines use the REST API below.

Base URL: `https://api.jobspipe.dev`. Send a `jp_live_` API key as a Bearer
token. Get one free at https://jobspipe.dev/signup. A new account gets 1,000
credits once. Each job returned costs 1 credit, charged once per job per
calendar month however often it comes back.

```bash
export JOBSPIPE_API_KEY=jp_live_YOUR_KEY
```

## Search

`POST /v1/jobs/search`. The body is a JSON object of filters. Every field is
optional and they combine with AND. Array filters ending in `_or` match any
value, and those ending in `_not` exclude. Unknown filter names are refused
with a `400` that suggests the real name.

```bash
curl -s https://api.jobspipe.dev/v1/jobs/search \
  -H "Authorization: Bearer $JOBSPIPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "job_title_or": ["software engineer", "backend engineer"],
    "job_country_code_or": ["US"],
    "remote": true,
    "posted_at_max_age_days": 7,
    "limit": 25,
    "include_total_results": true
  }'
```

CLI equivalent (`npm i -g jobspipe-cli`):

```bash
jobspipe jobs --title "software engineer" --country US --remote --max-age-days 7 --limit 25 --total
```

## Common filters

- Title and text: `job_title_or`, `job_title_not`, `description_or` (a skill or tech in the description), `description_not`, `description_phrase_or`.
- Place: `job_country_code_or`, `job_country_code_not`, `job_location_or` (city or region, e.g. `Seattle`), `city_or`, `region_or` (ISO 3166-2, e.g. `US-NY`).
- Work: `remote`, `work_arrangement_or` (`remote`, `hybrid`, `onsite`, only postings that state one), `job_seniority_or`, `employment_type_or` (`full-time`, `part-time`, `contract`, `temporary`, `internship`), `min_salary_usd`.
- Company: `company_name_or`, `company_name_not`, `company_name_partial_match_or`, `employer_type_not` (e.g. `["agency"]`).
- Source: `source_or`, `source_not` (e.g. `linkedin`, `greenhouse`).
- Dates: `posted_at_max_age_days`, `posted_at_gte` and `posted_at_lte` (`YYYY-MM-DD`).
- Paging: `limit`, `cursor`, `offset`, `include_total_results`.

Every filter, with accepted values: https://docs.jobspipe.dev/api-reference/filters

## Response shape

```json
{
  "metadata": {
    "total_results": 412,
    "truncated_results": 25,
    "next_cursor": "...",
    "credits_charged": 25
  },
  "data": [
    {
      "id": "4464825573",
      "job_title": "Backend Engineer",
      "company": "Acme Inc",
      "company_domain": "acme.com",
      "location": "Remote - United States",
      "country_code": "US",
      "remote": true,
      "seniority": "senior",
      "min_annual_salary_usd": 150000,
      "max_annual_salary_usd": 190000,
      "date_posted": "2026-11-18",
      "technology_slugs": ["go", "postgresql"],
      "url": "https://boards.greenhouse.io/acme/jobs/4464825573",
      "final_url": null
    }
  ]
}
```

`url` is the posting on its source and is the link to show. `final_url` is the
off-site apply link only when the board gives one, so it is often `null`. `id`
is an opaque string whose format varies by source. Full schema:
https://docs.jobspipe.dev/api-reference/job-schema

Results come newest first. `total_results` is `null` unless
`include_total_results` is true. `credits_charged` says what the call cost.

## Paging

`limit` is capped silently at your plan's page size: Free 25, Seeker, Builder
and Growth 100, Scale and Business 500. A page shorter than `limit` is not the
end. Send `metadata.next_cursor` back as `cursor` with the same filters, and
stop when `metadata.next_cursor` is null.

## Errors and retries

Errors are JSON `{ "error": "..." }`.

- `400` bad filters. The message names the field and suggests the real one.
- `401` missing or invalid key.
- `402` out of credits. The body carries `upgrade_url` and `checkout_url`, a checkout link the user can open with no sign-in. Retrying does not help.
- `429` per-second rate limit, or too many searches at once (`concurrent_searches`). Back off and retry.
- `502` and `504` cost nothing. Retry, and narrow the filters after a `504`.

Send an `Idempotency-Key` header to make a retried POST safe.

## Try without a key

`POST /v1/sandbox/jobs/search` needs no key and costs nothing. It ignores the
filters and always returns the same two sample postings in the live schema, so
it tests your wiring, not your query. Full reference: https://docs.jobspipe.dev
