# Zernio access policy

An access policy limits which endpoints Zernio connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/zernio#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Zernio: its 453 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create zernio --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v1/account-groups"},
    {"method": "GET", "path": "v1/accounts/{id}/facebook-albums"},
    {"method": "GET", "path": "v1/accounts/{id}/facebook-blocked-users"},
    {"method": "GET", "path": "v1/accounts/{id}/facebook-page-info"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram-ice-breakers"},
    {"method": "GET", "path": "v1/accounts/{id}/messenger-get-started"},
    {"method": "GET", "path": "v1/accounts/{id}/messenger-greeting"},
    {"method": "GET", "path": "v1/accounts/{id}/messenger-ice-breakers"},
    {"method": "GET", "path": "v1/accounts/{id}/messenger-menu"},
    {"method": "GET", "path": "v1/accounts/{id}/telegram-commands"},
    {"method": "GET", "path": "v1/accounts"},
    {"method": "GET", "path": "v1/accounts/follower-stats"},
    {"method": "GET", "path": "v1/accounts/health"},
    {"method": "GET", "path": "v1/accounts/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/bluesky-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/business-partners"},
    {"method": "GET", "path": "v1/accounts/{id}/chargebee-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/follow-status/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/gohighlevel-audiences"},
    {"method": "GET", "path": "v1/accounts/{id}/gohighlevel-funnel-tracking"},
    {"method": "GET", "path": "v1/accounts/{id}/gohighlevel-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/health"},
    {"method": "GET", "path": "v1/accounts/{id}/hubspot-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/hubspot-settings/contact-properties"},
    {"method": "GET", "path": "v1/accounts/{id}/paddle-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/posts"},
    {"method": "GET", "path": "v1/accounts/{id}/salesforce-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/slack-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/store-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/stripe-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/tiktok/commercial-music"},
    {"method": "GET", "path": "v1/accounts/{id}/tiktok/creator-info"},
    {"method": "GET", "path": "v1/accounts/{id}/tiktok/locations"},
    {"method": "GET", "path": "v1/accounts/{id}/whop-settings"},
    {"method": "GET", "path": "v1/accounts/{id}/custom-conversions"},
    {"method": "GET", "path": "v1/ads"},
    {"method": "GET", "path": "v1/ads/**"},
    {"method": "GET", "path": "v1/accounts/{id}/facebook-post-reactions"},
    {"method": "GET", "path": "v1/accounts/{id}/facebook-tagged-posts"},
    {"method": "GET", "path": "v1/accounts/{id}/facebook-visitor-posts"},
    {"method": "GET", "path": "v1/accounts/{id}/linkedin-aggregate-analytics"},
    {"method": "GET", "path": "v1/accounts/{id}/linkedin-post-analytics"},
    {"method": "GET", "path": "v1/accounts/{id}/linkedin-post-reactions"},
    {"method": "GET", "path": "v1/analytics"},
    {"method": "GET", "path": "v1/analytics/authenticity"},
    {"method": "GET", "path": "v1/analytics/best-time"},
    {"method": "GET", "path": "v1/analytics/content-decay"},
    {"method": "GET", "path": "v1/analytics/daily-metrics"},
    {"method": "GET", "path": "v1/analytics/dashboard"},
    {"method": "GET", "path": "v1/analytics/delta"},
    {"method": "GET", "path": "v1/analytics/facebook/demographics"},
    {"method": "GET", "path": "v1/analytics/facebook/page-insights"},
    {"method": "GET", "path": "v1/analytics/facebook/post-earnings"},
    {"method": "GET", "path": "v1/analytics/googleanalytics/metadata"},
    {"method": "GET", "path": "v1/analytics/googlebusiness/performance"},
    {"method": "GET", "path": "v1/analytics/googlebusiness/search-keywords"},
    {"method": "GET", "path": "v1/analytics/googlesearchconsole/sitemaps"},
    {"method": "GET", "path": "v1/analytics/instagram/account-insights"},
    {"method": "GET", "path": "v1/analytics/instagram/demographics"},
    {"method": "GET", "path": "v1/analytics/instagram/follower-history"},
    {"method": "GET", "path": "v1/analytics/instagram/online-followers"},
    {"method": "GET", "path": "v1/analytics/linkedin/demographics"},
    {"method": "GET", "path": "v1/analytics/linkedin/org-aggregate-analytics"},
    {"method": "GET", "path": "v1/analytics/pinterest/account-insights"},
    {"method": "GET", "path": "v1/analytics/post-timeline"},
    {"method": "GET", "path": "v1/analytics/posting-frequency"},
    {"method": "GET", "path": "v1/analytics/samples"},
    {"method": "GET", "path": "v1/analytics/tiktok/account-insights"},
    {"method": "GET", "path": "v1/analytics/tiktok/demographics"},
    {"method": "GET", "path": "v1/analytics/tracking"},
    {"method": "GET", "path": "v1/analytics/tracking/{id}"},
    {"method": "GET", "path": "v1/analytics/youtube/channel-insights"},
    {"method": "GET", "path": "v1/analytics/youtube/daily-views"},
    {"method": "GET", "path": "v1/analytics/youtube/demographics"},
    {"method": "GET", "path": "v1/analytics/youtube/video-retention"},
    {"method": "GET", "path": "v1/posts/{id}/authenticity"},
    {"method": "GET", "path": "v1/auth/verify"},
    {"method": "GET", "path": "v1/automations"},
    {"method": "GET", "path": "v1/automations/actions"},
    {"method": "GET", "path": "v1/automations/catalog"},
    {"method": "GET", "path": "v1/automations/controls"},
    {"method": "GET", "path": "v1/automations/templates"},
    {"method": "GET", "path": "v1/automations/templates/shared/{id}"},
    {"method": "GET", "path": "v1/automations/templates/zernio/{id}"},
    {"method": "GET", "path": "v1/automations/templates/{id}"},
    {"method": "GET", "path": "v1/automations/{id}"},
    {"method": "GET", "path": "v1/automations/{id}/approvals"},
    {"method": "GET", "path": "v1/automations/{id}/approvals/{id}"},
    {"method": "GET", "path": "v1/automations/{id}/checks"},
    {"method": "GET", "path": "v1/automations/{id}/runs"},
    {"method": "GET", "path": "v1/automations/{id}/runs/{id}"},
    {"method": "GET", "path": "v1/automations/{id}/test/sample"},
    {"method": "GET", "path": "v1/accounts/{id}/blogs"},
    {"method": "GET", "path": "v1/accounts/{id}/blogs/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/blogs/{id}/articles"},
    {"method": "GET", "path": "v1/accounts/{id}/blogs/{id}/articles/{id}"},
    {"method": "GET", "path": "v1/branded-calling/call-reasons"},
    {"method": "GET", "path": "v1/branded-calling/enterprises"},
    {"method": "GET", "path": "v1/branded-calling/enterprises/{id}"},
    {"method": "GET", "path": "v1/branded-calling/identities"},
    {"method": "GET", "path": "v1/branded-calling/identities/{id}"},
    {"method": "GET", "path": "v1/branded-calling/identities/{id}/numbers"},
    {"method": "GET", "path": "v1/broadcasts"},
    {"method": "GET", "path": "v1/broadcasts/{id}"},
    {"method": "GET", "path": "v1/broadcasts/{id}/recipients"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/allowlist"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/budget"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/business-information"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/connectors"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/connectors/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/connectors/{id}/logs"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/connectors/{id}/tools"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/connectors/{id}/tools/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/evals"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/events/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/faqs"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/faqs/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/files"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/files/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/settings"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/skills"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/skills/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/ui-skills"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/ui-skills/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/websites"},
    {"method": "GET", "path": "v1/accounts/{id}/business-agent/websites/{id}"},
    {"method": "GET", "path": "v1/calendar/calendars"},
    {"method": "GET", "path": "v1/calendar/events"},
    {"method": "GET", "path": "v1/calendar/events/{id}"},
    {"method": "GET", "path": "v1/calendar/events/{id}/instances"},
    {"method": "GET", "path": "v1/calls"},
    {"method": "GET", "path": "v1/calls/{id}"},
    {"method": "GET", "path": "v1/calls/{id}/recording"},
    {"method": "GET", "path": "v1/changelog"},
    {"method": "GET", "path": "v1/comment-automations"},
    {"method": "GET", "path": "v1/comment-automations/{id}"},
    {"method": "GET", "path": "v1/comment-automations/{id}/logs"},
    {"method": "GET", "path": "v1/inbox/comments"},
    {"method": "GET", "path": "v1/inbox/comments/{id}"},
    {"method": "GET", "path": "v1/commerce/catalog-syncs"},
    {"method": "GET", "path": "v1/commerce/catalog-syncs/{id}"},
    {"method": "GET", "path": "v1/commerce/channels"},
    {"method": "GET", "path": "v1/commerce/collections"},
    {"method": "GET", "path": "v1/commerce/collections/{id}"},
    {"method": "GET", "path": "v1/commerce/collections/{id}/metafields"},
    {"method": "GET", "path": "v1/commerce/customers"},
    {"method": "GET", "path": "v1/commerce/customers/{id}"},
    {"method": "GET", "path": "v1/commerce/discounts"},
    {"method": "GET", "path": "v1/commerce/discounts/{id}"},
    {"method": "GET", "path": "v1/commerce/draft-orders/{id}"},
    {"method": "GET", "path": "v1/commerce/inventory"},
    {"method": "GET", "path": "v1/commerce/locations"},
    {"method": "GET", "path": "v1/commerce/markets"},
    {"method": "GET", "path": "v1/commerce/menus"},
    {"method": "GET", "path": "v1/commerce/menus/{id}"},
    {"method": "GET", "path": "v1/commerce/metaobject-definitions"},
    {"method": "GET", "path": "v1/commerce/metaobjects"},
    {"method": "GET", "path": "v1/commerce/metaobjects/{id}"},
    {"method": "GET", "path": "v1/commerce/orders"},
    {"method": "GET", "path": "v1/commerce/orders/{id}"},
    {"method": "GET", "path": "v1/commerce/pages"},
    {"method": "GET", "path": "v1/commerce/pages/{id}"},
    {"method": "GET", "path": "v1/commerce/price-lists"},
    {"method": "GET", "path": "v1/commerce/products"},
    {"method": "GET", "path": "v1/commerce/products/{id}"},
    {"method": "GET", "path": "v1/commerce/products/{id}/metafields"},
    {"method": "GET", "path": "v1/commerce/redirects"},
    {"method": "GET", "path": "v1/commerce/store"},
    {"method": "GET", "path": "v1/accounts/{id}/facebook-page"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-categories"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-locations"},
    {"method": "GET", "path": "v1/accounts/{id}/linkedin-organizations"},
    {"method": "GET", "path": "v1/accounts/{id}/pinterest-boards"},
    {"method": "GET", "path": "v1/accounts/{id}/reddit-flairs"},
    {"method": "GET", "path": "v1/accounts/{id}/reddit-subreddits"},
    {"method": "GET", "path": "v1/accounts/{id}/reddit-subreddits/{id}/rules"},
    {"method": "GET", "path": "v1/accounts/{id}/youtube-captions"},
    {"method": "GET", "path": "v1/accounts/{id}/youtube-playlists"},
    {"method": "GET", "path": "v1/org-connections"},
    {"method": "GET", "path": "v1/org-connections/{id}"},
    {"method": "GET", "path": "v1/org-connections/{id}/users"},
    {"method": "GET", "path": "v1/me/connected-apps"},
    {"method": "GET", "path": "v1/contacts"},
    {"method": "GET", "path": "v1/contacts/autocomplete"},
    {"method": "GET", "path": "v1/contacts/groups"},
    {"method": "GET", "path": "v1/contacts/{id}"},
    {"method": "GET", "path": "v1/contacts/{id}/channels"},
    {"method": "GET", "path": "v1/content-retention"},
    {"method": "GET", "path": "v1/conversion-audit"},
    {"method": "GET", "path": "v1/conversion-audit/latest"},
    {"method": "GET", "path": "v1/conversion-audit/meta-audit"},
    {"method": "GET", "path": "v1/conversion-audit/monitors"},
    {"method": "GET", "path": "v1/accounts/{id}/conversion-destinations"},
    {"method": "GET", "path": "v1/accounts/{id}/conversion-destinations/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/conversion-destinations/{id}/associations"},
    {"method": "GET", "path": "v1/accounts/{id}/conversion-destinations/{id}/metrics"},
    {"method": "GET", "path": "v1/events"},
    {"method": "GET", "path": "v1/events/accuracy"},
    {"method": "GET", "path": "v1/events/destinations"},
    {"method": "GET", "path": "v1/events/forwarding-rules"},
    {"method": "GET", "path": "v1/events/ltv"},
    {"method": "GET", "path": "v1/events/names"},
    {"method": "GET", "path": "v1/events/overview"},
    {"method": "GET", "path": "v1/events/overview/daily"},
    {"method": "GET", "path": "v1/events/paths"},
    {"method": "GET", "path": "v1/events/survey"},
    {"method": "GET", "path": "v1/events/{id}"},
    {"method": "GET", "path": "v1/creator-campaigns"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/ad-results"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/drafts"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/drafts/{id}"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/ledger"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/orders"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/participants"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/participants/{id}"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/payables"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/payout-batches"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/report"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/samples"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/submissions"},
    {"method": "GET", "path": "v1/creator-campaigns/{id}/submissions/{id}"},
    {"method": "GET", "path": "v1/crm/{id}/contacts/search"},
    {"method": "GET", "path": "v1/crm/{id}/contacts/{id}"},
    {"method": "GET", "path": "v1/crm/{id}/deals"},
    {"method": "GET", "path": "v1/crm/{id}/deals/{id}"},
    {"method": "GET", "path": "v1/crm/{id}/owners"},
    {"method": "GET", "path": "v1/custom-fields"},
    {"method": "GET", "path": "v1/accounts/{id}/discord-channels"},
    {"method": "GET", "path": "v1/accounts/{id}/discord-settings"},
    {"method": "GET", "path": "v1/discord/channels/{id}/pins"},
    {"method": "GET", "path": "v1/discord/guilds/{id}/events"},
    {"method": "GET", "path": "v1/discord/guilds/{id}/events/{id}"},
    {"method": "GET", "path": "v1/discord/guilds/{id}/members"},
    {"method": "GET", "path": "v1/discord/guilds/{id}/members/search"},
    {"method": "GET", "path": "v1/discord/guilds/{id}/members/{id}"},
    {"method": "GET", "path": "v1/discord/guilds/{id}/roles"},
    {"method": "GET", "path": "v1/email/attachments/{id}"},
    {"method": "GET", "path": "v1/email/drafts"},
    {"method": "GET", "path": "v1/email/drafts/{id}"},
    {"method": "GET", "path": "v1/email/folders"},
    {"method": "GET", "path": "v1/email/labels"},
    {"method": "GET", "path": "v1/email/messages"},
    {"method": "GET", "path": "v1/email/messages/scheduled"},
    {"method": "GET", "path": "v1/email/messages/scheduled/{id}"},
    {"method": "GET", "path": "v1/email/messages/{id}"},
    {"method": "GET", "path": "v1/email/send-as"},
    {"method": "GET", "path": "v1/email/shared-mailboxes"},
    {"method": "GET", "path": "v1/email/signatures"},
    {"method": "GET", "path": "v1/email/signatures/{id}"},
    {"method": "GET", "path": "v1/email/threads"},
    {"method": "GET", "path": "v1/email/threads/{id}"},
    {"method": "GET", "path": "v1/files"},
    {"method": "GET", "path": "v1/files/{id}"},
    {"method": "GET", "path": "v1/files/{id}/download"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-attribute-metadata"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-attributes"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-food-menus"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-location-details"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-media"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-place-actions"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-reviews"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-reviews/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-services"},
    {"method": "GET", "path": "v1/accounts/{id}/gmb-verifications"},
    {"method": "GET", "path": "v1/imessage/audience"},
    {"method": "GET", "path": "v1/imessage/groups/{id}"},
    {"method": "GET", "path": "v1/imessage/sandbox/contacts"},
    {"method": "GET", "path": "v1/imessage/senders"},
    {"method": "GET", "path": "v1/imessage/senders/available-numbers"},
    {"method": "GET", "path": "v1/imessage/senders/order"},
    {"method": "GET", "path": "v1/imessage/senders/{id}"},
    {"method": "GET", "path": "v1/analytics/inbox/conversations"},
    {"method": "GET", "path": "v1/analytics/inbox/conversations/{id}"},
    {"method": "GET", "path": "v1/analytics/inbox/heatmap"},
    {"method": "GET", "path": "v1/analytics/inbox/response-time"},
    {"method": "GET", "path": "v1/analytics/inbox/source-breakdown"},
    {"method": "GET", "path": "v1/analytics/inbox/top-accounts"},
    {"method": "GET", "path": "v1/analytics/inbox/volume"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/audio"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/audio/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/business-discovery"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/hashtag-search"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/live-media"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/media/{id}/collaborators"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/mentions/comments/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/mentions/media/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/publishing-limit"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/stories"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/stories/{id}/insights"},
    {"method": "GET", "path": "v1/accounts/{id}/instagram/tags"},
    {"method": "GET", "path": "v1/ledger/balances"},
    {"method": "GET", "path": "v1/ledger/entries"},
    {"method": "GET", "path": "v1/accounts/{id}/linkedin-mentions"},
    {"method": "GET", "path": "v1/logs"},
    {"method": "GET", "path": "v1/inbox/mentions"},
    {"method": "GET", "path": "v1/inbox/conversations"},
    {"method": "GET", "path": "v1/inbox/conversations/search"},
    {"method": "GET", "path": "v1/inbox/conversations/{id}"},
    {"method": "GET", "path": "v1/inbox/conversations/{id}/labels"},
    {"method": "GET", "path": "v1/inbox/conversations/{id}/messages"},
    {"method": "GET", "path": "v1/inbox/conversations/{id}/messages/{id}/attachments/{id}"},
    {"method": "GET", "path": "v1/inbox/conversations/{id}/messenger-contact"},
    {"method": "GET", "path": "v1/inbox/labels"},
    {"method": "GET", "path": "v1/inbox/unread-count"},
    {"method": "GET", "path": "v1/metrics/accounts"},
    {"method": "GET", "path": "v1/metrics/ad-accounts"},
    {"method": "GET", "path": "v1/metrics/ad-sets"},
    {"method": "GET", "path": "v1/metrics/ads"},
    {"method": "GET", "path": "v1/metrics/campaigns"},
    {"method": "GET", "path": "v1/metrics/catalog"},
    {"method": "GET", "path": "v1/metrics/inbox"},
    {"method": "GET", "path": "v1/metrics/insights"},
    {"method": "GET", "path": "v1/metrics/posts"},
    {"method": "GET", "path": "v1/phone-numbers"},
    {"method": "GET", "path": "v1/phone-numbers/availability"},
    {"method": "GET", "path": "v1/phone-numbers/available"},
    {"method": "GET", "path": "v1/phone-numbers/claims/{id}"},
    {"method": "GET", "path": "v1/phone-numbers/countries"},
    {"method": "GET", "path": "v1/phone-numbers/kyc"},
    {"method": "GET", "path": "v1/phone-numbers/kyc/document/{id}"},
    {"method": "GET", "path": "v1/phone-numbers/port-in"},
    {"method": "GET", "path": "v1/phone-numbers/port-in/claims/{id}"},
    {"method": "GET", "path": "v1/phone-numbers/port-in/requirements"},
    {"method": "GET", "path": "v1/phone-numbers/port-in/{id}/requirements"},
    {"method": "GET", "path": "v1/phone-numbers/stock-watches"},
    {"method": "GET", "path": "v1/phone-numbers/{id}"},
    {"method": "GET", "path": "v1/phone-numbers/{id}/remediate"},
    {"method": "GET", "path": "v1/posts"},
    {"method": "GET", "path": "v1/posts/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/products"},
    {"method": "GET", "path": "v1/accounts/{id}/products/{id}"},
    {"method": "GET", "path": "v1/profiles"},
    {"method": "GET", "path": "v1/profiles/{id}"},
    {"method": "GET", "path": "v1/profiles/{id}/limits"},
    {"method": "GET", "path": "v1/queue/next-slot"},
    {"method": "GET", "path": "v1/queue/preview"},
    {"method": "GET", "path": "v1/queue/slots"},
    {"method": "GET", "path": "v1/rcs/agents"},
    {"method": "GET", "path": "v1/rcs/agents/{id}"},
    {"method": "GET", "path": "v1/rcs/agents/{id}/test-devices"},
    {"method": "GET", "path": "v1/rcs/brands"},
    {"method": "GET", "path": "v1/rcs/capabilities"},
    {"method": "GET", "path": "v1/reddit/comments/{id}"},
    {"method": "GET", "path": "v1/reddit/feed"},
    {"method": "GET", "path": "v1/reddit/search"},
    {"method": "GET", "path": "v1/inbox/reviews"},
    {"method": "GET", "path": "v1/sequences"},
    {"method": "GET", "path": "v1/sequences/{id}"},
    {"method": "GET", "path": "v1/sequences/{id}/enrollments"},
    {"method": "GET", "path": "v1/accounts/{id}/slack-members"},
    {"method": "GET", "path": "v1/sms/lookup"},
    {"method": "GET", "path": "v1/sms/opt-outs"},
    {"method": "GET", "path": "v1/sms/registrations"},
    {"method": "GET", "path": "v1/sms/registrations/{id}"},
    {"method": "GET", "path": "v1/sms/sender-ids"},
    {"method": "GET", "path": "v1/support/runs"},
    {"method": "GET", "path": "v1/support/runs/{id}"},
    {"method": "GET", "path": "v1/tracking-links"},
    {"method": "GET", "path": "v1/tracking-links/{id}"},
    {"method": "GET", "path": "v1/tracking-links/{id}/stats"},
    {"method": "GET", "path": "v1/accounts/{id}/tracking-tags"},
    {"method": "GET", "path": "v1/accounts/{id}/tracking-tags/{id}"},
    {"method": "GET", "path": "v1/accounts/{id}/tracking-tags/{id}/diagnostics"},
    {"method": "GET", "path": "v1/accounts/{id}/tracking-tags/{id}/events"},
    {"method": "GET", "path": "v1/accounts/{id}/tracking-tags/{id}/install"},
    {"method": "GET", "path": "v1/accounts/{id}/tracking-tags/{id}/partners"},
    {"method": "GET", "path": "v1/accounts/{id}/tracking-tags/{id}/shared-accounts"},
    {"method": "GET", "path": "v1/accounts/{id}/tracking-tags/{id}/stats"},
    {"method": "GET", "path": "v1/accounts/{id}/tracking-tags/{id}/users"},
    {"method": "GET", "path": "v1/balance"},
    {"method": "GET", "path": "v1/balance/auto-recharge"},
    {"method": "GET", "path": "v1/balance/top-ups"},
    {"method": "GET", "path": "v1/balance/top-ups/{id}/invoice"},
    {"method": "GET", "path": "v1/balance/top-ups/{id}/receipt"},
    {"method": "GET", "path": "v1/balance/top-ups/{id}/statement"},
    {"method": "GET", "path": "v1/payees"},
    {"method": "GET", "path": "v1/payout-batches/{id}"},
    {"method": "GET", "path": "v1/transfers"},
    {"method": "GET", "path": "v1/transfers/{id}"},
    {"method": "GET", "path": "v1/twitter/search"},
    {"method": "GET", "path": "v1/twitter/tweet"},
    {"method": "GET", "path": "v1/billing"},
    {"method": "GET", "path": "v1/billing/x-pricing"},
    {"method": "GET", "path": "v1/usage"},
    {"method": "GET", "path": "v1/usage-stats"},
    {"method": "GET", "path": "v1/usage/calls"},
    {"method": "GET", "path": "v1/usage/sms"},
    {"method": "GET", "path": "v1/users"},
    {"method": "GET", "path": "v1/users/me"},
    {"method": "GET", "path": "v1/users/{id}"},
    {"method": "GET", "path": "v1/tools/validate/subreddit"},
    {"method": "GET", "path": "v1/verify/verifications/{id}"},
    {"method": "GET", "path": "v1/phone-numbers/sip-trunks"},
    {"method": "GET", "path": "v1/phone-numbers/sip-trunks/{id}"},
    {"method": "GET", "path": "v1/voice/calls"},
    {"method": "GET", "path": "v1/voice/calls/estimate"},
    {"method": "GET", "path": "v1/voice/calls/{id}"},
    {"method": "GET", "path": "v1/voice/calls/{id}/recording"},
    {"method": "GET", "path": "v1/webhooks/logs"},
    {"method": "GET", "path": "v1/whatsapp/account-events"},
    {"method": "GET", "path": "v1/whatsapp/block-users"},
    {"method": "GET", "path": "v1/whatsapp/block-users/status"},
    {"method": "GET", "path": "v1/whatsapp/business-profile"},
    {"method": "GET", "path": "v1/whatsapp/business-profile/display-name"},
    {"method": "GET", "path": "v1/whatsapp/business-profile/username"},
    {"method": "GET", "path": "v1/whatsapp/business-profile/username/suggestions"},
    {"method": "GET", "path": "v1/whatsapp/catalogs"},
    {"method": "GET", "path": "v1/whatsapp/commerce-settings"},
    {"method": "GET", "path": "v1/whatsapp/conversational-automation"},
    {"method": "GET", "path": "v1/whatsapp/conversions"},
    {"method": "GET", "path": "v1/whatsapp/dataset"},
    {"method": "GET", "path": "v1/whatsapp/media/{id}"},
    {"method": "GET", "path": "v1/whatsapp/templates"},
    {"method": "GET", "path": "v1/whatsapp/templates/id/{id}"},
    {"method": "GET", "path": "v1/whatsapp/templates/{id}"},
    {"method": "GET", "path": "v1/whatsapp/wa-groups"},
    {"method": "GET", "path": "v1/whatsapp/wa-groups/{id}"},
    {"method": "GET", "path": "v1/whatsapp/wa-groups/{id}/join-requests"},
    {"method": "GET", "path": "v1/phone-numbers/{id}/whatsapp/calling"},
    {"method": "GET", "path": "v1/whatsapp/call-permissions"},
    {"method": "GET", "path": "v1/whatsapp/calling"},
    {"method": "GET", "path": "v1/whatsapp/calls"},
    {"method": "GET", "path": "v1/whatsapp/calls/estimate"},
    {"method": "GET", "path": "v1/whatsapp/calls/{id}"},
    {"method": "GET", "path": "v1/whatsapp/calls/{id}/recording"},
    {"method": "GET", "path": "v1/whatsapp/flow-responses"},
    {"method": "GET", "path": "v1/whatsapp/flows"},
    {"method": "GET", "path": "v1/whatsapp/flows/encryption-key"},
    {"method": "GET", "path": "v1/whatsapp/flows/{id}"},
    {"method": "GET", "path": "v1/whatsapp/flows/{id}/json"},
    {"method": "GET", "path": "v1/whatsapp/flows/{id}/preview"},
    {"method": "GET", "path": "v1/whatsapp/flows/{id}/versions"},
    {"method": "GET", "path": "v1/whatsapp/number-info"},
    {"method": "GET", "path": "v1/whatsapp/phone-numbers"},
    {"method": "GET", "path": "v1/whatsapp/phone-numbers/availability"},
    {"method": "GET", "path": "v1/whatsapp/phone-numbers/available"},
    {"method": "GET", "path": "v1/whatsapp/phone-numbers/countries"},
    {"method": "GET", "path": "v1/whatsapp/phone-numbers/kyc"},
    {"method": "GET", "path": "v1/whatsapp/phone-numbers/{id}"},
    {"method": "GET", "path": "v1/whatsapp/phone-numbers/{id}/remediate"},
    {"method": "GET", "path": "v1/whatsapp/pricing-analytics"},
    {"method": "GET", "path": "v1/whatsapp/sandbox/sessions"},
    {"method": "GET", "path": "v1/whatsapp/template-library"},
    {"method": "GET", "path": "v1/workflows"},
    {"method": "GET", "path": "v1/workflows/{id}"},
    {"method": "GET", "path": "v1/workflows/{id}/executions"},
    {"method": "GET", "path": "v1/workflows/{id}/executions/{id}/events"},
    {"method": "GET", "path": "v1/workflows/{id}/versions"},
    {"method": "GET", "path": "v1/workflows/{id}/versions/{id}"},
    {"method": "GET", "path": "v1/workspaces"},
    {"method": "GET", "path": "v1/workspaces/{id}"}
  ],
  "deny": []
}
```

## Endpoints

The Zernio endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v1/account-groups | read | account groups | List groups. |
| POST | v1/account-groups | write | account groups | Create group. |
| DELETE | v1/account-groups/{id} | write | account groups | Delete group. |
| PUT | v1/account-groups/{id} | write | account groups | Update group. |
| GET | v1/accounts/{id}/facebook-albums | read | account settings | List a Facebook Page’s photo albums. |
| DELETE | v1/accounts/{id}/facebook-blocked-users | write | account settings | Unblock a person on a Facebook Page. |
| GET | v1/accounts/{id}/facebook-blocked-users | read | account settings | List the people blocked on a Facebook Page. |
| POST | v1/accounts/{id}/facebook-blocked-users | write | account settings | Block a person on a Facebook Page. |
| GET | v1/accounts/{id}/facebook-page-info | read | account settings | Get a Facebook Page’s public info. |
| PATCH | v1/accounts/{id}/facebook-page-info | write | account settings | Update a Facebook Page’s public info. |
| DELETE | v1/accounts/{id}/instagram-ice-breakers | write | account settings | Delete IG ice breakers. |
| GET | v1/accounts/{id}/instagram-ice-breakers | read | account settings | Get IG ice breakers. |
| PUT | v1/accounts/{id}/instagram-ice-breakers | write | account settings | Set IG ice breakers. |
| DELETE | v1/accounts/{id}/messenger-get-started | write | account settings | Delete FB Get Started button. |
| GET | v1/accounts/{id}/messenger-get-started | read | account settings | Get FB Get Started button. |
| PUT | v1/accounts/{id}/messenger-get-started | write | account settings | Set FB Get Started button. |
| DELETE | v1/accounts/{id}/messenger-greeting | write | account settings | Delete FB greeting text. |
| GET | v1/accounts/{id}/messenger-greeting | read | account settings | Get FB greeting text. |
| PUT | v1/accounts/{id}/messenger-greeting | write | account settings | Set FB greeting text. |
| DELETE | v1/accounts/{id}/messenger-ice-breakers | write | account settings | Delete FB ice breakers. |
| GET | v1/accounts/{id}/messenger-ice-breakers | read | account settings | Get FB ice breakers. |
| PUT | v1/accounts/{id}/messenger-ice-breakers | write | account settings | Set FB ice breakers. |
| DELETE | v1/accounts/{id}/messenger-menu | write | account settings | Delete persistent menu. |
| GET | v1/accounts/{id}/messenger-menu | read | account settings | Get persistent menu. |
| PUT | v1/accounts/{id}/messenger-menu | write | account settings | Set persistent menu. |
| DELETE | v1/accounts/{id}/telegram-commands | write | account settings | Delete TG bot commands. |
| GET | v1/accounts/{id}/telegram-commands | read | account settings | Get TG bot commands. |
| PUT | v1/accounts/{id}/telegram-commands | write | account settings | Set TG bot commands. |
| GET | v1/accounts/{id}/wechat-server-config | write | account settings | Get WeChat server config. Kept out of read: returns the WeChat server’s token and EncodingAESKey. |
| GET | v1/accounts | read | accounts | List accounts. |
| GET | v1/accounts/follower-stats | read | accounts | Get follower stats. |
| GET | v1/accounts/health | read | accounts | Check accounts health. |
| DELETE | v1/accounts/{id} | write | accounts | Disconnect account. |
| GET | v1/accounts/{id} | read | accounts | Get account. |
| PATCH | v1/accounts/{id} | write | accounts | Move account to another profile. |
| PUT | v1/accounts/{id} | write | accounts | Update account. |
| GET | v1/accounts/{id}/bluesky-settings | read | accounts | Get Bluesky account settings. |
| PATCH | v1/accounts/{id}/bluesky-settings | write | accounts | Update Bluesky account settings. |
| DELETE | v1/accounts/{id}/business-partners | write | accounts | Revoke a partner business from the Page. |
| GET | v1/accounts/{id}/business-partners | read | accounts | List partner businesses of the Page. |
| POST | v1/accounts/{id}/business-partners | write | accounts | Share the Page with a partner business. |
| GET | v1/accounts/{id}/chargebee-settings | read | accounts | Get Chargebee sales settings. |
| PATCH | v1/accounts/{id}/chargebee-settings | write | accounts | Update Chargebee sales settings. |
| GET | v1/accounts/{id}/follow-status/{id} | read | accounts | Check whether an Instagram user follows the account. |
| GET | v1/accounts/{id}/gohighlevel-audiences | read | accounts | List HighLevel tag audience syncs. |
| POST | v1/accounts/{id}/gohighlevel-audiences | write | accounts | Sync a HighLevel tag to ad audiences. |
| DELETE | v1/accounts/{id}/gohighlevel-audiences/{id} | write | accounts | Stop a HighLevel tag audience sync. |
| GET | v1/accounts/{id}/gohighlevel-funnel-tracking | read | accounts | Get HighLevel funnel tracking. |
| POST | v1/accounts/{id}/gohighlevel-funnel-tracking/verify | write | accounts | Check the Zernio tag on a HighLevel funnel page. |
| GET | v1/accounts/{id}/gohighlevel-settings | read | accounts | Get HighLevel account settings. |
| PATCH | v1/accounts/{id}/gohighlevel-settings | write | accounts | Update HighLevel account settings. |
| POST | v1/accounts/{id}/gohighlevel-won-deals-backfill | write | accounts | Send past HighLevel won deals as conversions. |
| GET | v1/accounts/{id}/health | read | accounts | Check account health. |
| GET | v1/accounts/{id}/hubspot-settings | read | accounts | Get HubSpot account settings. |
| PATCH | v1/accounts/{id}/hubspot-settings | write | accounts | Update HubSpot account settings. |
| GET | v1/accounts/{id}/hubspot-settings/contact-properties | read | accounts | List HubSpot contact properties. |
| GET | v1/accounts/{id}/paddle-settings | read | accounts | Get Paddle sales settings. |
| PATCH | v1/accounts/{id}/paddle-settings | write | accounts | Update Paddle sales settings. |
| GET | v1/accounts/{id}/posts | read | accounts | List posts published on the platform. |
| GET | v1/accounts/{id}/salesforce-settings | read | accounts | Get Salesforce account settings. |
| PATCH | v1/accounts/{id}/salesforce-settings | write | accounts | Update Salesforce account settings. |
| GET | v1/accounts/{id}/slack-settings | read | accounts | Get Slack account settings. |
| PATCH | v1/accounts/{id}/slack-settings | write | accounts | Update Slack account settings. |
| GET | v1/accounts/{id}/store-settings | read | accounts | Get Shopify or WooCommerce store settings. |
| PATCH | v1/accounts/{id}/store-settings | write | accounts | Update Shopify or WooCommerce store settings. |
| GET | v1/accounts/{id}/stripe-settings | read | accounts | Get Stripe account settings. |
| PATCH | v1/accounts/{id}/stripe-settings | write | accounts | Update Stripe account settings. |
| GET | v1/accounts/{id}/tiktok/commercial-music | read | accounts | List trending commercial music. |
| GET | v1/accounts/{id}/tiktok/creator-info | read | accounts | Get TikTok creator info. |
| GET | v1/accounts/{id}/tiktok/locations | read | accounts | Search TikTok location tags. |
| GET | v1/accounts/{id}/whop-settings | read | accounts | Get Whop sales settings. |
| PATCH | v1/accounts/{id}/whop-settings | write | accounts | Update Whop sales settings. |
| GET | v1/accounts/{id}/custom-conversions | read | ad accounts | List custom conversions. |
| POST | v1/accounts/{id}/custom-conversions | write | ad accounts | Create custom conversion. |
| PATCH | v1/ads/accounts | write | ad accounts | Update ad account settings. |
| POST | v1/ads/accounts | write | ad accounts | Create ad account. |
| POST | v1/ads/accounts/billing | write | ad accounts | Set up ad account billing (monthly invoicing). |
| DELETE | v1/ads/accounts/callouts | write | ad accounts | Remove account callout. |
| POST | v1/ads/accounts/callouts | write | ad accounts | Add account callouts. |
| PUT | v1/ads/accounts/callouts | write | ad accounts | Update account callouts. |
| PATCH | v1/ads/accounts/manager-links | write | ad accounts | Accept, decline, cancel or end a manager link. |
| POST | v1/ads/accounts/manager-links | write | ad accounts | Invite a client account to a manager. |
| POST | v1/ads/accounts/negative-keyword-lists | write | ad accounts | Create a negative keyword list. |
| DELETE | v1/ads/accounts/negative-keyword-lists/{id} | write | ad accounts | Delete a negative keyword list. |
| PUT | v1/ads/accounts/negative-keyword-lists/{id} | write | ad accounts | Rename a negative keyword list. |
| PATCH | v1/ads/accounts/negative-keyword-lists/{id}/keywords | write | ad accounts | Add or remove negative list keywords. |
| PUT | v1/ads/accounts/negative-keyword-lists/{id}/keywords | write | ad accounts | Replace negative list keywords. |
| DELETE | v1/ads/accounts/sitelinks | write | ad accounts | Remove account sitelink. |
| POST | v1/ads/accounts/sitelinks | write | ad accounts | Add account sitelinks. |
| PUT | v1/ads/accounts/sitelinks | write | ad accounts | Update account sitelinks. |
| DELETE | v1/ads/accounts/structured-snippets | write | ad accounts | Remove account snippet. |
| POST | v1/ads/accounts/structured-snippets | write | ad accounts | Add account snippets. |
| PUT | v1/ads/accounts/structured-snippets | write | ad accounts | Update account snippets. |
| DELETE | v1/ads/accounts/user-invitations | write | ad accounts | Revoke a user access invitation. |
| POST | v1/ads/accounts/user-invitations | write | ad accounts | Invite a user to an ad account by email. |
| DELETE | v1/ads/accounts/user-invitations/pending-approvals | write | ad accounts | Withdraw an invitation awaiting multi-party approval. |
| DELETE | v1/ads/accounts/users | write | ad accounts | Remove a user from an ad account. |
| POST | v1/ads/accounts/users | write | ad accounts | Assign a user to an ad account. |
| POST | v1/ads/high-demand-periods | write | ad accounts | Schedule a budget increase. |
| POST | v1/ads/labels | write | ad accounts | Create a Google Ads label. |
| DELETE | v1/ads/labels/{id} | write | ad accounts | Remove a Google Ads label. |
| PATCH | v1/ads/labels/{id} | write | ad accounts | Update a Google Ads label. |
| DELETE | v1/ads/labels/{id}/assignments | write | ad accounts | Detach a Google Ads label. |
| POST | v1/ads/labels/{id}/assignments | write | ad accounts | Attach a Google Ads label. |
| DELETE | v1/ads/page-users | write | ad accounts | Remove a user from a Page. |
| POST | v1/ads/page-users | write | ad accounts | Assign a user to a Page. |
| POST | v1/ads/value-rule-sets | write | ad accounts | Create a value rule set. |
| DELETE | v1/ads/value-rule-sets/{id} | write | ad accounts | Delete a value rule set. |
| PUT | v1/ads/value-rule-sets/{id} | write | ad accounts | Replace a value rule set. |
| DELETE | v1/ads/{id}/comments/{id} | write | ad accounts | Delete an ad comment. |
| POST | v1/ads/{id}/comments/{id}/hide | write | ad accounts | Hide or unhide an ad comment. |
| POST | v1/ads/{id}/comments/{id}/reply | write | ad accounts | Reply to an ad comment. |
| POST | v1/ads/audiences | write | ad audiences | Create custom audience. |
| DELETE | v1/ads/audiences/{id} | write | ad audiences | Delete custom audience. |
| PUT | v1/ads/audiences/{id} | write | ad audiences | Update an audience. |
| POST | v1/ads/audiences/{id}/companies | write | ad audiences | Replace audience companies. |
| DELETE | v1/ads/audiences/{id}/users | write | ad audiences | Remove users from audience. |
| POST | v1/ads/audiences/{id}/users | write | ad audiences | Add users to audience. |
| POST | v1/ads/campaign-results | write | ad campaign results | Upload your results per campaign. |
| PUT | v1/ads/campaign-results/events | write | ad campaign results | Choose the events that count as campaign results. |
| DELETE | v1/ads/campaign-results/metrics/{id} | write | ad campaign results | Delete a formula. |
| PUT | v1/ads/campaign-results/metrics/{id} | write | ad campaign results | Name a result metric or define a formula. |
| PUT | v1/ads/campaign-results/profit | write | ad campaign results | Set your margin and cost per order. |
| PUT | v1/ads/campaign-results/tag-new-ads | write | ad campaign results | Turn Tag new ads on or off. |
| GET | v1/ads | read | ad campaigns | List ads. |
| POST | v1/ads/ad-sets | write | ad campaigns | Create a standalone ad group. |
| DELETE | v1/ads/ad-sets/{id} | write | ad campaigns | Delete an ad set. |
| PUT | v1/ads/ad-sets/{id} | write | ad campaigns | Update an ad set. |
| DELETE | v1/ads/ad-sets/{id}/assets | write | ad campaigns | Remove ad-group assets. |
| POST | v1/ads/ad-sets/{id}/assets | write | ad campaigns | Attach ad-group assets. |
| PUT | v1/ads/ad-sets/{id}/assets | write | ad campaigns | Update ad-group assets. |
| POST | v1/ads/ad-sets/{id}/duplicate | write | ad campaigns | Duplicate an ad set. |
| PUT | v1/ads/ad-sets/{id}/status | write | ad campaigns | Pause or resume a single ad set. |
| POST | v1/ads/alerts/{id}/dismiss | write | ad campaigns | Dismiss an ads alert. |
| POST | v1/ads/bid-strategies | write | ad campaigns | Create portfolio bid strategy. |
| PATCH | v1/ads/bid-strategies/{id} | write | ad campaigns | Update portfolio bid strategy. |
| POST | v1/ads/boost | write | ad campaigns | Boost post as ad. |
| POST | v1/ads/campaigns | write | ad campaigns | Create a standalone campaign. |
| POST | v1/ads/campaigns/bulk-status | write | ad campaigns | Pause or resume many campaigns. |
| DELETE | v1/ads/campaigns/{id} | write | ad campaigns | Delete a campaign. |
| PUT | v1/ads/campaigns/{id} | write | ad campaigns | Update a campaign. |
| PUT | v1/ads/campaigns/{id}/ad-schedule | write | ad campaigns | Replace a campaign’s ad schedule (dayparting). |
| POST | v1/ads/campaigns/{id}/asset-groups | write | ad campaigns | Create a Performance Max asset group. |
| DELETE | v1/ads/campaigns/{id}/asset-groups/{id} | write | ad campaigns | Remove a Performance Max asset group. |
| PATCH | v1/ads/campaigns/{id}/asset-groups/{id} | write | ad campaigns | Update a Performance Max asset group. |
| POST | v1/ads/campaigns/{id}/asset-groups/{id}/assets | write | ad campaigns | Link or unlink asset group assets. |
| PUT | v1/ads/campaigns/{id}/asset-groups/{id}/listing-group-filters | write | ad campaigns | Replace an asset group’s listing-group tree. |
| DELETE | v1/ads/campaigns/{id}/assets | write | ad campaigns | Remove campaign assets. |
| POST | v1/ads/campaigns/{id}/assets | write | ad campaigns | Attach campaign assets. |
| PUT | v1/ads/campaigns/{id}/assets | write | ad campaigns | Update campaign assets. |
| PATCH | v1/ads/campaigns/{id}/conversion-goals | write | ad campaigns | Update campaign conversion goals. |
| POST | v1/ads/campaigns/{id}/duplicate | write | ad campaigns | Duplicate a campaign. |
| PATCH | v1/ads/campaigns/{id}/negative-keyword-lists | write | ad campaigns | Attach or detach campaign negative lists. |
| PUT | v1/ads/campaigns/{id}/negative-keyword-lists | write | ad campaigns | Replace campaign negative lists. |
| PATCH | v1/ads/campaigns/{id}/negative-keywords | write | ad campaigns | Add or remove campaign-level negative keywords. |
| PUT | v1/ads/campaigns/{id}/negative-keywords | write | ad campaigns | Replace campaign-level negative keywords. |
| PUT | v1/ads/campaigns/{id}/status | write | ad campaigns | Pause or resume a campaign. |
| PUT | v1/ads/campaigns/{id}/targeting | write | ad campaigns | Edit a Google campaign’s device, location, excluded location, or language targeting. |
| POST | v1/ads/create | write | ad campaigns | Create standalone ad. |
| POST | v1/ads/keywords | write | ad campaigns | Add Search ad-group keywords. |
| DELETE | v1/ads/keywords/{id} | write | ad campaigns | Remove a Search keyword. |
| PATCH | v1/ads/keywords/{id} | write | ad campaigns | Update a Search keyword. |
| POST | v1/ads/recommendations/apply | write | ad campaigns | Apply Google Ads recommendations. |
| POST | v1/ads/recommendations/dismiss | write | ad campaigns | Dismiss Google Ads recommendations. |
| POST | v1/ads/shared-budgets | write | ad campaigns | Create a shared budget. |
| DELETE | v1/ads/{id} | write | ad campaigns | Cancel an ad. |
| PUT | v1/ads/{id} | write | ad campaigns | Update ad. |
| POST | v1/ads/{id}/duplicate | write | ad campaigns | Duplicate an ad. |
| PUT | v1/ads/{id}/status | write | ad campaigns | Pause or resume a single ad. |
| DELETE | v1/ads/changes/{id} | write | ad changes | Discard a staged ad change. |
| PATCH | v1/ads/changes/{id} | write | ad changes | Edit or refresh a staged ad change. |
| POST | v1/ads/changes/{id}/confirm | write | ad changes | Confirm a staged ad change. |
| POST | v1/ads/changes/{id}/restage | write | ad changes | Stage a failed ad change again. |
| POST | v1/ads/creatives | write | ad creatives | Create a standalone creative. |
| DELETE | v1/ads/creatives/{id} | write | ad creatives | Delete a creative. |
| PUT | v1/ads/creatives/{id} | write | ad creatives | Rename a creative. |
| POST | v1/ads/images | write | ad creatives | Upload an ad image from base64. |
| DELETE | v1/ads/partnership-ad-codes | write | ad creatives | Delete a partnership ad code. |
| POST | v1/ads/partnership-ad-codes | write | ad creatives | Create a partnership ad code. |
| DELETE | v1/ads/partnership-approved-creators | write | ad creatives | Remove an approved creator. |
| POST | v1/ads/partnership-approved-creators | write | ad creatives | Approve a creator. |
| POST | v1/ads/partnership-boost-access | write | ad creatives | Allow or stop a brand boosting a post. |
| POST | v1/ads/partnership-permissions | write | ad creatives | Set partnership permission. |
| POST | v1/ads/preview | write | ad creatives | Render pre-create ad previews. |
| POST | v1/ads/videos | write | ad creatives | Upload an ad video. |
| DELETE | v1/ads/videos/{id} | write | ad creatives | Delete an ad video. |
| POST | v1/ads/insights/reports | write | ad insights | Submit async insights report. |
| POST | v1/ads/keywords/historical-metrics | write | ad insights | Get historical keyword metrics. |
| POST | v1/ads/keywords/ideas | write | ad insights | Generate keyword ideas. |
| POST | v1/ads/rules | write | ad rules | Create an ad rule. |
| POST | v1/ads/rules/activity/{id}/undo | write | ad rules | Undo a change an ad rule made. |
| DELETE | v1/ads/rules/{id} | write | ad rules | Delete an ad rule. |
| PATCH | v1/ads/rules/{id} | write | ad rules | Update an ad rule. |
| POST | v1/ads/rules/{id}/preview | write | ad rules | Preview an ad rule. |
| POST | v1/ads/targeting/bid-pricing | write | ad targeting | Suggested bid and budget bounds. |
| POST | v1/ads/targeting/reach-estimate | write | ad targeting | Estimate audience reach. |
| POST | v1/ads/targeting/supply-forecast | write | ad targeting | Forecast ad delivery. |
| GET | `v1/ads/**` | read | ads | Every ads read: ad accounts, campaigns, ad sets, ads, creatives, audiences, insights, and the rest (130 endpoints). |
| GET | v1/accounts/{id}/facebook-post-reactions | read | analytics | Get Facebook post reactions. |
| GET | v1/accounts/{id}/facebook-tagged-posts | read | analytics | List the posts a Facebook Page is tagged in. |
| GET | v1/accounts/{id}/facebook-visitor-posts | read | analytics | List visitor posts on a Facebook Page. |
| GET | v1/accounts/{id}/linkedin-aggregate-analytics | read | analytics | Get LinkedIn aggregate stats. |
| GET | v1/accounts/{id}/linkedin-post-analytics | read | analytics | Get LinkedIn post stats. |
| GET | v1/accounts/{id}/linkedin-post-reactions | read | analytics | Get LinkedIn post reactions. |
| GET | v1/analytics | read | analytics | Get post analytics. |
| GET | v1/analytics/authenticity | read | analytics | List authenticity scores. |
| GET | v1/analytics/best-time | read | analytics | Get best times to post. |
| GET | v1/analytics/content-decay | read | analytics | Get content performance decay. |
| GET | v1/analytics/daily-metrics | read | analytics | Get daily aggregated metrics. |
| GET | v1/analytics/dashboard | read | analytics | Get an analytics dashboard. |
| GET | v1/analytics/delta | read | analytics | Analytics changed since a cursor. |
| GET | v1/analytics/facebook/demographics | read | analytics | Get Facebook Page demographics. |
| GET | v1/analytics/facebook/page-insights | read | analytics | Get Facebook Page insights. |
| GET | v1/analytics/facebook/post-earnings | read | analytics | Get Facebook post monetization earnings. |
| GET | v1/analytics/googleanalytics/metadata | read | analytics | List Google Analytics (GA4) dimensions and metrics. |
| POST | v1/analytics/googleanalytics/realtime | write | analytics | Run a Google Analytics (GA4) realtime report. |
| POST | v1/analytics/googleanalytics/report | write | analytics | Run a Google Analytics (GA4) report. |
| GET | v1/analytics/googlebusiness/performance | read | analytics | Get Google Business Profile performance metrics. |
| GET | v1/analytics/googlebusiness/search-keywords | read | analytics | Get Google Business Profile search keywords. |
| POST | v1/analytics/googlesearchconsole/search-analytics | write | analytics | Query Google Search Console search analytics. |
| GET | v1/analytics/googlesearchconsole/sitemaps | read | analytics | List Google Search Console sitemaps. |
| POST | v1/analytics/googlesearchconsole/url-inspection | write | analytics | Inspect a URL in Google Search Console. |
| GET | v1/analytics/instagram/account-insights | read | analytics | Get Instagram insights. |
| GET | v1/analytics/instagram/demographics | read | analytics | Get Instagram demographics. |
| GET | v1/analytics/instagram/follower-history | read | analytics | Get Instagram follower history. |
| GET | v1/analytics/instagram/online-followers | read | analytics | Get Instagram online followers. |
| GET | v1/analytics/linkedin/demographics | read | analytics | Get LinkedIn organization follower demographics. |
| GET | v1/analytics/linkedin/org-aggregate-analytics | read | analytics | Get LinkedIn org analytics. |
| GET | v1/analytics/pinterest/account-insights | read | analytics | Get Pinterest account-level insights. |
| GET | v1/analytics/post-timeline | read | analytics | Get post analytics timeline. |
| GET | v1/analytics/posting-frequency | read | analytics | Get frequency vs engagement. |
| GET | v1/analytics/samples | read | analytics | Get post samples. |
| GET | v1/analytics/tiktok/account-insights | read | analytics | Get TikTok account-level insights. |
| GET | v1/analytics/tiktok/demographics | read | analytics | Get TikTok follower demographics. |
| GET | v1/analytics/tracking | read | analytics | List tracking windows. |
| POST | v1/analytics/tracking | write | analytics | Open a tracking window. |
| DELETE | v1/analytics/tracking/{id} | write | analytics | Cancel a tracking window. |
| GET | v1/analytics/tracking/{id} | read | analytics | Get a tracking window. |
| GET | v1/analytics/youtube/channel-insights | read | analytics | Get YouTube channel insights. |
| GET | v1/analytics/youtube/daily-views | read | analytics | Get YouTube daily views. |
| GET | v1/analytics/youtube/demographics | read | analytics | Get YouTube demographics. |
| GET | v1/analytics/youtube/video-retention | read | analytics | Get YouTube video retention curve. |
| POST | v1/posts/sync-external | write | analytics | Sync an external post. |
| GET | v1/posts/{id}/authenticity | read | analytics | Get a post’s authenticity score. |
| GET | v1/api-keys | write | api keys | List keys. Kept out of read: lists the workspace’s API keys. |
| POST | v1/api-keys | write | api keys | Create key. |
| DELETE | v1/api-keys/{id} | write | api keys | Delete key. |
| GET | v1/auth/verify | read | api keys | Verify credential. |
| GET | v1/automations | read | automations | List automations. |
| POST | v1/automations | write | automations | Create an automation. |
| GET | v1/automations/actions | read | automations | List automation actions. |
| POST | v1/automations/backtest | write | automations | Backtest an unsaved automation. |
| GET | v1/automations/catalog | read | automations | Get the automations catalog. |
| GET | v1/automations/controls | read | automations | Get automation controls. |
| PATCH | v1/automations/controls | write | automations | Turn every ad automation off or on. |
| PATCH | v1/automations/controls/ad-accounts | write | automations | Update one ad account’s controls. |
| POST | v1/automations/preview | write | automations | Preview an unsaved automation. |
| GET | v1/automations/templates | read | automations | List automation templates. |
| POST | v1/automations/templates | write | automations | Create an automation template. |
| GET | v1/automations/templates/shared/{id} | read | automations | Get a shared automation template. |
| POST | v1/automations/templates/shared/{id}/install | write | automations | Install a shared automation template. |
| GET | v1/automations/templates/zernio/{id} | read | automations | Get a Zernio automation template. |
| POST | v1/automations/templates/zernio/{id}/install | write | automations | Install a Zernio automation template. |
| DELETE | v1/automations/templates/{id} | write | automations | Delete an automation template. |
| GET | v1/automations/templates/{id} | read | automations | Get an automation template. |
| PATCH | v1/automations/templates/{id} | write | automations | Update an automation template. |
| POST | v1/automations/templates/{id}/install | write | automations | Install an automation template. |
| DELETE | v1/automations/{id} | write | automations | Delete an automation. |
| GET | v1/automations/{id} | read | automations | Get an automation. |
| PATCH | v1/automations/{id} | write | automations | Edit an automation. |
| POST | v1/automations/{id}/activate | write | automations | Turn an automation on. |
| GET | v1/automations/{id}/approvals | read | automations | List an automation’s approval requests. |
| GET | v1/automations/{id}/approvals/{id} | read | automations | Get an approval request. |
| POST | v1/automations/{id}/approvals/{id}/approve | write | automations | Approve an approval request. |
| POST | v1/automations/{id}/approvals/{id}/reject | write | automations | Reject an approval request. |
| POST | v1/automations/{id}/backtest | write | automations | Backtest a saved automation. |
| GET | v1/automations/{id}/checks | read | automations | List an automation’s checks. |
| POST | v1/automations/{id}/pause | write | automations | Turn an automation off. |
| POST | v1/automations/{id}/preview | write | automations | Preview a saved automation. |
| GET | v1/automations/{id}/runs | read | automations | List an automation’s runs. |
| GET | v1/automations/{id}/runs/{id} | read | automations | Get one run of an automation. |
| POST | v1/automations/{id}/take-over | write | automations | Take over an automation. |
| POST | v1/automations/{id}/test | write | automations | Test an automation on a sample event. |
| GET | v1/automations/{id}/test/sample | read | automations | Get a sample test body for an automation. |
| GET | v1/accounts/{id}/blogs | read | blogs | List blogs. |
| POST | v1/accounts/{id}/blogs | write | blogs | Create a blog. |
| DELETE | v1/accounts/{id}/blogs/{id} | write | blogs | Delete a blog. |
| GET | v1/accounts/{id}/blogs/{id} | read | blogs | Get a blog. |
| PATCH | v1/accounts/{id}/blogs/{id} | write | blogs | Update a blog. |
| GET | v1/accounts/{id}/blogs/{id}/articles | read | blogs | List blog articles. |
| POST | v1/accounts/{id}/blogs/{id}/articles | write | blogs | Create a blog article. |
| DELETE | v1/accounts/{id}/blogs/{id}/articles/{id} | write | blogs | Delete a blog article. |
| GET | v1/accounts/{id}/blogs/{id}/articles/{id} | read | blogs | Get a blog article. |
| PATCH | v1/accounts/{id}/blogs/{id}/articles/{id} | write | blogs | Update a blog article. |
| GET | v1/branded-calling/call-reasons | read | branded calling | List pre-approved call reasons. |
| GET | v1/branded-calling/enterprises | read | branded calling | List registered businesses. |
| POST | v1/branded-calling/enterprises | write | branded calling | Register a business for Branded Calling. |
| DELETE | v1/branded-calling/enterprises/{id} | write | branded calling | Delete a registered business. |
| GET | v1/branded-calling/enterprises/{id} | read | branded calling | Get a registered business. |
| GET | v1/branded-calling/identities | read | branded calling | List caller identities. |
| POST | v1/branded-calling/identities | write | branded calling | Create a caller identity. |
| POST | v1/branded-calling/identities/preflight | write | branded calling | Dry-run a caller identity before creating it. |
| DELETE | v1/branded-calling/identities/{id} | write | branded calling | Delete a caller identity. |
| GET | v1/branded-calling/identities/{id} | read | branded calling | Get a caller identity. |
| PATCH | v1/branded-calling/identities/{id} | write | branded calling | Edit or resubmit a caller identity. |
| DELETE | v1/branded-calling/identities/{id}/numbers | write | branded calling | Detach numbers from an identity. |
| GET | v1/branded-calling/identities/{id}/numbers | read | branded calling | List the numbers on a caller identity. |
| POST | v1/branded-calling/identities/{id}/numbers | write | branded calling | Attach numbers to a verified identity. |
| POST | v1/branded-calling/identities/{id}/verify-email | write | branded calling | Resend the authorizer’s code. |
| POST | v1/branded-calling/identities/{id}/verify-email/confirm | write | branded calling | Confirm the authorizer’s code. |
| POST | v1/branded-calling/share | write | branded calling | Create a caller identity share link. |
| GET | v1/broadcasts | read | broadcasts | List broadcasts. |
| POST | v1/broadcasts | write | broadcasts | Create broadcast draft. |
| DELETE | v1/broadcasts/{id} | write | broadcasts | Delete broadcast. |
| GET | v1/broadcasts/{id} | read | broadcasts | Get broadcast details. |
| PATCH | v1/broadcasts/{id} | write | broadcasts | Update broadcast. |
| POST | v1/broadcasts/{id}/cancel | write | broadcasts | Cancel broadcast. |
| GET | v1/broadcasts/{id}/recipients | read | broadcasts | List broadcast recipients. |
| POST | v1/broadcasts/{id}/recipients | write | broadcasts | Add recipients to a broadcast. |
| POST | v1/broadcasts/{id}/schedule | write | broadcasts | Schedule broadcast for later. |
| POST | v1/broadcasts/{id}/send | write | broadcasts | Send broadcast now. |
| GET | v1/accounts/{id}/business-agent | read | business agent | Get agent setup status. |
| GET | v1/accounts/{id}/business-agent/allowlist | read | business agent | List allowlisted consumers. |
| POST | v1/accounts/{id}/business-agent/allowlist | write | business agent | Allowlist a consumer. |
| DELETE | v1/accounts/{id}/business-agent/allowlist/{id} | write | business agent | Remove an allowlisted consumer. |
| GET | v1/accounts/{id}/business-agent/budget | read | business agent | Get usage budgets. |
| PUT | v1/accounts/{id}/business-agent/budget | write | business agent | Replace usage budgets. |
| DELETE | v1/accounts/{id}/business-agent/business-information | write | business agent | Reset business information. |
| GET | v1/accounts/{id}/business-agent/business-information | read | business agent | Get business information. |
| PUT | v1/accounts/{id}/business-agent/business-information | write | business agent | Replace business information. |
| GET | v1/accounts/{id}/business-agent/connectors | read | business agent | List connectors. |
| POST | v1/accounts/{id}/business-agent/connectors | write | business agent | Create a connector. |
| DELETE | v1/accounts/{id}/business-agent/connectors/{id} | write | business agent | Delete a connector. |
| GET | v1/accounts/{id}/business-agent/connectors/{id} | read | business agent | Get a connector. |
| PUT | v1/accounts/{id}/business-agent/connectors/{id} | write | business agent | Update a connector. |
| POST | v1/accounts/{id}/business-agent/connectors/{id}/credentials | write | business agent | Set connector credentials. |
| GET | v1/accounts/{id}/business-agent/connectors/{id}/logs | read | business agent | Get connector failure logs. |
| POST | v1/accounts/{id}/business-agent/connectors/{id}/refresh-tools | write | business agent | Refresh MCP connector tools. |
| GET | v1/accounts/{id}/business-agent/connectors/{id}/tools | read | business agent | List connector tools. |
| POST | v1/accounts/{id}/business-agent/connectors/{id}/tools | write | business agent | Create a connector tool. |
| DELETE | v1/accounts/{id}/business-agent/connectors/{id}/tools/{id} | write | business agent | Delete a connector tool. |
| GET | v1/accounts/{id}/business-agent/connectors/{id}/tools/{id} | read | business agent | Get a connector tool. |
| PUT | v1/accounts/{id}/business-agent/connectors/{id}/tools/{id} | write | business agent | Update a connector tool. |
| POST | v1/accounts/{id}/business-agent/connectors/{id}/tools/{id}/run | write | business agent | Run a connector tool once. |
| GET | v1/accounts/{id}/business-agent/evals | read | business agent | Read evaluation data. |
| POST | v1/accounts/{id}/business-agent/evals | write | business agent | Start an evaluation run. |
| POST | v1/accounts/{id}/business-agent/events | write | business agent | Send a business event. |
| GET | v1/accounts/{id}/business-agent/events/{id} | read | business agent | Get a business event status. |
| GET | v1/accounts/{id}/business-agent/faqs | read | business agent | List FAQs. |
| POST | v1/accounts/{id}/business-agent/faqs | write | business agent | Create a FAQ. |
| DELETE | v1/accounts/{id}/business-agent/faqs/{id} | write | business agent | Delete a FAQ. |
| GET | v1/accounts/{id}/business-agent/faqs/{id} | read | business agent | Get a FAQ. |
| PUT | v1/accounts/{id}/business-agent/faqs/{id} | write | business agent | Update a FAQ. |
| GET | v1/accounts/{id}/business-agent/files | read | business agent | List knowledge files. |
| POST | v1/accounts/{id}/business-agent/files | write | business agent | Upload a knowledge file. |
| DELETE | v1/accounts/{id}/business-agent/files/{id} | write | business agent | Delete a knowledge file. |
| GET | v1/accounts/{id}/business-agent/files/{id} | read | business agent | Get a knowledge file. |
| POST | v1/accounts/{id}/business-agent/onboard | write | business agent | Create the agent. |
| GET | v1/accounts/{id}/business-agent/settings | read | business agent | List agent settings. |
| PATCH | v1/accounts/{id}/business-agent/settings | write | business agent | Update agent settings. |
| GET | v1/accounts/{id}/business-agent/skills | read | business agent | List skills. |
| POST | v1/accounts/{id}/business-agent/skills | write | business agent | Create a skill. |
| DELETE | v1/accounts/{id}/business-agent/skills/{id} | write | business agent | Delete a skill. |
| GET | v1/accounts/{id}/business-agent/skills/{id} | read | business agent | Get a skill. |
| PUT | v1/accounts/{id}/business-agent/skills/{id} | write | business agent | Update a skill. |
| POST | v1/accounts/{id}/business-agent/test-messages | write | business agent | Send a test message. |
| GET | v1/accounts/{id}/business-agent/ui-skills | read | business agent | List UI skills. |
| POST | v1/accounts/{id}/business-agent/ui-skills | write | business agent | Create a UI skill. |
| DELETE | v1/accounts/{id}/business-agent/ui-skills/{id} | write | business agent | Delete a UI skill. |
| GET | v1/accounts/{id}/business-agent/ui-skills/{id} | read | business agent | Get a UI skill. |
| PUT | v1/accounts/{id}/business-agent/ui-skills/{id} | write | business agent | Update a UI skill. |
| GET | v1/accounts/{id}/business-agent/websites | read | business agent | List crawled websites. |
| POST | v1/accounts/{id}/business-agent/websites | write | business agent | Add a website to crawl. |
| DELETE | v1/accounts/{id}/business-agent/websites/{id} | write | business agent | Remove a crawled website. |
| GET | v1/accounts/{id}/business-agent/websites/{id} | read | business agent | Get a crawled website. |
| PUT | v1/accounts/{id}/business-agent/websites/{id} | write | business agent | Update a crawled website. |
| POST | v1/calendar/availability | write | calendar | Find meeting slots across accounts. |
| GET | v1/calendar/calendars | read | calendar | List calendars. |
| GET | v1/calendar/events | read | calendar | List events in a window. |
| POST | v1/calendar/events | write | calendar | Create an event. |
| DELETE | v1/calendar/events/{id} | write | calendar | Delete an event. |
| GET | v1/calendar/events/{id} | read | calendar | Get an event. |
| PATCH | v1/calendar/events/{id} | write | calendar | Update an event. |
| GET | v1/calendar/events/{id}/instances | read | calendar | List the occurrences of a recurring event. |
| POST | v1/calendar/events/{id}/rsvp | write | calendar | Respond to an invitation. |
| POST | v1/calendar/free-busy | write | calendar | Busy blocks for one or more accounts. |
| GET | v1/calls | read | calls | List all calls (unified history). |
| GET | v1/calls/{id} | read | calls | Get a call (any channel). |
| GET | v1/calls/{id}/recording | read | calls | Get a call recording. |
| GET | v1/changelog | read | changelog | List API changelog entries. |
| GET | v1/comment-automations | read | comment automations | List comment-to-DM automations. |
| POST | v1/comment-automations | write | comment automations | Create comment-to-DM automation. |
| DELETE | v1/comment-automations/{id} | write | comment automations | Delete automation. |
| GET | v1/comment-automations/{id} | read | comment automations | Get automation details. |
| PATCH | v1/comment-automations/{id} | write | comment automations | Update automation settings. |
| GET | v1/comment-automations/{id}/logs | read | comment automations | List automation logs. |
| GET | v1/inbox/comments | read | comments | List commented posts. |
| DELETE | v1/inbox/comments/{id} | write | comments | Delete comment. |
| GET | v1/inbox/comments/{id} | read | comments | Get post comments. |
| POST | v1/inbox/comments/{id} | write | comments | Reply to comment. |
| PATCH | v1/inbox/comments/{id}/{id} | write | comments | Edit comment. |
| DELETE | v1/inbox/comments/{id}/{id}/hide | write | comments | Unhide comment. |
| POST | v1/inbox/comments/{id}/{id}/hide | write | comments | Hide comment. |
| DELETE | v1/inbox/comments/{id}/{id}/like | write | comments | Unlike comment. |
| POST | v1/inbox/comments/{id}/{id}/like | write | comments | Like comment. |
| POST | v1/inbox/comments/{id}/{id}/moderation | write | comments | Set comment moderation status. |
| DELETE | v1/inbox/comments/{id}/{id}/pin | write | comments | Unpin comment. |
| POST | v1/inbox/comments/{id}/{id}/pin | write | comments | Pin comment. |
| POST | v1/inbox/comments/{id}/{id}/private-reply | write | comments | Send private reply. |
| DELETE | v1/inbox/posts/{id}/like | write | comments | Unlike post. |
| POST | v1/inbox/posts/{id}/like | write | comments | Like post. |
| GET | v1/commerce/catalog-syncs | read | commerce | List catalog syncs. |
| POST | v1/commerce/catalog-syncs | write | commerce | Sync a store into a Meta catalog. |
| DELETE | v1/commerce/catalog-syncs/{id} | write | commerce | Stop a catalog sync. |
| GET | v1/commerce/catalog-syncs/{id} | read | commerce | Get a catalog sync. |
| POST | v1/commerce/catalog-syncs/{id}/run | write | commerce | Run a catalog sync now. |
| GET | v1/commerce/channels | read | commerce | List sales channels. |
| GET | v1/commerce/collections | read | commerce | List collections. |
| POST | v1/commerce/collections | write | commerce | Create a collection. |
| DELETE | v1/commerce/collections/{id} | write | commerce | Delete a collection. |
| GET | v1/commerce/collections/{id} | read | commerce | Get a collection. |
| PATCH | v1/commerce/collections/{id} | write | commerce | Update a collection. |
| POST | v1/commerce/collections/{id}/channels | write | commerce | Publish or unpublish a collection. |
| DELETE | v1/commerce/collections/{id}/metafields | write | commerce | Delete collection metafields. |
| GET | v1/commerce/collections/{id}/metafields | read | commerce | List collection metafields. |
| PUT | v1/commerce/collections/{id}/metafields | write | commerce | Set collection metafields. |
| POST | v1/commerce/collections/{id}/products | write | commerce | Add or remove products in a collection. |
| POST | v1/commerce/collections/{id}/reorder | write | commerce | Reorder products in a collection. |
| GET | v1/commerce/customers | read | commerce | List customers. |
| GET | v1/commerce/customers/{id} | read | commerce | Get a customer. |
| GET | v1/commerce/discounts | read | commerce | List discounts. |
| POST | v1/commerce/discounts | write | commerce | Create a discount. |
| DELETE | v1/commerce/discounts/{id} | write | commerce | Delete a discount. |
| GET | v1/commerce/discounts/{id} | read | commerce | Get a discount. |
| PATCH | v1/commerce/discounts/{id} | write | commerce | Update a discount. |
| POST | v1/commerce/discounts/{id}/codes | write | commerce | Add codes to a discount. |
| POST | v1/commerce/discounts/{id}/state | write | commerce | Activate or deactivate a discount. |
| POST | v1/commerce/draft-orders | write | commerce | Create a draft order. |
| GET | v1/commerce/draft-orders/{id} | read | commerce | Get a draft order. |
| POST | v1/commerce/draft-orders/{id}/invoice | write | commerce | Send a draft order invoice. |
| GET | v1/commerce/inventory | read | commerce | Get a product’s stock. |
| GET | v1/commerce/locations | read | commerce | List locations. |
| PUT | v1/commerce/marketing-activities | write | commerce | Record a marketing activity. |
| DELETE | v1/commerce/marketing-activities/{id} | write | commerce | Delete a marketing activity. |
| POST | v1/commerce/marketing-activities/{id}/engagements | write | commerce | Report daily engagement. |
| GET | v1/commerce/markets | read | commerce | List markets. |
| GET | v1/commerce/menus | read | commerce | List navigation menus. |
| POST | v1/commerce/menus | write | commerce | Create a navigation menu. |
| DELETE | v1/commerce/menus/{id} | write | commerce | Delete a navigation menu. |
| GET | v1/commerce/menus/{id} | read | commerce | Get a navigation menu. |
| PUT | v1/commerce/menus/{id} | write | commerce | Replace a navigation menu. |
| GET | v1/commerce/metaobject-definitions | read | commerce | List metaobject definitions. |
| GET | v1/commerce/metaobjects | read | commerce | List metaobjects of a type. |
| POST | v1/commerce/metaobjects | write | commerce | Create a metaobject. |
| DELETE | v1/commerce/metaobjects/{id} | write | commerce | Delete a metaobject. |
| GET | v1/commerce/metaobjects/{id} | read | commerce | Get a metaobject. |
| PATCH | v1/commerce/metaobjects/{id} | write | commerce | Update a metaobject. |
| GET | v1/commerce/orders | read | commerce | List orders. |
| GET | v1/commerce/orders/{id} | read | commerce | Get an order. |
| PATCH | v1/commerce/orders/{id} | write | commerce | Update an order’s shipping address. |
| POST | v1/commerce/orders/{id}/cancel | write | commerce | Cancel an order. |
| POST | v1/commerce/orders/{id}/edits | write | commerce | Edit an order. |
| POST | v1/commerce/orders/{id}/refunds | write | commerce | Refund an order. |
| GET | v1/commerce/pages | read | commerce | List pages. |
| POST | v1/commerce/pages | write | commerce | Create a page. |
| DELETE | v1/commerce/pages/{id} | write | commerce | Delete a page. |
| GET | v1/commerce/pages/{id} | read | commerce | Get a page. |
| PATCH | v1/commerce/pages/{id} | write | commerce | Update a page. |
| GET | v1/commerce/price-lists | read | commerce | List price lists. |
| DELETE | v1/commerce/price-lists/{id}/prices | write | commerce | Remove fixed prices. |
| PUT | v1/commerce/price-lists/{id}/prices | write | commerce | Set fixed prices. |
| GET | v1/commerce/products | read | commerce | List products. |
| POST | v1/commerce/products | write | commerce | Create a product. |
| POST | v1/commerce/products/state | write | commerce | Activate, deactivate, archive or delete products. |
| POST | v1/commerce/products/tags | write | commerce | Add or remove tags in bulk. |
| GET | v1/commerce/products/{id} | read | commerce | Get a product. |
| PATCH | v1/commerce/products/{id} | write | commerce | Update a product. |
| POST | v1/commerce/products/{id}/channels | write | commerce | Publish or unpublish a product. |
| POST | v1/commerce/products/{id}/duplicate | write | commerce | Duplicate a product. |
| DELETE | v1/commerce/products/{id}/images | write | commerce | Remove images. |
| POST | v1/commerce/products/{id}/images | write | commerce | Add images. |
| POST | v1/commerce/products/{id}/images/reorder | write | commerce | Reorder images. |
| POST | v1/commerce/products/{id}/inventory | write | commerce | Set or adjust stock. |
| DELETE | v1/commerce/products/{id}/metafields | write | commerce | Delete product metafields. |
| GET | v1/commerce/products/{id}/metafields | read | commerce | List product metafields. |
| PUT | v1/commerce/products/{id}/metafields | write | commerce | Set product metafields. |
| DELETE | v1/commerce/products/{id}/options | write | commerce | Delete options. |
| POST | v1/commerce/products/{id}/options | write | commerce | Add options. |
| POST | v1/commerce/products/{id}/price | write | commerce | Update variant prices. |
| DELETE | v1/commerce/products/{id}/variants | write | commerce | Delete variants. |
| POST | v1/commerce/products/{id}/variants | write | commerce | Add variants. |
| GET | v1/commerce/redirects | read | commerce | List URL redirects. |
| POST | v1/commerce/redirects | write | commerce | Create a URL redirect. |
| DELETE | v1/commerce/redirects/{id} | write | commerce | Delete a URL redirect. |
| PATCH | v1/commerce/redirects/{id} | write | commerce | Update a URL redirect. |
| GET | v1/commerce/store | read | commerce | Get a store. |
| GET | v1/accounts/{id}/facebook-page | read | connect | List Facebook pages. |
| PUT | v1/accounts/{id}/facebook-page | write | connect | Update Facebook page. |
| GET | v1/accounts/{id}/gmb-categories | read | connect | List Google Business Profile categories. |
| GET | v1/accounts/{id}/gmb-locations | read | connect | List Google Business Profile locations. |
| POST | v1/accounts/{id}/gmb-locations | write | connect | Create Google Business Profile location. |
| PUT | v1/accounts/{id}/gmb-locations | write | connect | Update Google Business Profile location. |
| POST | v1/accounts/{id}/gmb-locations/assign | write | connect | Assign Google Business Profile location to another profile. |
| POST | v1/accounts/{id}/gmb-locations/search | write | connect | Search existing Google listings. |
| PUT | v1/accounts/{id}/linkedin-organization | write | connect | Switch LinkedIn account type. |
| GET | v1/accounts/{id}/linkedin-organizations | read | connect | List LinkedIn orgs. |
| GET | v1/accounts/{id}/pinterest-boards | read | connect | List Pinterest boards. |
| POST | v1/accounts/{id}/pinterest-boards | write | connect | Create Pinterest board. |
| PUT | v1/accounts/{id}/pinterest-boards | write | connect | Set default Pinterest board. |
| GET | v1/accounts/{id}/reddit-flairs | read | connect | List subreddit flairs. |
| POST | v1/accounts/{id}/reddit-flairs | write | connect | Set Reddit post flair. |
| GET | v1/accounts/{id}/reddit-subreddits | read | connect | List Reddit subreddits. |
| PUT | v1/accounts/{id}/reddit-subreddits | write | connect | Set default subreddit. |
| GET | v1/accounts/{id}/reddit-subreddits/{id}/rules | read | connect | Get subreddit rules. |
| POST | v1/accounts/{id}/reddit-vote | write | connect | Vote on a Reddit post or comment. |
| GET | v1/accounts/{id}/webhook-subscription | write | connect | Read an account’s webhook subscription. Kept out of read: can return webhook signing secrets. |
| POST | v1/accounts/{id}/webhook-subscription | write | connect | Re-subscribe an account to Zernio’s webhooks. |
| GET | v1/accounts/{id}/youtube-captions | read | connect | Get a YouTube video transcript. |
| GET | v1/accounts/{id}/youtube-playlists | read | connect | List YouTube playlists. |
| POST | v1/accounts/{id}/youtube-playlists | write | connect | Create YouTube playlist. |
| PUT | v1/accounts/{id}/youtube-playlists | write | connect | Set default YouTube playlist. |
| GET | v1/connect/amazonads | write | connect | Get Amazon Ads OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/applovin-ads/credentials | write | connect | Connect an AppLovin account (not available yet). |
| POST | v1/connect/attentive/credentials | write | connect | Connect an Attentive company. |
| POST | v1/connect/awin/credentials | write | connect | Connect an Awin advertiser. |
| POST | v1/connect/bluesky/credentials | write | connect | Connect Bluesky account. |
| GET | v1/connect/campaignmanager360 | write | connect | Get Campaign Manager 360 OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/campaignmanager360/profiles | write | connect | List Campaign Manager 360 profiles for a pending connect. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/campaignmanager360/select-profile | write | connect | Connect the chosen Campaign Manager 360 profile. |
| POST | v1/connect/chargebee/credentials | write | connect | Connect a Chargebee site. |
| GET | v1/connect/custom-domains | write | connect | List the workspace’s custom domains. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/custom-domains | write | connect | Add a custom domain. |
| DELETE | v1/connect/custom-domains/{id} | write | connect | Remove a custom domain. |
| GET | v1/connect/custom-domains/{id} | write | connect | Get a custom domain. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| PATCH | v1/connect/custom-domains/{id} | write | connect | Turn a custom domain on or off for connect. |
| POST | v1/connect/custom-domains/{id}/verify | write | connect | Check a custom domain’s DNS records now. |
| POST | v1/connect/discord | write | connect | Connect a Discord channel. |
| GET | v1/connect/email | write | connect | Get a hosted link to connect any mailbox. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/facebook/select-page | write | connect | List Facebook pages. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/facebook/select-page | write | connect | Select Facebook page. |
| GET | v1/connect/gohighlevel | write | connect | Get HighLevel OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/google/org | write | connect | Start a Google Workspace organization connection. |
| GET | v1/connect/googleanalytics | write | connect | Get Google Analytics OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/googleanalytics/properties | write | connect | List Google Analytics properties for a pending connect. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/googleanalytics/select-property | write | connect | Connect the chosen Google Analytics property. |
| GET | v1/connect/googlebusiness/locations | write | connect | List Google Business Profile locations. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/googlebusiness/select-location | write | connect | Select Google Business Profile location. |
| GET | v1/connect/googlesearchconsole | write | connect | Get Google Search Console OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/googlesearchconsole/select-site | write | connect | Connect the chosen Search Console site. |
| GET | v1/connect/googlesearchconsole/sites | write | connect | List Search Console sites for a pending connect. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/handoffs/{id} | write | connect | Get a phone handoff. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/hubspot | write | connect | Get HubSpot OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/impact/credentials | write | connect | Connect an Impact program. |
| GET | v1/connect/instagram/select-account | write | connect | List Pages with a linked Instagram account. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/instagram/select-account | write | connect | Select the Page whose Instagram account to connect. |
| POST | v1/connect/klaviyo/credentials | write | connect | Connect a Klaviyo account. |
| POST | v1/connect/line/credentials | write | connect | Connect LINE Official Account. |
| GET | v1/connect/linkedin/organizations | write | connect | List LinkedIn orgs. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/linkedin/select-organization | write | connect | Select LinkedIn org. |
| POST | v1/connect/mailchimp/credentials | write | connect | Connect a Mailchimp account. |
| GET | v1/connect/meta-ads/callback | write | connect | Complete Meta business login. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/microsoft/admin-consent | write | connect | Admin-consent link for a Microsoft tenant. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/microsoft/org | write | connect | Start a Microsoft 365 organization connection. |
| GET | v1/connect/oauth-apps | write | connect | List your OAuth apps. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/oauth-apps | write | connect | Add an OAuth app. |
| DELETE | v1/connect/oauth-apps/{id} | write | connect | Remove an OAuth app. |
| GET | v1/connect/oauth-apps/{id} | write | connect | Get an OAuth app. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| PATCH | v1/connect/oauth-apps/{id} | write | connect | Update an OAuth app. |
| POST | v1/connect/oauth-apps/{id}/test | write | connect | Check an OAuth app’s keys. |
| POST | v1/connect/openai-ads/credentials | write | connect | Connect an OpenAI Ads account. |
| POST | v1/connect/outbrain-ads/credentials | write | connect | Connect an Outbrain marketer. |
| POST | v1/connect/paddle/credentials | write | connect | Connect a Paddle account. |
| GET | v1/connect/pending-data | write | connect | Get pending OAuth data. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/pinterest/select-board | write | connect | List Pinterest boards. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/pinterest/select-board | write | connect | Select Pinterest board. |
| GET | v1/connect/salesforce | write | connect | Get Salesforce OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/shopify | write | connect | Get Shopify OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/shopify/token | write | connect | Connect a Shopify store with a custom-app Admin token. |
| GET | v1/connect/slack | write | connect | List Slack channels for the channel picker. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/slack | write | connect | Connect a Slack channel. |
| POST | v1/connect/snapchat-ads/credentials | write | connect | Connect a Snapchat Ads pixel. |
| GET | v1/connect/snapchat/select-profile | write | connect | List Snapchat profiles. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/snapchat/select-profile | write | connect | Select Snapchat profile. |
| GET | v1/connect/stripe | write | connect | Get Stripe connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/taboola-ads/credentials | write | connect | Connect a Taboola account. |
| GET | v1/connect/telegram | write | connect | Generate Telegram code. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| PATCH | v1/connect/telegram | write | connect | Check Telegram status. |
| POST | v1/connect/telegram | write | connect | Connect Telegram directly. |
| PATCH | v1/connect/tiktok-ads | write | connect | Set TikTok brand identity. |
| POST | v1/connect/tradedesk-ads/credentials | write | connect | Connect a Trade Desk tracking tag. |
| POST | v1/connect/tradedesk-ads/partner | write | connect | Connect a Trade Desk partner for ads management. |
| GET | v1/connect/webflow | write | connect | Get Webflow OAuth URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/webflow/token | write | connect | Connect Webflow with a site API token. |
| POST | v1/connect/wechat/credentials | write | connect | Connect WeChat Official Account. |
| GET | v1/connect/wechat/ip-whitelist | write | connect | Get WeChat IP whitelist. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/welcome-screen | write | connect | Get the saved welcome screen. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| PUT | v1/connect/welcome-screen | write | connect | Save the welcome screen. |
| POST | v1/connect/whatsapp/credentials | write | connect | Connect WhatsApp via credentials. |
| POST | v1/connect/whatsapp/embedded-signup | write | connect | Connect WhatsApp from Embedded Signup. |
| GET | v1/connect/whatsapp/sdk-config | write | connect | Get Embedded Signup SDK config. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/whatsapp/select-phone-number | write | connect | List numbers for selection. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/whatsapp/select-phone-number | write | connect | Complete number selection. |
| POST | v1/connect/whop-ads/credentials | write | connect | Connect a Whop account. |
| GET | v1/connect/wix | write | connect | Get Wix site install URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/connect/wordpress | write | connect | Get WordPress.com OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/wordpress/token | write | connect | Connect self-hosted WordPress with an application password. |
| GET | v1/connect/{id} | write | connect | Get OAuth connect URL. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| POST | v1/connect/{id} | write | connect | Complete OAuth callback. |
| GET | v1/connect/{id}/ads | write | connect | Connect ads for a platform. Kept out of read: part of connecting an account, and can return OAuth links, pending OAuth data, or app settings. |
| GET | v1/org-connections | read | connect | List organization connections. |
| DELETE | v1/org-connections/{id} | write | connect | Delete an organization connection. |
| GET | v1/org-connections/{id} | read | connect | Get an organization connection. |
| PATCH | v1/org-connections/{id} | write | connect | Update an organization connection. |
| POST | v1/org-connections/{id}/mailboxes | write | connect | Add a mailbox from an organization connection. |
| GET | v1/org-connections/{id}/users | read | connect | List an organization’s users. |
| POST | v1/org-connections/{id}/verify | write | connect | Verify an organization connection. |
| POST | v1/platform-invites | write | connect | Create a connect link. |
| GET | v1/me/connected-apps | read | connected apps | List connected apps. |
| DELETE | v1/me/connected-apps/{id} | write | connected apps | Revoke connected app. |
| GET | v1/contacts | read | contacts | List contacts. |
| POST | v1/contacts | write | contacts | Create contact. |
| GET | v1/contacts/autocomplete | read | contacts | Search people. |
| POST | v1/contacts/bulk | write | contacts | Bulk create contacts. |
| GET | v1/contacts/groups | read | contacts | List contact groups. |
| DELETE | v1/contacts/{id} | write | contacts | Delete contact. |
| GET | v1/contacts/{id} | read | contacts | Get contact. |
| PATCH | v1/contacts/{id} | write | contacts | Update contact. |
| GET | v1/contacts/{id}/channels | read | contacts | List channels for a contact. |
| GET | v1/content-retention | read | content retention | Get content retention mode. |
| PUT | v1/content-retention | write | content retention | Turn zero content retention on or off. |
| GET | v1/conversion-audit | read | conversion audit | Audit a site’s ad conversion tracking. |
| GET | v1/conversion-audit/latest | read | conversion audit | Get a host’s latest stored conversion audit. |
| GET | v1/conversion-audit/meta-audit | read | conversion audit | Audit a connected Meta pixel from inside Events Manager. |
| GET | v1/conversion-audit/monitors | read | conversion audit | List watched domains. |
| POST | v1/conversion-audit/monitors | write | conversion audit | Watch a domain. |
| DELETE | v1/conversion-audit/monitors/{id} | write | conversion audit | Stop watching a domain. |
| GET | v1/accounts/{id}/conversion-destinations | read | conversions | List conversion destinations. |
| POST | v1/accounts/{id}/conversion-destinations | write | conversions | Create a conversion destination. |
| DELETE | v1/accounts/{id}/conversion-destinations/{id} | write | conversions | Delete a conversion destination. |
| GET | v1/accounts/{id}/conversion-destinations/{id} | read | conversions | Get a conversion destination. |
| PATCH | v1/accounts/{id}/conversion-destinations/{id} | write | conversions | Update a conversion destination. |
| DELETE | v1/accounts/{id}/conversion-destinations/{id}/associations | write | conversions | Remove associated campaigns. |
| GET | v1/accounts/{id}/conversion-destinations/{id}/associations | read | conversions | List associated campaigns. |
| POST | v1/accounts/{id}/conversion-destinations/{id}/associations | write | conversions | Associate campaigns. |
| GET | v1/accounts/{id}/conversion-destinations/{id}/metrics | read | conversions | Get attribution metrics. |
| POST | v1/ads/conversions | write | conversions | Send conversion events to one destination (legacy). |
| POST | v1/ads/conversions/actions | write | conversions | Create conversion action. |
| PATCH | v1/ads/conversions/actions/{id} | write | conversions | Update a conversion action’s settings. |
| POST | v1/ads/conversions/adjustments | write | conversions | Adjust uploaded conversions. |
| POST | v1/ads/conversions/custom-conversions | write | conversions | Create custom conversion. |
| POST | v1/ads/conversions/custom-goals | write | conversions | Create a custom conversion goal. |
| DELETE | v1/ads/conversions/custom-goals/{id} | write | conversions | Remove a custom conversion goal. |
| PATCH | v1/ads/conversions/custom-goals/{id} | write | conversions | Update a custom conversion goal. |
| POST | v1/ads/conversions/destinations | write | conversions | Create a conversion destination. |
| DELETE | v1/ads/conversions/destinations/{id} | write | conversions | Delete a conversion destination. |
| PATCH | v1/ads/conversions/destinations/{id} | write | conversions | Update a conversion destination. |
| DELETE | v1/ads/conversions/destinations/{id}/associations | write | conversions | Remove associated campaigns. |
| POST | v1/ads/conversions/destinations/{id}/associations | write | conversions | Associate campaigns. |
| PATCH | v1/ads/conversions/goals | write | conversions | Update account conversion goals. |
| GET | v1/events | read | conversions | List stored events. |
| POST | v1/events | write | conversions | Send events to every destination. |
| GET | v1/events/accuracy | read | conversions | Get delivery accuracy per destination. |
| GET | v1/events/destinations | read | conversions | List event destinations. |
| POST | v1/events/destinations | write | conversions | Add an event destination. |
| DELETE | v1/events/destinations/{id} | write | conversions | Remove an event destination. |
| GET | v1/events/forwarding-rules | read | conversions | List forwarding rules. |
| POST | v1/events/forwarding-rules | write | conversions | Add a forwarding rule. |
| DELETE | v1/events/forwarding-rules/{id} | write | conversions | Remove a forwarding rule. |
| PATCH | v1/events/forwarding-rules/{id} | write | conversions | Update a forwarding rule. |
| GET | v1/events/ltv | read | conversions | Get buyer cohorts by first purchase month and first channel. |
| GET | v1/events/names | read | conversions | List stored event names. |
| GET | v1/events/overview | read | conversions | Get today’s tracking overview. |
| GET | v1/events/overview/daily | read | conversions | Get daily tracking figures. |
| GET | v1/events/paths | read | conversions | List the touch paths that lead to conversions. |
| GET | v1/events/survey | read | conversions | Get post-purchase survey answers. |
| DELETE | v1/events/{id} | write | conversions | Retract a stored event. |
| GET | v1/events/{id} | read | conversions | Get one stored event and its deliveries. |
| PATCH | v1/events/{id} | write | conversions | Change a stored event’s value. |
| GET | v1/tracking-sites | write | conversions | List tracking sites. Kept out of read: returns the site’s proxy secret. |
| POST | v1/tracking-sites | write | conversions | Turn on server-side tracking for a website. |
| DELETE | v1/tracking-sites/{id} | write | conversions | Delete a tracking site. |
| GET | v1/tracking-sites/{id} | write | conversions | Get a tracking site. Kept out of read: returns the site’s proxy secret. |
| PATCH | v1/tracking-sites/{id} | write | conversions | Update a tracking site. |
| POST | v1/tracking-sites/{id}/proxy-check | write | conversions | Check a tracking site’s own-domain path. |
| POST | v1/tracking-sites/{id}/rotate-key | write | conversions | Rotate a tracking site’s key. |
| GET | v1/creator-campaigns | read | creator campaigns | List creator campaigns. |
| POST | v1/creator-campaigns | write | creator campaigns | Create creator campaign. |
| GET | v1/creator-campaigns/{id} | read | creator campaigns | Get creator campaign. |
| PATCH | v1/creator-campaigns/{id} | write | creator campaigns | Update creator campaign. |
| POST | v1/creator-campaigns/{id}/activate | write | creator campaigns | Activate creator campaign. |
| GET | v1/creator-campaigns/{id}/ad-results | read | creator campaigns | Get campaign ad results. |
| POST | v1/creator-campaigns/{id}/adjustments | write | creator campaigns | Create campaign adjustment. |
| POST | v1/creator-campaigns/{id}/ads/launch | write | creator campaigns | Launch campaign posts as ads. |
| POST | v1/creator-campaigns/{id}/budget | write | creator campaigns | Raise creator campaign budget. |
| POST | v1/creator-campaigns/{id}/close | write | creator campaigns | Close creator campaign. |
| GET | v1/creator-campaigns/{id}/drafts | read | creator campaigns | List campaign drafts. |
| GET | v1/creator-campaigns/{id}/drafts/{id} | read | creator campaigns | Get campaign draft. |
| POST | v1/creator-campaigns/{id}/drafts/{id}/approve | write | creator campaigns | Approve campaign draft. |
| POST | v1/creator-campaigns/{id}/drafts/{id}/reject | write | creator campaigns | Reject campaign draft. |
| POST | v1/creator-campaigns/{id}/drafts/{id}/request-revision | write | creator campaigns | Request changes on a campaign draft. |
| POST | v1/creator-campaigns/{id}/invite-link | write | creator campaigns | Create campaign invite link. |
| GET | v1/creator-campaigns/{id}/ledger | read | creator campaigns | List campaign ledger. |
| GET | v1/creator-campaigns/{id}/orders | read | creator campaigns | List campaign orders. |
| GET | v1/creator-campaigns/{id}/participants | read | creator campaigns | List campaign participants. |
| POST | v1/creator-campaigns/{id}/participants | write | creator campaigns | Invite campaign participant. |
| GET | v1/creator-campaigns/{id}/participants/{id} | read | creator campaigns | Get campaign participant. |
| POST | v1/creator-campaigns/{id}/participants/{id}/approve | write | creator campaigns | Approve pending campaign participant. |
| POST | v1/creator-campaigns/{id}/participants/{id}/deny | write | creator campaigns | Deny pending campaign participant. |
| POST | v1/creator-campaigns/{id}/participants/{id}/move | write | creator campaigns | Move participant to another campaign. |
| POST | v1/creator-campaigns/{id}/participants/{id}/reinstate | write | creator campaigns | Reinstate campaign participant. |
| POST | v1/creator-campaigns/{id}/participants/{id}/remove | write | creator campaigns | Remove campaign participant. |
| POST | v1/creator-campaigns/{id}/participants/{id}/resend-invite | write | creator campaigns | Resend campaign participant invite. |
| POST | v1/creator-campaigns/{id}/participants/{id}/settle | write | creator campaigns | Settle campaign participant. |
| POST | v1/creator-campaigns/{id}/participants/{id}/suspend | write | creator campaigns | Suspend campaign participant. |
| POST | v1/creator-campaigns/{id}/pause | write | creator campaigns | Pause creator campaign. |
| GET | v1/creator-campaigns/{id}/payables | read | creator campaigns | List campaign payables. |
| GET | v1/creator-campaigns/{id}/payout-batches | read | creator campaigns | List payout batches. |
| POST | v1/creator-campaigns/{id}/payout-batches | write | creator campaigns | Pay creators with one card payment. |
| POST | v1/creator-campaigns/{id}/payout-batches/preview | write | creator campaigns | Preview a payout batch. |
| GET | v1/creator-campaigns/{id}/report | read | creator campaigns | Get campaign report. |
| GET | v1/creator-campaigns/{id}/samples | read | creator campaigns | List campaign sample requests. |
| POST | v1/creator-campaigns/{id}/samples/{id}/approve | write | creator campaigns | Approve campaign sample request. |
| POST | v1/creator-campaigns/{id}/samples/{id}/decline | write | creator campaigns | Decline campaign sample request. |
| POST | v1/creator-campaigns/{id}/samples/{id}/ship | write | creator campaigns | Mark campaign sample shipped. |
| GET | v1/creator-campaigns/{id}/submissions | read | creator campaigns | List campaign submissions. |
| GET | v1/creator-campaigns/{id}/submissions/{id} | read | creator campaigns | Get campaign submission. |
| POST | v1/creator-campaigns/{id}/submissions/{id}/approve | write | creator campaigns | Approve campaign submission. |
| POST | v1/creator-campaigns/{id}/submissions/{id}/reject | write | creator campaigns | Reject campaign submission. |
| POST | v1/creator-campaigns/{id}/submissions/{id}/reopen | write | creator campaigns | Reopen campaign submission. |
| POST | public/creator-campaigns/recover-link | write | creator portal | Email a creator their campaign links. |
| GET | public/creator-campaigns/{id} | write | creator portal | Read a creator invite or participant page. Kept out of read: authorized by a creator’s invite token, not the API key. |
| POST | public/creator-campaigns/{id} | write | creator portal | Join a campaign. |
| DELETE | public/creator-campaigns/{id}/accounts/{id} | write | creator portal | Remove a connected account. |
| POST | public/creator-campaigns/{id}/connect | write | creator portal | Start connecting a creator account. |
| POST | public/creator-campaigns/{id}/drafts | write | creator portal | Submit a draft for review. |
| POST | public/creator-campaigns/{id}/drafts/upload | write | creator portal | Get an upload URL for a draft. |
| POST | public/creator-campaigns/{id}/payout-login | write | creator portal | Open the creator’s Stripe dashboard. |
| GET | public/creator-campaigns/{id}/payouts | write | creator portal | List a creator’s earnings history. Kept out of read: authorized by a creator’s invite token, not the API key. |
| POST | public/creator-campaigns/{id}/payouts | write | creator portal | Start payout onboarding. |
| GET | public/creator-campaigns/{id}/payouts/{id}/statement | write | creator portal | Download a payout statement. Kept out of read: authorized by a creator’s invite token, not the API key. |
| POST | public/creator-campaigns/{id}/samples | write | creator portal | Request a product sample. |
| POST | public/creator-campaigns/{id}/submissions | write | creator portal | Submit a post. |
| PUT | public/creator-campaigns/{id}/submissions/{id}/spark-code | write | creator portal | Set a post’s Spark code. |
| POST | v1/crm/{id}/contacts | write | crm | Create a CRM contact. |
| GET | v1/crm/{id}/contacts/search | read | crm | Search CRM contacts. |
| GET | v1/crm/{id}/contacts/{id} | read | crm | Get a CRM contact. |
| PATCH | v1/crm/{id}/contacts/{id} | write | crm | Update a CRM contact. |
| POST | v1/crm/{id}/contacts/{id}/activities | write | crm | Log a CRM activity. |
| GET | v1/crm/{id}/deals | read | crm | List CRM deals. |
| GET | v1/crm/{id}/deals/{id} | read | crm | Get a CRM deal. |
| PATCH | v1/crm/{id}/deals/{id} | write | crm | Update a CRM deal. |
| GET | v1/crm/{id}/owners | read | crm | List CRM owners. |
| DELETE | v1/contacts/{id}/fields/{id} | write | custom fields | Clear custom field value. |
| PUT | v1/contacts/{id}/fields/{id} | write | custom fields | Set custom field value. |
| GET | v1/custom-fields | read | custom fields | List custom field definitions. |
| POST | v1/custom-fields | write | custom fields | Create custom field. |
| DELETE | v1/custom-fields/{id} | write | custom fields | Delete custom field. |
| PATCH | v1/custom-fields/{id} | write | custom fields | Update custom field. |
| GET | v1/accounts/{id}/discord-channels | read | discord | List Discord guild channels. |
| GET | v1/accounts/{id}/discord-settings | read | discord | Get Discord account settings. |
| PATCH | v1/accounts/{id}/discord-settings | write | discord | Update Discord settings. |
| DELETE | v1/discord/channels/{id}/messages/{id} | write | discord | Delete a Discord channel message. |
| POST | v1/discord/channels/{id}/messages/{id}/crosspost | write | discord | Crosspost Discord message. |
| GET | v1/discord/channels/{id}/pins | read | discord | List pinned messages. |
| DELETE | v1/discord/channels/{id}/pins/{id} | write | discord | Unpin a Discord message. |
| PUT | v1/discord/channels/{id}/pins/{id} | write | discord | Pin a Discord message. |
| POST | v1/discord/channels/{id}/threads | write | discord | Create a Discord public thread. |
| POST | v1/discord/dms | write | discord | Send a Discord Direct Message. |
| GET | v1/discord/guilds/{id}/events | read | discord | List Discord scheduled events. |
| POST | v1/discord/guilds/{id}/events | write | discord | Create a Discord scheduled event. |
| DELETE | v1/discord/guilds/{id}/events/{id} | write | discord | Delete a Discord scheduled event. |
| GET | v1/discord/guilds/{id}/events/{id} | read | discord | Get a Discord scheduled event. |
| PATCH | v1/discord/guilds/{id}/events/{id} | write | discord | Update a Discord scheduled event. |
| GET | v1/discord/guilds/{id}/members | read | discord | List Discord guild members. |
| GET | v1/discord/guilds/{id}/members/search | read | discord | Search Discord guild members. |
| GET | v1/discord/guilds/{id}/members/{id} | read | discord | Get a Discord guild member. |
| DELETE | v1/discord/guilds/{id}/members/{id}/roles/{id} | write | discord | Remove a role from a guild member. |
| PUT | v1/discord/guilds/{id}/members/{id}/roles/{id} | write | discord | Assign a role to a guild member. |
| GET | v1/discord/guilds/{id}/roles | read | discord | List Discord guild roles. |
| POST | v1/discord/guilds/{id}/roles | write | discord | Create a Discord guild role. |
| DELETE | v1/discord/guilds/{id}/roles/{id} | write | discord | Delete a Discord guild role. |
| PATCH | v1/discord/guilds/{id}/roles/{id} | write | discord | Edit a Discord guild role. |
| GET | v1/email/attachments/{id} | read | email | Download an attachment. |
| GET | v1/email/drafts | read | email | List drafts. |
| POST | v1/email/drafts | write | email | Create a draft. |
| DELETE | v1/email/drafts/{id} | write | email | Delete a draft. |
| GET | v1/email/drafts/{id} | read | email | Get a draft. |
| PATCH | v1/email/drafts/{id} | write | email | Update a draft. |
| POST | v1/email/drafts/{id}/send | write | email | Send a draft. |
| GET | v1/email/folders | read | email | List mailbox folders. |
| POST | v1/email/imap/accounts | write | email | Connect an IMAP mailbox. |
| POST | v1/email/imap/discover | write | email | Find the mail settings for an address. |
| GET | v1/email/labels | read | email | List labels. |
| POST | v1/email/labels | write | email | Create a label. |
| DELETE | v1/email/labels/{id} | write | email | Delete a label. |
| GET | v1/email/messages | read | email | List email messages. |
| POST | v1/email/messages | write | email | Send an email. |
| GET | v1/email/messages/scheduled | read | email | List scheduled emails. |
| DELETE | v1/email/messages/scheduled/{id} | write | email | Cancel a scheduled email. |
| GET | v1/email/messages/scheduled/{id} | read | email | Get a scheduled email. |
| DELETE | v1/email/messages/{id} | write | email | Move a message to trash. |
| GET | v1/email/messages/{id} | read | email | Get an email message. |
| PATCH | v1/email/messages/{id} | write | email | Mark read or starred, label, or move a message. |
| POST | v1/email/messages/{id}/forward | write | email | Forward a message. |
| POST | v1/email/messages/{id}/reply | write | email | Reply to a message. |
| GET | v1/email/send-as | read | email | List send-as addresses. |
| POST | v1/email/send-as | write | email | Declare a send-as address. |
| DELETE | v1/email/send-as/{id} | write | email | Remove a declared send-as address. |
| GET | v1/email/shared-mailboxes | read | email | List shared mailboxes. |
| POST | v1/email/shared-mailboxes | write | email | Add a shared mailbox. |
| GET | v1/email/signatures | read | email | List signatures. |
| POST | v1/email/signatures | write | email | Create a signature. |
| POST | v1/email/signatures/import | write | email | Import Gmail signatures. |
| DELETE | v1/email/signatures/{id} | write | email | Delete a signature. |
| GET | v1/email/signatures/{id} | read | email | Get a signature. |
| PATCH | v1/email/signatures/{id} | write | email | Update a signature. |
| GET | v1/email/threads | read | email | List email threads. |
| GET | v1/email/threads/{id} | read | email | Get an email thread with its messages. |
| PATCH | v1/email/threads/{id} | write | email | Update every message in a thread. |
| POST | v1/feedback | write | feedback | Submit feedback. |
| GET | v1/files | read | files | List files in a folder or search the drive. |
| POST | v1/files | write | files | Upload a file. |
| POST | v1/files/folders | write | files | Create a folder. |
| POST | v1/files/picker-sessions | write | files | Create a hosted Google Picker session. |
| DELETE | v1/files/{id} | write | files | Move a file to the trash. |
| GET | v1/files/{id} | read | files | Get a file or folder. |
| PATCH | v1/files/{id} | write | files | Rename or move a file. |
| GET | v1/files/{id}/download | read | files | Download a file. |
| GET | v1/files/{id}/share-link | write | files | Get an anyone-with-the-link share link. Kept out of read: grants anyone with the link read access to the file on the storage provider, and returns the link. |
| GET | v1/accounts/{id}/gmb-attribute-metadata | read | gmb attributes | Get attribute metadata. |
| GET | v1/accounts/{id}/gmb-attributes | read | gmb attributes | Get attributes. |
| PUT | v1/accounts/{id}/gmb-attributes | write | gmb attributes | Update attributes. |
| GET | v1/accounts/{id}/gmb-food-menus | read | gmb food menus | Get food menus. |
| PUT | v1/accounts/{id}/gmb-food-menus | write | gmb food menus | Update food menus. |
| GET | v1/accounts/{id}/gmb-location-details | read | gmb location details | Get location details. |
| PUT | v1/accounts/{id}/gmb-location-details | write | gmb location details | Update location details. |
| DELETE | v1/accounts/{id}/gmb-media | write | gmb media | Delete photo. |
| GET | v1/accounts/{id}/gmb-media | read | gmb media | List media. |
| POST | v1/accounts/{id}/gmb-media | write | gmb media | Upload photo. |
| DELETE | v1/accounts/{id}/gmb-place-actions | write | gmb place actions | Delete action link. |
| GET | v1/accounts/{id}/gmb-place-actions | read | gmb place actions | List action links. |
| PATCH | v1/accounts/{id}/gmb-place-actions | write | gmb place actions | Update action link. |
| POST | v1/accounts/{id}/gmb-place-actions | write | gmb place actions | Create action link. |
| GET | v1/accounts/{id}/gmb-reviews | read | gmb reviews | Get reviews. |
| POST | v1/accounts/{id}/gmb-reviews/batch | write | gmb reviews | Batch get reviews. |
| GET | v1/accounts/{id}/gmb-reviews/{id} | read | gmb reviews | Get a review. |
| DELETE | v1/accounts/{id}/gmb-reviews/{id}/reply | write | gmb reviews | Delete a review reply. |
| POST | v1/accounts/{id}/gmb-reviews/{id}/reply | write | gmb reviews | Reply to a review. |
| GET | v1/accounts/{id}/gmb-services | read | gmb services | Get services. |
| PUT | v1/accounts/{id}/gmb-services | write | gmb services | Replace services. |
| GET | v1/accounts/{id}/gmb-verifications | read | gmb verifications | Get verification state. |
| POST | v1/accounts/{id}/gmb-verifications | write | gmb verifications | Start a verification. |
| POST | v1/accounts/{id}/gmb-verifications/options | write | gmb verifications | Fetch verification options. |
| POST | v1/accounts/{id}/gmb-verifications/{id}/complete | write | gmb verifications | Complete a verification. |
| GET | v1/imessage/audience | read | imessage | List iMessage audience. |
| POST | v1/imessage/audience/subscription | write | imessage | Subscribe or opt out an iMessage contact. |
| POST | v1/imessage/groups | write | imessage | Start an iMessage group chat. |
| GET | v1/imessage/groups/{id} | read | imessage | Get an iMessage group. |
| PATCH | v1/imessage/groups/{id} | write | imessage | Rename an iMessage group or change its photo. |
| DELETE | v1/imessage/groups/{id}/participants | write | imessage | Remove a participant from an iMessage group. |
| POST | v1/imessage/groups/{id}/participants | write | imessage | Add a participant to an iMessage group. |
| GET | v1/imessage/sandbox/contacts | read | imessage | List iMessage sandbox contacts. |
| POST | v1/imessage/sandbox/contacts | write | imessage | Add an iMessage sandbox contact. |
| DELETE | v1/imessage/sandbox/contacts/{id} | write | imessage | Remove an iMessage sandbox contact. |
| GET | v1/imessage/senders | read | imessage | List iMessage senders. |
| POST | v1/imessage/senders | write | imessage | Register an iMessage sender. |
| GET | v1/imessage/senders/available-numbers | read | imessage | List instantly available iMessage numbers. |
| POST | v1/imessage/senders/available-numbers/{id}/reserve | write | imessage | Reserve an available iMessage number. |
| GET | v1/imessage/senders/order | read | imessage | List iMessage sender orders. |
| POST | v1/imessage/senders/order | write | imessage | Order a new iMessage sender. |
| DELETE | v1/imessage/senders/{id} | write | imessage | Cancel an iMessage sender. |
| GET | v1/imessage/senders/{id} | read | imessage | Get iMessage sender status. |
| PATCH | v1/imessage/senders/{id} | write | imessage | Update an iMessage sender. |
| POST | v1/imessage/senders/{id}/opt-in-links | write | imessage | Create a tracked iMessage opt-in link. |
| GET | v1/analytics/inbox/conversations | read | inbox analytics | List conversation analytics. |
| GET | v1/analytics/inbox/conversations/{id} | read | inbox analytics | Get conversation analytics. |
| GET | v1/analytics/inbox/heatmap | read | inbox analytics | Get day × hour heatmap. |
| GET | v1/analytics/inbox/response-time | read | inbox analytics | Get inbox response-time stats. |
| GET | v1/analytics/inbox/source-breakdown | read | inbox analytics | Get inbox source breakdown. |
| GET | v1/analytics/inbox/top-accounts | read | inbox analytics | Get top accounts by inbox volume. |
| GET | v1/analytics/inbox/volume | read | inbox analytics | Get inbox messaging volume. |
| GET | v1/accounts/{id}/instagram/audio | read | instagram | Search Instagram audio. |
| GET | v1/accounts/{id}/instagram/audio/{id} | read | instagram | Get Instagram audio metadata. |
| GET | v1/accounts/{id}/instagram/business-discovery | read | instagram | Look up a public Instagram Business account. |
| GET | v1/accounts/{id}/instagram/hashtag-search | read | instagram | Search public Instagram media by hashtag. |
| GET | v1/accounts/{id}/instagram/live-media | read | instagram | List the live broadcasts of an Instagram account. |
| GET | v1/accounts/{id}/instagram/media/{id}/collaborators | read | instagram | List the collaborators of an Instagram post. |
| GET | v1/accounts/{id}/instagram/mentions/comments/{id} | read | instagram | Get a comment that mentions an Instagram account. |
| GET | v1/accounts/{id}/instagram/mentions/media/{id} | read | instagram | Get a post that mentions an Instagram account in its caption. |
| GET | v1/accounts/{id}/instagram/publishing-limit | read | instagram | Get Instagram publishing limit. |
| GET | v1/accounts/{id}/instagram/stories | read | instagram | List active Instagram stories. |
| GET | v1/accounts/{id}/instagram/stories/{id}/insights | read | instagram | Get Instagram story insights. |
| GET | v1/accounts/{id}/instagram/tags | read | instagram | List the posts an Instagram account is tagged in. |
| POST | v1/invite/tokens | write | invites | Create invite token. |
| POST | v1/ads/lead-forms | write | lead gen | Create a lead form. |
| DELETE | v1/ads/lead-forms/{id} | write | lead gen | Archive a lead form. |
| DELETE | v1/ads/lead-forms/{id}/test-leads | write | lead gen | Delete a test lead. |
| POST | v1/ads/lead-forms/{id}/test-leads | write | lead gen | Create a test lead. |
| DELETE | v1/ads/leads/{id} | write | lead gen | Delete a Meta lead. |
| PATCH | v1/ads/leads/{id} | write | lead gen | Update a lead’s status. |
| POST | v1/leads | write | lead gen | Create a lead from your own form. |
| GET | v1/ledger/balances | read | ledger | Get ledger balances. |
| GET | v1/ledger/entries | read | ledger | List ledger entries. |
| GET | v1/accounts/{id}/linkedin-mentions | read | linkedin mentions | Resolve LinkedIn mention. |
| GET | v1/logs | read | logs | List activity logs. |
| POST | v1/media/prepare | write | media | Prepare media for a platform. |
| POST | v1/media/presign | write | media | Get upload URL. |
| GET | v1/inbox/mentions | read | mentions | List mentions. |
| POST | v1/inbox/mentions/reply | write | mentions | Reply to a mention. |
| GET | v1/inbox/conversations | read | messages | List conversations. |
| POST | v1/inbox/conversations | write | messages | Create conversation. |
| GET | v1/inbox/conversations/search | read | messages | Search conversations. |
| DELETE | v1/inbox/conversations/{id} | write | messages | Delete conversation. |
| GET | v1/inbox/conversations/{id} | read | messages | Get conversation. |
| PUT | v1/inbox/conversations/{id} | write | messages | Update conversation status. |
| POST | v1/inbox/conversations/{id}/accept | write | messages | Accept a message request. |
| GET | v1/inbox/conversations/{id}/labels | read | messages | List the labels on a conversation. |
| POST | v1/inbox/conversations/{id}/labels | write | messages | Add a label to a conversation. |
| DELETE | v1/inbox/conversations/{id}/labels/{id} | write | messages | Remove a label from a conversation. |
| GET | v1/inbox/conversations/{id}/messages | read | messages | List messages. |
| POST | v1/inbox/conversations/{id}/messages | write | messages | Send message. |
| DELETE | v1/inbox/conversations/{id}/messages/{id} | write | messages | Delete message. |
| PATCH | v1/inbox/conversations/{id}/messages/{id} | write | messages | Edit message. |
| GET | v1/inbox/conversations/{id}/messages/{id}/attachments/{id} | read | messages | Resolve message attachment. |
| DELETE | v1/inbox/conversations/{id}/messages/{id}/reactions | write | messages | Remove reaction. |
| POST | v1/inbox/conversations/{id}/messages/{id}/reactions | write | messages | Add reaction. |
| GET | v1/inbox/conversations/{id}/messenger-contact | read | messages | Get a Messenger contact’s language, time zone and gender. |
| POST | v1/inbox/conversations/{id}/read | write | messages | Mark a conversation as read. |
| POST | v1/inbox/conversations/{id}/thread-control | write | messages | Change who answers a conversation (handover). |
| POST | v1/inbox/conversations/{id}/typing | write | messages | Send typing indicator. |
| GET | v1/inbox/labels | read | messages | List the Page’s conversation labels. |
| POST | v1/inbox/labels | write | messages | Create a conversation label. |
| DELETE | v1/inbox/labels/{id} | write | messages | Delete a conversation label. |
| GET | v1/inbox/unread-count | read | messages | Count unread conversations. |
| POST | v1/media/upload-direct | write | messages | Upload media file. |
| POST | v1/ads/call | write | messaging ads | Create Click-to-Call ad. |
| POST | v1/ads/ctwa | write | messaging ads | Create CTWA ad (deprecated). |
| POST | v1/ads/messaging | write | messaging ads | Create messaging ad. |
| GET | v1/metrics/accounts | read | metrics | Read follower and post totals per account, platform or scope over time. |
| GET | v1/metrics/ad-accounts | read | metrics | Read the uploaded results summed across ad accounts. |
| GET | v1/metrics/ad-sets | read | metrics | Read the delivery metrics of ad sets over a window. |
| GET | v1/metrics/ads | read | metrics | Read ad metrics by id, or one ad day by day with breakdowns. |
| GET | v1/metrics/campaigns | read | metrics | Read the delivery metrics or the uploaded results of each campaign over a window. |
| GET | v1/metrics/catalog | read | metrics | List the metrics, groupings and limits of each metrics endpoint. |
| GET | v1/metrics/inbox | read | metrics | Read message volume and response times. |
| GET | v1/metrics/insights | read | metrics | Read live account or post insights from the platform. |
| POST | v1/metrics/platform-queries/google-ads | write | metrics | Run a Google Ads Query Language search on one customer. |
| POST | v1/metrics/platform-queries/google-analytics | write | metrics | Run a GA4 standard or realtime report on one property. |
| POST | v1/metrics/platform-queries/meta-ads | write | metrics | Run a Meta Marketing API insights query on one ad account. |
| POST | v1/metrics/platform-queries/tiktok-ads | write | metrics | Run a TikTok Marketing API report on one advertiser. |
| GET | v1/metrics/posts | read | metrics | Read post metrics by id, day by day, as a list, or grouped. |
| GET | v1/phone-numbers | read | phone numbers | List phone numbers. |
| GET | v1/phone-numbers/availability | read | phone numbers | Check country availability. |
| GET | v1/phone-numbers/available | read | phone numbers | Search available numbers. |
| GET | v1/phone-numbers/claims/{id} | read | phone numbers | Resolve a number claim. |
| GET | v1/phone-numbers/countries | read | phone numbers | List offerable number countries. |
| GET | v1/phone-numbers/kyc | read | phone numbers | Get KYC form spec. |
| POST | v1/phone-numbers/kyc | write | phone numbers | Submit KYC. |
| GET | v1/phone-numbers/kyc/document/{id} | read | phone numbers | View a KYC document on file. |
| POST | v1/phone-numbers/kyc/review-packet | write | phone numbers | Pre-review a KYC packet. |
| POST | v1/phone-numbers/kyc/share | write | phone numbers | Create a hosted KYC link. |
| POST | v1/phone-numbers/kyc/upload-document | write | phone numbers | Upload a KYC document. |
| POST | v1/phone-numbers/kyc/validate-address | write | phone numbers | Pre-validate KYC address. |
| GET | v1/phone-numbers/port-in | read | phone numbers | List port-in orders. |
| POST | v1/phone-numbers/port-in | write | phone numbers | Port numbers in. |
| POST | v1/phone-numbers/port-in/check | write | phone numbers | Check portability. |
| GET | v1/phone-numbers/port-in/claims/{id} | read | phone numbers | Resolve a port claim. |
| POST | v1/phone-numbers/port-in/documents | write | phone numbers | Upload a porting document. |
| GET | v1/phone-numbers/port-in/requirements | read | phone numbers | Country porting requirements. |
| DELETE | v1/phone-numbers/port-in/{id} | write | phone numbers | Cancel a port-in. |
| GET | v1/phone-numbers/port-in/{id}/requirements | read | phone numbers | A port-in order’s pending requirements. |
| POST | v1/phone-numbers/purchase | write | phone numbers | Purchase phone number. |
| GET | v1/phone-numbers/stock-watches | read | phone numbers | List stock watches. |
| POST | v1/phone-numbers/stock-watches | write | phone numbers | Watch an out-of-stock country. |
| DELETE | v1/phone-numbers/stock-watches/{id} | write | phone numbers | Stop watching a country. |
| DELETE | v1/phone-numbers/{id} | write | phone numbers | Release phone number. |
| GET | v1/phone-numbers/{id} | read | phone numbers | Get phone number. |
| GET | v1/phone-numbers/{id}/remediate | read | phone numbers | Get declined requirements. |
| POST | v1/phone-numbers/{id}/remediate | write | phone numbers | Resubmit a declined number. |
| POST | v1/phone-numbers/{id}/remediate/reply | write | phone numbers | Reply to the regulatory reviewer. |
| POST | v1/phone-numbers/{id}/remediate/respond | write | phone numbers | Respond to the regulatory reviewer (message + corrections). |
| POST | v1/phone-numbers/{id}/whatsapp/request-code | write | phone numbers | Request the WhatsApp verification code for a number. |
| GET | v1/posts | read | posts | List posts. |
| POST | v1/posts | write | posts | Create post. |
| POST | v1/posts/bulk-upload | write | posts | Bulk upload from CSV. |
| DELETE | v1/posts/{id} | write | posts | Delete post. |
| GET | v1/posts/{id} | read | posts | Get post. |
| PUT | v1/posts/{id} | write | posts | Update post. |
| POST | v1/posts/{id}/comments-enabled | write | posts | Turn comments on or off. |
| POST | v1/posts/{id}/edit | write | posts | Edit published post. |
| POST | v1/posts/{id}/pin | write | posts | Pin post. |
| POST | v1/posts/{id}/retry | write | posts | Retry failed post. |
| POST | v1/posts/{id}/review | write | posts | Approve or reject a post. |
| POST | v1/posts/{id}/unpin | write | posts | Unpin post. |
| POST | v1/posts/{id}/unpublish | write | posts | Unpublish post. |
| POST | v1/posts/{id}/update-metadata | write | posts | Update post metadata. |
| POST | v1/ads/catalogs | write | product catalogs | Create a Meta product catalog. |
| DELETE | v1/ads/catalogs/{id} | write | product catalogs | Delete a product catalog. |
| POST | v1/ads/catalogs/{id}/feeds | write | product catalogs | Create a product feed. |
| POST | v1/ads/catalogs/{id}/feeds/{id}/uploads | write | product catalogs | Fetch a feed file now. |
| POST | v1/ads/catalogs/{id}/product-sets | write | product catalogs | Create a product set. |
| DELETE | v1/ads/catalogs/{id}/product-sets/{id} | write | product catalogs | Delete a product set. |
| PUT | v1/ads/catalogs/{id}/product-sets/{id} | write | product catalogs | Update a product set. |
| POST | v1/ads/catalogs/{id}/products | write | product catalogs | Add a product to a catalog. |
| POST | v1/ads/catalogs/{id}/products/batch | write | product catalogs | Create, update or delete products in bulk. |
| DELETE | v1/ads/catalogs/{id}/products/{id} | write | product catalogs | Delete a product. |
| PUT | v1/ads/catalogs/{id}/products/{id} | write | product catalogs | Update a product. |
| GET | v1/accounts/{id}/products | read | products | List products. |
| GET | v1/accounts/{id}/products/{id} | read | products | Get a product. |
| PATCH | v1/accounts/{id}/products/{id} | write | products | Update a product. |
| GET | v1/profiles | read | profiles | List profiles. |
| POST | v1/profiles | write | profiles | Create profile. |
| DELETE | v1/profiles/{id} | write | profiles | Delete profile. |
| GET | v1/profiles/{id} | read | profiles | Get profile. |
| PUT | v1/profiles/{id} | write | profiles | Update profile. |
| GET | v1/profiles/{id}/limits | read | profiles | Get profile call limits. |
| GET | v1/queue/next-slot | read | queue | Get next available slot. |
| GET | v1/queue/preview | read | queue | Preview upcoming slots. |
| DELETE | v1/queue/slots | write | queue | Delete schedule. |
| GET | v1/queue/slots | read | queue | List schedules. |
| POST | v1/queue/slots | write | queue | Create schedule. |
| PUT | v1/queue/slots | write | queue | Update schedule. |
| GET | v1/rcs/agents | read | rcs | List RCS agents. |
| POST | v1/rcs/agents | write | rcs | Request an RCS agent. |
| DELETE | v1/rcs/agents/{id} | write | rcs | Deactivate an RCS agent. |
| GET | v1/rcs/agents/{id} | read | rcs | Get an RCS agent. |
| PATCH | v1/rcs/agents/{id} | write | rcs | Update an RCS agent. |
| POST | v1/rcs/agents/{id}/launch-request | write | rcs | Send the launch filing. |
| GET | v1/rcs/agents/{id}/test-devices | read | rcs | List RCS test phones. |
| POST | v1/rcs/agents/{id}/test-devices | write | rcs | Invite an RCS test phone. |
| DELETE | v1/rcs/agents/{id}/test-devices/{id} | write | rcs | Remove an RCS test phone. |
| POST | v1/rcs/assets | write | rcs | Upload an RCS logo or banner. |
| GET | v1/rcs/brands | read | rcs | List RCS brands. |
| GET | v1/rcs/capabilities | read | rcs | Check RCS capability. |
| POST | v1/rcs/messages | write | rcs | Send an RCS message. |
| POST | v1/ads/rf-predictions | write | reach and frequency | Create reach-frequency prediction. |
| DELETE | v1/ads/rf-predictions/{id} | write | reach and frequency | Cancel reach-frequency booking. |
| POST | v1/ads/rf-predictions/{id}/reserve | write | reach and frequency | Reserve reach-frequency inventory. |
| GET | v1/reddit/comments/{id} | read | reddit search | Get the comments of a Reddit post. |
| GET | v1/reddit/feed | read | reddit search | Get subreddit feed. |
| GET | v1/reddit/search | read | reddit search | Search posts. |
| GET | v1/inbox/reviews | read | reviews | List reviews. |
| DELETE | v1/inbox/reviews/{id}/reply | write | reviews | Delete review reply. |
| POST | v1/inbox/reviews/{id}/reply | write | reviews | Reply to review. |
| GET | v1/sequences | read | sequences | List sequences. |
| POST | v1/sequences | write | sequences | Create sequence. |
| DELETE | v1/sequences/{id} | write | sequences | Delete sequence. |
| GET | v1/sequences/{id} | read | sequences | Get sequence with steps. |
| PATCH | v1/sequences/{id} | write | sequences | Update sequence. |
| POST | v1/sequences/{id}/activate | write | sequences | Activate sequence. |
| POST | v1/sequences/{id}/enroll | write | sequences | Enroll contacts in a sequence. |
| DELETE | v1/sequences/{id}/enroll/{id} | write | sequences | Unenroll contact. |
| GET | v1/sequences/{id}/enrollments | read | sequences | List enrollments for a sequence. |
| POST | v1/sequences/{id}/pause | write | sequences | Pause sequence. |
| GET | v1/accounts/{id}/slack-members | read | slack | List Slack workspace members. |
| DELETE | v1/phone-numbers/{id}/sms | write | sms | Disable SMS on a number. |
| POST | v1/phone-numbers/{id}/sms | write | sms | Enable SMS on a number. |
| POST | v1/phone-numbers/{id}/sms/reuse-registration | write | sms | Add number to SMS registration. |
| GET | v1/sms/lookup | read | sms | Look up carrier + line type. |
| POST | v1/sms/messages | write | sms | Send an SMS/MMS. |
| POST | v1/sms/opt-in-proof | write | sms | Upload opt-in form proof. |
| DELETE | v1/sms/opt-outs | write | sms | Remove an SMS opt-out. |
| GET | v1/sms/opt-outs | read | sms | List SMS opt-outs. |
| POST | v1/sms/opt-outs | write | sms | Record an SMS opt-out. |
| GET | v1/sms/registrations | read | sms | List carrier registrations. |
| POST | v1/sms/registrations | write | sms | Start a carrier registration. |
| POST | v1/sms/registrations/preflight | write | sms | Pre-check a carrier registration. |
| POST | v1/sms/registrations/share | write | sms | Create a registration share link. |
| DELETE | v1/sms/registrations/{id} | write | sms | Deactivate a brand/campaign registration. |
| GET | v1/sms/registrations/{id} | read | sms | Get a carrier registration. |
| POST | v1/sms/registrations/{id}/appeal | write | sms | Appeal a rejected campaign. |
| POST | v1/sms/registrations/{id}/opt-in-proof | write | sms | Upload opt-in form proof for an appeal. |
| POST | v1/sms/registrations/{id}/resend-otp | write | sms | Re-send the sole-prop OTP. |
| POST | v1/sms/registrations/{id}/respond | write | sms | Reply to a change request. |
| POST | v1/sms/registrations/{id}/verify-otp | write | sms | Submit the sole-prop OTP. |
| GET | v1/sms/sender-ids | read | sms | List alphanumeric sender IDs. |
| POST | v1/sms/sender-ids | write | sms | Create an alphanumeric sender ID. |
| POST | v1/sms/sender-ids/limit-request | write | sms | Request a higher sender ID daily limit. |
| DELETE | v1/sms/sender-ids/{id} | write | sms | Delete an alphanumeric sender ID. |
| GET | v1/support/runs | read | support assistant | List a thread’s support answers. |
| POST | v1/support/runs | write | support assistant | Ask a support question. |
| GET | v1/support/runs/{id} | read | support assistant | Get a support answer. |
| GET | v1/tracking-links | read | tracking links | List tracking links. |
| POST | v1/tracking-links | write | tracking links | Create a tracking link. |
| DELETE | v1/tracking-links/{id} | write | tracking links | Delete a tracking link. |
| GET | v1/tracking-links/{id} | read | tracking links | Get a tracking link. |
| PATCH | v1/tracking-links/{id} | write | tracking links | Update a tracking link. |
| POST | v1/tracking-links/{id}/rotate-postback-token | write | tracking links | Rotate a tracking link’s postback URL. |
| GET | v1/tracking-links/{id}/stats | read | tracking links | Get a tracking link’s results. |
| GET | v1/accounts/{id}/tracking-tags | read | tracking tags | List tracking tags. |
| POST | v1/accounts/{id}/tracking-tags | write | tracking tags | Create a tracking tag. |
| GET | v1/accounts/{id}/tracking-tags/{id} | read | tracking tags | Get a tracking tag. |
| PATCH | v1/accounts/{id}/tracking-tags/{id} | write | tracking tags | Update a tracking tag. |
| GET | v1/accounts/{id}/tracking-tags/{id}/diagnostics | read | tracking tags | Get tag diagnostics. |
| GET | v1/accounts/{id}/tracking-tags/{id}/events | read | tracking tags | List conversion events. |
| POST | v1/accounts/{id}/tracking-tags/{id}/events | write | tracking tags | Create a conversion event. |
| DELETE | v1/accounts/{id}/tracking-tags/{id}/events/{id} | write | tracking tags | Delete a conversion event. |
| PATCH | v1/accounts/{id}/tracking-tags/{id}/events/{id} | write | tracking tags | Update a conversion event. |
| DELETE | v1/accounts/{id}/tracking-tags/{id}/install | write | tracking tags | Remove from a Shopify, WordPress, Wix or Webflow site. |
| GET | v1/accounts/{id}/tracking-tags/{id}/install | read | tracking tags | Get store install status. |
| POST | v1/accounts/{id}/tracking-tags/{id}/install | write | tracking tags | Install on a Shopify, WordPress, Wix or Webflow site. |
| GET | v1/accounts/{id}/tracking-tags/{id}/partners | read | tracking tags | List partner businesses of a tag. |
| DELETE | v1/accounts/{id}/tracking-tags/{id}/shared-accounts | write | tracking tags | Stop sharing with an account. |
| GET | v1/accounts/{id}/tracking-tags/{id}/shared-accounts | read | tracking tags | List accounts it is shared with. |
| POST | v1/accounts/{id}/tracking-tags/{id}/shared-accounts | write | tracking tags | Share with an ad account. |
| GET | v1/accounts/{id}/tracking-tags/{id}/stats | read | tracking tags | Get aggregated event stats. |
| GET | v1/accounts/{id}/tracking-tags/{id}/users | read | tracking tags | List tag users. |
| POST | v1/accounts/{id}/tracking-tags/{id}/users | write | tracking tags | Assign a user to a tag. |
| DELETE | v1/accounts/{id}/tracking-tags/{id}/users/{id} | write | tracking tags | Remove a user from a tag. |
| PATCH | v1/ads/{id}/tracking-tags | write | tracking tags | Set ad tracking tags. |
| GET | v1/balance | read | treasury | Get balance. |
| GET | v1/balance/auto-recharge | read | treasury | Get auto top-up settings. |
| PATCH | v1/balance/auto-recharge | write | treasury | Update auto top-up settings. |
| GET | v1/balance/top-ups | read | treasury | List top-ups. |
| POST | v1/balance/top-ups | write | treasury | Add funds. |
| POST | v1/balance/top-ups/preview | write | treasury | Preview a top-up’s tax. |
| POST | v1/balance/top-ups/{id}/cancel | write | treasury | Cancel a top-up. |
| POST | v1/balance/top-ups/{id}/confirm | write | treasury | Confirm a top-up. |
| GET | v1/balance/top-ups/{id}/invoice | read | treasury | Get a top-up invoice. |
| GET | v1/balance/top-ups/{id}/receipt | read | treasury | Get a top-up receipt. |
| GET | v1/balance/top-ups/{id}/statement | read | treasury | Get a top-up invoice (alias). |
| GET | v1/payees | read | treasury | List payees. |
| POST | v1/payees/{id}/onboarding-link | write | treasury | Create a payee onboarding link. |
| GET | v1/payout-batches/{id} | read | treasury | Get a payout batch. |
| POST | v1/payout-batches/{id}/cancel | write | treasury | Cancel an unpaid payout batch. |
| POST | v1/payout-batches/{id}/confirm | write | treasury | Confirm a payout batch payment. |
| GET | v1/transfers | read | treasury | List transfers. |
| POST | v1/transfers | write | treasury | Create a transfer (removed). |
| GET | v1/transfers/{id} | read | treasury | Get a transfer. |
| DELETE | v1/twitter/bookmark | write | twitter engagement | Remove bookmark. |
| POST | v1/twitter/bookmark | write | twitter engagement | Bookmark a tweet. |
| DELETE | v1/twitter/follow | write | twitter engagement | Unfollow a user. |
| POST | v1/twitter/follow | write | twitter engagement | Follow a user. |
| DELETE | v1/twitter/retweet | write | twitter engagement | Undo retweet. |
| POST | v1/twitter/retweet | write | twitter engagement | Retweet a post. |
| GET | v1/twitter/search | read | twitter engagement | Search recent tweets. |
| GET | v1/twitter/tweet | read | twitter engagement | Look up a tweet. |
| GET | v1/billing | read | usage | Account billing snapshot (plan, cycle, balance, caps, status). |
| GET | v1/billing/x-pricing | read | usage | Get X API pricing table. |
| GET | v1/usage | read | usage | Usage snapshot (default) or billed-spend metering (with params). |
| GET | v1/usage-stats | read | usage | Get plan and usage snapshot (plan, limits, payment status). |
| GET | v1/usage/calls | read | usage | Calling usage and cost. |
| GET | v1/usage/sms | read | usage | SMS usage (volumes). |
| GET | v1/users | read | users | List users. |
| GET | v1/users/me | read | users | Get the current user. |
| DELETE | v1/users/{id} | write | users | Remove member. |
| GET | v1/users/{id} | read | users | Get user. |
| POST | v1/tools/validate/media | write | validate | Validate media URL. |
| POST | v1/tools/validate/post | write | validate | Validate post content. |
| POST | v1/tools/validate/post-length | write | validate | Validate character count. |
| GET | v1/tools/validate/subreddit | read | validate | Check subreddit existence. |
| POST | v1/verify/verifications | write | verify | Send a verification code. |
| GET | v1/verify/verifications/{id} | read | verify | Get a verification. |
| POST | v1/verify/verifications/{id}/check | write | verify | Check a verification code. |
| GET | v1/phone-numbers/sip-trunks | read | voice | List SIP trunks. |
| POST | v1/phone-numbers/sip-trunks | write | voice | Create a SIP trunk. |
| DELETE | v1/phone-numbers/sip-trunks/{id} | write | voice | Delete a SIP trunk. |
| GET | v1/phone-numbers/sip-trunks/{id} | read | voice | Get a SIP trunk. |
| POST | v1/phone-numbers/sip-trunks/{id}/rotate-credentials | write | voice | Rotate a SIP trunk’s password. |
| DELETE | v1/phone-numbers/{id}/sip-trunk | write | voice | Detach a number from its SIP trunk. |
| POST | v1/phone-numbers/{id}/sip-trunk | write | voice | Attach a number to a SIP trunk. |
| DELETE | v1/phone-numbers/{id}/voice | write | voice | Disable phone calling on a number. |
| POST | v1/phone-numbers/{id}/voice | write | voice | Enable phone calling on a number. |
| GET | v1/voice/calls | read | voice | List phone calls. |
| POST | v1/voice/calls | write | voice | Place an outbound phone call. |
| GET | v1/voice/calls/estimate | read | voice | Estimate call cost. |
| POST | v1/voice/calls/web | write | voice | Mint a browser softphone session. |
| POST | v1/voice/calls/web/dial | write | voice | Dial from the browser softphone. |
| POST | v1/voice/calls/web/inbound | write | voice | Register a browser to receive calls. |
| GET | v1/voice/calls/{id} | read | voice | Get a phone call. |
| POST | v1/voice/calls/{id}/end | write | voice | Hang up a live call. |
| GET | v1/voice/calls/{id}/recording | read | voice | Get a call recording. |
| POST | v1/voice/calls/{id}/transfer | write | voice | Blind-transfer a live call. |
| GET | v1/webhooks/logs | read | webhooks | List webhook delivery logs. |
| POST | v1/webhooks/logs/redeliver | write | webhooks | Redeliver a webhook event. |
| DELETE | v1/webhooks/settings | write | webhooks | Delete webhook. |
| GET | v1/webhooks/settings | write | webhooks | List webhooks. Kept out of read: can return webhook signing secrets. |
| POST | v1/webhooks/settings | write | webhooks | Create webhook. |
| PUT | v1/webhooks/settings | write | webhooks | Update webhook. |
| POST | v1/webhooks/test | write | webhooks | Send test webhook. |
| POST | v1/accounts/{id}/whatsapp/register | write | whatsapp | Register a connected WhatsApp number on the Cloud API. |
| POST | v1/accounts/{id}/whatsapp/request-code | write | whatsapp | Request a Meta re-verification code for a BYO WhatsApp number. |
| POST | v1/accounts/{id}/whatsapp/verify-code | write | whatsapp | Verify the Meta re-verification code for a BYO WhatsApp number. |
| GET | v1/whatsapp/account-events | read | whatsapp | List account notifications. |
| DELETE | v1/whatsapp/block-users | write | whatsapp | Unblock users. |
| GET | v1/whatsapp/block-users | read | whatsapp | List blocked users. |
| POST | v1/whatsapp/block-users | write | whatsapp | Block users. |
| GET | v1/whatsapp/block-users/status | read | whatsapp | Check if a user is blocked. |
| GET | v1/whatsapp/business-profile | read | whatsapp | Get business profile. |
| POST | v1/whatsapp/business-profile | write | whatsapp | Update business profile. |
| GET | v1/whatsapp/business-profile/display-name | read | whatsapp | Get display name status. |
| POST | v1/whatsapp/business-profile/display-name | write | whatsapp | Request display name change. |
| POST | v1/whatsapp/business-profile/photo | write | whatsapp | Upload profile picture. |
| DELETE | v1/whatsapp/business-profile/username | write | whatsapp | Delete business username. |
| GET | v1/whatsapp/business-profile/username | read | whatsapp | Get business username. |
| POST | v1/whatsapp/business-profile/username | write | whatsapp | Set business username. |
| GET | v1/whatsapp/business-profile/username/suggestions | read | whatsapp | Get username suggestions. |
| DELETE | v1/whatsapp/catalogs | write | whatsapp | Unlink a catalog from a WhatsApp number. |
| GET | v1/whatsapp/catalogs | read | whatsapp | List the catalogs linked to a WhatsApp number. |
| POST | v1/whatsapp/catalogs | write | whatsapp | Link a catalog to a WhatsApp number. |
| GET | v1/whatsapp/commerce-settings | read | whatsapp | Get a number’s commerce settings. |
| PUT | v1/whatsapp/commerce-settings | write | whatsapp | Update a number’s commerce settings. |
| DELETE | v1/whatsapp/conversational-automation | write | whatsapp | Clear ice breakers and commands. |
| GET | v1/whatsapp/conversational-automation | read | whatsapp | Get ice breakers and commands. |
| POST | v1/whatsapp/conversational-automation | write | whatsapp | Set ice breakers and commands. |
| GET | v1/whatsapp/conversions | read | whatsapp | List conversion events. |
| POST | v1/whatsapp/conversions | write | whatsapp | Send WhatsApp conversion event. |
| GET | v1/whatsapp/dataset | read | whatsapp | Get CTWA conversions dataset. |
| POST | v1/whatsapp/dataset | write | whatsapp | Provision CTWA dataset. |
| GET | v1/whatsapp/media/{id} | read | whatsapp | Download WhatsApp media. |
| GET | v1/whatsapp/templates | read | whatsapp | List templates. |
| POST | v1/whatsapp/templates | write | whatsapp | Create template. |
| DELETE | v1/whatsapp/templates/id/{id} | write | whatsapp | Delete template by id. |
| GET | v1/whatsapp/templates/id/{id} | read | whatsapp | Get template by id. |
| PATCH | v1/whatsapp/templates/id/{id} | write | whatsapp | Update template by id. |
| DELETE | v1/whatsapp/templates/{id} | write | whatsapp | Delete template. |
| GET | v1/whatsapp/templates/{id} | read | whatsapp | Get template. |
| PATCH | v1/whatsapp/templates/{id} | write | whatsapp | Update template. |
| GET | v1/whatsapp/wa-groups | read | whatsapp | List active groups. |
| POST | v1/whatsapp/wa-groups | write | whatsapp | Create group. |
| DELETE | v1/whatsapp/wa-groups/{id} | write | whatsapp | Delete group. |
| GET | v1/whatsapp/wa-groups/{id} | read | whatsapp | Get group info. |
| POST | v1/whatsapp/wa-groups/{id} | write | whatsapp | Update group settings. |
| POST | v1/whatsapp/wa-groups/{id}/invite-link | write | whatsapp | Create invite link. |
| DELETE | v1/whatsapp/wa-groups/{id}/join-requests | write | whatsapp | Reject join requests. |
| GET | v1/whatsapp/wa-groups/{id}/join-requests | read | whatsapp | List join requests. |
| POST | v1/whatsapp/wa-groups/{id}/join-requests | write | whatsapp | Approve join requests. |
| DELETE | v1/whatsapp/wa-groups/{id}/participants | write | whatsapp | Remove participants. |
| POST | v1/whatsapp/wa-groups/{id}/participants | write | whatsapp | Add participants. |
| POST | v1/phone-numbers/{id}/whatsapp/caller-id-verification | write | whatsapp calling | Start caller-ID verification for a customer-brought number. |
| POST | v1/phone-numbers/{id}/whatsapp/caller-id-verification/verify | write | whatsapp calling | Confirm the caller-ID verification code. |
| DELETE | v1/phone-numbers/{id}/whatsapp/calling | write | whatsapp calling | Disable calling on a number. |
| GET | v1/phone-numbers/{id}/whatsapp/calling | read | whatsapp calling | Get calling config for a number. |
| PATCH | v1/phone-numbers/{id}/whatsapp/calling | write | whatsapp calling | Update calling config. |
| POST | v1/phone-numbers/{id}/whatsapp/calling | write | whatsapp calling | Enable calling on a number. |
| GET | v1/whatsapp/call-permissions | read | whatsapp calling | Check call permission. |
| GET | v1/whatsapp/calling | read | whatsapp calling | Get calling config for an account. |
| GET | v1/whatsapp/calls | read | whatsapp calling | List call history for an account. |
| POST | v1/whatsapp/calls | write | whatsapp calling | Initiate outbound call. |
| GET | v1/whatsapp/calls/estimate | read | whatsapp calling | Estimate per-minute cost. |
| GET | v1/whatsapp/calls/{id} | read | whatsapp calling | Get a single call. |
| GET | v1/whatsapp/calls/{id}/recording | read | whatsapp calling | Get a call recording. |
| DELETE | v1/whatsapp/phone-numbers/{id}/calling | write | whatsapp calling | Disable calling on a number. |
| PATCH | v1/whatsapp/phone-numbers/{id}/calling | write | whatsapp calling | Update calling config. |
| POST | v1/whatsapp/phone-numbers/{id}/calling | write | whatsapp calling | Enable calling on a number. |
| GET | v1/whatsapp/flow-responses | read | whatsapp flows | List flow responses. |
| GET | v1/whatsapp/flows | read | whatsapp flows | List flows. |
| POST | v1/whatsapp/flows | write | whatsapp flows | Create flow. |
| GET | v1/whatsapp/flows/encryption-key | read | whatsapp flows | Get Flows encryption key status. |
| POST | v1/whatsapp/flows/encryption-key | write | whatsapp flows | Register a Flows encryption key. |
| POST | v1/whatsapp/flows/send | write | whatsapp flows | Send flow message. |
| DELETE | v1/whatsapp/flows/{id} | write | whatsapp flows | Delete flow. |
| GET | v1/whatsapp/flows/{id} | read | whatsapp flows | Get flow. |
| PATCH | v1/whatsapp/flows/{id} | write | whatsapp flows | Update flow. |
| POST | v1/whatsapp/flows/{id}/deprecate | write | whatsapp flows | Deprecate flow. |
| GET | v1/whatsapp/flows/{id}/json | read | whatsapp flows | Get flow JSON asset. |
| PUT | v1/whatsapp/flows/{id}/json | write | whatsapp flows | Upload flow JSON. |
| GET | v1/whatsapp/flows/{id}/preview | read | whatsapp flows | Get flow preview URL. |
| POST | v1/whatsapp/flows/{id}/publish | write | whatsapp flows | Publish flow. |
| GET | v1/whatsapp/flows/{id}/versions | read | whatsapp flows | List flow versions. |
| GET | v1/whatsapp/number-info | read | whatsapp phone numbers | Get number status. |
| GET | v1/whatsapp/phone-numbers | read | whatsapp phone numbers | List phone numbers. |
| GET | v1/whatsapp/phone-numbers/availability | read | whatsapp phone numbers | Check country availability. |
| GET | v1/whatsapp/phone-numbers/available | read | whatsapp phone numbers | Search available numbers. |
| GET | v1/whatsapp/phone-numbers/countries | read | whatsapp phone numbers | List offerable number countries. |
| GET | v1/whatsapp/phone-numbers/kyc | read | whatsapp phone numbers | Get KYC form spec. |
| POST | v1/whatsapp/phone-numbers/kyc | write | whatsapp phone numbers | Submit KYC. |
| POST | v1/whatsapp/phone-numbers/kyc/share | write | whatsapp phone numbers | Create a hosted KYC link. |
| POST | v1/whatsapp/phone-numbers/kyc/upload-document | write | whatsapp phone numbers | Upload a KYC document. |
| POST | v1/whatsapp/phone-numbers/kyc/validate-address | write | whatsapp phone numbers | Pre-validate KYC address. |
| POST | v1/whatsapp/phone-numbers/purchase | write | whatsapp phone numbers | Purchase phone number. |
| DELETE | v1/whatsapp/phone-numbers/{id} | write | whatsapp phone numbers | Release phone number. |
| GET | v1/whatsapp/phone-numbers/{id} | read | whatsapp phone numbers | Get phone number. |
| PATCH | v1/whatsapp/phone-numbers/{id}/profile | write | whatsapp phone numbers | Move a number to another profile. |
| GET | v1/whatsapp/phone-numbers/{id}/remediate | read | whatsapp phone numbers | Get declined requirements. |
| POST | v1/whatsapp/phone-numbers/{id}/remediate | write | whatsapp phone numbers | Resubmit a declined number. |
| GET | v1/whatsapp/pricing-analytics | read | whatsapp phone numbers | Get pricing analytics. |
| GET | v1/whatsapp/sandbox/sessions | read | whatsapp sandbox | List your sandbox sessions. |
| POST | v1/whatsapp/sandbox/sessions | write | whatsapp sandbox | Start a sandbox activation. |
| DELETE | v1/whatsapp/sandbox/sessions/{id} | write | whatsapp sandbox | Revoke a sandbox session. |
| GET | v1/whatsapp/template-library | read | whatsapp templates | Look up a library template. |
| GET | v1/workflows | read | workflows | List workflows. |
| POST | v1/workflows | write | workflows | Create workflow. |
| DELETE | v1/workflows/{id} | write | workflows | Delete workflow. |
| GET | v1/workflows/{id} | read | workflows | Get workflow with graph. |
| PATCH | v1/workflows/{id} | write | workflows | Update workflow. |
| POST | v1/workflows/{id}/activate | write | workflows | Activate workflow. |
| POST | v1/workflows/{id}/duplicate | write | workflows | Duplicate a workflow. |
| GET | v1/workflows/{id}/executions | read | workflows | List workflow runs. |
| POST | v1/workflows/{id}/executions | write | workflows | Manually start a workflow run. |
| GET | v1/workflows/{id}/executions/{id}/events | read | workflows | Get an execution’s timeline. |
| POST | v1/workflows/{id}/pause | write | workflows | Pause workflow. |
| POST | v1/workflows/{id}/take-over | write | workflows | Take over a workflow. |
| POST | v1/workflows/{id}/trigger | write | workflows | Start an API-triggered workflow. |
| GET | v1/workflows/{id}/versions | read | workflows | List a workflow’s version history. |
| GET | v1/workflows/{id}/versions/{id} | read | workflows | Get a specific workflow version. |
| POST | v1/workflows/{id}/versions/{id}/restore | write | workflows | Restore a workflow version. |
| GET | v1/workspaces | read | workspaces | List workspaces. |
| POST | v1/workspaces | write | workspaces | Create workspace. |
| DELETE | v1/workspaces/{id} | write | workspaces | Delete workspace. |
| GET | v1/workspaces/{id} | read | workspaces | Get workspace. |
| PATCH | v1/workspaces/{id} | write | workspaces | Rename workspace. |
| POST | v1/workspaces/{id}/api-keys | write | workspaces | Create workspace key. |
