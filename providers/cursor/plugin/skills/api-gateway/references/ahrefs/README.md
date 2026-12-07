# Ahrefs

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `ahrefs`
**Upstream base URL:** `api.ahrefs.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.ahrefs.com/v3/site-explorer/domain-rating`
- Gateway: `api.maton.ai/ahrefs/v3/site-explorer/domain-rating`

The connection holds an Ahrefs API key, created in Ahrefs under Account settings → API keys; only workspace owners and admins can create one. The gateway sends it as a Bearer token. A key from a free account reaches only the free Domain Rating endpoints under `v3/public/` (the crawler IP endpoints need no key); every other endpoint needs API access on an eligible paid plan. The connection's metadata holds no account details.

Paths start with `v3/`. Each report returns one top-level object, usually named after it (`domain_rating`, `metrics`, `keywords`, `backlinks`); `rank-tracker/overview` returns `overviews`, `site-audit/projects` `healthscores`, and `serp-overview` `positions`. Money fields such as `cpc`, `org_cost`, and `value` are in USD cents.

### Usage

#### Get Limits and Usage

```bash
maton api '/ahrefs/v3/subscription-info/limits-and-usage'
```

**Response:**
```json
{"limits_and_usage": {"subscription": "Enterprise", "usage_reset_date": "2027-01-01T00:00:00Z", "units_limit_workspace": 2000000, "units_usage_workspace": 15400, "units_limit_api_key": null, "units_usage_api_key": 3200, "api_key_expiration_date": "2027-06-30T00:00:00Z"}}
```

Free. `units_limit_api_key` is `null` when the key has no limit of its own. When the workspace or key runs out of units, reports answer `403` with an `error` such as `API units limit reached.`

### Public Endpoints

#### Get a Free Domain Rating

```bash
maton api '/ahrefs/v3/public/domain-rating-free?target=example.com'
maton api '/ahrefs/v3/public/domain-rating-free' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"targets": ["example.com", "acme.example"], "version": "dr3"}
JSON
maton api '/ahrefs/v3/public/domain-rating-top-domains?from=1&to=100'
```

**Response:**
```json
{"domain_rating": {"domain_rating": 72.0, "license": "…"}}
```

`version` is `dr3` (default) or `dr4`. The `POST` form takes several `targets` and returns `domain_rating.targets` as a list of `{target, domain_rating}`. The data falls under the Domain Rating License, which requires the attribution "Domain Rating by Ahrefs". `domain-rating-top-domains` returns `domains` (`rank`, `domain`, `domain_rating`) from the top 1M by rank position, `from`/`to` defaulting to 1 and 100, up to 250,000 rows a request. `public/crawler-ips` (`ips[].ip_address`) and `public/crawler-ip-ranges` (`prefixes[].ipv4Prefix`) list the AhrefsBot addresses. All public endpoints are free.

### Site Explorer

Every Site Explorer report takes `target` (a domain or URL) plus:

- `mode` - `exact`, `prefix`, `domain`, or `subdomains` (default)
- `protocol` - `both` (default), `http`, or `https`
- `date` - `YYYY-MM-DD`, required on the snapshot reports below
- `output` - `json` (default), `csv`, `xml`, or `php` (some reports omit `csv`)

List reports also take `select` (required, comma-separated columns), `where` (a URL-encoded JSON filter such as `{"field":"domain_rating_source","is":["gte",50]}`; operators include `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `substring`, `isubstring`, `prefix`, `suffix`, `regex`, combined with `and`/`or`/`not`), `order_by` (`column:asc|desc`, comma-separated), and `limit` (default 1000). A request costs `max(50, per_row_cost × rows)`, where the per-row cost sums every distinct field in `select`, `where`, and `order_by`: fields cost 1 unit by default, while some (traffic, value, and volume fields, for example) cost 10 and referring-domain counts 5. Targets on `ahrefs.com`, `yep.com`, or `firehose.com` are free, with `limit` capped at 100.

#### Get Domain Rating and Backlinks Stats

```bash
maton api '/ahrefs/v3/site-explorer/domain-rating?target=example.com&date=2026-12-01'
maton api '/ahrefs/v3/site-explorer/backlinks-stats?target=example.com&date=2026-12-01&mode=subdomains'
```

**Response** (domain rating):
```json
{"domain_rating": {"domain_rating": 72.0, "ahrefs_rank": 10423}}
```

**Response** (backlinks stats):
```json
{"metrics": {"live": 15230, "all_time": 48712, "live_refdomains": 812, "all_time_refdomains": 2045}}
```

`domain-rating` takes only `target`, `date`, and `output`. Both return one row well under 50 units (`live_refdomains` and `all_time_refdomains` cost 5 each), so each bills the 50-unit minimum.

#### Get Organic and Paid Metrics

```bash
maton api '/ahrefs/v3/site-explorer/metrics?target=example.com&date=2026-12-01&country=us'
```

**Response:**
```json
{"metrics": {"org_keywords": 5120, "org_keywords_1_3": 340, "org_traffic": 48200, "org_cost": 3120000, "paid_keywords": 12, "paid_pages": 4, "paid_traffic": 310, "paid_cost": 45000}}
```

`country` is optional (all countries when omitted); `volume_mode` is `monthly` (default) or `average`, and `traffic_mode` `adaptive` (default) or `static`. `org_cost` and `paid_cost` are in USD cents.

#### Get Metrics History

```bash
maton api '/ahrefs/v3/site-explorer/metrics-history?target=example.com&date_from=2026-01-01&date_to=2026-12-01&history_grouping=monthly&select=date,org_traffic'
```

**Response:**
```json
{"metrics": [{"date": "2026-11-01", "org_traffic": 47100}, {"date": "2026-12-01", "org_traffic": 48200}]}
```

`date_from` is required; `history_grouping` is `daily`, `weekly`, or `monthly` (default); `select` is optional and defaults to `date,org_cost,org_traffic,paid_cost,paid_traffic`. Each traffic or cost column costs 10 units a row, so the default `select` over twelve months is 41 units × 12 rows. `domain-rating-history`, `refdomains-history`, `url-rating-history`, `pages-history`, and `keywords-history` take the same `date_from`/`date_to`/`history_grouping` parameters.

#### List Backlinks

```bash
maton api '/ahrefs/v3/site-explorer/all-backlinks?target=example.com&mode=subdomains&select=url_from,url_to,anchor,domain_rating_source,is_dofollow,first_seen&order_by=domain_rating_source:desc&limit=20'
```

**Query parameters:**
- `aggregation` - `similar_links` (default), `1_per_domain`, or `all`
- `history` - `all_time` (default, includes lost links), `live`, or `since:YYYY-MM-DD`
- `select`, `where`, `order_by`, `limit`, `timeout` - As above

**Response:**
```json
{"backlinks": [{"url_from": "https://blog.acme.example/post", "url_to": "https://example.com/", "anchor": "Example", "domain_rating_source": 64.0, "is_dofollow": true, "first_seen": "2025-03-14T08:21:00Z"}]}
```

No `date` parameter. `traffic` costs 10 units and `refdomains_source` 5; `last_seen` is the date the link was found lost; `history=live` leaves lost links out.

#### List Referring Domains

```bash
maton api '/ahrefs/v3/site-explorer/refdomains?target=example.com&history=live&select=domain,domain_rating,links_to_target,dofollow_links,first_seen&order_by=domain_rating:desc&limit=20'
```

**Response:**
```json
{"refdomains": [{"domain": "acme.example", "domain_rating": 64.0, "links_to_target": 12, "dofollow_links": 10, "first_seen": "2025-03-14T08:21:00Z"}]}
```

Takes the same `history`, `select`, `where`, `order_by`, and `limit` as backlinks. `traffic_domain` costs 10 units a row and `dofollow_refdomains` 5.

#### List Anchors

```bash
maton api '/ahrefs/v3/site-explorer/anchors?target=example.com&history=live&select=anchor,refdomains,links_to_target,dofollow_links&order_by=refdomains:desc&limit=20'
```

Returns `anchors`, one row per anchor text; `refdomains` costs 5 units a row.

#### List Organic Keywords

```bash
maton api '/ahrefs/v3/site-explorer/organic-keywords?target=example.com&date=2026-12-01&country=us&select=keyword,volume,best_position,best_position_url,sum_traffic&order_by=sum_traffic:desc&limit=20'
```

**Response:**
```json
{"keywords": [{"keyword": "example crm", "volume": 2400, "best_position": 3, "best_position_url": "https://example.com/crm", "sum_traffic": 410}]}
```

`date_compared` adds `_prev` and `_diff` columns for an earlier date; `country`, `volume_mode`, and `traffic_mode` work as for Metrics. `volume`, `sum_traffic`, and `keyword_difficulty` cost 10 units each, so the example costs 23 units a row (460 for 20 rows). Output is `json`, `xml`, or `php` only.

#### List Top Pages

```bash
maton api '/ahrefs/v3/site-explorer/top-pages?target=example.com&date=2026-12-01&country=us&select=url,sum_traffic,keywords,top_keyword,top_keyword_best_position&order_by=sum_traffic:desc&limit=10'
```

**Response:**
```json
{"pages": [{"url": "https://example.com/crm", "sum_traffic": 9120, "keywords": 840, "top_keyword": "example crm", "top_keyword_best_position": 3}]}
```

Takes the same `date`, `date_compared`, and `country` as organic keywords. `sum_traffic` and `value` cost 10 units a row, `referring_domains` 5, and the `ai_responses_*` columns 10 each.

#### List Organic Competitors

```bash
maton api '/ahrefs/v3/site-explorer/organic-competitors?target=example.com&date=2026-12-01&country=us&select=competitor_domain,keywords_common,share,domain_rating&order_by=keywords_common:desc&limit=10'
```

**Response:**
```json
{"competitors": [{"competitor_domain": "acme.example", "keywords_common": 1320, "share": 18.4, "domain_rating": 61.0}]}
```

`country` is required here. `traffic`, `value`, and the volume and difficulty columns cost 10 units a row.

#### Analyze Targets in Batch

```bash
maton api '/ahrefs/v3/batch-analysis/batch-analysis' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"select": ["url", "domain_rating", "org_keywords", "refdomains"], "targets": [{"url": "example.com", "mode": "subdomains", "protocol": "both"}, {"url": "acme.example", "mode": "subdomains", "protocol": "both"}], "country": "us"}
JSON
```

**Response:**
```json
{"targets": [{"url": "example.com", "domain_rating": 72.0, "org_keywords": 5120, "refdomains": 812}, {"url": "acme.example", "domain_rating": 61.0, "org_keywords": 2210, "refdomains": 405}]}
```

A read despite `POST`. Takes up to 100 targets, each needing `url`, `mode`, and `protocol`; `select` is required and `order_by` optional. Bills per row like Site Explorer: `org_traffic`, `org_cost`, `paid_traffic`, and `paid_cost` cost 10 units, the `refdomains*` fields 5, and `org_traffic_top_by_country` 10 per country (`top_countries`, up to 10).

### Keywords Explorer

`country` is required on every Keywords Explorer report. Queries whose only keyword is `ahrefs`, `yep`, or `firehose` are free; adding another keyword or a `keyword_list_id` makes them billable.

#### Get Keyword Overview

```bash
maton api '/ahrefs/v3/keywords-explorer/overview?keywords=crm%20software,crm%20tools&country=us&select=keyword,volume,difficulty,cpc,traffic_potential,parent_topic'
```

**Query parameters:**
- `keywords` - Comma-separated keywords, or `keyword_list_id` - A saved keyword list
- `country` - Two-letter code, or `all` (then `keywords` or `keyword_list_id` is required)
- `target`, `mode`, `target_position` (`in_top10` or `in_top100`) - Keep keywords a site ranks for
- `volume_monthly_date_from`, `volume_monthly_date_to` - Required when selecting `volume_monthly_history`
- `select` (required), `where`, `order_by`, `limit`

**Response:**
```json
{"keywords": [{"keyword": "crm software", "volume": 33000, "difficulty": 87, "cpc": 1450, "traffic_potential": 52000, "parent_topic": "crm"}]}
```

`volume`, `difficulty`, `traffic_potential`, `global_volume`, `intents`, and `parent_volume` cost 10 units a row; `volume_monthly_history` costs 2 units per month. `cpc` is in USD cents.

#### Get Volume History

```bash
maton api '/ahrefs/v3/keywords-explorer/volume-history?keyword=crm%20software&country=us&date_from=2025-12-01&date_to=2026-12-01'
```

**Response:**
```json
{"metrics": [{"date": "2026-11-01", "volume": 31000}, {"date": "2026-12-01", "volume": 33000}]}
```

One keyword per request, one row per month at 2 units a row, so a year usually bills the 50-unit minimum. `keywords-explorer/volume-by-country` splits volume by country.

#### Find Matching Terms

```bash
maton api '/ahrefs/v3/keywords-explorer/matching-terms?keywords=crm&country=us&terms=questions&match_mode=terms&select=keyword,volume,difficulty&order_by=volume:desc&limit=20'
```

**Response:**
```json
{"keywords": [{"keyword": "what is crm", "volume": 18000, "difficulty": 72}]}
```

`terms` is `all` (default), `questions`, or `global` (includes translations); `match_mode` is `terms` (any order, default) or `phrase` (exact order); `limit` goes up to 150,000. The example costs 21 units a row (420 for 20 rows).

#### Find Related Terms and Search Suggestions

```bash
maton api '/ahrefs/v3/keywords-explorer/related-terms?keywords=crm%20software&country=us&terms=also_rank_for&view_for=top_10&select=keyword,volume&limit=20'
maton api '/ahrefs/v3/keywords-explorer/search-suggestions?keywords=crm&country=us&select=keyword,volume&limit=20'
```

For related terms, `terms` is `also_rank_for`, `also_talk_about`, or `all` (default) and `view_for` is `top_10` (default) or `top_100` ranking pages. Both return `keywords` in the same shape and at the same field costs as matching terms.

### SERP Overview

#### Get the SERP for a Keyword

```bash
maton api '/ahrefs/v3/serp-overview/serp-overview?keyword=crm%20software&country=us&top_positions=10&select=position,url,title,domain_rating,type'
```

**Query parameters:**
- `keyword` - Required, one keyword
- `country` - Required
- `date` - `YYYY-MM-DDThh:mm:ss`; returns the last SERP on or before it (default the latest)
- `top_positions` - Number of top organic positions (default all)
- `type` - Comma-separated SERP feature types to keep, such as `organic`, `paid_top`, `snippet`, `ai_overview`
- `comparison_countries` - Extra countries to report ranks in; add `country` to `select` to tell rows apart

**Response:**
```json
{"positions": [{"position": 1, "url": "https://example.com/crm", "title": "CRM Software | Example", "domain_rating": 72.0, "type": ["organic"]}]}
```

`traffic`, `value`, and `top_keyword_volume` cost 10 units a row and `refdomains` 5. `type` lists what each row is: an organic result, an ad, or a SERP feature.

### Rank Tracker

Rank Tracker reports and all `management/` endpoints are free. Rank Tracker `project_id` values come from `management/projects`.

#### List Projects

```bash
maton api '/ahrefs/v3/management/projects?has_keywords=true'
```

**Response:**
```json
{"projects": [{"project_id": "1234567", "project_name": "Example", "url": "example.com", "mode": "subdomains", "protocol": "both", "access": "shared", "owned_by": "you@example.com", "keyword_count": 120, "verified": true, "folder": {"id": 88, "name": "Clients"}}]}
```

Filter with `access` (`private` or `shared`), `owned_by` (an email), `project_id`, or `has_keywords`.

#### Get Rankings Overview

```bash
maton api '/ahrefs/v3/rank-tracker/overview?project_id={project_id}&device=desktop&date=2026-12-01&date_compared=2026-11-01&select=keyword,position,position_prev,volume,url&order_by=position:asc&limit=50'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"overviews": [{"keyword": "crm software", "position": 4, "position_prev": 6, "volume": 33000, "url": "https://example.com/crm"}]}
```

`project_id`, `device` (`desktop` or `mobile`), `date`, and `select` are required; `date_compared` fills the `_prev` and `_diff` columns. `tags`, `location`, `traffic`, and `serp_features` are also selectable.

#### Get Competitors Overview

```bash
maton api '/ahrefs/v3/rank-tracker/competitors-overview?project_id={project_id}&device=desktop&date=2026-12-01&select=keyword,volume,competitors_list&limit=50'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

Returns `keywords`, where `competitors_list` holds each tracked competitor's `url`, `position`, and previous values for that keyword. `rank-tracker/competitors-stats`, `competitors-pages`, and `competitors-domains` summarize the same data per competitor, page, and domain; `rank-tracker/serp-overview` returns the stored SERP for a tracked keyword.

#### Create a Project

```bash
maton api '/ahrefs/v3/management/projects' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"project_name": "Example", "url": "example.com", "mode": "subdomains", "protocol": "both", "access": "shared"}
JSON
```

`project_name`, `url`, `mode`, and `protocol` are required; `access` defaults to `private`, `owned_by` defaults to the key's owner, and `folder_id` files it in a folder. Returns `projects` with the new `project_id`.

#### Update or Delete a Project

```bash
maton api '/ahrefs/v3/management/update-project' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"project_id": 1234567, "name": "Example (US)", "access": "private", "folder": {"operation": "move", "folder_id": 88}}
JSON
```

At least one of `name` (1-255 characters), `access`, or `folder` is required. `folder` is `{"operation": "move", "folder_id": …}` or `{"operation": "remove"}` and applies before the access change; moving a project into a folder can make it visible to that folder's members. Returns the updated `project`.

```bash
maton api '/ahrefs/v3/management/projects?project_ids={project_id}' -X DELETE
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

`DELETE management/projects` deletes the comma-separated `project_ids` from the workspace.

#### List and Add Tracked Keywords

```bash
maton api '/ahrefs/v3/management/project-keywords?project_id={project_id}'
maton api '/ahrefs/v3/management/locations?country_code=us&us_state=ca'
maton api '/ahrefs/v3/management/project-keywords?project_id={project_id}' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"keywords": [{"keyword": "crm software", "tags": ["core"]}, {"keyword": "crm tools"}], "locations": [{"country": "us", "language": "en"}]}
JSON
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"keywords": [{"keyword": "crm software", "location": "United States", "location_id": 2840, "language": "English", "language_code": "en", "tags": ["core"]}]}
```

Every keyword is tracked in every listed location; each location needs `country` and may add `location_id` and `language` from `management/locations` (which needs `us_state` when `country_code=us`). `PUT management/project-keywords-delete` with `{"keywords": [{"keyword": …, "country": …}]}` stops tracking them, and `PUT management/project-keywords-tags` / `project-keywords-tags-delete` change their tags.

#### Add or Remove Competitors

```bash
maton api '/ahrefs/v3/management/project-competitors?project_id={project_id}'
maton api '/ahrefs/v3/management/project-competitors?project_id={project_id}' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"competitors": [{"url": "acme.example", "mode": "subdomains"}]}
JSON
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

Both return `competitors` as `{url, mode}`. `POST management/project-competitors-delete` with the same body removes them.

### Keyword Lists

#### List Keyword Lists and Their Keywords

```bash
maton api '/ahrefs/v3/management/keyword-lists?access=shared'
maton api '/ahrefs/v3/management/keyword-list-keywords?keyword_list_id={keyword_list_id}'
```

**Note:** `{keyword_list_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"keyword_lists": [{"keyword_list_id": 5521, "name": "CRM ideas", "location": "us", "countries": [], "keyword_count": 42, "access": "shared", "owned_by": "you@example.com", "folder_id": null}]}
```

Filter with `name` (exact, case-sensitive), `keyword_list_id`, `owned_by`, or `access`. `keyword-list-keywords` returns `{"keywords": [{"keyword": …}]}`. A list's ID can be passed as `keyword_list_id` to Keywords Explorer reports, which then always bill units.

#### Create a Keyword List

```bash
maton api '/ahrefs/v3/management/keyword-lists' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "CRM ideas", "location": "us", "keywords": ["crm software", "crm tools"], "access": "private"}
JSON
```

`name` and `location` (a country code, or `all` with up to 15 `countries`) are required; `all` and multi-country lists need Global Mode. Keywords are at most 255 characters each. Returns the new `keyword_list`.

#### Update or Delete a Keyword List

```bash
maton api '/ahrefs/v3/management/keyword-lists' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"keyword_list_id": 5521, "name": "CRM ideas 2027", "keywords": {"operation": "add", "keywords": ["crm pricing"]}}
JSON
```

`keywords.operation` is `add`, `remove`, or `replace` (an empty `replace` clears the list); omitted fields stay unchanged. Name, location, and keyword changes commit before `folder` and `access` changes and are not rolled back if those fail. `PUT management/keyword-list-keywords?keyword_list_id=…` and `PUT management/keyword-list-keywords-delete` with `{"keywords": [...]}` add or remove keywords directly.

```bash
maton api '/ahrefs/v3/management/keyword-lists?keyword_list_ids={keyword_list_id}' -X DELETE
```

**Note:** `{keyword_list_id}` stands for a real value; fill it in before sending the request.

`DELETE management/keyword-lists` deletes the comma-separated `keyword_list_ids`.

### Site Audit

#### Get Project Health Scores

```bash
maton api '/ahrefs/v3/site-audit/projects'
maton api '/ahrefs/v3/site-audit/projects?project_url=example.com'
```

**Response:**
```json
{"healthscores": [{"project_id": "7654321", "project_name": "Example", "target_url": "https://example.com/", "target_mode": "subdomains", "status": "Completed", "date": "2026-12-05T03:12:00Z", "health_score": 91, "total": 1840, "urls_with_errors": 42, "urls_with_warnings": 310, "urls_with_notices": 655}]}
```

Free. Filter with `project_id`, `project_name`, or `project_url`; `date` (`YYYY-MM-DDThh:mm:ss`) picks the last crawl finished before it. `status` is `Completed`, `Stopped`, `Error`, or `In_progress`.

#### List Issues

```bash
maton api '/ahrefs/v3/site-audit/issues?project_id={project_id}'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"issues": [{"name": "404 page", "category": "Internal pages", "importance": "Error", "crawled": 18, "new": 2, "added": 3, "removed": 1, "missing": 0, "change": 2, "is_indexable": false}]}
```

Costs 50 units a request. `date_compared` fills the change columns against an earlier crawl. A project with no finished crawl answers `400` (run a crawl first). `importance` is `Error`, `Warning`, or `Notice`.

#### Explore Crawled Pages

```bash
maton api '/ahrefs/v3/site-audit/page-explorer?project_id={project_id}&issue_id={issue_id}&select=url,http_code,title,depth,compliant&limit=100&offset=0'
```

**Note:** `{project_id}` and `{issue_id}` stand for real values; fill them in before sending the request.

**Response:**
```json
{"pages": [{"url": "https://example.com/old-page", "http_code": 404, "title": ["Old page"], "depth": 3, "compliant": false}]}
```

Costs 50 units a request and works only on projects with verified ownership. `issue_id` (an `issue_id` from List Issues) keeps the affected URLs; `filter_mode` (`added`, `new`, `removed`, `missing`, `no_change`) compares with `date_compared`; paginate with `offset` and `limit`. `order_by` takes one `field:asc|desc`. `site-audit/page-content` returns a crawled page's content.

### Brand Radar

Brand Radar reports take `data_source` (required, comma-separated: `chatgpt`, `google_ai_overviews`, `google_ai_mode`, `gemini`, `perplexity`, `copilot`, `grok`, and others; `claude` works only with custom prompts), `brand` and `competitors` (comma-separated names), `country`, and `report_id`. `prompts=custom` uses a saved report's own prompts and is free but needs `report_id`; `prompts=ahrefs` bills per row with the 50-unit minimum, and omitting `prompts` uses both.

#### Get Mentions Overview

```bash
maton api '/ahrefs/v3/brand-radar/mentions-overview?brand=Example&competitors=Acme&data_source=chatgpt,perplexity&country=us&select=brand,entity_type,total,only_target_brand'
```

**Response:**
```json
{"metrics": [{"brand": "Example", "entity_type": "target", "total": 1240, "only_target_brand": 610}, {"brand": "Acme", "entity_type": "competitor", "total": 980, "only_target_brand": 0}]}
```

`entity_type` is `target`, `competitor`, or `aggregate`. `brand-radar/sov-overview` returns `share_of_voice` per brand; mentions, impressions, citations, and share of voice each have an overview and a `-history` report. Most also have a `POST` form (citations reports are `POST` only) taking `brands`/`competitors` as `[{"names": [...]}]` and a `content_filter`.

#### List AI Responses

```bash
maton api '/ahrefs/v3/brand-radar/ai-responses?brand=Example&data_source=chatgpt&country=us&select=question,response,links,volume&order_by=volume&limit=10'
```

**Response:**
```json
{"ai_responses": [{"question": "best crm for small business", "response": "…", "links": [{"url": "https://example.com/crm", "title": "CRM Software | Example"}], "volume": 1900}]}
```

`order_by` is `relevance` (default) or `volume`. With Ahrefs prompts, `response`, `links`, and `volume` cost 10 units a row each. `date` and `date_compared` (strictly earlier) fill `status` with `new`, `lost`, or `no_change` per prompt. `GET management/brand-radar-reports` lists saved reports and their `report_id`; `POST`, `PATCH`, and `DELETE management/brand-radar-reports` create, change, and delete them, where `prompts_frequency` sets how often custom prompts run per data source.

### More Endpoints

The connection reaches the rest of the Ahrefs API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/ahrefs#permissions. They include further Site Explorer reports (broken backlinks, linked domains and anchors, outlinks stats, paid pages, pages by backlinks, internal links or traffic, metrics by country, total search volume history, AI responses count), Traffic Analytics reports such as `POST site-explorer/traffic-metrics` and `traffic-sources`, competitive analysis (`POST competitive-analysis/content-gap`, `link-intersect-refdomains`, `link-intersect-refpages`), Content Helper topics, Web Analytics and Bot Analytics, GSC Insights, Brand Radar cited pages, cited domains, topics, and custom prompts (`management/brand-radar-prompts`), and Social Media channels, posts, and metrics, where `POST social-media/post` drafts, schedules, or publishes a post on connected channels, and `PATCH` and `DELETE` change or delete drafts and scheduled posts.

### Notes

- **Units:** a request costs `max(50, per-row cost × rows)`, where each distinct field across `select`, `where`, and `order_by` adds 1 unit per row (5 or 10 for some). Responses carry `x-api-units-cost-total` (the expected cost), `x-api-units-cost-total-actual` (what was charged; cached responses with `x-api-cache: hit` cost nothing), and `x-api-rows`. Queries against `ahrefs.com`, `yep.com`, or `firehose.com` (or the keywords `ahrefs`, `yep`, `firehose`) are free with `limit` up to 100, which makes them good for trying a report; any other target or keyword makes the query billable.
- **Errors:** a JSON body with an `error` message; `400` a bad parameter, `401` a wrong key, `403` the API unit limit reached, `429` rate limited.
- **Rate limits:** 60 requests a minute, and Ahrefs can throttle sooner under load.

### Resources

- [Ahrefs API documentation](https://docs.ahrefs.com/)
- [Ahrefs connection guide](https://www.maton.ai/docs/connections/ahrefs)
- [Maton CLI Manual](https://cli.maton.ai/manual)
