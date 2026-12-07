# PandaDoc

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `pandadoc`
**Upstream base URL:** `api.pandadoc.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.pandadoc.com/public/v1/documents`
- Gateway: `api.maton.ai/pandadoc/public/v1/documents`

The connection holds a PandaDoc API key, a sandbox or production key from PandaDoc under Settings → Integrations → API and Webhooks. The gateway sends it as `Authorization: API-Key {key}`. A key acts as the user who generated it, and stops working if that user is removed from the workspace. The connection's metadata holds the key user's `user_id`, `email`, `first_name`, `last_name`, and `organization_id`, read from `public/v1/members/current`.

Paths start with `public/v1/` (a few newer endpoints use `public/v2/`). Lists put their records in `results`.

### Members and Workspaces

#### Get the Current Member

```bash
maton api '/pandadoc/public/v1/members/current'
```

**Response:**
```json
{
  "user_id": "W6SDpiUhiXMrB9Yua6RCHj",
  "membership_id": "7Dd6ghkmE9CwvgpUFuZMeS",
  "email": "you@example.com",
  "first_name": "Alex",
  "last_name": "Lee",
  "workspace": "BH5vqnB9aoa7Yqm3LmaomV",
  "workspace_name": "Acme",
  "organization_id": "b45YvUeJyXhRExSKQayH8m",
  "role": "Admin",
  "user_license": "Full",
  "is_active": true,
  "email_verified": true
}
```

`GET public/v1/members` lists the workspace's members in the same shape (in `results`); `public/v1/members/{membership_id}` returns one.

#### List Workspaces

```bash
maton api '/pandadoc/public/v1/workspaces'
```

**Response:**
```json
{"results": [{"id": "BH5vqnB9aoa7Yqm3LmaomV", "name": "Acme", "owner": "you@example.com", "date_created": "2026-12-04T23:43:30.346647Z"}], "total": 1}
```

Workspace creation, member invites, role changes, and API keys (`POST public/v1/workspaces`, `.../members`, `.../api-keys`) need organization admin rights.

### Documents

#### List Documents

```bash
maton api '/pandadoc/public/v1/documents?count=20&page=1'
maton api '/pandadoc/public/v1/documents?status=2&q=proposal'
```

**Query parameters:**
- `count` - Up to 100; `page` - Page number
- `q` - Name or reference number contains
- `status` - A number: `0` draft, `1` sent, `2` completed, `3` uploaded, `4` error, `5` viewed, `6` waiting approval, `7` approved, `8` rejected, `9` waiting pay, `10` paid, `11` voided, `12` declined
- `template_id`, `folder_uuid`, `contact_id`, `owner_id`, `tag`
- `created_from`, `created_to`, `modified_from`, `completed_from`, and so on - ISO 8601 dates
- `order_by` - `name`, `date_created`, `date_modified`, `date_status_changed`, with `-` for descending

**Response:**
```json
{
  "results": [
    {"id": "BRLrDXrDnmC8jSUks7fHJJ", "name": "Acme proposal", "status": "document.draft", "date_created": "2026-12-06T19:06:10.680875Z", "date_modified": "2026-12-06T19:06:11.300198Z", "date_sent": null, "date_completed": null, "expiration_date": null, "version": "2"}
  ]
}
```

#### Get Document Status

```bash
maton api '/pandadoc/public/v1/documents/{document_id}'
```

**Note:** `{document_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"id": "BRLrDXrDnmC8jSUks7fHJJ", "uuid": "BRLrDXrDnmC8jSUks7fHJJ", "name": "Acme proposal", "status": "document.draft", "date_created": "2026-12-06T19:06:10.680875Z", "date_modified": "2026-12-06T19:06:11.300198Z", "date_completed": null, "expiration_date": null, "version": "2"}
```

`status` moves through `document.uploaded`, `document.draft`, `document.sent`, `document.viewed`, `document.completed`, and others such as `document.declined` and `document.voided`.

#### Get Document Details

```bash
maton api '/pandadoc/public/v1/documents/{document_id}/details'
```

**Note:** `{document_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "id": "BRLrDXrDnmC8jSUks7fHJJ",
  "name": "Acme proposal",
  "status": "document.draft",
  "ref_number": "XZNDC-2BQUM-NNGOU-FZMZX",
  "folder_uuid": "XKMmhRozHjUkNXSCSQUEgE",
  "template": null,
  "created_by": {"id": "W6SDpiUhiXMrB9Yua6RCHj", "email": "you@example.com", "first_name": "Alex", "last_name": "Lee", "membership_id": "7Dd6ghkmE9CwvgpUFuZMeS"},
  "recipients": [
    {"id": "FANwNNN5ETxmY873yESWsU", "first_name": "Sam", "last_name": "Park", "email": "sam@example.com", "recipient_type": "CC", "role": null, "has_completed": false, "signing_order": null, "contact_id": "YkCAGDH2A6wFzxbtYAir8c", "delivery_methods": {"sms": false, "email": true}, "shared_link": ""}
  ],
  "tokens": [],
  "fields": [],
  "tables": [],
  "pricing": {},
  "grand_total": {"amount": "0", "currency": "USD"},
  "metadata": {"document__creation_source": "public api"},
  "tags": [],
  "sent_by": null,
  "date_sent": null,
  "date_completed": null
}
```

A recipient without a template role is a `CC`; signers come from template roles or fields assigned to them. `GET .../fields` lists the document's fields with their values and assignees.

#### Create a Document from a Template

```bash
maton api '/pandadoc/public/v1/templates?q=proposal'
maton api '/pandadoc/public/v1/documents' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Acme proposal", "template_uuid": "{template_id}", "recipients": [{"email": "sam@example.com", "first_name": "Sam", "last_name": "Park", "role": "Client"}], "tokens": [{"name": "Client.Company", "value": "Acme"}]}
JSON
```

**Note:** `{template_id}` stands for a real value; fill it in before sending the request.

Each recipient's `role` must match a role in the template ([Template Details](#templates)). `tokens` fill the template's variables; `fields` (keyed by field name), `pricing_tables`, `metadata`, `tags`, and `folder_uuid` are optional.

#### Create a Document from a PDF

```bash
maton api '/pandadoc/public/v1/documents' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Acme contract", "url": "https://example.com/contract.pdf", "recipients": [{"email": "sam@example.com", "first_name": "Sam", "last_name": "Park", "role": "Client"}], "parse_form_fields": false}
JSON
```

**Response:**
```json
{"id": "BRLrDXrDnmC8jSUks7fHJJ", "name": "Acme contract", "status": "document.uploaded", "date_created": "2026-12-06T19:06:09.323802Z", "info_message": "You need to poll the Document Status method until the status will be changed to document.draft"}
```

Creation is asynchronous: poll [Get Document Status](#get-document-status) until `document.draft`, usually a few seconds. `url` must be publicly reachable. `parse_form_fields: true` turns PDF form fields into PandaDoc fields, and `{{role.field}}` field tags in the PDF become fields assigned to that role. A sandbox key prefixes the name with `[DEV]`.

#### Update or Move a Document

```bash
maton api '/pandadoc/public/v1/documents/{document_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Acme proposal v2"}
JSON
maton api '/pandadoc/public/v1/documents/{document_id}/move-to-folder/{folder_id}' -X POST
```

**Note:** `{document_id}` and `{folder_id}` stand for real values; fill each of them in before sending the request.

Both return `204` with no body. `PATCH` changes a draft's `name`, `recipients`, `fields`, `tokens`, `metadata`, and pricing; a sent document must go back to draft first (`POST .../draft`).

#### Add or Remove Recipients

```bash
maton api '/pandadoc/public/v1/documents/{document_id}/recipients' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"id": "{contact_id}", "kind": "contact"}
JSON
maton api '/pandadoc/public/v1/documents/{document_id}/recipients/{recipient_id}' -X DELETE
```

**Note:** `{document_id}`, `{contact_id}`, and `{recipient_id}` stand for real values; fill each of them in before sending the request.

**Response** (add):
```json
{"recipient_id": "gcb9RDmjqG8NB7sZGbbAMa"}
```

A recipient is added from a contact (`kind: "contact"`) or a contact group (`kind: "group"`), so [create the contact](#contacts) first. `PATCH .../recipients/recipient/{recipient_id}` changes a recipient's details and `POST .../recipients/{recipient_id}/reassign` hands a signing role to someone else.

#### Send a Document

```bash
maton api '/pandadoc/public/v1/documents/{document_id}/send' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"subject": "Your proposal from Acme", "message": "Please review and sign.", "silent": false}
JSON
```

**Note:** `{document_id}` stands for a real value; fill it in before sending the request.

Emails every recipient a link to view, approve, or sign, and moves the document to `document.sent`. Only a `document.draft` can be sent (`409` otherwise). `"silent": true` moves it to sent without emailing. A sandbox key returns `403` "You are not allowed to send documents outside of your organization" for recipients outside the user's email domain, even with `silent`. `POST .../send-reminder` emails recipients who haven't finished; `POST .../session` creates an embedded signing link for one recipient.

#### Download, Sections, and Audit Trail

```bash
maton api '/pandadoc/public/v1/documents/{document_id}/download' > proposal.pdf
maton api '/pandadoc/public/v1/documents/{document_id}/sections'
maton api '/pandadoc/public/v2/documents/{document_id}/audit-trail'
```

**Note:** `{document_id}` stands for a real value; fill it in before sending the request.

**Response** (`audit-trail`):
```json
{"count": 1, "results": [{"id": "hjVM4cPDXaMWL6gdfPFTYY", "user": {"id": "W6SDpiUhiXMrB9Yua6RCHj", "email": "you@example.com"}, "action": 1, "reason": null, "date_created": "2026-12-06T19:06:10Z", "ip_address": "hidden"}]}
```

`download` returns the PDF (`application/pdf`); `download-protected` returns a completed document's signed, certified PDF. `sections` lists the document's sections as `{"uuid", "name"}`.

#### Delete a Document

```bash
maton api '/pandadoc/public/v1/documents/{document_id}' -X DELETE
```

**Note:** `{document_id}` stands for a real value; fill it in before sending the request.

Returns `204`. Permanent, including a completed or signed document.

### Templates

```bash
maton api '/pandadoc/public/v1/templates?count=20&q=proposal'
maton api '/pandadoc/public/v1/templates/{template_id}/details'
```

**Note:** `{template_id}` stands for a real value; fill it in before sending the request.

The list returns `{"results": [{"id", "name", "date_created", "date_modified", "version"}]}`. `details` returns the template's `roles` (the names documents must use as recipient `role`), `tokens`, `fields`, `pricing`, and `content_placeholders`. `POST public/v1/templates` creates a template from a PDF like a document, `.../duplicate` copies one, and `DELETE public/v1/templates/{template_id}` deletes one. `GET public/v1/templates/folders` lists template folders.

### Contacts

```bash
maton api '/pandadoc/public/v1/contacts'
maton api '/pandadoc/public/v1/contacts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"email": "sam@example.com", "first_name": "Sam", "last_name": "Park", "company": "Acme"}
JSON
```

**Response** (create):
```json
{"id": "nSxC77wVD5HdduwxeRAtKW", "email": "sam@example.com", "first_name": "Sam", "last_name": "Park", "company": "Acme", "job_title": null, "phone": null, "country": null, "state": null, "street_address": null, "city": null, "postal_code": null}
```

The list returns every contact in `results`; `?email=` filters by address. `PATCH public/v1/contacts/{contact_id}` changes the fields sent and returns the contact; `DELETE` returns `204`. PandaDoc also adds a contact for each new document recipient.

### Folders

```bash
maton api '/pandadoc/public/v1/documents/folders'
maton api '/pandadoc/public/v1/documents/folders' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Q4 proposals"}
JSON
```

**Response** (create):
```json
{"uuid": "yGo9XMpnssKNrFeCDH2uxF", "name": "Q4 proposals", "date_created": "2026-12-06T19:06:40.688151Z"}
```

`parent_uuid` nests a folder; `PUT .../folders/{folder_id}` with `name` renames one. The API has no folder delete; remove folders in the PandaDoc app.

### Forms and Webhooks

```bash
maton api '/pandadoc/public/v1/forms'
maton api '/pandadoc/public/v1/webhook-subscriptions'
```

**Response** (`forms`):
```json
{"results": [{"id": "8f70cdd1-0106-4217-aa42-dbb6a4089af3", "name": "Simple form", "status": "DRAFT", "date_created": "2026-12-04T23:43:32.271543Z"}], "has_next_page": false}
```

Webhook subscriptions come back in `items`. `POST public/v1/webhook-subscriptions` with `name`, `url`, `triggers` (such as `document_state_changed`), and `payload` sends document events to that URL, so create one only for a URL the user controls; `GET public/v1/webhook-events` lists recent deliveries.

### More Endpoints

The connection reaches the rest of the PandaDoc API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/pandadoc#permissions. They include attachments, linked CRM objects, document and template settings, API logs, and notarization requests. The content library (`public/v1/content-library-items`), product catalog (`public/v2/product-catalog/items`), and auto-reminders return `403` with an `upgrade_link` on plans that don't include them.

### Notes

- **Sandbox keys** work on every plan, add a `[DEV]` prefix and a watermark to documents, send only to addresses in the user's own email domain, and allow 10 requests a minute per endpoint.
- **Errors:** `400` an invalid request (`{"type": "request_error", "detail": "..."}`), `401` a wrong or deactivated key, `403` a plan or role that doesn't allow the call, `404` not found, `409` a document in the wrong status for the call, `429` rate limited.
- **Rate limits:** production limits are per endpoint, such as 2,000 requests a minute for listing and status, 500 for creating from a template, 400 for sending, and 100 for downloads.
- **Size limits:** request bodies up to 2 MB; uploaded PDFs up to 50 MB.

### Resources

- [PandaDoc API documentation](https://developers.pandadoc.com/reference/about)
- [PandaDoc connection guide](https://www.maton.ai/docs/connections/pandadoc)
- [Maton CLI Manual](https://cli.maton.ai/manual)
