# Acumbamail

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `acumbamail`
**Upstream base URL:** `acumbamail.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `acumbamail.com/api/1/getLists/`
- Gateway: `api.maton.ai/acumbamail/api/1/getLists`

The connection holds the account's Acumbamail **auth token**, shown at https://acumbamail.com/apidoc/ while signed in. The gateway adds it as the `auth_token` parameter (in the query string, or in a form body when the request has one) and adds the trailing slash Acumbamail requires. The token has full access to the account; Acumbamail has no scopes. Acumbamail has no endpoint that describes the account, so the connection's metadata is empty.

The API is RPC style: one path per function, `api/1/{functionName}`, and **GET and POST are both accepted for every function** (Acumbamail recommends POST for changes). Responses are JSON (`response_type=xml` returns XML instead).

**Parameters:**

- **Reads:** pass parameters in the query string, as in `/acumbamail/api/1/getFields?list_id={list_id}`.
- **Writes:** a form body (`-H 'Content-Type: application/x-www-form-urlencoded'`) works for every function whose parameters are flat. A dictionary parameter is written `name[key]=value`, as in `merge_fields[email]=user@example.com`.
- **List and dictionary parameters** (`sendSMS` and `send` `messages`, `addSubscriber` `merge_fields`, `batchAddSubscribers` `subscribers_data`) can also go in a JSON body.
- Some functions ignore a JSON body: if one answers `400` "This parameter is mandatory" for a parameter that was in the JSON body, send it in the query string or a form body instead. The gateway rejects a multipart body with `400`.

**Free plan:** on a free Acumbamail account only `getLists`, `getForms`, `getAutomations`, `getAutomation`, `getFields`, `getListFields`, and `getListSegments` (among the functions checked) answer; most other functions, including `getCampaigns`, `getTemplates`, `getSubscribers`, `getSubscriberDetails`, `searchSubscriber`, `getListStats`, `getMergeFields`, `getCreditsSMS`, `getSMSCampaigns`, `getCreditsSMTP`, the webhook reads, and `createList`, return `401` "This endpoint is not available for non-paying customers". That `401` is the plan, not the token: the connection is fine, and reauthorizing doesn't help.

### Lists and Subscribers

#### List Lists

```bash
maton api '/acumbamail/api/1/getLists'
```

Returns the account's lists, keyed by list ID. Most other functions take one of these IDs as `list_id`.

#### List Fields, Forms, and Segments

```bash
maton api '/acumbamail/api/1/getFields?list_id={list_id}'
maton api '/acumbamail/api/1/getListFields?list_id={list_id}'
maton api '/acumbamail/api/1/getForms?list_id={list_id}'
maton api '/acumbamail/api/1/getListSegments?list_id={list_id}'
```

`getFields` returns each field's merge tag and type; `getListFields` adds each field's ID, name, options, and visibility. `getForms` lists the list's forms by ID, and `getListSegments` its active segments.

#### List and Find Subscribers

```bash
maton api '/acumbamail/api/1/getSubscribers?list_id={list_id}&status=0&block_index=0'
maton api '/acumbamail/api/1/getSubscriberDetails?list_id={list_id}&subscriber=user@example.com'
maton api '/acumbamail/api/1/searchSubscriber?subscriber=user@example.com'
maton api '/acumbamail/api/1/getListStats?list_id={list_id}'
```

`getSubscribers` returns subscribers keyed by email, 10,000 per `block_index` (0 for the first block). `status` filters them: `0` active, `1` not verified, `2` unsubscribed, `3` hard bounced, `4` complained; `all_fields=1` returns every field. `searchSubscriber` returns the subscriber's data in every list they belong to. `getListStats` returns the list's subscriber counts and its average open, click, and bounce rates. These need a paid plan.

#### Add a Subscriber

```bash
maton api '/acumbamail/api/1/addSubscriber' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"list_id": {list_id}, "merge_fields": {"email": "user@example.com"}, "double_optin": 0, "update_subscriber": 1, "complete_json": 1}
JSON
```

**Response:**
```json
{"email": "user@example.com", "id": 555}
```

`merge_fields` keys are the list's merge tags (from `getFields`). `double_optin=1` sends a confirmation email first; `update_subscriber=1` updates a subscriber who is already on the list. Without `complete_json`, the response is just the subscriber ID. `batchAddSubscribers` adds up to 1,000 at once, with `subscribers_data` a list of `merge_fields` objects.

#### Unsubscribe or Remove Subscribers

```bash
maton api '/acumbamail/api/1/unsubscribeSubscriber' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
list_id={list_id}&email=user@example.com
BODY
maton api '/acumbamail/api/1/deleteSubscriber' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
list_id={list_id}&email=user@example.com
BODY
```

`unsubscribeSubscriber` keeps the subscriber on the list as unsubscribed; `deleteSubscriber` removes them. `batchDeleteSubscribers` takes `email_list` as a dictionary (`email_list[0]=a@example.com&email_list[1]=b@example.com`). `deleteAllSubscribers` empties a list in the background (check `getListStats` until `total_subscribers` is 0), and `deleteList` deletes the list; both take `list_id` and are permanent.

#### Create a List or Field

```bash
maton api '/acumbamail/api/1/createList' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
name=Newsletter&sender_email=news@example.com&company=Example%20Inc&country=US&city=Springfield&address=1%20Main%20St&phone=5550100
BODY
maton api '/acumbamail/api/1/addMergeTag' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
list_id={list_id}&field_name=company&field_type=text
BODY
```

`createList` returns the new list ID. `field_type` is `text`, `boolean`, `integer`, `decimal`, `time`, `email`, `longText`, `ip`, or `url`.

### Campaigns

#### List Campaigns and Templates

```bash
maton api '/acumbamail/api/1/getCampaigns?complete_json=1&status=Sent'
maton api '/acumbamail/api/1/getTemplates'
```

`getCampaigns` filters by `status` (`Editing`, `Scheduled`, `Sent`, `Autoresponder-active`, `Autoresponder-paused`, `TestAB-in-progress`, `Automation`) and by `start_date` and `end_date` (`dd/mm/YYYY HH:MM`) on `date_field` `created` (default) or `sent`.

#### Campaign Statistics

```bash
maton api '/acumbamail/api/1/getCampaignBasicInformation?campaign_id={campaign_id}'
maton api '/acumbamail/api/1/getCampaignTotalInformation?campaign_id={campaign_id}'
maton api '/acumbamail/api/1/getCampaignOpeners?campaign_id={campaign_id}&block_index=0'
maton api '/acumbamail/api/1/getCampaignClicks?campaign_id={campaign_id}'
maton api '/acumbamail/api/1/getStatsByDate?list_id={list_id}&date_from=2026-11-01&date_to=2026-11-30'
```

`getCampaignTotalInformation` returns delivered, opened, unopened, bounces, complaints, unsubscribes, and unique clicks. `getCampaignOpeners` and `getCampaignClicks` list subscribers with the date they opened or clicked; `getCampaignLinks`, `getCampaignSoftBounces`, and the `getCampaignOpenersBy*` functions break results down further. `getStatsByDate` groups the statistics of campaigns sent to a list between two dates (`YYYY-MM-DD`).

#### Create and Send a Campaign

```bash
maton api '/acumbamail/api/1/createCampaign' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
name=November%20news&from_name=Example&from_email=news@example.com&subject=Our%20November%20news&content=%3Cp%3EHello%3C%2Fp%3E&lists[0]={list_id}&date_send=2026-12-10%2009:00
BODY
```

Returns the campaign ID. **The campaign is sent to every subscriber of `lists` right away**, or at `date_send` (`YYYY-MM-DD HH:MM`) when given. `lists` takes list IDs, or segment IDs prefixed with `s`. `sendTemplateCampaign` does the same with a `template_id` instead of `content`; `createTemplate` and `duplicateTemplate` manage templates.

### SMS

```bash
maton api '/acumbamail/api/1/getCreditsSMS'
maton api '/acumbamail/api/1/getSMSCampaigns?start_date=2026-11-01&end_date=2026-11-30'
maton api '/acumbamail/api/1/sendSMS' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"messages": [{"recipient": "+15550100", "body": "Your order has shipped.", "sender": "Example"}]}
JSON
```

`sendSMS` sends each message at once and spends credits. Its response lists one result per message, in order: `{"status": 0, "credits": 3.0, "id": 410}` when sent, or `{"status": 1, "error": "..."}`. `getSMSSimpleReport?sms_id={id}` returns one SMS's delivery status.

### Transactional Email (SMTP)

```bash
maton api '/acumbamail/api/1/getCreditsSMTP'
maton api '/acumbamail/api/1/sendOne' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
from_email=news@example.com&to_email=user@example.com&subject=Your%20receipt&body=%3Cp%3EThanks!%3C%2Fp%3E
BODY
maton api '/acumbamail/api/1/getEmailStatus?email_key={email_key}'
```

`sendOne` sends one email (with `body` HTML, or `template_id` and `merge_tags`; `cc_email`, `bcc_email`, `category`, and `program_date` are optional) and returns its key. `getEmailStatus` returns `0` not sent, `1` sent, `2` opened, `3` sending error, or a negative bounce or complaint code. `send` sends several emails, with `messages` a list; `sendCertifiedEmail` sends a certified email.

### Webhooks

```bash
maton api '/acumbamail/api/1/getListWebhook?list_id={list_id}'
maton api '/acumbamail/api/1/configListWebhook' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
list_id={list_id}&callback_url=https://example.com/hooks/acumbamail&subscribes=1&unsubscribes=1&active=1
BODY
```

`configListWebhook` sets the URL that receives the list's subscribe, unsubscribe, bounce, complaint, open, and click events (each flag `1` or `0`). `getSMTPWebhook` and `configSMTPWebhook` do the same for transactional email.

### Automations

```bash
maton api '/acumbamail/api/1/getAutomations'
maton api '/acumbamail/api/1/getAutomation?automation_id={automation_id}&range=30d'
maton api '/acumbamail/api/1/getAutomationSubscriberHistory?automation_id={automation_id}&identity=user@example.com'
maton api '/acumbamail/api/1/pauseAutomation' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
automation_id={automation_id}&policy=drain
BODY
```

`getAutomation` returns the automation with metrics per step for `range` `7d` (default), `30d`, `6m`, or `alltime` (`metrics=false` omits them). `getAutomationSubscriberHistory` returns one contact's journey; `channel` is `email` (default, `identity` an email), `sms`, or `whatsapp` (`identity` a phone). `activateAutomation` starts an automation; `pauseAutomation` with `policy` `drain` lets contacts inside finish, `cancel` stops them. `cancelAutomationSubscriber` removes one contact from a running automation.

### Notes

- **Errors:** `400` a missing or invalid argument (`{"error": {"list_id": "This parameter is mandatory"}}`), `401` with the plain-text body `Unauthorized` an invalid token, `401` "This endpoint is not available for non-paying customers" a function the plan doesn't include, `404` a missing object (`{"error": "List does not exist"}`; some messages are in Spanish), `429` too many calls to a function, `500` an Acumbamail error. A successful change may return `201`.
- **Rate limits are per function**, listed on each function's page: for example `getLists` 5 a second, `getSubscribers` and `getCreditsSMTP` 10 a minute, `getTemplates` 1 a second.
- **Dates** differ by function: `YYYY-MM-DD`, `YYYY-MM-DD HH:MM`, `dd/mm/YYYY HH:MM`, or `DD/MM/YYYY HH:MM:SS`; each function's page says which.
- **Subscribers are identified by email**, lists, campaigns, and automations by numeric ID.

### Resources

- [Acumbamail API documentation](https://acumbamail.com/en/apidoc/)
- [Acumbamail connection guide](https://www.maton.ai/docs/connections/acumbamail)
- [Maton CLI Manual](https://cli.maton.ai/manual)
