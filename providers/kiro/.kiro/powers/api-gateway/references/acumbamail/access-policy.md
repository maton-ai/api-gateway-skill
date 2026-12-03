# Acumbamail access policy

An access policy limits which endpoints Acumbamail connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/acumbamail#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Acumbamail: its 39 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create acumbamail --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "*", "path": "api/1/getAutomations"},
    {"method": "*", "path": "api/1/getAutomation"},
    {"method": "*", "path": "api/1/getAutomationSubscriberHistory"},
    {"method": "*", "path": "api/1/getCampaigns"},
    {"method": "*", "path": "api/1/getCampaignBasicInformation"},
    {"method": "*", "path": "api/1/getCampaignTotalInformation"},
    {"method": "*", "path": "api/1/getCampaignClicks"},
    {"method": "*", "path": "api/1/getCampaignLinks"},
    {"method": "*", "path": "api/1/getCampaignOpeners"},
    {"method": "*", "path": "api/1/getCampaignOpenersByBrowser"},
    {"method": "*", "path": "api/1/getCampaignOpenersByCountries"},
    {"method": "*", "path": "api/1/getCampaignOpenersByOs"},
    {"method": "*", "path": "api/1/getCampaignInformationByISP"},
    {"method": "*", "path": "api/1/getCampaignSoftBounces"},
    {"method": "*", "path": "api/1/getCampaignsPublicUrls"},
    {"method": "*", "path": "api/1/getStatsByDate"},
    {"method": "*", "path": "api/1/getTemplates"},
    {"method": "*", "path": "api/1/getTemplatesByName"},
    {"method": "*", "path": "api/1/getLists"},
    {"method": "*", "path": "api/1/getListStats"},
    {"method": "*", "path": "api/1/getListSubsStats"},
    {"method": "*", "path": "api/1/getFields"},
    {"method": "*", "path": "api/1/getListFields"},
    {"method": "*", "path": "api/1/getMergeFields"},
    {"method": "*", "path": "api/1/getListSegments"},
    {"method": "*", "path": "api/1/getForms"},
    {"method": "*", "path": "api/1/getSubscribers"},
    {"method": "*", "path": "api/1/getSubscriberDetails"},
    {"method": "*", "path": "api/1/searchSubscriber"},
    {"method": "*", "path": "api/1/getInactiveSubscribers"},
    {"method": "*", "path": "api/1/getCreditsSMS"},
    {"method": "*", "path": "api/1/getSMSCampaigns"},
    {"method": "*", "path": "api/1/getSMSSubscriberReport"},
    {"method": "*", "path": "api/1/getSMSQuickSubscriberReport"},
    {"method": "*", "path": "api/1/getSMSSimpleReport"},
    {"method": "*", "path": "api/1/getCreditsSMTP"},
    {"method": "*", "path": "api/1/getEmailStatus"},
    {"method": "*", "path": "api/1/getListWebhook"},
    {"method": "*", "path": "api/1/getSMTPWebhook"}
  ],
  "deny": []
}
```

## Endpoints

The Acumbamail endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| * | api/1/getAutomations | read | automations | List automations, optionally filtered by name. |
| * | api/1/getAutomation | read | automations | Get an automation with its per-step metrics. |
| * | api/1/getAutomationSubscriberHistory | read | automations | Get a subscriber’s journey through an automation. |
| * | api/1/activateAutomation | write | automations | Activate an automation. |
| * | api/1/pauseAutomation | write | automations | Pause an automation. |
| * | api/1/cancelAutomationSubscriber | write | automations | Remove a subscriber from a running automation. |
| * | api/1/getCampaigns | read | campaigns | List campaigns. |
| * | api/1/getCampaignBasicInformation | read | campaigns | Get a campaign’s basic information. |
| * | api/1/getCampaignTotalInformation | read | campaigns | Get all of a campaign’s information. |
| * | api/1/getCampaignClicks | read | campaigns | List the subscribers who clicked a campaign. |
| * | api/1/getCampaignLinks | read | campaigns | List a campaign’s links and who clicked each. |
| * | api/1/getCampaignOpeners | read | campaigns | List the subscribers who opened a campaign. |
| * | api/1/getCampaignOpenersByBrowser | read | campaigns | Get a campaign’s opens by browser. |
| * | api/1/getCampaignOpenersByCountries | read | campaigns | Get a campaign’s opens by country. |
| * | api/1/getCampaignOpenersByOs | read | campaigns | Get a campaign’s opens by operating system. |
| * | api/1/getCampaignInformationByISP | read | campaigns | Get a campaign’s results by ISP. |
| * | api/1/getCampaignSoftBounces | read | campaigns | List a campaign’s soft bounces. |
| * | api/1/getCampaignsPublicUrls | read | campaigns | List sent campaigns’ public URLs and thumbnails. |
| * | api/1/getStatsByDate | read | campaigns | Get stats for the campaigns sent to a list on a date. |
| * | api/1/getTemplates | read | campaigns | List templates. |
| * | api/1/getTemplatesByName | read | campaigns | Find templates by name. |
| * | api/1/createCampaign | write | campaigns | Create and send a campaign. |
| * | api/1/sendTemplateCampaign | write | campaigns | Create and send a campaign from a template. |
| * | api/1/createTemplate | write | campaigns | Create a template. |
| * | api/1/duplicateTemplate | write | campaigns | Duplicate a template. |
| * | api/1/getLists | read | lists | List subscriber lists. |
| * | api/1/getListStats | read | lists | Get a list’s general stats. |
| * | api/1/getListSubsStats | read | lists | Get campaign stats for each subscriber in a list. |
| * | api/1/getFields | read | lists | List a list’s fields and their types. |
| * | api/1/getListFields | read | lists | Get full details of a list’s fields. |
| * | api/1/getMergeFields | read | lists | List a list’s merge fields. |
| * | api/1/getListSegments | read | lists | List a list’s segments. |
| * | api/1/getForms | read | lists | List the forms of a list. |
| * | api/1/createList | write | lists | Create a subscriber list. |
| * | api/1/addMergeTag | write | lists | Add a field to a list. |
| * | api/1/deleteList | write | lists | Delete a subscriber list. |
| * | api/1/getSubscribers | read | subscribers | List a list’s subscribers. |
| * | api/1/getSubscriberDetails | read | subscribers | Get a subscriber’s details in a list. |
| * | api/1/searchSubscriber | read | subscribers | Find a subscriber across all lists. |
| * | api/1/getInactiveSubscribers | read | subscribers | List subscribers who became inactive between two dates. |
| * | api/1/addSubscriber | write | subscribers | Add or update a subscriber in a list. |
| * | api/1/batchAddSubscribers | write | subscribers | Add up to 1,000 subscribers to a list. |
| * | api/1/deleteSubscriber | write | subscribers | Remove a subscriber from a list. |
| * | api/1/batchDeleteSubscribers | write | subscribers | Remove a group of subscribers from a list. |
| * | api/1/deleteAllSubscribers | write | subscribers | Remove every subscriber from a list. |
| * | api/1/unsubscribeSubscriber | write | subscribers | Unsubscribe a subscriber from a list. |
| * | api/1/getCreditsSMS | read | sms | Get the remaining SMS credits. |
| * | api/1/getSMSCampaigns | read | sms | List SMS campaigns. |
| * | api/1/getSMSSubscriberReport | read | sms | List the subscribers who received an SMS campaign. |
| * | api/1/getSMSQuickSubscriberReport | read | sms | List recipients of quick SMS sends between two dates. |
| * | api/1/getSMSSimpleReport | read | sms | Get a sent SMS. |
| * | api/1/sendSMS | write | sms | Send one or more SMS messages. |
| * | api/1/getCreditsSMTP | read | transactional email | Get the remaining transactional email credits. |
| * | api/1/getEmailStatus | read | transactional email | Get a sent transactional email’s status. |
| * | api/1/send | write | transactional email | Send one or more transactional emails. |
| * | api/1/sendOne | write | transactional email | Send a transactional email. |
| * | api/1/sendCertifiedEmail | write | transactional email | Send a certified email. |
| * | api/1/getListWebhook | read | webhooks | Get a list’s webhook settings. |
| * | api/1/getSMTPWebhook | read | webhooks | Get the transactional email webhook settings. |
| * | api/1/configListWebhook | write | webhooks | Set a list’s webhook. |
| * | api/1/configSMTPWebhook | write | webhooks | Set the transactional email webhook. |
