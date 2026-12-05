# Intercom access policy

An access policy limits which endpoints Intercom connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/intercom#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Intercom: its 125 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create intercom --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "admins"},
    {"method": "GET", "path": "admins/activity_log_event_types"},
    {"method": "GET", "path": "admins/activity_logs"},
    {"method": "POST", "path": "admins/activity_logs/search"},
    {"method": "GET", "path": "admins/{id}"},
    {"method": "GET", "path": "ai/content_import_sources"},
    {"method": "GET", "path": "ai/content_import_sources/{id}"},
    {"method": "GET", "path": "ai/external_pages"},
    {"method": "GET", "path": "ai/external_pages/{id}"},
    {"method": "GET", "path": "articles"},
    {"method": "GET", "path": "articles/search"},
    {"method": "GET", "path": "articles/{id}"},
    {"method": "GET", "path": "articles/{id}/draft"},
    {"method": "GET", "path": "articles/{id}/versions"},
    {"method": "GET", "path": "articles/{id}/versions/{id}"},
    {"method": "GET", "path": "audiences"},
    {"method": "GET", "path": "audiences/{id}"},
    {"method": "GET", "path": "away_status_reasons"},
    {"method": "GET", "path": "brands"},
    {"method": "GET", "path": "brands/{id}"},
    {"method": "GET", "path": "calls"},
    {"method": "POST", "path": "calls/search"},
    {"method": "GET", "path": "calls/{id}"},
    {"method": "GET", "path": "calls/{id}/recording"},
    {"method": "GET", "path": "calls/{id}/transcript"},
    {"method": "GET", "path": "companies"},
    {"method": "POST", "path": "companies/list"},
    {"method": "GET", "path": "companies/scroll"},
    {"method": "POST", "path": "companies/search"},
    {"method": "GET", "path": "companies/{id}"},
    {"method": "GET", "path": "companies/{id}/contacts"},
    {"method": "GET", "path": "companies/{id}/notes"},
    {"method": "GET", "path": "companies/{id}/segments"},
    {"method": "GET", "path": "contacts"},
    {"method": "GET", "path": "contacts/activities"},
    {"method": "GET", "path": "contacts/bulk/{id}"},
    {"method": "GET", "path": "contacts/deleted"},
    {"method": "GET", "path": "contacts/find_by_external_id/{id}"},
    {"method": "POST", "path": "contacts/search"},
    {"method": "GET", "path": "contacts/{id}"},
    {"method": "GET", "path": "contacts/{id}/banners"},
    {"method": "GET", "path": "contacts/{id}/companies"},
    {"method": "GET", "path": "contacts/{id}/granted_companies"},
    {"method": "GET", "path": "contacts/{id}/merge_histories"},
    {"method": "GET", "path": "contacts/{id}/notes"},
    {"method": "GET", "path": "contacts/{id}/segments"},
    {"method": "GET", "path": "contacts/{id}/subscriptions"},
    {"method": "GET", "path": "contacts/{id}/tags"},
    {"method": "GET", "path": "content/search"},
    {"method": "GET", "path": "content_snippets"},
    {"method": "GET", "path": "content_snippets/{id}"},
    {"method": "GET", "path": "conversations"},
    {"method": "GET", "path": "conversations/attributes"},
    {"method": "GET", "path": "conversations/attributes/{id}"},
    {"method": "GET", "path": "conversations/deleted"},
    {"method": "POST", "path": "conversations/search"},
    {"method": "GET", "path": "conversations/{id}"},
    {"method": "GET", "path": "conversations/{id}/handling_events"},
    {"method": "GET", "path": "conversations/{id}/hitl_events"},
    {"method": "GET", "path": "conversations/{id}/side_conversations"},
    {"method": "GET", "path": "conversations/{id}/team_handling_segments"},
    {"method": "GET", "path": "custom_object_instances/{id}"},
    {"method": "GET", "path": "custom_object_instances/{id}/{id}"},
    {"method": "GET", "path": "data_attributes"},
    {"method": "GET", "path": "download/content/data/{id}"},
    {"method": "GET", "path": "download/reporting_data/{id}"},
    {"method": "GET", "path": "dynamic_contents"},
    {"method": "GET", "path": "dynamic_contents/{id}"},
    {"method": "GET", "path": "emails"},
    {"method": "GET", "path": "emails/{id}"},
    {"method": "GET", "path": "events"},
    {"method": "GET", "path": "export/content/data/{id}"},
    {"method": "GET", "path": "export/reporting_data/get_datasets"},
    {"method": "GET", "path": "export/reporting_data/{id}"},
    {"method": "GET", "path": "export/workflows/{id}"},
    {"method": "POST", "path": "fin/capabilities"},
    {"method": "GET", "path": "fin_voice/collect/{id}"},
    {"method": "GET", "path": "fin_voice/conversation/{id}"},
    {"method": "GET", "path": "fin_voice/external_id/{id}"},
    {"method": "GET", "path": "fin_voice/phone_number/{id}"},
    {"method": "GET", "path": "folders"},
    {"method": "GET", "path": "folders/{id}"},
    {"method": "GET", "path": "help_center/collections"},
    {"method": "GET", "path": "help_center/collections/{id}"},
    {"method": "GET", "path": "help_center/help_centers"},
    {"method": "GET", "path": "help_center/help_centers/{id}"},
    {"method": "GET", "path": "help_center/help_centers/{id}/redirects"},
    {"method": "GET", "path": "help_center/help_centers/{id}/redirects/{id}"},
    {"method": "GET", "path": "internal_articles"},
    {"method": "GET", "path": "internal_articles/search"},
    {"method": "GET", "path": "internal_articles/{id}"},
    {"method": "GET", "path": "ip_allowlist"},
    {"method": "GET", "path": "jobs/status/{id}"},
    {"method": "GET", "path": "macros"},
    {"method": "GET", "path": "macros/{id}"},
    {"method": "GET", "path": "me"},
    {"method": "GET", "path": "messages/status"},
    {"method": "GET", "path": "messages/whatsapp/status"},
    {"method": "GET", "path": "news/news_items"},
    {"method": "GET", "path": "news/news_items/{id}"},
    {"method": "GET", "path": "news/newsfeeds"},
    {"method": "GET", "path": "news/newsfeeds/{id}"},
    {"method": "GET", "path": "news/newsfeeds/{id}/items"},
    {"method": "GET", "path": "notes/{id}"},
    {"method": "GET", "path": "office_hours_schedules"},
    {"method": "GET", "path": "office_hours_schedules/{id}"},
    {"method": "GET", "path": "office_hours_schedules/{id}/office_hours_exceptions"},
    {"method": "GET", "path": "office_hours_schedules/{id}/office_hours_exceptions/{id}"},
    {"method": "GET", "path": "roles"},
    {"method": "GET", "path": "roles/{id}"},
    {"method": "GET", "path": "segments"},
    {"method": "GET", "path": "segments/{id}"},
    {"method": "GET", "path": "subscription_types"},
    {"method": "GET", "path": "subscription_types/{id}"},
    {"method": "GET", "path": "tags"},
    {"method": "GET", "path": "tags/{id}"},
    {"method": "GET", "path": "teams"},
    {"method": "GET", "path": "teams/{id}"},
    {"method": "GET", "path": "teams/{id}/metrics"},
    {"method": "GET", "path": "ticket_states"},
    {"method": "GET", "path": "ticket_types"},
    {"method": "GET", "path": "ticket_types/{id}"},
    {"method": "POST", "path": "tickets/search"},
    {"method": "GET", "path": "tickets/{id}"},
    {"method": "GET", "path": "visitors"}
  ],
  "deny": []
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/intercom#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The Intercom endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | admins | read | admins | List all admins. |
| GET | admins/activity_log_event_types | read | admins | List all activity log event types. |
| GET | admins/activity_logs | read | admins | List all activity logs. |
| POST | admins/activity_logs/search | read | admins | Search activity logs. |
| DELETE | admins/remove | write | admins | Remove an admin. |
| GET | admins/{id} | read | admins | Retrieve an admin. |
| PUT | admins/{id}/away | write | admins | Set an admin to away. |
| GET | ai/content_import_sources | read | ai content | List content import sources. |
| POST | ai/content_import_sources | write | ai content | Create a content import source. |
| GET | ai/content_import_sources/{id} | read | ai content | Retrieve a content import source. |
| PUT | ai/content_import_sources/{id} | write | ai content | Update a content import source. |
| DELETE | ai/content_import_sources/{id} | write | ai content | Delete a content import source. |
| GET | ai/external_pages | read | ai content | List external pages. |
| POST | ai/external_pages | write | ai content | Create an external page (or update an external page by external ID). |
| GET | ai/external_pages/{id} | read | ai content | Retrieve an external page. |
| PUT | ai/external_pages/{id} | write | ai content | Update an external page. |
| DELETE | ai/external_pages/{id} | write | ai content | Delete an external page. |
| POST | ai/external_pages/{id}/tags | write | ai content | Add a tag to an external page. |
| DELETE | ai/external_pages/{id}/tags/{id} | write | ai content | Remove a tag from an external page. |
| GET | articles | read | articles | List all articles. |
| POST | articles | write | articles | Create an article. |
| GET | articles/search | read | articles | Search for articles. |
| GET | articles/{id} | read | articles | Retrieve an article. |
| PUT | articles/{id} | write | articles | Update an article. |
| DELETE | articles/{id} | write | articles | Delete an article. |
| GET | articles/{id}/draft | read | articles | Retrieve an article draft. |
| PUT | articles/{id}/draft | write | articles | Stage an article draft. |
| POST | articles/{id}/draft/publish | write | articles | Publish an article draft. |
| POST | articles/{id}/tags | write | articles | Add a tag to an article. |
| DELETE | articles/{id}/tags/{id} | write | articles | Remove a tag from an article. |
| GET | articles/{id}/versions | read | articles | List article versions. |
| GET | articles/{id}/versions/{id} | read | articles | Retrieve an article version. |
| GET | audiences | read | audiences | List all audiences. |
| POST | audiences | write | audiences | Create an audience. |
| GET | audiences/{id} | read | audiences | Retrieve an audience. |
| PUT | audiences/{id} | write | audiences | Update an audience. |
| DELETE | audiences/{id} | write | audiences | Delete an audience. |
| GET | auth_tokens | write | auth tokens | List all auth tokens. Kept out of read: the response can carry credentials. |
| POST | auth_tokens | write | auth tokens | Create an auth token. |
| GET | auth_tokens/{id} | write | auth tokens | Retrieve an auth token. Kept out of read: the response can carry credentials. |
| PATCH | auth_tokens/{id} | write | auth tokens | Update an auth token. |
| GET | away_status_reasons | read | away status reasons | List all away status reasons. |
| GET | brands | read | brands | List all brands. |
| GET | brands/{id} | read | brands | Retrieve a brand. |
| GET | calls | read | calls | List all calls. |
| POST | calls/search | read | calls | List calls with transcripts. |
| GET | calls/{id} | read | calls | Get a call. |
| GET | calls/{id}/recording | read | calls | Get call recording by call id. |
| GET | calls/{id}/transcript | read | calls | Get call transcript by call id. |
| GET | companies | read | companies | Retrieve companies. |
| POST | companies | write | companies | Create or Update a company. |
| POST | companies/list | read | companies | List all companies. |
| GET | companies/scroll | read | companies | Scroll over all companies. |
| POST | companies/search | read | companies | Search companies. |
| GET | companies/{id} | read | companies | Retrieve a company by ID. |
| PUT | companies/{id} | write | companies | Update a company. |
| DELETE | companies/{id} | write | companies | Delete a company. |
| GET | companies/{id}/contacts | read | companies | List attached contacts. |
| GET | companies/{id}/notes | read | notes | List all company notes. |
| POST | companies/{id}/notes | write | notes | Create a company note. |
| GET | companies/{id}/segments | read | companies | List attached segments for companies. |
| GET | contacts | read | contacts | List all contacts. |
| POST | contacts | write | contacts | Create contact. |
| GET | contacts/activities | read | contacts | List all contact activities. |
| POST | contacts/bulk | write | contacts | Bulk create contacts. |
| PUT | contacts/bulk | write | contacts | Bulk update contacts. |
| POST | contacts/bulk/delete | write | contacts | Bulk delete contacts. |
| GET | contacts/bulk/{id} | read | contacts | Get a bulk update job. |
| GET | contacts/deleted | read | contacts | List deleted contacts. |
| GET | contacts/find_by_external_id/{id} | read | contacts | Get a contact by External ID. |
| POST | contacts/merge | write | contacts | Merge two contacts. |
| POST | contacts/merge/preview | write | contacts | Preview a contact merge. |
| POST | contacts/search | read | contacts | Search contacts. |
| GET | contacts/{id} | read | contacts | Get a contact. |
| PUT | contacts/{id} | write | contacts | Update a contact. |
| DELETE | contacts/{id} | write | contacts | Delete a contact. |
| POST | contacts/{id}/archive | write | contacts | Archive contact. |
| GET | contacts/{id}/banners | read | banners | List banners for a contact. |
| POST | contacts/{id}/banners/{id}/dismiss | write | banners | Dismiss a banner for a contact. |
| POST | contacts/{id}/block | write | contacts | Block contact. |
| GET | contacts/{id}/companies | read | contacts | List attached companies for contact. |
| POST | contacts/{id}/companies | write | companies | Attach a Contact to a Company. |
| DELETE | contacts/{id}/companies/{id} | write | companies | Detach a contact from a company. |
| GET | contacts/{id}/granted_companies | read | contacts | List granted companies for a contact. |
| PUT | contacts/{id}/granted_companies | write | contacts | Replace granted companies for a contact. |
| DELETE | contacts/{id}/granted_companies/{id} | write | contacts | Remove a granted company from a contact. |
| GET | contacts/{id}/merge_histories | read | contacts | Get contact merge history. |
| GET | contacts/{id}/notes | read | notes | List all notes. |
| POST | contacts/{id}/notes | write | notes | Create a note. |
| GET | contacts/{id}/segments | read | contacts | List attached segments for contact. |
| GET | contacts/{id}/subscriptions | read | contacts | List subscriptions for a contact. |
| POST | contacts/{id}/subscriptions | write | subscription types | Add subscription to a contact. |
| DELETE | contacts/{id}/subscriptions/{id} | write | subscription types | Remove subscription from a contact. |
| GET | contacts/{id}/tags | read | contacts | List tags attached to a contact. |
| POST | contacts/{id}/tags | write | tags | Add tag to a contact. |
| DELETE | contacts/{id}/tags/{id} | write | tags | Remove tag from a contact. |
| POST | contacts/{id}/unarchive | write | contacts | Unarchive contact. |
| POST | content/bulk_actions | write | content | Run a bulk action on Knowledge Hub content. |
| GET | content/search | read | content | Search knowledge base contents. |
| GET | content_snippets | read | content snippets | List all content snippets. |
| POST | content_snippets | write | content snippets | Create a content snippet. |
| GET | content_snippets/{id} | read | content snippets | Retrieve a content snippet. |
| PUT | content_snippets/{id} | write | content snippets | Update a content snippet. |
| DELETE | content_snippets/{id} | write | content snippets | Delete a content snippet. |
| POST | content_snippets/{id}/tags | write | content snippets | Add a tag to a content snippet. |
| DELETE | content_snippets/{id}/tags/{id} | write | content snippets | Remove a tag from a content snippet. |
| GET | conversations | read | conversations | List all conversations. |
| POST | conversations | write | conversations | Creates a conversation. |
| GET | conversations/attributes | read | conversations attributes | List all conversation attributes. |
| POST | conversations/attributes | write | conversations attributes | Create a conversation attribute. |
| GET | conversations/attributes/{id} | read | conversations attributes | Get a conversation attribute. |
| PUT | conversations/attributes/{id} | write | conversations attributes | Update a conversation attribute. |
| DELETE | conversations/attributes/{id} | write | conversations attributes | Delete (archive) a conversation attribute. |
| POST | conversations/attributes/{id}/options | write | conversations attributes | Add an option to a list conversation attribute. |
| PUT | conversations/attributes/{id}/options/{id} | write | conversations attributes | Update an option on a list conversation attribute. |
| DELETE | conversations/attributes/{id}/options/{id} | write | conversations attributes | Archive an option on a list conversation attribute. |
| GET | conversations/deleted | read | conversations | List all deleted conversation IDs. |
| POST | conversations/redact | write | conversations | Redact a conversation part. |
| POST | conversations/search | read | conversations | Search conversations. |
| POST | conversations/stream/token | write | conversations | Create a conversation stream token. |
| DELETE | conversations/stream/token | write | conversations | Revoke conversation stream tokens. |
| GET | conversations/{id} | read | conversations | Retrieve a conversation. |
| PUT | conversations/{id} | write | conversations | Update a conversation. |
| DELETE | conversations/{id} | write | conversations | Delete a conversation. |
| POST | conversations/{id}/convert | write | conversations | Convert a conversation to a ticket. |
| POST | conversations/{id}/customers | write | conversations | Attach a contact to a conversation. |
| DELETE | conversations/{id}/customers/{id} | write | conversations | Detach a contact from a group conversation. |
| GET | conversations/{id}/handling_events | read | conversations | List handling events. |
| GET | conversations/{id}/hitl_events | read | conversations | List HITL events. |
| POST | conversations/{id}/merge | write | conversations | Merge a conversation. |
| POST | conversations/{id}/parts | write | conversations | Manage a conversation. |
| POST | conversations/{id}/rating | write | conversations | Rate a conversation. |
| POST | conversations/{id}/reply | write | conversations | Reply to a conversation. |
| GET | conversations/{id}/side_conversations | read | conversations | List side conversations. |
| POST | conversations/{id}/tags | write | tags | Add tag to a conversation. |
| DELETE | conversations/{id}/tags/{id} | write | tags | Remove tag from a conversation. |
| GET | conversations/{id}/team_handling_segments | read | conversations | List team handling segments. |
| GET | custom_object_instances/{id} | read | custom object instances | List Custom Object Instances. |
| POST | custom_object_instances/{id} | write | custom object instances | Create or Update a Custom Object Instance. |
| DELETE | custom_object_instances/{id} | write | custom object instances | Delete a Custom Object Instance by External ID. |
| GET | custom_object_instances/{id}/{id} | read | custom object instances | Get Custom Object Instance by ID. |
| DELETE | custom_object_instances/{id}/{id} | write | custom object instances | Delete a Custom Object Instance by ID. |
| GET | data_attributes | read | data attributes | List all data attributes. |
| POST | data_attributes | write | data attributes | Create a data attribute. |
| PUT | data_attributes/{id} | write | data attributes | Update a data attribute. |
| GET | data_connectors | write | data connectors | List all data connectors. Kept out of read: the response can carry credentials. |
| POST | data_connectors | write | data connectors | Create a data connector. |
| GET | data_connectors/{id} | write | data connectors | Retrieve a data connector. Kept out of read: the response can carry credentials. |
| PATCH | data_connectors/{id} | write | data connectors | Update a data connector. |
| DELETE | data_connectors/{id} | write | data connectors | Delete a data connector. |
| GET | data_connectors/{id}/execution_results | write | data connectors | List execution results for a data connector. Kept out of read: the response can carry credentials. |
| GET | data_connectors/{id}/execution_results/{id} | write | data connectors | Retrieve an execution result. Kept out of read: the response can carry credentials. |
| GET | data_connectors/{id}/versions | write | data connectors | List versions of a data connector. Kept out of read: the response can carry credentials. |
| GET | data_connectors/{id}/versions/{id} | write | data connectors | Retrieve a version of a data connector. Kept out of read: the response can carry credentials. |
| PATCH | data_connectors/{id}/versions/{id} | write | data connectors | Update the note on a data connector version. |
| GET | download/content/data/{id} | read | data export | Download content data export. |
| GET | download/reporting_data/{id} | read | reporting data export | Download completed export job data. |
| GET | dynamic_contents | read | dynamic content | List all dynamic content. |
| POST | dynamic_contents | write | dynamic content | Create dynamic content. |
| GET | dynamic_contents/{id} | read | dynamic content | Retrieve dynamic content. |
| PUT | dynamic_contents/{id} | write | dynamic content | Update dynamic content. |
| DELETE | dynamic_contents/{id} | write | dynamic content | Delete dynamic content. |
| POST | ecommerce/connectors/{id}/catalog | write | ecommerce connectors | Upload a product catalog. |
| POST | ecommerce/connectors/{id}/events | write | ecommerce connectors | Submit a product event. |
| GET | emails | read | emails | List all email settings. |
| GET | emails/{id} | read | emails | Retrieve an email setting. |
| GET | events | read | data events | List all data events. |
| POST | events | write | data events | Submit a data event. |
| POST | events/summaries | write | data events | Create event summaries. |
| POST | export/cancel/{id} | write | data export | Cancel content data export. |
| POST | export/content/data | write | data export | Create content data export. |
| GET | export/content/data/{id} | read | data export | Show content data export. |
| POST | export/reporting_data/enqueue | write | reporting data export | Enqueue a new reporting data export job. |
| GET | export/reporting_data/get_datasets | read | reporting data export | List available datasets and attributes. |
| GET | export/reporting_data/{id} | read | reporting data export | Get export job status. |
| GET | export/workflows/{id} | read | workflows | Export a workflow. |
| POST | fin/ask | write | fin agent | Ask Fin. |
| POST | fin/capabilities | read | fin agent | Discover Fin's capabilities. |
| POST | fin/csat | write | fin agent | Submit a CSAT rating. |
| POST | fin/escalate | write | fin agent | Escalate to a human. |
| POST | fin/procedures/{id}/run | write | fin agent | Run a Fin procedure. |
| POST | fin/reply | write | fin agent | Reply to Fin. |
| POST | fin/start | write | fin agent | Start a conversation with Fin. |
| GET | fin_voice/collect/{id} | read | calls | Collect Fin Voice call by ID. |
| GET | fin_voice/conversation/{id} | read | calls | Collect Fin Voice calls by conversation ID. |
| GET | fin_voice/external_id/{id} | read | calls | Collect Fin Voice call by external ID. |
| GET | fin_voice/phone_number/{id} | read | calls | Collect Fin Voice call by phone number. |
| POST | fin_voice/register | write | calls | Register a Fin Voice call. |
| GET | folders | read | folders | List all folders. |
| POST | folders | write | folders | Create a folder. |
| GET | folders/{id} | read | folders | Retrieve a folder. |
| PUT | folders/{id} | write | folders | Update a folder. |
| DELETE | folders/{id} | write | folders | Delete a folder. |
| GET | help_center/collections | read | help center | List all collections. |
| POST | help_center/collections | write | help center | Create a collection. |
| GET | help_center/collections/{id} | read | help center | Retrieve a collection. |
| PUT | help_center/collections/{id} | write | help center | Update a collection. |
| DELETE | help_center/collections/{id} | write | help center | Delete a collection. |
| GET | help_center/help_centers | read | help center | List all Help Centers. |
| GET | help_center/help_centers/{id} | read | help center | Retrieve a Help Center. |
| GET | help_center/help_centers/{id}/redirects | read | help center | List all redirects for a help center. |
| POST | help_center/help_centers/{id}/redirects | write | help center | Create a redirect. |
| GET | help_center/help_centers/{id}/redirects/{id} | read | help center | Retrieve a redirect. |
| DELETE | help_center/help_centers/{id}/redirects/{id} | write | help center | Delete a redirect. |
| GET | internal_articles | read | internal articles | List all articles. |
| POST | internal_articles | write | internal articles | Create an internal article. |
| GET | internal_articles/search | read | internal articles | Search for internal articles. |
| GET | internal_articles/{id} | read | internal articles | Retrieve an internal article. |
| PUT | internal_articles/{id} | write | internal articles | Update an internal article. |
| DELETE | internal_articles/{id} | write | internal articles | Delete an internal article. |
| POST | internal_articles/{id}/tags | write | internal articles | Add a tag to an internal article. |
| DELETE | internal_articles/{id}/tags/{id} | write | internal articles | Remove a tag from an internal article. |
| GET | ip_allowlist | read | ip allowlist | Get IP allowlist settings. |
| PUT | ip_allowlist | write | ip allowlist | Update IP allowlist settings. |
| GET | jobs/status/{id} | read | jobs | Retrieve job status. |
| GET | macros | read | macros | List all macros. |
| GET | macros/{id} | read | macros | Retrieve a macro. |
| GET | me | read | admins | Identify an admin. |
| POST | messages | write | messages | Create a message. |
| GET | messages/status | read | messages | Get statuses of all messages sent based on the specified ruleset_id. |
| GET | messages/whatsapp/status | read | messages | Retrieve WhatsApp message delivery status. |
| GET | news/news_items | read | news | List all news items. |
| POST | news/news_items | write | news | Create a news item. |
| GET | news/news_items/{id} | read | news | Retrieve a news item. |
| PUT | news/news_items/{id} | write | news | Update a news item. |
| DELETE | news/news_items/{id} | write | news | Delete a news item. |
| GET | news/newsfeeds | read | news | List all newsfeeds. |
| GET | news/newsfeeds/{id} | read | news | Retrieve a newsfeed. |
| GET | news/newsfeeds/{id}/items | read | news | List all live newsfeed items. |
| GET | notes/{id} | read | notes | Retrieve a note. |
| DELETE | notes/{id} | write | notes | Delete a note. |
| GET | office_hours_schedules | read | office hours | List all office hours schedules. |
| POST | office_hours_schedules | write | office hours | Create an office hours schedule. |
| GET | office_hours_schedules/{id} | read | office hours | Retrieve an office hours schedule. |
| PUT | office_hours_schedules/{id} | write | office hours | Update an office hours schedule. |
| DELETE | office_hours_schedules/{id} | write | office hours | Delete an office hours schedule. |
| GET | office_hours_schedules/{id}/office_hours_exceptions | read | office hours | List all office hours exceptions. |
| POST | office_hours_schedules/{id}/office_hours_exceptions | write | office hours | Create an office hours exception. |
| GET | office_hours_schedules/{id}/office_hours_exceptions/{id} | read | office hours | Retrieve an office hours exception. |
| PUT | office_hours_schedules/{id}/office_hours_exceptions/{id} | write | office hours | Update an office hours exception. |
| DELETE | office_hours_schedules/{id}/office_hours_exceptions/{id} | write | office hours | Delete an office hours exception. |
| POST | phone_call_redirects | write | switch | Create a phone Switch. |
| GET | roles | read | roles | List all roles. |
| GET | roles/{id} | read | roles | Retrieve a role. |
| GET | segments | read | segments | List all segments. |
| GET | segments/{id} | read | segments | Retrieve a segment. |
| GET | subscription_types | read | subscription types | List subscription types. |
| GET | subscription_types/{id} | read | subscription types | Retrieve a subscription type. |
| GET | tags | read | tags | List all tags. |
| POST | tags | write | tags | Create or update a tag, Tag or untag companies, Tag contacts. |
| GET | tags/{id} | read | tags | Find a specific tag. |
| DELETE | tags/{id} | write | tags | Delete tag. |
| GET | teams | read | teams | List all teams. |
| GET | teams/{id} | read | teams | Retrieve a team. |
| GET | teams/{id}/metrics | read | teams | Retrieve team metrics. |
| GET | ticket_states | read | ticket states | List all ticket states. |
| GET | ticket_types | read | ticket types | List all ticket types. |
| POST | ticket_types | write | ticket types | Create a ticket type. |
| GET | ticket_types/{id} | read | ticket types | Retrieve a ticket type. |
| PUT | ticket_types/{id} | write | ticket types | Update a ticket type. |
| POST | ticket_types/{id}/attributes | write | ticket type attributes | Create a new attribute for a ticket type. |
| PUT | ticket_types/{id}/attributes/{id} | write | ticket type attributes | Update an existing attribute for a ticket type. |
| POST | tickets | write | tickets | Create a ticket. |
| POST | tickets/enqueue | write | tickets | Enqueue create ticket. |
| POST | tickets/search | read | tickets | Search tickets. |
| GET | tickets/{id} | read | tickets | Retrieve a ticket. |
| PUT | tickets/{id} | write | tickets | Update a ticket. |
| DELETE | tickets/{id} | write | tickets | Delete a ticket. |
| POST | tickets/{id}/change_type | write | tickets | Change ticket type. |
| POST | tickets/{id}/linked_conversations | write | tickets | Link a conversation to a ticket. |
| DELETE | tickets/{id}/linked_conversations/{id} | write | tickets | Unlink a conversation from a ticket. |
| POST | tickets/{id}/reply | write | tickets | Reply to a ticket. |
| POST | tickets/{id}/tags | write | tags | Add tag to a ticket. |
| DELETE | tickets/{id}/tags/{id} | write | tags | Remove tag from a ticket. |
| GET | visitors | read | visitors | Retrieve a visitor with User ID. |
| PUT | visitors | write | visitors | Update a visitor. |
| POST | visitors/convert | write | visitors | Convert a visitor. |
