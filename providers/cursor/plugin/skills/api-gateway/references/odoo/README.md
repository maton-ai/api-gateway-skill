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
{"lang": "en_US", "tz": "America/Los_Angeles", "uid": 2}
```

`uid` is the Odoo user the key belongs to; read `res.users` with that ID for the name, login, and company.

### Discover Models and Methods

```bash
maton api '/odoo/doc-bearer/index.json' -q '[.models[] | {model, name}]'
maton api '/odoo/doc-bearer/sale.order.json' -q '.methods.action_confirm.signature'
```

**Response** (first command, trimmed):
```json
[{"model": "account.account", "name": "Account"}, {"model": "account.analytic.account", "name": "Analytic Account"}, {"model": "res.partner.bank", "name": "Bank Accounts"}]
```

`doc-bearer/index.json` lists the installed `modules` and every `models` entry the user can reach (several hundred on a database with Sales and Invoicing), each with its fields' labels; it is large, so filter it with `-q`. `doc-bearer/{model}.json` returns one model's `doc`, `fields` (type, relation, required, groupable), and `methods` with their `signature` and parameter docs, such as `"(domain=None, fields=None, offset=0, limit=None, order=None, read_kwargs) -> list[ValuesType]"` for `search_read`. Both are Odoo's built-in API documentation (the `api_doc` module, installed by default in Odoo 19), read with the same key.

### Search and Read

#### Search and Read Records

```bash
maton api '/odoo/json/2/res.partner/search_read' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [["is_company", "=", true]], "fields": ["name", "email", "phone", "country_id", "parent_id"], "limit": 20, "order": "name asc"}
JSON
```

**Parameters:**
- `domain` - A list of `[field, operator, value]` conditions, ANDed by default; prefix `"&"`, `"|"`, or `"!"` for other logic, as in `["|", ["email", "ilike", "acme"], ["phone", "!=", false]]`. Operators include `=`, `!=`, `>`, `>=`, `<`, `<=`, `in`, `not in`, `like`, `ilike`, `=like`, `=ilike`, and `child_of`; a field path such as `parent_id.name` follows a relation
- `fields` - Field names to return
- `offset`, `limit` - Paging
- `order` - Such as `"name asc"` or `"create_date desc, id desc"`

**Response:**
```json
[
  {"id": 21, "name": "Acme Corp", "email": "info@acme.example", "phone": "+1 555 0100", "country_id": [233, "United States"], "parent_id": false},
  {"id": 22, "name": "Sam Park", "email": "sam@acme.example", "phone": false, "country_id": [233, "United States"], "parent_id": [21, "Acme Corp"]}
]
```

Always pass `fields` and a `limit`: without them every field of every matching record comes back. Empty values are `false` (even for text), and a many2one is `[id, "Display Name"]`.

#### Read Nested Fields

```bash
maton api '/odoo/json/2/res.partner/web_search_read' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [["id", "in", [21, 22]]], "specification": {"name": {}, "parent_id": {"fields": {"display_name": {}}}, "child_ids": {"fields": {"name": {}}}}, "limit": 20}
JSON
```

**Response:**
```json
{
  "length": 2,
  "records": [
    {"id": 21, "name": "Acme Corp", "parent_id": false, "child_ids": [{"id": 22, "name": "Sam Park"}]},
    {"id": 22, "name": "Sam Park", "parent_id": {"id": 21, "display_name": "Acme Corp"}, "child_ids": []}
  ]
}
```

`specification` names each field to return and, for relational fields, which fields of the related records to include, so one call reads a record with its lines or contacts. `length` is the total match count. `web_read` takes `ids` and the same `specification`.

#### Count, Search IDs, Read by ID

```bash
maton api '/odoo/json/2/res.partner/search_count' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [["is_company", "=", true]]}
JSON
maton api '/odoo/json/2/res.partner/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [], "limit": 3, "order": "id desc"}
JSON
maton api '/odoo/json/2/res.partner/read' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [22], "fields": ["name", "email", "function", "parent_id", "commercial_partner_id"]}
JSON
```

**Response** (`read`):
```json
[{"id": 22, "name": "Sam Park", "email": "sam@acme.example", "function": "CTO", "parent_id": [21, "Acme Corp"], "commercial_partner_id": [21, "Acme Corp"]}]
```

`search_count` returns a number (`2`), `search` a list of IDs (`[24, 23, 22]`), and `read` the records for the given `ids`.

#### Find a Record by Name

```bash
maton api '/odoo/json/2/res.partner/name_search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Acme", "limit": 5}
JSON
```

**Response:**
```json
[[21, "Acme Corp"], [22, "Acme Corp, Sam Park"]]
```

Returns `[id, display_name]` pairs, the same matching as Odoo's search boxes; `domain` narrows it. Use it to turn a name the user gave into an ID for a relational field.

#### List a Model's Fields

```bash
maton api '/odoo/json/2/res.partner/fields_get' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"allfields": ["name", "country_id", "type"], "attributes": ["string", "type", "required", "relation", "selection"]}
JSON
```

**Response:**
```json
{
  "name": {"string": "Name", "type": "char", "required": false},
  "type": {"string": "Address Type", "type": "selection", "required": false, "selection": [["contact", "Contact"], ["invoice", "Invoice"], ["delivery", "Delivery"], ["other", "Other"]]},
  "country_id": {"string": "Country", "type": "many2one", "required": false, "relation": "res.country"}
}
```

Without `allfields`, every field comes back. Use it to find field names and selection values before reading or writing a model.

#### Defaults, Metadata, and Access

```bash
maton api '/odoo/json/2/res.partner/default_get' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"fields": ["type", "active", "lang", "is_company"]}
JSON
maton api '/odoo/json/2/res.partner/get_metadata' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [21]}
JSON
maton api '/odoo/json/2/res.partner/has_access' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [21], "operation": "unlink"}
JSON
```

**Response** (`default_get`, then `get_metadata`):
```json
{"type": "contact", "active": true, "lang": "en_US", "is_company": false}
```
```json
[{"id": 21, "create_uid": [2, "Administrator"], "create_date": "2026-12-07 04:16:50", "write_uid": [2, "Administrator"], "write_date": "2026-12-07 04:16:50", "xmlid": false, "noupdate": false, "xmlids": []}]
```

`default_get` shows what a new record would get; its parameter is `fields` (a missing argument returns `422` naming it). `has_access` returns `true` or `false` for `read`, `write`, `create`, or `unlink` on those records.

#### Grouped Totals

```bash
maton api '/odoo/json/2/crm.lead/formatted_read_group' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [["type", "=", "opportunity"]], "groupby": ["stage_id"], "aggregates": ["expected_revenue:sum", "__count"]}
JSON
```

**Response:**
```json
[{"stage_id": [1, "New"], "__extra_domain": [["stage_id", "=", 1]], "expected_revenue:sum": 60500.0, "__count": 2}]
```

One row per group that has records, like a pivot table: `aggregates` are `field:sum`, `avg`, `min`, `max`, or `count_distinct`, plus `__count`; `groupby` takes several fields and date granularity such as `create_date:month`. `__extra_domain` is the condition to add to the domain to read that group's records. The older `read_group` (`fields: ["expected_revenue:sum"]`, `groupby`) also returns empty groups, such as every CRM stage, with `stage_id_count` and `__domain`.

### Create, Update, Delete

#### Create Records

```bash
maton api '/odoo/json/2/res.partner/create' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"vals_list": [{"name": "Acme Corp", "is_company": true, "email": "info@acme.example", "country_id": 233}, {"name": "Sam Park", "email": "sam@acme.example", "function": "CTO", "parent_id": 21}]}
JSON
```

**Response:**
```json
[21, 22]
```

Returns the new IDs in order. A many2one takes an ID (`"country_id": 233`). One2many and many2many fields take command lists: `[[0, 0, {values}]]` creates a linked record (such as an order line), `[[6, 0, [1, 2]]]` replaces the links with these IDs, `[[4, 7]]` adds ID 7, and `[[3, 7]]` removes it. `name_create` (`{"name": "Quick Contact"}`) creates a record from a name alone and returns `[23, "Quick Contact"]`; `copy` (`{"ids": [21], "default": {"name": "Acme Corp (copy)"}}`) duplicates one and returns the new ID.

#### Update Records

```bash
maton api '/odoo/json/2/res.partner/write' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [22], "vals": {"parent_id": 21, "phone": "+1 555 0101"}}
JSON
```

Returns `true`. Every record in `ids` gets the same values.

#### Archive or Delete Records

```bash
maton api '/odoo/json/2/res.partner/write' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [23], "vals": {"active": false}}
JSON
maton api '/odoo/json/2/res.partner/unlink' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [23]}
JSON
```

Both return `true`. Archiving hides the record from searches but keeps it and its history; `unlink` deletes it for good, and an ID that doesn't exist returns `404` `MissingError`. Business rules can refuse a delete with `422`, such as a posted invoice ("reset the journal entry to draft before deleting it") or a confirmed sales order (cancel it first).

### Business Recipes

#### Quotation to Sales Order

```bash
maton api '/odoo/json/2/sale.order/create' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"vals_list": [{"partner_id": 21, "order_line": [[0, 0, {"product_id": 1, "product_uom_qty": 10}]]}]}
JSON
maton api '/odoo/json/2/sale.order/action_confirm' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [1]}
JSON
maton api '/odoo/json/2/sale.order/read' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [1], "fields": ["name", "state", "amount_total", "invoice_status"]}
JSON
```

**Response** (`read` after confirming):
```json
[{"id": 1, "name": "S00001", "state": "sale", "amount_total": 1725.0, "invoice_status": "to invoice"}]
```

The order starts as a `draft` quotation; prices and taxes come from the product unless the line sets `price_unit`. `action_confirm` returns `true` and turns it into a sales order (`state` `sale`), which can reserve stock and email the customer depending on settings. `action_cancel` cancels one. Lines are in `sale.order.line` (`product_uom_qty`, `price_unit`, `price_subtotal`, `price_total`).

#### Invoice

```bash
maton api '/odoo/json/2/account.move/create' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"vals_list": [{"move_type": "out_invoice", "partner_id": 21, "invoice_line_ids": [[0, 0, {"product_id": 1, "quantity": 2, "price_unit": 150}]]}]}
JSON
maton api '/odoo/json/2/account.move/action_post' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [1]}
JSON
```

**Response** (reading the invoice after posting):
```json
[{"id": 1, "name": "INV/2026/00001", "state": "posted", "payment_state": "not_paid", "amount_untaxed": 300.0, "amount_total": 345.0, "invoice_date": "2026-12-06", "invoice_date_due": "2026-12-06"}]
```

`move_type` is `out_invoice` (customer invoice), `out_refund` (credit note), `in_invoice` (vendor bill), or `in_refund`. A draft has no number; `action_post` (which returns `false` on success) assigns one and locks the amounts. `button_draft` resets a posted invoice to draft, after which it can be changed or deleted.

#### Project Task

```bash
maton api '/odoo/json/2/project.task/create' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"vals_list": [{"name": "Kickoff call", "project_id": 1, "partner_id": 21, "user_ids": [[6, 0, [2]]], "date_deadline": "2026-12-12"}]}
JSON
```

Returns the new task's ID. Reading it back gives `"state": "01_in_progress"` and `stage_id` (`false` until the project has stages). Assignees are `user_ids` (res.users IDs).

#### Calendar Event

```bash
maton api '/odoo/json/2/calendar.event/create' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"vals_list": [{"name": "Acme QBR", "start": "2026-12-15 17:00:00", "stop": "2026-12-15 18:00:00", "partner_ids": [[6, 0, [3]]]}]}
JSON
```

`start` and `stop` are UTC datetimes; attendees are `partner_ids` (res.partner IDs, which may email invitations).

### Chatter

```bash
maton api '/odoo/json/2/res.partner/message_post' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"ids": [21], "body": "Called about the renewal.", "message_type": "comment", "subtype_xmlid": "mail.mt_note"}
JSON
maton api '/odoo/json/2/mail.message/search_read' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"domain": [["model", "=", "res.partner"], ["res_id", "=", 21], ["message_type", "=", "comment"]], "fields": ["body", "subtype_id", "author_id", "date"], "limit": 20}
JSON
```

**Response** (`message_post`, then the read):
```json
[148]
```
```json
[{"id": 148, "body": "<p>Called about the renewal.</p>", "subtype_id": [2, "Note"], "author_id": [3, "Administrator"], "date": "2026-12-07 04:20:12"}]
```

Works on any model with a chatter (contacts, leads, orders, invoices, tasks). `subtype_xmlid` `mail.mt_note` logs an internal note; `mail.mt_comment` sends the message to the record's followers by email.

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
