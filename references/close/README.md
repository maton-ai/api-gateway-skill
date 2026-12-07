# Close

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `close`
**Upstream base URL:** `api.close.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.close.com/api/v1/lead/`
- Gateway: `api.maton.ai/close/api/v1/lead`

The connection holds a Close API key, created in Close under Settings → Developer → API Keys; keys start with `api_`. The gateway sends it as HTTP Basic auth (the key as the username, an empty password) and adds the trailing slash every Close path needs, so paths can be written with or without it. A key belongs to one organization and acts as the user who created it. Close also offers read-only keys: with one, reads work and every write returns `403` "API key does not have the required scope". The connection's metadata holds the key's `user_id`, `email`, `first_name`, and `last_name`, and `organization_id` and `organization_name` when the user belongs to exactly one organization, read from `api/v1/me`.

Paths start with `api/v1/`. IDs are strings with a type prefix: `lead_`, `cont_`, `oppo_`, `acti_`, `task_`, `user_`, `orga_`, `stat_`, `pipe_`.

### Users and Organization

#### Get the Current User

```bash
maton api '/close/api/v1/me'
```

**Response:**
```json
{
  "id": "user_aBcD1234",
  "email": "you@example.com",
  "first_name": "Alex",
  "last_name": "Lee",
  "organizations": [
    {
      "id": "orga_xYz5678",
      "name": "Acme",
      "currency": "USD",
      "lead_statuses": [{"id": "stat_aBcD1234", "label": "Potential"}],
      "opportunity_statuses": [{"id": "stat_eFgH5678", "label": "Demo Completed", "type": "active"}],
      "pipelines": [{"id": "pipe_qRs9012", "name": "Sales"}]
    }
  ],
  "memberships": [{"id": "memb_qRs9012", "organization_id": "orga_xYz5678", "role_id": "admin"}]
}
```

The organization inside `organizations` already carries the lead statuses, opportunity statuses, and pipelines, so one call is usually enough to find the IDs a write needs.

#### Get the Organization

```bash
maton api '/close/api/v1/organization/{organization_id}'
```

**Note:** `{organization_id}` stands for a real value; fill it in before sending the request.

Returns the organization's name, currency, statuses, pipelines, and lead custom fields.

#### List Users

```bash
maton api '/close/api/v1/user'
maton api '/close/api/v1/user/{user_id}'
```

**Note:** `{user_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "has_more": false,
  "data": [
    {"id": "user_aBcD1234", "email": "you@example.com", "first_name": "Alex", "last_name": "Lee", "organizations": ["orga_xYz5678"]}
  ]
}
```

User IDs are what `assigned_to` on tasks and `user_id` on opportunities and activities expect. `GET api/v1/user/availability` lists who is available for calls.

### Statuses and Pipelines

#### List Lead Statuses

```bash
maton api '/close/api/v1/status/lead'
```

**Response:**
```json
{
  "has_more": false,
  "data": [
    {"id": "stat_aBcD1234", "label": "Potential", "color": null, "organization_id": "orga_xYz5678"}
  ]
}
```

#### List Opportunity Statuses and Pipelines

```bash
maton api '/close/api/v1/status/opportunity'
maton api '/close/api/v1/pipeline'
```

**Response** (`pipeline`):
```json
{
  "has_more": false,
  "data": [
    {
      "id": "pipe_qRs9012",
      "name": "Sales",
      "statuses": [
        {"id": "stat_eFgH5678", "label": "Demo Completed", "type": "active"},
        {"id": "stat_iJkL9012", "label": "Won", "type": "won"}
      ]
    }
  ]
}
```

Each opportunity status has a `type` of `active`, `won`, or `lost`, and belongs to one pipeline. Creating, renaming, or deleting statuses and pipelines (`POST`, `PUT`, `DELETE` on the same paths) changes them for the whole organization.

### Leads

#### List Leads

```bash
maton api '/close/api/v1/lead?_limit=25&_skip=0&_fields=id,display_name,status_label'
```

**Query parameters:**
- `_limit` - Leads per page (up to 100)
- `_skip` - Number of leads to skip
- `_fields` - Comma-separated fields to return
- `query` - A Close search string, such as `name:"Acme"` or `status:"Potential"`

**Response:**
```json
{
  "has_more": true,
  "total_results": 412,
  "data": [
    {"id": "lead_aBcD1234", "display_name": "Acme", "status_label": "Potential"}
  ]
}
```

Page with `_skip` while `has_more` is `true`. For structured filters, use [Search](#search).

#### Get a Lead

```bash
maton api '/close/api/v1/lead/{lead_id}'
```

**Note:** `{lead_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "id": "lead_aBcD1234",
  "name": "Acme",
  "display_name": "Acme",
  "url": "https://acme.example.com",
  "description": "",
  "status_id": "stat_aBcD1234",
  "status_label": "Potential",
  "html_url": "https://app.close.com/lead/lead_aBcD1234/",
  "contacts": [
    {"id": "cont_mNoP3456", "name": "Sam Park", "title": "CTO", "emails": [{"type": "office", "email": "sam@example.com", "is_unsubscribed": false}], "phones": []}
  ],
  "opportunities": [],
  "tasks": [],
  "addresses": [],
  "custom": {},
  "date_created": "2026-12-06T10:56:58.146000+00:00"
}
```

Custom field values appear under `custom` and as `custom.cf_{field_id}` keys.

#### Create a Lead

```bash
maton api '/close/api/v1/lead' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{
  "name": "Acme",
  "url": "https://acme.example.com",
  "status_id": "stat_aBcD1234",
  "contacts": [
    {
      "name": "Sam Park",
      "title": "CTO",
      "emails": [{"type": "office", "email": "sam@example.com"}],
      "phones": [{"type": "office", "phone": "+15550100"}]
    }
  ]
}
JSON
```

Returns the new lead, with its contacts. Without `status_id` the lead gets the organization's default status. Set custom fields as `"custom.cf_{field_id}": value`, with IDs from `api/v1/custom_field/lead`.

#### Update a Lead

```bash
maton api '/close/api/v1/lead/{lead_id}' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"status_id": "stat_eFgH5678", "description": "Met at the trade show"}
JSON
```

**Note:** `{lead_id}` stands for a real value; fill it in before sending the request.

`PUT` changes only the fields sent and returns the updated lead.

#### Delete a Lead

```bash
maton api '/close/api/v1/lead/{lead_id}' -X DELETE
```

**Note:** `{lead_id}` stands for a real value; fill it in before sending the request.

Deletes the lead with its contacts, opportunities, tasks, and activities, and can't be undone. A just-deleted lead can still return `200` on `GET` for a short time.

#### Merge Two Leads

```bash
maton api '/close/api/v1/lead/merge' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"source": "lead_aBcD1234", "destination": "lead_eFgH5678"}
JSON
```

Moves everything on `source` into `destination` and deletes `source`.

#### Lead Files

```bash
maton api '/close/api/v1/lead/{lead_id}/files'
```

**Note:** `{lead_id}` stands for a real value; fill it in before sending the request.

Lists files attached to the lead.

### Contacts

#### List Contacts

```bash
maton api '/close/api/v1/contact?lead_id={lead_id}&_limit=25'
```

**Note:** `{lead_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "has_more": false,
  "data": [
    {
      "id": "cont_mNoP3456",
      "lead_id": "lead_aBcD1234",
      "name": "Sam Park",
      "display_name": "Sam Park",
      "title": "CTO",
      "emails": [{"type": "office", "email": "sam@example.com", "is_unsubscribed": false}],
      "phones": [],
      "urls": []
    }
  ]
}
```

#### Get, Create, Update, or Delete a Contact

```bash
maton api '/close/api/v1/contact/{contact_id}'
maton api '/close/api/v1/contact' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"lead_id": "lead_aBcD1234", "name": "Sam Park", "title": "CTO", "emails": [{"type": "office", "email": "sam@example.com"}]}
JSON
maton api '/close/api/v1/contact/{contact_id}' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "CEO"}
JSON
maton api '/close/api/v1/contact/{contact_id}' -X DELETE
```

**Note:** `{contact_id}` stands for a real value; fill it in before sending the request.

A contact belongs to one lead. On `PUT`, an `emails`, `phones`, or `urls` list replaces the whole list, so send every entry to keep.

### Opportunities

#### List Opportunities

```bash
maton api '/close/api/v1/opportunity?status_type=active&_limit=25'
```

**Query parameters:**
- `lead_id`, `user_id`, `status_id` - Filter by lead, owner, or status
- `status_type` - `active`, `won`, or `lost`
- `date_won__gte`, `date_won__lte` - Won-date range (`YYYY-MM-DD`)
- `_limit`, `_skip`, `_fields` - Paging and field selection

**Response:**
```json
{
  "has_more": false,
  "total_results": 1,
  "data": [
    {"id": "oppo_qRsT7890", "lead_id": "lead_aBcD1234", "status_type": "active", "value": 500000}
  ],
  "total_value_one_time": 500000,
  "total_value_one_time_formatted": "$5,000",
  "expected_value_one_time": 250000,
  "count_by_value_period": {"one_time": 1}
}
```

The list also returns totals and expected values for the opportunities it matches.

#### Create an Opportunity

```bash
maton api '/close/api/v1/opportunity' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"lead_id": "lead_aBcD1234", "status_id": "stat_eFgH5678", "value": 500000, "value_period": "one_time", "confidence": 50, "note": "Annual license"}
JSON
```

**Response:**
```json
{
  "id": "oppo_qRsT7890",
  "lead_id": "lead_aBcD1234",
  "lead_name": "Acme",
  "status_id": "stat_eFgH5678",
  "status_label": "Demo Completed",
  "status_type": "active",
  "pipeline_id": "pipe_qRs9012",
  "pipeline_name": "Sales",
  "value": 500000,
  "value_currency": "USD",
  "value_formatted": "$5,000",
  "value_period": "one_time",
  "confidence": 50,
  "expected_value": 250000,
  "user_id": "user_aBcD1234",
  "note": "Annual license"
}
```

`value` is in cents (`500000` is 5,000.00 in the organization's currency); `value_period` is `one_time`, `monthly`, or `annual`. `contact_id` and `user_id` are optional.

#### Get, Update, or Delete an Opportunity

```bash
maton api '/close/api/v1/opportunity/{opportunity_id}'
maton api '/close/api/v1/opportunity/{opportunity_id}' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"status_id": "stat_iJkL9012", "confidence": 100}
JSON
maton api '/close/api/v1/opportunity/{opportunity_id}' -X DELETE
```

**Note:** `{opportunity_id}` stands for a real value; fill it in before sending the request.

Moving an opportunity to a `won` or `lost` status sets `date_won` or `date_lost`.

### Activities

#### List Activities

```bash
maton api '/close/api/v1/activity?lead_id={lead_id}&_limit=25'
```

**Note:** `{lead_id}` stands for a real value; fill it in before sending the request.

**Query parameters:**
- `lead_id`, `contact_id`, `user_id` - Filter by lead, contact, or user
- `date_created__gte`, `date_created__lte` - Creation-date range
- `_type` - Activity types to include, such as `Note,Call`
- `_limit`, `_skip` - Paging

**Response:**
```json
{
  "has_more": false,
  "data": [
    {
      "id": "acti_uVwX1234",
      "_type": "Note",
      "lead_id": "lead_aBcD1234",
      "contact_id": null,
      "user_id": "user_aBcD1234",
      "user_name": "Alex Lee",
      "note": "Spoke with Sam.",
      "note_html": "<body><p>Spoke with Sam.</p></body>",
      "activity_at": "2026-12-06T10:57:03.035000+00:00",
      "source": "api"
    }
  ]
}
```

`api/v1/activity` returns every type on the lead's timeline, newest first. Each type also has its own path that lists, gets, creates, updates, and deletes that type: `note`, `call`, `email`, `emailthread`, `sms`, `meeting`, `whatsapp_message`, `custom`, and read-only histories such as `created`, `status_change/lead`, `status_change/opportunity`, and `task_completed`.

```bash
maton api '/close/api/v1/activity/email?lead_id={lead_id}'
maton api '/close/api/v1/activity/call/{activity_id}'
```

**Note:** `{lead_id}` and `{activity_id}` stand for real values; fill each of them in before sending the request.

#### Add a Note

```bash
maton api '/close/api/v1/activity/note' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"lead_id": "lead_aBcD1234", "note": "Spoke with Sam; follow up after the board meeting."}
JSON
```

Returns the note activity. `note_html` takes rich text instead of `note`; `contact_id` ties the note to a contact.

#### Log a Call

```bash
maton api '/close/api/v1/activity/call' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"lead_id": "lead_aBcD1234", "contact_id": "cont_mNoP3456", "direction": "outbound", "duration": 120, "note": "Discussed pricing"}
JSON
```

Records a call made outside Close; `duration` is in seconds and `direction` is `inbound` or `outbound`. It places no call.

#### Draft or Send an Email

```bash
maton api '/close/api/v1/activity/email' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"lead_id": "lead_aBcD1234", "contact_id": "cont_mNoP3456", "to": ["sam@example.com"], "subject": "Proposal", "body_text": "Hi Sam, ...", "status": "draft"}
JSON
```

`"status": "draft"` saves a draft on the lead. `"outbox"` sends it from the user's connected mailbox (`api/v1/connected_account`), so show the user the recipients and content first; `"scheduled"` with `date_scheduled` sends it later. `template_id` fills the email from a template.

### Tasks

#### List Tasks

```bash
maton api '/close/api/v1/task?is_complete=false&_limit=25'
```

**Query parameters:**
- `lead_id`, `assigned_to` - Filter by lead or assignee
- `is_complete` - `true` or `false`
- `view` - `inbox`, `future`, or `archive`
- `date__gte`, `date__lte` - Due-date range

**Response:**
```json
{
  "has_more": false,
  "total_results": 1,
  "data": [
    {
      "id": "task_yZaB5678",
      "_type": "lead",
      "lead_id": "lead_aBcD1234",
      "lead_name": "Acme",
      "text": "Send the proposal",
      "date": "2026-12-10",
      "assigned_to": "user_aBcD1234",
      "assigned_to_name": "Alex Lee",
      "is_complete": false,
      "priority": "medium",
      "view": "future"
    }
  ]
}
```

#### Create a Task

```bash
maton api '/close/api/v1/task' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"lead_id": "lead_aBcD1234", "text": "Send the proposal", "date": "2026-12-10", "assigned_to": "user_aBcD1234"}
JSON
```

Without `assigned_to` the task goes to the key's user.

#### Complete, Update, or Delete a Task

```bash
maton api '/close/api/v1/task/{task_id}' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"is_complete": true}
JSON
maton api '/close/api/v1/task/{task_id}' -X DELETE
```

**Note:** `{task_id}` stands for a real value; fill it in before sending the request.

`PUT api/v1/task` with filter parameters updates every task they match, such as `?lead_id={lead_id}` with `{"assigned_to": "user_..."}`.

### Search

#### Search Leads, Contacts, or Opportunities

```bash
maton api '/close/api/v1/data/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{
  "query": {
    "type": "and",
    "queries": [
      {"type": "object_type", "object_type": "lead"},
      {"type": "text", "value": "acme", "mode": "full_words"}
    ]
  },
  "_fields": {"lead": ["id", "display_name"]},
  "_limit": 25
}
JSON
```

**Response:**
```json
{
  "cursor": null,
  "data": [
    {"__object_type": "lead", "id": "lead_aBcD1234", "display_name": "Acme"}
  ]
}
```

A read despite the `POST`. `object_type` is `lead`, `contact`, or `opportunity`. A `text` query needs `mode`: `full_words`, `phrase`, or `beginning_of_words`. To match one field, use a field condition:

```json
{"type": "field_condition", "field": {"type": "regular_field", "object_type": "lead", "field_name": "display_name"}, "condition": {"type": "text", "mode": "full_words", "value": "Acme"}}
```

Other query types include `has_related` (leads with matching contacts, opportunities, or activities), `in_status`, and `id`. Pass `cursor` back for the next page until it is `null`. The query Close builds for a Smart View is the easiest starting point for complex filters; saved Smart Views are under `api/v1/saved_search`.

### Custom Fields

```bash
maton api '/close/api/v1/custom_field/lead'
maton api '/close/api/v1/custom_field/contact'
maton api '/close/api/v1/custom_field/opportunity'
maton api '/close/api/v1/custom_field/activity'
```

Each returns `data`, a list of fields with `id`, `name`, `type` (`text`, `number`, `date`, `choices`, `user`, `contact`, and more), and `choices`. Read and write values on the record as `custom.cf_{field_id}`. `api/v1/custom_field/shared` holds fields shared across object types; `api/v1/custom_object_type` and `api/v1/custom_object` hold custom objects.

### Sequences and Templates

#### List Sequences and Enrollments

```bash
maton api '/close/api/v1/sequence'
maton api '/close/api/v1/sequence_subscription?lead_id={lead_id}'
```

**Note:** `{lead_id}` stands for a real value; fill it in before sending the request.

Both return `data` and `has_more`. A subscription shows the contact, the sequence, its `status` (`active`, `paused`, `finished`), and the sender.

#### Enroll a Contact in a Sequence

```bash
maton api '/close/api/v1/sequence_subscription' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"sequence_id": "seq_cDeF1234", "contact_id": "cont_mNoP3456", "contact_email": "sam@example.com", "sender_account_id": "emailacct_gHiJ5678", "sender_name": "Alex Lee", "sender_email": "you@example.com"}
JSON
```

Starts emailing the contact on the sequence's schedule. `PUT api/v1/sequence_subscription/{subscription_id}` with `{"status": "paused"}` pauses it.

#### Email and SMS Templates

```bash
maton api '/close/api/v1/email_template'
maton api '/close/api/v1/email_template/{template_id}/render?lead_id={lead_id}'
maton api '/close/api/v1/sms_template'
```

**Note:** `{template_id}` and `{lead_id}` stand for real values; fill each of them in before sending the request.

`render` fills a template's variables for one lead and returns the subject and body without sending anything.

### Reporting

#### Activity Report

```bash
maton api '/close/api/v1/report/activity' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"datetime_range": {"start": "2026-12-01T00:00:00Z", "end": "2026-12-07T00:00:00Z"}, "type": "comparison", "metrics": ["calls.outbound.all.count", "leads.contacted.all.count"]}
JSON
```

**Response:**
```json
{
  "aggregations": {"totals": {"calls.outbound.all.count": 1}},
  "data": [{"user_id": "user_aBcD1234", "calls.outbound.all.count": 1}],
  "lookup": {"user": {"user_aBcD1234": {"display": "Alex Lee"}}}
}
```

A read despite the `POST`. `type` is `overview` (totals over time) or `comparison` (one row per user); `users` limits it to some users. Metric keys come from `GET api/v1/report/activity/metrics`, which lists over 100 with a name and description.

#### Status and Funnel Reports

```bash
maton api '/close/api/v1/report/statuses/lead/{organization_id}'
maton api '/close/api/v1/report/statuses/opportunity/{organization_id}'
```

**Note:** `{organization_id}` stands for a real value; fill it in before sending the request.

Status reports count how leads or opportunities moved between statuses; `date_start` and `date_end` set the range. `POST api/v1/report/funnel/opportunity/stages` and `.../totals` report a pipeline's funnel and need `pipeline`, a `type` such as `created-cohort`, and a cohort date range.

### Webhooks and Events

```bash
maton api '/close/api/v1/event?_limit=25'
maton api '/close/api/v1/webhook'
```

`api/v1/event` is the organization's change log, newest first: each event has `object_type`, `object_id`, `action` (`created`, `updated`, `deleted`), `changed_fields`, `data`, and `previous_data`. Filter by `lead_id`, `object_type` (such as `lead`, `contact`, `opportunity`, `task.lead`, `activity.note`), `object_id`, `action`, or `user_id`; Close accepts only some combinations, such as `lead_id` alone, `object_type` with `lead_id`, or `object_id` with `action`, and names the allowed ones when a request mixes others. Page with `cursor_next`. `POST api/v1/webhook` with `url` and `events` sends matching events to that URL, so create one only for a URL the user controls.

### More Endpoints

The connection reaches the rest of the Close API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/close#permissions. They include comments and comment threads, connected accounts, phone numbers and dialer sessions, forms, scheduling links, outcomes, playbooks, exports, bulk actions (edit, delete, email, sequence enrollment over a search query), groups, roles, memberships, send-as associations, integration links, and unsubscribed emails.

### Notes

- **Errors:** `400` validation (`{"errors": [], "field-errors": {"name": "..."}}`), `401` a wrong or deleted key, `403` "API key does not have the required scope" a write with a read-only key, `404` not found, `429` rate limited.
- **Pagination:** `_limit` and `_skip` on list endpoints, with `has_more`; search uses `cursor`. Deep `_skip` values are slow: use search with a cursor for large exports.
- **Rate limits** apply per organization and endpoint group; a `429` carries a `RateLimit` header with the seconds until reset (`reset=...`): wait that long before retrying.
- **Dates** are ISO 8601; money values are integers in cents.

### Resources

- [Close API documentation](https://developer.close.com/)
- [Close connection guide](https://www.maton.ai/docs/connections/close)
- [Maton CLI Manual](https://cli.maton.ai/manual)
