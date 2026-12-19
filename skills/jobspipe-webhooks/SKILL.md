---
name: jobspipe-webhooks
description: Receive and verify JobsPipe webhooks (alert.matched for Signal matches, job.closed for monitored jobs) with HMAC-SHA256 signature checks and replay protection. Use when building a service that reacts to new or closed job postings in real time instead of polling.
---

# JobsPipe webhooks

JobsPipe POSTs signed JSON events to your endpoint:

| Event | Fires when | Set up in |
|---|---|---|
| `alert.matched` | A Signal (saved search) with a webhook destination finds new matches | The Signal's destination |
| `alert.test` | A Signal webhook destination is created. A signed test with an empty `data` array | The Signal's destination |
| `job.closed` | A job in one of your monitors closes (verified closes only) | A webhook endpoint plus a monitor (`POST /v1/monitors`) that delivers to it |

Webhooks start at the Builder package (not Free or Seeker). URLs must be public
`https` URLs. Private, loopback, `localhost`, `.local` and `.internal` hosts are
rejected. Full reference: https://docs.jobspipe.dev/api-reference/webhooks

## Signing secrets

- **Signals:** each webhook destination gets its own `whsec_` secret, shown once when the Signal is created (in the dashboard, or in the `create_signal` MCP result). It cannot be shown again or rotated. Delete and recreate the Signal for a new one.
- **job.closed endpoints:** created in the dashboard under Delivery methods, Webhooks, or with `POST /api/webhooks`. The `whsec_` secret is shown once and can be rotated with `POST /api/webhooks/{id}/rotate-secret`.

## alert.matched payload

```json
{
  "event": "alert.matched",
  "alert_id": "6f1c2b9e-3d4a-4e8b-9a7c-2f5d8e1b0c34",
  "mode": "companies",
  "truncated": false,
  "timestamp": 1789374765,
  "data": [
    {
      "id": "a1b2c3d4e5f60718",
      "job_title": "Head of Finance",
      "company": "Acme Inc",
      "company_domain": "acme.com",
      "url": "https://jobs.ashbyhq.com/acme/1f2e3d4c-head-of-finance",
      "final_url": null,
      "discovered_at": "2026-09-14T05:41:07+00:00",
      "location": "Austin, TX",
      "country_code": "US",
      "sources": ["ashby"]
    }
  ]
}
```

`mode` is `jobs` (one item per new posting), `companies` (one item per company,
the first time it matches), or `technology_adoption` (beta, one item per company
and technology). `data` holds at most 25 items per delivery, so a check that
finds more sends several deliveries. `truncated` is `true` when the check hit
its limit and there may be more matches. Items carry more fields than shown
here. See the docs for every field.

## job.closed payload

```json
{
  "event": "job.closed",
  "id": "4464825573",
  "timestamp": 1789374765,
  "data": {
    "id": "4464825573",
    "job_id": "4464825573",
    "internal_id": "a1b2c3d4e5f60718",
    "monitor_ids": ["7f3c1a52-8a3e-4c1e-9f0a-2d6b4e1c9a77"],
    "closed_reason": "gone",
    "closed_at": "2026-09-14T08:12:45.123456+00:00",
    "title": "Senior Backend Engineer",
    "company": "Acme Inc",
    "job_url": "https://www.linkedin.com/jobs/view/1234567890"
  }
}
```

`id` is the job id search returned, not an event id, and stays the same on
every retry, so use it to deduplicate. `data` is a short summary, not the full
job schema (`title` and `job_url`, not `job_title` and `url`). `closed_reason`
is `gone` or `closed`. `id`, `job_id`, `internal_id`, `monitor_ids` and
`closed_reason` are always present. The rest can be missing.

## Verify every delivery

Both events carry the same headers and are signed the same way:

- `X-JobsPipe-Timestamp`: Unix seconds when this attempt was signed.
- `X-JobsPipe-Signature`: hex HMAC-SHA256 of `{timestamp}.{raw body}` with your secret.

1. Reject if the `X-JobsPipe-Timestamp` header is more than 5 minutes old. Check the header, not the body's `timestamp`, which a retry keeps.
2. Compute `HMAC_SHA256(secret, timestamp + "." + rawBody)` over the raw, unparsed body.
3. Compare with `X-JobsPipe-Signature` in constant time and reject on mismatch.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

function verify(rawBody, headers, secret) {
  const ts = headers["x-jobspipe-timestamp"];
  if (Math.abs(Date.now() / 1000 - Number(ts)) > 300) return false;
  const expected = createHmac("sha256", secret)
    .update(`${ts}.${rawBody}`)
    .digest("hex");
  const given = headers["x-jobspipe-signature"] ?? "";
  return (
    expected.length === given.length &&
    timingSafeEqual(Buffer.from(expected), Buffer.from(given))
  );
}
```

Slack destinations get unsigned JSON at the Slack incoming webhook URL.

## Delivery and retries

Answer with any `2xx`: within 5 seconds for `job.closed`, within 10 seconds for
`alert.matched`. Redirects are not followed, so register the final URL.
Anything else, a timeout or a connection error is retried. Each event gets up
to 6 attempts, after 1 minute, 5 minutes, 30 minutes, 2 hours and 6 hours.
Then it is dropped. Acknowledge first and process later.

- `job.closed`: after 20 events in a row fail every attempt, the endpoint is disabled. Turn it back on in the dashboard or with `POST /api/webhooks/{id}/enable`.
- `alert.matched`: when a delivery fails every attempt and the destination accepted nothing in the previous 24 hours, the destination is paused and the Signal's owner gets an email.

The OpenAPI spec at https://jobspipe.dev/openapi.json describes both events in
its `webhooks` section.
