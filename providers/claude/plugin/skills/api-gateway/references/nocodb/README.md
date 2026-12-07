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

### Account

#### Get the Token's User

```bash
maton api '/nocodb/api/v1/auth/user/me'
```

**Response:**
```json
{
  "id": "usabc1234",
  "email": "you@example.com",
  "display_name": "Alex Lee",
  "is_api_token": true,
  "api_token_meta": {
    "scope": {"resource_type": "all", "resource_id": "*"},
    "permissions": {"categories": {"records": "write", "tables": "write", "fields": "write", "views": "write", "comments": "write", "webhooks": "write", "base": "write", "users": "write"}}
  }
}
```

`api_token_meta.permissions.categories` shows what the token may do per category (`read`, `write`, or absent).

### Workspaces and Bases

#### List Workspaces

```bash
maton api '/nocodb/api/v3/meta/workspaces'
```

**Response:**
```json
{"list": [{"id": "wabc1234", "title": "Acme"}]}
```

#### List Bases

```bash
maton api '/nocodb/api/v3/meta/workspaces/{workspace_id}/bases'
maton api '/nocodb/api/v3/meta/bases/{base_id}'
```

**Note:** `{workspace_id}` and `{base_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "list": [
    {"id": "pabc1234", "title": "CRM", "workspace_id": "wabc1234", "meta": {"icon_color": "#36BFFF"}, "created_at": "2026-12-05 15:16:36.641+00:00"}
  ],
  "pageInfo": {"totalRows": 1, "page": 1, "pageSize": 1, "isFirstPage": true, "isLastPage": true}
}
```

`POST api/v3/meta/workspaces/{workspace_id}/bases` with `title` creates a base; `PATCH` and `DELETE api/v3/meta/bases/{base_id}` rename or delete one.

### Tables and Fields

#### List Tables

```bash
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables'
```

**Note:** `{base_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"list": [{"id": "mabc1234", "title": "Contacts", "base_id": "pabc1234", "workspace_id": "wabc1234", "meta": {}}]}
```

#### Get a Table and Its Fields

```bash
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables/{table_id}'
```

**Note:** `{base_id}` and `{table_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "id": "mabc1234",
  "title": "Contacts",
  "base_id": "pabc1234",
  "display_field_id": "cname123",
  "views": [{"id": "vwabc1234", "title": "Contacts", "view_type": "grid"}],
  "fields": [
    {"id": "cid12345", "title": "Id", "type": "ID"},
    {"id": "cname123", "title": "Name", "type": "SingleLineText"},
    {"id": "cstat123", "title": "Status", "type": "SingleSelect", "options": {"choices": [{"title": "Active", "color": "#cfdffe"}, {"title": "Inactive", "color": "#d0f1fd"}]}},
    {"id": "cscor123", "title": "Score", "type": "Number"}
  ]
}
```

Field titles are what record `fields` use as keys. `type` includes `SingleLineText`, `LongText`, `Number`, `Decimal`, `Checkbox`, `SingleSelect`, `MultiSelect`, `Date`, `DateTime`, `Email`, `URL`, `Attachment`, `Links`, and `User`.

#### Create a Table

```bash
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Contacts", "fields": [{"title": "Name", "type": "SingleLineText"}, {"title": "Status", "type": "SingleSelect", "options": {"choices": [{"title": "Active"}, {"title": "Inactive"}]}}, {"title": "Score", "type": "Number"}]}
JSON
```

**Note:** `{base_id}` stands for a real value; fill it in before sending the request.

Returns the table with its `id`, fields, and default grid view. NocoDB adds `Id`, `CreatedAt`, and `UpdatedAt` itself. `DELETE api/v3/meta/bases/{base_id}/tables/{table_id}` deletes the table and its records.

#### Add or Change a Field

```bash
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables/{table_id}/fields' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Notes", "type": "LongText"}
JSON
```

**Note:** `{base_id}` and `{table_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"id": "cnote123", "table_id": "mabc1234", "title": "Notes", "type": "LongText", "system": false}
```

`PATCH` and `DELETE .../fields/{field_id}` rename or remove a field; removing one deletes its data in every record.

### Records

#### List Records

```bash
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/records?pageSize=25'
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/records?where=(Status,eq,Active)~and(Score,gt,5)&fields=Name,Score'
```

**Note:** `{base_id}` and `{table_id}` stand for real values; fill each of them in before sending the request.

**Query parameters:**
- `where` - Filter: `(field,operator,value)` joined with `~and`, `~or`, or `~not`. Operators include `eq`, `neq`, `gt`, `ge`, `lt`, `le`, `like`, `nlike`, `blank`, `notblank`, `in`, and `isWithin` for dates
- `fields` - Comma-separated field titles to return
- `sort` - JSON: `{"field": "Score", "direction": "desc"}` or a list of them, URL-encoded
- `pageSize` - Records per page; `page` - Page number
- `viewId` - Apply a view's filters and sorts

**Response:**
```json
{
  "records": [
    {"id": 1, "id_fields": {"Id": 1}, "fields": {"Name": "Sam Park", "Score": 7}}
  ],
  "next": "https://app.nocodb.com/api/v3/data/pabc1234/mabc1234/records?page=2&pageSize=25"
}
```

`next` is a full NocoDB URL; call its path and query through the gateway instead of the URL itself. `sort=-Score` returns `400`: v3 needs the JSON form.

#### Count Records

```bash
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/count?where=(Status,eq,Active)'
```

**Note:** `{base_id}` and `{table_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"count": 2}
```

#### Get a Record

```bash
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/records/{record_id}'
```

**Note:** `{base_id}`, `{table_id}`, and `{record_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"id": 1, "id_fields": {"Id": 1}, "fields": {"CreatedAt": "2026-12-06 11:53:12.936+00:00", "UpdatedAt": null, "Name": "Sam Park", "Status": "Active", "Score": 7, "Notes": null}}
```

#### Create Records

```bash
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/records' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
[{"fields": {"Name": "Sam Park", "Status": "Active", "Score": 7}}, {"fields": {"Name": "Alex Lee", "Status": "Inactive", "Score": 3}}]
JSON
```

**Note:** `{base_id}` and `{table_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"records": [{"id": 1, "id_fields": {"Id": 1}, "fields": {"Name": "Sam Park", "Status": "Active", "Score": 7, "CreatedAt": "2026-12-06 11:53:12.936+00:00"}}]}
```

Send one object or a list; keys are field titles. A select field takes the choice's title.

#### Update Records

```bash
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/records' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
[{"id": 2, "fields": {"Status": "Active"}}]
JSON
```

**Note:** `{base_id}` and `{table_id}` stand for real values; fill each of them in before sending the request.

Changes only the fields sent and returns the updated records.

#### Delete Records

```bash
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/records' -X DELETE -H 'Content-Type: application/json' --input - <<'JSON'
[{"id": 3}]
JSON
```

**Note:** `{base_id}` and `{table_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"records": [{"id": 3, "deleted": true}]}
```

Deletes are permanent and visible to everyone on the base.

#### Linked Records

```bash
maton api '/nocodb/api/v3/data/{base_id}/{table_id}/links/{link_field_id}/{record_id}'
```

**Note:** `{base_id}`, `{table_id}`, `{link_field_id}`, and `{record_id}` stand for real values; fill each of them in before sending the request.

Lists the records linked to one record through a `Links` field. `POST` and `DELETE` on the same path with `[{"id": 5}]` link or unlink records.

#### v2 Record Endpoints

```bash
maton api '/nocodb/api/v2/tables/{table_id}/records?limit=25&where=(Status,eq,Active)&sort=-Score'
```

**Note:** `{table_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"list": [{"Id": 1, "Name": "Sam Park", "Status": "Active", "Score": 7}], "pageInfo": {"totalRows": 2, "page": 1, "pageSize": 25, "isFirstPage": true, "isLastPage": true}}
```

The v2 API addresses a table without its base, returns flat records, takes `sort=-Score`, and pages with `offset` and `limit`. `POST`, `PATCH`, and `DELETE` on the same path create, update, and delete; `.../records/count` counts.

### Views and Comments

```bash
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables/{table_id}/views'
maton api '/nocodb/api/v3/meta/bases/{base_id}/tables/{table_id}/records/{record_id}/comments'
```

**Note:** `{base_id}`, `{table_id}`, and `{record_id}` stand for real values; fill each of them in before sending the request.

On NocoDB Cloud's free plan both return `403` `ERR_FEATURE_NOT_SUPPORTED` ("Upgrade to a higher plan"); a table's views are also listed in its `views` from [Get a Table](#get-a-table-and-its-fields). `POST` on the comments path with `{"comment": "..."}` adds a comment.

### More Endpoints

The connection reaches the rest of the NocoDB API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/nocodb#permissions. They include view filters and sorts, base and workspace members, teams, webhooks, and attachments.

### Notes

- **API versions:** v3 (`/api/v3/...`) is current. v2 record endpoints (`/api/v2/tables/{table_id}/records`) and `GET /api/v1/auth/user/me` still work.
- **Pagination:** v3 lists return `next` as a full NocoDB URL; call its path and query through the gateway (`/nocodb/api/v3/data/...?page=2&pageSize=25`) instead of the URL itself. v2 lists return `pageInfo` with `page`, `pageSize`, and `isLastPage`.
- **Errors:** `400` invalid input, `401` a wrong token, `403` a token without permission for the call, `404` not found, `429` rate limited.
- **Rate limits:** 5 requests a second per user, shared by all of that user's tokens; a `429` carries `Retry-After`.

### Resources

- [NocoDB REST API](https://nocodb.com/docs/product-docs/developer-resources/rest-apis)
- [NocoDB connection guide](https://www.maton.ai/docs/connections/nocodb)
- [Maton CLI Manual](https://cli.maton.ai/manual)
