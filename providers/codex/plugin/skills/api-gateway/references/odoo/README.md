# Odoo

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `odoo`
**Upstream base URL:** the customer's Odoo host, such as `mycompany.odoo.com` or `erp.example.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `mycompany.odoo.com/json/2/res.partner/search_read`
- Gateway: `api.maton.ai/odoo/json/2/res.partner/search_read`

The connection holds the Odoo host, an optional database name, an optional key expiration date, and an API key. The gateway sends the key as `Authorization: bearer` and the database as `X-Odoo-Database` when one is set. It calls Odoo's **JSON-2 API**, which is new in Odoo 19, so the server must run **Odoo 19 or later**. On Odoo Online (`*.odoo.com`) the external API needs a **Custom** pricing plan; One App Free and Standard plans don't include it. Self-hosted and Odoo.sh servers must be reachable on the public internet over HTTPS (port 443): Maton refuses hosts that resolve to private, loopback or reserved addresses.

An Odoo API key has the duration chosen when it was created: by default up to three months for an internal user (an administrator can change a role's limit), while an administrator can also create a persistent key that doesn't expire. An expiring key has to be replaced before it expires: reauthorize the connection with a new key. When the user entered the key's expiration date, the connection's metadata holds it as `expires_at`. The metadata also holds the `host`, `database`, `user_id`, `login`, `name` and `company_name`, read from `res.users/context_get` and `res.users/read`.

Every call is `POST /odoo/json/2/{model}/{method}`, so the method name, not the HTTP verb, decides whether a call reads or writes. The body is a JSON object: the method's named parameters, `ids` for methods that act on records, and an optional `context` (such as `{"lang": "en_US"}`). The response is the method's return value as JSON. Empty fields come back as `false`, and a many2one field as `[id, "Display Name"]`. The models and fields available depend on the apps installed on the database: [Discover Models and Methods](#discover-models-and-methods) lists them.

### Session

#### Get the Current User

```bash
maton api '/odoo/json/2/res.users/context_get' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{}
JSON
```

**Response:**
```json
{"lang": "en_US", "tz": "Europe/Brussels", "uid": 2}
```

`uid` is the Odoo user the key belongs to.

### Discover Models and Methods

```bash
maton api '/odoo/doc-bearer/index.json' -q '.models[] | {model, name}'
maton api '/odoo/doc-bearer/res.partner.json' -q '.methods.search_read.signature'
```

`doc-bearer/index.json` lists the installed `modules` and every `models` entry the user can reach, with its fields' labels; it is large, so filter it with `-q`. `doc-bearer/{model}.json` returns one model's `fields` (type, relation, required) and `methods` with their signatures and parameter docs. Both are Odoo's built-in API documentation (the `api_doc` module, installed by default in Odoo 19), read with the same key; the `/doc` page shows the same in a browser.

### Search and Read

#### Search and Read Records

```bash
maton api '/odoo/json/2/res.partner/search_read' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [["is_company", "=", true]], "fields": ["name", "email", "phone", "country_id"], "limit": 20, "order": "name asc"}
JSON
```

**Response:**
```json
[
  {"id": 14, "name": "Azure Interior", "email": "azure.interior24@example.com", "phone": "+1 555 0101", "country_id": [233, "United States"]},
  {"id": 10, "name": "Deco Addict", "email": false, "phone": "+1 555 0102", "country_id": [233, "United States"]}
]
```

**Parameters:** `domain` (a list of `[field, operator, value]` conditions, combined with `"&"`, `"|"` and `"!"`), `fields`, `offset`, `limit`, `order`. Operators include `=`, `!=`, `>`, `>=`, `<`, `<=`, `in`, `not in`, `like`, `ilike`, `=like`, `=ilike` and `child_of`. Always pass `fields` and a `limit`: without them every field of every matching record comes back.

#### Count, Search IDs, Read by ID

```bash
maton api '/odoo/json/2/res.partner/search_count' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [["is_company", "=", true]]}
JSON
maton api '/odoo/json/2/res.partner/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [], "limit": 3, "order": "id desc"}
JSON
maton api '/odoo/json/2/res.partner/read' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [14], "fields": ["name", "email", "phone"]}
JSON
```

`search_count` returns a number, `search` a list of IDs, and `read` the records for the given `ids`.

#### List a Model's Fields

```bash
maton api '/odoo/json/2/sale.order/fields_get' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"attributes": ["string", "type", "required", "relation", "selection"]}
JSON
```

Returns each field's label, type, and for relational fields the related model. Use it to find field names before reading or writing a model.

#### Grouped Totals

```bash
maton api '/odoo/json/2/crm.lead/formatted_read_group' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [["type", "=", "opportunity"]], "groupby": ["stage_id"], "aggregates": ["expected_revenue:sum", "__count"]}
JSON
```

**Response:**
```json
[
  {"stage_id": [1, "New"], "__extra_domain": [["stage_id", "=", 1]], "expected_revenue:sum": 42000.0, "__count": 6},
  {"stage_id": [2, "Qualified"], "__extra_domain": [["stage_id", "=", 2]], "expected_revenue:sum": 18500.0, "__count": 3}
]
```

One row per group, like a pivot table: `aggregates` are `field:sum`, `avg`, `min`, `max` or `count_distinct`, plus `__count` for the number of records; `__extra_domain` is the condition to add to the domain to read that group's records.

### Create, Update, Delete

#### Create Records

```bash
maton api '/odoo/json/2/res.partner/create' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"vals_list": [{"name": "Acme Corp", "is_company": true, "email": "info@acme.example"}]}
JSON
```

**Response:**
```json
[15]
```

Returns the new record IDs. Relational fields take IDs (`"country_id": 233`), and many2many fields commands such as `[[6, 0, [1, 2]]]` (replace with these IDs) or `[[4, 7]]` (add ID 7).

#### Update Records

```bash
maton api '/odoo/json/2/res.partner/write' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [15], "vals": {"phone": "+1 555 0100"}}
JSON
```

Returns `true`. Every record in `ids` gets the same values.

#### Delete Records

```bash
maton api '/odoo/json/2/res.partner/unlink' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [15]}
JSON
```

Returns `true`. Deleting is permanent; many records can be archived instead with `write` and `{"active": false}`.

### Business Actions and Chatter

```bash
maton api '/odoo/json/2/sale.order/action_confirm' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [42]}
JSON
maton api '/odoo/json/2/res.partner/message_post' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [15], "body": "Called about the renewal.", "message_type": "comment", "subtype_xmlid": "mail.mt_note"}
JSON
```

Any public method of a model can be called the same way. `action_confirm` confirms a quotation into a sales order; `subtype_xmlid` `mail.mt_note` logs an internal note, while `mail.mt_comment` sends the message to the record's followers.

### Common Models

| Model | Records | App |
| --- | --- | --- |
| `res.partner` | Contacts and companies | Contacts |
| `res.users` | Users | (base) |
| `res.company` | Companies | (base) |
| `crm.lead` | Leads and opportunities | CRM |
| `sale.order`, `sale.order.line` | Quotations and sales orders | Sales |
| `account.move`, `account.move.line` | Invoices, bills and journal entries | Invoicing |
| `product.template`, `product.product` | Products and variants | Sales, Inventory |
| `stock.picking`, `stock.quant` | Transfers and on-hand stock | Inventory |
| `purchase.order` | Purchase orders | Purchase |
| `project.project`, `project.task` | Projects and tasks | Project |
| `hr.employee` | Employees | Employees |
| `calendar.event` | Meetings | Calendar |

A model exists only when its app is installed: calling a missing one returns `404`.

### Notes

- **Errors** come back with a 4xx or 5xx status and a JSON body with `name` (the Odoo exception), `message`, `arguments` and `debug` (a traceback): `401` the key is invalid, revoked or expired; `403` the user's access rights or record rules refuse the operation; `404` an unknown model or method, or a record that no longer exists; `409` a concurrent update locked the record; `422` invalid arguments, or a validation or business rule refused the change (`message` says which). A domain or field list naming a field the model doesn't have fails with `500` and a `ValueError` ("Invalid field ..."): check the name with `fields_get`. Show the user `message`, not `debug`.
- **Field values:** dates are `"YYYY-MM-DD"` and datetimes `"YYYY-MM-DD HH:MM:SS"` in UTC; translated fields follow `context.lang`.
- **Archived records** (`active` = `false`) are left out of searches unless the domain asks for them, as in `[["active", "in", [true, false]]]`.
- **Multiple databases:** if the server hosts several databases and doesn't pick one from the hostname, the connection needs the database name; otherwise calls fail or reach the wrong database.
- The gateway calls only the connection's host over HTTPS and doesn't follow redirects; the older XML-RPC and JSON-RPC endpoints (`/xmlrpc`, `/jsonrpc`) aren't covered here.

### Resources

- [Odoo External JSON-2 API](https://www.odoo.com/documentation/19.0/developer/reference/external_api.html)
- [Odoo ORM methods](https://www.odoo.com/documentation/19.0/developer/reference/backend/orm.html)
- [Odoo connection guide](https://www.maton.ai/docs/connections/odoo)
- [Maton CLI Manual](https://cli.maton.ai/manual)
