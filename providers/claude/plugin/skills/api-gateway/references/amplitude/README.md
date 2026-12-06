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

### Events and Charts

```bash
maton api '/amplitude/api/2/events/list'
maton api '/amplitude/api/2/events/segmentation?e=%7B%22event_type%22%3A%22_active%22%7D&start=20261101&end=20261130'
maton api '/amplitude/api/3/chart/{chart_id}/query'
```

**Response** (`events/list`):
```json
{"data": [{"name": "Sign Up", "totals": 1284, "value": "Sign Up", "hidden": false, "deleted": false}]}
```

`e` is a URL-encoded JSON event definition; dates are `YYYYMMDD`. `funnels`, `retention`, `users`, `sessions/*`, `composition`, and `revenue/ltv` take the same `start` and `end`.

### Users and Export

```bash
maton api '/amplitude/api/2/usersearch?user=sam@example.com'
maton api '/amplitude/api/2/useractivity?user={amplitude_id}'
maton api '/amplitude/api/2/export?start=20261201T00&end=20261201T23' > events.zip
```

The export is a zip of gzipped JSON files, one event per line, and a range can cover up to 365 days.

### Taxonomy and Annotations

```bash
maton api '/amplitude/api/2/taxonomy/event'
maton api '/amplitude/api/2/taxonomy/event-property?event_type=Signed%20Up'
maton api '/amplitude/api/3/annotations'
```

### Send Events

```bash
maton api '/amplitude/2/httpapi' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"events": [{"user_id": "user-123", "event_type": "Signed Up", "event_properties": {"plan": "pro"}}]}
JSON
```

**Response:**
```json
{"code": 200, "server_upload_time": 1796517914689, "payload_size_bytes": 127, "events_ingested": 1}
```

Don't include `api_key`: the gateway adds the connection's key to the body. `/2/httpapi` and `/batch` take a JSON object; `/identify`, `/groupidentify`, and `/attribution` take a form body.

### Notes

- **Not available:** the User Profile API, Agent Analytics export, SCIM, User Management, Experiment, and User Privacy v2 use other keys or tokens and aren't part of this connection.
- **Errors:** `400` a bad parameter or body, `403` "Invalid API/Secret Key combination" (wrong secret key or region), `404` not found, `429` rate limited.
- **Rate limits:** Dashboard REST allows 5 concurrent requests per project and a cost budget per hour; `useractivity` and `usersearch` allow 360 requests an hour; Export allows 4 concurrent and 360 an hour; HTTP V2 accepts 2,000 events and 1 MB per request.

### Resources

- [Amplitude API reference](https://amplitude.com/docs/apis)
- [Amplitude connection guide](https://www.maton.ai/docs/connections/amplitude)
- [Maton CLI Manual](https://cli.maton.ai/manual)
