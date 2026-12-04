# Close access policy

An access policy limits which endpoints Close connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/close#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Close: its 145 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create close --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v1/activity/"},
    {"method": "GET", "path": "api/v1/activity/call/"},
    {"method": "GET", "path": "api/v1/activity/call/{id}/"},
    {"method": "GET", "path": "api/v1/activity/created/"},
    {"method": "GET", "path": "api/v1/activity/created/{id}/"},
    {"method": "GET", "path": "api/v1/activity/custom/"},
    {"method": "GET", "path": "api/v1/activity/custom/{id}/"},
    {"method": "GET", "path": "api/v1/activity/email/"},
    {"method": "GET", "path": "api/v1/activity/email/{id}/"},
    {"method": "GET", "path": "api/v1/activity/emailthread/"},
    {"method": "GET", "path": "api/v1/activity/emailthread/{id}/"},
    {"method": "GET", "path": "api/v1/activity/form_submission/"},
    {"method": "GET", "path": "api/v1/activity/form_submission/{id}/"},
    {"method": "GET", "path": "api/v1/activity/import_update/"},
    {"method": "GET", "path": "api/v1/activity/import_update/{id}/"},
    {"method": "GET", "path": "api/v1/activity/lead_merge/"},
    {"method": "GET", "path": "api/v1/activity/lead_merge/{id}/"},
    {"method": "GET", "path": "api/v1/activity/meeting/"},
    {"method": "GET", "path": "api/v1/activity/meeting/{id}/"},
    {"method": "GET", "path": "api/v1/activity/note/"},
    {"method": "GET", "path": "api/v1/activity/note/{id}/"},
    {"method": "GET", "path": "api/v1/activity/sms/"},
    {"method": "GET", "path": "api/v1/activity/sms/{id}/"},
    {"method": "GET", "path": "api/v1/activity/status_change/lead/"},
    {"method": "GET", "path": "api/v1/activity/status_change/lead/{id}/"},
    {"method": "GET", "path": "api/v1/activity/status_change/opportunity/"},
    {"method": "GET", "path": "api/v1/activity/status_change/opportunity/{id}/"},
    {"method": "GET", "path": "api/v1/activity/task_completed/"},
    {"method": "GET", "path": "api/v1/activity/task_completed/{id}/"},
    {"method": "GET", "path": "api/v1/activity/whatsapp_message/"},
    {"method": "GET", "path": "api/v1/activity/whatsapp_message/{id}/"},
    {"method": "GET", "path": "api/v1/blocked_phone_number/"},
    {"method": "GET", "path": "api/v1/blocked_phone_number/settings/"},
    {"method": "GET", "path": "api/v1/blocked_phone_number/{id}/"},
    {"method": "GET", "path": "api/v1/bulk_action/delete/"},
    {"method": "GET", "path": "api/v1/bulk_action/delete/{id}/"},
    {"method": "GET", "path": "api/v1/bulk_action/edit/"},
    {"method": "GET", "path": "api/v1/bulk_action/edit/{id}/"},
    {"method": "GET", "path": "api/v1/bulk_action/email/"},
    {"method": "GET", "path": "api/v1/bulk_action/email/{id}/"},
    {"method": "GET", "path": "api/v1/bulk_action/sequence_subscription/"},
    {"method": "GET", "path": "api/v1/bulk_action/sequence_subscription/{id}/"},
    {"method": "GET", "path": "api/v1/comment/"},
    {"method": "GET", "path": "api/v1/comment/{id}/"},
    {"method": "GET", "path": "api/v1/comment_thread/"},
    {"method": "GET", "path": "api/v1/comment_thread/{id}/"},
    {"method": "GET", "path": "api/v1/connected_account/"},
    {"method": "GET", "path": "api/v1/connected_account/{id}/"},
    {"method": "GET", "path": "api/v1/contact/"},
    {"method": "GET", "path": "api/v1/contact/{id}/"},
    {"method": "GET", "path": "api/v1/custom_activity/"},
    {"method": "GET", "path": "api/v1/custom_activity/{id}/"},
    {"method": "GET", "path": "api/v1/custom_field/activity/"},
    {"method": "GET", "path": "api/v1/custom_field/activity/{id}/"},
    {"method": "GET", "path": "api/v1/custom_field/contact/"},
    {"method": "GET", "path": "api/v1/custom_field/contact/{id}/"},
    {"method": "GET", "path": "api/v1/custom_field/custom_object_type/"},
    {"method": "GET", "path": "api/v1/custom_field/custom_object_type/{id}/"},
    {"method": "GET", "path": "api/v1/custom_field/lead/"},
    {"method": "GET", "path": "api/v1/custom_field/lead/{id}/"},
    {"method": "GET", "path": "api/v1/custom_field/opportunity/"},
    {"method": "GET", "path": "api/v1/custom_field/opportunity/{id}/"},
    {"method": "GET", "path": "api/v1/custom_field/shared/"},
    {"method": "GET", "path": "api/v1/custom_field/shared/{id}/"},
    {"method": "GET", "path": "api/v1/custom_field/shared/{id}/association/{id}/"},
    {"method": "GET", "path": "api/v1/custom_field_schema/{id}/"},
    {"method": "GET", "path": "api/v1/custom_object_type/"},
    {"method": "GET", "path": "api/v1/custom_object_type/{id}/"},
    {"method": "GET", "path": "api/v1/custom_object/"},
    {"method": "GET", "path": "api/v1/custom_object/{id}/"},
    {"method": "GET", "path": "api/v1/dialer/"},
    {"method": "GET", "path": "api/v1/dialer/{id}/"},
    {"method": "GET", "path": "api/v1/email_template/"},
    {"method": "GET", "path": "api/v1/email_template/{id}/"},
    {"method": "GET", "path": "api/v1/email_template/{id}/render/"},
    {"method": "GET", "path": "api/v1/event/"},
    {"method": "GET", "path": "api/v1/event/{id}/"},
    {"method": "GET", "path": "api/v1/export/"},
    {"method": "GET", "path": "api/v1/export/lead/"},
    {"method": "GET", "path": "api/v1/export/lead/{id}/"},
    {"method": "GET", "path": "api/v1/export/opportunity/"},
    {"method": "GET", "path": "api/v1/export/opportunity/{id}/"},
    {"method": "GET", "path": "api/v1/export/{id}/"},
    {"method": "GET", "path": "api/v1/form/"},
    {"method": "GET", "path": "api/v1/form/{id}/"},
    {"method": "GET", "path": "api/v1/group/"},
    {"method": "GET", "path": "api/v1/group/{id}/"},
    {"method": "GET", "path": "api/v1/integration_link/"},
    {"method": "GET", "path": "api/v1/integration_link/{id}/"},
    {"method": "GET", "path": "api/v1/status/lead/"},
    {"method": "GET", "path": "api/v1/status/lead/{id}/"},
    {"method": "GET", "path": "api/v1/lead/"},
    {"method": "GET", "path": "api/v1/lead/{id}/"},
    {"method": "GET", "path": "api/v1/lead/{id}/files/"},
    {"method": "GET", "path": "api/v1/membership/{id}/pinned_views/"},
    {"method": "GET", "path": "api/v1/opportunity/"},
    {"method": "GET", "path": "api/v1/opportunity/{id}/"},
    {"method": "GET", "path": "api/v1/status/opportunity/"},
    {"method": "GET", "path": "api/v1/status/opportunity/{id}/"},
    {"method": "GET", "path": "api/v1/organization/{id}/"},
    {"method": "GET", "path": "api/v1/outcome/"},
    {"method": "GET", "path": "api/v1/outcome/{id}/"},
    {"method": "GET", "path": "api/v1/phone_number/"},
    {"method": "GET", "path": "api/v1/phone_number/{id}/"},
    {"method": "GET", "path": "api/v1/pipeline/"},
    {"method": "GET", "path": "api/v1/pipeline/{id}/"},
    {"method": "GET", "path": "api/v1/playbook/"},
    {"method": "GET", "path": "api/v1/playbook/{id}/"},
    {"method": "POST", "path": "api/v1/report/activity/"},
    {"method": "GET", "path": "api/v1/report/activity/metrics/"},
    {"method": "GET", "path": "api/v1/report/custom/{id}/"},
    {"method": "POST", "path": "api/v1/report/funnel/opportunity/stages/"},
    {"method": "POST", "path": "api/v1/report/funnel/opportunity/totals/"},
    {"method": "GET", "path": "api/v1/report/sent_emails/{id}/"},
    {"method": "GET", "path": "api/v1/report/statuses/lead/{id}/"},
    {"method": "GET", "path": "api/v1/report/statuses/opportunity/{id}/"},
    {"method": "GET", "path": "api/v1/role/"},
    {"method": "GET", "path": "api/v1/role/{id}/"},
    {"method": "GET", "path": "api/v1/scheduling_link/"},
    {"method": "GET", "path": "api/v1/scheduling_link/{id}/"},
    {"method": "GET", "path": "api/v1/shared_scheduling_link/"},
    {"method": "GET", "path": "api/v1/shared_scheduling_link/{id}/"},
    {"method": "POST", "path": "api/v1/data/search/"},
    {"method": "GET", "path": "api/v1/send_as/"},
    {"method": "GET", "path": "api/v1/send_as/{id}/"},
    {"method": "GET", "path": "api/v1/sequence/"},
    {"method": "GET", "path": "api/v1/sequence/{id}/"},
    {"method": "GET", "path": "api/v1/sequence_subscription/"},
    {"method": "GET", "path": "api/v1/sequence_subscription/{id}/"},
    {"method": "GET", "path": "api/v1/saved_search/"},
    {"method": "GET", "path": "api/v1/saved_search/{id}/"},
    {"method": "GET", "path": "api/v1/sms_template/"},
    {"method": "GET", "path": "api/v1/sms_template/{id}/"},
    {"method": "GET", "path": "api/v1/sms_template/{id}/render/"},
    {"method": "GET", "path": "api/v1/standard_object_label/"},
    {"method": "GET", "path": "api/v1/standard_object_label/{id}/"},
    {"method": "GET", "path": "api/v1/task/"},
    {"method": "GET", "path": "api/v1/task/{id}/"},
    {"method": "GET", "path": "api/v1/unsubscribe/email/"},
    {"method": "GET", "path": "api/v1/me/"},
    {"method": "GET", "path": "api/v1/user/"},
    {"method": "GET", "path": "api/v1/user/availability/"},
    {"method": "GET", "path": "api/v1/user/{id}/"},
    {"method": "GET", "path": "api/v1/webhook/"},
    {"method": "GET", "path": "api/v1/webhook/{id}/"}
  ],
  "deny": []
}
```

## Endpoints

The Close endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | api/v1/activity/ | read | activities | List or filter all activity types. |
| GET | api/v1/activity/call/ | read | activities | List or filter all Call activities. |
| POST | api/v1/activity/call/ | write | activities | Log an external Call activity. |
| GET | api/v1/activity/call/{id}/ | read | activities | Get a single Call activity. |
| PUT | api/v1/activity/call/{id}/ | write | activities | Update a Call activity. |
| DELETE | api/v1/activity/call/{id}/ | write | activities | Delete a Call activity. |
| GET | api/v1/activity/created/ | read | activities | List or filter all Created activities. |
| GET | api/v1/activity/created/{id}/ | read | activities | Get a single Created activity. |
| GET | api/v1/activity/custom/ | read | activities | List or filter all Custom Activity instances. |
| POST | api/v1/activity/custom/ | write | activities | Create a new Custom Activity instance. |
| GET | api/v1/activity/custom/{id}/ | read | activities | Get a single Custom Activity instance. |
| PUT | api/v1/activity/custom/{id}/ | write | activities | Updating a Custom Activity instance. |
| DELETE | api/v1/activity/custom/{id}/ | write | activities | Delete a Custom Activity instance. |
| GET | api/v1/activity/email/ | read | activities | List or filter all Email activities. |
| POST | api/v1/activity/email/ | write | activities | Create an Email activity. |
| GET | api/v1/activity/email/{id}/ | read | activities | Get a single Email activity. |
| PUT | api/v1/activity/email/{id}/ | write | activities | Update an Email activity. |
| DELETE | api/v1/activity/email/{id}/ | write | activities | Delete an Email activity. |
| GET | api/v1/activity/emailthread/ | read | activities | List or filter all EmailThread activities. |
| GET | api/v1/activity/emailthread/{id}/ | read | activities | Get a single EmailThread activity. |
| DELETE | api/v1/activity/emailthread/{id}/ | write | activities | Delete an EmailThread activity. |
| GET | api/v1/activity/form_submission/ | read | activities | List or filter all FormSubmission activities. |
| GET | api/v1/activity/form_submission/{id}/ | read | activities | Get a single FormSubmission activity. |
| DELETE | api/v1/activity/form_submission/{id}/ | write | activities | Delete a FormSubmission activity. |
| GET | api/v1/activity/import_update/ | read | activities | List or filter all ImportUpdate activities. |
| GET | api/v1/activity/import_update/{id}/ | read | activities | Get a single ImportUpdate activity. |
| DELETE | api/v1/activity/import_update/{id}/ | write | activities | Delete an ImportUpdate activity. |
| GET | api/v1/activity/lead_merge/ | read | activities | List or filter all LeadMerge activities. |
| GET | api/v1/activity/lead_merge/{id}/ | read | activities | Get a single LeadMerge activity. |
| GET | api/v1/activity/meeting/ | read | activities | List or filter all Meeting activities. |
| GET | api/v1/activity/meeting/{id}/ | read | activities | Get a single Meeting activity. |
| PUT | api/v1/activity/meeting/{id}/ | write | activities | Update a Meeting activity. |
| DELETE | api/v1/activity/meeting/{id}/ | write | activities | Delete a Meeting activity. |
| POST | api/v1/activity/meeting/{id}/integration/ | write | activities | Create or update third-party Meeting integration. |
| GET | api/v1/activity/note/ | read | activities | List or filter all Note activities. |
| POST | api/v1/activity/note/ | write | activities | Create a Note activity. |
| GET | api/v1/activity/note/{id}/ | read | activities | Get a single Note activity. |
| PUT | api/v1/activity/note/{id}/ | write | activities | Update a Note activity. |
| DELETE | api/v1/activity/note/{id}/ | write | activities | Delete a Note activity. |
| GET | api/v1/activity/sms/ | read | activities | List or filter all SMS activities. |
| POST | api/v1/activity/sms/ | write | activities | Create an SMS activity. |
| GET | api/v1/activity/sms/{id}/ | read | activities | Get a single SMS activity. |
| PUT | api/v1/activity/sms/{id}/ | write | activities | Update an SMS activity. |
| DELETE | api/v1/activity/sms/{id}/ | write | activities | Delete an SMS activity. |
| GET | api/v1/activity/status_change/lead/ | read | activities | List or filter all LeadStatusChange activities. |
| POST | api/v1/activity/status_change/lead/ | write | activities | Create a new LeadStatusChange activity. |
| GET | api/v1/activity/status_change/lead/{id}/ | read | activities | Get a single LeadStatusChange activity. |
| DELETE | api/v1/activity/status_change/lead/{id}/ | write | activities | Delete a single LeadStatusChange activity. |
| GET | api/v1/activity/status_change/opportunity/ | read | activities | List or filter all OpportunityStatusChange activities. |
| POST | api/v1/activity/status_change/opportunity/ | write | activities | Create a new OpportunityStatusChange activity. |
| GET | api/v1/activity/status_change/opportunity/{id}/ | read | activities | Get a single OpportunityStatusChange activity. |
| DELETE | api/v1/activity/status_change/opportunity/{id}/ | write | activities | Delete a single OpportunityStatusChange activity. |
| GET | api/v1/activity/task_completed/ | read | activities | List or filter all TaskCompleted activities. |
| GET | api/v1/activity/task_completed/{id}/ | read | activities | Get a single TaskCompleted activity. |
| DELETE | api/v1/activity/task_completed/{id}/ | write | activities | Delete a TaskCompleted activity. |
| GET | api/v1/activity/whatsapp_message/ | read | activities | List or filter all WhatsAppMessage activities. |
| POST | api/v1/activity/whatsapp_message/ | write | activities | Create a WhatsAppMessage activity. |
| GET | api/v1/activity/whatsapp_message/{id}/ | read | activities | Get a single WhatsAppMessage activity. |
| PUT | api/v1/activity/whatsapp_message/{id}/ | write | activities | Update a WhatsAppMessage activity. |
| DELETE | api/v1/activity/whatsapp_message/{id}/ | write | activities | Delete a WhatsAppMessage activity. |
| GET | api/v1/blocked_phone_number/ | read | blocked phone numbers | List Blocked Phone Numbers. |
| POST | api/v1/blocked_phone_number/ | write | blocked phone numbers | Create a Blocked Phone Number. |
| GET | api/v1/blocked_phone_number/settings/ | read | blocked phone numbers | Retrieve Blocked Phone Number settings. |
| PUT | api/v1/blocked_phone_number/settings/ | write | blocked phone numbers | Update Blocked Phone Number settings. |
| GET | api/v1/blocked_phone_number/{id}/ | read | blocked phone numbers | Retrieve a single Blocked Phone Number. |
| PUT | api/v1/blocked_phone_number/{id}/ | write | blocked phone numbers | Update a Blocked Phone Number. |
| DELETE | api/v1/blocked_phone_number/{id}/ | write | blocked phone numbers | Delete a Blocked Phone Number. |
| GET | api/v1/bulk_action/delete/ | read | bulk actions | List bulk deletes. |
| POST | api/v1/bulk_action/delete/ | write | bulk actions | Initiate a new bulk delete. |
| GET | api/v1/bulk_action/delete/{id}/ | read | bulk actions | Fetch a single bulk delete object. |
| GET | api/v1/bulk_action/edit/ | read | bulk actions | List bulk edits. |
| POST | api/v1/bulk_action/edit/ | write | bulk actions | Initiate a new bulk edit. |
| GET | api/v1/bulk_action/edit/{id}/ | read | bulk actions | Fetch a single bulk edit object. |
| GET | api/v1/bulk_action/email/ | read | bulk actions | List bulk emails. |
| POST | api/v1/bulk_action/email/ | write | bulk actions | Initiate a new bulk email. |
| GET | api/v1/bulk_action/email/{id}/ | read | bulk actions | Fetch a single bulk email object. |
| GET | api/v1/bulk_action/sequence_subscription/ | read | bulk actions | List bulk sequence subscriptions. |
| POST | api/v1/bulk_action/sequence_subscription/ | write | bulk actions | Initiate a new bulk sequence subscription. |
| GET | api/v1/bulk_action/sequence_subscription/{id}/ | read | bulk actions | Fetch a single bulk sequence subscription object. |
| GET | api/v1/comment/ | read | comments | Fetch multiple comments. |
| POST | api/v1/comment/ | write | comments | Create a Comment. |
| GET | api/v1/comment/{id}/ | read | comments | Fetch an individual comment. |
| PUT | api/v1/comment/{id}/ | write | comments | Update a Comment. |
| DELETE | api/v1/comment/{id}/ | write | comments | Remove a comment. |
| GET | api/v1/comment_thread/ | read | comments | Fetch multiple comment threads. |
| GET | api/v1/comment_thread/{id}/ | read | comments | Fetch an individual comment thread. |
| GET | api/v1/connected_account/ | read | connected accounts | List connected accounts. |
| GET | api/v1/connected_account/{id}/ | read | connected accounts | Fetch a single connected account. |
| GET | api/v1/contact/ | read | contacts | List contacts. |
| POST | api/v1/contact/ | write | contacts | Create a new contact. |
| GET | api/v1/contact/{id}/ | read | contacts | Fetch a single contact. |
| PUT | api/v1/contact/{id}/ | write | contacts | Update an existing contact. |
| DELETE | api/v1/contact/{id}/ | write | contacts | Delete a contact. |
| GET | api/v1/custom_activity/ | read | custom activity types | List Custom Activity Types. |
| POST | api/v1/custom_activity/ | write | custom activity types | Create new Custom Activity Type. |
| GET | api/v1/custom_activity/{id}/ | read | custom activity types | Retrieve a single Custom Activity Type. |
| PUT | api/v1/custom_activity/{id}/ | write | custom activity types | Update existing Custom Activity Type. |
| DELETE | api/v1/custom_activity/{id}/ | write | custom activity types | Delete a Custom Activity Type. |
| GET | api/v1/custom_field/activity/ | read | custom fields | List Activity Custom Fields. |
| POST | api/v1/custom_field/activity/ | write | custom fields | Create a new Activity Custom Field. |
| GET | api/v1/custom_field/activity/{id}/ | read | custom fields | Fetch Activity Custom Field’s details. |
| PUT | api/v1/custom_field/activity/{id}/ | write | custom fields | Update an Activity Custom Field. |
| DELETE | api/v1/custom_field/activity/{id}/ | write | custom fields | Delete an Activity Custom Field. |
| GET | api/v1/custom_field/contact/ | read | custom fields | List Contact Custom Fields. |
| POST | api/v1/custom_field/contact/ | write | custom fields | Create a new Contact Custom Field. |
| GET | api/v1/custom_field/contact/{id}/ | read | custom fields | Fetch Contact Custom Field’s details. |
| PUT | api/v1/custom_field/contact/{id}/ | write | custom fields | Update a Contact Custom Field. |
| DELETE | api/v1/custom_field/contact/{id}/ | write | custom fields | Delete a Contact Custom Field. |
| GET | api/v1/custom_field/custom_object_type/ | read | custom fields | List Custom Object Custom Fields. |
| POST | api/v1/custom_field/custom_object_type/ | write | custom fields | Create a new Custom Object Custom Field. |
| GET | api/v1/custom_field/custom_object_type/{id}/ | read | custom fields | Fetch Custom Object Custom Field’s details. |
| PUT | api/v1/custom_field/custom_object_type/{id}/ | write | custom fields | Update a Custom Object Custom Field. |
| DELETE | api/v1/custom_field/custom_object_type/{id}/ | write | custom fields | Delete a Custom Object Custom Field. |
| GET | api/v1/custom_field/lead/ | read | custom fields | List Lead Custom Fields. |
| POST | api/v1/custom_field/lead/ | write | custom fields | Create a new Lead Custom Field. |
| GET | api/v1/custom_field/lead/{id}/ | read | custom fields | Fetch Lead Custom Field’s details. |
| PUT | api/v1/custom_field/lead/{id}/ | write | custom fields | Update a Lead Custom Field. |
| DELETE | api/v1/custom_field/lead/{id}/ | write | custom fields | Delete a Lead Custom Field. |
| GET | api/v1/custom_field/opportunity/ | read | custom fields | List Opportunity Custom Fields. |
| POST | api/v1/custom_field/opportunity/ | write | custom fields | Create a new Opportunity Custom Field. |
| GET | api/v1/custom_field/opportunity/{id}/ | read | custom fields | Fetch Opportunity Custom Field’s details. |
| PUT | api/v1/custom_field/opportunity/{id}/ | write | custom fields | Update an Opportunity Custom Field. |
| DELETE | api/v1/custom_field/opportunity/{id}/ | write | custom fields | Delete an Opportunity Custom Field. |
| GET | api/v1/custom_field/shared/ | read | custom fields | List Shared Custom Fields. |
| POST | api/v1/custom_field/shared/ | write | custom fields | Create a new Shared Custom Field. |
| GET | api/v1/custom_field/shared/{id}/ | read | custom fields | Fetch Shared Custom Field’s details. |
| PUT | api/v1/custom_field/shared/{id}/ | write | custom fields | Update a Shared Custom Field. |
| DELETE | api/v1/custom_field/shared/{id}/ | write | custom fields | Delete a Shared Custom Field. |
| POST | api/v1/custom_field/shared/{id}/association/ | write | custom fields | Associate a Shared Custom Field with an object type. |
| GET | api/v1/custom_field/shared/{id}/association/{id}/ | read | custom fields | Fetch a Shared Custom Field Association. |
| PUT | api/v1/custom_field/shared/{id}/association/{id}/ | write | custom fields | Update an existing Shared Custom Field Association. |
| DELETE | api/v1/custom_field/shared/{id}/association/{id}/ | write | custom fields | Disassociate a Shared Custom Field from an object type. |
| GET | api/v1/custom_field_schema/{id}/ | read | custom fields | Retrieve a custom field schema. |
| PUT | api/v1/custom_field_schema/{id}/ | write | custom fields | Update a custom field schema. |
| GET | api/v1/custom_object_type/ | read | custom object types | List Custom Object Types. |
| POST | api/v1/custom_object_type/ | write | custom object types | Create new Custom Object Type. |
| GET | api/v1/custom_object_type/{id}/ | read | custom object types | Retrieve a single Custom Object Type. |
| PUT | api/v1/custom_object_type/{id}/ | write | custom object types | Update existing Custom Object Type. |
| DELETE | api/v1/custom_object_type/{id}/ | write | custom object types | Delete a Custom Object Type. |
| GET | api/v1/custom_object/ | read | custom objects | List Custom Object instances. |
| POST | api/v1/custom_object/ | write | custom objects | Create a new Custom Object instance. |
| GET | api/v1/custom_object/{id}/ | read | custom objects | Retrieve a single Custom Object instance. |
| PUT | api/v1/custom_object/{id}/ | write | custom objects | Updating a Custom Object instance. |
| DELETE | api/v1/custom_object/{id}/ | write | custom objects | Delete a Custom Object instance. |
| GET | api/v1/dialer/ | read | dialers | List or filter all dialer sessions. |
| GET | api/v1/dialer/{id}/ | read | dialers | Get a single dialer session. |
| GET | api/v1/email_template/ | read | email templates | List email templates. |
| POST | api/v1/email_template/ | write | email templates | Create an email template. |
| GET | api/v1/email_template/{id}/ | read | email templates | Fetch an email template. |
| PUT | api/v1/email_template/{id}/ | write | email templates | Update an email template. |
| DELETE | api/v1/email_template/{id}/ | write | email templates | Delete an email template. |
| GET | api/v1/email_template/{id}/render/ | read | email templates | Render an email template. |
| GET | api/v1/event/ | read | events | Retrieve a list of events. |
| GET | api/v1/event/{id}/ | read | events | Retrieve a single event by ID. |
| GET | api/v1/export/ | read | exports | List all the exports. |
| GET | api/v1/export/lead/ | read | exports | List Lead Exports. |
| POST | api/v1/export/lead/ | write | exports | Export leads based on a search query. |
| GET | api/v1/export/lead/{id}/ | read | exports | Get a single Lead Export. |
| GET | api/v1/export/opportunity/ | read | exports | List Opportunity Exports. |
| POST | api/v1/export/opportunity/ | write | exports | Export opportunities, based on opportunity filters. |
| GET | api/v1/export/opportunity/{id}/ | read | exports | Get a single Opportunity Export. |
| GET | api/v1/export/{id}/ | read | exports | Get a single Export. |
| POST | api/v1/enrich_field/ | write | field enrichment | Enrich a specific field on a lead or contact using AI. |
| POST | api/v1/files/upload/ | write | files | Generate a signed S3 POST. |
| GET | api/v1/form/ | read | forms | List Forms. |
| GET | api/v1/form/{id}/ | read | forms | Retrieve a Form. |
| GET | api/v1/group/ | read | groups | List Groups for your organization. |
| POST | api/v1/group/ | write | groups | Create a Group. |
| GET | api/v1/group/{id}/ | read | groups | Fetch an individual Group. |
| PUT | api/v1/group/{id}/ | write | groups | Update a Group. |
| DELETE | api/v1/group/{id}/ | write | groups | Delete a Group. |
| POST | api/v1/group/{id}/member/ | write | groups | Add a User to a Group. |
| DELETE | api/v1/group/{id}/member/{id}/ | write | groups | Remove a User from a Group. |
| GET | api/v1/integration_link/ | read | integration links | Get all integration links for your organization. |
| POST | api/v1/integration_link/ | write | integration links | Create an integration link. |
| GET | api/v1/integration_link/{id}/ | read | integration links | Get a single integration link. |
| PUT | api/v1/integration_link/{id}/ | write | integration links | Update an integration link. |
| DELETE | api/v1/integration_link/{id}/ | write | integration links | Delete an integration link. |
| GET | api/v1/status/lead/ | read | lead statuses | List lead statuses for your organization. |
| POST | api/v1/status/lead/ | write | lead statuses | Create a new status that can be applied to leads. |
| GET | api/v1/status/lead/{id}/ | read | lead statuses | Fetch a single lead status. |
| PUT | api/v1/status/lead/{id}/ | write | lead statuses | Update a lead status. |
| DELETE | api/v1/status/lead/{id}/ | write | lead statuses | Delete a lead status. |
| GET | api/v1/lead/ | read | leads | List Leads. |
| POST | api/v1/lead/ | write | leads | Create a new lead. |
| POST | api/v1/lead/merge/ | write | leads | Merge two leads. |
| GET | api/v1/lead/{id}/ | read | leads | Get a single Lead. |
| PUT | api/v1/lead/{id}/ | write | leads | Update an existing lead. |
| DELETE | api/v1/lead/{id}/ | write | leads | Delete a lead. |
| GET | api/v1/lead/{id}/files/ | read | leads | List files attached to a lead. |
| POST | api/v1/lead/{id}/files/ | write | leads | Attach a file to a lead. |
| POST | api/v1/membership/ | write | memberships | Create a membership. |
| PUT | api/v1/membership/ | write | memberships | Bulk update memberships. |
| PUT | api/v1/membership/{id}/ | write | memberships | Update a membership. |
| DELETE | api/v1/membership/{id}/ | write | memberships | Delete a membership. |
| GET | api/v1/membership/{id}/pinned_views/ | read | memberships | Get pinned views for a membership. |
| PUT | api/v1/membership/{id}/pinned_views/ | write | memberships | Update pinned views for a membership. |
| GET | api/v1/opportunity/ | read | opportunities | List or filter opportunities. |
| POST | api/v1/opportunity/ | write | opportunities | Create an opportunity. |
| GET | api/v1/opportunity/{id}/ | read | opportunities | Retrieve an opportunity. |
| PUT | api/v1/opportunity/{id}/ | write | opportunities | Update an opportunity. |
| DELETE | api/v1/opportunity/{id}/ | write | opportunities | Delete an opportunity. |
| GET | api/v1/status/opportunity/ | read | opportunity statuses | List opportunity statuses for your organization. |
| POST | api/v1/status/opportunity/ | write | opportunity statuses | Create an opportunity status. |
| GET | api/v1/status/opportunity/{id}/ | read | opportunity statuses | Fetch a single opportunity status. |
| PUT | api/v1/status/opportunity/{id}/ | write | opportunity statuses | Rename an opportunity status. |
| DELETE | api/v1/status/opportunity/{id}/ | write | opportunity statuses | Delete an opportunity status. |
| GET | api/v1/organization/{id}/ | read | organizations | Get an organization’s details. |
| PUT | api/v1/organization/{id}/ | write | organizations | Update an organization. |
| GET | api/v1/outcome/ | read | outcomes | List or filter outcomes. |
| POST | api/v1/outcome/ | write | outcomes | Create an outcome. |
| GET | api/v1/outcome/{id}/ | read | outcomes | Fetch a single outcome. |
| PUT | api/v1/outcome/{id}/ | write | outcomes | Update an outcome. |
| DELETE | api/v1/outcome/{id}/ | write | outcomes | Delete an outcome. |
| GET | api/v1/phone_number/ | read | phone numbers | List or search for phone numbers. |
| POST | api/v1/phone_number/request/internal/ | write | phone numbers | Request an internal phone number. |
| GET | api/v1/phone_number/{id}/ | read | phone numbers | Retrieve a single phone number. |
| PUT | api/v1/phone_number/{id}/ | write | phone numbers | Update a phone number. |
| DELETE | api/v1/phone_number/{id}/ | write | phone numbers | Delete a phone number. |
| GET | api/v1/pipeline/ | read | pipelines | List Pipelines for your organization. |
| POST | api/v1/pipeline/ | write | pipelines | Create a Pipeline. |
| GET | api/v1/pipeline/{id}/ | read | pipelines | Fetch a single Pipeline. |
| PUT | api/v1/pipeline/{id}/ | write | pipelines | Update a Pipeline. |
| DELETE | api/v1/pipeline/{id}/ | write | pipelines | Delete a Pipeline. |
| GET | api/v1/playbook/ | read | playbooks | List or filter playbooks. |
| POST | api/v1/playbook/ | write | playbooks | Create a playbook. |
| GET | api/v1/playbook/{id}/ | read | playbooks | Fetch a single playbook. |
| PUT | api/v1/playbook/{id}/ | write | playbooks | Update a playbook. |
| DELETE | api/v1/playbook/{id}/ | write | playbooks | Delete a playbook. |
| POST | api/v1/playbook/{id}/archive/ | write | playbooks | Archive a playbook. |
| POST | api/v1/playbook/{id}/unarchive/ | write | playbooks | Unarchive a playbook. |
| POST | api/v1/report/activity/ | read | reporting | Get an activity report. |
| GET | api/v1/report/activity/metrics/ | read | reporting | List the predefined metrics used in activity reports. |
| GET | api/v1/report/custom/{id}/ | read | reporting | Get custom report (Explorer). |
| POST | api/v1/report/funnel/opportunity/stages/ | read | reporting | Get a funnel report (stages). |
| POST | api/v1/report/funnel/opportunity/totals/ | read | reporting | Get a funnel report (totals). |
| GET | api/v1/report/sent_emails/{id}/ | read | reporting | Get sent emails report. |
| GET | api/v1/report/statuses/lead/{id}/ | read | reporting | Get lead status change report. |
| GET | api/v1/report/statuses/opportunity/{id}/ | read | reporting | Get opportunity status change report. |
| GET | api/v1/role/ | read | roles | List all the roles defined for your organization. |
| POST | api/v1/role/ | write | roles | Create a new role. |
| GET | api/v1/role/{id}/ | read | roles | Fetch a single role. |
| PUT | api/v1/role/{id}/ | write | roles | Update existing role. |
| DELETE | api/v1/role/{id}/ | write | roles | Delete a role. |
| GET | api/v1/scheduling_link/ | read | scheduling links | List User Scheduling Links. |
| POST | api/v1/scheduling_link/ | write | scheduling links | Create a User Scheduling Link. |
| POST | api/v1/scheduling_link/integration/ | write | scheduling links | Create or update a Scheduling Link via OAuth. |
| DELETE | api/v1/scheduling_link/integration/{id}/ | write | scheduling links | Delete a User Scheduling Link via OAuth integration. |
| GET | api/v1/scheduling_link/{id}/ | read | scheduling links | Fetch a User Scheduling Link. |
| PUT | api/v1/scheduling_link/{id}/ | write | scheduling links | Update a User Scheduling Link. |
| DELETE | api/v1/scheduling_link/{id}/ | write | scheduling links | Delete a User Scheduling Link. |
| GET | api/v1/shared_scheduling_link/ | read | scheduling links | List Shared Scheduling Links. |
| POST | api/v1/shared_scheduling_link/ | write | scheduling links | Create a Shared Scheduling Link. |
| GET | api/v1/shared_scheduling_link/{id}/ | read | scheduling links | Fetch a Shared Scheduling Link. |
| PUT | api/v1/shared_scheduling_link/{id}/ | write | scheduling links | Update a Shared Scheduling Link. |
| DELETE | api/v1/shared_scheduling_link/{id}/ | write | scheduling links | Delete a Shared Scheduling Link. |
| POST | api/v1/shared_scheduling_link_association/ | write | scheduling links | Map a Shared Scheduling Link. |
| POST | api/v1/shared_scheduling_link_association/unmap/ | write | scheduling links | Unmap a Shared Scheduling Link. |
| POST | api/v1/data/search/ | read | search | Search objects with filters. |
| GET | api/v1/send_as/ | read | send as | List Send As Associations. |
| POST | api/v1/send_as/ | write | send as | Create a Send As Association. |
| DELETE | api/v1/send_as/ | write | send as | Delete a Send As Association by allowed user. |
| POST | api/v1/send_as/bulk/ | write | send as | Edit Send As Associations in bulk. |
| GET | api/v1/send_as/{id}/ | read | send as | Retrieve a single Send As Association. |
| DELETE | api/v1/send_as/{id}/ | write | send as | Delete a Send As Association by ID. |
| GET | api/v1/sequence/ | read | sequences | List Sequences. |
| POST | api/v1/sequence/ | write | sequences | Create a Sequence. |
| GET | api/v1/sequence/{id}/ | read | sequences | Fetch a Sequence. |
| PUT | api/v1/sequence/{id}/ | write | sequences | Update a Sequence. |
| DELETE | api/v1/sequence/{id}/ | write | sequences | Delete a Sequence. |
| GET | api/v1/sequence_subscription/ | read | sequences | List Sequence Subscriptions. |
| POST | api/v1/sequence_subscription/ | write | sequences | Subscribe a Contact to a Sequence. |
| GET | api/v1/sequence_subscription/{id}/ | read | sequences | Fetch a single Sequence Subscription. |
| PUT | api/v1/sequence_subscription/{id}/ | write | sequences | Update a specific Subscription. |
| DELETE | api/v1/sequence_subscription/{id}/ | write | sequences | Delete a Sequence Subscription. |
| GET | api/v1/saved_search/ | read | smart views | List Smart Views. |
| POST | api/v1/saved_search/ | write | smart views | Create a Smart View. |
| GET | api/v1/saved_search/{id}/ | read | smart views | Get a single Smart View. |
| PUT | api/v1/saved_search/{id}/ | write | smart views | Update a Smart View. |
| DELETE | api/v1/saved_search/{id}/ | write | smart views | Delete a Smart View. |
| GET | api/v1/sms_template/ | read | sms templates | List SMS templates. |
| POST | api/v1/sms_template/ | write | sms templates | Create an SMS template. |
| GET | api/v1/sms_template/{id}/ | read | sms templates | Fetch an SMS template. |
| PUT | api/v1/sms_template/{id}/ | write | sms templates | Update an SMS template. |
| DELETE | api/v1/sms_template/{id}/ | write | sms templates | Delete an SMS template. |
| GET | api/v1/sms_template/{id}/render/ | read | sms templates | Render an SMS template. |
| GET | api/v1/standard_object_label/ | read | standard object labels | List standard object labels for your organization. |
| GET | api/v1/standard_object_label/{id}/ | read | standard object labels | Fetch a single standard object label. |
| PUT | api/v1/standard_object_label/{id}/ | write | standard object labels | Rename a standard object label. |
| DELETE | api/v1/standard_object_label/{id}/ | write | standard object labels | Reset a standard object label to its default. |
| GET | api/v1/task/ | read | tasks | List or filter tasks. |
| POST | api/v1/task/ | write | tasks | Create a task. |
| PUT | api/v1/task/ | write | tasks | Bulk-update tasks. |
| GET | api/v1/task/{id}/ | read | tasks | Fetch a task’s details. |
| PUT | api/v1/task/{id}/ | write | tasks | Update a task. |
| DELETE | api/v1/task/{id}/ | write | tasks | Delete a task. |
| GET | api/v1/unsubscribe/email/ | read | unsubscribed emails | List all unsubscribed emails. |
| POST | api/v1/unsubscribe/email/ | write | unsubscribed emails | Unsubscribe an email address. |
| DELETE | api/v1/unsubscribe/email/{id}/ | write | unsubscribed emails | Resubscribe an email address. |
| GET | api/v1/me/ | read | users | Fetch information about yourself. |
| GET | api/v1/user/ | read | users | List users in your organization. |
| GET | api/v1/user/availability/ | read | users | List user availability statuses. |
| GET | api/v1/user/{id}/ | read | users | Fetch a single user. |
| GET | api/v1/webhook/ | read | webhooks | List Webhook subscriptions. |
| POST | api/v1/webhook/ | write | webhooks | Create new Webhook subscription. |
| GET | api/v1/webhook/{id}/ | read | webhooks | Retrieve a single Webhook subscription. |
| PUT | api/v1/webhook/{id}/ | write | webhooks | Update existing Webhook subscription. |
| DELETE | api/v1/webhook/{id}/ | write | webhooks | Delete Webhook subscription. |
