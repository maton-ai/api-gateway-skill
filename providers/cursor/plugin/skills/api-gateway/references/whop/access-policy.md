# Whop access policy

An access policy limits which endpoints Whop connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/whop#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Whop: its 218 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create whop --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v1/accounts"},
    {"method": "GET", "path": "api/v1/accounts/me"},
    {"method": "GET", "path": "api/v1/accounts/search"},
    {"method": "GET", "path": "api/v1/accounts/{id}"},
    {"method": "GET", "path": "api/v1/accounts/{id}/affiliate_program"},
    {"method": "GET", "path": "api/v1/accounts/{id}/customer_tracking"},
    {"method": "GET", "path": "api/v1/accounts/{id}/fees"},
    {"method": "GET", "path": "api/v1/accounts/{id}/financing_providers"},
    {"method": "GET", "path": "api/v1/accounts/{id}/preferences"},
    {"method": "GET", "path": "api/v1/accounts/{id}/reserves"},
    {"method": "GET", "path": "api/v1/suspension_appeals/context"},
    {"method": "GET", "path": "api/v1/ad_campaigns"},
    {"method": "GET", "path": "api/v1/ad_campaigns/{id}"},
    {"method": "GET", "path": "api/v1/ad_groups"},
    {"method": "GET", "path": "api/v1/ad_groups/{id}"},
    {"method": "GET", "path": "api/v1/ad_pixels"},
    {"method": "GET", "path": "api/v1/ad_pixels/{id}"},
    {"method": "GET", "path": "api/v1/ads"},
    {"method": "GET", "path": "api/v1/ads/{id}"},
    {"method": "GET", "path": "api/v1/affiliates"},
    {"method": "GET", "path": "api/v1/affiliates/{id}"},
    {"method": "GET", "path": "api/v1/affiliates/{id}/overrides"},
    {"method": "GET", "path": "api/v1/affiliates/{id}/overrides/{id}"},
    {"method": "GET", "path": "api/v1/ai_chats"},
    {"method": "GET", "path": "api/v1/ai_chats/{id}"},
    {"method": "GET", "path": "api/v1/api_keys/permissions"},
    {"method": "GET", "path": "api/v1/api_logs"},
    {"method": "GET", "path": "api/v1/app_builds"},
    {"method": "GET", "path": "api/v1/app_builds/{id}"},
    {"method": "GET", "path": "api/v1/app_installations"},
    {"method": "GET", "path": "api/v1/app_installations/{id}"},
    {"method": "GET", "path": "api/v1/apps"},
    {"method": "GET", "path": "api/v1/apps/categories"},
    {"method": "GET", "path": "api/v1/apps/{id}/logs"},
    {"method": "GET", "path": "api/v1/audiences"},
    {"method": "GET", "path": "api/v1/authorized_users"},
    {"method": "GET", "path": "api/v1/authorized_users/{id}"},
    {"method": "GET", "path": "api/v1/automation_enrollments"},
    {"method": "GET", "path": "api/v1/automation_enrollments/{id}"},
    {"method": "GET", "path": "api/v1/automation_steps"},
    {"method": "GET", "path": "api/v1/automation_steps/{id}"},
    {"method": "GET", "path": "api/v1/automations"},
    {"method": "GET", "path": "api/v1/automations/{id}"},
    {"method": "GET", "path": "api/v1/bounties"},
    {"method": "GET", "path": "api/v1/bounties/{id}"},
    {"method": "GET", "path": "api/v1/bounties/{id}/submissions"},
    {"method": "GET", "path": "api/v1/bounties/{id}/submissions/{id}"},
    {"method": "GET", "path": "api/v1/bounty_submissions"},
    {"method": "GET", "path": "api/v1/bounty_submissions/{id}"},
    {"method": "GET", "path": "api/v1/card_transactions"},
    {"method": "GET", "path": "api/v1/card_transactions/{id}"},
    {"method": "GET", "path": "api/v1/cashback_rules"},
    {"method": "GET", "path": "api/v1/channel_members"},
    {"method": "GET", "path": "api/v1/channel_members/{id}"},
    {"method": "GET", "path": "api/v1/channels"},
    {"method": "GET", "path": "api/v1/channels/{id}"},
    {"method": "GET", "path": "api/v1/checkout_configurations"},
    {"method": "GET", "path": "api/v1/checkout_configurations/{id}"},
    {"method": "GET", "path": "api/v1/company_token_transactions"},
    {"method": "GET", "path": "api/v1/company_token_transactions/{id}"},
    {"method": "GET", "path": "api/v1/confirmation_tokens/{id}"},
    {"method": "GET", "path": "api/v1/course_chapters"},
    {"method": "GET", "path": "api/v1/course_chapters/{id}"},
    {"method": "GET", "path": "api/v1/course_lesson_interactions"},
    {"method": "GET", "path": "api/v1/course_lesson_interactions/{id}"},
    {"method": "GET", "path": "api/v1/course_lessons"},
    {"method": "GET", "path": "api/v1/course_lessons/{id}"},
    {"method": "GET", "path": "api/v1/course_students"},
    {"method": "GET", "path": "api/v1/course_students/{id}"},
    {"method": "GET", "path": "api/v1/courses"},
    {"method": "GET", "path": "api/v1/courses/{id}"},
    {"method": "GET", "path": "api/v1/dispute_alerts"},
    {"method": "GET", "path": "api/v1/dispute_alerts/{id}"},
    {"method": "GET", "path": "api/v1/disputes"},
    {"method": "GET", "path": "api/v1/disputes/summary"},
    {"method": "GET", "path": "api/v1/disputes/{id}"},
    {"method": "GET", "path": "api/v1/domains"},
    {"method": "GET", "path": "api/v1/domains/{id}"},
    {"method": "GET", "path": "api/v1/economic_intelligence"},
    {"method": "GET", "path": "api/v1/events"},
    {"method": "GET", "path": "api/v1/events/pulse"},
    {"method": "GET", "path": "api/v1/experiences"},
    {"method": "GET", "path": "api/v1/experiences/{id}"},
    {"method": "GET", "path": "api/v1/experiments"},
    {"method": "GET", "path": "api/v1/experiments/exposures"},
    {"method": "GET", "path": "api/v1/experiments/{id}"},
    {"method": "GET", "path": "api/v1/experiments/{id}/results"},
    {"method": "GET", "path": "api/v1/exports"},
    {"method": "GET", "path": "api/v1/exports/{id}"},
    {"method": "GET", "path": "api/v1/external_accounts"},
    {"method": "GET", "path": "api/v1/fee_markups"},
    {"method": "GET", "path": "api/v1/files"},
    {"method": "GET", "path": "api/v1/files/{id}"},
    {"method": "GET", "path": "api/v1/financing_applications"},
    {"method": "GET", "path": "api/v1/financing_applications/{id}"},
    {"method": "GET", "path": "api/v1/forum_posts"},
    {"method": "GET", "path": "api/v1/forum_posts/{id}"},
    {"method": "GET", "path": "api/v1/forums"},
    {"method": "GET", "path": "api/v1/forums/{id}"},
    {"method": "GET", "path": "api/v1/identity_profiles"},
    {"method": "GET", "path": "api/v1/identity_profiles/{id}"},
    {"method": "GET", "path": "api/v1/identity_profiles/{id}/verifications"},
    {"method": "GET", "path": "api/v1/invoices"},
    {"method": "GET", "path": "api/v1/invoices/{id}"},
    {"method": "GET", "path": "api/v1/invoices/{id}/sends"},
    {"method": "GET", "path": "api/v1/ledger_accounts/{id}"},
    {"method": "GET", "path": "api/v1/financial_reports"},
    {"method": "GET", "path": "api/v1/financial_reports/breakdown"},
    {"method": "GET", "path": "api/v1/livestreams"},
    {"method": "GET", "path": "api/v1/livestreams/{id}"},
    {"method": "GET", "path": "api/v1/livestreams/{id}/viewership"},
    {"method": "GET", "path": "api/v1/media/{id}"},
    {"method": "GET", "path": "api/v1/members"},
    {"method": "GET", "path": "api/v1/members/{id}"},
    {"method": "GET", "path": "api/v1/members/{id}/logs"},
    {"method": "GET", "path": "api/v1/members/{id}/notes"},
    {"method": "GET", "path": "api/v1/memberships"},
    {"method": "GET", "path": "api/v1/memberships/{id}"},
    {"method": "GET", "path": "api/v1/messages"},
    {"method": "GET", "path": "api/v1/messages/{id}"},
    {"method": "GET", "path": "api/v1/messages/{id}/reactions"},
    {"method": "GET", "path": "api/v1/notifications"},
    {"method": "GET", "path": "api/v1/notifications/badges"},
    {"method": "GET", "path": "api/v1/notifications/topics"},
    {"method": "GET", "path": "api/v1/notifications/{id}"},
    {"method": "GET", "path": "api/v1/partner_referral_requests"},
    {"method": "GET", "path": "api/v1/partner_referral_requests/{id}"},
    {"method": "GET", "path": "api/v1/partners/businesses"},
    {"method": "GET", "path": "api/v1/partners/businesses/{id}"},
    {"method": "GET", "path": "api/v1/partners/businesses/{id}/earnings"},
    {"method": "GET", "path": "api/v1/partners/fee_options"},
    {"method": "GET", "path": "api/v1/partners/leaderboard"},
    {"method": "GET", "path": "api/v1/partners/{id}"},
    {"method": "GET", "path": "api/v1/payment_method_domains"},
    {"method": "GET", "path": "api/v1/payment_method_domains/{id}"},
    {"method": "GET", "path": "api/v1/payment_methods"},
    {"method": "GET", "path": "api/v1/payment_methods/{id}"},
    {"method": "GET", "path": "api/v1/payment_quotes/{id}"},
    {"method": "GET", "path": "api/v1/payment_rules"},
    {"method": "GET", "path": "api/v1/payment_rules/fields"},
    {"method": "GET", "path": "api/v1/payment_rules/{id}"},
    {"method": "GET", "path": "api/v1/payments"},
    {"method": "GET", "path": "api/v1/payments/summary"},
    {"method": "GET", "path": "api/v1/payments/{id}"},
    {"method": "GET", "path": "api/v1/payments/{id}/fees"},
    {"method": "GET", "path": "api/v1/payments/{id}/levels_rebate"},
    {"method": "GET", "path": "api/v1/payments/{id}/status"},
    {"method": "GET", "path": "api/v1/payout_accounts/{id}"},
    {"method": "GET", "path": "api/v1/payout_methods"},
    {"method": "GET", "path": "api/v1/payout_methods/{id}"},
    {"method": "GET", "path": "api/v1/payouts"},
    {"method": "GET", "path": "api/v1/payouts/methods"},
    {"method": "GET", "path": "api/v1/payouts/supported_methods"},
    {"method": "GET", "path": "api/v1/payouts/{id}"},
    {"method": "GET", "path": "api/v1/people"},
    {"method": "GET", "path": "api/v1/people/{id}"},
    {"method": "GET", "path": "api/v1/permissions"},
    {"method": "GET", "path": "api/v1/plans"},
    {"method": "GET", "path": "api/v1/plans/{id}"},
    {"method": "GET", "path": "api/v1/product_affiliates"},
    {"method": "GET", "path": "api/v1/products"},
    {"method": "GET", "path": "api/v1/products/{id}"},
    {"method": "GET", "path": "api/v1/promo_codes"},
    {"method": "GET", "path": "api/v1/promo_codes/{id}"},
    {"method": "GET", "path": "api/v1/reactions"},
    {"method": "GET", "path": "api/v1/reactions/{id}"},
    {"method": "GET", "path": "api/v1/recommended_actions"},
    {"method": "GET", "path": "api/v1/recommended_actions/{id}"},
    {"method": "GET", "path": "api/v1/refunds"},
    {"method": "GET", "path": "api/v1/refunds/{id}"},
    {"method": "GET", "path": "api/v1/resolution_center_cases"},
    {"method": "GET", "path": "api/v1/resolution_center_cases/summary"},
    {"method": "GET", "path": "api/v1/resolution_center_cases/{id}"},
    {"method": "GET", "path": "api/v1/resolution_center_cases/{id}/events"},
    {"method": "GET", "path": "api/v1/review_reports"},
    {"method": "GET", "path": "api/v1/reviews"},
    {"method": "GET", "path": "api/v1/reviews/{id}"},
    {"method": "GET", "path": "api/v1/search"},
    {"method": "GET", "path": "api/v1/setup_intents/{id}/status"},
    {"method": "GET", "path": "api/v1/shipments"},
    {"method": "GET", "path": "api/v1/shipments/{id}"},
    {"method": "GET", "path": "api/v1/social_accounts"},
    {"method": "GET", "path": "api/v1/stats"},
    {"method": "GET", "path": "api/v1/stats/reports"},
    {"method": "GET", "path": "api/v1/stats/reports/partner_revenue_lines"},
    {"method": "GET", "path": "api/v1/stats/reports/platform_trends"},
    {"method": "GET", "path": "api/v1/stats/time_series"},
    {"method": "GET", "path": "api/v1/stats/time_series/{id}"},
    {"method": "GET", "path": "api/v1/stats/{id}"},
    {"method": "GET", "path": "api/v1/swaps"},
    {"method": "GET", "path": "api/v1/swaps/{id}"},
    {"method": "GET", "path": "api/v1/team_members"},
    {"method": "GET", "path": "api/v1/team_members/{id}"},
    {"method": "GET", "path": "api/v1/trades"},
    {"method": "GET", "path": "api/v1/trades/candles"},
    {"method": "GET", "path": "api/v1/trades/markets"},
    {"method": "GET", "path": "api/v1/trades/{id}"},
    {"method": "GET", "path": "api/v1/transfers"},
    {"method": "GET", "path": "api/v1/transfers/recipients"},
    {"method": "GET", "path": "api/v1/transfers/{id}"},
    {"method": "GET", "path": "api/v1/users"},
    {"method": "GET", "path": "api/v1/users/me"},
    {"method": "GET", "path": "api/v1/users/me/oauth_grants"},
    {"method": "GET", "path": "api/v1/users/me/passkeys"},
    {"method": "GET", "path": "api/v1/users/me/preferences"},
    {"method": "GET", "path": "api/v1/users/me/preferences/notifications/experiences"},
    {"method": "GET", "path": "api/v1/users/me/preferences/notifications/topics"},
    {"method": "GET", "path": "api/v1/users/{id}"},
    {"method": "GET", "path": "api/v1/users/{id}/access/{id}"},
    {"method": "GET", "path": "api/v1/users/{id}/fees"},
    {"method": "GET", "path": "api/v1/users/{id}/recommend_actions"},
    {"method": "GET", "path": "api/v1/variants"},
    {"method": "GET", "path": "api/v1/variants/{id}"},
    {"method": "GET", "path": "api/v1/verifications"},
    {"method": "GET", "path": "api/v1/verifications/{id}"},
    {"method": "GET", "path": "api/v1/waitlist_entries"},
    {"method": "GET", "path": "api/v1/waitlist_entries/{id}"},
    {"method": "GET", "path": "api/v1/webhooks/{id}/deliveries"}
  ],
  "deny": []
}
```

## Endpoints

The Whop endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| POST | api/v1/access_tokens | write | access tokens | Create access token. |
| POST | api/v1/account_links | write | account links | Create account link. |
| GET | api/v1/accounts | read | accounts | List Accounts. |
| POST | api/v1/accounts | write | accounts | Create Account. |
| GET | api/v1/accounts/me | read | accounts | Retrieve Requesting Account. |
| GET | api/v1/accounts/search | read | accounts | Search Accounts. |
| DELETE | api/v1/accounts/{id} | write | accounts | Delete a Subaccount. |
| GET | api/v1/accounts/{id} | read | accounts | Retrieve Account. |
| PATCH | api/v1/accounts/{id} | write | accounts | Update Account. |
| GET | api/v1/accounts/{id}/affiliate_program | read | accounts | Retrieve Account Affiliate Program. |
| GET | api/v1/accounts/{id}/customer_tracking | read | accounts | Retrieve Account Customer Tracking. |
| GET | api/v1/accounts/{id}/fees | read | accounts | Retrieve Account Fees. |
| PATCH | api/v1/accounts/{id}/fees | write | accounts | Update Account Fees. |
| GET | api/v1/accounts/{id}/financing_providers | read | accounts | List Financing Providers. |
| POST | api/v1/accounts/{id}/form_company | write | accounts | Form Company. |
| GET | api/v1/accounts/{id}/preferences | read | accounts | Retrieve Account Preferences. |
| PATCH | api/v1/accounts/{id}/preferences | write | accounts | Update Account Preferences. |
| GET | api/v1/accounts/{id}/reserves | read | accounts | List Account Reserves. |
| POST | api/v1/accounts/{id}/retry_ads_payment | write | accounts | Retry Failed Ads Payments. |
| POST | api/v1/accounts/{id}/suspend | write | accounts | Suspend a Subaccount. |
| POST | api/v1/accounts/{id}/transfer_ownership | write | accounts | Transfer Account Ownership. |
| POST | api/v1/suspension_appeals | write | accounts | Submit a Suspension Appeal. |
| GET | api/v1/suspension_appeals/context | read | accounts | Get Appeal Eligibility. |
| GET | api/v1/ad_campaigns | read | ad campaigns | List Ad Campaigns. |
| POST | api/v1/ad_campaigns | write | ad campaigns | Create an Ad Campaign. |
| DELETE | api/v1/ad_campaigns/{id} | write | ad campaigns | Delete an Ad Campaign. |
| GET | api/v1/ad_campaigns/{id} | read | ad campaigns | Retrieve an Ad Campaign. |
| PATCH | api/v1/ad_campaigns/{id} | write | ad campaigns | Update an Ad Campaign. |
| POST | api/v1/ad_campaigns/{id}/claim | write | ad campaigns | Claim an Ad Campaign. |
| POST | api/v1/ad_campaigns/{id}/duplicate | write | ad campaigns | Duplicate an Ad Campaign. |
| POST | api/v1/ad_campaigns/{id}/pause | write | ad campaigns | Pause an Ad Campaign. |
| POST | api/v1/ad_campaigns/{id}/unpause | write | ad campaigns | Unpause an Ad Campaign. |
| GET | api/v1/ad_groups | read | ad groups | List Ad Groups. |
| POST | api/v1/ad_groups | write | ad groups | Create an Ad Group. |
| DELETE | api/v1/ad_groups/{id} | write | ad groups | Delete an Ad Group. |
| GET | api/v1/ad_groups/{id} | read | ad groups | Retrieve an Ad Group. |
| PATCH | api/v1/ad_groups/{id} | write | ad groups | Update an Ad Group. |
| POST | api/v1/ad_groups/{id}/duplicate | write | ad groups | Duplicate an Ad Group. |
| POST | api/v1/ad_groups/{id}/pause | write | ad groups | Pause an Ad Group. |
| POST | api/v1/ad_groups/{id}/unpause | write | ad groups | Unpause an Ad Group. |
| GET | api/v1/ad_pixels | read | ad pixels | List Ad Pixels. |
| POST | api/v1/ad_pixels | write | ad pixels | Create an Ad Pixel. |
| DELETE | api/v1/ad_pixels/{id} | write | ad pixels | Delete an Ad Pixel. |
| GET | api/v1/ad_pixels/{id} | read | ad pixels | Retrieve an Ad Pixel. |
| PATCH | api/v1/ad_pixels/{id} | write | ad pixels | Update an Ad Pixel. |
| POST | api/v1/ad_issues | write | ads | Report ad issues. |
| POST | api/v1/ad_stats | write | ads | Create ad stats. |
| GET | api/v1/ads | read | ads | List Ads. |
| POST | api/v1/ads | write | ads | Create an Ad. |
| DELETE | api/v1/ads/{id} | write | ads | Delete an Ad. |
| GET | api/v1/ads/{id} | read | ads | Retrieve an Ad. |
| PATCH | api/v1/ads/{id} | write | ads | Update an Ad. |
| POST | api/v1/ads/{id}/appeal | write | ads | Appeal an Ad. |
| POST | api/v1/ads/{id}/duplicate | write | ads | Duplicate an Ad. |
| POST | api/v1/ads/{id}/pause | write | ads | Pause an Ad. |
| POST | api/v1/ads/{id}/unpause | write | ads | Unpause an Ad. |
| GET | api/v1/affiliates | read | affiliates | List affiliates. |
| POST | api/v1/affiliates | write | affiliates | Create affiliate. |
| GET | api/v1/affiliates/{id} | read | affiliates | Retrieve affiliate. |
| POST | api/v1/affiliates/{id}/archive | write | affiliates | Archive affiliate. |
| GET | api/v1/affiliates/{id}/overrides | read | affiliates | List overrides. |
| POST | api/v1/affiliates/{id}/overrides | write | affiliates | Create override. |
| DELETE | api/v1/affiliates/{id}/overrides/{id} | write | affiliates | Delete override. |
| GET | api/v1/affiliates/{id}/overrides/{id} | read | affiliates | Retrieve override. |
| PATCH | api/v1/affiliates/{id}/overrides/{id} | write | affiliates | Update override. |
| POST | api/v1/affiliates/{id}/unarchive | write | affiliates | Unarchive affiliate. |
| GET | api/v1/ai_chats | read | ai chats | List ai chats. |
| POST | api/v1/ai_chats | write | ai chats | Create ai chat. |
| DELETE | api/v1/ai_chats/{id} | write | ai chats | Delete ai chat. |
| GET | api/v1/ai_chats/{id} | read | ai chats | Retrieve ai chat. |
| PATCH | api/v1/ai_chats/{id} | write | ai chats | Update ai chat. |
| GET | api/v1/api_keys | write | api keys | List API Keys. Kept out of read: returns the keys’ secret values. |
| POST | api/v1/api_keys | write | api keys | Create API Key. |
| GET | api/v1/api_keys/permissions | read | api keys | List the Permission Catalog. |
| DELETE | api/v1/api_keys/{id} | write | api keys | Delete API Key. |
| GET | api/v1/api_keys/{id} | write | api keys | Retrieve API Key. Kept out of read: returns the key’s secret value. |
| PATCH | api/v1/api_keys/{id} | write | api keys | Update API Key. |
| POST | api/v1/api_keys/{id}/rotate | write | api keys | Rotate API Key. |
| GET | api/v1/api_logs | read | api logs | List Api Logs. |
| GET | api/v1/app_builds | read | app builds | List App Builds. |
| POST | api/v1/app_builds | write | app builds | Create App Build. |
| GET | api/v1/app_builds/{id} | read | app builds | Retrieve App Build. |
| POST | api/v1/app_builds/{id}/promote | write | app builds | Promote App Build. |
| GET | api/v1/app_installations | read | app installations | List App Installations. |
| GET | api/v1/app_installations/{id} | read | app installations | Retrieve App Installation. |
| PATCH | api/v1/app_installations/{id} | write | app installations | Update App Installation. |
| GET | api/v1/apps | read | apps | List Apps. |
| POST | api/v1/apps | write | apps | Create App. |
| GET | api/v1/apps/categories | read | apps | List App Categories. |
| DELETE | api/v1/apps/{id} | write | apps | Delete App. |
| GET | api/v1/apps/{id} | write | apps | Retrieve App. Kept out of read: returns the app’s API key. |
| PATCH | api/v1/apps/{id} | write | apps | Update App. |
| POST | api/v1/apps/{id}/deploy | write | apps | Deploy App. |
| GET | api/v1/apps/{id}/logs | read | apps | List App Logs. |
| PATCH | api/v1/apps/{id}/permissions | write | apps | Update App Permissions. |
| GET | api/v1/audiences | read | audiences | List Audiences. |
| POST | api/v1/audiences | write | audiences | Create Audience. |
| DELETE | api/v1/audiences/{id} | write | audiences | Delete Audience. |
| PATCH | api/v1/audiences/{id} | write | audiences | Update Audience. |
| POST | api/v1/audiences/{id}/add_people | write | audiences | Add People. |
| GET | api/v1/authorized_users | read | authorized users | List authorized users. |
| POST | api/v1/authorized_users | write | authorized users | Create authorized user. |
| DELETE | api/v1/authorized_users/{id} | write | authorized users | Delete authorized user. |
| GET | api/v1/authorized_users/{id} | read | authorized users | Retrieve authorized user. |
| GET | api/v1/automation_enrollments | read | automation enrollments | List Automation Enrollments. |
| GET | api/v1/automation_enrollments/{id} | read | automation enrollments | Retrieve Automation Enrollment. |
| POST | api/v1/automation_enrollments/{id}/cancel | write | automation enrollments | Cancel Automation Enrollment. |
| GET | api/v1/automation_steps | read | automation steps | List Automation Steps. |
| POST | api/v1/automation_steps | write | automation steps | Create Automation Step. |
| DELETE | api/v1/automation_steps/{id} | write | automation steps | Delete Automation Step. |
| GET | api/v1/automation_steps/{id} | read | automation steps | Retrieve Automation Step. |
| PATCH | api/v1/automation_steps/{id} | write | automation steps | Update Automation Step. |
| POST | api/v1/automation_steps/{id}/preview | write | automation steps | Preview Automation Step. |
| GET | api/v1/automations | read | automations | List Automations. |
| POST | api/v1/automations | write | automations | Create Automation. |
| DELETE | api/v1/automations/{id} | write | automations | Delete Automation. |
| GET | api/v1/automations/{id} | read | automations | Retrieve Automation. |
| PATCH | api/v1/automations/{id} | write | automations | Update Automation. |
| POST | api/v1/automations/{id}/publish | write | automations | Publish Automation. |
| POST | api/v1/automations/{id}/trigger | write | automations | Trigger Automation. |
| GET | api/v1/bounties | read | bounties | List Bounties. |
| POST | api/v1/bounties | write | bounties | Create Bounty. |
| GET | api/v1/bounties/{id} | read | bounties | Retrieve Bounty. |
| PATCH | api/v1/bounties/{id} | write | bounties | Update Bounty. |
| POST | api/v1/bounties/{id}/cancel | write | bounties | Cancel. |
| GET | api/v1/bounties/{id}/submissions | read | bounties | List Public Submissions. |
| GET | api/v1/bounties/{id}/submissions/{id} | read | bounties | Retrieve Public Submission. |
| GET | api/v1/bounty_submissions | read | bounty submissions | List Bounty Submissions. |
| POST | api/v1/bounty_submissions | write | bounty submissions | Create Bounty Submission. |
| DELETE | api/v1/bounty_submissions/{id} | write | bounty submissions | Cancel Bounty Submission. |
| GET | api/v1/bounty_submissions/{id} | read | bounty submissions | Retrieve Bounty Submission. |
| POST | api/v1/bounty_submissions/{id}/submit | write | bounty submissions | Submit Bounty Submission. |
| GET | api/v1/card_transactions | read | cards | List Card Transactions. |
| GET | api/v1/card_transactions/{id} | read | cards | Retrieve Card Transaction. |
| GET | api/v1/cards | write | cards | List Cards. Kept out of read: returns card numbers, CVCs, and PINs. |
| POST | api/v1/cards | write | cards | Create Card. |
| GET | api/v1/cards/{id} | write | cards | Retrieve Card. Kept out of read: returns the card number, CVC, and PIN. |
| PATCH | api/v1/cards/{id} | write | cards | Update Card. |
| POST | api/v1/cashback_rule | write | cashback rules | Create Cashback Rule. |
| GET | api/v1/cashback_rules | read | cashback rules | List Cashback Rules. |
| POST | api/v1/cashback_rules/payout | write | cashback rules | Pay Out Cashback. |
| PATCH | api/v1/cashback_rules/{id} | write | cashback rules | Update Cashback Rule. |
| GET | api/v1/channel_members | read | channel members | List Channel Members. |
| POST | api/v1/channel_members | write | channel members | Add Channel Member. |
| DELETE | api/v1/channel_members/{id} | write | channel members | Remove Channel Member. |
| GET | api/v1/channel_members/{id} | read | channel members | Retrieve Channel Member. |
| PATCH | api/v1/channel_members/{id} | write | channel members | Update Channel Member. |
| GET | api/v1/channels | read | channels | List Channels. |
| POST | api/v1/channels | write | channels | Create Channel. |
| DELETE | api/v1/channels/{id} | write | channels | Delete Channel. |
| GET | api/v1/channels/{id} | read | channels | Retrieve Channel. |
| PATCH | api/v1/channels/{id} | write | channels | Update Channel. |
| POST | api/v1/channels/{id}/accept | write | channels | Accept DM Request. |
| POST | api/v1/channels/{id}/hide | write | channels | Decline DM Request. |
| POST | api/v1/channels/{id}/mark_read | write | channels | Mark Channel Read. |
| POST | api/v1/channels/{id}/mark_unread | write | channels | Mark Channel Unread. |
| POST | api/v1/channels/{id}/pin | write | channels | Pin Channel. |
| POST | api/v1/channels/{id}/reopen | write | channels | Reopen Support Channel. |
| POST | api/v1/channels/{id}/resolve | write | channels | Resolve Support Channel. |
| POST | api/v1/channels/{id}/unpin | write | channels | Unpin Channel. |
| GET | api/v1/checkout_configurations | read | checkout configurations | List checkout configurations. |
| POST | api/v1/checkout_configurations | write | checkout configurations | Create a checkout configuration. |
| DELETE | api/v1/checkout_configurations/{id} | write | checkout configurations | Delete a checkout configuration. |
| GET | api/v1/checkout_configurations/{id} | read | checkout configurations | Retrieve a checkout configuration. |
| GET | api/v1/company_token_transactions | read | company token transactions | List company token transactions. |
| POST | api/v1/company_token_transactions | write | company token transactions | Create company token transaction. |
| GET | api/v1/company_token_transactions/{id} | read | company token transactions | Retrieve company token transaction. |
| GET | api/v1/confirmation_tokens/{id} | read | confirmation tokens | Retrieve Confirmation Token. |
| GET | api/v1/course_chapters | read | course chapters | List course chapters. |
| POST | api/v1/course_chapters | write | course chapters | Create course chapter. |
| DELETE | api/v1/course_chapters/{id} | write | course chapters | Delete course chapter. |
| GET | api/v1/course_chapters/{id} | read | course chapters | Retrieve course chapter. |
| PATCH | api/v1/course_chapters/{id} | write | course chapters | Update course chapter. |
| GET | api/v1/course_lesson_interactions | read | course lesson interactions | List course lesson interactions. |
| GET | api/v1/course_lesson_interactions/{id} | read | course lesson interactions | Retrieve course lesson interaction. |
| GET | api/v1/course_lessons | read | course lessons | List course lessons. |
| POST | api/v1/course_lessons | write | course lessons | Create course lesson. |
| DELETE | api/v1/course_lessons/{id} | write | course lessons | Delete course lesson. |
| GET | api/v1/course_lessons/{id} | read | course lessons | Retrieve course lesson. |
| PATCH | api/v1/course_lessons/{id} | write | course lessons | Update course lesson. |
| POST | api/v1/course_lessons/{id}/mark_as_completed | write | course lessons | Mark as completed course lesson. |
| POST | api/v1/course_lessons/{id}/start | write | course lessons | Start course lesson. |
| POST | api/v1/course_lessons/{id}/submit_assessment | write | course lessons | Submit assessment course lesson. |
| GET | api/v1/course_students | read | course students | List course students. |
| GET | api/v1/course_students/{id} | read | course students | Retrieve course student. |
| GET | api/v1/courses | read | courses | List courses. |
| POST | api/v1/courses | write | courses | Create course. |
| DELETE | api/v1/courses/{id} | write | courses | Delete course. |
| GET | api/v1/courses/{id} | read | courses | Retrieve course. |
| PATCH | api/v1/courses/{id} | write | courses | Update course. |
| POST | api/v1/deposits | write | deposits | Create Deposit. |
| POST | api/v1/deposits/{id}/reverse | write | deposits | Reverse Deposit. |
| GET | api/v1/dispute_alerts | read | dispute alerts | List Dispute Alerts. |
| GET | api/v1/dispute_alerts/{id} | read | dispute alerts | Retrieve Dispute Alert. |
| GET | api/v1/disputes | read | disputes | List Disputes. |
| GET | api/v1/disputes/summary | read | disputes | Retrieve Dispute Summary. |
| GET | api/v1/disputes/{id} | read | disputes | Retrieve Dispute. |
| PATCH | api/v1/disputes/{id} | write | disputes | Update Dispute. |
| POST | api/v1/disputes/{id}/accept | write | disputes | Accept Dispute. |
| POST | api/v1/disputes/{id}/submit | write | disputes | Submit Dispute. |
| POST | api/v1/disputes/{id}/upload_evidence | write | disputes | Upload Dispute Evidence. |
| GET | api/v1/domains | read | domains | List Domains. |
| POST | api/v1/domains | write | domains | Create Domain. |
| DELETE | api/v1/domains/{id} | write | domains | Delete Domain. |
| GET | api/v1/domains/{id} | read | domains | Retrieve Domain. |
| PATCH | api/v1/domains/{id} | write | domains | Update Domain. |
| POST | api/v1/domains/{id}/check | write | domains | Check Domain. |
| GET | api/v1/economic_intelligence | read | economic intelligence | List Economic Intelligence. |
| PATCH | api/v1/economic_intelligence/{id} | write | economic intelligence | Update Recommendation. |
| GET | api/v1/email_addresses | write | email addresses | List Email Addresses. Kept out of read: returns the mailboxes’ passwords. |
| POST | api/v1/email_addresses | write | email addresses | Create Email Address. |
| DELETE | api/v1/email_addresses/{id} | write | email addresses | Delete Email Address. |
| GET | api/v1/email_addresses/{id} | write | email addresses | Retrieve Email Address. Kept out of read: returns the mailbox’s password. |
| PATCH | api/v1/email_addresses/{id} | write | email addresses | Update Email Address. |
| GET | api/v1/email_addresses/{id}/mobileconfig | write | email addresses | Download Email Address Configuration Profile. Kept out of read: returns an Apple configuration profile for the mailbox, which can carry its credentials. |
| POST | api/v1/email_addresses/{id}/reset_password | write | email addresses | Reset Email Address Password. |
| GET | api/v1/events | read | events | List Events. |
| POST | api/v1/events | write | events | Create Event. |
| GET | api/v1/events/pulse | read | events | Retrieve the pulse feed. |
| POST | api/v1/events/validate_pixel | write | events | Validate Pixel. |
| GET | api/v1/experiences | read | experiences | List experiences. |
| POST | api/v1/experiences | write | experiences | Create experience. |
| DELETE | api/v1/experiences/{id} | write | experiences | Delete experience. |
| GET | api/v1/experiences/{id} | read | experiences | Retrieve experience. |
| PATCH | api/v1/experiences/{id} | write | experiences | Update experience. |
| POST | api/v1/experiences/{id}/attach | write | experiences | Attach experience. |
| POST | api/v1/experiences/{id}/detach | write | experiences | Detach experience. |
| POST | api/v1/experiences/{id}/duplicate | write | experiences | Duplicate experience. |
| GET | api/v1/experiments | read | experiments | List Experiments. |
| POST | api/v1/experiments | write | experiments | Create Experiment. |
| GET | api/v1/experiments/exposures | read | experiments | Evaluate Experiments. |
| GET | api/v1/experiments/{id} | read | experiments | Retrieve Experiment. |
| PATCH | api/v1/experiments/{id} | write | experiments | Update Experiment. |
| POST | api/v1/experiments/{id}/activate | write | experiments | Activate Experiment. |
| POST | api/v1/experiments/{id}/end | write | experiments | End Experiment. |
| POST | api/v1/experiments/{id}/pause | write | experiments | Pause Experiment. |
| GET | api/v1/experiments/{id}/results | read | experiments | Get Experiment Results. |
| GET | api/v1/exports | read | exports | List Exports. |
| POST | api/v1/exports | write | exports | Create Export. |
| GET | api/v1/exports/{id} | read | exports | Retrieve Export. |
| GET | api/v1/external_accounts | read | external accounts | List External Accounts. |
| POST | api/v1/external_accounts | write | external accounts | Create an External Account. |
| POST | api/v1/external_accounts/connect | write | external accounts | Connect an External Account. |
| DELETE | api/v1/external_accounts/{id} | write | external accounts | Delete an External Account. |
| POST | api/v1/external_accounts/{id}/refresh | write | external accounts | Refresh. |
| GET | api/v1/fee_markups | read | fee markups | List fee markups. |
| POST | api/v1/fee_markups | write | fee markups | Create fee markup. |
| DELETE | api/v1/fee_markups/{id} | write | fee markups | Delete fee markup. |
| POST | api/v1/feedback_submissions | write | feedback | Submit Feedback. |
| GET | api/v1/files | read | files | List Files. |
| POST | api/v1/files | write | files | Create File. |
| GET | api/v1/files/{id} | read | files | Retrieve File. |
| POST | api/v1/files/{id}/complete | write | files | Complete File Multipart Upload. |
| GET | api/v1/financing_applications | read | financing applications | List Financing Applications. |
| POST | api/v1/financing_applications | write | financing applications | Create Financing Application. |
| GET | api/v1/financing_applications/{id} | read | financing applications | Retrieve Financing Application. |
| PATCH | api/v1/financing_applications/{id} | write | financing applications | Update Financing Application. |
| POST | api/v1/financing_applications/{id}/submit | write | financing applications | Submit Financing Application. |
| GET | api/v1/forum_posts | read | forum posts | List forum posts. |
| POST | api/v1/forum_posts | write | forum posts | Create forum post. |
| GET | api/v1/forum_posts/{id} | read | forum posts | Retrieve forum post. |
| PATCH | api/v1/forum_posts/{id} | write | forum posts | Update forum post. |
| GET | api/v1/forums | read | forums | List forums. |
| GET | api/v1/forums/{id} | read | forums | Retrieve forum. |
| PATCH | api/v1/forums/{id} | write | forums | Update forum. |
| GET | api/v1/identity_profiles | read | identity profiles | List identity profiles. |
| DELETE | api/v1/identity_profiles/{id} | write | identity profiles | Unlink an identity profile. |
| GET | api/v1/identity_profiles/{id} | read | identity profiles | Retrieve identity profile. |
| GET | api/v1/identity_profiles/{id}/verifications | read | identity profiles | List identity profile verifications. |
| POST | api/v1/access_tokens/identity | write | identity tokens | Create Identity Token. |
| GET | api/v1/invoices | read | invoices | List Invoices. |
| POST | api/v1/invoices | write | invoices | Create Invoice. |
| DELETE | api/v1/invoices/{id} | write | invoices | Delete Invoice. |
| GET | api/v1/invoices/{id} | read | invoices | Retrieve Invoice. |
| PATCH | api/v1/invoices/{id} | write | invoices | Update Invoice. |
| POST | api/v1/invoices/{id}/charge | write | invoices | Charge Invoice. |
| POST | api/v1/invoices/{id}/generate_pdf | write | invoices | Generate Invoice PDF. |
| POST | api/v1/invoices/{id}/issue | write | invoices | Issue Invoice. |
| POST | api/v1/invoices/{id}/mark_uncollectible | write | invoices | Mark Invoice Uncollectible. |
| POST | api/v1/invoices/{id}/send | write | invoices | Send Invoice. |
| GET | api/v1/invoices/{id}/sends | read | invoices | List Invoice Sends. |
| POST | api/v1/invoices/{id}/unschedule | write | invoices | Cancel Scheduled Send. |
| POST | api/v1/invoices/{id}/void | write | invoices | Void Invoice. |
| GET | api/v1/ledger_accounts/{id} | read | ledger accounts | Retrieve ledger account. |
| GET | api/v1/financial_activity | write | ledgers | List Financial Activity. Kept out of read: can return claim URLs, which let whoever holds them claim the funds. |
| GET | api/v1/financial_reports | read | ledgers | Get Financial Report. |
| GET | api/v1/financial_reports/breakdown | read | ledgers | Get Financial Report Breakdown. |
| GET | api/v1/livestreams | read | livestreams | List Livestreams. |
| GET | api/v1/livestreams/{id} | read | livestreams | Retrieve Livestream. |
| POST | api/v1/livestreams/{id}/add_co_host | write | livestreams | Add Livestream Co-host. |
| POST | api/v1/livestreams/{id}/pin | write | livestreams | Pin Livestream. |
| POST | api/v1/livestreams/{id}/remove_co_host | write | livestreams | Remove Livestream Co-host. |
| POST | api/v1/livestreams/{id}/unpin | write | livestreams | Unpin Livestream. |
| GET | api/v1/livestreams/{id}/viewership | read | livestreams | Retrieve Livestream Viewership. |
| POST | api/v1/media/generate | write | media | Generate Media Asset. |
| GET | api/v1/media/{id} | read | media | Retrieve Media Asset. |
| GET | api/v1/members | read | members | List Members. |
| POST | api/v1/members | write | members | Create Member. |
| GET | api/v1/members/{id} | read | members | Retrieve Member. |
| PATCH | api/v1/members/{id} | write | members | Update Member. |
| GET | api/v1/members/{id}/logs | read | members | List Member Logs. |
| GET | api/v1/members/{id}/notes | read | members | List Member Notes. |
| POST | api/v1/members/{id}/notes | write | members | Create Member Note. |
| DELETE | api/v1/members/{id}/notes/{id} | write | members | Delete Member Note. |
| POST | api/v1/members/{id}/unsubscribe | write | members | Unsubscribe Member. |
| GET | api/v1/memberships | read | memberships | List Memberships. |
| POST | api/v1/memberships/invite | write | memberships | Invite to a Membership. |
| GET | api/v1/memberships/{id} | read | memberships | Retrieve Membership. |
| PATCH | api/v1/memberships/{id} | write | memberships | Update Membership. |
| POST | api/v1/memberships/{id}/apply_promo_code | write | memberships | Apply Promo Code to Membership. |
| POST | api/v1/memberships/{id}/assign_affiliate | write | memberships | Assign Affiliate to Membership. |
| POST | api/v1/memberships/{id}/cancel | write | memberships | Cancel Membership. |
| POST | api/v1/memberships/{id}/extend | write | memberships | Extend Membership. |
| POST | api/v1/memberships/{id}/pause | write | memberships | Pause Membership. |
| POST | api/v1/memberships/{id}/reactivate | write | memberships | Reactivate Membership. |
| POST | api/v1/memberships/{id}/resume | write | memberships | Resume Membership. |
| POST | api/v1/memberships/{id}/resync_access | write | memberships | Resync Membership Access. |
| POST | api/v1/memberships/{id}/transfer | write | memberships | Transfer Membership. |
| GET | api/v1/messages | read | messages | List Messages. |
| POST | api/v1/messages | write | messages | Send Message. |
| DELETE | api/v1/messages/{id} | write | messages | Delete Message. |
| GET | api/v1/messages/{id} | read | messages | Retrieve Message. |
| PATCH | api/v1/messages/{id} | write | messages | Update Message. |
| POST | api/v1/messages/{id}/pin | write | messages | Pin Message. |
| POST | api/v1/messages/{id}/react | write | messages | React to Message. |
| GET | api/v1/messages/{id}/reactions | read | messages | List Message Reactions. |
| POST | api/v1/messages/{id}/unpin | write | messages | Unpin Message. |
| POST | api/v1/messages/{id}/unreact | write | messages | Remove Reaction from Message. |
| POST | api/v1/messages/{id}/vote | write | messages | Vote on Message. |
| GET | api/v1/notifications | read | notifications | List Notifications. |
| POST | api/v1/notifications | write | notifications | Send Notification. |
| GET | api/v1/notifications/badges | read | notifications | List Notification Badges. |
| POST | api/v1/notifications/mark_read | write | notifications | Mark Notifications Read. |
| GET | api/v1/notifications/topics | read | notifications | List Notification Topics. |
| GET | api/v1/notifications/{id} | read | notifications | Retrieve Notification. |
| GET | api/v1/partner_referral_requests | read | partner referral requests | List partner referral requests. |
| POST | api/v1/partner_referral_requests | write | partner referral requests | Create a partner referral request. |
| GET | api/v1/partner_referral_requests/{id} | read | partner referral requests | Retrieve a partner referral request. |
| POST | api/v1/partner_referral_requests/{id}/accept | write | partner referral requests | Accept a partner referral request. |
| POST | api/v1/partner_referral_requests/{id}/cancel | write | partner referral requests | Cancel a partner referral request. |
| POST | api/v1/partner_referral_requests/{id}/decline | write | partner referral requests | Decline a partner referral request. |
| POST | api/v1/partners | write | partners | Enroll as a Whop partner. |
| GET | api/v1/partners/businesses | read | partners | List referred businesses. |
| DELETE | api/v1/partners/businesses/{id} | write | partners | Delete a partner business. |
| GET | api/v1/partners/businesses/{id} | read | partners | Retrieve a referred business. |
| PATCH | api/v1/partners/businesses/{id} | write | partners | Save CPA projections. |
| POST | api/v1/partners/businesses/{id}/accept_commission_advance | write | partners | Accept a CPA offer. |
| GET | api/v1/partners/businesses/{id}/earnings | read | partners | List referred business earnings. |
| POST | api/v1/partners/businesses/{id}/resend_invite | write | partners | Resend an owner invite. |
| GET | api/v1/partners/fee_options | read | partners | Retrieve the fee terms a partner can offer. |
| GET | api/v1/partners/leaderboard | read | partners | Retrieve the leaderboard. |
| GET | api/v1/partners/{id} | read | partners | Retrieve a partner. |
| GET | api/v1/payment_method_domains | read | payment method domains | List Payment Method Domains. Deprecated: stops working after December 23, 2026; use the Domains API (domains) instead. |
| POST | api/v1/payment_method_domains | write | payment method domains | Create Payment Method Domain. Deprecated: stops working after December 23, 2026; use the Domains API (domains) instead. |
| DELETE | api/v1/payment_method_domains/{id} | write | payment method domains | Delete Payment Method Domain. Deprecated: stops working after December 23, 2026; use the Domains API (domains) instead. |
| GET | api/v1/payment_method_domains/{id} | read | payment method domains | Retrieve Payment Method Domain. Deprecated: stops working after December 23, 2026; use the Domains API (domains) instead. |
| POST | api/v1/payment_method_domains/{id}/verify | write | payment method domains | Verify Payment Method Domain. Deprecated: stops working after December 23, 2026; use the Domains API (domains) instead. |
| GET | api/v1/payment_methods | read | payment methods | List payment methods. |
| DELETE | api/v1/payment_methods/{id} | write | payment methods | Delete payment method. |
| GET | api/v1/payment_methods/{id} | read | payment methods | Retrieve payment method. |
| POST | api/v1/payment_quotes | write | payment quotes | Create Payment Quote. |
| GET | api/v1/payment_quotes/{id} | read | payment quotes | Retrieve Payment Quote. |
| GET | api/v1/payment_rules | read | payment rules | List payment rules. |
| POST | api/v1/payment_rules | write | payment rules | Create a payment rule. |
| GET | api/v1/payment_rules/fields | read | payment rules | List fields. |
| DELETE | api/v1/payment_rules/{id} | write | payment rules | Delete a payment rule. |
| GET | api/v1/payment_rules/{id} | read | payment rules | Retrieve a payment rule. |
| PATCH | api/v1/payment_rules/{id} | write | payment rules | Update a payment rule. |
| POST | api/v1/payment_rules/{id}/activate | write | payment rules | Activate a payment rule. |
| POST | api/v1/payment_rules/{id}/deactivate | write | payment rules | Deactivate a payment rule. |
| POST | api/v1/payment_rules/{id}/replace | write | payment rules | Replace a payment rule. |
| GET | api/v1/payments | read | payments | List Payments. Payments created through the API can include a client_secret, which lets a buyer’s screen poll and resume the payment. |
| POST | api/v1/payments | write | payments | Create Payment. |
| POST | api/v1/payments/direct | write | payments | Create Payment with Card Details. |
| GET | api/v1/payments/summary | read | payments | Retrieve Payment Summary. |
| GET | api/v1/payments/{id} | read | payments | Retrieve Payment. Payments created through the API can include a client_secret, which lets a buyer’s screen poll and resume the payment. |
| PATCH | api/v1/payments/{id} | write | payments | Update Payment. |
| POST | api/v1/payments/{id}/capture | write | payments | Capture payment. |
| GET | api/v1/payments/{id}/fees | read | payments | List Payment Fees. |
| POST | api/v1/payments/{id}/generate_pdf | write | payments | Generate Payment PDF. |
| GET | api/v1/payments/{id}/levels_rebate | read | payments | Retrieve Payment Levels Rebate. |
| POST | api/v1/payments/{id}/refund | write | payments | Refund Payment. |
| POST | api/v1/payments/{id}/resume | write | payments | Resume a parked renewal. |
| POST | api/v1/payments/{id}/retry | write | payments | Retry Payment. |
| PATCH | api/v1/payments/{id}/return_url | write | payments | Update payment return URL. |
| GET | api/v1/payments/{id}/status | read | payments | Retrieve payment status. |
| POST | api/v1/payments/{id}/void | write | payments | Void Payment. |
| GET | api/v1/payout_accounts/{id} | read | payout accounts | Retrieve payout account. |
| GET | api/v1/payout_methods | read | payout methods | List payout methods. |
| GET | api/v1/payout_methods/{id} | read | payout methods | Retrieve payout method. |
| GET | api/v1/payouts | read | payouts | List Payouts. |
| POST | api/v1/payouts | write | payouts | Create Payout. |
| GET | api/v1/payouts/methods | read | payouts | List Saved Payout Methods. |
| POST | api/v1/payouts/methods | write | payouts | Create Saved Payout Method. |
| DELETE | api/v1/payouts/methods/{id} | write | payouts | Delete Saved Payout Method. |
| PATCH | api/v1/payouts/methods/{id} | write | payouts | Update Saved Payout Method. |
| POST | api/v1/payouts/paypal_link_sessions | write | payouts | Create PayPal Link Session. |
| POST | api/v1/payouts/quotes | write | payouts | Create Payout Quote. |
| GET | api/v1/payouts/supported_methods | read | payouts | List Supported Payout Methods. |
| GET | api/v1/payouts/{id} | read | payouts | Retrieve Payout. |
| POST | api/v1/payouts/{id}/cancel | write | payouts | Cancel Payout. |
| GET | api/v1/people | read | people | List People. |
| GET | api/v1/people/{id} | read | people | Retrieve Person. |
| GET | api/v1/permissions | read | permissions | Check Permissions. |
| GET | api/v1/plans | read | plans | List Plans. |
| POST | api/v1/plans | write | plans | Create Plan. |
| DELETE | api/v1/plans/{id} | write | plans | Delete Plan. |
| GET | api/v1/plans/{id} | read | plans | Retrieve Plan. |
| PATCH | api/v1/plans/{id} | write | plans | Update Plan. |
| POST | api/v1/plans/{id}/calculate_tax | write | plans | Calculate Tax. |
| GET | api/v1/product_affiliates | read | product affiliates | List Product Affiliates. |
| GET | api/v1/products | read | products | List Products. |
| POST | api/v1/products | write | products | Create Product. |
| DELETE | api/v1/products/{id} | write | products | Delete Product. |
| GET | api/v1/products/{id} | read | products | Retrieve Product. |
| PATCH | api/v1/products/{id} | write | products | Update Product. |
| POST | api/v1/products/{id}/publish | write | products | Publish Product. |
| POST | api/v1/products/{id}/unpublish | write | products | Unpublish Product. |
| GET | api/v1/promo_codes | read | promo codes | List Promo Codes. |
| POST | api/v1/promo_codes | write | promo codes | Create Promo Code. |
| DELETE | api/v1/promo_codes/{id} | write | promo codes | Delete Promo Code. |
| GET | api/v1/promo_codes/{id} | read | promo codes | Retrieve Promo Code. |
| POST | api/v1/promo_codes/{id}/activate | write | promo codes | Activate Promo Code. |
| POST | api/v1/promo_codes/{id}/deactivate | write | promo codes | Deactivate Promo Code. |
| GET | api/v1/reactions | read | reactions | List reactions. |
| POST | api/v1/reactions | write | reactions | Create reaction. |
| DELETE | api/v1/reactions/{id} | write | reactions | Delete reaction. |
| GET | api/v1/reactions/{id} | read | reactions | Retrieve reaction. |
| GET | api/v1/recommended_actions | read | recommended actions | List Recommended Actions. |
| GET | api/v1/recommended_actions/{id} | read | recommended actions | Retrieve Recommended Action. |
| PATCH | api/v1/recommended_actions/{id} | write | recommended actions | Update Recommended Action. |
| POST | api/v1/recommended_actions/{id}/dismiss | write | recommended actions | Dismiss Recommended Action. |
| POST | api/v1/recommended_actions/{id}/execute | write | recommended actions | Execute Recommended Action. |
| GET | api/v1/refunds | read | refunds | List Refunds. |
| GET | api/v1/refunds/{id} | read | refunds | Retrieve Refund. |
| GET | api/v1/resolution_center_cases | read | resolution center cases | List Resolution Center Cases. |
| POST | api/v1/resolution_center_cases | write | resolution center cases | Open a Case as the Customer. |
| GET | api/v1/resolution_center_cases/summary | read | resolution center cases | Retrieve Resolution Center Case Summary. |
| GET | api/v1/resolution_center_cases/{id} | read | resolution center cases | Retrieve Resolution Center Case. |
| POST | api/v1/resolution_center_cases/{id}/accept | write | resolution center cases | Accept a Case. |
| POST | api/v1/resolution_center_cases/{id}/appeal | write | resolution center cases | Appeal a Case. |
| POST | api/v1/resolution_center_cases/{id}/deny | write | resolution center cases | Deny a Case. |
| GET | api/v1/resolution_center_cases/{id}/events | read | resolution center cases | List Resolution Center Case Events. |
| POST | api/v1/resolution_center_cases/{id}/reply | write | resolution center cases | Reply to a Case. |
| POST | api/v1/resolution_center_cases/{id}/request_info | write | resolution center cases | Request Information from the Customer. |
| POST | api/v1/resolution_center_cases/{id}/withdraw | write | resolution center cases | Withdraw a Case. |
| GET | api/v1/review_reports | read | review reports | List review reports. |
| GET | api/v1/reviews | read | reviews | List reviews. |
| DELETE | api/v1/reviews/{id} | write | reviews | Delete review. |
| GET | api/v1/reviews/{id} | read | reviews | Retrieve review. |
| GET | api/v1/search | read | search | Search account records. |
| GET | api/v1/setup_intents | write | setup intents | List Setup Intents. Kept out of read: can return client secrets. |
| POST | api/v1/setup_intents | write | setup intents | Create Setup Intent. |
| POST | api/v1/setup_intents/direct | write | setup intents | Save Card Details. |
| GET | api/v1/setup_intents/{id} | write | setup intents | Retrieve Setup Intent. Kept out of read: returns the setup intent’s client secret. |
| PATCH | api/v1/setup_intents/{id}/return_url | write | setup intents | Update setup return URL. |
| GET | api/v1/setup_intents/{id}/status | read | setup intents | Retrieve setup status. |
| GET | api/v1/shipments | read | shipments | List Shipments. |
| POST | api/v1/shipments | write | shipments | Create Shipment. |
| POST | api/v1/shipments/lookup | write | shipments | Look Up Shipment. |
| GET | api/v1/shipments/{id} | read | shipments | Retrieve Shipment. |
| PATCH | api/v1/shipments/{id} | write | shipments | Update Shipment. |
| GET | api/v1/social_accounts | read | social accounts | List Social Accounts. |
| POST | api/v1/social_accounts | write | social accounts | Create a Social Account. |
| POST | api/v1/social_accounts/connect | write | social accounts | Connect a Social Account. |
| DELETE | api/v1/social_accounts/{id} | write | social accounts | Delete a Social Account. |
| POST | api/v1/social_accounts/{id}/refresh | write | social accounts | Refresh. |
| GET | api/v1/stats | read | stats | List Metrics. |
| GET | api/v1/stats/reports | read | stats | List Reports. |
| GET | api/v1/stats/reports/partner_revenue_lines | read | stats | Retrieve Partner Revenue Lines. |
| GET | api/v1/stats/reports/platform_trends | read | stats | Retrieve Platform Trends. |
| GET | api/v1/stats/time_series | read | stats | List Time Series Metrics. |
| GET | api/v1/stats/time_series/{id} | read | stats | Retrieve Metric Time Series. |
| GET | api/v1/stats/{id} | read | stats | Retrieve Metric. |
| GET | api/v1/swaps | read | swaps | List Swaps. |
| POST | api/v1/swaps | write | swaps | Create Swap. |
| POST | api/v1/swaps/quote | write | swaps | Create Swap Quote. |
| GET | api/v1/swaps/{id} | read | swaps | Retrieve Swap. |
| GET | api/v1/team_members | read | team members | List Team Members. |
| POST | api/v1/team_members | write | team members | Create Team Member. |
| DELETE | api/v1/team_members/{id} | write | team members | Delete Team Member. |
| GET | api/v1/team_members/{id} | read | team members | Retrieve Team Member. |
| PATCH | api/v1/team_members/{id} | write | team members | Update Team Member. |
| GET | api/v1/trades | read | trades | List Trades. |
| POST | api/v1/trades | write | trades | Create Trade. |
| GET | api/v1/trades/candles | read | trades | List Candles. |
| GET | api/v1/trades/markets | read | trades | List Markets. |
| GET | api/v1/trades/{id} | read | trades | Retrieve Trade. |
| POST | api/v1/trades/{id}/cancel | write | trades | Cancel Trade. |
| GET | api/v1/claim_links/{id} | write | transfers | Retrieve Claim Link. Kept out of read: returns the claim URL, which lets whoever holds it claim the funds. |
| POST | api/v1/claim_links/{id}/claim | write | transfers | Claim. |
| GET | api/v1/transfers | read | transfers | List Transfers. |
| POST | api/v1/transfers | write | transfers | Create Transfer. |
| GET | api/v1/transfers/recipients | read | transfers | List Transfer Recipients. |
| GET | api/v1/transfers/{id} | read | transfers | Retrieve Transfer. |
| GET | api/v1/users | read | users | List Users. |
| GET | api/v1/users/me | read | users | Retrieve Current User. |
| PATCH | api/v1/users/me | write | users | Update Current User. |
| GET | api/v1/users/me/oauth_grants | read | users | List OAuth Grants. |
| POST | api/v1/users/me/oauth_grants | write | users | Authorize an App. |
| GET | api/v1/users/me/passkeys | read | users | List. |
| POST | api/v1/users/me/passkeys | write | users | Register. |
| POST | api/v1/users/me/passkeys/challenge | write | users | Create Challenge. |
| DELETE | api/v1/users/me/passkeys/{id} | write | users | Delete. |
| GET | api/v1/users/me/preferences | read | users | Retrieve. |
| PATCH | api/v1/users/me/preferences | write | users | Update. |
| PATCH | api/v1/users/me/preferences/notifications | write | users | Set. |
| GET | api/v1/users/me/preferences/notifications/experiences | read | users | List Experiences. |
| GET | api/v1/users/me/preferences/notifications/topics | read | users | List Topics. |
| GET | api/v1/users/{id} | read | users | Retrieve User. |
| PATCH | api/v1/users/{id} | write | users | Update User. |
| GET | api/v1/users/{id}/access/{id} | read | users | Check User Access. |
| GET | api/v1/users/{id}/fees | read | users | Retrieve User Fees. |
| GET | api/v1/users/{id}/recommend_actions | read | users | List Recommended Actions. |
| GET | api/v1/variants | read | variants | List Variants. |
| POST | api/v1/variants | write | variants | Create Variant. |
| DELETE | api/v1/variants/{id} | write | variants | Delete Variant. |
| GET | api/v1/variants/{id} | read | variants | Retrieve Variant. |
| PATCH | api/v1/variants/{id} | write | variants | Update Variant. |
| POST | api/v1/variants/{id}/calculate_tax | write | variants | Calculate Tax. |
| GET | api/v1/verifications | read | verifications | List Verifications. |
| POST | api/v1/verifications | write | verifications | Create Verification. |
| GET | api/v1/verifications/{id} | read | verifications | Retrieve Verification. |
| PATCH | api/v1/verifications/{id} | write | verifications | Update Verification. |
| POST | api/v1/verifications/{id}/generate_document_url | write | verifications | Generate Verification Document URL. |
| GET | api/v1/waitlist_entries | read | waitlist entries | List Waitlist Entries. |
| POST | api/v1/waitlist_entries | write | waitlist entries | Create Waitlist Entry. |
| POST | api/v1/waitlist_entries/approve_all | write | waitlist entries | Approve All Waitlist Entries. |
| GET | api/v1/waitlist_entries/{id} | read | waitlist entries | Retrieve Waitlist Entry. |
| POST | api/v1/waitlist_entries/{id}/approve | write | waitlist entries | Approve Waitlist Entry. |
| POST | api/v1/waitlist_entries/{id}/cancel | write | waitlist entries | Cancel Waitlist Entry. |
| POST | api/v1/waitlist_entries/{id}/deny | write | waitlist entries | Deny Waitlist Entry. |
| GET | api/v1/webhooks | write | webhooks | List Webhooks. Kept out of read: returns each webhook’s signing secret. |
| POST | api/v1/webhooks | write | webhooks | Create Webhook. |
| DELETE | api/v1/webhooks/{id} | write | webhooks | Delete Webhook. |
| GET | api/v1/webhooks/{id} | write | webhooks | Retrieve Webhook. Kept out of read: returns the webhook’s signing secret. |
| PATCH | api/v1/webhooks/{id} | write | webhooks | Update Webhook. |
| GET | api/v1/webhooks/{id}/deliveries | read | webhooks | List Deliveries. |
| POST | api/v1/webhooks/{id}/deliveries/{id}/replay | write | webhooks | Replay Delivery. |
| POST | api/v1/webhooks/{id}/replay | write | webhooks | Replay Deliveries in a Range. |
| POST | api/v1/webhooks/{id}/test | write | webhooks | Send Test Event. |
