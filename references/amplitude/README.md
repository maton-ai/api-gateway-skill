# Amplitude

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `amplitude`
**Upstream base URL:** `amplitude.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `amplitude.com/api/2/events/list`
- Gateway: `api.maton.ai/amplitude/api/2/events/list`

The gateway sends each path to the right Amplitude host for the connection's region: `amplitude.com` (EU `analytics.eu.amplitude.com`) for the REST APIs, `api2.amplitude.com` (EU `api.eu.amplitude.com`) for `/2/httpapi`, `/batch`, `/identify`, and `/groupidentify`, `api.amplitude.com` for `/attribution`, and `data-api.amplitude.com` for Lookup Table v2 (`/api/3/lookup_table`). EU projects use the same gateway paths.

The connection holds one project's API key and secret key, from the project's settings in Amplitude, and its data region. Reads use HTTP Basic auth with both keys; the ingestion endpoints get the API key in the body. The connection's metadata holds the `region` host.

### Events

#### List Event Types

```bash
maton api '/amplitude/api/2/events/list'
```

**Response:**
```json
{
  "data": [
    {"id": 914697253, "name": "Signed Up", "value": "Signed Up", "display": "Signed Up", "totals": 7, "totals_delta": 0, "hidden": false, "deleted": false, "non_active": false}
  ]
}
```

`totals` is this week's count. Use `value` as `event_type` in chart queries.

#### Event Segmentation

```bash
maton api '/amplitude/api/2/events/segmentation?e=%7B%22event_type%22%3A%22_active%22%7D&start=20261101&end=20261130'
maton api '/amplitude/api/2/events/segmentation?e=%7B%22event_type%22%3A%22_all%22%2C%22group_by%22%3A%5B%7B%22type%22%3A%22user%22%2C%22value%22%3A%22plan%22%7D%5D%7D&m=totals&start=20261201&end=20261206'
```

The second `e` decodes to `{"event_type": "_all", "group_by": [{"type": "user", "value": "plan"}]}`.

**Query parameters:**
- `e` - URL-encoded JSON event: `event_type` (a name, `_active`, `_new`, or `_all`), optional `filters` and `group_by` on `user` or `event` properties
- `start`, `end` - `YYYYMMDD`
- `m` - Metric: `uniques` (default), `totals`, `pct_dau`, `average`, `sums`, `value_avg`, or `formula`
- `i` - Interval: `1` daily (default), `7` weekly, `30` monthly, `-300000` realtime, `-3600000` hourly
- `s` - URL-encoded JSON segment filters on user properties
- `limit` - Group-by values to return, up to 1,000

**Response:**
```json
{
  "data": {
    "series": [[0, 0, 0, 0, 0, 10], [0, 0, 0, 0, 0, 3]],
    "seriesCollapsed": [[{"setId": "", "value": 10}], [{"setId": "", "value": 3}]],
    "seriesLabels": [[0, "pro"], [0, "(none)"]],
    "xValues": ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
  },
  "novaCost": 6,
  "wasCached": false
}
```

`series` holds one row per group, aligned with `xValues`; `seriesCollapsed` is the total over the range. A property that doesn't exist returns `400` "Invalid chart definition" with `reason: event_property_not_found` or `user_property_not_found`.

#### Funnels

```bash
maton api '/amplitude/api/2/funnels?e=%7B%22event_type%22%3A%22Signed%20Up%22%7D&e=%7B%22event_type%22%3A%22Created%20Project%22%7D&start=20261101&end=20261205'
```

Repeat `e` once per step, in order. `mode` is `ordered` (default), `unordered`, or `sequential`; `cs` is the conversion window in seconds. `data` has one entry per segment with each step's counts; with no matching users it is empty.

#### Retention

```bash
maton api '/amplitude/api/2/retention?se=%7B%22event_type%22%3A%22_new%22%7D&re=%7B%22event_type%22%3A%22_all%22%7D&start=20261101&end=20261205'
```

**Response:**
```json
{"data": {"series": [{"values": {"Dec 01, 2026": [{"count": 12, "outof": 40, "incomplete": false}]}}]}}
```

`se` is the starting event and `re` the returning one. `rm` sets the method (`bracket`, `rolling`, or N-day by default); each date's list is day 0, 1, 2, and so on.

#### Active Users, Sessions, Revenue, and Realtime

```bash
maton api '/amplitude/api/2/users?start=20261101&end=20261205&m=active'
maton api '/amplitude/api/2/sessions/length?start=20261101&end=20261205'
maton api '/amplitude/api/2/revenue/ltv?start=20261101&end=20261205'
maton api '/amplitude/api/2/realtime'
```

**Response** (`users`):
```json
{"data": {"xValues": ["2026-11-01", "2026-11-02"], "series": [[4, 6]], "seriesCollapsed": [[9]], "seriesLabels": [0]}}
```

`users` takes `m=active` or `new`. `sessions/average`, `sessions/peruser`, and `composition` (with `p` set to a user property) take the same `start` and `end`. `realtime` returns 5-minute buckets for today and yesterday.

#### Saved Charts

```bash
maton api '/amplitude/api/3/chart/{chart_id}/query'
maton api '/amplitude/api/3/chart/{chart_id}/csv'
```

**Note:** `{chart_id}` stands for a real value; fill it in before sending the request.

The chart ID is the last part of the chart's URL in Amplitude (`/chart/abc123`). `query` returns the same shape as the chart's REST endpoint; `csv` returns what the chart's export shows.

### Users

#### Find a User

```bash
maton api '/amplitude/api/2/usersearch?user=sam@example.com'
```

**Response:**
```json
{"type": "match_user_prefix", "matches": [{"user_id": "user-123", "amplitude_id": 1805045796662, "last_seen": null}]}
```

`user` matches a user ID, device ID, or Amplitude ID, or a prefix of a user ID.

#### User Activity

```bash
maton api '/amplitude/api/2/useractivity?user={amplitude_id}&limit=50'
```

**Note:** `{amplitude_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "events": [
    {
      "event_type": "Signed Up",
      "event_time": "2026-12-06 10:06:49.596000",
      "user_id": "user-123",
      "amplitude_id": 1805045796662,
      "device_id": "afe0a852-8292-5653-92ea-6a1fac7c2763",
      "event_properties": {"plan": "pro"},
      "user_properties": {"plan": "pro"},
      "platform": null,
      "country": null,
      "library": "http/2.0"
    }
  ],
  "userData": {"user_id": "user-123", "canonical_amplitude_id": 1805045796662, "properties": {"plan": "pro"}, "revenue": "0.0", "purchases": "0", "num_events": 13, "num_sessions": 0, "device_ids": ["afe0a852-8292-5653-92ea-6a1fac7c2763"], "first_used": "2026-12-06", "last_used": "2026-12-06"}
}
```

`user` takes the Amplitude ID from [Find a User](#find-a-user), not the user ID. `offset` and `limit` (up to 1,000) page through events, newest first by default; `direction=earliest` reverses that.

### Export

```bash
maton api '/amplitude/api/2/export?start=20261201T00&end=20261201T23' > events.zip
```

Returns `application/zip`: gzipped JSON files, one event per line. `start` and `end` are `YYYYMMDDTHH` hours in UTC, and a range can cover up to 365 days. An hour with no events returns `404`. Exports are personal data; write them only where the user asked.

### Taxonomy

#### Event Types and Properties

```bash
maton api '/amplitude/api/2/taxonomy/event'
maton api '/amplitude/api/2/taxonomy/event/{event_type}'
maton api '/amplitude/api/2/taxonomy/event-property?event_type=Signed%20Up'
maton api '/amplitude/api/2/taxonomy/user-property'
maton api '/amplitude/api/2/taxonomy/group-property'
```

**Note:** `{event_type}` stands for a real value; fill it in before sending the request.

**Response** (one event type):
```json
{"success": true, "data": {"event_type": "Signed Up", "description": "", "display_name": null, "category": null, "tags": [], "is_active": true, "owner": "", "is_hidden_from_dropdowns": false}}
```

User properties come back as `{"user_property": "plan", "type": "any", "enum_values": null, "is_array_type": false, "is_hidden": false}`; group properties set through `groupidentify` start with `gp:`.

#### Categories

```bash
maton api '/amplitude/api/2/taxonomy/category'
maton api '/amplitude/api/2/taxonomy/category' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'FORM'
category_name=Onboarding
FORM
maton api '/amplitude/api/2/taxonomy/category/{category_id}' -X DELETE
```

**Note:** `{category_id}` stands for a real value; fill it in before sending the request.

**Response** (list):
```json
{"success": true, "data": [{"id": 2353577, "name": "Onboarding"}]}
```

Taxonomy writes take form bodies, not JSON (`400` "Invalid JSON" otherwise) and return `{"success": true}`. `POST`, `PUT`, and `DELETE` on `taxonomy/event`, `event-property`, `user-property`, and `group-property` create, change, and delete definitions the same way, and `.../restore` brings back a deleted one; deleting a definition hides it from every chart in the project.

### Annotations and Releases

#### List Annotations

```bash
maton api '/amplitude/api/3/annotations'
maton api '/amplitude/api/3/annotation-categories'
```

**Response** (`annotation-categories`):
```json
{"data": [{"id": 1, "category": "Uncategorized"}]}
```

#### Create an Annotation

```bash
maton api '/amplitude/api/3/annotations' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"start": "2026-12-05T00:00:00Z", "label": "Pricing page launch", "details": "New plans live", "category_id": 1}
JSON
```

**Response:**
```json
{"data": {"id": 976691, "start": "2026-12-05T00:00:00+00:00", "end": null, "label": "Pricing page launch", "details": "New plans live", "category": {"id": 1, "category": "Uncategorized"}, "chart_id": null}}
```

`start` is required; `end` makes it a range and `chart_id` pins it to one chart. `PUT api/3/annotations/{annotation_id}` with the fields to change updates it, and `DELETE` removes it (`{"success": true}`). Annotations show on every chart in the project.

`POST api/2/release` records a release (`version`, `release_start`, `title`, `description`, `platforms`), which also appears on charts.

### Cohorts

```bash
maton api '/amplitude/api/3/cohorts'
maton api '/amplitude/api/3/cohorts/usage'
maton api '/amplitude/api/5/cohorts/request/{cohort_id}'
```

**Note:** `{cohort_id}` stands for a real value; fill it in before sending the request.

**Response** (`usage`):
```json
{"rest_download": {"limit": 500, "usage": 0, "resets_at": "2027-01-01T00:00:00"}}
```

A download is a job: `api/5/cohorts/request/{cohort_id}` returns a `request_id`, `api/5/cohorts/request-status/{request_id}` reports progress, and `api/5/cohorts/request/{request_id}/file` returns the members once it's done. Each download counts against `rest_download`. `POST api/3/cohorts/upload` creates a cohort from IDs and `POST api/3/cohorts/membership` adds or removes members; both change what every chart using the cohort shows.

### Send Data

#### Send Events

```bash
maton api '/amplitude/2/httpapi' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"events": [{"user_id": "user-123", "event_type": "Signed Up", "event_properties": {"plan": "pro"}}]}
JSON
```

**Response:**
```json
{"code": 200, "server_upload_time": 1796517914689, "payload_size_bytes": 127, "events_ingested": 1}
```

Don't include `api_key`: the gateway adds the connection's key to the body. Each event needs `event_type` and a `user_id` or `device_id`; `time` (epoch ms), `user_properties`, and `insert_id` (for deduplication) are optional. `POST batch` takes the same body for large backfills. Sent events can't be deleted.

#### Set User Properties

```bash
maton api '/amplitude/identify' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'FORM'
identification=%5B%7B%22user_id%22%3A%22user-123%22%2C%22user_properties%22%3A%7B%22%24set%22%3A%7B%22plan%22%3A%22pro%22%7D%7D%7D%5D
FORM
```

The form value decodes to `[{"user_id": "user-123", "user_properties": {"$set": {"plan": "pro"}}}]`. Returns `success` as plain text. `user_properties` takes `$set`, `$setOnce`, `$add`, `$append`, and `$unset`. `POST groupidentify` sets group properties with `identification=[{"group_type": "company", "group_value": "Acme", "group_properties": {...}}]`.

### User Deletion

```bash
maton api '/amplitude/api/2/deletions/users?start_day=2026-11-01&end_day=2026-12-06'
maton api '/amplitude/api/2/deletions/users' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"user_ids": ["user-123"], "requester": "you@example.com", "ignore_invalid_id": "true"}
JSON
```

The `GET` lists deletion jobs scheduled in the range (`[]` when there are none). The `POST` schedules a job that permanently erases those users' data when it runs; until then `DELETE api/2/deletions/users/{amplitude_id}/{job_date}` takes a user out of the job.

### Lookup Tables

```bash
maton api '/amplitude/api/3/lookup_table'
```

Lookup Table v2 (`api/3/lookup_table`) returns `403` "Forbidden resource" unless the project's plan includes lookup tables; `api/2/lookup_table` only accepts calls on a single table (`api/2/lookup_table/{name}`).

### More Endpoints

The connection reaches the rest of the Amplitude API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/amplitude#permissions. They include session averages, attribution events (`POST attribution`), and lookup table CSVs.

### Notes

- **Not available:** the User Profile API, Agent Analytics export, SCIM, User Management, Experiment, and User Privacy v2 use other keys or tokens and aren't part of this connection.
- **Errors:** `400` a bad parameter or body, `403` "Invalid API/Secret Key combination" (wrong secret key or region), `404` not found, `429` rate limited.
- **Rate limits:** Dashboard REST allows 5 concurrent requests per project and a cost budget per hour; `useractivity` and `usersearch` allow 360 requests an hour; Export allows 4 concurrent and 360 an hour; HTTP V2 accepts 2,000 events and 1 MB per request.

### Resources

- [Amplitude API reference](https://amplitude.com/docs/apis)
- [Amplitude connection guide](https://www.maton.ai/docs/connections/amplitude)
- [Maton CLI Manual](https://cli.maton.ai/manual)
