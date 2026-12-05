# Ahrefs

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `ahrefs`
**Upstream base URL:** `api.ahrefs.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.ahrefs.com/v3/site-explorer/domain-rating`
- Gateway: `api.maton.ai/ahrefs/v3/site-explorer/domain-rating`

The connection holds an Ahrefs API key, created in Ahrefs under Account settings → API keys; only workspace owners and admins can create one. The gateway sends it as a Bearer token. A key from a free account reaches only the public endpoints under `v3/public/`; every other endpoint needs API v3 access (an Enterprise plan or the API add-on) and answers `401` otherwise. The connection's metadata holds no account details.

Paths start with `v3/`. Each report returns one top-level object named after it (`domain_rating`, `metrics`, `keywords`, `backlinks`, …).

### Public Endpoints

```bash
maton api '/ahrefs/v3/public/domain-rating-free?target=example.com'
maton api '/ahrefs/v3/public/domain-rating-top-domains?limit=10'
maton api '/ahrefs/v3/public/crawler-ips'
```

**Response:**
```json
{"domain_rating": {"domain_rating": 72.0, "license": "…"}}
```

These are free and work with any key. `crawler-ip-ranges` returns the AhrefsBot ranges in CIDR form.

### Site Explorer

```bash
maton api '/ahrefs/v3/site-explorer/domain-rating?target=example.com&date=2026-12-01'
maton api '/ahrefs/v3/site-explorer/backlinks-stats?target=example.com&date=2026-12-01&mode=subdomains'
maton api '/ahrefs/v3/site-explorer/organic-keywords?target=example.com&date=2026-12-01&country=us&select=keyword,volume,best_position,sum_traffic&order_by=sum_traffic:desc&limit=20'
```

**Response:**
```json
{"metrics": {"live": 15230, "all_time": 48712, "live_refdomains": 812, "all_time_refdomains": 2045}}
```

`target` is a domain, URL, or path; `mode` is `exact`, `prefix`, `domain`, or `subdomains` (the default). `date` (`YYYY-MM-DD`) is required on most Site Explorer reports. List reports such as `all-backlinks`, `refdomains`, `organic-keywords`, `top-pages`, and `organic-competitors` need `select` with the columns to return, and take `where` (a JSON filter), `order_by` (`column:asc|desc`), and `limit`. The units a report costs grow with the rows and columns returned.

### Keywords Explorer and SERP Overview

```bash
maton api '/ahrefs/v3/keywords-explorer/overview?keywords=crm%20software&country=us&select=keyword,volume,difficulty,cpc'
maton api '/ahrefs/v3/keywords-explorer/matching-terms?keywords=crm&country=us&select=keyword,volume&limit=20'
maton api '/ahrefs/v3/serp-overview/serp-overview?keyword=crm%20software&country=us&select=position,url,title,domain_rating&top_positions=10'
```

`keywords` takes a comma-separated list; `country` is a two-letter code and required.

### Rank Tracker, Site Audit, and Management

```bash
maton api '/ahrefs/v3/management/projects'
maton api '/ahrefs/v3/rank-tracker/overview?project_id={project_id}&device=desktop&date=2026-12-01&select=keyword,position,volume,url'
maton api '/ahrefs/v3/site-audit/projects'
```

Rank Tracker and Management reads are free. `v3/management/projects` lists the workspace's projects and their IDs; `POST`, `PATCH`, and `DELETE` under `v3/management/` change projects, tracked keywords, competitors, and keyword lists.

### Usage

```bash
maton api '/ahrefs/v3/subscription-info/limits-and-usage'
```

**Response:**
```json
{
  "limits_and_usage": {
    "subscription": "Enterprise",
    "usage_reset_date": "2027-01-01T00:00:00Z",
    "units_limit_workspace": 2000000,
    "units_usage_workspace": 15400,
    "units_limit_api_key": null,
    "units_usage_api_key": 3200,
    "api_key_expiration_date": "2027-06-30T00:00:00Z"
  }
}
```

### Notes

- **Units:** responses carry `x-api-units-cost-total` (the units charged) and `x-api-rows`. Queries against `ahrefs.com`, `yep.com`, or `firehose.com` (or the keywords `ahrefs`, `yep`, `firehose`) are free, which makes them good for trying a report.
- **Errors:** a JSON body with an `error` message; `400` a bad parameter, `401` a wrong key or one without API v3 access for the endpoint, `429` rate limited.
- **Rate limits:** 60 requests a minute.

### Resources

- [Ahrefs API documentation](https://docs.ahrefs.com/)
- [Ahrefs connection guide](https://www.maton.ai/docs/connections/ahrefs)
- [Maton CLI Manual](https://cli.maton.ai/manual)
