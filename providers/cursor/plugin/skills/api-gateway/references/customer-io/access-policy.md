# Customer.io access policy

An access policy limits which endpoints Customer.io connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/customer-io#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Customer.io: its 127 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create customer-io --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v1/activities"},
    {"method": "GET", "path": "v1/assets"},
    {"method": "GET", "path": "v1/assets/files/{id}"},
    {"method": "GET", "path": "v1/assets/folders"},
    {"method": "GET", "path": "v1/assets/folders/{id}"},
    {"method": "GET", "path": "v1/account/audit_logs"},
    {"method": "GET", "path": "v1/account/audit_logs/{id}"},
    {"method": "GET", "path": "v1/audit_logs"},
    {"method": "GET", "path": "v1/audit_logs/{id}"},
    {"method": "GET", "path": "v1/campaigns"},
    {"method": "GET", "path": "v1/campaigns/{id}"},
    {"method": "GET", "path": "v1/campaigns/{id}/actions"},
    {"method": "GET", "path": "v1/campaigns/{id}/actions/{id}"},
    {"method": "GET", "path": "v1/campaigns/{id}/actions/{id}/language/{id}"},
    {"method": "GET", "path": "v1/campaigns/{id}/actions/{id}/metrics"},
    {"method": "GET", "path": "v1/campaigns/{id}/actions/{id}/metrics/links"},
    {"method": "GET", "path": "v1/campaigns/{id}/journey_metrics"},
    {"method": "GET", "path": "v1/campaigns/{id}/messages"},
    {"method": "GET", "path": "v1/campaigns/{id}/metrics"},
    {"method": "GET", "path": "v1/campaigns/{id}/metrics/links"},
    {"method": "GET", "path": "v1/broadcasts"},
    {"method": "GET", "path": "v1/broadcasts/{id}"},
    {"method": "GET", "path": "v1/broadcasts/{id}/actions"},
    {"method": "GET", "path": "v1/broadcasts/{id}/actions/{id}"},
    {"method": "GET", "path": "v1/broadcasts/{id}/actions/{id}/language/{id}"},
    {"method": "GET", "path": "v1/broadcasts/{id}/actions/{id}/metrics"},
    {"method": "GET", "path": "v1/broadcasts/{id}/actions/{id}/metrics/links"},
    {"method": "GET", "path": "v1/broadcasts/{id}/messages"},
    {"method": "GET", "path": "v1/broadcasts/{id}/metrics"},
    {"method": "GET", "path": "v1/broadcasts/{id}/metrics/links"},
    {"method": "GET", "path": "v1/broadcasts/{id}/triggers"},
    {"method": "GET", "path": "v1/campaigns/{id}/triggers/{id}"},
    {"method": "GET", "path": "v1/campaigns/{id}/triggers/{id}/errors"},
    {"method": "GET", "path": "v1/collections"},
    {"method": "GET", "path": "v1/collections/sources"},
    {"method": "GET", "path": "v1/collections/sources/{id}"},
    {"method": "GET", "path": "v1/collections/{id}"},
    {"method": "GET", "path": "v1/collections/{id}/content"},
    {"method": "GET", "path": "v1/collections/{id}/sync"},
    {"method": "GET", "path": "v1/collections/{id}/sync/rejects"},
    {"method": "GET", "path": "v1/collections/{id}/writes/{id}"},
    {"method": "GET", "path": "v1/customers"},
    {"method": "POST", "path": "v1/customers"},
    {"method": "POST", "path": "v1/customers/attributes"},
    {"method": "GET", "path": "v1/customers/{id}/activities"},
    {"method": "GET", "path": "v1/customers/{id}/attributes"},
    {"method": "GET", "path": "v1/customers/{id}/messages"},
    {"method": "GET", "path": "v1/customers/{id}/relationships"},
    {"method": "GET", "path": "v1/customers/{id}/segments"},
    {"method": "GET", "path": "v1/customers/{id}/subscription_preferences"},
    {"method": "GET", "path": "v1/design_studio/components"},
    {"method": "GET", "path": "v1/design_studio/components/{id}"},
    {"method": "GET", "path": "v1/design_studio/emails"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/inbox_previews/{id}"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/inbox_previews/{id}/captures/{id}"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/languages"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/languages/{id}"},
    {"method": "POST", "path": "v1/design_studio/emails/{id}/preview"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/publish_status"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/render"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/review"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/unpublished_changes"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/versions"},
    {"method": "GET", "path": "v1/design_studio/emails/{id}/versions/{id}"},
    {"method": "GET", "path": "v1/design_studio/folders"},
    {"method": "GET", "path": "v1/design_studio/folders/{id}"},
    {"method": "GET", "path": "v1/design_studio/inbox_previews/clients"},
    {"method": "GET", "path": "v1/design_studio/inbox_previews/credits"},
    {"method": "GET", "path": "v1/design_studio/inbox_previews/jobs"},
    {"method": "GET", "path": "v1/design_studio/sms"},
    {"method": "GET", "path": "v1/design_studio/sms/{id}"},
    {"method": "GET", "path": "v1/design_studio/whatsapp"},
    {"method": "GET", "path": "v1/design_studio/whatsapp/{id}"},
    {"method": "GET", "path": "v1/design_studio/whatsapp/{id}/status"},
    {"method": "GET", "path": "v1/exports"},
    {"method": "GET", "path": "v1/exports/{id}"},
    {"method": "GET", "path": "v1/exports/{id}/download"},
    {"method": "GET", "path": "v1/imports/{id}"},
    {"method": "GET", "path": "v1/info/ip_addresses"},
    {"method": "GET", "path": "v1/live_notifications/{id}"},
    {"method": "GET", "path": "v1/messages"},
    {"method": "GET", "path": "v1/messages/{id}"},
    {"method": "GET", "path": "v1/messages/{id}/archived_message"},
    {"method": "GET", "path": "v1/newsletters"},
    {"method": "GET", "path": "v1/newsletters/{id}"},
    {"method": "GET", "path": "v1/newsletters/{id}/contents"},
    {"method": "GET", "path": "v1/newsletters/{id}/contents/{id}"},
    {"method": "GET", "path": "v1/newsletters/{id}/contents/{id}/metrics"},
    {"method": "GET", "path": "v1/newsletters/{id}/contents/{id}/metrics/links"},
    {"method": "GET", "path": "v1/newsletters/{id}/language/{id}"},
    {"method": "GET", "path": "v1/newsletters/{id}/messages"},
    {"method": "GET", "path": "v1/newsletters/{id}/metrics"},
    {"method": "GET", "path": "v1/newsletters/{id}/metrics/links"},
    {"method": "GET", "path": "v1/newsletters/{id}/test_group/{id}/language/{id}"},
    {"method": "GET", "path": "v1/newsletters/{id}/test_groups"},
    {"method": "GET", "path": "v1/object_types"},
    {"method": "POST", "path": "v1/objects"},
    {"method": "GET", "path": "v1/objects/{id}/{id}/attributes"},
    {"method": "GET", "path": "v1/objects/{id}/{id}/relationships"},
    {"method": "GET", "path": "v1/customers/{id}/optouts"},
    {"method": "GET", "path": "v1/optouts"},
    {"method": "GET", "path": "v1/segments"},
    {"method": "GET", "path": "v1/segments/{id}"},
    {"method": "GET", "path": "v1/segments/{id}/customer_count"},
    {"method": "GET", "path": "v1/segments/{id}/membership"},
    {"method": "GET", "path": "v1/segments/{id}/used_by"},
    {"method": "GET", "path": "v1/sender_identities"},
    {"method": "GET", "path": "v1/sender_identities/{id}"},
    {"method": "GET", "path": "v1/sender_identities/{id}/used_by"},
    {"method": "GET", "path": "v1/snippets"},
    {"method": "GET", "path": "v1/subscription_channels"},
    {"method": "GET", "path": "v1/subscription_topics"},
    {"method": "GET", "path": "v1/esp/domains/{id}/suppression/{id}"},
    {"method": "GET", "path": "v1/esp/search_suppression/{id}"},
    {"method": "GET", "path": "v1/esp/suppression/{id}"},
    {"method": "GET", "path": "v1/transactional"},
    {"method": "GET", "path": "v1/transactional/{id}"},
    {"method": "GET", "path": "v1/transactional/{id}/contents"},
    {"method": "GET", "path": "v1/transactional/{id}/contents/{id}"},
    {"method": "GET", "path": "v1/transactional/{id}/language/{id}"},
    {"method": "GET", "path": "v1/transactional/{id}/messages"},
    {"method": "GET", "path": "v1/transactional/{id}/metrics"},
    {"method": "GET", "path": "v1/transactional/{id}/metrics/links"},
    {"method": "GET", "path": "v1/reporting_webhooks"},
    {"method": "GET", "path": "v1/reporting_webhooks/{id}"},
    {"method": "GET", "path": "v1/workspaces"}
  ],
  "deny": []
}
```

## Endpoints

The Customer.io endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v1/activities | read | activities | List activities. |
| GET | v1/assets | read | assets | List file assets. |
| POST | v1/assets/files | write | assets | Create a file asset. |
| GET | v1/assets/files/{id} | read | assets | Get a file asset. |
| PUT | v1/assets/files/{id} | write | assets | Update a file asset. |
| DELETE | v1/assets/files/{id} | write | assets | Delete a file asset. |
| GET | v1/assets/folders | read | assets | List folders. |
| POST | v1/assets/folders | write | assets | Create a folder. |
| GET | v1/assets/folders/{id} | read | assets | Get a folder. |
| PUT | v1/assets/folders/{id} | write | assets | Update a folder. |
| DELETE | v1/assets/folders/{id} | write | assets | Delete a folder. |
| GET | v1/account/audit_logs | read | audit logs | List account audit logs. |
| GET | v1/account/audit_logs/{id} | read | audit logs | Get an account audit log entry. |
| GET | v1/audit_logs | read | audit logs | List workspace audit logs. |
| GET | v1/audit_logs/{id} | read | audit logs | Get a workspace audit log entry. |
| GET | v1/campaigns | read | automations | List automations. |
| GET | v1/campaigns/{id} | read | automations | Get an automation. |
| GET | v1/campaigns/{id}/actions | read | automations | List automation actions. |
| GET | v1/campaigns/{id}/actions/{id} | read | automations | Get an automation action. |
| PUT | v1/campaigns/{id}/actions/{id} | write | automations | Update an automation action. |
| GET | v1/campaigns/{id}/actions/{id}/language/{id} | read | automations | Get a translation of an automation message. |
| PUT | v1/campaigns/{id}/actions/{id}/language/{id} | write | automations | Update a translation of an automation message. |
| GET | v1/campaigns/{id}/actions/{id}/metrics | read | automations | Get automation action metrics. |
| GET | v1/campaigns/{id}/actions/{id}/metrics/links | read | automations | Get link metrics for an action. |
| GET | v1/campaigns/{id}/journey_metrics | read | automations | Get automation journey metrics. |
| GET | v1/campaigns/{id}/messages | read | automations | Get automation message metadata. |
| GET | v1/campaigns/{id}/metrics | read | automations | Get automation metrics. |
| GET | v1/campaigns/{id}/metrics/links | read | automations | Get automation link metrics. |
| GET | v1/broadcasts | read | broadcasts | List broadcasts. |
| GET | v1/broadcasts/{id} | read | broadcasts | Get a broadcast. |
| GET | v1/broadcasts/{id}/actions | read | broadcasts | List broadcast actions. |
| GET | v1/broadcasts/{id}/actions/{id} | read | broadcasts | Get a broadcast action. |
| PUT | v1/broadcasts/{id}/actions/{id} | write | broadcasts | Update a broadcast action. |
| GET | v1/broadcasts/{id}/actions/{id}/language/{id} | read | broadcasts | Get a translation of a broadcast message. |
| PUT | v1/broadcasts/{id}/actions/{id}/language/{id} | write | broadcasts | Update a translation of a broadcast message. |
| GET | v1/broadcasts/{id}/actions/{id}/metrics | read | broadcasts | Get broadcast action metrics. |
| GET | v1/broadcasts/{id}/actions/{id}/metrics/links | read | broadcasts | Get broadcast action link metrics. |
| GET | v1/broadcasts/{id}/messages | read | broadcasts | Get messages for a broadcast. |
| GET | v1/broadcasts/{id}/metrics | read | broadcasts | Get broadcast metrics. |
| GET | v1/broadcasts/{id}/metrics/links | read | broadcasts | Get broadcast link metrics. |
| GET | v1/broadcasts/{id}/triggers | read | broadcasts | Get broadcast triggers. |
| POST | v1/campaigns/{id}/triggers | write | broadcasts | Send an API-triggered broadcast. |
| GET | v1/campaigns/{id}/triggers/{id} | read | broadcasts | Get the status of a broadcast. |
| POST | v1/campaigns/{id}/triggers/{id}/cancel | write | broadcasts | Cancel a scheduled broadcast. |
| GET | v1/campaigns/{id}/triggers/{id}/errors | read | broadcasts | Get broadcast error descriptions. |
| GET | v1/collections | read | collections | List your collections. |
| POST | v1/collections | write | collections | Create a collection. |
| GET | v1/collections/sources | read | collections | List collection sources. |
| POST | v1/collections/sources | write | collections | Connect a collection source. |
| GET | v1/collections/sources/{id} | read | collections | Look up a collection source. |
| DELETE | v1/collections/sources/{id} | write | collections | Delete a collection source. |
| POST | v1/collections/sources/{id}/check | write | collections | Check a collection source. |
| GET | v1/collections/{id} | read | collections | Lookup a collection. |
| PUT | v1/collections/{id} | write | collections | Update a collection. |
| DELETE | v1/collections/{id} | write | collections | Delete a collection. |
| GET | v1/collections/{id}/content | read | collections | Lookup collection contents. |
| PUT | v1/collections/{id}/content | write | collections | Update the contents of a collection. |
| GET | v1/collections/{id}/sync | read | collections | Look up a collection’s sync. |
| PUT | v1/collections/{id}/sync | write | collections | Sync a collection from a source. |
| DELETE | v1/collections/{id}/sync | write | collections | Stop a collection’s sync. |
| POST | v1/collections/{id}/sync/poll | write | collections | Check a sync’s folder now. |
| GET | v1/collections/{id}/sync/rejects | read | collections | List rejected sync rows. |
| POST | v1/collections/{id}/writes | write | collections | Write to a collection. |
| GET | v1/collections/{id}/writes/{id} | read | collections | Look up a collection write. |
| GET | v1/customers | read | customers | Get customers by email. |
| POST | v1/customers | read | customers | Search for customers. |
| POST | v1/customers/attributes | read | customers | List customers, attributes, and devices. |
| GET | v1/customers/{id}/activities | read | customers | Lookup a customer’s activities. |
| GET | v1/customers/{id}/attributes | read | customers | Lookup a customer’s attributes. |
| GET | v1/customers/{id}/messages | read | customers | Lookup messages sent to a customer. |
| GET | v1/customers/{id}/relationships | read | customers | Lookup a customer’s relationships. |
| GET | v1/customers/{id}/segments | read | customers | Lookup a customer’s segments. |
| GET | v1/customers/{id}/subscription_preferences | read | customers | Lookup a customer’s subscription preferences. |
| POST | v1/data_index/attributes | write | data index | Add or update attributes. |
| POST | v1/data_index/events | write | data index | Add or update events. |
| GET | v1/design_studio/components | read | design studio | List components. |
| POST | v1/design_studio/components | write | design studio | Create a component. |
| GET | v1/design_studio/components/{id} | read | design studio | Get a component. |
| PUT | v1/design_studio/components/{id} | write | design studio | Update a component. |
| DELETE | v1/design_studio/components/{id} | write | design studio | Delete a component. |
| GET | v1/design_studio/emails | read | design studio | List emails. |
| POST | v1/design_studio/emails | write | design studio | Create an email. |
| GET | v1/design_studio/emails/{id} | read | design studio | Get an email. |
| PUT | v1/design_studio/emails/{id} | write | design studio | Update an email. |
| DELETE | v1/design_studio/emails/{id} | write | design studio | Delete an email. |
| POST | v1/design_studio/emails/{id}/inbox_previews | write | design studio | Send for inbox previews. |
| GET | v1/design_studio/emails/{id}/inbox_previews/{id} | read | design studio | Get an inbox preview job. |
| GET | v1/design_studio/emails/{id}/inbox_previews/{id}/captures/{id} | read | design studio | Get a preview screenshot. |
| GET | v1/design_studio/emails/{id}/languages | read | design studio | List email translations. |
| POST | v1/design_studio/emails/{id}/languages | write | design studio | Create an email translation. |
| GET | v1/design_studio/emails/{id}/languages/{id} | read | design studio | Get an email translation. |
| PUT | v1/design_studio/emails/{id}/languages/{id} | write | design studio | Update an email translation. |
| DELETE | v1/design_studio/emails/{id}/languages/{id} | write | design studio | Delete an email translation. |
| POST | v1/design_studio/emails/{id}/link | write | design studio | Link an email to a workflow. |
| POST | v1/design_studio/emails/{id}/preview | read | design studio | Preview an email. |
| POST | v1/design_studio/emails/{id}/publish | write | design studio | Publish an email. |
| GET | v1/design_studio/emails/{id}/publish_status | read | design studio | Get publish status. |
| GET | v1/design_studio/emails/{id}/render | read | design studio | Render an email. |
| GET | v1/design_studio/emails/{id}/review | read | design studio | Review an email. |
| POST | v1/design_studio/emails/{id}/test_send | write | design studio | Send a test email. |
| GET | v1/design_studio/emails/{id}/unpublished_changes | read | design studio | Check for unpublished changes. |
| GET | v1/design_studio/emails/{id}/versions | read | design studio | List email versions. |
| POST | v1/design_studio/emails/{id}/versions | write | design studio | Save an email version. |
| GET | v1/design_studio/emails/{id}/versions/{id} | read | design studio | Get an email version. |
| DELETE | v1/design_studio/emails/{id}/versions/{id} | write | design studio | Delete an email version. |
| POST | v1/design_studio/emails/{id}/versions/{id}/restore | write | design studio | Restore an email version. |
| GET | v1/design_studio/folders | read | design studio | List folders. |
| POST | v1/design_studio/folders | write | design studio | Create a folder. |
| GET | v1/design_studio/folders/{id} | read | design studio | Get a folder. |
| PUT | v1/design_studio/folders/{id} | write | design studio | Update a folder. |
| DELETE | v1/design_studio/folders/{id} | write | design studio | Delete a folder. |
| GET | v1/design_studio/inbox_previews/clients | read | design studio | List inbox preview options. |
| GET | v1/design_studio/inbox_previews/credits | read | design studio | Get preview credit balance. |
| GET | v1/design_studio/inbox_previews/jobs | read | design studio | List inbox preview history. |
| GET | v1/design_studio/sms | read | design studio | List SMS. |
| POST | v1/design_studio/sms | write | design studio | Create an SMS. |
| GET | v1/design_studio/sms/{id} | read | design studio | Get an SMS. |
| PUT | v1/design_studio/sms/{id} | write | design studio | Update an SMS. |
| DELETE | v1/design_studio/sms/{id} | write | design studio | Delete an SMS. |
| POST | v1/design_studio/sms/{id}/link | write | design studio | Link an SMS to a workflow. |
| POST | v1/design_studio/sms/{id}/publish | write | design studio | Publish an SMS. |
| GET | v1/design_studio/whatsapp | read | design studio | List WhatsApp templates. |
| POST | v1/design_studio/whatsapp | write | design studio | Create a WhatsApp template. |
| GET | v1/design_studio/whatsapp/{id} | read | design studio | Get a WhatsApp template. |
| PUT | v1/design_studio/whatsapp/{id} | write | design studio | Update a WhatsApp template. |
| DELETE | v1/design_studio/whatsapp/{id} | write | design studio | Delete a WhatsApp template. |
| POST | v1/design_studio/whatsapp/{id}/link | write | design studio | Link a WhatsApp template to a workflow. |
| POST | v1/design_studio/whatsapp/{id}/publish | write | design studio | Publish a WhatsApp template. |
| GET | v1/design_studio/whatsapp/{id}/status | read | design studio | Get a WhatsApp template’s Meta status. |
| POST | v1/design_studio/whatsapp/{id}/submit | write | design studio | Submit a WhatsApp template to Meta. |
| GET | v1/exports | read | exports | List exports. |
| POST | v1/exports/customers | write | exports | Export customer data. |
| POST | v1/exports/deliveries | write | exports | Export information about deliveries. |
| GET | v1/exports/{id} | read | exports | Get an export. |
| GET | v1/exports/{id}/download | read | exports | Download an export. |
| POST | v1/imports | write | imports | Import items in bulk. |
| GET | v1/imports/{id} | read | imports | Retrieve a bulk import. |
| GET | v1/info/ip_addresses | read | info | List IP addresses. |
| POST | v1/live_notifications/end | write | live notifications | End a live notification. |
| POST | v1/live_notifications/start | write | live notifications | Start a live notification. |
| POST | v1/live_notifications/update | write | live notifications | Update a live notification. |
| GET | v1/live_notifications/{id} | read | live notifications | Get a live notification’s status. |
| GET | v1/messages | read | messages | List messages. |
| GET | v1/messages/{id} | read | messages | Get a message. |
| GET | v1/messages/{id}/archived_message | read | messages | Get an archived message. |
| GET | v1/newsletters | read | newsletters | List one-time sends. |
| POST | v1/newsletters | write | newsletters | Create and send a one-time send. |
| GET | v1/newsletters/{id} | read | newsletters | Get a one-time send. |
| DELETE | v1/newsletters/{id} | write | newsletters | Delete a one-time send. |
| GET | v1/newsletters/{id}/contents | read | newsletters | List one-time send variants. |
| GET | v1/newsletters/{id}/contents/{id} | read | newsletters | Get a one-time send variant. |
| PUT | v1/newsletters/{id}/contents/{id} | write | newsletters | Update a one-time send variant. |
| GET | v1/newsletters/{id}/contents/{id}/metrics | read | newsletters | Get metrics for a test or translation variant of a one-time send. |
| GET | v1/newsletters/{id}/contents/{id}/metrics/links | read | newsletters | Get click metrics for links in one-time send variants. |
| POST | v1/newsletters/{id}/language | write | newsletters | Add a translation to a one-time send. |
| GET | v1/newsletters/{id}/language/{id} | read | newsletters | Get a one-time send translation. |
| PUT | v1/newsletters/{id}/language/{id} | write | newsletters | Update a translation of a one-time send. |
| DELETE | v1/newsletters/{id}/language/{id} | write | newsletters | Delete a translation of a one-time send. |
| GET | v1/newsletters/{id}/messages | read | newsletters | Get delivery data for a one-time send. |
| GET | v1/newsletters/{id}/metrics | read | newsletters | Get one-time send metrics. |
| GET | v1/newsletters/{id}/metrics/links | read | newsletters | Get click metrics for one-time send links. |
| POST | v1/newsletters/{id}/schedule | write | newsletters | Schedule a one-time send. |
| POST | v1/newsletters/{id}/send | write | newsletters | Trigger a one-time send. |
| POST | v1/newsletters/{id}/test_group/{id}/language | write | newsletters | Add a translation to a one-time send test group. |
| GET | v1/newsletters/{id}/test_group/{id}/language/{id} | read | newsletters | Get a translation in a one-time send test group. |
| PUT | v1/newsletters/{id}/test_group/{id}/language/{id} | write | newsletters | Update a translation in a one-time send test group. |
| DELETE | v1/newsletters/{id}/test_group/{id}/language/{id} | write | newsletters | Delete a translation in a one-time send test group. |
| GET | v1/newsletters/{id}/test_groups | read | newsletters | List a one-time send’s A/B test groups. |
| POST | v1/newsletters/{id}/test_groups | write | newsletters | Create an A/B test group for a one-time send. |
| GET | v1/object_types | read | objects | List object types. |
| POST | v1/objects | read | objects | Find objects. |
| GET | v1/objects/{id}/{id}/attributes | read | objects | Get Object Attributes. |
| GET | v1/objects/{id}/{id}/relationships | read | objects | Get Object Relationships. |
| GET | v1/customers/{id}/optouts | read | opt-outs | Lookup a customer’s opt-outs. |
| PUT | v1/customers/{id}/optouts | write | opt-outs | Update a customer’s opt-outs. |
| GET | v1/optouts | read | opt-outs | List opt-outs in the workspace. |
| GET | v1/segments | read | segments | List segments. |
| POST | v1/segments | write | segments | Create a manual segment. |
| GET | v1/segments/{id} | read | segments | Get a segment. |
| DELETE | v1/segments/{id} | write | segments | Delete a segment. |
| GET | v1/segments/{id}/customer_count | read | segments | Get a segment customer count. |
| GET | v1/segments/{id}/membership | read | segments | List customers in a segment. |
| GET | v1/segments/{id}/used_by | read | segments | Get a segment’s dependencies. |
| GET | v1/sender_identities | read | sender identities | List sender identities. |
| GET | v1/sender_identities/{id} | read | sender identities | Get a sender. |
| GET | v1/sender_identities/{id}/used_by | read | sender identities | Get sender usage data. |
| GET | v1/snippets | read | snippets | List snippets. |
| POST | v1/snippets | write | snippets | Create a snippet. |
| PUT | v1/snippets | write | snippets | Update snippets. |
| DELETE | v1/snippets/{id} | write | snippets | Delete a snippet. |
| GET | v1/subscription_center/{id}/token | write | subscription center | Generate a subscription center token. Kept out of read: it returns a signed link that lets anyone change the person’s subscription preferences. |
| GET | v1/subscription_channels | read | subscription center | List subscription channels. |
| GET | v1/subscription_topics | read | subscription center | List subscription topics. |
| GET | v1/esp/domains/{id}/suppression/{id} | read | suppression | Get ESP-suppressed emails by domain. |
| GET | v1/esp/search_suppression/{id} | read | suppression | Look up an ESP-suppressed address. |
| GET | v1/esp/suppression/{id} | read | suppression | Get ESP-suppressed emails by type. |
| POST | v1/esp/suppression/{id}/{id} | write | suppression | Suppress an email at the ESP. |
| DELETE | v1/esp/suppression/{id}/{id} | write | suppression | Un-suppress an ESP-suppressed address. |
| POST | v1/send/email | write | transactional | Send a transactional email. |
| POST | v1/send/in_app | write | transactional | Send a transactional in-app message. |
| POST | v1/send/inbox_message | write | transactional | Send a transactional inbox message. |
| POST | v1/send/push | write | transactional | Send a transactional push. |
| POST | v1/send/sms | write | transactional | Send a transactional SMS. |
| POST | v1/send/web_push | write | transactional | Send a transactional web push. |
| POST | v1/send/whatsapp | write | transactional | Send a transactional WhatsApp message. |
| GET | v1/transactional | read | transactional | List transactional messages. |
| GET | v1/transactional/{id} | read | transactional | Get a transactional message. |
| PUT | v1/transactional/{id}/content/{id} | write | transactional | Update a transactional message. |
| GET | v1/transactional/{id}/contents | read | transactional | List all variants of a transactional message. |
| GET | v1/transactional/{id}/contents/{id} | read | transactional | Get a translation of a transactional by ID. |
| GET | v1/transactional/{id}/language/{id} | read | transactional | Get a translation of a transactional message. |
| PUT | v1/transactional/{id}/language/{id} | write | transactional | Update a translation of a transactional message. |
| GET | v1/transactional/{id}/messages | read | transactional | Get transactional message deliveries. |
| GET | v1/transactional/{id}/metrics | read | transactional | Get transactional message metrics. |
| GET | v1/transactional/{id}/metrics/links | read | transactional | Get transactional message link metrics. |
| GET | v1/reporting_webhooks | read | webhooks | List reporting webhooks. |
| POST | v1/reporting_webhooks | write | webhooks | Create a reporting webhook. |
| GET | v1/reporting_webhooks/{id} | read | webhooks | Get a reporting webhook. |
| PUT | v1/reporting_webhooks/{id} | write | webhooks | Update a webhook configuration. |
| DELETE | v1/reporting_webhooks/{id} | write | webhooks | Delete a reporting webhook. |
| GET | v1/workspaces | read | workspaces | List workspaces. |
