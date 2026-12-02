# Cloudflare

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `cloudflare`
**Upstream base URL:** `api.cloudflare.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.cloudflare.com/client/v4/zones`
- Gateway: `api.maton.ai/cloudflare/client/v4/zones`

The connection holds a Cloudflare API token, sent as a Bearer token. Two kinds work:

- **User API token** — My Profile → API Tokens (https://dash.cloudflare.com/profile/api-tokens). Acts as the user, limited to the permissions and accounts or zones chosen for it; it can span several accounts and stops working if the user leaves them.
- **Account API token** — Manage Account → Account API Tokens. Owned by the account rather than a person, so it keeps working when people leave; it covers one account. User-level endpoints (`user`, `memberships`, `user/tokens/verify`) don't accept it, and a few products don't support account tokens yet: Page Rules, Registrar, Turnstile, Super Bot Fight Mode, Zero Trust Client Platform, and Intel.

The legacy Global API key and the Origin CA key aren't supported. The token reaches only what its permissions allow; a missing permission returns `401` or `403` with code `10000` `Authentication error`, which means the token lacks that permission, not that it stopped working. The connection's metadata names the first account the token can reach (`account_id`, `account_name`), read from `client/v4/accounts`.

Paths start with `client/v4/`. Responses share one envelope: `success`, `errors` (each `code` and `message`), `messages`, `result`, and on lists `result_info` (`page`, `per_page`, `count`, `total_count`, `total_pages`, or a `cursor`).

### Accounts and Tokens

#### List Accounts

```bash
maton api '/cloudflare/client/v4/accounts'
```

**Response:**
```json
{
  "result": [
    {
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "name": "Acme's Account",
      "type": "standard",
      "settings": {"enforce_twofactor": false},
      "created_on": "2026-01-15T10:20:30.000000Z"
    }
  ],
  "result_info": {"page": 1, "per_page": 20, "total_pages": 1, "count": 1, "total_count": 1},
  "success": true,
  "errors": [],
  "messages": []
}
```

Start here: account-level paths take the `id` as `{account_id}`.

#### Verify the Token

```bash
maton api '/cloudflare/client/v4/user/tokens/verify'
maton api '/cloudflare/client/v4/accounts/{account_id}/tokens/verify'
```

The first verifies a user token, the second an account token; each returns `{"id": "...", "status": "active"}` for its own kind and `401` code `1000` `Invalid API Token` for the other.

#### Members

```bash
maton api '/cloudflare/client/v4/accounts/{account_id}/members?per_page=50'
```

### Zones and DNS

#### List Zones

```bash
maton api '/cloudflare/client/v4/zones?per_page=50'
```

**Query parameters:** `name` (domain), `status`, `account.id`, `page`, `per_page` (up to 50), `order`, `direction`. Each zone's `id` is the `{zone_id}` for zone-level paths; `GET client/v4/zones/{zone_id}` returns one zone with its plan, name servers, and status.

#### List DNS Records

```bash
maton api '/cloudflare/client/v4/zones/{zone_id}/dns_records?type=A&per_page=100'
```

**Query parameters:** `type`, `name` (also `name.contains`, `name.startswith`, …), `content`, `proxied`, `comment`, `tag`, `search`, `match` (`all` or `any`), `page`, `per_page`.

**Response:**
```json
{
  "result": [
    {
      "id": "372e67954025e0ba6aaa6d586b9e0b59",
      "name": "www.example.com",
      "type": "A",
      "content": "198.51.100.4",
      "proxied": true,
      "ttl": 1,
      "comment": null,
      "tags": [],
      "created_on": "2026-03-01T05:20:00.12345Z",
      "modified_on": "2026-03-01T05:20:00.12345Z"
    }
  ],
  "result_info": {"page": 1, "per_page": 100, "count": 1, "total_count": 1, "total_pages": 1},
  "success": true,
  "errors": [],
  "messages": []
}
```

`GET .../dns_records/export` returns the zone as a BIND file.

#### Create, Update, Delete a DNS Record

```bash
maton api '/cloudflare/client/v4/zones/{zone_id}/dns_records' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"type": "CNAME", "name": "docs.example.com", "content": "example.pages.dev", "proxied": true, "ttl": 1, "comment": "Docs site"}
JSON
```

`PATCH .../dns_records/{dns_record_id}` changes some fields, `PUT` replaces the record, `DELETE` removes it, and `POST .../dns_records/batch` applies `deletes`, `patches`, `puts`, and `posts` in one call. `ttl` `1` means automatic.

#### Purge Cache

```bash
maton api '/cloudflare/client/v4/zones/{zone_id}/purge_cache' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"files": ["https://www.example.com/styles.css"]}
JSON
```

Purge by `files`, `tags`, `hosts`, or `prefixes`, or everything with `{"purge_everything": true}` (confirm that one explicitly: every visitor hits the origin until the cache refills).

#### Zone Settings

```bash
maton api '/cloudflare/client/v4/zones/{zone_id}/settings'
maton api '/cloudflare/client/v4/zones/{zone_id}/settings/always_use_https' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"value": "on"}
JSON
```

### Workers

#### List Workers

```bash
maton api '/cloudflare/client/v4/accounts/{account_id}/workers/scripts'
```

Returns each script's `id` (name), `created_on`, `modified_on`, handlers, and compatibility settings. Per script: `GET .../workers/scripts/{script_name}/settings`, `.../versions`, `.../deployments`, `.../schedules` (cron triggers), and `.../secrets` (names only; values are never returned).

Uploading a script (`PUT .../workers/scripts/{script_name}`) is a multipart request with a `metadata` part and the module files; deploying it serves the code to live traffic.

### Storage

#### Workers KV

```bash
maton api '/cloudflare/client/v4/accounts/{account_id}/storage/kv/namespaces'
maton api '/cloudflare/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/keys?limit=100'
maton api '/cloudflare/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/values/{key_name}'
```

```bash
maton api '/cloudflare/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/bulk' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
[{"key": "greeting", "value": "hello"}]
JSON
```

`POST .../storage/kv/namespaces` (`{"title": "..."}`) creates a namespace, `PUT .../namespaces/{namespace_id}` renames it, `DELETE` removes it with all its keys; `POST .../bulk/get` reads up to 100 keys at once. Key lists page with `cursor`.

#### D1

```bash
maton api '/cloudflare/client/v4/accounts/{account_id}/d1/database'
maton api '/cloudflare/client/v4/accounts/{account_id}/d1/database/{database_id}/query' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"sql": "SELECT id, name FROM customers WHERE country = ? LIMIT 10", "params": ["DE"]}
JSON
```

**Response:**
```json
{
  "result": [
    {
      "results": [{"id": 1, "name": "Ada"}],
      "success": true,
      "meta": {"changes": 0, "duration": 0.21, "rows_read": 1, "rows_written": 0}
    }
  ],
  "success": true,
  "errors": [],
  "messages": []
}
```

Pass values in `params`, never by building the SQL string from untrusted text. `POST .../d1/database` (`{"name": "..."}`) creates a database and `DELETE .../d1/database/{database_id}` deletes it.

#### R2

```bash
maton api '/cloudflare/client/v4/accounts/{account_id}/r2/buckets'
```

Lists buckets (R2 must be enabled in the dashboard first, otherwise `403` code `10042`). Objects themselves are read and written through R2's S3-compatible endpoint, not this API.

### Pages

```bash
maton api '/cloudflare/client/v4/accounts/{account_id}/pages/projects'
maton api '/cloudflare/client/v4/accounts/{account_id}/pages/projects/{project_name}/deployments'
```

Projects carry their build settings, domains, and environment variables (secret values are not returned). `POST .../deployments/{deployment_id}/retry` and `.../rollback` redeploy; both go live.

### Other Products

Every Cloudflare product with an API is reachable under `client/v4/` with the same envelope: analytics, rulesets and WAF (`zones/{zone_id}/rulesets`), SSL/TLS and certificates, load balancers, Zero Trust (`accounts/{account_id}/access/*`, `gateway/*`, `devices/*`), tunnels (`accounts/{account_id}/cfd_tunnel`), Stream, Images, Queues, Vectorize, AI Gateway, Workers AI, email routing, Radar (`client/v4/radar/*`, public internet data), and audit logs (`accounts/{account_id}/audit_logs`). Check the API reference for an endpoint's path and the token permission it needs.

### Notes

- **Errors:** `success` is `false` with `errors[].code`. `401`/`403` code `10000` — the token lacks the permission or the resource isn't in its scope; `403` code `9109` on a user endpoint — an account token (use account-level paths); `400` code `6003`/`6111` — a malformed or missing token; `404` code `7003`/`7000` — wrong ID or path; `429` — rate limited.
- **Pagination:** `page` and `per_page`, with totals in `result_info`; some lists (DNS records, KV keys, R2) use `cursor` instead.
- **IDs:** accounts, zones, and most resources use 32-character hex IDs; Workers and Pages use names.
- **Rate limits:** 1,200 requests per 5 minutes per user across the API, with lower limits on some endpoints; a `429` means wait before retrying.

### Resources

- [Cloudflare API reference](https://developers.cloudflare.com/api/)
- [Create an API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)
- [Account API tokens](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/)
- [Maton CLI Manual](https://cli.maton.ai/manual)
