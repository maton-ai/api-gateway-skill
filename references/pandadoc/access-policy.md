# PandaDoc access policy

An access policy limits which endpoints PandaDoc connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/pandadoc#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for PandaDoc: its 54 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create pandadoc --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "public/v1/logs"},
    {"method": "GET", "path": "public/v2/logs"},
    {"method": "GET", "path": "public/v1/sms-opt-outs"},
    {"method": "GET", "path": "public/v1/contacts"},
    {"method": "GET", "path": "public/v1/contacts/{id}"},
    {"method": "GET", "path": "public/v1/content-library-items"},
    {"method": "GET", "path": "public/v1/content-library-items/{id}"},
    {"method": "GET", "path": "public/v1/content-library-items/{id}/details"},
    {"method": "GET", "path": "public/beta/documents/search"},
    {"method": "GET", "path": "public/beta/documents/{id}/ai-metadata"},
    {"method": "GET", "path": "public/beta/documents/{id}/content"},
    {"method": "GET", "path": "public/beta/documents/{id}/summary"},
    {"method": "GET", "path": "public/v1/documents/{id}/attachments"},
    {"method": "GET", "path": "public/v1/documents/{id}/attachments/{id}"},
    {"method": "GET", "path": "public/v1/documents/{id}/attachments/{id}/download"},
    {"method": "GET", "path": "public/v2/documents/{id}/audit-trail"},
    {"method": "GET", "path": "public/beta/documents/{id}/docx-export-tasks/{id}"},
    {"method": "GET", "path": "public/v1/documents/{id}/download"},
    {"method": "GET", "path": "public/v1/documents/{id}/download-protected"},
    {"method": "GET", "path": "public/v1/documents/{id}/fields"},
    {"method": "GET", "path": "public/v1/documents/folders"},
    {"method": "GET", "path": "public/v1/documents/linked-objects"},
    {"method": "GET", "path": "public/v1/documents/{id}/linked-objects"},
    {"method": "GET", "path": "public/v1/documents/{id}/auto-reminders"},
    {"method": "GET", "path": "public/v1/documents/{id}/auto-reminders/status"},
    {"method": "GET", "path": "public/v1/documents/{id}/sections"},
    {"method": "GET", "path": "public/v1/documents/{id}/sections/uploads/{id}"},
    {"method": "GET", "path": "public/v1/documents/{id}/sections/{id}"},
    {"method": "GET", "path": "public/v2/documents/{id}/settings"},
    {"method": "GET", "path": "public/v1/forms"},
    {"method": "GET", "path": "public/v1/members"},
    {"method": "GET", "path": "public/v1/members/current"},
    {"method": "GET", "path": "public/v1/members/{id}"},
    {"method": "GET", "path": "public/v2/notary/notaries"},
    {"method": "GET", "path": "public/v2/notary/notarization-requests"},
    {"method": "GET", "path": "public/v2/notary/notarization-requests/{id}"},
    {"method": "GET", "path": "public/v2/product-catalog/items/search"},
    {"method": "GET", "path": "public/v2/product-catalog/items/{id}"},
    {"method": "GET", "path": "public/v1/documents"},
    {"method": "GET", "path": "public/v1/documents/{id}"},
    {"method": "GET", "path": "public/v1/documents/{id}/details"},
    {"method": "GET", "path": "public/v1/documents/{id}/esign-disclosure"},
    {"method": "GET", "path": "public/beta/templates/{id}/approval-workflow"},
    {"method": "GET", "path": "public/v1/templates/folders"},
    {"method": "GET", "path": "public/v1/templates/{id}/shares"},
    {"method": "GET", "path": "public/v2/templates/{id}/settings"},
    {"method": "GET", "path": "public/v1/templates"},
    {"method": "GET", "path": "public/v1/templates/{id}"},
    {"method": "GET", "path": "public/v1/templates/{id}/details"},
    {"method": "GET", "path": "public/v1/users"},
    {"method": "GET", "path": "public/v1/users/{id}"},
    {"method": "GET", "path": "public/v1/workspaces"},
    {"method": "GET", "path": "public/v1/webhook-events"},
    {"method": "GET", "path": "public/beta/privacy-settings/workspaces/{id}"}
  ],
  "deny": []
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/pandadoc#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The PandaDoc endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | public/v1/logs | read | api logs | List Legacy API Logs. |
| GET | public/v1/logs/{id} | write | api logs | Get Legacy API Log Details. Kept out of read: returns past request and response bodies, which can hold secrets. |
| GET | public/v2/logs | read | api logs | List API Logs. |
| GET | public/v2/logs/{id} | write | api logs | Get API Log Details. Kept out of read: returns past request and response bodies, which can hold secrets. |
| GET | public/v1/sms-opt-outs | read | communication preferences | List Recent SMS Opt-Outs. |
| GET | public/v1/contacts | read | contacts | List contacts. |
| POST | public/v1/contacts | write | contacts | Create contact. |
| GET | public/v1/contacts/{id} | read | contacts | Get Contact Details. |
| PATCH | public/v1/contacts/{id} | write | contacts | Update Contact. |
| DELETE | public/v1/contacts/{id} | write | contacts | Delete Contact. |
| GET | public/v1/content-library-items | read | content library items | List Content Library Item. |
| POST | public/v1/content-library-items | write | content library items | Create Content Library Item. |
| GET | public/v1/content-library-items/{id} | read | content library items | Content Library Item Status. |
| GET | public/v1/content-library-items/{id}/details | read | content library items | Get Content Library Item Details. |
| POST | public/v1/documents | write | create documents | Create Document. |
| DELETE | public/v1/documents | write | delete documents | Delete documents (bulk). |
| DELETE | public/v1/documents/{id} | write | delete documents | Delete Document. |
| POST | public/beta/documents/ai-metadata | write | document ai | Get AI Metadata for Multiple Documents. |
| GET | public/beta/documents/search | read | document ai | Search Documents. |
| GET | public/beta/documents/{id}/ai-metadata | read | document ai | Get AI Metadata for a Document. |
| GET | public/beta/documents/{id}/content | read | document ai | Get Document Content. |
| GET | public/beta/documents/{id}/summary | read | document ai | Get Document Summary. |
| GET | public/v1/documents/{id}/attachments | read | document attachments | List Document Attachments. |
| POST | public/v1/documents/{id}/attachments | write | document attachments | Create Document Attachment. |
| GET | public/v1/documents/{id}/attachments/{id} | read | document attachments | Get Document Attachment Details. |
| DELETE | public/v1/documents/{id}/attachments/{id} | write | document attachments | Delete Document Attachment. |
| GET | public/v1/documents/{id}/attachments/{id}/download | read | document attachments | Download Document Attachment. |
| GET | public/v2/documents/{id}/audit-trail | read | document audit trail | List Document Audit Trail. |
| POST | public/beta/documents/{id}/docx-export-tasks | write | document download and export | Create DOCX Export Task. |
| GET | public/beta/documents/{id}/docx-export-tasks/{id} | read | document download and export | Get DOCX Export Task. |
| GET | public/v1/documents/{id}/download | read | document download and export | Download Document. |
| GET | public/v1/documents/{id}/download-protected | read | document download and export | Download Protected Document. |
| PATCH | public/v1/documents/{id} | write | document editing | Update Document. |
| POST | public/v1/documents/{id}/append-content-library-item | write | document editing | Append Content Library Item to a document. |
| POST | public/v1/documents/{id}/editing-sessions | write | document editing | Create Document Editing Session. |
| GET | public/v1/documents/{id}/fields | read | document fields | List Document Fields. |
| POST | public/v1/documents/{id}/fields | write | document fields | Create Document Fields. |
| PATCH | public/v1/documents/{id}/fields | write | document fields | Update Document Fields Assignment. |
| GET | public/v1/documents/folders | read | document folders | List Document Folders. |
| POST | public/v1/documents/folders | write | document folders | Create Document Folder. |
| PUT | public/v1/documents/folders/{id} | write | document folders | Update Document Folder. |
| POST | public/v1/documents/{id}/move-to-folder/{id} | write | document folders | Move Document to Folder. |
| GET | public/v1/documents/linked-objects | read | document link to crm | List Documents by Linked Object. |
| GET | public/v1/documents/{id}/linked-objects | read | document link to crm | List Document Linked Objects. |
| POST | public/v1/documents/{id}/linked-objects | write | document link to crm | Create Document Linked Object. |
| DELETE | public/v1/documents/{id}/linked-objects/{id} | write | document link to crm | Delete Document Linked Object. |
| POST | public/v1/documents/{id}/linked-objects/{id}/refresh | write | document link to crm | Refresh Document from Linked Object. |
| PATCH | public/v1/documents/ownership | write | document ownership | Transfer All Documents Ownership. |
| PATCH | public/v1/documents/{id}/ownership | write | document ownership | Transfer Document Ownership. |
| POST | public/v1/documents/{id}/recipients | write | document recipients | Add Document Recipient. |
| PATCH | public/v1/documents/{id}/recipients/recipient/{id} | write | document recipients | Update Document Recipient. |
| DELETE | public/v1/documents/{id}/recipients/{id} | write | document recipients | Delete Document Recipient. |
| POST | public/v1/documents/{id}/recipients/{id}/reassign | write | document recipients | Reassign Document Recipient. |
| GET | public/v1/documents/{id}/auto-reminders | read | document reminders | Get Document Auto Reminder Settings. |
| PATCH | public/v1/documents/{id}/auto-reminders | write | document reminders | Update Document Auto Reminder Settings. |
| GET | public/v1/documents/{id}/auto-reminders/status | read | document reminders | Document Auto Reminder Status. |
| POST | public/v1/documents/{id}/send-reminder | write | document reminders | Send Manual Reminder. |
| GET | public/v1/documents/{id}/sections | read | document sections | List Document Sections. |
| POST | public/v1/documents/{id}/sections/uploads | write | document sections | Create Document Section. |
| GET | public/v1/documents/{id}/sections/uploads/{id} | read | document sections | Get Document Section Upload Status. |
| GET | public/v1/documents/{id}/sections/{id} | read | document sections | Document Section Details. |
| DELETE | public/v1/documents/{id}/sections/{id} | write | document sections | Delete Document Section. |
| GET | public/v2/documents/{id}/settings | read | document settings | Get Document Settings. |
| PATCH | public/v2/documents/{id}/settings | write | document settings | Update Document Settings. |
| POST | public/v2/dsv/{id}/add-named-items | write | document structure view | Create DSV Named Items. |
| GET | public/v1/forms | read | forms | List Forms. |
| POST | public/v1/documents/{id}/draft | write | manage document status | Move Document to Draft. |
| PATCH | public/v1/documents/{id}/status | write | manage document status | Update Document Status. |
| GET | public/v1/members | read | members | List Members. |
| GET | public/v1/members/current | read | members | Get Current Member Details. |
| GET | public/v1/members/{id} | read | members | Get Member Details. |
| POST | public/v1/members/{id}/token | write | members | Create Member Token. |
| POST | public/v1/workspaces/{id}/members | write | members | Create Workspace Member. |
| DELETE | public/v1/workspaces/{id}/members/{id} | write | members | Delete Workspace Member. |
| PATCH | public/v1/workspaces/{id}/members/{id}/role | write | members | Update Workspace Member Role. |
| GET | public/v2/notary/notaries | read | notary | List Notaries. |
| GET | public/v2/notary/notarization-requests | read | notary | List Notarization Requests. |
| POST | public/v2/notary/notarization-requests | write | notary | Create Notarization Request. |
| GET | public/v2/notary/notarization-requests/{id} | read | notary | Get Notarization Request Details. |
| DELETE | public/v2/notary/notarization-requests/{id} | write | notary | Delete Notarization Request. |
| POST | public/v2/product-catalog/items | write | product catalog | Create Catalog Item. |
| GET | public/v2/product-catalog/items/search | read | product catalog | Search Catalog Items. |
| GET | public/v2/product-catalog/items/{id} | read | product catalog | Catalog Item Details. |
| PATCH | public/v2/product-catalog/items/{id} | write | product catalog | Update Catalog Item. |
| DELETE | public/v2/product-catalog/items/{id} | write | product catalog | Delete Catalog Item. |
| PATCH | public/v1/documents/{id}/quotes | write | quotes | Update Multiple Quotes. |
| PUT | public/v1/documents/{id}/quotes/{id} | write | quotes | Quote update. |
| GET | public/v1/documents | read | retrieve documents details | List Documents. |
| GET | public/v1/documents/{id} | read | retrieve documents details | Get Document Status. |
| GET | public/v1/documents/{id}/details | read | retrieve documents details | Get Document Details. |
| GET | public/v1/documents/{id}/esign-disclosure | read | retrieve documents details | Document eSign disclosure. |
| POST | public/v1/documents/{id}/send | write | send sign documents | Send Document. |
| POST | public/v1/documents/{id}/session | write | send sign documents | Create Document Signing Session. |
| GET | public/beta/templates/{id}/approval-workflow | read | template approval workflows | Get Template Approval Workflow. |
| PUT | public/beta/templates/{id}/approval-workflow | write | template approval workflows | Update Template Approval Workflow. |
| GET | public/v1/templates/folders | read | template folders | List Template Folders. |
| POST | public/v1/templates/folders | write | template folders | Create Template Folder. |
| PUT | public/v1/templates/folders/{id} | write | template folders | Update Template Folder. |
| GET | public/v1/templates/{id}/shares | read | template settings | Get Template Sharing Settings. |
| PUT | public/v1/templates/{id}/shares | write | template settings | Update Template Sharing Settings. |
| GET | public/v2/templates/{id}/settings | read | template settings | Get Template Settings. |
| PATCH | public/v2/templates/{id}/settings | write | template settings | Update Template Settings. |
| GET | public/v1/templates | read | templates | List Templates. |
| POST | public/v1/templates | write | templates | Create Template. |
| GET | public/v1/templates/{id} | read | templates | Template Status. |
| PATCH | public/v1/templates/{id} | write | templates | Update Template. |
| DELETE | public/v1/templates/{id} | write | templates | Delete Template. |
| GET | public/v1/templates/{id}/details | read | templates | Template Details. |
| POST | public/v1/templates/{id}/duplicate | write | templates | Duplicate Template. |
| POST | public/v1/templates/{id}/editing-sessions | write | templates | Create Template Editing Session. |
| PATCH | public/beta/workspaces/{id} | write | users | Update Workspace. |
| GET | public/v1/users | read | users | List Users. |
| POST | public/v1/users | write | users | Create User. |
| GET | public/v1/users/{id} | read | users | Get User Details. |
| GET | public/v1/workspaces | read | users | List Workspaces. |
| POST | public/v1/workspaces | write | users | Create Workspace. |
| POST | public/v1/workspaces/{id}/api-keys | write | users | Create API Key. |
| POST | public/v1/workspaces/{id}/deactivate | write | users | Deactivate Workspace. |
| GET | public/v1/webhook-events | read | webhook events | List Webhook Events. |
| GET | public/v1/webhook-events/{id} | write | webhook events | Webhook Event Details. Kept out of read: returns the destination URL, delivered request and response bodies, and signature. |
| GET | public/v1/webhook-subscriptions | write | webhook subscriptions | List Webhook Subscriptions. Kept out of read: returns each subscription's shared signing key. |
| POST | public/v1/webhook-subscriptions | write | webhook subscriptions | Create Webhook Subscription. |
| GET | public/v1/webhook-subscriptions/{id} | write | webhook subscriptions | Get Webhook Subscription Details. Kept out of read: returns the subscription's shared signing key. |
| PATCH | public/v1/webhook-subscriptions/{id} | write | webhook subscriptions | Update Webhook Subscription. |
| DELETE | public/v1/webhook-subscriptions/{id} | write | webhook subscriptions | Delete Webhook Subscription. |
| PATCH | public/v1/webhook-subscriptions/{id}/shared-key | write | webhook subscriptions | Update Webhook Subscription Shared Key. |
| GET | public/beta/privacy-settings/workspaces/{id} | read | workspace privacy settings | Workspace Privacy Settings Details. |
| PATCH | public/beta/privacy-settings/workspaces/{id} | write | workspace privacy settings | Update Workspace Privacy Settings. |
