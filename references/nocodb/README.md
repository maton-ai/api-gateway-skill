# NocoDB

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `nocodb`
**Upstream base URL:** `app.nocodb.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `app.nocodb.com/api/v3/meta/workspaces`
- Gateway: `api.maton.ai/nocodb/api/v3/meta/workspaces`

For a self-hosted server, the connection's server URL replaces `app.nocodb.com`, so the gateway path is the same. The server must resolve to a public address and serve HTTPS.

The connection holds a NocoDB API token, from the account menu → API Tokens, and the server domain for self-hosted NocoDB. The gateway sends the token in the `xc-token` header. A token's permissions can be limited by category; a token limited to records can read and write records but gets `403` on table and base metadata. The connection's metadata holds the token's `user_id`, `email`, and `name`, and the server `host`.

### Workspaces, Bases, and Tables

```bash
maton api '/nocodb/api/v3/meta/workspaces'
maton api '/nocodb/api/v3/meta/workspaces/{workspace_id}/bases'
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables'
```

**Response** (`workspaces`):
```json
{"list": [{"id": "wabc1234", "title": "Acme"}]}
```

### Records

```bash
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/records?pageSize=25'
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/records' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
[{"fields": {"Name": "Sam Park", "Status": "Active"}}]
JSON
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/records' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
[{"id": 1, "fields": {"Status": "Inactive"}}]
JSON
```

**Response** (list):
```json
{"records": [{"id": 1, "fields": {"Name": "Sam Park", "Status": "Active"}}], "next": "https://app.nocodb.com/api/v3/data/{base_id}/{table_id}/records?page=2&pageSize=25"}
```

`where` filters, such as `where=(Status,eq,Active)`, and `sort=-CreatedAt` narrow and order the list. `DELETE` on the same path with `[{"id": 1}]` deletes records.

### Fields, Views, and Comments

```bash
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables/{table_id}'
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables/{table_id}/views'
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables/{table_id}/records/{record_id}/comments'
```

### Notes

- **API versions:** v3 (`/api/v3/...`) is current. v2 record endpoints (`/api/v2/tables/{table_id}/records`) and `GET /api/v1/auth/user/me` still work.
- **Pagination:** v3 lists return `next` as a full NocoDB URL; call its path and query through the gateway (`/nocodb/api/v3/data/...?page=2&pageSize=25`) instead of the URL itself. v2 lists return `pageInfo` with `page`, `pageSize`, and `isLastPage`.
- **Errors:** `400` invalid input, `401` a wrong token, `403` a token without permission for the call, `404` not found, `429` rate limited.
- **Rate limits:** 5 requests a second per user, shared by all of that user's tokens; a `429` carries `Retry-After`.

### Resources

- [NocoDB REST API](https://nocodb.com/docs/product-docs/developer-resources/rest-apis)
- [NocoDB connection guide](https://www.maton.ai/docs/connections/nocodb)
- [Maton CLI Manual](https://cli.maton.ai/manual)
