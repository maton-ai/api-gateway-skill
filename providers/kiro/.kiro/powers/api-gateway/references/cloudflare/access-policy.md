# Cloudflare access policy

An access policy limits which endpoints Cloudflare connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/cloudflare#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Cloudflare: its 351 read-only endpoints, plus deny rules for the 52 write endpoints a read rule would otherwise match. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create cloudflare --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "client/v4/accounts/{id}/abuse-reports/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/access/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/access/**"},
    {"method": "GET", "path": "client/v4/accounts"},
    {"method": "GET", "path": "client/v4/accounts/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/acm/custom_trust_store"},
    {"method": "GET", "path": "client/v4/zones/{id}/acm/custom_trust_store/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/acm/total_tls"},
    {"method": "GET", "path": "client/v4/accounts/{id}/addressing/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/addressing/regional_hostnames"},
    {"method": "GET", "path": "client/v4/zones/{id}/addressing/regional_hostnames/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/agent-memory/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/ai/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/ai-audit/robots"},
    {"method": "GET", "path": "client/v4/accounts/{id}/ai-gateway/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/ai-search/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/ai-security/custom-topics"},
    {"method": "GET", "path": "client/v4/zones/{id}/ai-security/settings"},
    {"method": "GET", "path": "client/v4/accounts/{id}/alerting/**"},
    {"method": "POST", "path": "client/v4/accounts/{id}/analytics/query/{id}/summary"},
    {"method": "POST", "path": "client/v4/accounts/{id}/analytics/query/{id}/timeseries"},
    {"method": "POST", "path": "client/v4/accounts/{id}/analytics/query/{id}/top-n"},
    {"method": "GET", "path": "client/v4/accounts/{id}/analytics/sql"},
    {"method": "POST", "path": "client/v4/accounts/{id}/analytics/sql"},
    {"method": "GET", "path": "client/v4/accounts/{id}/analytics/sql/introspection"},
    {"method": "GET", "path": "client/v4/analytics/sql"},
    {"method": "POST", "path": "client/v4/analytics/sql"},
    {"method": "GET", "path": "client/v4/analytics/sql/introspection"},
    {"method": "GET", "path": "client/v4/zones/{id}/analytics/colos"},
    {"method": "GET", "path": "client/v4/zones/{id}/analytics/dashboard"},
    {"method": "GET", "path": "client/v4/zones/{id}/analytics/latency"},
    {"method": "GET", "path": "client/v4/zones/{id}/analytics/latency/colos"},
    {"method": "GET", "path": "client/v4/accounts/{id}/analytics_engine/sql"},
    {"method": "GET", "path": "client/v4/zones/{id}/api_gateway/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/argo/count_zones_enabled"},
    {"method": "GET", "path": "client/v4/zones/{id}/argo/smart_routing"},
    {"method": "GET", "path": "client/v4/zones/{id}/argo/tiered_caching"},
    {"method": "GET", "path": "client/v4/accounts/{id}/artifacts/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/audit_logs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/autorag/rags/{id}/files"},
    {"method": "GET", "path": "client/v4/accounts/{id}/autorag/rags/{id}/jobs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/autorag/rags/{id}/jobs/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/autorag/rags/{id}/jobs/{id}/logs"},
    {"method": "GET", "path": "client/v4/zones/{id}/available_plans"},
    {"method": "GET", "path": "client/v4/zones/{id}/available_plans/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/available_rate_plans"},
    {"method": "GET", "path": "client/v4/accounts/{id}/basin-catalog/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/billable/usage"},
    {"method": "POST", "path": "client/v4/accounts/{id}/billable/usage"},
    {"method": "GET", "path": "client/v4/accounts/{id}/billable/usage/billable-metrics"},
    {"method": "GET", "path": "client/v4/accounts/{id}/billable-usage"},
    {"method": "GET", "path": "client/v4/accounts/{id}/billable-usage/info"},
    {"method": "GET", "path": "client/v4/accounts/{id}/billing/**"},
    {"method": "GET", "path": "client/v4/billing/rate_plans/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/bot_management"},
    {"method": "GET", "path": "client/v4/zones/{id}/bot_management/feedback"},
    {"method": "GET", "path": "client/v4/accounts/{id}/botnet_feed/asn/{id}/day_report"},
    {"method": "GET", "path": "client/v4/accounts/{id}/botnet_feed/asn/{id}/full_report"},
    {"method": "GET", "path": "client/v4/accounts/{id}/botnet_feed/configs/asn"},
    {"method": "GET", "path": "client/v4/accounts/{id}/brand-protection/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-extension/config"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-extension/config/inventories"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-extension/config/inventories/{id}"},
    {"method": "POST", "path": "client/v4/accounts/{id}/browser-extension/config/logs/extension-events/search"},
    {"method": "POST", "path": "client/v4/accounts/{id}/browser-extension/config/logs/extension-events/timeseries"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-rendering/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/builds/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/cache/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/calls/apps"},
    {"method": "GET", "path": "client/v4/accounts/{id}/calls/apps/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/calls/turn_keys"},
    {"method": "GET", "path": "client/v4/accounts/{id}/calls/turn_keys/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/certificate_authorities/hostname_associations"},
    {"method": "GET", "path": "client/v4/certificates"},
    {"method": "GET", "path": "client/v4/certificates/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/cfd_tunnel/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/challenges/widgets"},
    {"method": "GET", "path": "client/v4/zones/{id}/client_certificates"},
    {"method": "GET", "path": "client/v4/zones/{id}/client_certificates/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/cloud_connector/rules"},
    {"method": "GET", "path": "client/v4/accounts/{id}/cloudforce-one/**"},
    {"method": "POST", "path": "client/v4/accounts/{id}/cloudforce-one/events"},
    {"method": "POST", "path": "client/v4/accounts/{id}/cloudforce-one/requests"},
    {"method": "POST", "path": "client/v4/accounts/{id}/cloudforce-one/requests/priority"},
    {"method": "POST", "path": "client/v4/accounts/{id}/cloudforce-one/requests/{id}/asset"},
    {"method": "POST", "path": "client/v4/accounts/{id}/cloudforce-one/requests/{id}/message"},
    {"method": "POST", "path": "client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/logo/search"},
    {"method": "POST", "path": "client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/takedown-notices/lookup"},
    {"method": "POST", "path": "client/v4/accounts/{id}/cloudforce-one/v2/collections/{id}/search"},
    {"method": "POST", "path": "client/v4/accounts/{id}/cloudforce-one/v2/search"},
    {"method": "GET", "path": "client/v4/accounts/{id}/cni/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/connectivity/directory/services"},
    {"method": "GET", "path": "client/v4/accounts/{id}/connectivity/directory/services/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/containers/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/content-upload-scan/payloads"},
    {"method": "GET", "path": "client/v4/zones/{id}/content-upload-scan/settings"},
    {"method": "GET", "path": "client/v4/zones/{id}/ct/alerting"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_certificates"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_certificates/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/custom_csrs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/custom_csrs/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_csrs"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_csrs/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_hostnames"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_hostnames/fallback_origin"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_hostnames/quota"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_hostnames/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/custom_ns"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_ns"},
    {"method": "GET", "path": "client/v4/accounts/{id}/custom_pages"},
    {"method": "GET", "path": "client/v4/accounts/{id}/custom_pages/assets"},
    {"method": "GET", "path": "client/v4/accounts/{id}/custom_pages/assets/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/custom_pages/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_pages"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_pages/assets"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_pages/assets/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/custom_pages/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/cws/**"},
    {"method": "GET", "path": "client/v4/cws/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/d1/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/data-security/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/dcv_delegation/uuid"},
    {"method": "GET", "path": "client/v4/accounts/{id}/devices/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/devices/policy/certificates"},
    {"method": "GET", "path": "client/v4/accounts/{id}/dex/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/diagnostics/endpoint-healthchecks"},
    {"method": "GET", "path": "client/v4/accounts/{id}/diagnostics/endpoint-healthchecks/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/dlp/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/dls/regional_services/prefix_bindings"},
    {"method": "GET", "path": "client/v4/accounts/{id}/dls/regional_services/prefix_bindings/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/dls/regions"},
    {"method": "GET", "path": "client/v4/accounts/{id}/dls/regions/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/dns_analytics/report"},
    {"method": "GET", "path": "client/v4/zones/{id}/dns_analytics/report/bytime"},
    {"method": "GET", "path": "client/v4/accounts/{id}/dns_firewall/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/dns_records/usage"},
    {"method": "GET", "path": "client/v4/zones/{id}/dns_records/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/dns_settings/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/dns_settings"},
    {"method": "GET", "path": "client/v4/zones/{id}/dnssec"},
    {"method": "GET", "path": "client/v4/accounts/{id}/email/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/email/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/email-security/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/entitlements"},
    {"method": "GET", "path": "client/v4/zones/{id}/entitlements"},
    {"method": "GET", "path": "client/v4/zones/{id}/environments"},
    {"method": "GET", "path": "client/v4/accounts/{id}/event_notifications/r2/{id}/configuration"},
    {"method": "GET", "path": "client/v4/accounts/{id}/event_notifications/r2/{id}/configuration/queues/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/event_subscriptions/subscriptions"},
    {"method": "GET", "path": "client/v4/accounts/{id}/event_subscriptions/subscriptions/{id}"},
    {"method": "GET", "path": "client/v4/feedback/diagnosis"},
    {"method": "GET", "path": "client/v4/accounts/{id}/field_extractors/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/filters"},
    {"method": "GET", "path": "client/v4/zones/{id}/filters/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/firewall/access_rules/rules"},
    {"method": "GET", "path": "client/v4/accounts/{id}/firewall/access_rules/rules/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/firewall/payload_logging/key"},
    {"method": "GET", "path": "client/v4/zones/{id}/firewall/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/flagship/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/fraud_detection/settings"},
    {"method": "GET", "path": "client/v4/accounts/{id}/gateway/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/healthchecks"},
    {"method": "GET", "path": "client/v4/zones/{id}/healthchecks/preview/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/healthchecks/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/hold"},
    {"method": "GET", "path": "client/v4/zones/{id}/hostnames/settings/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/hostnames/settings/{id}/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/hyperdrive/configs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/hyperdrive/configs/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/iam/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/images/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/images/v1/flows"},
    {"method": "GET", "path": "client/v4/accounts/{id}/infrastructure/targets"},
    {"method": "GET", "path": "client/v4/accounts/{id}/infrastructure/targets/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/intel/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/intel/sinkholes/{id}/ingresses"},
    {"method": "GET", "path": "client/v4/zones/{id}/intel/sinkholes/{id}/ingresses/{id}"},
    {"method": "GET", "path": "client/v4/ips"},
    {"method": "GET", "path": "client/v4/accounts/{id}/k2/streams"},
    {"method": "GET", "path": "client/v4/accounts/{id}/k2/streams/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/k2/streams/{id}/subscriptions"},
    {"method": "GET", "path": "client/v4/zones/{id}/keyless_certificates"},
    {"method": "GET", "path": "client/v4/zones/{id}/keyless_certificates/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/leaked-credential-checks"},
    {"method": "GET", "path": "client/v4/zones/{id}/leaked-credential-checks/detections"},
    {"method": "GET", "path": "client/v4/zones/{id}/leaked-credential-checks/detections/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/load_balancers/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/load_balancers"},
    {"method": "GET", "path": "client/v4/zones/{id}/load_balancers/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/logpush/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/logpush/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/logs/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/logs/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/magic/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/managed-defense/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/managed_headers"},
    {"method": "GET", "path": "client/v4/accounts/{id}/media/usage"},
    {"method": "GET", "path": "client/v4/zones/{id}/media/usage"},
    {"method": "GET", "path": "client/v4/accounts/{id}/members"},
    {"method": "GET", "path": "client/v4/accounts/{id}/members/{id}"},
    {"method": "GET", "path": "client/v4/memberships"},
    {"method": "GET", "path": "client/v4/memberships/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/mnm/config"},
    {"method": "GET", "path": "client/v4/accounts/{id}/mnm/config/full"},
    {"method": "GET", "path": "client/v4/accounts/{id}/mnm/rules"},
    {"method": "GET", "path": "client/v4/accounts/{id}/mnm/rules/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/monetization"},
    {"method": "GET", "path": "client/v4/zones/{id}/monetization"},
    {"method": "GET", "path": "client/v4/zones/{id}/monetization/rules"},
    {"method": "GET", "path": "client/v4/zones/{id}/monetization/rules/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/moq/relays"},
    {"method": "GET", "path": "client/v4/accounts/{id}/moq/relays/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/moq/relays/{id}/tokens"},
    {"method": "GET", "path": "client/v4/accounts/{id}/mtls_certificates"},
    {"method": "GET", "path": "client/v4/accounts/{id}/mtls_certificates/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/mtls_certificates/{id}/associations"},
    {"method": "GET", "path": "client/v4/accounts/{id}/networkquality/settings"},
    {"method": "GET", "path": "client/v4/oauth/scopes"},
    {"method": "GET", "path": "client/v4/accounts/{id}/oauth_clients"},
    {"method": "GET", "path": "client/v4/accounts/{id}/oauth_clients/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/observability/usage/limit"},
    {"method": "GET", "path": "client/v4/zones/{id}/observability/tracing/rules"},
    {"method": "GET", "path": "client/v4/zones/{id}/observability/tracing/settings"},
    {"method": "GET", "path": "client/v4/accounts/{id}/one/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/organizations"},
    {"method": "GET", "path": "client/v4/organizations/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/origin/cloud_regions"},
    {"method": "GET", "path": "client/v4/zones/{id}/origin/cloud_regions/supported_regions"},
    {"method": "GET", "path": "client/v4/zones/{id}/origin/cloud_regions/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/origin_tls_client_auth/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/page_shield/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/pagerules"},
    {"method": "GET", "path": "client/v4/zones/{id}/pagerules/settings"},
    {"method": "GET", "path": "client/v4/zones/{id}/pagerules/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/pages/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/pay-per-crawl/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/pay-per-crawl/can_be_enabled"},
    {"method": "GET", "path": "client/v4/zones/{id}/pay-per-crawl/configuration"},
    {"method": "GET", "path": "client/v4/accounts/{id}/pay-per-use/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/pay-per-use/can_be_enabled"},
    {"method": "GET", "path": "client/v4/zones/{id}/pay-per-use/configuration"},
    {"method": "GET", "path": "client/v4/zones/{id}/pay-per-use/operators"},
    {"method": "GET", "path": "client/v4/zones/{id}/pay-per-use/usage-stats"},
    {"method": "GET", "path": "client/v4/accounts/{id}/payment-methods"},
    {"method": "GET", "path": "client/v4/accounts/{id}/payment-methods/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/pcaps/{id}/download"},
    {"method": "GET", "path": "client/v4/accounts/{id}/pipelines/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/precursor"},
    {"method": "GET", "path": "client/v4/accounts/{id}/profile"},
    {"method": "GET", "path": "client/v4/accounts/{id}/queues/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/r2/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/r2-catalog/**"},
    {"method": "GET", "path": "client/v4/radar/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/rate_limit_analytics"},
    {"method": "GET", "path": "client/v4/zones/{id}/rate_limits"},
    {"method": "GET", "path": "client/v4/zones/{id}/rate_limits/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/receipts/{id}/pdf"},
    {"method": "GET", "path": "client/v4/accounts/{id}/registrar/**"},
    {"method": "POST", "path": "client/v4/accounts/{id}/registrar/domain-check"},
    {"method": "POST", "path": "client/v4/accounts/{id}/registrar/domain-transfer-check"},
    {"method": "GET", "path": "client/v4/accounts/{id}/registrar-sandbox/**"},
    {"method": "POST", "path": "client/v4/accounts/{id}/registrar-sandbox/domain-check"},
    {"method": "GET", "path": "client/v4/accounts/{id}/reporting/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/resource-library/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/roles"},
    {"method": "GET", "path": "client/v4/accounts/{id}/roles/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/rules/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/rulesets/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/rulesets/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/rum/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/schema_validation/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/scim/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/secondary_dns/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/secondary_dns/incoming"},
    {"method": "GET", "path": "client/v4/zones/{id}/secondary_dns/outgoing"},
    {"method": "GET", "path": "client/v4/zones/{id}/secondary_dns/outgoing/status"},
    {"method": "GET", "path": "client/v4/accounts/{id}/secrets_store/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/security-center/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/security-center/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/settings/transformations"},
    {"method": "GET", "path": "client/v4/accounts/{id}/settings/transformations/workers/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/settings/ut-billing"},
    {"method": "GET", "path": "client/v4/zones/{id}/settings/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/shares/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/slurper/jobs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/slurper/jobs/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/slurper/jobs/{id}/logs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/slurper/jobs/{id}/progress"},
    {"method": "GET", "path": "client/v4/zones/{id}/smart_shield"},
    {"method": "GET", "path": "client/v4/zones/{id}/smart_shield/cache_reserve_clear"},
    {"method": "GET", "path": "client/v4/zones/{id}/smart_shield/healthchecks"},
    {"method": "GET", "path": "client/v4/zones/{id}/smart_shield/healthchecks/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/snippets"},
    {"method": "GET", "path": "client/v4/zones/{id}/snippets/snippet_rules"},
    {"method": "GET", "path": "client/v4/zones/{id}/snippets/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/snippets/{id}/content"},
    {"method": "GET", "path": "client/v4/zones/{id}/spectrum/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/speed_api/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/ssl/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/sso_connectors"},
    {"method": "GET", "path": "client/v4/accounts/{id}/sso_connectors/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/storage/**"},
    {"method": "POST", "path": "client/v4/accounts/{id}/storage/kv/namespaces/{id}/bulk/get"},
    {"method": "GET", "path": "client/v4/accounts/{id}/stream/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/stream/usage"},
    {"method": "GET", "path": "client/v4/zones/{id}/subscription"},
    {"method": "GET", "path": "client/v4/accounts/{id}/subscriptions"},
    {"method": "GET", "path": "client/v4/accounts/{id}/subscriptions/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/subscriptions/{id}/cancel-reason"},
    {"method": "GET", "path": "client/v4/zones/{id}/subscriptions"},
    {"method": "GET", "path": "client/v4/accounts/{id}/tags/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/tags"},
    {"method": "GET", "path": "client/v4/accounts/{id}/teamnet/**"},
    {"method": "GET", "path": "client/v4/tenants/{id}/accounts"},
    {"method": "GET", "path": "client/v4/tenants/{id}/custom_ns"},
    {"method": "GET", "path": "client/v4/zones/{id}/token_validation/config"},
    {"method": "GET", "path": "client/v4/zones/{id}/token_validation/config/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/token_validation/rules"},
    {"method": "GET", "path": "client/v4/zones/{id}/token_validation/rules/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/tokens"},
    {"method": "GET", "path": "client/v4/accounts/{id}/tokens/permission_groups"},
    {"method": "GET", "path": "client/v4/accounts/{id}/tokens/verify"},
    {"method": "GET", "path": "client/v4/accounts/{id}/tokens/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/triggers/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/tunnels"},
    {"method": "GET", "path": "client/v4/accounts/{id}/tunnels/{id}/hostnames"},
    {"method": "GET", "path": "client/v4/accounts/{id}/tunnels/{id}/hostnames/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/url_normalization"},
    {"method": "GET", "path": "client/v4/accounts/{id}/urlscanner/**"},
    {"method": "GET", "path": "client/v4/user/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/vectorize/**"},
    {"method": "POST", "path": "client/v4/accounts/{id}/vectorize/indexes/{id}/get-by-ids"},
    {"method": "POST", "path": "client/v4/accounts/{id}/vectorize/indexes/{id}/query"},
    {"method": "POST", "path": "client/v4/accounts/{id}/vectorize/v2/indexes/{id}/get_by_ids"},
    {"method": "POST", "path": "client/v4/accounts/{id}/vectorize/v2/indexes/{id}/query"},
    {"method": "GET", "path": "client/v4/accounts/{id}/vuln_scanner/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/waiting_rooms"},
    {"method": "GET", "path": "client/v4/zones/{id}/waiting_rooms/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/warp_connector/**"},
    {"method": "GET", "path": "client/v4/zones/{id}/web3/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/workers/**"},
    {"method": "POST", "path": "client/v4/accounts/{id}/workers/observability/telemetry/keys"},
    {"method": "POST", "path": "client/v4/accounts/{id}/workers/observability/telemetry/values"},
    {"method": "GET", "path": "client/v4/zones/{id}/workers/routes"},
    {"method": "GET", "path": "client/v4/zones/{id}/workers/routes/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/workflows/**"},
    {"method": "GET", "path": "client/v4/accounts/{id}/zerotrust/**"},
    {"method": "GET", "path": "client/v4/zones"},
    {"method": "GET", "path": "client/v4/zones/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/zt_risk_scoring/**"}
  ],
  "deny": [
    {"method": "GET", "path": "client/v4/accounts/{id}/access/apps"},
    {"method": "GET", "path": "client/v4/accounts/{id}/access/apps/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/access/identity_providers"},
    {"method": "GET", "path": "client/v4/accounts/{id}/access/identity_providers/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/access/apps"},
    {"method": "GET", "path": "client/v4/zones/{id}/access/apps/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/access/identity_providers"},
    {"method": "GET", "path": "client/v4/zones/{id}/access/identity_providers/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/alerting/v3/policies/{id}/email/unsubscribe"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/activate/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/close/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/list"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/list/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/version"},
    {"method": "GET", "path": "client/v4/accounts/{id}/cfd_tunnel/{id}/token"},
    {"method": "GET", "path": "client/v4/accounts/{id}/devices/registrations/{id}/override_codes"},
    {"method": "GET", "path": "client/v4/accounts/{id}/devices/{id}/override_codes"},
    {"method": "GET", "path": "client/v4/accounts/{id}/images/v1/keys"},
    {"method": "GET", "path": "client/v4/accounts/{id}/logpush/datasets/{id}/jobs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/logpush/jobs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/logpush/jobs/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/logpush/datasets/{id}/jobs"},
    {"method": "GET", "path": "client/v4/zones/{id}/logpush/edge/jobs"},
    {"method": "GET", "path": "client/v4/zones/{id}/logpush/jobs"},
    {"method": "GET", "path": "client/v4/zones/{id}/logpush/jobs/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/origin_tls_client_auth"},
    {"method": "GET", "path": "client/v4/zones/{id}/origin_tls_client_auth/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/pages/projects/{id}/upload-token"},
    {"method": "GET", "path": "client/v4/accounts/{id}/pay-per-crawl/signature_link"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/kit/{id}/livestreams"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/kit/{id}/livestreams/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/kit/{id}/livestreams/{id}/active-livestream-session"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/kit/{id}/meetings"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/active-livestream"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/livestream"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/kit/{id}/recordings"},
    {"method": "GET", "path": "client/v4/accounts/{id}/realtime/kit/{id}/recordings/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/secondary_dns/tsigs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/secondary_dns/tsigs/{id}"},
    {"method": "GET", "path": "client/v4/zones/{id}/settings/zaraz/config"},
    {"method": "GET", "path": "client/v4/zones/{id}/settings/zaraz/export"},
    {"method": "GET", "path": "client/v4/zones/{id}/settings/zaraz/history/configs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/stream/live_inputs/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/stream/live_inputs/{id}/outputs"},
    {"method": "GET", "path": "client/v4/accounts/{id}/stream/webhook"},
    {"method": "GET", "path": "client/v4/accounts/{id}/warp_connector/{id}/token"},
    {"method": "GET", "path": "client/v4/accounts/{id}/workers/observability/destinations"},
    {"method": "GET", "path": "client/v4/accounts/{id}/workers/observability/destinations/{id}"},
    {"method": "GET", "path": "client/v4/accounts/{id}/workers/scripts/{id}/tails"},
    {"method": "GET", "path": "client/v4/accounts/{id}/workflows/{id}/instances/{id}/subscribe/token"}
  ]
}
```

## Endpoints

The Cloudflare endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | `client/v4/accounts/{id}/abuse-reports/**` | read | abuse reports | Every abuse reports read, account-level: submitted, appeals, emails, mitigations (8 endpoints). |
| POST | client/v4/accounts/{id}/abuse-reports/{id} | write | abuse reports | Submit an abuse report. |
| POST | client/v4/accounts/{id}/abuse-reports/{id}/mitigations/appeal | write | abuse reports | Request review on mitigations. |
| GET | `client/v4/accounts/{id}/access/**` | read | access | Every access read, account-level: ai controls, apps, authenticator device aaguids, bookmarks, certificates, custom pages, gateway ca, groups, identity providers, idp federation grants, and more (59 endpoints; 4 that return credentials are excluded). |
| POST | client/v4/accounts/{id}/access/ai-controls/mcp/portals | write | access | Create a new MCP Portal. |
| PUT | client/v4/accounts/{id}/access/ai-controls/mcp/portals/{id} | write | access | Update an MCP Portal. |
| DELETE | client/v4/accounts/{id}/access/ai-controls/mcp/portals/{id} | write | access | Delete an MCP Portal. |
| POST | client/v4/accounts/{id}/access/ai-controls/mcp/servers | write | access | Create a new MCP Server. |
| PUT | client/v4/accounts/{id}/access/ai-controls/mcp/servers/{id} | write | access | Update an MCP Server. |
| DELETE | client/v4/accounts/{id}/access/ai-controls/mcp/servers/{id} | write | access | Delete an MCP Server. |
| POST | client/v4/accounts/{id}/access/ai-controls/mcp/servers/{id}/sync | write | access | Sync MCP Server Capabilities. |
| GET | client/v4/accounts/{id}/access/apps | write | access | List Access applications. |
| POST | client/v4/accounts/{id}/access/apps | write | access | Add an Access application. |
| GET | client/v4/accounts/{id}/access/apps/{id} | write | access | Get an Access application. |
| PUT | client/v4/accounts/{id}/access/apps/{id} | write | access | Update an Access application. |
| DELETE | client/v4/accounts/{id}/access/apps/{id} | write | access | Delete an Access application. |
| POST | client/v4/accounts/{id}/access/apps/{id}/ca | write | access | Create a short-lived certificate CA. |
| DELETE | client/v4/accounts/{id}/access/apps/{id}/ca | write | access | Delete a short-lived certificate CA. |
| POST | client/v4/accounts/{id}/access/apps/{id}/policies | write | access | Create an Access application policy (deprecated). |
| PUT | client/v4/accounts/{id}/access/apps/{id}/policies/{id} | write | access | Update an Access application policy (deprecated). |
| DELETE | client/v4/accounts/{id}/access/apps/{id}/policies/{id} | write | access | Delete an Access application policy (deprecated). |
| PUT | client/v4/accounts/{id}/access/apps/{id}/policies/{id}/make_reusable | write | access | Convert an Access application policy to a reusable policy. |
| POST | client/v4/accounts/{id}/access/apps/{id}/revoke_tokens | write | access | Revoke application tokens. |
| PUT | client/v4/accounts/{id}/access/apps/{id}/settings | write | access | Update Access application settings. |
| PATCH | client/v4/accounts/{id}/access/apps/{id}/settings | write | access | Update Access application settings. |
| POST | client/v4/accounts/{id}/access/bookmarks/{id} | write | access | Create a Bookmark application (deprecated). |
| PUT | client/v4/accounts/{id}/access/bookmarks/{id} | write | access | Update a Bookmark application (deprecated). |
| DELETE | client/v4/accounts/{id}/access/bookmarks/{id} | write | access | Delete a Bookmark application (deprecated). |
| POST | client/v4/accounts/{id}/access/certificates | write | access | Add an mTLS certificate. |
| PUT | client/v4/accounts/{id}/access/certificates/settings | write | access | Update an mTLS certificate’s hostname settings. |
| PUT | client/v4/accounts/{id}/access/certificates/{id} | write | access | Update an mTLS certificate. |
| DELETE | client/v4/accounts/{id}/access/certificates/{id} | write | access | Delete an mTLS certificate. |
| POST | client/v4/accounts/{id}/access/custom_pages | write | access | Create a custom page. |
| POST | client/v4/accounts/{id}/access/custom_pages/validate | write | access | Validate a custom page template. |
| PUT | client/v4/accounts/{id}/access/custom_pages/{id} | write | access | Update a custom page. |
| DELETE | client/v4/accounts/{id}/access/custom_pages/{id} | write | access | Delete a custom page. |
| POST | client/v4/accounts/{id}/access/gateway_ca | write | access | Add a new SSH Certificate Authority (CA). |
| DELETE | client/v4/accounts/{id}/access/gateway_ca/{id} | write | access | Delete an SSH Certificate Authority (CA). |
| POST | client/v4/accounts/{id}/access/groups | write | access | Create an Access group. |
| PUT | client/v4/accounts/{id}/access/groups/{id} | write | access | Update an Access group. |
| DELETE | client/v4/accounts/{id}/access/groups/{id} | write | access | Delete an Access group. |
| GET | client/v4/accounts/{id}/access/identity_providers | write | access | List Access identity providers. |
| POST | client/v4/accounts/{id}/access/identity_providers | write | access | Add an Access identity provider. |
| GET | client/v4/accounts/{id}/access/identity_providers/{id} | write | access | Get an Access identity provider. |
| PUT | client/v4/accounts/{id}/access/identity_providers/{id} | write | access | Update an Access identity provider. |
| DELETE | client/v4/accounts/{id}/access/identity_providers/{id} | write | access | Delete an Access identity provider. |
| POST | client/v4/accounts/{id}/access/identity_providers/{id}/saml_certificate | write | access | Create SAML encryption certificate for Identity Provider. |
| DELETE | client/v4/accounts/{id}/access/identity_providers/{id}/scim/groups/{id} | write | access | Delete a SCIM Group resource. |
| DELETE | client/v4/accounts/{id}/access/identity_providers/{id}/scim/users/{id} | write | access | Delete a SCIM User resource. |
| POST | client/v4/accounts/{id}/access/idp_federation_grants | write | access | Create an IdP federation grant. |
| DELETE | client/v4/accounts/{id}/access/idp_federation_grants/{id} | write | access | Delete an IdP federation grant. |
| PUT | client/v4/accounts/{id}/access/keys | write | access | Update the Access key configuration. |
| POST | client/v4/accounts/{id}/access/keys/rotate | write | access | Rotate Access keys. |
| POST | client/v4/accounts/{id}/access/organizations | write | access | Create your Zero Trust organization. |
| PUT | client/v4/accounts/{id}/access/organizations | write | access | Update your Zero Trust organization. |
| PATCH | client/v4/accounts/{id}/access/organizations | write | access | Partially update your Zero Trust organization. |
| PUT | client/v4/accounts/{id}/access/organizations/doh | write | access | Update your Zero Trust organization DoH settings. |
| POST | client/v4/accounts/{id}/access/organizations/revoke_user | write | access | Revoke all Access tokens for a user. |
| PUT | client/v4/accounts/{id}/access/organizations/trust_settings | write | access | Replace Zero Trust organization trust settings. |
| PATCH | client/v4/accounts/{id}/access/organizations/trust_settings | write | access | Update Zero Trust organization trust settings. |
| DELETE | client/v4/accounts/{id}/access/organizations/trust_settings | write | access | Delete Zero Trust organization trust settings. |
| POST | client/v4/accounts/{id}/access/policies | write | access | Create an Access reusable policy. |
| PUT | client/v4/accounts/{id}/access/policies/{id} | write | access | Update an Access reusable policy. |
| DELETE | client/v4/accounts/{id}/access/policies/{id} | write | access | Delete an Access reusable policy. |
| POST | client/v4/accounts/{id}/access/policy-tests | write | access | Start Access policy test. |
| POST | client/v4/accounts/{id}/access/saml_certificates/{id}/rotate | write | access | Rotate SAML certificate. |
| PATCH | client/v4/accounts/{id}/access/seats | write | access | Update a user seat. |
| POST | client/v4/accounts/{id}/access/service_tokens | write | access | Create a service token. |
| PUT | client/v4/accounts/{id}/access/service_tokens/{id} | write | access | Update a service token. |
| DELETE | client/v4/accounts/{id}/access/service_tokens/{id} | write | access | Delete a service token. |
| POST | client/v4/accounts/{id}/access/service_tokens/{id}/refresh | write | access | Refresh a service token. |
| POST | client/v4/accounts/{id}/access/service_tokens/{id}/rotate | write | access | Rotate a service token. |
| POST | client/v4/accounts/{id}/access/tags | write | access | Create a tag. |
| PUT | client/v4/accounts/{id}/access/tags/{id} | write | access | Update a tag. |
| DELETE | client/v4/accounts/{id}/access/tags/{id} | write | access | Delete a tag. |
| POST | client/v4/accounts/{id}/access/user_populations | write | access | Create a user population. |
| PUT | client/v4/accounts/{id}/access/user_populations/{id} | write | access | Update a user population. |
| DELETE | client/v4/accounts/{id}/access/user_populations/{id} | write | access | Delete a user population. |
| POST | client/v4/accounts/{id}/access/user_populations/{id}/users | write | access | Create a user population user. |
| PUT | client/v4/accounts/{id}/access/user_populations/{id}/users/{id} | write | access | Replace a user population user. |
| PATCH | client/v4/accounts/{id}/access/user_populations/{id}/users/{id} | write | access | Update a user population user. |
| DELETE | client/v4/accounts/{id}/access/user_populations/{id}/users/{id} | write | access | Delete a user population user. |
| POST | client/v4/accounts/{id}/access/users | write | access | Create a user. |
| PUT | client/v4/accounts/{id}/access/users/{id} | write | access | Update a user. |
| DELETE | client/v4/accounts/{id}/access/users/{id} | write | access | Delete a user. |
| DELETE | client/v4/accounts/{id}/access/users/{id}/mfa_authenticators/{id} | write | access | Delete a user’s authenticator. |
| DELETE | client/v4/accounts/{id}/access/users/{id}/passkeys/{id} | write | access | Delete a user’s passkey. |
| GET | `client/v4/zones/{id}/access/**` | read | access (zone) | Every access read, zone-level: apps, certificates, groups, organizations, service tokens (13 endpoints; 4 that return credentials are excluded). |
| GET | client/v4/zones/{id}/access/apps | write | access (zone) | List Access Applications (deprecated). |
| POST | client/v4/zones/{id}/access/apps | write | access (zone) | Add an Access application (deprecated). |
| GET | client/v4/zones/{id}/access/apps/{id} | write | access (zone) | Get an Access application (deprecated). |
| PUT | client/v4/zones/{id}/access/apps/{id} | write | access (zone) | Update an Access application (deprecated). |
| DELETE | client/v4/zones/{id}/access/apps/{id} | write | access (zone) | Delete an Access application (deprecated). |
| POST | client/v4/zones/{id}/access/apps/{id}/ca | write | access (zone) | Create a short-lived certificate CA (deprecated). |
| DELETE | client/v4/zones/{id}/access/apps/{id}/ca | write | access (zone) | Delete a short-lived certificate CA (deprecated). |
| POST | client/v4/zones/{id}/access/apps/{id}/policies | write | access (zone) | Create an Access policy (deprecated). |
| PUT | client/v4/zones/{id}/access/apps/{id}/policies/{id} | write | access (zone) | Update an Access policy (deprecated). |
| DELETE | client/v4/zones/{id}/access/apps/{id}/policies/{id} | write | access (zone) | Delete an Access policy (deprecated). |
| POST | client/v4/zones/{id}/access/apps/{id}/revoke_tokens | write | access (zone) | Revoke application tokens (deprecated). |
| PUT | client/v4/zones/{id}/access/apps/{id}/settings | write | access (zone) | Update application settings (deprecated). |
| PATCH | client/v4/zones/{id}/access/apps/{id}/settings | write | access (zone) | Update application settings (deprecated). |
| POST | client/v4/zones/{id}/access/certificates | write | access (zone) | Add an mTLS certificate (deprecated). |
| PUT | client/v4/zones/{id}/access/certificates/settings | write | access (zone) | Update an mTLS certificate’s hostname settings (deprecated). |
| PUT | client/v4/zones/{id}/access/certificates/{id} | write | access (zone) | Update an mTLS certificate (deprecated). |
| DELETE | client/v4/zones/{id}/access/certificates/{id} | write | access (zone) | Delete an mTLS certificate (deprecated). |
| POST | client/v4/zones/{id}/access/groups | write | access (zone) | Create an Access group (deprecated). |
| PUT | client/v4/zones/{id}/access/groups/{id} | write | access (zone) | Update an Access group (deprecated). |
| DELETE | client/v4/zones/{id}/access/groups/{id} | write | access (zone) | Delete an Access group (deprecated). |
| GET | client/v4/zones/{id}/access/identity_providers | write | access (zone) | List Access identity providers (deprecated). |
| POST | client/v4/zones/{id}/access/identity_providers | write | access (zone) | Add an Access identity provider (deprecated). |
| GET | client/v4/zones/{id}/access/identity_providers/{id} | write | access (zone) | Get an Access identity provider (deprecated). |
| PUT | client/v4/zones/{id}/access/identity_providers/{id} | write | access (zone) | Update an Access identity provider (deprecated). |
| DELETE | client/v4/zones/{id}/access/identity_providers/{id} | write | access (zone) | Delete an Access identity provider (deprecated). |
| POST | client/v4/zones/{id}/access/organizations | write | access (zone) | Create your Zero Trust organization (deprecated). |
| PUT | client/v4/zones/{id}/access/organizations | write | access (zone) | Update your Zero Trust organization (deprecated). |
| PATCH | client/v4/zones/{id}/access/organizations | write | access (zone) | Partially update your Zero Trust organization. |
| POST | client/v4/zones/{id}/access/organizations/revoke_user | write | access (zone) | Revoke all Access tokens for a user (deprecated). |
| POST | client/v4/zones/{id}/access/service_tokens | write | access (zone) | Create a service token (deprecated). |
| PUT | client/v4/zones/{id}/access/service_tokens/{id} | write | access (zone) | Update a service token (deprecated). |
| DELETE | client/v4/zones/{id}/access/service_tokens/{id} | write | access (zone) | Delete a service token (deprecated). |
| GET | client/v4/accounts | read | accounts | List Accounts. |
| POST | client/v4/accounts | write | accounts | Create an Account. |
| GET | client/v4/accounts/{id} | read | accounts | Account Details. |
| PUT | client/v4/accounts/{id} | write | accounts | Update Account. |
| DELETE | client/v4/accounts/{id} | write | accounts | Delete a specific account. |
| GET | client/v4/zones/{id}/acm/custom_trust_store | read | acm (zone) | List Custom Origin Trust Store Details. |
| POST | client/v4/zones/{id}/acm/custom_trust_store | write | acm (zone) | Upload Custom Origin Trust Store. |
| GET | client/v4/zones/{id}/acm/custom_trust_store/{id} | read | acm (zone) | Custom Origin Trust Store Details. |
| DELETE | client/v4/zones/{id}/acm/custom_trust_store/{id} | write | acm (zone) | Delete Custom Origin Trust Store. |
| GET | client/v4/zones/{id}/acm/total_tls | read | acm (zone) | Total TLS Settings Details. |
| POST | client/v4/zones/{id}/acm/total_tls | write | acm (zone) | Enable or Disable Total TLS. |
| PUT | client/v4/zones/{id}/activation_check | write | activation check (zone) | Rerun the Activation Check. |
| GET | `client/v4/accounts/{id}/addressing/**` | read | addressing | Every addressing read, account-level: address maps, leases, loa documents, prefixes, regional hostnames, services (15 endpoints). |
| POST | client/v4/accounts/{id}/addressing/address_maps | write | addressing | Create Address Map. |
| PATCH | client/v4/accounts/{id}/addressing/address_maps/{id} | write | addressing | Update Address Map. |
| DELETE | client/v4/accounts/{id}/addressing/address_maps/{id} | write | addressing | Delete Address Map. |
| PUT | client/v4/accounts/{id}/addressing/address_maps/{id}/accounts/{id} | write | addressing | Add an account membership to an Address Map. |
| DELETE | client/v4/accounts/{id}/addressing/address_maps/{id}/accounts/{id} | write | addressing | Remove an account membership from an Address Map. |
| POST | client/v4/accounts/{id}/addressing/address_maps/{id}/ips | write | addressing | Add Multiple IPs to an Address Map. |
| DELETE | client/v4/accounts/{id}/addressing/address_maps/{id}/ips | write | addressing | Remove Multiple IPs from an Address Map. |
| PUT | client/v4/accounts/{id}/addressing/address_maps/{id}/ips/{id} | write | addressing | Add an IP to an Address Map. |
| DELETE | client/v4/accounts/{id}/addressing/address_maps/{id}/ips/{id} | write | addressing | Remove an IP from an Address Map. |
| POST | client/v4/accounts/{id}/addressing/address_maps/{id}/zones | write | addressing | Add Multiple Zones to an Address Map. |
| DELETE | client/v4/accounts/{id}/addressing/address_maps/{id}/zones | write | addressing | Remove Multiple Zones from an Address Map. |
| PUT | client/v4/accounts/{id}/addressing/address_maps/{id}/zones/{id} | write | addressing | Add a zone membership to an Address Map. |
| DELETE | client/v4/accounts/{id}/addressing/address_maps/{id}/zones/{id} | write | addressing | Remove a zone membership from an Address Map. |
| POST | client/v4/accounts/{id}/addressing/loa_documents | write | addressing | Upload LOA Document. |
| POST | client/v4/accounts/{id}/addressing/prefixes | write | addressing | Add Prefix. |
| PATCH | client/v4/accounts/{id}/addressing/prefixes/{id} | write | addressing | Update Prefix Description. |
| DELETE | client/v4/accounts/{id}/addressing/prefixes/{id} | write | addressing | Delete Prefix. |
| POST | client/v4/accounts/{id}/addressing/prefixes/{id}/bgp/prefixes | write | addressing | Create BGP Prefix. |
| PATCH | client/v4/accounts/{id}/addressing/prefixes/{id}/bgp/prefixes/{id} | write | addressing | Update BGP Prefix. |
| DELETE | client/v4/accounts/{id}/addressing/prefixes/{id}/bgp/prefixes/{id} | write | addressing | Delete BGP Prefix. |
| PATCH | client/v4/accounts/{id}/addressing/prefixes/{id}/bgp/status | write | addressing | Update Prefix Dynamic Advertisement Status (deprecated). |
| POST | client/v4/accounts/{id}/addressing/prefixes/{id}/bindings | write | addressing | Create Service Binding. |
| DELETE | client/v4/accounts/{id}/addressing/prefixes/{id}/bindings/{id} | write | addressing | Delete Service Binding. |
| POST | client/v4/accounts/{id}/addressing/prefixes/{id}/delegations | write | addressing | Create Prefix Delegation. |
| DELETE | client/v4/accounts/{id}/addressing/prefixes/{id}/delegations/{id} | write | addressing | Delete Prefix Delegation. |
| POST | client/v4/accounts/{id}/addressing/prefixes/{id}/validate | write | addressing | Validate Prefix. |
| GET | client/v4/zones/{id}/addressing/regional_hostnames | read | addressing (zone) | List Regional Hostnames. |
| POST | client/v4/zones/{id}/addressing/regional_hostnames | write | addressing (zone) | Create Regional Hostname. |
| GET | client/v4/zones/{id}/addressing/regional_hostnames/{id} | read | addressing (zone) | Fetch Regional Hostname. |
| PATCH | client/v4/zones/{id}/addressing/regional_hostnames/{id} | write | addressing (zone) | Update Regional Hostname. |
| DELETE | client/v4/zones/{id}/addressing/regional_hostnames/{id} | write | addressing (zone) | Delete Regional Hostname. |
| GET | `client/v4/accounts/{id}/agent-memory/**` | read | agent memory | Every agent memory read, account-level: namespaces (5 endpoints). |
| POST | client/v4/accounts/{id}/agent-memory/namespaces | write | agent memory | Create a namespace. |
| DELETE | client/v4/accounts/{id}/agent-memory/namespaces/{id} | write | agent memory | Delete a namespace. |
| DELETE | client/v4/accounts/{id}/agent-memory/namespaces/{id}/profiles/{id} | write | agent memory | Delete a profile. |
| POST | client/v4/accounts/{id}/agent-memory/namespaces/{id}/profiles/{id}/ingest | write | agent memory | Ingest messages. |
| DELETE | client/v4/accounts/{id}/agent-memory/namespaces/{id}/profiles/{id}/memories/{id} | write | agent memory | Delete a memory. |
| POST | client/v4/accounts/{id}/agent-memory/namespaces/{id}/profiles/{id}/recall | write | agent memory | Recall memories. |
| POST | client/v4/accounts/{id}/agent-memory/namespaces/{id}/profiles/{id}/remember | write | agent memory | Remember a memory. |
| DELETE | client/v4/accounts/{id}/agent-memory/namespaces/{id}/profiles/{id}/sessions/{id} | write | agent memory | Delete a session. |
| POST | client/v4/accounts/{id}/agent-memory/namespaces/{id}/profiles/{id}/summary | write | agent memory | Get a profile summary. |
| GET | `client/v4/accounts/{id}/ai/**` | read | ai | Every ai read, account-level: authors, finetunes, models, tasks, tomarkdown (8 endpoints). |
| POST | client/v4/accounts/{id}/ai/finetunes | write | ai | Create a new Finetune. |
| DELETE | client/v4/accounts/{id}/ai/finetunes/{id} | write | ai | Delete a Finetune. |
| POST | client/v4/accounts/{id}/ai/finetunes/{id}/finetune-assets | write | ai | Upload a Finetune Asset. |
| POST | client/v4/accounts/{id}/ai/run | write | ai | Run an AI model with request options. |
| POST | client/v4/accounts/{id}/ai/run/{id} | write | ai | Run a Workers AI model. |
| POST | client/v4/accounts/{id}/ai/tomarkdown | write | ai | Convert uploaded files to Markdown. |
| POST | client/v4/accounts/{id}/ai/websearch | write | ai | Search the web through AI Gateway. |
| GET | client/v4/zones/{id}/ai-audit/robots | read | ai audit (zone) | Get robots.txt rules. |
| POST | client/v4/zones/{id}/ai-audit/robots/bulk | write | ai audit (zone) | Bulk get robots.txt rules. |
| GET | `client/v4/accounts/{id}/ai-gateway/**` | read | ai gateway | Every ai gateway read, account-level: billing, custom providers, evaluation types, gateways, logging state (36 endpoints). |
| POST | client/v4/accounts/{id}/ai-gateway/billing/spending-limit | write | ai gateway | Set spending limit (deprecated). |
| DELETE | client/v4/accounts/{id}/ai-gateway/billing/spending-limit | write | ai gateway | Delete spending limit (deprecated). |
| POST | client/v4/accounts/{id}/ai-gateway/billing/topup | write | ai gateway | Create a top-up. |
| POST | client/v4/accounts/{id}/ai-gateway/billing/topup/config | write | ai gateway | Set auto top-up configuration. |
| DELETE | client/v4/accounts/{id}/ai-gateway/billing/topup/config | write | ai gateway | Delete auto top-up configuration. |
| POST | client/v4/accounts/{id}/ai-gateway/billing/topup/eligibility | write | ai gateway | Check top-up eligibility (deprecated). |
| POST | client/v4/accounts/{id}/ai-gateway/billing/topup/status | write | ai gateway | Check top-up status. |
| POST | client/v4/accounts/{id}/ai-gateway/custom-providers | write | ai gateway | Create a custom provider. |
| POST | client/v4/accounts/{id}/ai-gateway/custom-providers/costs | write | ai gateway | Create a custom provider pricing rule. |
| PATCH | client/v4/accounts/{id}/ai-gateway/custom-providers/costs/{id} | write | ai gateway | Update a custom provider pricing rule. |
| DELETE | client/v4/accounts/{id}/ai-gateway/custom-providers/costs/{id} | write | ai gateway | Delete a custom provider pricing rule. |
| PATCH | client/v4/accounts/{id}/ai-gateway/custom-providers/{id} | write | ai gateway | Update a custom provider. |
| DELETE | client/v4/accounts/{id}/ai-gateway/custom-providers/{id} | write | ai gateway | Delete a custom provider. |
| POST | client/v4/accounts/{id}/ai-gateway/gateways | write | ai gateway | Create a gateway. |
| PUT | client/v4/accounts/{id}/ai-gateway/gateways/{id} | write | ai gateway | Update a gateway. |
| DELETE | client/v4/accounts/{id}/ai-gateway/gateways/{id} | write | ai gateway | Delete a gateway. |
| POST | client/v4/accounts/{id}/ai-gateway/gateways/{id}/custom-domains | write | ai gateway | Create a custom domain for a gateway. |
| DELETE | client/v4/accounts/{id}/ai-gateway/gateways/{id}/custom-domains/{id} | write | ai gateway | Delete a custom domain. |
| POST | client/v4/accounts/{id}/ai-gateway/gateways/{id}/datasets | write | ai gateway | Create a dataset (deprecated). |
| PUT | client/v4/accounts/{id}/ai-gateway/gateways/{id}/datasets/{id} | write | ai gateway | Update a dataset (deprecated). |
| DELETE | client/v4/accounts/{id}/ai-gateway/gateways/{id}/datasets/{id} | write | ai gateway | Delete a dataset (deprecated). |
| POST | client/v4/accounts/{id}/ai-gateway/gateways/{id}/evaluations | write | ai gateway | Create an evaluation (deprecated). |
| DELETE | client/v4/accounts/{id}/ai-gateway/gateways/{id}/evaluations/{id} | write | ai gateway | Delete an evaluation (deprecated). |
| DELETE | client/v4/accounts/{id}/ai-gateway/gateways/{id}/logs | write | ai gateway | Delete Gateway Logs. |
| PATCH | client/v4/accounts/{id}/ai-gateway/gateways/{id}/logs/{id} | write | ai gateway | Patch Gateway Log. |
| POST | client/v4/accounts/{id}/ai-gateway/gateways/{id}/model_aliases | write | ai gateway | Create a model alias. |
| PUT | client/v4/accounts/{id}/ai-gateway/gateways/{id}/model_aliases/{id} | write | ai gateway | Update a model alias. |
| DELETE | client/v4/accounts/{id}/ai-gateway/gateways/{id}/model_aliases/{id} | write | ai gateway | Delete a model alias. |
| POST | client/v4/accounts/{id}/ai-gateway/gateways/{id}/provider_configs | write | ai gateway | Store a provider key. |
| PUT | client/v4/accounts/{id}/ai-gateway/gateways/{id}/provider_configs/{id} | write | ai gateway | Rotate a provider key. |
| DELETE | client/v4/accounts/{id}/ai-gateway/gateways/{id}/provider_configs/{id} | write | ai gateway | Delete a provider key. |
| POST | client/v4/accounts/{id}/ai-gateway/gateways/{id}/provider_configs/{id}/test | write | ai gateway | Check stored provider credentials. |
| POST | client/v4/accounts/{id}/ai-gateway/gateways/{id}/routes | write | ai gateway | Create a dynamic route. |
| PATCH | client/v4/accounts/{id}/ai-gateway/gateways/{id}/routes/{id} | write | ai gateway | Rename a dynamic route. |
| DELETE | client/v4/accounts/{id}/ai-gateway/gateways/{id}/routes/{id} | write | ai gateway | Delete a dynamic route. |
| POST | client/v4/accounts/{id}/ai-gateway/gateways/{id}/routes/{id}/deployments | write | ai gateway | Deploy a dynamic route version. |
| POST | client/v4/accounts/{id}/ai-gateway/gateways/{id}/routes/{id}/versions | write | ai gateway | Create a dynamic route version. |
| PATCH | client/v4/accounts/{id}/ai-gateway/logging-state | write | ai gateway | Migrate AI Gateway logging to Workers Observability. |
| GET | `client/v4/accounts/{id}/ai-search/**` | read | ai search | Every ai search read, account-level: instances, namespaces, tokens (21 endpoints). |
| POST | client/v4/accounts/{id}/ai-search/instances | write | ai search | Create an AI Search instance (deprecated). |
| PUT | client/v4/accounts/{id}/ai-search/instances/{id} | write | ai search | Update an AI Search instance (deprecated). |
| DELETE | client/v4/accounts/{id}/ai-search/instances/{id} | write | ai search | Delete an AI Search instance (deprecated). |
| POST | client/v4/accounts/{id}/ai-search/instances/{id}/chat/completions | write | ai search | Chat Completions (deprecated). |
| POST | client/v4/accounts/{id}/ai-search/instances/{id}/jobs | write | ai search | Create new job (deprecated). |
| PATCH | client/v4/accounts/{id}/ai-search/instances/{id}/jobs/{id} | write | ai search | Cancel an indexing job (deprecated). |
| POST | client/v4/accounts/{id}/ai-search/instances/{id}/search | write | ai search | Search (deprecated). |
| POST | client/v4/accounts/{id}/ai-search/namespaces | write | ai search | Create a namespace. |
| PUT | client/v4/accounts/{id}/ai-search/namespaces/{id} | write | ai search | Update a namespace. |
| DELETE | client/v4/accounts/{id}/ai-search/namespaces/{id} | write | ai search | Delete a namespace. |
| POST | client/v4/accounts/{id}/ai-search/namespaces/{id}/chat/completions | write | ai search | Multi-Instance Chat Completions. |
| POST | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances | write | ai search | Create an AI Search instance. |
| PUT | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id} | write | ai search | Update an AI Search instance. |
| PATCH | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id} | write | ai search | Move an instance to a different namespace. |
| DELETE | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id} | write | ai search | Delete an AI Search instance. |
| POST | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id}/chat/completions | write | ai search | Chat Completions. |
| POST | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id}/items | write | ai search | Upload Item. |
| PUT | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id}/items | write | ai search | Create or Update Item. |
| PATCH | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id}/items/{id} | write | ai search | Sync Item. |
| DELETE | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id}/items/{id} | write | ai search | Delete Item. |
| POST | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id}/jobs | write | ai search | Create new job. |
| PATCH | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id}/jobs/{id} | write | ai search | Cancel an indexing job. |
| POST | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id}/purge_cache | write | ai search | Purge search cache. |
| POST | client/v4/accounts/{id}/ai-search/namespaces/{id}/instances/{id}/search | write | ai search | Search. |
| POST | client/v4/accounts/{id}/ai-search/namespaces/{id}/search | write | ai search | Multi-Instance Search. |
| POST | client/v4/accounts/{id}/ai-search/tokens | write | ai search | Create a token. |
| PUT | client/v4/accounts/{id}/ai-search/tokens/{id} | write | ai search | Update a token. |
| DELETE | client/v4/accounts/{id}/ai-search/tokens/{id} | write | ai search | Delete a token. |
| GET | client/v4/zones/{id}/ai-security/custom-topics | read | ai security (zone) | Get the AI Security for Apps custom topics of a zone. |
| PUT | client/v4/zones/{id}/ai-security/custom-topics | write | ai security (zone) | Update the AI Security for Apps custom topics of a zone. |
| GET | client/v4/zones/{id}/ai-security/settings | read | ai security (zone) | Get the AI Security for Apps status for a zone. |
| PUT | client/v4/zones/{id}/ai-security/settings | write | ai security (zone) | Update the AI Security for Apps status for a zone. |
| GET | `client/v4/accounts/{id}/alerting/**` | read | alerting | Every alerting read, account-level: v3 (11 endpoints; 1 that return credentials is excluded). |
| DELETE | client/v4/accounts/{id}/alerting/v3/destinations/pagerduty | write | alerting | Delete PagerDuty Services. |
| POST | client/v4/accounts/{id}/alerting/v3/destinations/pagerduty/connect | write | alerting | Create PagerDuty integration token. |
| POST | client/v4/accounts/{id}/alerting/v3/destinations/webhooks | write | alerting | Create a webhook. |
| PUT | client/v4/accounts/{id}/alerting/v3/destinations/webhooks/{id} | write | alerting | Update a webhook. |
| DELETE | client/v4/accounts/{id}/alerting/v3/destinations/webhooks/{id} | write | alerting | Delete a webhook. |
| POST | client/v4/accounts/{id}/alerting/v3/policies | write | alerting | Create a Notification policy. |
| PUT | client/v4/accounts/{id}/alerting/v3/policies/{id} | write | alerting | Update a Notification policy. |
| DELETE | client/v4/accounts/{id}/alerting/v3/policies/{id} | write | alerting | Delete a Notification policy. |
| GET | client/v4/accounts/{id}/alerting/v3/policies/{id}/email/unsubscribe | write | alerting | Show email unsubscribe details. |
| POST | client/v4/accounts/{id}/alerting/v3/policies/{id}/email/unsubscribe | write | alerting | Unsubscribe email from a Notification policy. |
| POST | client/v4/accounts/{id}/alerting/v3/policies/{id}/test | write | alerting | Test a Notification policy. |
| POST | client/v4/accounts/{id}/alerting/v3/silences | write | alerting | Create Silences. |
| PUT | client/v4/accounts/{id}/alerting/v3/silences | write | alerting | Update Silences. |
| DELETE | client/v4/accounts/{id}/alerting/v3/silences/{id} | write | alerting | Delete Silence. |
| POST | client/v4/accounts/{id}/analytics/query/data-security/content-findings/top-n | write | analytics | Top integrations by content findings. |
| POST | client/v4/accounts/{id}/analytics/query/data-security/findings/summary | write | analytics | Data security findings summary. |
| POST | client/v4/accounts/{id}/analytics/query/data-security/findings/timeseries | write | analytics | Data security findings timeseries. |
| POST | client/v4/accounts/{id}/analytics/query/{id}/summary | read | analytics | Query analytics summary. |
| POST | client/v4/accounts/{id}/analytics/query/{id}/timeseries | read | analytics | Query analytics timeseries. |
| POST | client/v4/accounts/{id}/analytics/query/{id}/top-n | read | analytics | Query analytics top-N. |
| GET | client/v4/accounts/{id}/analytics/sql | read | analytics | Query analytics datasets. |
| POST | client/v4/accounts/{id}/analytics/sql | read | analytics | Query analytics datasets. |
| GET | client/v4/accounts/{id}/analytics/sql/introspection | read | analytics | List available analytics datasets. |
| GET | client/v4/analytics/sql | read | analytics | Query analytics datasets. |
| POST | client/v4/analytics/sql | read | analytics | Query analytics datasets. |
| GET | client/v4/analytics/sql/introspection | read | analytics | List available analytics datasets. |
| GET | client/v4/zones/{id}/analytics/colos | read | analytics (zone) | Get analytics by Co-locations (deprecated). |
| GET | client/v4/zones/{id}/analytics/dashboard | read | analytics (zone) | Get dashboard (deprecated). |
| GET | client/v4/zones/{id}/analytics/latency | read | analytics (zone) | Argo Analytics for a zone. |
| GET | client/v4/zones/{id}/analytics/latency/colos | read | analytics (zone) | Argo Analytics for a zone at different PoPs. |
| GET | client/v4/accounts/{id}/analytics_engine/sql | read | analytics engine | Execute an Analytics Engine SQL query via query parameter. |
| POST | client/v4/accounts/{id}/analytics_engine/sql | write | analytics engine | Execute an Analytics Engine SQL query via request body. |
| GET | `client/v4/zones/{id}/api_gateway/**` | read | api gateway (zone) | Every api gateway read, zone-level: configuration, discovery, labels, operations, schemas, settings, user schemas (16 endpoints). |
| PUT | client/v4/zones/{id}/api_gateway/configuration | write | api gateway (zone) | Update session identifier settings. |
| PATCH | client/v4/zones/{id}/api_gateway/discovery/operations | write | api gateway (zone) | Edit discovered web and API operations. |
| PATCH | client/v4/zones/{id}/api_gateway/discovery/operations/{id} | write | api gateway (zone) | Edit a discovered web or API operation. |
| POST | client/v4/zones/{id}/api_gateway/expression-template/fallthrough | write | api gateway (zone) | Generate a fallthrough WAF expression template (deprecated). |
| PUT | client/v4/zones/{id}/api_gateway/labels/managed/{id}/resources/operation | write | api gateway (zone) | Replace operations attached to a managed label. |
| POST | client/v4/zones/{id}/api_gateway/labels/user | write | api gateway (zone) | Create user-defined operation labels. |
| DELETE | client/v4/zones/{id}/api_gateway/labels/user | write | api gateway (zone) | Delete user-defined operation labels. |
| PUT | client/v4/zones/{id}/api_gateway/labels/user/{id} | write | api gateway (zone) | Update a user-defined operation label. |
| PATCH | client/v4/zones/{id}/api_gateway/labels/user/{id} | write | api gateway (zone) | Edit a user-defined operation label. |
| DELETE | client/v4/zones/{id}/api_gateway/labels/user/{id} | write | api gateway (zone) | Delete a user-defined operation label. |
| PUT | client/v4/zones/{id}/api_gateway/labels/user/{id}/resources/operation | write | api gateway (zone) | Replace operations attached to a user-defined label. |
| POST | client/v4/zones/{id}/api_gateway/operations | write | api gateway (zone) | Create web or API operations. |
| DELETE | client/v4/zones/{id}/api_gateway/operations | write | api gateway (zone) | Delete web or API operations. |
| POST | client/v4/zones/{id}/api_gateway/operations/item | write | api gateway (zone) | Create a web or API operation. |
| POST | client/v4/zones/{id}/api_gateway/operations/labels | write | api gateway (zone) | Attach labels to web or API operations. |
| PUT | client/v4/zones/{id}/api_gateway/operations/labels | write | api gateway (zone) | Replace labels on web or API operations. |
| DELETE | client/v4/zones/{id}/api_gateway/operations/labels | write | api gateway (zone) | Remove labels from web or API operations. |
| PATCH | client/v4/zones/{id}/api_gateway/operations/schema_validation | write | api gateway (zone) | Update multiple operation-level schema validation settings (deprecated). |
| DELETE | client/v4/zones/{id}/api_gateway/operations/{id} | write | api gateway (zone) | Delete a web or API operation. |
| POST | client/v4/zones/{id}/api_gateway/operations/{id}/labels | write | api gateway (zone) | Attach labels to a web or API operation. |
| PUT | client/v4/zones/{id}/api_gateway/operations/{id}/labels | write | api gateway (zone) | Replace labels on a web or API operation. |
| DELETE | client/v4/zones/{id}/api_gateway/operations/{id}/labels | write | api gateway (zone) | Remove labels from a web or API operation. |
| PUT | client/v4/zones/{id}/api_gateway/operations/{id}/schema_validation | write | api gateway (zone) | Update operation-level schema validation settings (deprecated). |
| PUT | client/v4/zones/{id}/api_gateway/settings/schema_validation | write | api gateway (zone) | Update zone level schema validation settings (deprecated). |
| PATCH | client/v4/zones/{id}/api_gateway/settings/schema_validation | write | api gateway (zone) | Update zone level schema validation settings (deprecated). |
| POST | client/v4/zones/{id}/api_gateway/user_schemas | write | api gateway (zone) | Upload a legacy schema (deprecated). |
| PATCH | client/v4/zones/{id}/api_gateway/user_schemas/{id} | write | api gateway (zone) | Enable validation for a schema (deprecated). |
| DELETE | client/v4/zones/{id}/api_gateway/user_schemas/{id} | write | api gateway (zone) | Delete a schema (deprecated). |
| GET | client/v4/accounts/{id}/argo/count_zones_enabled | read | argo | Get count of zones with Argo Smart Routing enabled for account. |
| GET | client/v4/zones/{id}/argo/smart_routing | read | argo (zone) | Get Argo Smart Routing setting. |
| PATCH | client/v4/zones/{id}/argo/smart_routing | write | argo (zone) | Patch Argo Smart Routing setting. |
| GET | client/v4/zones/{id}/argo/tiered_caching | read | argo (zone) | Get Tiered Cache. |
| PATCH | client/v4/zones/{id}/argo/tiered_caching | write | argo (zone) | Update Tiered Cache. |
| GET | `client/v4/accounts/{id}/artifacts/**` | read | artifacts | Every artifacts read, account-level: namespaces (11 endpoints). |
| POST | client/v4/accounts/{id}/artifacts/namespaces | write | artifacts | Create a namespace. |
| DELETE | client/v4/accounts/{id}/artifacts/namespaces/{id} | write | artifacts | Delete a namespace. |
| POST | client/v4/accounts/{id}/artifacts/namespaces/{id}/repos | write | artifacts | Create a repository. |
| DELETE | client/v4/accounts/{id}/artifacts/namespaces/{id}/repos/{id} | write | artifacts | Delete a repository. |
| POST | client/v4/accounts/{id}/artifacts/namespaces/{id}/repos/{id}/fork | write | artifacts | Fork a repository. |
| POST | client/v4/accounts/{id}/artifacts/namespaces/{id}/repos/{id}/import | write | artifacts | Import a repository. |
| POST | client/v4/accounts/{id}/artifacts/namespaces/{id}/tokens | write | artifacts | Create a repository token. |
| DELETE | client/v4/accounts/{id}/artifacts/namespaces/{id}/tokens/{id} | write | artifacts | Revoke a token. |
| GET | client/v4/accounts/{id}/audit_logs | read | audit logs | Get account audit logs. |
| POST | client/v4/accounts/{id}/autorag/rags/{id}/ai-search | write | autorag | AI Search. |
| GET | client/v4/accounts/{id}/autorag/rags/{id}/files | read | autorag | Files. |
| GET | client/v4/accounts/{id}/autorag/rags/{id}/jobs | read | autorag | List Jobs. |
| GET | client/v4/accounts/{id}/autorag/rags/{id}/jobs/{id} | read | autorag | Get a Job Details. |
| GET | client/v4/accounts/{id}/autorag/rags/{id}/jobs/{id}/logs | read | autorag | List Job Logs. |
| POST | client/v4/accounts/{id}/autorag/rags/{id}/search | write | autorag | Search. |
| PATCH | client/v4/accounts/{id}/autorag/rags/{id}/sync | write | autorag | Sync. |
| GET | client/v4/zones/{id}/available_plans | read | available plans (zone) | List Available Plans. |
| GET | client/v4/zones/{id}/available_plans/{id} | read | available plans (zone) | Available Plan Details. |
| GET | client/v4/zones/{id}/available_rate_plans | read | available rate plans (zone) | List Available Rate Plans. |
| GET | `client/v4/accounts/{id}/basin-catalog/**` | read | basin catalog | Every basin catalog read, account-level: credential, maintenance configs, namespaces (9 endpoints). |
| POST | client/v4/accounts/{id}/basin-catalog/{id}/credential | write | basin catalog | Store catalog credentials. |
| POST | client/v4/accounts/{id}/basin-catalog/{id}/delete | write | basin catalog | Delete Basin Catalog metadata. |
| POST | client/v4/accounts/{id}/basin-catalog/{id}/disable | write | basin catalog | Disable Basin Catalog. |
| POST | client/v4/accounts/{id}/basin-catalog/{id}/enable | write | basin catalog | Enable R2 bucket as a catalog. |
| POST | client/v4/accounts/{id}/basin-catalog/{id}/maintenance-configs | write | basin catalog | Update catalog maintenance configuration. |
| POST | client/v4/accounts/{id}/basin-catalog/{id}/namespaces/{id}/tables/{id}/maintenance-configs | write | basin catalog | Update table maintenance configuration. |
| POST | client/v4/accounts/{id}/basin-catalog/{id}/namespaces/{id}/tables/{id}/maintenance-configs/{id}/queue | write | basin catalog | Queue table maintenance. |
| GET | client/v4/accounts/{id}/billable/usage | read | billable | Get Account Usage (Version 2, Alpha, Restricted). |
| POST | client/v4/accounts/{id}/billable/usage | read | billable | Query Account Usage (Version 2, Alpha, Restricted). |
| GET | client/v4/accounts/{id}/billable/usage/billable-metrics | read | billable | List Account Billable Metrics (Version 2, Alpha, Restricted). |
| GET | client/v4/accounts/{id}/billable-usage | read | billable usage | Get Account Billable Usage (Version 1, Alpha). |
| GET | client/v4/accounts/{id}/billable-usage/info | read | billable usage | Get Account Billable Usage Info (Version 1, Alpha). |
| GET | `client/v4/accounts/{id}/billing/**` | read | billing | Every billing read, account-level: bad debt, credits, history, profile, spend policies, unpaid invoice, usage (10 endpoints). |
| POST | client/v4/accounts/{id}/billing/profile | write | billing | Create Billing Profile. |
| PUT | client/v4/accounts/{id}/billing/profile | write | billing | Update Billing Profile. |
| PATCH | client/v4/accounts/{id}/billing/profile | write | billing | Update Billing Email. |
| DELETE | client/v4/accounts/{id}/billing/profile | write | billing | Delete Billing Profile. |
| POST | client/v4/accounts/{id}/billing/profile/payment-method | write | billing | Create Payment Intent for Billing Profile. |
| POST | client/v4/accounts/{id}/billing/spend-policies | write | billing | Create Spend Policy. |
| PUT | client/v4/accounts/{id}/billing/spend-policies/{id} | write | billing | Update Spend Policy. |
| DELETE | client/v4/accounts/{id}/billing/spend-policies/{id} | write | billing | Delete Spend Policy. |
| POST | client/v4/billing/address-validation | write | billing | Validate Billing Address. |
| GET | client/v4/billing/rate_plans/{id} | read | billing | Get Rate Plan by Public Key. |
| GET | client/v4/zones/{id}/bot_management | read | bot management (zone) | Get Zone Bot Management Config. |
| PUT | client/v4/zones/{id}/bot_management | write | bot management (zone) | Update Zone Bot Management Config. |
| GET | client/v4/zones/{id}/bot_management/feedback | read | bot management (zone) | List zone feedback reports. |
| POST | client/v4/zones/{id}/bot_management/feedback | write | bot management (zone) | Submit a feedback report. |
| GET | client/v4/accounts/{id}/botnet_feed/asn/{id}/day_report | read | botnet feed | Get daily report. |
| GET | client/v4/accounts/{id}/botnet_feed/asn/{id}/full_report | read | botnet feed | Get full report. |
| GET | client/v4/accounts/{id}/botnet_feed/configs/asn | read | botnet feed | Get list of ASNs. |
| DELETE | client/v4/accounts/{id}/botnet_feed/configs/asn/{id} | write | botnet feed | Delete an ASN. |
| GET | `client/v4/accounts/{id}/brand-protection/**` | read | brand protection | Every brand protection read, account-level: alerts, brands, domain info, logo matches, logos, matches, queries, recent submissions, submission info, total queries, and more (16 endpoints). |
| PATCH | client/v4/accounts/{id}/brand-protection/alerts | write | brand protection | Update alerts on submitted domains by ID (deprecated). |
| PATCH | client/v4/accounts/{id}/brand-protection/alerts/clear | write | brand protection | Update verification statuses of tracked URLs to awaiting by ID (deprecated). |
| PATCH | client/v4/accounts/{id}/brand-protection/alerts/refute | write | brand protection | Update verification statuses of tracked URLs to disproven by ID (deprecated). |
| PATCH | client/v4/accounts/{id}/brand-protection/alerts/verify | write | brand protection | Update verification statuses of tracked URLs to confirmed by ID (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/brands | write | brand protection | Create new brands (deprecated). |
| DELETE | client/v4/accounts/{id}/brand-protection/brands | write | brand protection | Delete brands by ID (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/brands/patterns | write | brand protection | Create new patterns for brands by ID (deprecated). |
| DELETE | client/v4/accounts/{id}/brand-protection/brands/patterns | write | brand protection | Delete patterns for brands by ID (deprecated). |
| PATCH | client/v4/accounts/{id}/brand-protection/clear | write | brand protection | Update verification statuses of submitted URLs to awaiting by ID (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/logos | write | brand protection | Create new saved logo queries from image files (deprecated). |
| DELETE | client/v4/accounts/{id}/brand-protection/logos/{id} | write | brand protection | Delete saved logo queries by ID (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/queries | write | brand protection | Create new saved string queries (deprecated). |
| PATCH | client/v4/accounts/{id}/brand-protection/queries | write | brand protection | Update saved string queries by ID (deprecated). |
| DELETE | client/v4/accounts/{id}/brand-protection/queries | write | brand protection | Delete saved string queries by ID (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/queries/bulk | write | brand protection | Create new saved string queries in bulk (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/queries/{id}/matches/{id}/dismiss | write | brand protection | Dismiss a match for a saved string query (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/queries/{id}/matches/{id}/undismiss | write | brand protection | Undismiss a match for a saved string query (deprecated). |
| PATCH | client/v4/accounts/{id}/brand-protection/refute | write | brand protection | Update verification statuses of submitted URLs to disproven by ID (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/scan-logo | write | brand protection | Create new logo queries from image files (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/scan-page | write | brand protection | Create new logo queries from URLs (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/search | write | brand protection | Create new string queries (deprecated). |
| POST | client/v4/accounts/{id}/brand-protection/submit | write | brand protection | Create new URL submissions (deprecated). |
| PATCH | client/v4/accounts/{id}/brand-protection/verify | write | brand protection | Update verification statuses of submitted URLs to confirmed by ID (deprecated). |
| GET | client/v4/accounts/{id}/browser-extension/config | read | browser extension | Get browser extension configuration. |
| POST | client/v4/accounts/{id}/browser-extension/config | write | browser extension | Create browser extension configuration. |
| PUT | client/v4/accounts/{id}/browser-extension/config | write | browser extension | Update browser extension configuration. |
| DELETE | client/v4/accounts/{id}/browser-extension/config | write | browser extension | Delete browser extension configuration. |
| GET | client/v4/accounts/{id}/browser-extension/config/inventories | read | browser extension | List browser extension inventories. |
| GET | client/v4/accounts/{id}/browser-extension/config/inventories/{id} | read | browser extension | Get a single browser extension inventory. |
| POST | client/v4/accounts/{id}/browser-extension/config/logs/extension-events/search | read | browser extension | Search browser extension event logs. |
| POST | client/v4/accounts/{id}/browser-extension/config/logs/extension-events/timeseries | read | browser extension | Query browser extension event timeseries. |
| GET | `client/v4/accounts/{id}/browser-rendering/**` | read | browser rendering | Every browser rendering read, account-level: crawl, devtools, recording (6 endpoints; 6 that return credentials are excluded). |
| POST | client/v4/accounts/{id}/browser-rendering/accessibilityTree | write | browser rendering | Get accessibility tree page. |
| POST | client/v4/accounts/{id}/browser-rendering/content | write | browser rendering | Get HTML content. |
| POST | client/v4/accounts/{id}/browser-rendering/crawl | write | browser rendering | Crawl websites. |
| DELETE | client/v4/accounts/{id}/browser-rendering/crawl/{id} | write | browser rendering | Cancel a crawl job. |
| POST | client/v4/accounts/{id}/browser-rendering/devtools/browser | write | browser rendering | Get a browser session ID. |
| DELETE | client/v4/accounts/{id}/browser-rendering/devtools/browser/{id} | write | browser rendering | Close browser session. |
| GET | client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json | write | browser rendering | List targets. |
| GET | client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/activate/{id} | write | browser rendering | Activate a browser target. |
| GET | client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/close/{id} | write | browser rendering | Close a browser target. |
| GET | client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/list | write | browser rendering | List targets. |
| GET | client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/list/{id} | write | browser rendering | Get a target by ID. |
| PUT | client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/new | write | browser rendering | Open a new browser tab. |
| GET | client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/json/version | write | browser rendering | Get browser version metadata. |
| POST | client/v4/accounts/{id}/browser-rendering/devtools/browser/{id}/live_view | write | browser rendering | Mint live view URLs for a browser session. |
| POST | client/v4/accounts/{id}/browser-rendering/json | write | browser rendering | Get json. |
| POST | client/v4/accounts/{id}/browser-rendering/links | write | browser rendering | Get Links. |
| POST | client/v4/accounts/{id}/browser-rendering/markdown | write | browser rendering | Get markdown. |
| POST | client/v4/accounts/{id}/browser-rendering/pdf | write | browser rendering | Get PDF. |
| POST | client/v4/accounts/{id}/browser-rendering/scrape | write | browser rendering | Scrape elements. |
| POST | client/v4/accounts/{id}/browser-rendering/screenshot | write | browser rendering | Get screenshot. |
| POST | client/v4/accounts/{id}/browser-rendering/script | write | browser rendering | Dynamic Script - execute code and return browser session details. |
| POST | client/v4/accounts/{id}/browser-rendering/script/{id} | write | browser rendering | Dynamic Script - execute code in an existing browser session. |
| POST | client/v4/accounts/{id}/browser-rendering/snapshot | write | browser rendering | Capture multiple page formats. |
| GET | `client/v4/accounts/{id}/builds/**` | read | builds | Every builds read, account-level: account, builds, repos, tokens, triggers, workers (16 endpoints). |
| PUT | client/v4/accounts/{id}/builds/builds/{id}/cancel | write | builds | Cancel a Workers build. |
| PUT | client/v4/accounts/{id}/builds/repos/connections | write | builds | Create or update a repository connection. |
| DELETE | client/v4/accounts/{id}/builds/repos/connections/{id} | write | builds | Delete a repository connection. |
| POST | client/v4/accounts/{id}/builds/tokens | write | builds | Create build token. |
| DELETE | client/v4/accounts/{id}/builds/tokens/{id} | write | builds | Delete a build token. |
| POST | client/v4/accounts/{id}/builds/triggers | write | builds | Create a build trigger. |
| PATCH | client/v4/accounts/{id}/builds/triggers/{id} | write | builds | Update a build trigger. |
| DELETE | client/v4/accounts/{id}/builds/triggers/{id} | write | builds | Delete a build trigger. |
| POST | client/v4/accounts/{id}/builds/triggers/{id}/builds | write | builds | Start a Workers build. |
| PATCH | client/v4/accounts/{id}/builds/triggers/{id}/environment_variables | write | builds | Set build variables. |
| DELETE | client/v4/accounts/{id}/builds/triggers/{id}/environment_variables/{id} | write | builds | Delete a build variable. |
| POST | client/v4/accounts/{id}/builds/triggers/{id}/purge_build_cache | write | builds | Purge a trigger’s build cache. |
| POST | client/v4/accounts/{id}/builds/workers | write | builds | Create Worker build configuration. |
| PATCH | client/v4/accounts/{id}/builds/workers/{id} | write | builds | Update Worker build configuration. |
| DELETE | client/v4/accounts/{id}/builds/workers/{id} | write | builds | Delete Worker build configuration. |
| POST | client/v4/accounts/{id}/builds/workers/{id}/builds | write | builds | Start a Worker build. |
| POST | client/v4/accounts/{id}/builds/workers/{id}/builds/{id}/retry | write | builds | Retry a Worker build. |
| POST | client/v4/accounts/{id}/builds/workers/{id}/deploy_hooks | write | builds | Create a deploy hook. |
| PUT | client/v4/accounts/{id}/builds/workers/{id}/deploy_hooks/{id} | write | builds | Update a deploy hook. |
| DELETE | client/v4/accounts/{id}/builds/workers/{id}/deploy_hooks/{id} | write | builds | Delete a deploy hook. |
| POST | client/v4/accounts/{id}/builds/workers/{id}/migrate_to_previews | write | builds | Migrate worker to previews. |
| PATCH | client/v4/accounts/{id}/builds/workers/{id}/previews/{id} | write | builds | Update preview. |
| POST | client/v4/accounts/{id}/builds/workers/{id}/previews/{id}/builds | write | builds | Create preview build. |
| POST | client/v4/accounts/{id}/builds/workers/{id}/purge_build_cache | write | builds | Purge a Worker’s build cache. |
| POST | client/v4/accounts/{id}/bulk/subscriptions | write | bulk | Create Subscriptions. |
| GET | `client/v4/zones/{id}/cache/**` | read | cache (zone) | Every cache read, zone-level: cache reserve, cache reserve clear, origin cloud regions, origin post quantum encryption, regional tiered cache, tiered cache smart topology enable, variants (9 endpoints). |
| PATCH | client/v4/zones/{id}/cache/cache_reserve | write | cache (zone) | Change Cache Reserve setting. |
| POST | client/v4/zones/{id}/cache/cache_reserve_clear | write | cache (zone) | Start Cache Reserve Clear. |
| POST | client/v4/zones/{id}/cache/origin_cloud_regions | write | cache (zone) | Create an origin cloud region mapping (deprecated). |
| PATCH | client/v4/zones/{id}/cache/origin_cloud_regions | write | cache (zone) | Create or update an origin cloud region mapping (deprecated). |
| PATCH | client/v4/zones/{id}/cache/origin_cloud_regions/batch | write | cache (zone) | Batch create or update origin cloud region mappings (deprecated). |
| DELETE | client/v4/zones/{id}/cache/origin_cloud_regions/batch | write | cache (zone) | Batch delete origin cloud region mappings (deprecated). |
| DELETE | client/v4/zones/{id}/cache/origin_cloud_regions/{id} | write | cache (zone) | Delete an origin cloud region mapping (deprecated). |
| PUT | client/v4/zones/{id}/cache/origin_post_quantum_encryption | write | cache (zone) | Change Origin Post-Quantum Encryption setting (deprecated). |
| PATCH | client/v4/zones/{id}/cache/regional_tiered_cache | write | cache (zone) | Change Regional Tiered Cache setting. |
| POST | client/v4/zones/{id}/cache/tiered_cache_smart_topology_enable | write | cache (zone) | Create Smart Tiered Cache setting. |
| PATCH | client/v4/zones/{id}/cache/tiered_cache_smart_topology_enable | write | cache (zone) | Patch Smart Tiered Cache setting. |
| DELETE | client/v4/zones/{id}/cache/tiered_cache_smart_topology_enable | write | cache (zone) | Delete Smart Tiered Cache setting. |
| PATCH | client/v4/zones/{id}/cache/variants | write | cache (zone) | Change variants setting. |
| DELETE | client/v4/zones/{id}/cache/variants | write | cache (zone) | Delete variants setting. |
| GET | client/v4/accounts/{id}/calls/apps | read | calls | List apps. |
| POST | client/v4/accounts/{id}/calls/apps | write | calls | Create an SFU app. |
| GET | client/v4/accounts/{id}/calls/apps/{id} | read | calls | Retrieve SFU app details. |
| PUT | client/v4/accounts/{id}/calls/apps/{id} | write | calls | Update SFU app details. |
| DELETE | client/v4/accounts/{id}/calls/apps/{id} | write | calls | Delete an SFU app. |
| GET | client/v4/accounts/{id}/calls/turn_keys | read | calls | List TURN keys. |
| POST | client/v4/accounts/{id}/calls/turn_keys | write | calls | Create a TURN key. |
| GET | client/v4/accounts/{id}/calls/turn_keys/{id} | read | calls | Retrieve TURN key details. |
| PUT | client/v4/accounts/{id}/calls/turn_keys/{id} | write | calls | Update TURN key details. |
| DELETE | client/v4/accounts/{id}/calls/turn_keys/{id} | write | calls | Delete TURN key. |
| GET | client/v4/zones/{id}/certificate_authorities/hostname_associations | read | certificate authorities (zone) | List Hostname Associations. |
| PUT | client/v4/zones/{id}/certificate_authorities/hostname_associations | write | certificate authorities (zone) | Replace Hostname Associations. |
| GET | client/v4/certificates | read | certificates | List Certificates. |
| POST | client/v4/certificates | write | certificates | Create Certificate. |
| GET | client/v4/certificates/{id} | read | certificates | Get Certificate. |
| DELETE | client/v4/certificates/{id} | write | certificates | Revoke Certificate. |
| GET | `client/v4/accounts/{id}/cfd_tunnel/**` | read | cfd tunnel | Every cfd tunnel read, account-level: configurations, connections, connectors (5 endpoints; 1 that return credentials is excluded). |
| POST | client/v4/accounts/{id}/cfd_tunnel | write | cfd tunnel | Create a Cloudflare Tunnel. |
| PATCH | client/v4/accounts/{id}/cfd_tunnel/{id} | write | cfd tunnel | Update a Cloudflare Tunnel. |
| DELETE | client/v4/accounts/{id}/cfd_tunnel/{id} | write | cfd tunnel | Delete a Cloudflare Tunnel. |
| PUT | client/v4/accounts/{id}/cfd_tunnel/{id}/configurations | write | cfd tunnel | Update Tunnel configuration. |
| DELETE | client/v4/accounts/{id}/cfd_tunnel/{id}/configurations | write | cfd tunnel | Reset Tunnel configuration. |
| DELETE | client/v4/accounts/{id}/cfd_tunnel/{id}/connections | write | cfd tunnel | Clean up Cloudflare Tunnel connections. |
| POST | client/v4/accounts/{id}/cfd_tunnel/{id}/management | write | cfd tunnel | Get a Cloudflare Tunnel management token. |
| GET | client/v4/accounts/{id}/cfd_tunnel/{id}/token | write | cfd tunnel | Get a Cloudflare Tunnel token. |
| GET | client/v4/accounts/{id}/challenges/widgets | read | challenges | List Turnstile Widgets. |
| POST | client/v4/accounts/{id}/challenges/widgets | write | challenges | Create a Turnstile Widget. |
| GET | client/v4/accounts/{id}/challenges/widgets/{id} | write | challenges | Turnstile Widget Details. |
| PUT | client/v4/accounts/{id}/challenges/widgets/{id} | write | challenges | Update a Turnstile Widget. |
| DELETE | client/v4/accounts/{id}/challenges/widgets/{id} | write | challenges | Delete a Turnstile Widget. |
| POST | client/v4/accounts/{id}/challenges/widgets/{id}/rotate_secret | write | challenges | Rotate Secret for a Turnstile Widget. |
| GET | client/v4/zones/{id}/client_certificates | read | client certificates (zone) | List Client Certificates. |
| POST | client/v4/zones/{id}/client_certificates | write | client certificates (zone) | Create Client Certificate. |
| GET | client/v4/zones/{id}/client_certificates/{id} | read | client certificates (zone) | Client Certificate Details. |
| PATCH | client/v4/zones/{id}/client_certificates/{id} | write | client certificates (zone) | Reactivate Client Certificate. |
| DELETE | client/v4/zones/{id}/client_certificates/{id} | write | client certificates (zone) | Revoke Client Certificate. |
| POST | client/v4/accounts/{id}/client-secret | write | client secret | Create Setup Intent. |
| GET | client/v4/zones/{id}/cloud_connector/rules | read | cloud connector (zone) | Rules. |
| PUT | client/v4/zones/{id}/cloud_connector/rules | write | cloud connector (zone) | Put Rules. |
| GET | `client/v4/accounts/{id}/cloudforce-one/**` | read | cloudforce one | Every cloudforce one read, account-level: banner, binary, events, requests, rules, scans, v2 (129 endpoints). |
| POST | client/v4/accounts/{id}/cloudforce-one/binary | write | cloudforce one | Posts a file to Binary Storage. |
| POST | client/v4/accounts/{id}/cloudforce-one/events | read | cloudforce one | Search events. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/categories/create | write | cloudforce one | Create an event category. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/categories/{id} | write | cloudforce one | Update an event category (legacy) (deprecated). |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/categories/{id} | write | cloudforce one | Update an event category (legacy) (deprecated). |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/categories/{id} | write | cloudforce one | Delete an event category (legacy) (deprecated). |
| POST | client/v4/accounts/{id}/cloudforce-one/events/create | write | cloudforce one | Create an event. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/create/bulk | write | cloudforce one | Create events in bulk. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/-/groups | write | cloudforce one | Create an account group. |
| PUT | client/v4/accounts/{id}/cloudforce-one/events/dataset/-/groups/{id} | write | cloudforce one | Update an account group. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/dataset/-/groups/{id} | write | cloudforce one | Delete an account group. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/-/groups/{id}/members | write | cloudforce one | Add an account to a group. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/dataset/-/groups/{id}/members/{id} | write | cloudforce one | Remove an account from a group. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/create | write | cloudforce one | Create a dataset. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id} | write | cloudforce one | Update a dataset. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id} | write | cloudforce one | Update a dataset. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id} | write | cloudforce one | Delete a dataset. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/copy | write | cloudforce one | Copy events to another dataset. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/indicatorTypes/create | write | cloudforce one | Create an indicator type. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/indicators | write | cloudforce one | Delete indicators in bulk. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/indicators/bulk | write | cloudforce one | Create indicators in bulk. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/indicators/create | write | cloudforce one | Create an indicator. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/indicators/{id} | write | cloudforce one | Update an indicator. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/indicators/{id} | write | cloudforce one | Delete an indicator. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/indicators/{id}/relationships | write | cloudforce one | Create an indicator relationship. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/indicators/{id}/relationships/{id} | write | cloudforce one | Update an indicator relationship. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/indicators/{id}/relationships/{id} | write | cloudforce one | Delete an indicator relationship. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/move | write | cloudforce one | Move events to another dataset. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/permissions | write | cloudforce one | Grant access to a dataset. |
| PUT | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/permissions/{id} | write | cloudforce one | Change a dataset permission. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/dataset/{id}/permissions/{id} | write | cloudforce one | Revoke access to a dataset. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/datasets/populate | write | cloudforce one | Rebuild dataset lookup lists. |
| PUT | client/v4/accounts/{id}/cloudforce-one/events/datasets/preferences | write | cloudforce one | Set default datasets. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/datasets/preferences | write | cloudforce one | Remove default datasets. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/datasets/{id}/events | write | cloudforce one | Delete events. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/event-categories/by-id/{id} | write | cloudforce one | Update an event category. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/event-categories/by-id/{id} | write | cloudforce one | Update an event category. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/event-categories/by-id/{id} | write | cloudforce one | Delete an event category. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/event_tag/{id} | write | cloudforce one | Remove tags from an event (legacy). |
| POST | client/v4/accounts/{id}/cloudforce-one/events/event_tag/{id}/create | write | cloudforce one | Add tags to an event (legacy). |
| POST | client/v4/accounts/{id}/cloudforce-one/events/graphql | write | cloudforce one | Run a GraphQL aggregation over events. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/queries/create | write | cloudforce one | Create a saved event query. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/queries/{id} | write | cloudforce one | Update a saved event query. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/queries/{id} | write | cloudforce one | Update a saved event query. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/queries/{id} | write | cloudforce one | Delete a saved event query. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/relate/{id} | write | cloudforce one | Remove event references (legacy). |
| POST | client/v4/accounts/{id}/cloudforce-one/events/relate/{id}/create | write | cloudforce one | Add event references (legacy). |
| POST | client/v4/accounts/{id}/cloudforce-one/events/relationships/create | write | cloudforce one | Create event relationships. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/tag-categories/{id} | write | cloudforce one | Update a tag category. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/tag-categories/{id} | write | cloudforce one | Delete a tag category. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/tags/categories/create | write | cloudforce one | Create a tag category. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/tags/categories/{id} | write | cloudforce one | Update a tag category (legacy) (deprecated). |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/tags/categories/{id} | write | cloudforce one | Delete a tag category (legacy) (deprecated). |
| POST | client/v4/accounts/{id}/cloudforce-one/events/tags/create | write | cloudforce one | Create a tag. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/tags/{id} | write | cloudforce one | Update a tag. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/tags/{id} | write | cloudforce one | Delete a tag. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/tags/{id}/relationships | write | cloudforce one | Create a tag relationship. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/tags/{id}/relationships/{id} | write | cloudforce one | Update a tag relationship. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/tags/{id}/relationships/{id} | write | cloudforce one | Delete a tag relationship. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/update/bulk | write | cloudforce one | Update events in bulk. |
| POST | client/v4/accounts/{id}/cloudforce-one/events/{id} | write | cloudforce one | Update an event. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/{id} | write | cloudforce one | Update an event. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/events/{id}/delete | write | cloudforce one | Delete events (legacy) (deprecated). |
| POST | client/v4/accounts/{id}/cloudforce-one/events/{id}/raw/{id} | write | cloudforce one | Update raw event data by raw ID (legacy). |
| PATCH | client/v4/accounts/{id}/cloudforce-one/events/{id}/raw/{id} | write | cloudforce one | Update raw event data by raw ID (legacy). |
| POST | client/v4/accounts/{id}/cloudforce-one/requests | read | cloudforce one | List Requests. |
| POST | client/v4/accounts/{id}/cloudforce-one/requests/new | write | cloudforce one | Create a New Request. |
| POST | client/v4/accounts/{id}/cloudforce-one/requests/priority | read | cloudforce one | List Priority Intelligence Requirements. |
| POST | client/v4/accounts/{id}/cloudforce-one/requests/priority/new | write | cloudforce one | Create a New Priority Intelligence Requirement. |
| PUT | client/v4/accounts/{id}/cloudforce-one/requests/priority/{id} | write | cloudforce one | Update a Priority Intelligence Requirement. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/requests/priority/{id} | write | cloudforce one | Delete a Priority Intelligence Requirement. |
| PUT | client/v4/accounts/{id}/cloudforce-one/requests/{id} | write | cloudforce one | Update a Request. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/requests/{id} | write | cloudforce one | Delete a Request. |
| POST | client/v4/accounts/{id}/cloudforce-one/requests/{id}/asset | read | cloudforce one | List Request Assets. |
| POST | client/v4/accounts/{id}/cloudforce-one/requests/{id}/asset/new | write | cloudforce one | Create a New Request Asset. |
| PUT | client/v4/accounts/{id}/cloudforce-one/requests/{id}/asset/{id} | write | cloudforce one | Update a Request Asset. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/requests/{id}/asset/{id} | write | cloudforce one | Delete a Request Asset. |
| POST | client/v4/accounts/{id}/cloudforce-one/requests/{id}/message | read | cloudforce one | List Request Messages. |
| POST | client/v4/accounts/{id}/cloudforce-one/requests/{id}/message/new | write | cloudforce one | Create a New Request Message. |
| PUT | client/v4/accounts/{id}/cloudforce-one/requests/{id}/message/{id} | write | cloudforce one | Update a Request Message. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/requests/{id}/message/{id} | write | cloudforce one | Delete a Request Message. |
| POST | client/v4/accounts/{id}/cloudforce-one/rules | write | cloudforce one | Create a rule. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/rules | write | cloudforce one | Delete all rules. |
| POST | client/v4/accounts/{id}/cloudforce-one/rules/approvals/{id}/cancel | write | cloudforce one | Cancel a pending approval. |
| POST | client/v4/accounts/{id}/cloudforce-one/rules/approvals/{id}/resubmit | write | cloudforce one | Revise and resubmit a rejected approval. |
| POST | client/v4/accounts/{id}/cloudforce-one/rules/exemptions | write | cloudforce one | Add patterns to exemption rules. |
| PUT | client/v4/accounts/{id}/cloudforce-one/rules/exemptions | write | cloudforce one | Update exemption rule patterns. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/rules/exemptions | write | cloudforce one | Remove patterns from exemption rules. |
| POST | client/v4/accounts/{id}/cloudforce-one/rules/structured | write | cloudforce one | Create an email rule. |
| PUT | client/v4/accounts/{id}/cloudforce-one/rules/structured/approvals/{id} | write | cloudforce one | Update a pending structured email rule approval. |
| POST | client/v4/accounts/{id}/cloudforce-one/rules/structured/approvals/{id}/resubmit | write | cloudforce one | Revise and resubmit a rejected structured email rule approval. |
| POST | client/v4/accounts/{id}/cloudforce-one/rules/structured/validate | write | cloudforce one | Validate an email rule. |
| PUT | client/v4/accounts/{id}/cloudforce-one/rules/structured/{id} | write | cloudforce one | Update an email rule. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/rules/structured/{id} | write | cloudforce one | Delete an email rule. |
| POST | client/v4/accounts/{id}/cloudforce-one/rules/structured/{id}/test | write | cloudforce one | Test an email rule. |
| POST | client/v4/accounts/{id}/cloudforce-one/rules/validate | write | cloudforce one | Validate rule with context. |
| PUT | client/v4/accounts/{id}/cloudforce-one/rules/{id} | write | cloudforce one | Update a rule. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/rules/{id} | write | cloudforce one | Delete a rule. |
| POST | client/v4/accounts/{id}/cloudforce-one/scans/config | write | cloudforce one | Create a new Scan Config. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/scans/config/{id} | write | cloudforce one | Update an existing Scan Config. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/scans/config/{id} | write | cloudforce one | Delete a Scan Config. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/domain/matches/bulk-dismiss | write | cloudforce one | Bulk dismiss or undismiss matches. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/domain/queries | write | cloudforce one | Create domain query. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/domain/queries/{id} | write | cloudforce one | Update domain query. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/domain/queries/{id} | write | cloudforce one | Delete domain query. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/domain/trial | write | cloudforce one | Analyze domains for brand impersonation. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/letter/generate | write | cloudforce one | Generate takedown letter. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/letter/templates | write | cloudforce one | Create letter template. |
| PUT | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/letter/templates/{id} | write | cloudforce one | Update letter template. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/letter/templates/{id} | write | cloudforce one | Delete letter template. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/logo/queries | write | cloudforce one | Create logo query. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/logo/queries/{id} | write | cloudforce one | Delete logo query. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/logo/search | read | cloudforce one | Search scanned images. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/queries/{id}/matches/{id}/dismiss | write | cloudforce one | Dismiss a domain match. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/queries/{id}/matches/{id}/undismiss | write | cloudforce one | Undismiss a domain match. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/takedown-notices | write | cloudforce one | Create takedown notice. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/takedown-notices/lookup | read | cloudforce one | Lookup takedown notices by domains. |
| PUT | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/takedown-notices/{id} | write | cloudforce one | Update takedown notice. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/takedown-notices/{id} | write | cloudforce one | Delete takedown notice. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/takedown-notices/{id}/letters | write | cloudforce one | Create takedown letter. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/takedown-notices/{id}/letters/{id} | write | cloudforce one | Delete takedown letter. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/brand-protection/url/submit | write | cloudforce one | Submit a URL for scanning. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/collections | write | cloudforce one | Create a new collection. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/collections/{id} | write | cloudforce one | Update collection. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/collections/{id} | write | cloudforce one | Delete collection. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/collections/{id}/columns | write | cloudforce one | Add column to collection. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/collections/{id}/columns/{id} | write | cloudforce one | Update column. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/collections/{id}/columns/{id} | write | cloudforce one | Delete column. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/collections/{id}/items | write | cloudforce one | Create item(s). |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/collections/{id}/items/{id} | write | cloudforce one | Update collection item. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/collections/{id}/items/{id} | write | cloudforce one | Delete collection item. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/collections/{id}/search | read | cloudforce one | Search items (advanced filtering). |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/credential-monitor/domains | write | cloudforce one | Create monitored domain. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/credential-monitor/domains/{id} | write | cloudforce one | Delete monitored domain. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/events/graphql | write | cloudforce one | Run a GraphQL aggregation over events (legacy). |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence | write | cloudforce one | Create a priority intelligence requirement. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/filters/generate | write | cloudforce one | Generate event filters from a PIR. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/interests | write | cloudforce one | Create an account interest for PIR Option 2. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/interests/backtests | write | cloudforce one | Backtest account-interest change detection. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/interests/evaluations | write | cloudforce one | Evaluate recent event-dated changes for account interests. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/interests/{id} | write | cloudforce one | Update an account interest for PIR Option 2. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/interests/{id} | write | cloudforce one | Delete an account interest for PIR Option 2. |
| PUT | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/profile | write | cloudforce one | Create or replace the organization profile. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/profile | write | cloudforce one | Delete the organization profile. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/quota | write | cloudforce one | Get PIR quota for an account. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/resolve | write | cloudforce one | Resolve structured PIR answers without saving. |
| PUT | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/{id} | write | cloudforce one | Update a priority intelligence requirement. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/{id} | write | cloudforce one | Delete a priority intelligence requirement. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/priority-intelligence/{id}/matches | write | cloudforce one | Triage a priority intelligence requirement’s matched events. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/requests/{id} | write | cloudforce one | Creates a new RFI. |
| PUT | client/v4/accounts/{id}/cloudforce-one/v2/requests/{id}/{id} | write | cloudforce one | Update an RFI. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/requests/{id}/{id}/assets/upload | write | cloudforce one | Upload asset to request (Customer). |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/requests/{id}/{id}/messages/new | write | cloudforce one | Create a customer follow-on message on an RFI request. |
| PUT | client/v4/accounts/{id}/cloudforce-one/v2/requests/{id}/{id}/messages/{id} | write | cloudforce one | Update/publish a message for an RFI request. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/search | read | cloudforce one | Search threat intelligence. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/articles | write | cloudforce one | Bulk update Threat Signals article read status. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/articles/{id} | write | cloudforce one | Update Threat Signals article read status. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/articles/{id}/reprocess | write | cloudforce one | Reprocess a Threat Signals article. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/articles/{id}/skills/{id}/run | write | cloudforce one | Run and persist skill output for a Threat Signals article. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/articles/{id}/tag | write | cloudforce one | Generate Threat Signals article AI tags. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/articles/{id}/tags | write | cloudforce one | Add tag to Threat Signals article. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/articles/{id}/tags/{id} | write | cloudforce one | Remove tag from Threat Signals article. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/feeds | write | cloudforce one | Create Threat Signals feed. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/feeds/poll | write | cloudforce one | Trigger Threat Signals feed poll. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/feeds/{id} | write | cloudforce one | Update Threat Signals feed. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/feeds/{id} | write | cloudforce one | Delete Threat Signals feed. |
| PUT | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/feeds/{id}/skills | write | cloudforce one | Set Threat Signals feed skills. |
| POST | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/skills | write | cloudforce one | Create Threat Signals skill. |
| PATCH | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/skills/{id} | write | cloudforce one | Update Threat Signals skill. |
| DELETE | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/skills/{id} | write | cloudforce one | Delete Threat Signals skill. |
| PUT | client/v4/accounts/{id}/cloudforce-one/v2/threat-signals/skills/{id}/tag-categories | write | cloudforce one | Replace Threat Signals skill tag categories. |
| GET | `client/v4/accounts/{id}/cni/**` | read | cni | Every cni read, account-level: cnis, interconnects, settings, slots (10 endpoints). |
| POST | client/v4/accounts/{id}/cni/cnis | write | cni | Create a new CNI object. |
| PUT | client/v4/accounts/{id}/cni/cnis/{id} | write | cni | Modify stored information about a CNI object. |
| DELETE | client/v4/accounts/{id}/cni/cnis/{id} | write | cni | Delete a specified CNI object. |
| POST | client/v4/accounts/{id}/cni/interconnects | write | cni | Create a new interconnect. |
| DELETE | client/v4/accounts/{id}/cni/interconnects/{id} | write | cni | Delete an interconnect object. |
| PUT | client/v4/accounts/{id}/cni/settings | write | cni | Update the current settings for the active account. |
| GET | client/v4/accounts/{id}/connectivity/directory/services | read | connectivity | List Workers VPC connectivity services. |
| POST | client/v4/accounts/{id}/connectivity/directory/services | write | connectivity | Create Workers VPC connectivity service. |
| GET | client/v4/accounts/{id}/connectivity/directory/services/{id} | read | connectivity | Get Workers VPC connectivity service. |
| PUT | client/v4/accounts/{id}/connectivity/directory/services/{id} | write | connectivity | Update Workers VPC connectivity service. |
| DELETE | client/v4/accounts/{id}/connectivity/directory/services/{id} | write | connectivity | Delete Workers VPC connectivity service. |
| GET | `client/v4/accounts/{id}/containers/**` | read | containers | Every containers read, account-level: applications, registries, usage (8 endpoints). |
| POST | client/v4/accounts/{id}/containers/applications | write | containers | Create a new application. |
| PATCH | client/v4/accounts/{id}/containers/applications/{id} | write | containers | Modify an application. |
| DELETE | client/v4/accounts/{id}/containers/applications/{id} | write | containers | Delete a single application by id. |
| POST | client/v4/accounts/{id}/containers/applications/{id}/rollouts | write | containers | Create a new rollout for an application. |
| POST | client/v4/accounts/{id}/containers/image-preparations | write | containers | Prepare a container image. |
| POST | client/v4/accounts/{id}/containers/registries | write | containers | Configure a private external image registry. |
| DELETE | client/v4/accounts/{id}/containers/registries/{id} | write | containers | Delete a registry from the account. |
| POST | client/v4/accounts/{id}/containers/registries/{id}/credentials | write | containers | Generate a JWT to interact with the specified image registry. |
| POST | client/v4/zones/{id}/content-upload-scan/disable | write | content upload scan (zone) | Disable Content Scanning for a zone. |
| POST | client/v4/zones/{id}/content-upload-scan/enable | write | content upload scan (zone) | Enable Content Scanning for a zone. |
| GET | client/v4/zones/{id}/content-upload-scan/payloads | read | content upload scan (zone) | List the Content Scanning custom expressions of a zone. |
| POST | client/v4/zones/{id}/content-upload-scan/payloads | write | content upload scan (zone) | Create Content Scanning custom expressions for a zone. |
| PATCH | client/v4/zones/{id}/content-upload-scan/payloads/{id} | write | content upload scan (zone) | Update a Content Scanning custom expression for a zone. |
| DELETE | client/v4/zones/{id}/content-upload-scan/payloads/{id} | write | content upload scan (zone) | Delete a Content Scanning custom expression from a zone. |
| GET | client/v4/zones/{id}/content-upload-scan/settings | read | content upload scan (zone) | Get the Content Scanning status for a zone. |
| PUT | client/v4/zones/{id}/content-upload-scan/settings | write | content upload scan (zone) | Update the Content Scanning status for a zone. |
| GET | client/v4/zones/{id}/ct/alerting | read | ct (zone) | Get CT Alerting Subscription. |
| PATCH | client/v4/zones/{id}/ct/alerting | write | ct (zone) | Update CT Alerting Subscription. |
| GET | client/v4/zones/{id}/custom_certificates | read | custom certificates (zone) | List SSL Configurations. |
| POST | client/v4/zones/{id}/custom_certificates | write | custom certificates (zone) | Create SSL Configuration. |
| PUT | client/v4/zones/{id}/custom_certificates/prioritize | write | custom certificates (zone) | Re-prioritize SSL Certificates. |
| GET | client/v4/zones/{id}/custom_certificates/{id} | read | custom certificates (zone) | SSL Configuration Details. |
| PATCH | client/v4/zones/{id}/custom_certificates/{id} | write | custom certificates (zone) | Edit SSL Configuration. |
| DELETE | client/v4/zones/{id}/custom_certificates/{id} | write | custom certificates (zone) | Delete SSL Configuration. |
| GET | client/v4/accounts/{id}/custom_csrs | read | custom csrs | List Custom CSRs. |
| POST | client/v4/accounts/{id}/custom_csrs | write | custom csrs | Create Custom CSR. |
| GET | client/v4/accounts/{id}/custom_csrs/{id} | read | custom csrs | Custom CSR Details. |
| DELETE | client/v4/accounts/{id}/custom_csrs/{id} | write | custom csrs | Delete Custom CSR. |
| GET | client/v4/zones/{id}/custom_csrs | read | custom csrs (zone) | List Custom CSRs. |
| POST | client/v4/zones/{id}/custom_csrs | write | custom csrs (zone) | Create Custom CSR. |
| GET | client/v4/zones/{id}/custom_csrs/{id} | read | custom csrs (zone) | Custom CSR Details. |
| DELETE | client/v4/zones/{id}/custom_csrs/{id} | write | custom csrs (zone) | Delete Custom CSR. |
| GET | client/v4/zones/{id}/custom_hostnames | read | custom hostnames (zone) | List Custom Hostnames. |
| POST | client/v4/zones/{id}/custom_hostnames | write | custom hostnames (zone) | Create Custom Hostname. |
| GET | client/v4/zones/{id}/custom_hostnames/fallback_origin | read | custom hostnames (zone) | Get Fallback Origin for Custom Hostnames. |
| PUT | client/v4/zones/{id}/custom_hostnames/fallback_origin | write | custom hostnames (zone) | Update Fallback Origin for Custom Hostnames. |
| DELETE | client/v4/zones/{id}/custom_hostnames/fallback_origin | write | custom hostnames (zone) | Delete Fallback Origin for Custom Hostnames. |
| GET | client/v4/zones/{id}/custom_hostnames/quota | read | custom hostnames (zone) | Get Custom Hostname Quota. |
| GET | client/v4/zones/{id}/custom_hostnames/{id} | read | custom hostnames (zone) | Custom Hostname Details. |
| PATCH | client/v4/zones/{id}/custom_hostnames/{id} | write | custom hostnames (zone) | Edit Custom Hostname. |
| DELETE | client/v4/zones/{id}/custom_hostnames/{id} | write | custom hostnames (zone) | Delete Custom Hostname (and any issued SSL certificates). |
| PUT | client/v4/zones/{id}/custom_hostnames/{id}/certificate_pack/{id}/certificates/{id} | write | custom hostnames (zone) | Replace Custom Certificate and Custom Key In Custom Hostname. |
| DELETE | client/v4/zones/{id}/custom_hostnames/{id}/certificate_pack/{id}/certificates/{id} | write | custom hostnames (zone) | Delete Single Certificate And Key For Custom Hostname. |
| GET | client/v4/accounts/{id}/custom_ns | read | custom ns | List Account Custom Nameservers. |
| POST | client/v4/accounts/{id}/custom_ns | write | custom ns | Add Account Custom Nameserver. |
| DELETE | client/v4/accounts/{id}/custom_ns/{id} | write | custom ns | Delete Account Custom Nameserver. |
| GET | client/v4/zones/{id}/custom_ns | read | custom ns (zone) | Get Account Custom Nameserver Related Zone Metadata (deprecated). |
| POST | client/v4/zones/{id}/custom_ns | write | custom ns (zone) | Add account or zone Custom Nameserver. |
| PUT | client/v4/zones/{id}/custom_ns | write | custom ns (zone) | Set Account Custom Nameserver Related Zone Metadata (deprecated). |
| GET | client/v4/accounts/{id}/custom_pages | read | custom pages | List custom pages. |
| GET | client/v4/accounts/{id}/custom_pages/assets | read | custom pages | List custom assets. |
| POST | client/v4/accounts/{id}/custom_pages/assets | write | custom pages | Create a custom asset. |
| GET | client/v4/accounts/{id}/custom_pages/assets/{id} | read | custom pages | Get a custom asset. |
| PUT | client/v4/accounts/{id}/custom_pages/assets/{id} | write | custom pages | Update a custom asset. |
| DELETE | client/v4/accounts/{id}/custom_pages/assets/{id} | write | custom pages | Delete a custom asset. |
| POST | client/v4/accounts/{id}/custom_pages/preview_tokens | write | custom pages | Create a preview token. |
| GET | client/v4/accounts/{id}/custom_pages/{id} | read | custom pages | Get a custom page. |
| PUT | client/v4/accounts/{id}/custom_pages/{id} | write | custom pages | Update a custom page. |
| GET | client/v4/zones/{id}/custom_pages | read | custom pages (zone) | List custom pages. |
| GET | client/v4/zones/{id}/custom_pages/assets | read | custom pages (zone) | List custom assets. |
| POST | client/v4/zones/{id}/custom_pages/assets | write | custom pages (zone) | Create a custom asset. |
| GET | client/v4/zones/{id}/custom_pages/assets/{id} | read | custom pages (zone) | Get a custom asset. |
| PUT | client/v4/zones/{id}/custom_pages/assets/{id} | write | custom pages (zone) | Update a custom asset. |
| DELETE | client/v4/zones/{id}/custom_pages/assets/{id} | write | custom pages (zone) | Delete a custom asset. |
| POST | client/v4/zones/{id}/custom_pages/preview_tokens | write | custom pages (zone) | Create a preview token. |
| GET | client/v4/zones/{id}/custom_pages/{id} | read | custom pages (zone) | Get a custom page. |
| PUT | client/v4/zones/{id}/custom_pages/{id} | write | custom pages (zone) | Update a custom page. |
| GET | `client/v4/accounts/{id}/cws/**` | read | cws | Every cws read, account-level: basic auth credentials, deployments, domain acls, policies, policy sets, rego metadata, rego modules, tenant structures, workloads (22 endpoints). |
| POST | client/v4/accounts/{id}/cws/basic-auth-credentials | write | cws | Create a basic-auth credential. |
| DELETE | client/v4/accounts/{id}/cws/basic-auth-credentials/{id} | write | cws | Delete a basic-auth credential. |
| POST | client/v4/accounts/{id}/cws/basic-auth-credentials/{id}/secrets | write | cws | Add a secret to a basic-auth credential. |
| DELETE | client/v4/accounts/{id}/cws/basic-auth-credentials/{id}/secrets/{id} | write | cws | Delete a basic-auth secret. |
| POST | client/v4/accounts/{id}/cws/deployments | write | cws | Create a new deployment. |
| PUT | client/v4/accounts/{id}/cws/deployments/{id} | write | cws | Update a deployment. |
| DELETE | client/v4/accounts/{id}/cws/deployments/{id} | write | cws | Delete a deployment. |
| POST | client/v4/accounts/{id}/cws/domain-acls | write | cws | Create a new domain ACL. |
| PUT | client/v4/accounts/{id}/cws/domain-acls/{id} | write | cws | Update a domain ACL and replace its entries. |
| DELETE | client/v4/accounts/{id}/cws/domain-acls/{id} | write | cws | Delete a domain ACL. |
| POST | client/v4/accounts/{id}/cws/policies | write | cws | Create a new policy. |
| PUT | client/v4/accounts/{id}/cws/policies/{id} | write | cws | Update a policy. |
| DELETE | client/v4/accounts/{id}/cws/policies/{id} | write | cws | Delete a policy. |
| POST | client/v4/accounts/{id}/cws/policy-sets | write | cws | Create a new policy set. |
| PUT | client/v4/accounts/{id}/cws/policy-sets/{id} | write | cws | Update a policy set. |
| DELETE | client/v4/accounts/{id}/cws/policy-sets/{id} | write | cws | Delete a policy set. |
| POST | client/v4/accounts/{id}/cws/rego-metadata | write | cws | Create a new rego metadata document. |
| PUT | client/v4/accounts/{id}/cws/rego-metadata/{id} | write | cws | Update a rego metadata document. |
| DELETE | client/v4/accounts/{id}/cws/rego-metadata/{id} | write | cws | Delete a rego metadata document. |
| POST | client/v4/accounts/{id}/cws/rego-modules | write | cws | Create a new Rego module. |
| PUT | client/v4/accounts/{id}/cws/rego-modules/{id} | write | cws | Update a Rego module. |
| DELETE | client/v4/accounts/{id}/cws/rego-modules/{id} | write | cws | Delete a Rego module. |
| POST | client/v4/accounts/{id}/cws/tenant-structures | write | cws | Create a tenant structure. |
| PUT | client/v4/accounts/{id}/cws/tenant-structures/{id} | write | cws | Update a tenant structure. |
| DELETE | client/v4/accounts/{id}/cws/tenant-structures/{id} | write | cws | Delete a tenant structure. |
| POST | client/v4/accounts/{id}/cws/tenant-structures/{id}/nodes | write | cws | Add a node to a tenant structure. |
| POST | client/v4/accounts/{id}/cws/tenant-structures/{id}/nodes/batch | write | cws | Apply a batch of tenant node mutations. |
| PUT | client/v4/accounts/{id}/cws/tenant-structures/{id}/nodes/{id} | write | cws | Update a tenant node. |
| DELETE | client/v4/accounts/{id}/cws/tenant-structures/{id}/nodes/{id} | write | cws | Delete a tenant node. |
| POST | client/v4/accounts/{id}/cws/workloads | write | cws | Create a new workload. |
| PUT | client/v4/accounts/{id}/cws/workloads/{id} | write | cws | Update a workload. |
| DELETE | client/v4/accounts/{id}/cws/workloads/{id} | write | cws | Delete a workload. |
| GET | `client/v4/cws/**` | read | cws | Every cws read: categories, filter schema (7 endpoints). |
| GET | `client/v4/accounts/{id}/d1/**` | read | d1 | Every d1 read, account-level: database, insights (7 endpoints). |
| POST | client/v4/accounts/{id}/d1/database | write | d1 | Create D1 Database. |
| PUT | client/v4/accounts/{id}/d1/database/{id} | write | d1 | Update D1 Database. |
| PATCH | client/v4/accounts/{id}/d1/database/{id} | write | d1 | Update D1 Database partially. |
| DELETE | client/v4/accounts/{id}/d1/database/{id} | write | d1 | Delete D1 Database. |
| POST | client/v4/accounts/{id}/d1/database/{id}/export | write | d1 | Export D1 Database as SQL. |
| POST | client/v4/accounts/{id}/d1/database/{id}/import | write | d1 | Import SQL into your D1 Database. |
| POST | client/v4/accounts/{id}/d1/database/{id}/query | write | d1 | Query D1 Database. |
| POST | client/v4/accounts/{id}/d1/database/{id}/raw | write | d1 | Raw D1 Database query. |
| POST | client/v4/accounts/{id}/d1/database/{id}/time_travel/restore | write | d1 | Restore D1 Database to a bookmark or point in time. |
| POST | client/v4/accounts/{id}/d1/database/{id}/undelete | write | d1 | Undelete D1 Database. |
| PUT | client/v4/accounts/{id}/d1/insights/settings | write | d1 | Update D1 Insights Settings. |
| GET | `client/v4/accounts/{id}/data-security/**` | read | data security | Every data security read, account-level: posture (18 endpoints). |
| POST | client/v4/accounts/{id}/data-security/posture/content/export | write | data security | Create a content export. |
| POST | client/v4/accounts/{id}/data-security/posture/finding_types | write | data security | Create a custom finding type. |
| POST | client/v4/accounts/{id}/data-security/posture/finding_types/validate | write | data security | Validate a custom finding type. |
| PUT | client/v4/accounts/{id}/data-security/posture/finding_types/{id} | write | data security | Update a custom finding type. |
| DELETE | client/v4/accounts/{id}/data-security/posture/finding_types/{id} | write | data security | Delete a custom finding type. |
| POST | client/v4/accounts/{id}/data-security/posture/findings/export | write | data security | Create new findings export request. |
| POST | client/v4/accounts/{id}/data-security/posture/findings/ignore | write | data security | Mark a finding as ignored. |
| POST | client/v4/accounts/{id}/data-security/posture/findings/unignore | write | data security | Remove ignore marker from a finding. |
| POST | client/v4/accounts/{id}/data-security/posture/findings/{id}/instances/archive | write | data security | Archive a finding. |
| POST | client/v4/accounts/{id}/data-security/posture/findings/{id}/instances/export | write | data security | Create a finding instances export. |
| POST | client/v4/accounts/{id}/data-security/posture/findings/{id}/instances/unarchive | write | data security | Remove the archive marking from a finding instance. |
| POST | client/v4/accounts/{id}/data-security/posture/findings/{id}/reset_finding_severity | write | data security | Reset severity for a finding back to the default. |
| POST | client/v4/accounts/{id}/data-security/posture/findings/{id}/tune_finding_severity | write | data security | Update the severity for a finding. |
| POST | client/v4/accounts/{id}/data-security/posture/policies | write | data security | Create a new policy configuration. |
| PUT | client/v4/accounts/{id}/data-security/posture/policies/{id} | write | data security | Update a policy configuration. |
| DELETE | client/v4/accounts/{id}/data-security/posture/policies/{id} | write | data security | Delete a policy configuration. |
| POST | client/v4/accounts/{id}/data-security/posture/remediations/jobs | write | data security | Creates remediation jobs. |
| POST | client/v4/accounts/{id}/data-security/posture/remediations/jobs/export | write | data security | Create a remediation jobs export. |
| POST | client/v4/accounts/{id}/data-security/posture/webhooks | write | data security | Create a new webhook configuration. |
| POST | client/v4/accounts/{id}/data-security/posture/webhooks/evaluate | write | data security | Test a webhook configuration before creating it. |
| POST | client/v4/accounts/{id}/data-security/posture/webhooks/jobs | write | data security | Create webhook jobs. |
| PUT | client/v4/accounts/{id}/data-security/posture/webhooks/{id} | write | data security | Update an existing webhook configuration. |
| DELETE | client/v4/accounts/{id}/data-security/posture/webhooks/{id} | write | data security | Delete a webhook configuration. |
| POST | client/v4/accounts/{id}/data-security/posture/webhooks/{id}/evaluate | write | data security | Test an existing webhook configuration. |
| GET | client/v4/zones/{id}/dcv_delegation/uuid | read | dcv delegation (zone) | Retrieve the DCV Delegation unique identifier. |
| GET | `client/v4/accounts/{id}/devices/**` | read | devices | Every devices read, account-level: client versions, deployment groups, ip profiles, networks, physical devices, policies, policy, posture, registrations, resilience, and more (29 endpoints; 2 that return credentials are excluded). |
| POST | client/v4/accounts/{id}/devices/deployment-groups | write | devices | Create deployment group. |
| PATCH | client/v4/accounts/{id}/devices/deployment-groups/{id} | write | devices | Update deployment group. |
| DELETE | client/v4/accounts/{id}/devices/deployment-groups/{id} | write | devices | Delete deployment group. |
| POST | client/v4/accounts/{id}/devices/ip-profiles | write | devices | Create IP profile. |
| PATCH | client/v4/accounts/{id}/devices/ip-profiles/{id} | write | devices | Update IP profile. |
| DELETE | client/v4/accounts/{id}/devices/ip-profiles/{id} | write | devices | Delete IP profile. |
| POST | client/v4/accounts/{id}/devices/networks | write | devices | Create a device managed network. |
| PUT | client/v4/accounts/{id}/devices/networks/{id} | write | devices | Update a device managed network. |
| DELETE | client/v4/accounts/{id}/devices/networks/{id} | write | devices | Delete a device managed network. |
| POST | client/v4/accounts/{id}/devices/override_codes | write | devices | Generate an uninstall protection override code. |
| PATCH | client/v4/accounts/{id}/devices/physical-devices/{id} | write | devices | Update device. |
| DELETE | client/v4/accounts/{id}/devices/physical-devices/{id} | write | devices | Delete device. |
| POST | client/v4/accounts/{id}/devices/physical-devices/{id}/revoke | write | devices | Revoke device registrations (deprecated). |
| POST | client/v4/accounts/{id}/devices/policy | write | devices | Create a device settings profile. |
| PATCH | client/v4/accounts/{id}/devices/policy | write | devices | Update the default device settings profile. |
| PUT | client/v4/accounts/{id}/devices/policy/exclude | write | devices | Set the Split Tunnel exclude list. |
| DELETE | client/v4/accounts/{id}/devices/policy/exclude | write | devices | Reset Split Tunnel exclude list. |
| PUT | client/v4/accounts/{id}/devices/policy/fallback_domains | write | devices | Set your Local Domain Fallback list. |
| DELETE | client/v4/accounts/{id}/devices/policy/fallback_domains | write | devices | Reset Local Domain Fallback. |
| PUT | client/v4/accounts/{id}/devices/policy/include | write | devices | Set the Split Tunnel include list. |
| PATCH | client/v4/accounts/{id}/devices/policy/{id} | write | devices | Update a device settings profile. |
| DELETE | client/v4/accounts/{id}/devices/policy/{id} | write | devices | Delete a device settings profile. |
| PUT | client/v4/accounts/{id}/devices/policy/{id}/exclude | write | devices | Set the Split Tunnel exclude list for a device settings profile. |
| DELETE | client/v4/accounts/{id}/devices/policy/{id}/exclude | write | devices | Reset Split Tunnel exclude list. |
| PUT | client/v4/accounts/{id}/devices/policy/{id}/fallback_domains | write | devices | Set the Local Domain Fallback list for a device settings profile. |
| DELETE | client/v4/accounts/{id}/devices/policy/{id}/fallback_domains | write | devices | Reset Local Domain Fallback. |
| PUT | client/v4/accounts/{id}/devices/policy/{id}/include | write | devices | Set the Split Tunnel include list for a device settings profile. |
| POST | client/v4/accounts/{id}/devices/posture | write | devices | Create posture rule. |
| POST | client/v4/accounts/{id}/devices/posture/integration | write | devices | Create posture integration. |
| PATCH | client/v4/accounts/{id}/devices/posture/integration/{id} | write | devices | Update posture integration. |
| DELETE | client/v4/accounts/{id}/devices/posture/integration/{id} | write | devices | Delete posture integration. |
| PUT | client/v4/accounts/{id}/devices/posture/{id} | write | devices | Update posture rule. |
| DELETE | client/v4/accounts/{id}/devices/posture/{id} | write | devices | Delete posture rule. |
| DELETE | client/v4/accounts/{id}/devices/registrations | write | devices | Delete registrations. |
| POST | client/v4/accounts/{id}/devices/registrations/revoke | write | devices | Revoke registrations (deprecated). |
| POST | client/v4/accounts/{id}/devices/registrations/unrevoke | write | devices | Unrevoke registrations (deprecated). |
| DELETE | client/v4/accounts/{id}/devices/registrations/{id} | write | devices | Delete registration. |
| GET | client/v4/accounts/{id}/devices/registrations/{id}/override_codes | write | devices | Get override codes. |
| POST | client/v4/accounts/{id}/devices/resilience/disconnect | write | devices | Set Global Disconnect. |
| POST | client/v4/accounts/{id}/devices/revoke | write | devices | Revoke devices (deprecated). |
| PUT | client/v4/accounts/{id}/devices/settings | write | devices | Update device settings (deprecated). |
| PATCH | client/v4/accounts/{id}/devices/settings | write | devices | Update device settings. |
| DELETE | client/v4/accounts/{id}/devices/settings | write | devices | Reset device settings. |
| POST | client/v4/accounts/{id}/devices/unrevoke | write | devices | Unrevoke devices (deprecated). |
| GET | client/v4/accounts/{id}/devices/{id}/override_codes | write | devices | Get override codes (deprecated). |
| GET | client/v4/zones/{id}/devices/policy/certificates | read | devices (zone) | Get device certificate provisioning status. |
| PATCH | client/v4/zones/{id}/devices/policy/certificates | write | devices (zone) | Update device certificate provisioning status. |
| GET | `client/v4/accounts/{id}/dex/**` | read | dex | Every dex read, account-level: colos, commands, devices, fleet status, http tests, notifications, rules, tests, traceroute test results, traceroute tests, and more (26 endpoints). |
| POST | client/v4/accounts/{id}/dex/commands | write | dex | Create account commands. |
| POST | client/v4/accounts/{id}/dex/devices/dex_tests | write | dex | Create Device DEX test. |
| PUT | client/v4/accounts/{id}/dex/devices/dex_tests/{id} | write | dex | Update Device DEX test. |
| DELETE | client/v4/accounts/{id}/dex/devices/dex_tests/{id} | write | dex | Delete Device DEX test. |
| POST | client/v4/accounts/{id}/dex/notifications | write | dex | Create a notification. |
| POST | client/v4/accounts/{id}/dex/rules | write | dex | Create a DEX Rule. |
| PATCH | client/v4/accounts/{id}/dex/rules/{id} | write | dex | Update a DEX Rule. |
| DELETE | client/v4/accounts/{id}/dex/rules/{id} | write | dex | Delete a DEX Rule. |
| GET | client/v4/accounts/{id}/diagnostics/endpoint-healthchecks | read | diagnostics | List Endpoint Health Checks. |
| POST | client/v4/accounts/{id}/diagnostics/endpoint-healthchecks | write | diagnostics | Endpoint Health Check. |
| GET | client/v4/accounts/{id}/diagnostics/endpoint-healthchecks/{id} | read | diagnostics | Get Endpoint Health Check. |
| PUT | client/v4/accounts/{id}/diagnostics/endpoint-healthchecks/{id} | write | diagnostics | Update Endpoint Health Check. |
| DELETE | client/v4/accounts/{id}/diagnostics/endpoint-healthchecks/{id} | write | diagnostics | Delete Endpoint Health Check. |
| POST | client/v4/accounts/{id}/diagnostics/traceroute | write | diagnostics | Traceroute. |
| GET | `client/v4/accounts/{id}/dlp/**` | read | dlp | Every dlp read, account-level: custom prompt topics, data classes, data tag categories, data tag category templates, datasets, document fingerprints, email, entries, limits, payload log, and more (43 endpoints). |
| POST | client/v4/accounts/{id}/dlp/custom_prompt_topics | write | dlp | Create custom prompt topic. |
| PUT | client/v4/accounts/{id}/dlp/custom_prompt_topics/{id} | write | dlp | Update custom prompt topic. |
| DELETE | client/v4/accounts/{id}/dlp/custom_prompt_topics/{id} | write | dlp | Delete custom prompt topic. |
| POST | client/v4/accounts/{id}/dlp/data_classes | write | dlp | Creates a new data class. |
| PUT | client/v4/accounts/{id}/dlp/data_classes/{id} | write | dlp | Update the attributes of a single data class. |
| DELETE | client/v4/accounts/{id}/dlp/data_classes/{id} | write | dlp | Delete a single data class. |
| POST | client/v4/accounts/{id}/dlp/data_tag_categories | write | dlp | Creates a new data tag category. |
| PUT | client/v4/accounts/{id}/dlp/data_tag_categories/{id} | write | dlp | Update the attributes of a single data tag category. |
| DELETE | client/v4/accounts/{id}/dlp/data_tag_categories/{id} | write | dlp | Delete a single data tag category. |
| POST | client/v4/accounts/{id}/dlp/data_tag_categories/{id}/data_tags | write | dlp | Creates a new data tag. |
| PUT | client/v4/accounts/{id}/dlp/data_tag_categories/{id}/data_tags/{id} | write | dlp | Update the attributes of a single data tag. |
| DELETE | client/v4/accounts/{id}/dlp/data_tag_categories/{id}/data_tags/{id} | write | dlp | Delete a single data tag. |
| POST | client/v4/accounts/{id}/dlp/datasets | write | dlp | Create a new dataset. |
| PUT | client/v4/accounts/{id}/dlp/datasets/{id} | write | dlp | Update details about a dataset. |
| DELETE | client/v4/accounts/{id}/dlp/datasets/{id} | write | dlp | Delete a dataset. |
| POST | client/v4/accounts/{id}/dlp/datasets/{id}/upload | write | dlp | Prepare to upload a new version of a dataset. |
| POST | client/v4/accounts/{id}/dlp/datasets/{id}/upload/{id} | write | dlp | Upload a new version of a dataset. |
| POST | client/v4/accounts/{id}/dlp/datasets/{id}/versions/{id} | write | dlp | Sets the column information for a multi-column upload. |
| POST | client/v4/accounts/{id}/dlp/datasets/{id}/versions/{id}/entries/{id} | write | dlp | Upload a new version of a multi-column dataset. |
| POST | client/v4/accounts/{id}/dlp/document_fingerprints | write | dlp | Creates a new document fingerprint. |
| POST | client/v4/accounts/{id}/dlp/document_fingerprints/{id} | write | dlp | Update the attributes of a single document fingerprint. |
| PUT | client/v4/accounts/{id}/dlp/document_fingerprints/{id} | write | dlp | Uploads a new version for a document fingerprint. |
| DELETE | client/v4/accounts/{id}/dlp/document_fingerprints/{id} | write | dlp | Delete a single document fingerprint. |
| POST | client/v4/accounts/{id}/dlp/email/account_mapping | write | dlp | Create mapping. |
| POST | client/v4/accounts/{id}/dlp/email/rules | write | dlp | Create email scanner rule. |
| PATCH | client/v4/accounts/{id}/dlp/email/rules | write | dlp | Update email scanner rule priorities. |
| PUT | client/v4/accounts/{id}/dlp/email/rules/{id} | write | dlp | Update email scanner rule. |
| DELETE | client/v4/accounts/{id}/dlp/email/rules/{id} | write | dlp | Delete email scanner rule. |
| POST | client/v4/accounts/{id}/dlp/entries | write | dlp | Create custom entry. |
| PUT | client/v4/accounts/{id}/dlp/entries/custom/{id} | write | dlp | Update custom entry. |
| POST | client/v4/accounts/{id}/dlp/entries/integration | write | dlp | Create integration entry. |
| PUT | client/v4/accounts/{id}/dlp/entries/integration/{id} | write | dlp | Update integration entry. |
| DELETE | client/v4/accounts/{id}/dlp/entries/integration/{id} | write | dlp | Delete integration entry. |
| POST | client/v4/accounts/{id}/dlp/entries/predefined | write | dlp | Create predefined entry. |
| PUT | client/v4/accounts/{id}/dlp/entries/predefined/{id} | write | dlp | Update predefined entry. |
| DELETE | client/v4/accounts/{id}/dlp/entries/predefined/{id} | write | dlp | Delete predefined entry. |
| PUT | client/v4/accounts/{id}/dlp/entries/{id} | write | dlp | Update entry. |
| DELETE | client/v4/accounts/{id}/dlp/entries/{id} | write | dlp | Delete custom entry. |
| POST | client/v4/accounts/{id}/dlp/patterns/validate | write | dlp | Validate a DLP regex pattern. |
| PUT | client/v4/accounts/{id}/dlp/payload_log | write | dlp | Set payload log settings (deprecated). |
| POST | client/v4/accounts/{id}/dlp/profiles/custom | write | dlp | Create custom profile. |
| PUT | client/v4/accounts/{id}/dlp/profiles/custom/{id} | write | dlp | Update custom profile. |
| DELETE | client/v4/accounts/{id}/dlp/profiles/custom/{id} | write | dlp | Delete custom profile. |
| DELETE | client/v4/accounts/{id}/dlp/profiles/integration/{id} | write | dlp | Delete integration profile. |
| POST | client/v4/accounts/{id}/dlp/profiles/predefined | write | dlp | Create predefined profile. |
| PUT | client/v4/accounts/{id}/dlp/profiles/predefined/{id} | write | dlp | Update predefined profile. |
| DELETE | client/v4/accounts/{id}/dlp/profiles/predefined/{id} | write | dlp | Delete predefined profile. |
| POST | client/v4/accounts/{id}/dlp/profiles/predefined/{id}/config | write | dlp | Create predefined profile. |
| PUT | client/v4/accounts/{id}/dlp/profiles/predefined/{id}/config | write | dlp | Update predefined profile config. |
| POST | client/v4/accounts/{id}/dlp/sensitivity_groups | write | dlp | Creates a new sensitivity group. |
| PUT | client/v4/accounts/{id}/dlp/sensitivity_groups/{id} | write | dlp | Update the attributes of a single sensitivity group. |
| DELETE | client/v4/accounts/{id}/dlp/sensitivity_groups/{id} | write | dlp | Delete a single sensitivity group. |
| PUT | client/v4/accounts/{id}/dlp/sensitivity_groups/{id}/level_order | write | dlp | Set the ordering of levels within a sensitivity group. |
| POST | client/v4/accounts/{id}/dlp/sensitivity_groups/{id}/levels | write | dlp | Creates a new sensitivity level. |
| PUT | client/v4/accounts/{id}/dlp/sensitivity_groups/{id}/levels/{id} | write | dlp | Update the attributes of a single sensitivity level. |
| DELETE | client/v4/accounts/{id}/dlp/sensitivity_groups/{id}/levels/{id} | write | dlp | Delete a single sensitivity level. |
| PUT | client/v4/accounts/{id}/dlp/settings | write | dlp | Update DLP account-level settings (full replacement). |
| PATCH | client/v4/accounts/{id}/dlp/settings | write | dlp | Partially update DLP account-level settings. |
| DELETE | client/v4/accounts/{id}/dlp/settings | write | dlp | Delete (reset) DLP account-level settings to initial values. |
| POST | client/v4/accounts/{id}/dlp/validators/proximity_words | write | dlp | Create a proximity word validator. |
| PUT | client/v4/accounts/{id}/dlp/validators/proximity_words/{id} | write | dlp | Update a proximity word validator. |
| DELETE | client/v4/accounts/{id}/dlp/validators/proximity_words/{id} | write | dlp | Delete a proximity word validator. |
| POST | client/v4/accounts/{id}/dlp/validators/worker | write | dlp | Create a worker validator. |
| PUT | client/v4/accounts/{id}/dlp/validators/worker/{id} | write | dlp | Update a worker validator. |
| DELETE | client/v4/accounts/{id}/dlp/validators/worker/{id} | write | dlp | Delete a worker validator. |
| GET | client/v4/accounts/{id}/dls/regional_services/prefix_bindings | read | dls | List DLS prefix bindings for an account. |
| POST | client/v4/accounts/{id}/dls/regional_services/prefix_bindings | write | dls | Create a DLS prefix binding. |
| GET | client/v4/accounts/{id}/dls/regional_services/prefix_bindings/{id} | read | dls | Get a DLS prefix binding. |
| PATCH | client/v4/accounts/{id}/dls/regional_services/prefix_bindings/{id} | write | dls | Update a DLS prefix binding. |
| DELETE | client/v4/accounts/{id}/dls/regional_services/prefix_bindings/{id} | write | dls | Delete a DLS prefix binding. |
| GET | client/v4/accounts/{id}/dls/regions | read | dls | List DLS regions for an account. |
| GET | client/v4/accounts/{id}/dls/regions/{id} | read | dls | Get a DLS region. |
| GET | client/v4/zones/{id}/dns_analytics/report | read | dns analytics (zone) | Table (deprecated). |
| GET | client/v4/zones/{id}/dns_analytics/report/bytime | read | dns analytics (zone) | By Time (deprecated). |
| GET | `client/v4/accounts/{id}/dns_firewall/**` | read | dns firewall | Every dns firewall read, account-level: dns analytics, reverse dns (5 endpoints). |
| POST | client/v4/accounts/{id}/dns_firewall | write | dns firewall | Create DNS Firewall Cluster. |
| PATCH | client/v4/accounts/{id}/dns_firewall/{id} | write | dns firewall | Update DNS Firewall Cluster. |
| DELETE | client/v4/accounts/{id}/dns_firewall/{id} | write | dns firewall | Delete DNS Firewall Cluster. |
| PATCH | client/v4/accounts/{id}/dns_firewall/{id}/reverse_dns | write | dns firewall | Update DNS Firewall Cluster Reverse DNS. |
| GET | client/v4/accounts/{id}/dns_records/usage | read | dns records | Get DNS Record Usage for Account. |
| GET | `client/v4/zones/{id}/dns_records/**` | read | dns records (zone) | Every dns records read, zone-level: export, scan, usage (5 endpoints). |
| POST | client/v4/zones/{id}/dns_records | write | dns records (zone) | Create DNS Record. |
| POST | client/v4/zones/{id}/dns_records/batch | write | dns records (zone) | Batch DNS Records. |
| POST | client/v4/zones/{id}/dns_records/import | write | dns records (zone) | Import DNS Records. |
| POST | client/v4/zones/{id}/dns_records/scan | write | dns records (zone) | Scan DNS Records (deprecated). |
| POST | client/v4/zones/{id}/dns_records/scan/review | write | dns records (zone) | Review Scanned DNS Records. |
| POST | client/v4/zones/{id}/dns_records/scan/trigger | write | dns records (zone) | Trigger DNS Record Scan. |
| PUT | client/v4/zones/{id}/dns_records/{id} | write | dns records (zone) | Overwrite DNS Record. |
| PATCH | client/v4/zones/{id}/dns_records/{id} | write | dns records (zone) | Update DNS Record. |
| DELETE | client/v4/zones/{id}/dns_records/{id} | write | dns records (zone) | Delete DNS Record. |
| GET | `client/v4/accounts/{id}/dns_settings/**` | read | dns settings | Every dns settings read, account-level: nameserver sets, views (5 endpoints). |
| PATCH | client/v4/accounts/{id}/dns_settings | write | dns settings | Update DNS Settings. |
| POST | client/v4/accounts/{id}/dns_settings/nameserver_sets | write | dns settings | Create Custom Nameserver Set. |
| PATCH | client/v4/accounts/{id}/dns_settings/nameserver_sets/{id} | write | dns settings | Update Custom Nameserver Set. |
| DELETE | client/v4/accounts/{id}/dns_settings/nameserver_sets/{id} | write | dns settings | Delete Custom Nameserver Set. |
| POST | client/v4/accounts/{id}/dns_settings/views | write | dns settings | Create Internal DNS View. |
| PATCH | client/v4/accounts/{id}/dns_settings/views/{id} | write | dns settings | Update Internal DNS View. |
| DELETE | client/v4/accounts/{id}/dns_settings/views/{id} | write | dns settings | Delete Internal DNS View. |
| GET | client/v4/zones/{id}/dns_settings | read | dns settings (zone) | Show DNS Settings. |
| PATCH | client/v4/zones/{id}/dns_settings | write | dns settings (zone) | Update DNS Settings. |
| GET | client/v4/zones/{id}/dnssec | read | dnssec (zone) | DNSSEC Details. |
| PATCH | client/v4/zones/{id}/dnssec | write | dnssec (zone) | Edit DNSSEC Status. |
| DELETE | client/v4/zones/{id}/dnssec | write | dnssec (zone) | Delete DNSSEC records. |
| GET | client/v4/zones/{id}/dnssec/zsk | write | dnssec (zone) | List DNSSEC ZSKs. |
| GET | `client/v4/accounts/{id}/email/**` | read | email | Every email read, account-level: routing, sending (8 endpoints). |
| POST | client/v4/accounts/{id}/email/routing/addresses | write | email | Create a destination address. |
| PATCH | client/v4/accounts/{id}/email/routing/addresses/{id} | write | email | Update destination address. |
| DELETE | client/v4/accounts/{id}/email/routing/addresses/{id} | write | email | Delete destination address. |
| POST | client/v4/accounts/{id}/email/routing/rules/plan | write | email | Plan account routing rule changes. |
| POST | client/v4/accounts/{id}/email/sending/send | write | email | Send an email. |
| POST | client/v4/accounts/{id}/email/sending/send_raw | write | email | Send a raw MIME email. |
| POST | client/v4/accounts/{id}/email/sending/suppressions | write | email | Create account Email Sending suppression. |
| POST | client/v4/accounts/{id}/email/sending/suppressions/bulk | write | email | Bulk import account Email Sending suppressions. |
| PATCH | client/v4/accounts/{id}/email/sending/suppressions/{id} | write | email | Update account Email Sending suppression. |
| DELETE | client/v4/accounts/{id}/email/sending/suppressions/{id} | write | email | Delete account Email Sending suppression. |
| GET | `client/v4/zones/{id}/email/**` | read | email (zone) | Every email read, zone-level: auth, routing, sending (12 endpoints). |
| PATCH | client/v4/zones/{id}/email/auth/dmarc-reports | write | email (zone) | Configure DMARC Reports. |
| PUT | client/v4/zones/{id}/email/routing | write | email (zone) | Apply Email Routing settings. |
| PATCH | client/v4/zones/{id}/email/routing | write | email (zone) | Update Email Routing settings. |
| POST | client/v4/zones/{id}/email/routing/disable | write | email (zone) | Disable Email Routing (deprecated). |
| POST | client/v4/zones/{id}/email/routing/dns | write | email (zone) | Enable Email Routing. |
| PATCH | client/v4/zones/{id}/email/routing/dns | write | email (zone) | Unlock Email Routing DNS records. |
| DELETE | client/v4/zones/{id}/email/routing/dns | write | email (zone) | Disable Email Routing. |
| POST | client/v4/zones/{id}/email/routing/enable | write | email (zone) | Enable Email Routing (deprecated). |
| POST | client/v4/zones/{id}/email/routing/rules | write | email (zone) | Create routing rule. |
| PUT | client/v4/zones/{id}/email/routing/rules/catch_all | write | email (zone) | Update catch-all rule. |
| PUT | client/v4/zones/{id}/email/routing/rules/{id} | write | email (zone) | Update routing rule. |
| DELETE | client/v4/zones/{id}/email/routing/rules/{id} | write | email (zone) | Delete routing rule. |
| POST | client/v4/zones/{id}/email/routing/unlock | write | email (zone) | Unlock Email Routing (deprecated). |
| POST | client/v4/zones/{id}/email/sending/subdomains | write | email (zone) | Create a sending subdomain. |
| POST | client/v4/zones/{id}/email/sending/subdomains/preview | write | email (zone) | Preview sending subdomain DNS. |
| PATCH | client/v4/zones/{id}/email/sending/subdomains/{id} | write | email (zone) | Update a sending subdomain. |
| DELETE | client/v4/zones/{id}/email/sending/subdomains/{id} | write | email (zone) | Delete a sending subdomain. |
| POST | client/v4/zones/{id}/email/sending/subdomains/{id}/dns | write | email (zone) | Fix sending subdomain DNS records. |
| GET | `client/v4/accounts/{id}/email-security/**` | read | email security | Every email security read, account-level: analytics, investigate, phishguard, settings, submissions (30 endpoints). |
| POST | client/v4/accounts/{id}/email-security/investigate/bulk | write | email security | Create a bulk action job. |
| DELETE | client/v4/accounts/{id}/email-security/investigate/bulk/{id} | write | email security | Delete a bulk action job. |
| POST | client/v4/accounts/{id}/email-security/investigate/bulk/{id}/cancel | write | email security | Cancel a bulk action job. |
| POST | client/v4/accounts/{id}/email-security/investigate/move | write | email security | Move messages. |
| POST | client/v4/accounts/{id}/email-security/investigate/preview | write | email security | Generate preview for a non-detection message. |
| POST | client/v4/accounts/{id}/email-security/investigate/release | write | email security | Release messages from quarantine. |
| POST | client/v4/accounts/{id}/email-security/investigate/{id}/move | write | email security | Move a message. |
| POST | client/v4/accounts/{id}/email-security/investigate/{id}/reclassify | write | email security | Change email classification (deprecated). |
| POST | client/v4/accounts/{id}/email-security/settings/allow_policies | write | email security | Create email allow policy. |
| POST | client/v4/accounts/{id}/email-security/settings/allow_policies/batch | write | email security | Batch allow policy operations. |
| PUT | client/v4/accounts/{id}/email-security/settings/allow_policies/{id} | write | email security | Replace an email allow policy. |
| PATCH | client/v4/accounts/{id}/email-security/settings/allow_policies/{id} | write | email security | Update an email allow policy. |
| DELETE | client/v4/accounts/{id}/email-security/settings/allow_policies/{id} | write | email security | Delete an email allow policy. |
| POST | client/v4/accounts/{id}/email-security/settings/block_senders | write | email security | Create blocked email sender. |
| POST | client/v4/accounts/{id}/email-security/settings/block_senders/batch | write | email security | Batch blocked sender operations. |
| PUT | client/v4/accounts/{id}/email-security/settings/block_senders/{id} | write | email security | Replace a blocked email sender. |
| PATCH | client/v4/accounts/{id}/email-security/settings/block_senders/{id} | write | email security | Update a blocked email sender. |
| DELETE | client/v4/accounts/{id}/email-security/settings/block_senders/{id} | write | email security | Delete a blocked email sender. |
| POST | client/v4/accounts/{id}/email-security/settings/content_policies | write | email security | Create a content policy. |
| POST | client/v4/accounts/{id}/email-security/settings/content_policies/batch | write | email security | Batch content policy operations. |
| PATCH | client/v4/accounts/{id}/email-security/settings/content_policies/{id} | write | email security | Update a content policy. |
| DELETE | client/v4/accounts/{id}/email-security/settings/content_policies/{id} | write | email security | Delete a content policy. |
| POST | client/v4/accounts/{id}/email-security/settings/domains | write | email security | Add a new email domain. |
| DELETE | client/v4/accounts/{id}/email-security/settings/domains | write | email security | Unprotect multiple email domains (deprecated). |
| POST | client/v4/accounts/{id}/email-security/settings/domains/batch | write | email security | Batch domain operations. |
| PUT | client/v4/accounts/{id}/email-security/settings/domains/{id} | write | email security | Replace an email domain. |
| PATCH | client/v4/accounts/{id}/email-security/settings/domains/{id} | write | email security | Update an email domain. |
| DELETE | client/v4/accounts/{id}/email-security/settings/domains/{id} | write | email security | Unprotect an email domain. |
| POST | client/v4/accounts/{id}/email-security/settings/impersonation_registry | write | email security | Create impersonation registry entry. |
| PATCH | client/v4/accounts/{id}/email-security/settings/impersonation_registry/{id} | write | email security | Update an impersonation registry entry. |
| DELETE | client/v4/accounts/{id}/email-security/settings/impersonation_registry/{id} | write | email security | Delete an impersonation registry entry. |
| POST | client/v4/accounts/{id}/email-security/settings/sending_domain_restrictions | write | email security | Create a sending domain restriction. |
| POST | client/v4/accounts/{id}/email-security/settings/sending_domain_restrictions/batch | write | email security | Batch sending domain restriction operations. |
| PATCH | client/v4/accounts/{id}/email-security/settings/sending_domain_restrictions/{id} | write | email security | Update a sending domain restriction. |
| DELETE | client/v4/accounts/{id}/email-security/settings/sending_domain_restrictions/{id} | write | email security | Delete a sending domain restriction. |
| POST | client/v4/accounts/{id}/email-security/settings/trusted_domains | write | email security | Create trusted email domain. |
| POST | client/v4/accounts/{id}/email-security/settings/trusted_domains/batch | write | email security | Batch trusted domain operations. |
| PUT | client/v4/accounts/{id}/email-security/settings/trusted_domains/{id} | write | email security | Replace a trusted email domain. |
| PATCH | client/v4/accounts/{id}/email-security/settings/trusted_domains/{id} | write | email security | Update a trusted email domain. |
| DELETE | client/v4/accounts/{id}/email-security/settings/trusted_domains/{id} | write | email security | Delete a trusted email domain. |
| POST | client/v4/accounts/{id}/email-security/settings/url_ignore_patterns | write | email security | Create a URL ignore pattern. |
| POST | client/v4/accounts/{id}/email-security/settings/url_ignore_patterns/batch | write | email security | Batch URL ignore pattern operations. |
| PATCH | client/v4/accounts/{id}/email-security/settings/url_ignore_patterns/{id} | write | email security | Update a URL ignore pattern. |
| DELETE | client/v4/accounts/{id}/email-security/settings/url_ignore_patterns/{id} | write | email security | Delete a URL ignore pattern. |
| POST | client/v4/accounts/{id}/email-security/submissions | write | email security | Create new submissions. |
| GET | client/v4/accounts/{id}/entitlements | read | entitlements | Get Account Entitlements. |
| GET | client/v4/zones/{id}/entitlements | read | entitlements (zone) | Get Zone Entitlements. |
| GET | client/v4/zones/{id}/environments | read | environments (zone) | List zone environments. |
| POST | client/v4/zones/{id}/environments | write | environments (zone) | Create zone environments. |
| PUT | client/v4/zones/{id}/environments | write | environments (zone) | Upsert zone environments. |
| PATCH | client/v4/zones/{id}/environments | write | environments (zone) | Partially update zone environments. |
| DELETE | client/v4/zones/{id}/environments/{id} | write | environments (zone) | Delete zone environment. |
| POST | client/v4/zones/{id}/environments/{id}/invalidate_cache | write | environments (zone) | Invalidate Cached Content by Environment. |
| POST | client/v4/zones/{id}/environments/{id}/purge_cache | write | environments (zone) | Purge Cached Content by Environment. |
| POST | client/v4/zones/{id}/environments/{id}/rollback | write | environments (zone) | Roll back zone environment. |
| GET | client/v4/accounts/{id}/event_notifications/r2/{id}/configuration | read | event notifications | List Event Notification Rules. |
| GET | client/v4/accounts/{id}/event_notifications/r2/{id}/configuration/queues/{id} | read | event notifications | Get Event Notification Rules for a Queue. |
| PUT | client/v4/accounts/{id}/event_notifications/r2/{id}/configuration/queues/{id} | write | event notifications | Create Event Notification Rules. |
| DELETE | client/v4/accounts/{id}/event_notifications/r2/{id}/configuration/queues/{id} | write | event notifications | Delete Event Notification Rules. |
| GET | client/v4/accounts/{id}/event_subscriptions/subscriptions | read | event subscriptions | List Event Subscriptions. |
| POST | client/v4/accounts/{id}/event_subscriptions/subscriptions | write | event subscriptions | Create Event Subscription. |
| GET | client/v4/accounts/{id}/event_subscriptions/subscriptions/{id} | read | event subscriptions | Get Event Subscription. |
| PATCH | client/v4/accounts/{id}/event_subscriptions/subscriptions/{id} | write | event subscriptions | Update Event Subscription. |
| DELETE | client/v4/accounts/{id}/event_subscriptions/subscriptions/{id} | write | event subscriptions | Delete Event Subscription. |
| GET | client/v4/feedback/diagnosis | read | feedback | Get the project feedback prompt. |
| POST | client/v4/feedback/send | write | feedback | Send feedback. |
| GET | client/v4/accounts/{id}/field_extractors/{id} | read | field extractors | Get Field Extractor. |
| PUT | client/v4/accounts/{id}/field_extractors/{id} | write | field extractors | Update Field Extractor. |
| DELETE | client/v4/accounts/{id}/field_extractors/{id} | write | field extractors | Delete Field Extractor. |
| GET | client/v4/zones/{id}/filters | read | filters (zone) | List filters (deprecated). |
| POST | client/v4/zones/{id}/filters | write | filters (zone) | Create filters (deprecated). |
| PUT | client/v4/zones/{id}/filters | write | filters (zone) | Update filters (deprecated). |
| DELETE | client/v4/zones/{id}/filters | write | filters (zone) | Delete filters (deprecated). |
| GET | client/v4/zones/{id}/filters/{id} | read | filters (zone) | Get a filter (deprecated). |
| PUT | client/v4/zones/{id}/filters/{id} | write | filters (zone) | Update a filter (deprecated). |
| DELETE | client/v4/zones/{id}/filters/{id} | write | filters (zone) | Delete a filter (deprecated). |
| GET | client/v4/accounts/{id}/firewall/access_rules/rules | read | firewall | List IP Access rules. |
| POST | client/v4/accounts/{id}/firewall/access_rules/rules | write | firewall | Create an IP Access rule. |
| GET | client/v4/accounts/{id}/firewall/access_rules/rules/{id} | read | firewall | Get an IP Access rule. |
| PATCH | client/v4/accounts/{id}/firewall/access_rules/rules/{id} | write | firewall | Update an IP Access rule. |
| DELETE | client/v4/accounts/{id}/firewall/access_rules/rules/{id} | write | firewall | Delete an IP Access rule. |
| GET | client/v4/accounts/{id}/firewall/payload_logging/key | read | firewall | Get the payload logging key. |
| PUT | client/v4/accounts/{id}/firewall/payload_logging/key | write | firewall | Set the payload logging key. |
| DELETE | client/v4/accounts/{id}/firewall/payload_logging/key | write | firewall | Delete the payload logging key. |
| GET | `client/v4/zones/{id}/firewall/**` | read | firewall (zone) | Every firewall read, zone-level: access rules, lockdowns, payload logging, rules, ua rules, waf (17 endpoints). |
| POST | client/v4/zones/{id}/firewall/access_rules/rules | write | firewall (zone) | Create an IP Access rule. |
| PATCH | client/v4/zones/{id}/firewall/access_rules/rules/{id} | write | firewall (zone) | Update an IP Access rule. |
| DELETE | client/v4/zones/{id}/firewall/access_rules/rules/{id} | write | firewall (zone) | Delete an IP Access rule. |
| POST | client/v4/zones/{id}/firewall/lockdowns | write | firewall (zone) | Create a Zone Lockdown rule. |
| PUT | client/v4/zones/{id}/firewall/lockdowns/{id} | write | firewall (zone) | Update a Zone Lockdown rule. |
| DELETE | client/v4/zones/{id}/firewall/lockdowns/{id} | write | firewall (zone) | Delete a Zone Lockdown rule. |
| PUT | client/v4/zones/{id}/firewall/payload_logging/key | write | firewall (zone) | Set the payload logging key. |
| DELETE | client/v4/zones/{id}/firewall/payload_logging/key | write | firewall (zone) | Delete the payload logging key. |
| POST | client/v4/zones/{id}/firewall/rules | write | firewall (zone) | Create firewall rules (deprecated). |
| PUT | client/v4/zones/{id}/firewall/rules | write | firewall (zone) | Update firewall rules (deprecated). |
| PATCH | client/v4/zones/{id}/firewall/rules | write | firewall (zone) | Update priority of firewall rules (deprecated). |
| DELETE | client/v4/zones/{id}/firewall/rules | write | firewall (zone) | Delete firewall rules (deprecated). |
| PUT | client/v4/zones/{id}/firewall/rules/{id} | write | firewall (zone) | Update a firewall rule (deprecated). |
| PATCH | client/v4/zones/{id}/firewall/rules/{id} | write | firewall (zone) | Update priority of a firewall rule (deprecated). |
| DELETE | client/v4/zones/{id}/firewall/rules/{id} | write | firewall (zone) | Delete a firewall rule (deprecated). |
| POST | client/v4/zones/{id}/firewall/ua_rules | write | firewall (zone) | Create a User Agent Blocking rule. |
| PUT | client/v4/zones/{id}/firewall/ua_rules/{id} | write | firewall (zone) | Update a User Agent Blocking rule. |
| DELETE | client/v4/zones/{id}/firewall/ua_rules/{id} | write | firewall (zone) | Delete a User Agent Blocking rule. |
| POST | client/v4/zones/{id}/firewall/waf/overrides | write | firewall (zone) | Create a WAF override (deprecated). |
| PUT | client/v4/zones/{id}/firewall/waf/overrides/{id} | write | firewall (zone) | Update WAF override (deprecated). |
| DELETE | client/v4/zones/{id}/firewall/waf/overrides/{id} | write | firewall (zone) | Delete a WAF override (deprecated). |
| PATCH | client/v4/zones/{id}/firewall/waf/packages/{id} | write | firewall (zone) | Update a WAF package (deprecated). |
| PATCH | client/v4/zones/{id}/firewall/waf/packages/{id}/groups/{id} | write | firewall (zone) | Update a WAF rule group (deprecated). |
| PATCH | client/v4/zones/{id}/firewall/waf/packages/{id}/rules/{id} | write | firewall (zone) | Update a WAF rule (deprecated). |
| GET | `client/v4/accounts/{id}/flagship/**` | read | flagship | Every flagship read, account-level: apps (7 endpoints). |
| POST | client/v4/accounts/{id}/flagship/apps | write | flagship | Create app. |
| PUT | client/v4/accounts/{id}/flagship/apps/{id} | write | flagship | Update app. |
| DELETE | client/v4/accounts/{id}/flagship/apps/{id} | write | flagship | Delete app. |
| POST | client/v4/accounts/{id}/flagship/apps/{id}/evaluate | write | flagship | Evaluate flag with JSON context. |
| POST | client/v4/accounts/{id}/flagship/apps/{id}/flags | write | flagship | Create flag. |
| PUT | client/v4/accounts/{id}/flagship/apps/{id}/flags/{id} | write | flagship | Update flag. |
| PATCH | client/v4/accounts/{id}/flagship/apps/{id}/flags/{id} | write | flagship | Partially update flag. |
| DELETE | client/v4/accounts/{id}/flagship/apps/{id}/flags/{id} | write | flagship | Delete flag. |
| POST | client/v4/accounts/{id}/flagship/apps/{id}/ofrep/v1/evaluate/flags | write | flagship | Evaluate all flags (OFREP). |
| POST | client/v4/accounts/{id}/flagship/apps/{id}/ofrep/v1/evaluate/flags/{id} | write | flagship | Evaluate flag (OFREP). |
| GET | client/v4/zones/{id}/fraud_detection/settings | read | fraud detection (zone) | Get Fraud Detection Settings. |
| PUT | client/v4/zones/{id}/fraud_detection/settings | write | fraud detection (zone) | Update Fraud Detection Settings. |
| GET | `client/v4/accounts/{id}/gateway/**` | read | gateway | Every gateway read, account-level: app types, apps, audit ssh settings, categories, certificates, configuration, dns destination ips, egress cidr pairs, lists, locations, and more (26 endpoints). |
| POST | client/v4/accounts/{id}/gateway | write | gateway | Create Zero Trust account. |
| PUT | client/v4/accounts/{id}/gateway/apps/review_status | write | gateway | Update applications review statuses. |
| PUT | client/v4/accounts/{id}/gateway/audit_ssh_settings | write | gateway | Update Zero Trust SSH settings. |
| POST | client/v4/accounts/{id}/gateway/audit_ssh_settings/rotate_seed | write | gateway | Rotate Zero Trust SSH account seed. |
| POST | client/v4/accounts/{id}/gateway/certificates | write | gateway | Create Zero Trust certificate. |
| DELETE | client/v4/accounts/{id}/gateway/certificates/{id} | write | gateway | Delete Zero Trust certificate. |
| POST | client/v4/accounts/{id}/gateway/certificates/{id}/activate | write | gateway | Activate a Zero Trust certificate. |
| POST | client/v4/accounts/{id}/gateway/certificates/{id}/deactivate | write | gateway | Deactivate a Zero Trust certificate. |
| PUT | client/v4/accounts/{id}/gateway/configuration | write | gateway | Update Zero Trust account configuration. |
| PATCH | client/v4/accounts/{id}/gateway/configuration | write | gateway | Patch Zero Trust account configuration. |
| POST | client/v4/accounts/{id}/gateway/lists | write | gateway | Create Zero Trust list. |
| POST | client/v4/accounts/{id}/gateway/lists/upload | write | gateway | Create Zero Trust list from CSV. |
| PUT | client/v4/accounts/{id}/gateway/lists/{id} | write | gateway | Update Zero Trust list. |
| PATCH | client/v4/accounts/{id}/gateway/lists/{id} | write | gateway | Patch Zero Trust list. |
| DELETE | client/v4/accounts/{id}/gateway/lists/{id} | write | gateway | Delete Zero Trust list. |
| POST | client/v4/accounts/{id}/gateway/locations | write | gateway | Create a Zero Trust Gateway location. |
| PUT | client/v4/accounts/{id}/gateway/locations/{id} | write | gateway | Update a Zero Trust Gateway location. |
| DELETE | client/v4/accounts/{id}/gateway/locations/{id} | write | gateway | Delete a Zero Trust Gateway location. |
| PUT | client/v4/accounts/{id}/gateway/logging | write | gateway | Update Zero Trust account logging settings. |
| POST | client/v4/accounts/{id}/gateway/pacfiles | write | gateway | Create a PAC file. |
| PUT | client/v4/accounts/{id}/gateway/pacfiles/{id} | write | gateway | Update a Zero Trust Gateway PAC file. |
| DELETE | client/v4/accounts/{id}/gateway/pacfiles/{id} | write | gateway | Delete a PAC file. |
| POST | client/v4/accounts/{id}/gateway/proxy_endpoints | write | gateway | Create a proxy endpoint. |
| PATCH | client/v4/accounts/{id}/gateway/proxy_endpoints/{id} | write | gateway | Update a proxy endpoint. |
| DELETE | client/v4/accounts/{id}/gateway/proxy_endpoints/{id} | write | gateway | Delete a proxy endpoint. |
| POST | client/v4/accounts/{id}/gateway/rules | write | gateway | Create a Zero Trust Gateway rule. |
| PATCH | client/v4/accounts/{id}/gateway/rules | write | gateway | Patch multiple Zero Trust Gateway rules. |
| PUT | client/v4/accounts/{id}/gateway/rules/{id} | write | gateway | Update a Zero Trust Gateway rule. |
| PATCH | client/v4/accounts/{id}/gateway/rules/{id} | write | gateway | Patch a Zero Trust Gateway rule. |
| DELETE | client/v4/accounts/{id}/gateway/rules/{id} | write | gateway | Delete a Zero Trust Gateway rule. |
| POST | client/v4/accounts/{id}/gateway/rules/{id}/reset_expiration | write | gateway | Reset the expiration of a Zero Trust Gateway Rule. |
| GET | client/v4/zones/{id}/healthchecks | read | healthchecks (zone) | List Health Checks. |
| POST | client/v4/zones/{id}/healthchecks | write | healthchecks (zone) | Create Health Check. |
| POST | client/v4/zones/{id}/healthchecks/preview | write | healthchecks (zone) | Create Preview Health Check. |
| GET | client/v4/zones/{id}/healthchecks/preview/{id} | read | healthchecks (zone) | Health Check Preview Details. |
| DELETE | client/v4/zones/{id}/healthchecks/preview/{id} | write | healthchecks (zone) | Delete Preview Health Check. |
| GET | client/v4/zones/{id}/healthchecks/{id} | read | healthchecks (zone) | Health Check Details. |
| PUT | client/v4/zones/{id}/healthchecks/{id} | write | healthchecks (zone) | Update Health Check. |
| PATCH | client/v4/zones/{id}/healthchecks/{id} | write | healthchecks (zone) | Patch Health Check. |
| DELETE | client/v4/zones/{id}/healthchecks/{id} | write | healthchecks (zone) | Delete Health Check. |
| GET | client/v4/zones/{id}/hold | read | hold (zone) | Get Zone Hold. |
| POST | client/v4/zones/{id}/hold | write | hold (zone) | Create Zone Hold. |
| PATCH | client/v4/zones/{id}/hold | write | hold (zone) | Update Zone Hold. |
| DELETE | client/v4/zones/{id}/hold | write | hold (zone) | Remove Zone Hold. |
| GET | client/v4/zones/{id}/hostnames/settings/{id} | read | hostnames (zone) | List TLS setting for hostnames. |
| GET | client/v4/zones/{id}/hostnames/settings/{id}/{id} | read | hostnames (zone) | Get TLS setting for hostname. |
| PUT | client/v4/zones/{id}/hostnames/settings/{id}/{id} | write | hostnames (zone) | Edit TLS setting for hostname. |
| DELETE | client/v4/zones/{id}/hostnames/settings/{id}/{id} | write | hostnames (zone) | Delete TLS setting for hostname. |
| GET | client/v4/accounts/{id}/hyperdrive/configs | read | hyperdrive | List Hyperdrives. |
| POST | client/v4/accounts/{id}/hyperdrive/configs | write | hyperdrive | Create Hyperdrive. |
| GET | client/v4/accounts/{id}/hyperdrive/configs/{id} | read | hyperdrive | Get Hyperdrive. |
| PUT | client/v4/accounts/{id}/hyperdrive/configs/{id} | write | hyperdrive | Replace Hyperdrive. |
| PATCH | client/v4/accounts/{id}/hyperdrive/configs/{id} | write | hyperdrive | Update Hyperdrive. |
| DELETE | client/v4/accounts/{id}/hyperdrive/configs/{id} | write | hyperdrive | Delete Hyperdrive. |
| POST | client/v4/accounts/{id}/hyperdrive/configs/{id}/restart | write | hyperdrive | Restart Hyperdrive. |
| POST | client/v4/accounts/{id}/hyperdrive/integrationsOperations/planetScale/createDatabaseSignature | write | hyperdrive | Create Database Signature. |
| POST | client/v4/accounts/{id}/hyperdrive/mtls/bind | write | hyperdrive | Bind mTLS Certificate. |
| GET | `client/v4/accounts/{id}/iam/**` | read | iam | Every iam read, account-level: permission groups, resource groups, user groups (8 endpoints). |
| POST | client/v4/accounts/{id}/iam/resource_groups | write | iam | Create Resource Group. |
| PUT | client/v4/accounts/{id}/iam/resource_groups/{id} | write | iam | Update Resource Group. |
| DELETE | client/v4/accounts/{id}/iam/resource_groups/{id} | write | iam | Remove Resource Group. |
| POST | client/v4/accounts/{id}/iam/user_groups | write | iam | Create User Group. |
| PUT | client/v4/accounts/{id}/iam/user_groups/{id} | write | iam | Update User Group. |
| DELETE | client/v4/accounts/{id}/iam/user_groups/{id} | write | iam | Remove User Group. |
| POST | client/v4/accounts/{id}/iam/user_groups/{id}/members | write | iam | Add User Group Members. |
| PUT | client/v4/accounts/{id}/iam/user_groups/{id}/members | write | iam | Update User Group Members. |
| DELETE | client/v4/accounts/{id}/iam/user_groups/{id}/members/{id} | write | iam | Remove User Group Member. |
| GET | `client/v4/accounts/{id}/images/**` | read | images | Every images read, account-level: v1, v2 (17 endpoints; 1 that return credentials is excluded). |
| POST | client/v4/accounts/{id}/images/v1 | write | images | Upload an image. |
| PATCH | client/v4/accounts/{id}/images/v1/config | write | images | Update Images account configuration. |
| POST | client/v4/accounts/{id}/images/v1/direct_upload | write | images | Create authenticated direct upload URL V1 (deprecated). |
| GET | client/v4/accounts/{id}/images/v1/keys | write | images | List Signing Keys. |
| PUT | client/v4/accounts/{id}/images/v1/keys/{id} | write | images | Create a new Signing Key. |
| DELETE | client/v4/accounts/{id}/images/v1/keys/{id} | write | images | Delete Signing Key. |
| POST | client/v4/accounts/{id}/images/v1/variants | write | images | Create a variant. |
| PATCH | client/v4/accounts/{id}/images/v1/variants/{id} | write | images | Update a variant. |
| DELETE | client/v4/accounts/{id}/images/v1/variants/{id} | write | images | Delete a variant. |
| PATCH | client/v4/accounts/{id}/images/v1/{id} | write | images | Update image. |
| DELETE | client/v4/accounts/{id}/images/v1/{id} | write | images | Delete image. |
| POST | client/v4/accounts/{id}/images/v2/direct_upload | write | images | Create authenticated direct upload URL V2. |
| POST | client/v4/accounts/{id}/images/v2/sourcingkit/migrations | write | images | Create a sourcing kit migration. |
| DELETE | client/v4/accounts/{id}/images/v2/sourcingkit/migrations/{id} | write | images | Delete a sourcing kit migration. |
| PATCH | client/v4/accounts/{id}/images/v2/sourcingkit/migrations/{id}/lifecycle/abort | write | images | Abort a migration. |
| PATCH | client/v4/accounts/{id}/images/v2/sourcingkit/migrations/{id}/lifecycle/start | write | images | Start a migration. |
| POST | client/v4/accounts/{id}/images/v2/sourcingkit/sources | write | images | Create a sourcing kit source. |
| POST | client/v4/accounts/{id}/images/v2/sourcingkit/sources/connectivity-precheck | write | images | Precheck source connectivity. |
| PATCH | client/v4/accounts/{id}/images/v2/sourcingkit/sources/{id} | write | images | Update a sourcing kit source. |
| DELETE | client/v4/accounts/{id}/images/v2/sourcingkit/sources/{id} | write | images | Delete a sourcing kit source. |
| GET | client/v4/zones/{id}/images/v1/flows | read | images (zone) | Get transformation flows. |
| PUT | client/v4/zones/{id}/images/v1/flows | write | images (zone) | Update transformation flows. |
| GET | client/v4/accounts/{id}/infrastructure/targets | read | infrastructure | List all targets. |
| POST | client/v4/accounts/{id}/infrastructure/targets | write | infrastructure | Create new target. |
| PUT | client/v4/accounts/{id}/infrastructure/targets/batch | write | infrastructure | Create new targets. |
| DELETE | client/v4/accounts/{id}/infrastructure/targets/batch | write | infrastructure | Delete targets (deprecated). |
| POST | client/v4/accounts/{id}/infrastructure/targets/batch_delete | write | infrastructure | Delete targets. |
| POST | client/v4/accounts/{id}/infrastructure/targets/batch_tags | write | infrastructure | Replace tags on existing targets. |
| GET | client/v4/accounts/{id}/infrastructure/targets/{id} | read | infrastructure | Get target. |
| PUT | client/v4/accounts/{id}/infrastructure/targets/{id} | write | infrastructure | Update target. |
| DELETE | client/v4/accounts/{id}/infrastructure/targets/{id} | write | infrastructure | Delete target. |
| GET | `client/v4/accounts/{id}/intel/**` | read | intel | Every intel read, account-level: asn, attack surface report, dns, domain, domain history, indicator feeds, ip, ip lists, sinkholes, url, and more (24 endpoints). |
| PUT | client/v4/accounts/{id}/intel/attack-surface-report/issues/{id}/dismiss | write | intel | Archives Security Center Insight (deprecated). |
| POST | client/v4/accounts/{id}/intel/indicator-feeds | write | intel | Create new indicator feed. |
| PUT | client/v4/accounts/{id}/intel/indicator-feeds/permissions/add | write | intel | Grant permission to indicator feed. |
| PUT | client/v4/accounts/{id}/intel/indicator-feeds/permissions/createProvider | write | intel | Create indicator feed provider. |
| PUT | client/v4/accounts/{id}/intel/indicator-feeds/permissions/remove | write | intel | Revoke permission to indicator feed. |
| PUT | client/v4/accounts/{id}/intel/indicator-feeds/{id} | write | intel | Update indicator feed metadata. |
| PUT | client/v4/accounts/{id}/intel/indicator-feeds/{id}/snapshot | write | intel | Update indicator feed data. |
| POST | client/v4/accounts/{id}/intel/miscategorization | write | intel | Create Miscategorization. |
| POST | client/v4/accounts/{id}/intel/sinkholes | write | intel | Create a new sinkhole for your account. |
| PUT | client/v4/accounts/{id}/intel/sinkholes/{id} | write | intel | Update a sinkhole. |
| DELETE | client/v4/accounts/{id}/intel/sinkholes/{id} | write | intel | Delete a sinkhole. |
| GET | client/v4/zones/{id}/intel/sinkholes/{id}/ingresses | read | intel (zone) | List ingresses for a sinkhole. |
| POST | client/v4/zones/{id}/intel/sinkholes/{id}/ingresses | write | intel (zone) | Create an ingress rule. |
| GET | client/v4/zones/{id}/intel/sinkholes/{id}/ingresses/{id} | read | intel (zone) | Get an ingress rule. |
| PUT | client/v4/zones/{id}/intel/sinkholes/{id}/ingresses/{id} | write | intel (zone) | Update an ingress rule. |
| DELETE | client/v4/zones/{id}/intel/sinkholes/{id}/ingresses/{id} | write | intel (zone) | Delete an ingress rule. |
| POST | client/v4/zones/{id}/invalidate_cache | write | invalidate cache (zone) | Invalidate Cached Content. |
| PATCH | client/v4/accounts/{id}/invoices | write | invoices | Toggle PDF Invoices. |
| GET | client/v4/ips | read | ips | Cloudflare/JD Cloud IP Details. |
| GET | client/v4/accounts/{id}/k2/streams | read | k2 | List K2 streams. |
| POST | client/v4/accounts/{id}/k2/streams | write | k2 | Create K2 stream. |
| GET | client/v4/accounts/{id}/k2/streams/{id} | read | k2 | Get K2 stream. |
| PATCH | client/v4/accounts/{id}/k2/streams/{id} | write | k2 | Update K2 stream. |
| DELETE | client/v4/accounts/{id}/k2/streams/{id} | write | k2 | Delete K2 stream. |
| GET | client/v4/accounts/{id}/k2/streams/{id}/subscriptions | read | k2 | List subscriptions with consumer lag. |
| GET | client/v4/zones/{id}/keyless_certificates | read | keyless certificates (zone) | List Keyless SSL Configurations. |
| POST | client/v4/zones/{id}/keyless_certificates | write | keyless certificates (zone) | Create Keyless SSL Configuration. |
| GET | client/v4/zones/{id}/keyless_certificates/{id} | read | keyless certificates (zone) | Get Keyless SSL Configuration. |
| PATCH | client/v4/zones/{id}/keyless_certificates/{id} | write | keyless certificates (zone) | Edit Keyless SSL Configuration. |
| DELETE | client/v4/zones/{id}/keyless_certificates/{id} | write | keyless certificates (zone) | Delete Keyless SSL Configuration. |
| GET | client/v4/zones/{id}/leaked-credential-checks | read | leaked credential checks (zone) | Get the Leaked Credential Checks status for a zone. |
| POST | client/v4/zones/{id}/leaked-credential-checks | write | leaked credential checks (zone) | Update the Leaked Credential Checks status for a zone. |
| GET | client/v4/zones/{id}/leaked-credential-checks/detections | read | leaked credential checks (zone) | List the custom detection locations of a zone. |
| POST | client/v4/zones/{id}/leaked-credential-checks/detections | write | leaked credential checks (zone) | Create a custom detection location for a zone. |
| GET | client/v4/zones/{id}/leaked-credential-checks/detections/{id} | read | leaked credential checks (zone) | Get a custom detection location of a zone. |
| PUT | client/v4/zones/{id}/leaked-credential-checks/detections/{id} | write | leaked credential checks (zone) | Update a custom detection location of a zone. |
| DELETE | client/v4/zones/{id}/leaked-credential-checks/detections/{id} | write | leaked credential checks (zone) | Delete a custom detection location from a zone. |
| GET | `client/v4/accounts/{id}/load_balancers/**` | read | load balancers | Every load balancers read, account-level: monitor groups, monitors, pools, preview, regions, search, usage (17 endpoints). |
| POST | client/v4/accounts/{id}/load_balancers | write | load balancers | Create Account Load Balancer. |
| POST | client/v4/accounts/{id}/load_balancers/monitor_groups | write | load balancers | Create Monitor Group. |
| PUT | client/v4/accounts/{id}/load_balancers/monitor_groups/{id} | write | load balancers | Update Monitor Group. |
| PATCH | client/v4/accounts/{id}/load_balancers/monitor_groups/{id} | write | load balancers | Patch Monitor Group. |
| DELETE | client/v4/accounts/{id}/load_balancers/monitor_groups/{id} | write | load balancers | Delete Monitor Group. |
| POST | client/v4/accounts/{id}/load_balancers/monitors | write | load balancers | Create Monitor. |
| PUT | client/v4/accounts/{id}/load_balancers/monitors/{id} | write | load balancers | Update Monitor. |
| PATCH | client/v4/accounts/{id}/load_balancers/monitors/{id} | write | load balancers | Patch Monitor. |
| DELETE | client/v4/accounts/{id}/load_balancers/monitors/{id} | write | load balancers | Delete Monitor. |
| POST | client/v4/accounts/{id}/load_balancers/monitors/{id}/preview | write | load balancers | Preview Monitor. |
| POST | client/v4/accounts/{id}/load_balancers/pools | write | load balancers | Create Pool. |
| PATCH | client/v4/accounts/{id}/load_balancers/pools | write | load balancers | Patch Pools. |
| PUT | client/v4/accounts/{id}/load_balancers/pools/{id} | write | load balancers | Update Pool. |
| PATCH | client/v4/accounts/{id}/load_balancers/pools/{id} | write | load balancers | Patch Pool. |
| DELETE | client/v4/accounts/{id}/load_balancers/pools/{id} | write | load balancers | Delete Pool. |
| POST | client/v4/accounts/{id}/load_balancers/pools/{id}/preview | write | load balancers | Preview Pool. |
| PUT | client/v4/accounts/{id}/load_balancers/{id} | write | load balancers | Update Account Load Balancer. |
| PATCH | client/v4/accounts/{id}/load_balancers/{id} | write | load balancers | Patch Account Load Balancer. |
| DELETE | client/v4/accounts/{id}/load_balancers/{id} | write | load balancers | Delete Account Load Balancer. |
| GET | client/v4/zones/{id}/load_balancers | read | load balancers (zone) | List Load Balancers. |
| POST | client/v4/zones/{id}/load_balancers | write | load balancers (zone) | Create Load Balancer. |
| GET | client/v4/zones/{id}/load_balancers/{id} | read | load balancers (zone) | Load Balancer Details. |
| PUT | client/v4/zones/{id}/load_balancers/{id} | write | load balancers (zone) | Update Load Balancer. |
| PATCH | client/v4/zones/{id}/load_balancers/{id} | write | load balancers (zone) | Patch Load Balancer. |
| DELETE | client/v4/zones/{id}/load_balancers/{id} | write | load balancers (zone) | Delete Load Balancer. |
| GET | `client/v4/accounts/{id}/logpush/**` | read | logpush | Every logpush read, account-level: datasets, transformers (5 endpoints; 3 that return credentials are excluded). |
| GET | client/v4/accounts/{id}/logpush/datasets/{id}/jobs | write | logpush | List Logpush jobs for a dataset. |
| GET | client/v4/accounts/{id}/logpush/jobs | write | logpush | List Logpush jobs. |
| POST | client/v4/accounts/{id}/logpush/jobs | write | logpush | Create Logpush job. |
| GET | client/v4/accounts/{id}/logpush/jobs/{id} | write | logpush | Get Logpush job details. |
| PUT | client/v4/accounts/{id}/logpush/jobs/{id} | write | logpush | Update Logpush job. |
| DELETE | client/v4/accounts/{id}/logpush/jobs/{id} | write | logpush | Delete Logpush job. |
| POST | client/v4/accounts/{id}/logpush/ownership | write | logpush | Get ownership challenge. |
| POST | client/v4/accounts/{id}/logpush/ownership/validate | write | logpush | Validate ownership challenge. |
| POST | client/v4/accounts/{id}/logpush/transformers | write | logpush | Create transformer. |
| POST | client/v4/accounts/{id}/logpush/transformers/preview | write | logpush | Preview transformer. |
| PUT | client/v4/accounts/{id}/logpush/transformers/{id} | write | logpush | Update transformer. |
| DELETE | client/v4/accounts/{id}/logpush/transformers/{id} | write | logpush | Delete transformer. |
| POST | client/v4/accounts/{id}/logpush/validate/destination | write | logpush | Validate destination. |
| POST | client/v4/accounts/{id}/logpush/validate/destination/exists | write | logpush | Check destination exists. |
| POST | client/v4/accounts/{id}/logpush/validate/origin | write | logpush | Validate origin. |
| GET | `client/v4/zones/{id}/logpush/**` | read | logpush (zone) | Every logpush read, zone-level: datasets (1 endpoint; 4 that return credentials are excluded). |
| GET | client/v4/zones/{id}/logpush/datasets/{id}/jobs | write | logpush (zone) | List Logpush jobs for a dataset. |
| GET | client/v4/zones/{id}/logpush/edge/jobs | write | logpush (zone) | List Instant Logs jobs. |
| POST | client/v4/zones/{id}/logpush/edge/jobs | write | logpush (zone) | Create Instant Logs job. |
| GET | client/v4/zones/{id}/logpush/jobs | write | logpush (zone) | List Logpush jobs. |
| POST | client/v4/zones/{id}/logpush/jobs | write | logpush (zone) | Create Logpush job. |
| GET | client/v4/zones/{id}/logpush/jobs/{id} | write | logpush (zone) | Get Logpush job details. |
| PUT | client/v4/zones/{id}/logpush/jobs/{id} | write | logpush (zone) | Update Logpush job. |
| DELETE | client/v4/zones/{id}/logpush/jobs/{id} | write | logpush (zone) | Delete Logpush job. |
| POST | client/v4/zones/{id}/logpush/ownership | write | logpush (zone) | Get ownership challenge. |
| POST | client/v4/zones/{id}/logpush/ownership/validate | write | logpush (zone) | Validate ownership challenge. |
| POST | client/v4/zones/{id}/logpush/validate/destination | write | logpush (zone) | Validate destination. |
| POST | client/v4/zones/{id}/logpush/validate/destination/exists | write | logpush (zone) | Check destination exists. |
| POST | client/v4/zones/{id}/logpush/validate/origin | write | logpush (zone) | Validate origin. |
| GET | `client/v4/accounts/{id}/logs/**` | read | logs | Every logs read, account-level: audit, control, explorer, list, retrieve (10 endpoints). |
| POST | client/v4/accounts/{id}/logs/control/cmb/config | write | logs | Update CMB config (deprecated). |
| DELETE | client/v4/accounts/{id}/logs/control/cmb/config | write | logs | Delete CMB config (deprecated). |
| POST | client/v4/accounts/{id}/logs/explorer/datasets | write | logs | Create an account dataset. |
| PUT | client/v4/accounts/{id}/logs/explorer/datasets/{id} | write | logs | Update an account dataset. |
| DELETE | client/v4/accounts/{id}/logs/explorer/datasets/{id} | write | logs | Delete an account dataset. |
| POST | client/v4/accounts/{id}/logs/explorer/query/sql | write | logs | Run a log query. |
| GET | `client/v4/zones/{id}/logs/**` | read | logs (zone) | Every logs read, zone-level: control, explorer, rayids, received (8 endpoints). |
| POST | client/v4/zones/{id}/logs/control/retention/flag | write | logs (zone) | Update log retention flag (deprecated). |
| POST | client/v4/zones/{id}/logs/explorer/datasets | write | logs (zone) | Create a zone dataset. |
| PUT | client/v4/zones/{id}/logs/explorer/datasets/{id} | write | logs (zone) | Update a zone dataset. |
| DELETE | client/v4/zones/{id}/logs/explorer/datasets/{id} | write | logs (zone) | Delete a zone dataset. |
| POST | client/v4/zones/{id}/logs/explorer/query/sql | write | logs (zone) | Run a log query. |
| GET | `client/v4/accounts/{id}/magic/**` | read | magic | Every magic read, account-level: advanced dns protection, advanced tcp protection, apps, bgp, cf1 sites, cf interconnects, connectors, gre tunnels, ipsec tunnels, redundancy groups, and more (52 endpoints). |
| POST | client/v4/accounts/{id}/magic/advanced_dns_protection/configs/dns_protection/rules | write | magic | Create DNS Protection rule. |
| DELETE | client/v4/accounts/{id}/magic/advanced_dns_protection/configs/dns_protection/rules | write | magic | Delete all DNS Protection rules. |
| PATCH | client/v4/accounts/{id}/magic/advanced_dns_protection/configs/dns_protection/rules/{id} | write | magic | Update DNS Protection rule. |
| DELETE | client/v4/accounts/{id}/magic/advanced_dns_protection/configs/dns_protection/rules/{id} | write | magic | Delete DNS Protection rule. |
| POST | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/allowlist | write | magic | Create allowlist prefix. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/allowlist | write | magic | Delete all allowlist prefixes. |
| PATCH | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/allowlist/{id} | write | magic | Update allowlist prefix. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/allowlist/{id} | write | magic | Delete allowlist prefix. |
| POST | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/prefixes | write | magic | Create prefix. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/prefixes | write | magic | Delete all prefixes. |
| POST | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/prefixes/bulk | write | magic | Create multiple prefixes. |
| PATCH | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/prefixes/{id} | write | magic | Update prefix. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/prefixes/{id} | write | magic | Delete prefix. |
| POST | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/syn_protection/filters | write | magic | Create a SYN Protection filter. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/syn_protection/filters | write | magic | Delete all SYN Protection filters. |
| PATCH | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/syn_protection/filters/{id} | write | magic | Update SYN Protection filter. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/syn_protection/filters/{id} | write | magic | Delete SYN Protection filter. |
| POST | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/syn_protection/rules | write | magic | Create SYN Protection rule. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/syn_protection/rules | write | magic | Delete all SYN Protection rules. |
| PATCH | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/syn_protection/rules/{id} | write | magic | Update SYN Protection rule. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/syn_protection/rules/{id} | write | magic | Delete SYN Protection rule. |
| POST | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters | write | magic | Create a TCP Flow Protection filter. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters | write | magic | Delete all TCP Flow Protection filters. |
| PATCH | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters/{id} | write | magic | Update TCP Flow Protection filter. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters/{id} | write | magic | Delete TCP Flow Protection filter. |
| POST | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules | write | magic | Create TCP Flow Protection rule. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules | write | magic | Delete all TCP Flow Protection rules. |
| PATCH | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules/{id} | write | magic | Update TCP Flow Protection rule. |
| DELETE | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules/{id} | write | magic | Delete TCP Flow Protection rule. |
| PATCH | client/v4/accounts/{id}/magic/advanced_tcp_protection/configs/tcp_protection_status | write | magic | Update protection status. |
| POST | client/v4/accounts/{id}/magic/apps | write | magic | Create a new App. |
| PUT | client/v4/accounts/{id}/magic/apps/{id} | write | magic | Update an App. |
| PATCH | client/v4/accounts/{id}/magic/apps/{id} | write | magic | Update an App. |
| DELETE | client/v4/accounts/{id}/magic/apps/{id} | write | magic | Delete Account App. |
| POST | client/v4/accounts/{id}/magic/bgp/filter_profiles | write | magic | Create BGP Filter Profile. |
| PUT | client/v4/accounts/{id}/magic/bgp/filter_profiles/{id} | write | magic | Update BGP Filter Profile. |
| DELETE | client/v4/accounts/{id}/magic/bgp/filter_profiles/{id} | write | magic | Delete BGP Filter Profile. |
| PUT | client/v4/accounts/{id}/magic/bgp/settings | write | magic | Update BGP Settings. |
| POST | client/v4/accounts/{id}/magic/cf1_sites | write | magic | Create CF1 Sites. |
| PATCH | client/v4/accounts/{id}/magic/cf1_sites/{id} | write | magic | Update CF1 Site. |
| DELETE | client/v4/accounts/{id}/magic/cf1_sites/{id} | write | magic | Delete CF1 Site. |
| POST | client/v4/accounts/{id}/magic/cf1_sites/{id}/ramps | write | magic | Create CF1 Site Ramps. |
| DELETE | client/v4/accounts/{id}/magic/cf1_sites/{id}/ramps/{id} | write | magic | Delete CF1 Site Ramp. |
| PUT | client/v4/accounts/{id}/magic/cf_interconnects | write | magic | Update multiple interconnects. |
| PUT | client/v4/accounts/{id}/magic/cf_interconnects/{id} | write | magic | Update interconnect. |
| POST | client/v4/accounts/{id}/magic/connectors | write | magic | Create Connector. |
| PUT | client/v4/accounts/{id}/magic/connectors/{id} | write | magic | Update Connector. |
| PATCH | client/v4/accounts/{id}/magic/connectors/{id} | write | magic | Edit Connector. |
| DELETE | client/v4/accounts/{id}/magic/connectors/{id} | write | magic | Delete Connector. |
| POST | client/v4/accounts/{id}/magic/connectors/{id}/interrupts | write | magic | Create Interrupt. |
| POST | client/v4/accounts/{id}/magic/gre_tunnels | write | magic | Create a GRE tunnel. |
| PUT | client/v4/accounts/{id}/magic/gre_tunnels | write | magic | Update multiple GRE tunnels. |
| PUT | client/v4/accounts/{id}/magic/gre_tunnels/{id} | write | magic | Update GRE Tunnel. |
| DELETE | client/v4/accounts/{id}/magic/gre_tunnels/{id} | write | magic | Delete GRE Tunnel. |
| POST | client/v4/accounts/{id}/magic/ipsec_tunnels | write | magic | Create an IPsec tunnel. |
| PUT | client/v4/accounts/{id}/magic/ipsec_tunnels | write | magic | Update multiple IPsec tunnels. |
| POST | client/v4/accounts/{id}/magic/ipsec_tunnels/psk | write | magic | Set Pre-Shared Keys (PSK) for IPsec tunnels. |
| PUT | client/v4/accounts/{id}/magic/ipsec_tunnels/{id} | write | magic | Update IPsec Tunnel. |
| DELETE | client/v4/accounts/{id}/magic/ipsec_tunnels/{id} | write | magic | Delete IPsec Tunnel. |
| POST | client/v4/accounts/{id}/magic/ipsec_tunnels/{id}/psk_generate | write | magic | Generate Pre-Shared Key (PSK) for IPsec tunnels. |
| POST | client/v4/accounts/{id}/magic/redundancy_groups | write | magic | Create a Redundancy Group. |
| PUT | client/v4/accounts/{id}/magic/redundancy_groups/{id} | write | magic | Update a Redundancy Group. |
| DELETE | client/v4/accounts/{id}/magic/redundancy_groups/{id} | write | magic | Delete a Redundancy Group. |
| POST | client/v4/accounts/{id}/magic/routes | write | magic | Create a Route. |
| PUT | client/v4/accounts/{id}/magic/routes | write | magic | Update Many Routes. |
| DELETE | client/v4/accounts/{id}/magic/routes | write | magic | Delete Many Routes. |
| PUT | client/v4/accounts/{id}/magic/routes/{id} | write | magic | Update Route. |
| DELETE | client/v4/accounts/{id}/magic/routes/{id} | write | magic | Delete Route. |
| POST | client/v4/accounts/{id}/magic/sites | write | magic | Create a new Site. |
| PUT | client/v4/accounts/{id}/magic/sites/{id} | write | magic | Update Site. |
| PATCH | client/v4/accounts/{id}/magic/sites/{id} | write | magic | Patch Site. |
| DELETE | client/v4/accounts/{id}/magic/sites/{id} | write | magic | Delete Site. |
| POST | client/v4/accounts/{id}/magic/sites/{id}/acls | write | magic | Create a new Site ACL. |
| PUT | client/v4/accounts/{id}/magic/sites/{id}/acls/{id} | write | magic | Update Site ACL. |
| PATCH | client/v4/accounts/{id}/magic/sites/{id}/acls/{id} | write | magic | Patch Site ACL. |
| DELETE | client/v4/accounts/{id}/magic/sites/{id}/acls/{id} | write | magic | Delete Site ACL. |
| POST | client/v4/accounts/{id}/magic/sites/{id}/app_configs | write | magic | Create a new App Config. |
| PUT | client/v4/accounts/{id}/magic/sites/{id}/app_configs/{id} | write | magic | Update an App Config. |
| PATCH | client/v4/accounts/{id}/magic/sites/{id}/app_configs/{id} | write | magic | Update an App Config. |
| DELETE | client/v4/accounts/{id}/magic/sites/{id}/app_configs/{id} | write | magic | Delete App Config. |
| POST | client/v4/accounts/{id}/magic/sites/{id}/lans | write | magic | Create a new Site LAN. |
| PUT | client/v4/accounts/{id}/magic/sites/{id}/lans/{id} | write | magic | Update Site LAN. |
| PATCH | client/v4/accounts/{id}/magic/sites/{id}/lans/{id} | write | magic | Patch Site LAN. |
| DELETE | client/v4/accounts/{id}/magic/sites/{id}/lans/{id} | write | magic | Delete Site LAN. |
| POST | client/v4/accounts/{id}/magic/sites/{id}/netflow_config | write | magic | Create NetFlow Configuration. |
| PUT | client/v4/accounts/{id}/magic/sites/{id}/netflow_config | write | magic | Update NetFlow Configuration. |
| PATCH | client/v4/accounts/{id}/magic/sites/{id}/netflow_config | write | magic | Update NetFlow Configuration. |
| DELETE | client/v4/accounts/{id}/magic/sites/{id}/netflow_config | write | magic | Delete NetFlow Configuration. |
| POST | client/v4/accounts/{id}/magic/sites/{id}/wans | write | magic | Create a new Site WAN. |
| PUT | client/v4/accounts/{id}/magic/sites/{id}/wans/{id} | write | magic | Update Site WAN. |
| PATCH | client/v4/accounts/{id}/magic/sites/{id}/wans/{id} | write | magic | Patch Site WAN. |
| DELETE | client/v4/accounts/{id}/magic/sites/{id}/wans/{id} | write | magic | Delete Site WAN. |
| GET | `client/v4/accounts/{id}/managed-defense/**` | read | managed defense | Every managed defense read, account-level: vulnerability discovery (6 endpoints). |
| POST | client/v4/accounts/{id}/managed-defense/vulnerability-discovery/repos | write | managed defense | Create repository. |
| POST | client/v4/accounts/{id}/managed-defense/vulnerability-discovery/repos/{id}/token | write | managed defense | Create upload token. |
| POST | client/v4/accounts/{id}/managed-defense/vulnerability-discovery/scans | write | managed defense | Create scan. |
| GET | client/v4/zones/{id}/managed_headers | read | managed headers (zone) | List Managed Transforms. |
| PATCH | client/v4/zones/{id}/managed_headers | write | managed headers (zone) | Update Managed Transforms. |
| DELETE | client/v4/zones/{id}/managed_headers | write | managed headers (zone) | Delete Managed Transforms. |
| GET | client/v4/accounts/{id}/media/usage | read | media | Get account Media usage (deprecated). |
| GET | client/v4/zones/{id}/media/usage | read | media (zone) | Get zone Media usage (deprecated). |
| GET | client/v4/accounts/{id}/members | read | members | List Members. |
| POST | client/v4/accounts/{id}/members | write | members | Add Member. |
| GET | client/v4/accounts/{id}/members/{id} | read | members | Member Details. |
| PUT | client/v4/accounts/{id}/members/{id} | write | members | Update Member. |
| DELETE | client/v4/accounts/{id}/members/{id} | write | members | Remove Member. |
| GET | client/v4/memberships | read | memberships | List Memberships. |
| GET | client/v4/memberships/{id} | read | memberships | Membership Details. |
| PUT | client/v4/memberships/{id} | write | memberships | Update Membership. |
| DELETE | client/v4/memberships/{id} | write | memberships | Delete Membership. |
| GET | client/v4/accounts/{id}/mnm/config | read | mnm | List account configuration. |
| POST | client/v4/accounts/{id}/mnm/config | write | mnm | Create account configuration. |
| PUT | client/v4/accounts/{id}/mnm/config | write | mnm | Update an entire account configuration. |
| PATCH | client/v4/accounts/{id}/mnm/config | write | mnm | Update account configuration fields. |
| DELETE | client/v4/accounts/{id}/mnm/config | write | mnm | Delete account configuration. |
| GET | client/v4/accounts/{id}/mnm/config/full | read | mnm | List rules and account configuration. |
| GET | client/v4/accounts/{id}/mnm/rules | read | mnm | List rules. |
| POST | client/v4/accounts/{id}/mnm/rules | write | mnm | Create rules. |
| PUT | client/v4/accounts/{id}/mnm/rules | write | mnm | Update rules. |
| POST | client/v4/accounts/{id}/mnm/rules/bulk | write | mnm | Create rules in bulk. |
| PUT | client/v4/accounts/{id}/mnm/rules/bulk | write | mnm | Update rules in bulk. |
| GET | client/v4/accounts/{id}/mnm/rules/{id} | read | mnm | Get rule. |
| PATCH | client/v4/accounts/{id}/mnm/rules/{id} | write | mnm | Update rule. |
| DELETE | client/v4/accounts/{id}/mnm/rules/{id} | write | mnm | Delete rule. |
| PATCH | client/v4/accounts/{id}/mnm/rules/{id}/advertisement | write | mnm | Update advertisement for rule. |
| POST | client/v4/accounts/{id}/mnm/vpc-flows/token | write | mnm | Generate authentication token for VPC flow logs export. |
| GET | client/v4/accounts/{id}/monetization | read | monetization | Get account monetization eligibility. |
| POST | client/v4/accounts/{id}/monetization | write | monetization | Check account monetization eligibility. |
| GET | client/v4/zones/{id}/monetization | read | monetization (zone) | Get zone monetization eligibility. |
| POST | client/v4/zones/{id}/monetization | write | monetization (zone) | Check zone monetization eligibility. |
| GET | client/v4/zones/{id}/monetization/rules | read | monetization (zone) | List payment rules. |
| PUT | client/v4/zones/{id}/monetization/rules | write | monetization (zone) | Deploy payment ruleset. |
| DELETE | client/v4/zones/{id}/monetization/rules | write | monetization (zone) | Delete all payment rules. |
| GET | client/v4/zones/{id}/monetization/rules/{id} | read | monetization (zone) | Get a payment rule. |
| PATCH | client/v4/zones/{id}/monetization/rules/{id} | write | monetization (zone) | Update a payment rule. |
| DELETE | client/v4/zones/{id}/monetization/rules/{id} | write | monetization (zone) | Delete a payment rule. |
| GET | client/v4/accounts/{id}/moq/relays | read | moq | List relays. |
| POST | client/v4/accounts/{id}/moq/relays | write | moq | Create a relay. |
| GET | client/v4/accounts/{id}/moq/relays/{id} | read | moq | Get a relay. |
| PUT | client/v4/accounts/{id}/moq/relays/{id} | write | moq | Update a relay. |
| DELETE | client/v4/accounts/{id}/moq/relays/{id} | write | moq | Delete a relay. |
| GET | client/v4/accounts/{id}/moq/relays/{id}/tokens | read | moq | List tokens. |
| POST | client/v4/accounts/{id}/moq/relays/{id}/tokens | write | moq | Create a token. |
| DELETE | client/v4/accounts/{id}/moq/relays/{id}/tokens/{id} | write | moq | Revoke a token. |
| POST | client/v4/accounts/{id}/move | write | move | Move account to organization. |
| GET | client/v4/accounts/{id}/mtls_certificates | read | mtls certificates | List mTLS certificates. |
| POST | client/v4/accounts/{id}/mtls_certificates | write | mtls certificates | Upload mTLS certificate. |
| GET | client/v4/accounts/{id}/mtls_certificates/{id} | read | mtls certificates | Get mTLS certificate. |
| DELETE | client/v4/accounts/{id}/mtls_certificates/{id} | write | mtls certificates | Delete mTLS certificate. |
| GET | client/v4/accounts/{id}/mtls_certificates/{id}/associations | read | mtls certificates | List mTLS certificate associations. |
| GET | client/v4/accounts/{id}/networkquality/settings | read | networkquality | Get account Network Quality Test settings. |
| PUT | client/v4/accounts/{id}/networkquality/settings | write | networkquality | Update account Network Quality Test settings. |
| POST | client/v4/accounts/{id}/networkquality/token | write | networkquality | Create a Network Quality Test authorization token. |
| GET | client/v4/oauth/scopes | read | oauth | List OAuth Scopes. |
| GET | client/v4/accounts/{id}/oauth_clients | read | oauth clients | List OAuth Clients. |
| POST | client/v4/accounts/{id}/oauth_clients | write | oauth clients | Create OAuth Client. |
| GET | client/v4/accounts/{id}/oauth_clients/{id} | read | oauth clients | OAuth Client Details. |
| PATCH | client/v4/accounts/{id}/oauth_clients/{id} | write | oauth clients | Update OAuth Client. |
| DELETE | client/v4/accounts/{id}/oauth_clients/{id} | write | oauth clients | Delete OAuth Client. |
| POST | client/v4/accounts/{id}/oauth_clients/{id}/rotate_secret | write | oauth clients | Rotate OAuth Client Secret. |
| DELETE | client/v4/accounts/{id}/oauth_clients/{id}/rotate_secret | write | oauth clients | Delete Rotated OAuth Client Secret. |
| GET | client/v4/accounts/{id}/observability/usage/limit | read | observability | Get usage limit status. |
| GET | client/v4/zones/{id}/observability/tracing/rules | read | observability (zone) | View zone trace rules. |
| PUT | client/v4/zones/{id}/observability/tracing/rules | write | observability (zone) | Replace zone trace rules. |
| DELETE | client/v4/zones/{id}/observability/tracing/rules | write | observability (zone) | Delete zone trace rules. |
| GET | client/v4/zones/{id}/observability/tracing/settings | read | observability (zone) | View zone tracing settings. |
| PATCH | client/v4/zones/{id}/observability/tracing/settings | write | observability (zone) | Update zone tracing settings. |
| DELETE | client/v4/zones/{id}/observability/tracing/settings | write | observability (zone) | Reset zone tracing settings. |
| GET | `client/v4/accounts/{id}/one/**` | read | one | Every one read, account-level: applications, integrations (6 endpoints). |
| POST | client/v4/accounts/{id}/one/integrations | write | one | Create integration. |
| PATCH | client/v4/accounts/{id}/one/integrations/{id} | write | one | Update integration. |
| DELETE | client/v4/accounts/{id}/one/integrations/{id} | write | one | Delete integration. |
| POST | client/v4/accounts/{id}/one/integrations/{id}/pause | write | one | Pause integration. |
| POST | client/v4/accounts/{id}/one/integrations/{id}/resume | write | one | Resume integration. |
| GET | client/v4/accounts/{id}/organizations | read | organizations | List account organizations. |
| GET | `client/v4/organizations/**` | read | organizations | Every organizations read: accounts, billable, logs, members, profile, shares (10 endpoints). |
| POST | client/v4/organizations | write | organizations | Create organization. |
| PUT | client/v4/organizations/{id} | write | organizations | Update organization. |
| DELETE | client/v4/organizations/{id} | write | organizations | Delete organization. |
| PUT | client/v4/organizations/{id}/invites/{id} | write | organizations | Handle organization invite. |
| POST | client/v4/organizations/{id}/members | write | organizations | Create organization member. |
| DELETE | client/v4/organizations/{id}/members/{id} | write | organizations | Delete organization member. |
| POST | client/v4/organizations/{id}/members:batchCreate | write | organizations | Batch create organization members. |
| PUT | client/v4/organizations/{id}/profile | write | organizations | Modify organization profile. |
| GET | client/v4/zones/{id}/origin/cloud_regions | read | origin (zone) | List origin cloud region mappings. |
| PUT | client/v4/zones/{id}/origin/cloud_regions/batch | write | origin (zone) | Batch create or replace origin cloud region mappings. |
| DELETE | client/v4/zones/{id}/origin/cloud_regions/batch | write | origin (zone) | Batch delete origin cloud region mappings. |
| GET | client/v4/zones/{id}/origin/cloud_regions/supported_regions | read | origin (zone) | List supported cloud vendors and regions. |
| GET | client/v4/zones/{id}/origin/cloud_regions/{id} | read | origin (zone) | Get an origin cloud region mapping. |
| PUT | client/v4/zones/{id}/origin/cloud_regions/{id} | write | origin (zone) | Create or replace an origin cloud region mapping. |
| DELETE | client/v4/zones/{id}/origin/cloud_regions/{id} | write | origin (zone) | Delete an origin cloud region mapping. |
| GET | `client/v4/zones/{id}/origin_tls_client_auth/**` | read | origin tls client auth (zone) | Every origin tls client auth read, zone-level: hostnames, settings (5 endpoints; 2 that return credentials are excluded). |
| GET | client/v4/zones/{id}/origin_tls_client_auth | write | origin tls client auth (zone) | List Certificates. |
| POST | client/v4/zones/{id}/origin_tls_client_auth | write | origin tls client auth (zone) | Upload Certificate. |
| PUT | client/v4/zones/{id}/origin_tls_client_auth/hostnames | write | origin tls client auth (zone) | Enable or Disable a Hostname for Client Authentication. |
| POST | client/v4/zones/{id}/origin_tls_client_auth/hostnames/certificates | write | origin tls client auth (zone) | Upload a Hostname Client Certificate. |
| DELETE | client/v4/zones/{id}/origin_tls_client_auth/hostnames/certificates/{id} | write | origin tls client auth (zone) | Delete Hostname Client Certificate. |
| PUT | client/v4/zones/{id}/origin_tls_client_auth/settings | write | origin tls client auth (zone) | Set Enablement for Zone. |
| GET | client/v4/zones/{id}/origin_tls_client_auth/{id} | write | origin tls client auth (zone) | Get Certificate Details. |
| DELETE | client/v4/zones/{id}/origin_tls_client_auth/{id} | write | origin tls client auth (zone) | Delete Certificate. |
| GET | `client/v4/zones/{id}/page_shield/**` | read | page shield (zone) | Every page shield read, zone-level: connections, cookies, policies, scripts (9 endpoints). |
| PUT | client/v4/zones/{id}/page_shield | write | page shield (zone) | Update client-side security settings. |
| POST | client/v4/zones/{id}/page_shield/policies | write | page shield (zone) | Create a content security rule. |
| PUT | client/v4/zones/{id}/page_shield/policies/{id} | write | page shield (zone) | Update a content security rule. |
| DELETE | client/v4/zones/{id}/page_shield/policies/{id} | write | page shield (zone) | Delete a content security rule. |
| GET | client/v4/zones/{id}/pagerules | read | pagerules (zone) | List Page Rules. |
| POST | client/v4/zones/{id}/pagerules | write | pagerules (zone) | Create a Page Rule. |
| GET | client/v4/zones/{id}/pagerules/settings | read | pagerules (zone) | List available Page Rules settings (deprecated). |
| GET | client/v4/zones/{id}/pagerules/{id} | read | pagerules (zone) | Get a Page Rule. |
| PUT | client/v4/zones/{id}/pagerules/{id} | write | pagerules (zone) | Update a Page Rule. |
| PATCH | client/v4/zones/{id}/pagerules/{id} | write | pagerules (zone) | Edit a Page Rule. |
| DELETE | client/v4/zones/{id}/pagerules/{id} | write | pagerules (zone) | Delete a Page Rule. |
| GET | `client/v4/accounts/{id}/pages/**` | read | pages | Every pages read, account-level: projects (7 endpoints; 1 that return credentials is excluded). |
| POST | client/v4/accounts/{id}/pages/projects | write | pages | Create a Cloudflare Pages project. |
| PATCH | client/v4/accounts/{id}/pages/projects/{id} | write | pages | Update a Cloudflare Pages project. |
| DELETE | client/v4/accounts/{id}/pages/projects/{id} | write | pages | Delete a Cloudflare Pages project. |
| POST | client/v4/accounts/{id}/pages/projects/{id}/deployments | write | pages | Create a Pages deployment. |
| DELETE | client/v4/accounts/{id}/pages/projects/{id}/deployments/{id} | write | pages | Delete a Pages deployment. |
| POST | client/v4/accounts/{id}/pages/projects/{id}/deployments/{id}/retry | write | pages | Retry a Pages deployment. |
| POST | client/v4/accounts/{id}/pages/projects/{id}/deployments/{id}/rollback | write | pages | Roll back a Pages deployment. |
| POST | client/v4/accounts/{id}/pages/projects/{id}/deployments/{id}/tails | write | pages | Create deployment tail. |
| DELETE | client/v4/accounts/{id}/pages/projects/{id}/deployments/{id}/tails/{id} | write | pages | Delete deployment tail. |
| POST | client/v4/accounts/{id}/pages/projects/{id}/domains | write | pages | Add a Pages custom domain. |
| PATCH | client/v4/accounts/{id}/pages/projects/{id}/domains/{id} | write | pages | Retry custom domain validation. |
| DELETE | client/v4/accounts/{id}/pages/projects/{id}/domains/{id} | write | pages | Delete a Pages custom domain. |
| POST | client/v4/accounts/{id}/pages/projects/{id}/purge_build_cache | write | pages | Purge the Pages build cache. |
| POST | client/v4/accounts/{id}/pages/projects/{id}/source | write | pages | Connect a Git repository. |
| DELETE | client/v4/accounts/{id}/pages/projects/{id}/source | write | pages | Disconnect a Git repository. |
| GET | client/v4/accounts/{id}/pages/projects/{id}/upload-token | write | pages | Get upload token. |
| POST | client/v4/pages/assets/check-missing | write | pages | Check missing assets. |
| POST | client/v4/pages/assets/upload | write | pages | Upload asset. |
| POST | client/v4/pages/assets/upsert-hashes | write | pages | Upsert asset hashes. |
| POST | client/v4/pages/webhooks/deploy_hooks/{id} | write | pages | Trigger deploy hook. |
| POST | client/v4/accounts/{id}/pay-invoice | write | pay invoice | Pay Invoice. |
| GET | `client/v4/accounts/{id}/pay-per-crawl/**` | read | pay per crawl | Every pay per crawl read, account-level: crawler, crawlers, publisher, terms (5 endpoints; 1 that return credentials is excluded). |
| POST | client/v4/accounts/{id}/pay-per-crawl/crawler/stripe | write | pay per crawl | Creates the stripe config for a crawler. |
| DELETE | client/v4/accounts/{id}/pay-per-crawl/crawler/stripe | write | pay per crawl | Deletes the stripe config for a crawler. |
| POST | client/v4/accounts/{id}/pay-per-crawl/publisher/stripe | write | pay per crawl | Creates the stripe config for a publisher. |
| DELETE | client/v4/accounts/{id}/pay-per-crawl/publisher/stripe | write | pay per crawl | Deletes the stripe config for a publisher. |
| GET | client/v4/accounts/{id}/pay-per-crawl/signature_link | write | pay per crawl | Get signed pay-per-crawl terms link. |
| POST | client/v4/accounts/{id}/pay-per-crawl/terms/signature | write | pay per crawl | Record pay-per-crawl terms activity. |
| PATCH | client/v4/accounts/{id}/pay-per-crawl/zones_can_be_enabled | write | pay per crawl | Set can_be_enabled setting on zones. |
| POST | client/v4/accounts/{id}/pay-per-crawl/zones_can_be_enabled/query | write | pay per crawl | Gets the can_be_enabled zone setting. |
| GET | client/v4/zones/{id}/pay-per-crawl/can_be_enabled | read | pay per crawl (zone) | Get pay-per-crawl zone eligibility. |
| GET | client/v4/zones/{id}/pay-per-crawl/configuration | read | pay per crawl (zone) | Get the pay-per-crawl config. |
| POST | client/v4/zones/{id}/pay-per-crawl/configuration | write | pay per crawl (zone) | Creates pay-per-crawl config for a zone. |
| PATCH | client/v4/zones/{id}/pay-per-crawl/configuration | write | pay per crawl (zone) | Changes pay-per-crawl config for a zone. |
| GET | `client/v4/accounts/{id}/pay-per-use/**` | read | pay per use | Every pay per use read, account-level: agreements, enabled domains, enabled publishers, operator, proposals, usage stats (6 endpoints). |
| POST | client/v4/accounts/{id}/pay-per-use/agreements | write | pay per use | Propose a pay-per-use agreement. |
| PUT | client/v4/accounts/{id}/pay-per-use/operator/configuration | write | pay per use | Set pay-per-use operator configuration. |
| PATCH | client/v4/accounts/{id}/pay-per-use/operator/configuration | write | pay per use | Update pay-per-use operator configuration. |
| POST | client/v4/accounts/{id}/pay-per-use/proposals | write | pay per use | Decide a pay-per-use price proposal. |
| POST | client/v4/accounts/{id}/pay-per-use/usage-reports | write | pay per use | Submit a participant usage report. |
| PATCH | client/v4/accounts/{id}/pay-per-use/zones_can_be_enabled | write | pay per use | Set pay-per-use zone eligibility. |
| GET | client/v4/zones/{id}/pay-per-use/can_be_enabled | read | pay per use (zone) | Get pay-per-use zone eligibility. |
| GET | client/v4/zones/{id}/pay-per-use/configuration | read | pay per use (zone) | Get pay-per-use zone configuration. |
| PATCH | client/v4/zones/{id}/pay-per-use/configuration | write | pay per use (zone) | Update pay-per-use zone configuration. |
| GET | client/v4/zones/{id}/pay-per-use/operators | read | pay per use (zone) | List pay-per-use operators. |
| POST | client/v4/zones/{id}/pay-per-use/operators/{id}/price | write | pay per use (zone) | Set a pay-per-use operator price. |
| DELETE | client/v4/zones/{id}/pay-per-use/operators/{id}/price | write | pay per use (zone) | Opt out of a pay-per-use operator price. |
| GET | client/v4/zones/{id}/pay-per-use/usage-stats | read | pay per use (zone) | Get pay-per-use usage statistics for a zone. |
| GET | client/v4/accounts/{id}/payment-methods | read | payment methods | List Payment Methods. |
| POST | client/v4/accounts/{id}/payment-methods | write | payment methods | Create Payment Method. |
| GET | client/v4/accounts/{id}/payment-methods/{id} | read | payment methods | Get Payment Method. |
| PUT | client/v4/accounts/{id}/payment-methods/{id} | write | payment methods | Update Payment Method. |
| DELETE | client/v4/accounts/{id}/payment-methods/{id} | write | payment methods | Delete Payment Method. |
| POST | client/v4/accounts/{id}/payment-methods/{id}/set-as-default | write | payment methods | Set Default Payment Method. |
| GET | client/v4/accounts/{id}/pcaps | write | pcaps | List packet capture requests. |
| POST | client/v4/accounts/{id}/pcaps | write | pcaps | Create PCAP request. |
| GET | client/v4/accounts/{id}/pcaps/ownership | write | pcaps | List PCAPs Bucket Ownership. |
| POST | client/v4/accounts/{id}/pcaps/ownership | write | pcaps | Add buckets for full packet captures. |
| POST | client/v4/accounts/{id}/pcaps/ownership/validate | write | pcaps | Validate buckets for full packet captures. |
| DELETE | client/v4/accounts/{id}/pcaps/ownership/{id} | write | pcaps | Delete buckets for full packet captures. |
| GET | client/v4/accounts/{id}/pcaps/{id} | write | pcaps | Get PCAP request. |
| GET | client/v4/accounts/{id}/pcaps/{id}/download | read | pcaps | Download Simple PCAP. |
| PUT | client/v4/accounts/{id}/pcaps/{id}/stop | write | pcaps | Stop full PCAP. |
| GET | `client/v4/accounts/{id}/pipelines/**` | read | pipelines | Every pipelines read, account-level: v1 (8 endpoints). |
| POST | client/v4/accounts/{id}/pipelines | write | pipelines | [DEPRECATED] Create Pipeline (deprecated). |
| POST | client/v4/accounts/{id}/pipelines/v1/pipelines | write | pipelines | Create Pipeline. |
| DELETE | client/v4/accounts/{id}/pipelines/v1/pipelines/{id} | write | pipelines | Delete Pipeline. |
| POST | client/v4/accounts/{id}/pipelines/v1/pipelines/{id}/update_tables | write | pipelines | Update Pipeline Tables. |
| POST | client/v4/accounts/{id}/pipelines/v1/sinks | write | pipelines | Create Sink. |
| PATCH | client/v4/accounts/{id}/pipelines/v1/sinks/{id} | write | pipelines | Update Sink. |
| DELETE | client/v4/accounts/{id}/pipelines/v1/sinks/{id} | write | pipelines | Delete Sink. |
| POST | client/v4/accounts/{id}/pipelines/v1/streams | write | pipelines | Create Stream. |
| PATCH | client/v4/accounts/{id}/pipelines/v1/streams/{id} | write | pipelines | Update Stream. |
| DELETE | client/v4/accounts/{id}/pipelines/v1/streams/{id} | write | pipelines | Delete Stream. |
| POST | client/v4/accounts/{id}/pipelines/v1/validate_sql | write | pipelines | Validate SQL. |
| PUT | client/v4/accounts/{id}/pipelines/{id} | write | pipelines | [DEPRECATED] Update Pipeline (deprecated). |
| DELETE | client/v4/accounts/{id}/pipelines/{id} | write | pipelines | [DEPRECATED] Delete Pipeline (deprecated). |
| GET | client/v4/zones/{id}/precursor | read | precursor (zone) | Get Zone Precursor Config. |
| PUT | client/v4/zones/{id}/precursor | write | precursor (zone) | Update Zone Precursor Config. |
| GET | client/v4/accounts/{id}/profile | read | profile | Get account profile. |
| PUT | client/v4/accounts/{id}/profile | write | profile | Update account profile. |
| POST | client/v4/zones/{id}/purge_cache | write | purge cache (zone) | Purge Cached Content. |
| GET | `client/v4/accounts/{id}/queues/**` | read | queues | Every queues read, account-level: consumers, metrics, purge (6 endpoints). |
| POST | client/v4/accounts/{id}/queues | write | queues | Create Queue. |
| PUT | client/v4/accounts/{id}/queues/{id} | write | queues | Update Queue. |
| PATCH | client/v4/accounts/{id}/queues/{id} | write | queues | Update Queue. |
| DELETE | client/v4/accounts/{id}/queues/{id} | write | queues | Delete Queue. |
| POST | client/v4/accounts/{id}/queues/{id}/consumers | write | queues | Create a Queue Consumer. |
| PUT | client/v4/accounts/{id}/queues/{id}/consumers/{id} | write | queues | Update Queue Consumer. |
| DELETE | client/v4/accounts/{id}/queues/{id}/consumers/{id} | write | queues | Delete Queue Consumer. |
| POST | client/v4/accounts/{id}/queues/{id}/messages | write | queues | Push Message. |
| POST | client/v4/accounts/{id}/queues/{id}/messages/ack | write | queues | Acknowledge + Retry Queue Messages. |
| POST | client/v4/accounts/{id}/queues/{id}/messages/batch | write | queues | Push Message Batch. |
| POST | client/v4/accounts/{id}/queues/{id}/messages/extend | write | queues | Extend Message Leases. |
| POST | client/v4/accounts/{id}/queues/{id}/messages/peek | write | queues | Peek Queue Messages. |
| POST | client/v4/accounts/{id}/queues/{id}/messages/preview | write | queues | Preview Queue Messages (deprecated). |
| POST | client/v4/accounts/{id}/queues/{id}/messages/preview/ack | write | queues | Delete Previewed Queue Messages (deprecated). |
| POST | client/v4/accounts/{id}/queues/{id}/messages/pull | write | queues | Pull Queue Messages. |
| POST | client/v4/accounts/{id}/queues/{id}/messages/purge | write | queues | Purge Peeked Queue Messages. |
| POST | client/v4/accounts/{id}/queues/{id}/purge | write | queues | Purge Queue. |
| GET | `client/v4/accounts/{id}/r2/**` | read | r2 | Every r2 read, account-level: buckets, metrics (16 endpoints). |
| POST | client/v4/accounts/{id}/r2/buckets | write | r2 | Create Bucket. |
| PUT | client/v4/accounts/{id}/r2/buckets/{id} | write | r2 | Create Bucket (by name). |
| PATCH | client/v4/accounts/{id}/r2/buckets/{id} | write | r2 | Patch Bucket. |
| DELETE | client/v4/accounts/{id}/r2/buckets/{id} | write | r2 | Delete Bucket. |
| PUT | client/v4/accounts/{id}/r2/buckets/{id}/cors | write | r2 | Set Bucket CORS Policy. |
| DELETE | client/v4/accounts/{id}/r2/buckets/{id}/cors | write | r2 | Delete Bucket CORS Policy. |
| POST | client/v4/accounts/{id}/r2/buckets/{id}/custom_domains | write | r2 | Attach Custom Domain To Bucket (deprecated). |
| DELETE | client/v4/accounts/{id}/r2/buckets/{id}/custom_domains/{id} | write | r2 | Remove Custom Domain From Bucket (deprecated). |
| POST | client/v4/accounts/{id}/r2/buckets/{id}/domains/custom | write | r2 | Attach Custom Domain To Bucket. |
| PUT | client/v4/accounts/{id}/r2/buckets/{id}/domains/custom/{id} | write | r2 | Configure Custom Domain Settings. |
| DELETE | client/v4/accounts/{id}/r2/buckets/{id}/domains/custom/{id} | write | r2 | Remove Custom Domain From Bucket. |
| PUT | client/v4/accounts/{id}/r2/buckets/{id}/domains/managed | write | r2 | Update r2.dev Domain of Bucket. |
| POST | client/v4/accounts/{id}/r2/buckets/{id}/jobs | write | r2 | Create Bucket Job. |
| PUT | client/v4/accounts/{id}/r2/buckets/{id}/lifecycle | write | r2 | Set Object Lifecycle Rules. |
| PUT | client/v4/accounts/{id}/r2/buckets/{id}/local-uploads | write | r2 | Set Local Uploads Configuration. |
| PUT | client/v4/accounts/{id}/r2/buckets/{id}/lock | write | r2 | Set Bucket Lock Rules. |
| DELETE | client/v4/accounts/{id}/r2/buckets/{id}/lock | write | r2 | Delete Bucket Lock Rules. |
| DELETE | client/v4/accounts/{id}/r2/buckets/{id}/objects | write | r2 | Delete Objects. |
| PUT | client/v4/accounts/{id}/r2/buckets/{id}/objects/{id} | write | r2 | Upload Object. |
| DELETE | client/v4/accounts/{id}/r2/buckets/{id}/objects/{id} | write | r2 | Delete Object. |
| PUT | client/v4/accounts/{id}/r2/buckets/{id}/sippy | write | r2 | Enable Sippy. |
| DELETE | client/v4/accounts/{id}/r2/buckets/{id}/sippy | write | r2 | Disable Sippy. |
| POST | client/v4/accounts/{id}/r2/temp-access-credentials | write | r2 | Create Temporary Access Credentials. |
| GET | `client/v4/accounts/{id}/r2-catalog/**` | read | r2 catalog | Every r2 catalog read, account-level: credential, maintenance configs, namespaces (9 endpoints). |
| POST | client/v4/accounts/{id}/r2-catalog/{id}/credential | write | r2 catalog | Store catalog credentials (deprecated). |
| POST | client/v4/accounts/{id}/r2-catalog/{id}/delete | write | r2 catalog | Delete R2 catalog metadata (deprecated). |
| POST | client/v4/accounts/{id}/r2-catalog/{id}/disable | write | r2 catalog | Disable R2 catalog (deprecated). |
| POST | client/v4/accounts/{id}/r2-catalog/{id}/enable | write | r2 catalog | Enable R2 bucket as a catalog (deprecated). |
| POST | client/v4/accounts/{id}/r2-catalog/{id}/maintenance-configs | write | r2 catalog | Update catalog maintenance configuration (deprecated). |
| POST | client/v4/accounts/{id}/r2-catalog/{id}/namespaces/{id}/tables/{id}/maintenance-configs | write | r2 catalog | Update table maintenance configuration (deprecated). |
| POST | client/v4/accounts/{id}/r2-catalog/{id}/namespaces/{id}/tables/{id}/maintenance-configs/{id}/queue | write | r2 catalog | Queue table maintenance (deprecated). |
| GET | `client/v4/radar/**` | read | radar | Every radar read: agent readiness, ai, annotations, as112, attacks, bgp, bots, ct, datasets, dns, and more (278 endpoints). |
| POST | client/v4/radar/datasets/download | write | radar | Get dataset download URL. |
| GET | client/v4/zones/{id}/rate_limit_analytics | read | rate limit analytics (zone) | Get Rate Limiting Analytics (deprecated). |
| GET | client/v4/zones/{id}/rate_limits | read | rate limits (zone) | List rate limits (deprecated). |
| POST | client/v4/zones/{id}/rate_limits | write | rate limits (zone) | Create a rate limit (deprecated). |
| GET | client/v4/zones/{id}/rate_limits/{id} | read | rate limits (zone) | Get a rate limit (deprecated). |
| PUT | client/v4/zones/{id}/rate_limits/{id} | write | rate limits (zone) | Update a rate limit (deprecated). |
| DELETE | client/v4/zones/{id}/rate_limits/{id} | write | rate limits (zone) | Delete a rate limit (deprecated). |
| GET | `client/v4/accounts/{id}/realtime/**` | read | realtime | Every realtime read, account-level: kit (24 endpoints; 9 that return credentials are excluded). |
| POST | client/v4/accounts/{id}/realtime/kit/apps | write | realtime | Create App. |
| PATCH | client/v4/accounts/{id}/realtime/kit/apps/{id} | write | realtime | Update an app. |
| GET | client/v4/accounts/{id}/realtime/kit/{id}/livestreams | write | realtime | Fetch all livestreams. |
| GET | client/v4/accounts/{id}/realtime/kit/{id}/livestreams/{id} | write | realtime | Fetch livestream details using livestream ID. |
| GET | client/v4/accounts/{id}/realtime/kit/{id}/livestreams/{id}/active-livestream-session | write | realtime | Fetch active livestream session details. |
| GET | client/v4/accounts/{id}/realtime/kit/{id}/meetings | write | realtime | Fetch all meetings for an App. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings | write | realtime | Create a meeting. |
| GET | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id} | write | realtime | Fetch a meeting for an App. |
| PUT | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id} | write | realtime | Replace a meeting. |
| PATCH | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id} | write | realtime | Update a meeting. |
| GET | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/active-livestream | write | realtime | Fetch active livestreams for a meeting. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/active-livestream/stop | write | realtime | Stop livestreaming a meeting. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/active-session/kick | write | realtime | Kick participants from an active session. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/active-session/kick-all | write | realtime | Kick all participants. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/active-session/mute | write | realtime | Mute participants of an active session. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/active-session/mute-all | write | realtime | Mute all participants. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/active-session/poll | write | realtime | Create a poll. |
| GET | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/livestream | write | realtime | Fetch livestream session details for a meeting. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/livestreams | write | realtime | Start livestreaming a meeting. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/participants | write | realtime | Add a participant. |
| PUT | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/participants/{id} | write | realtime | Replace a participant’s detail. |
| PATCH | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/participants/{id} | write | realtime | Edit a participant’s detail. |
| DELETE | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/participants/{id} | write | realtime | Delete a participant. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/participants/{id}/token | write | realtime | Refresh participant’s authentication token. |
| DELETE | client/v4/accounts/{id}/realtime/kit/{id}/meetings/{id}/participants/{id}/token | write | realtime | Revoke participant’s authentication token. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/presets | write | realtime | Create a preset. |
| PUT | client/v4/accounts/{id}/realtime/kit/{id}/presets/{id} | write | realtime | Replace a preset. |
| PATCH | client/v4/accounts/{id}/realtime/kit/{id}/presets/{id} | write | realtime | Update a preset. |
| DELETE | client/v4/accounts/{id}/realtime/kit/{id}/presets/{id} | write | realtime | Delete a preset. |
| GET | client/v4/accounts/{id}/realtime/kit/{id}/recordings | write | realtime | Fetch all recordings for an App. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/recordings | write | realtime | Start recording a meeting. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/recordings/track | write | realtime | Start recording participant audio tracks. |
| GET | client/v4/accounts/{id}/realtime/kit/{id}/recordings/{id} | write | realtime | Fetch details of a recording. |
| PUT | client/v4/accounts/{id}/realtime/kit/{id}/recordings/{id} | write | realtime | Pause/Resume/Stop recording. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/sessions/{id}/summary | write | realtime | Generate summary of Transcripts for the session. |
| POST | client/v4/accounts/{id}/realtime/kit/{id}/webhooks | write | realtime | Add a webhook. |
| PUT | client/v4/accounts/{id}/realtime/kit/{id}/webhooks/{id} | write | realtime | Replace a webhook. |
| PATCH | client/v4/accounts/{id}/realtime/kit/{id}/webhooks/{id} | write | realtime | Edit a webhook. |
| DELETE | client/v4/accounts/{id}/realtime/kit/{id}/webhooks/{id} | write | realtime | Delete a webhook. |
| GET | client/v4/accounts/{id}/receipts/{id}/pdf | read | receipts | Get Receipt PDF. |
| GET | `client/v4/accounts/{id}/registrar/**` | read | registrar | Every registrar read, account-level: domain search, extensions, registrations (8 endpoints). |
| POST | client/v4/accounts/{id}/registrar/domain-check | read | registrar | Check domain availability. |
| POST | client/v4/accounts/{id}/registrar/domain-transfer-check | read | registrar | Check domain transfer eligibility. |
| POST | client/v4/accounts/{id}/registrar/registrations | write | registrar | Create Registration. |
| PATCH | client/v4/accounts/{id}/registrar/registrations/{id} | write | registrar | Update Registration. |
| POST | client/v4/accounts/{id}/registrar/registrations/{id}/transfer-in | write | registrar | Initiate Transfer. |
| GET | `client/v4/accounts/{id}/registrar-sandbox/**` | read | registrar sandbox | Every registrar sandbox read, account-level: domain search, extensions, registrations (7 endpoints). |
| POST | client/v4/accounts/{id}/registrar-sandbox/domain-check | read | registrar sandbox | Check domain availability. |
| POST | client/v4/accounts/{id}/registrar-sandbox/registrations | write | registrar sandbox | Create Registration. |
| PATCH | client/v4/accounts/{id}/registrar-sandbox/registrations/{id} | write | registrar sandbox | Update Registration. |
| GET | `client/v4/accounts/{id}/reporting/**` | read | reporting | Every reporting read, account-level: industry, policies, reports (5 endpoints). |
| PATCH | client/v4/accounts/{id}/reporting/industry | write | reporting | Update an account industry. |
| POST | client/v4/accounts/{id}/request-tracer/trace | write | request tracer | Request Trace. |
| GET | `client/v4/accounts/{id}/resource-library/**` | read | resource library | Every resource library read, account-level: applications, categories (5 endpoints). |
| POST | client/v4/accounts/{id}/resource-library/applications | write | resource library | Create application. |
| POST | client/v4/accounts/{id}/resource-library/applications/lookup | write | resource library | Look up applications in a rule sentence. |
| PATCH | client/v4/accounts/{id}/resource-library/applications/{id} | write | resource library | Update application. |
| DELETE | client/v4/accounts/{id}/resource-library/applications/{id} | write | resource library | Delete application. |
| GET | client/v4/accounts/{id}/roles | read | roles | List Roles (deprecated). |
| GET | client/v4/accounts/{id}/roles/{id} | read | roles | Role Details (deprecated). |
| GET | `client/v4/accounts/{id}/rules/**` | read | rules | Every rules read, account-level: lists (5 endpoints). |
| POST | client/v4/accounts/{id}/rules/lists | write | rules | Create a list. |
| PUT | client/v4/accounts/{id}/rules/lists/{id} | write | rules | Update a list. |
| DELETE | client/v4/accounts/{id}/rules/lists/{id} | write | rules | Delete a list. |
| POST | client/v4/accounts/{id}/rules/lists/{id}/items | write | rules | Create list items. |
| PUT | client/v4/accounts/{id}/rules/lists/{id}/items | write | rules | Update all list items. |
| DELETE | client/v4/accounts/{id}/rules/lists/{id}/items | write | rules | Delete list items. |
| GET | `client/v4/accounts/{id}/rulesets/**` | read | rulesets | Every rulesets read, account-level: phases, versions (8 endpoints). |
| POST | client/v4/accounts/{id}/rulesets | write | rulesets | Create an account ruleset. |
| PUT | client/v4/accounts/{id}/rulesets/phases/{id}/entrypoint | write | rulesets | Update an account entry point ruleset. |
| PUT | client/v4/accounts/{id}/rulesets/{id} | write | rulesets | Update an account ruleset. |
| DELETE | client/v4/accounts/{id}/rulesets/{id} | write | rulesets | Delete an account ruleset. |
| POST | client/v4/accounts/{id}/rulesets/{id}/rules | write | rulesets | Create an account ruleset rule. |
| PATCH | client/v4/accounts/{id}/rulesets/{id}/rules/{id} | write | rulesets | Update an account ruleset rule. |
| DELETE | client/v4/accounts/{id}/rulesets/{id}/rules/{id} | write | rulesets | Delete an account ruleset rule. |
| DELETE | client/v4/accounts/{id}/rulesets/{id}/versions/{id} | write | rulesets | Delete an account ruleset version. |
| GET | `client/v4/zones/{id}/rulesets/**` | read | rulesets (zone) | Every rulesets read, zone-level: phases, versions (8 endpoints). |
| POST | client/v4/zones/{id}/rulesets | write | rulesets (zone) | Create a zone ruleset. |
| PUT | client/v4/zones/{id}/rulesets/phases/{id}/entrypoint | write | rulesets (zone) | Update a zone entry point ruleset. |
| PUT | client/v4/zones/{id}/rulesets/{id} | write | rulesets (zone) | Update a zone ruleset. |
| DELETE | client/v4/zones/{id}/rulesets/{id} | write | rulesets (zone) | Delete a zone ruleset. |
| POST | client/v4/zones/{id}/rulesets/{id}/rules | write | rulesets (zone) | Create a zone ruleset rule. |
| PATCH | client/v4/zones/{id}/rulesets/{id}/rules/{id} | write | rulesets (zone) | Update a zone ruleset rule. |
| DELETE | client/v4/zones/{id}/rulesets/{id}/rules/{id} | write | rulesets (zone) | Delete a zone ruleset rule. |
| DELETE | client/v4/zones/{id}/rulesets/{id}/versions/{id} | write | rulesets (zone) | Delete a zone ruleset version. |
| GET | `client/v4/accounts/{id}/rum/**` | read | rum | Every rum read, account-level: site info, v2 (6 endpoints). |
| POST | client/v4/accounts/{id}/rum/site_info | write | rum | Create a Web Analytics site. |
| PUT | client/v4/accounts/{id}/rum/site_info/{id} | write | rum | Update a Web Analytics site. |
| DELETE | client/v4/accounts/{id}/rum/site_info/{id} | write | rum | Delete a Web Analytics site. |
| POST | client/v4/accounts/{id}/rum/v2/{id}/rule | write | rum | Create a Web Analytics rule. |
| PUT | client/v4/accounts/{id}/rum/v2/{id}/rule/{id} | write | rum | Update a Web Analytics rule. |
| DELETE | client/v4/accounts/{id}/rum/v2/{id}/rule/{id} | write | rum | Delete a Web Analytics rule. |
| POST | client/v4/accounts/{id}/rum/v2/{id}/rules | write | rum | Update Web Analytics rules. |
| GET | `client/v4/zones/{id}/schema_validation/**` | read | schema validation (zone) | Every schema validation read, zone-level: schemas, settings (7 endpoints). |
| POST | client/v4/zones/{id}/schema_validation/schemas | write | schema validation (zone) | Upload a schema. |
| PATCH | client/v4/zones/{id}/schema_validation/schemas/{id} | write | schema validation (zone) | Set schema validation state. |
| DELETE | client/v4/zones/{id}/schema_validation/schemas/{id} | write | schema validation (zone) | Delete a schema. |
| PUT | client/v4/zones/{id}/schema_validation/settings | write | schema validation (zone) | Update global schema validation settings. |
| PATCH | client/v4/zones/{id}/schema_validation/settings | write | schema validation (zone) | Edit global schema validation settings. |
| PATCH | client/v4/zones/{id}/schema_validation/settings/operations | write | schema validation (zone) | Bulk edit per-operation schema validation settings. |
| PUT | client/v4/zones/{id}/schema_validation/settings/operations/{id} | write | schema validation (zone) | Update per-operation schema validation setting. |
| DELETE | client/v4/zones/{id}/schema_validation/settings/operations/{id} | write | schema validation (zone) | Delete per-operation schema validation setting. |
| GET | `client/v4/accounts/{id}/scim/**` | read | scim | Every scim read, account-level: v2 (9 endpoints). |
| POST | client/v4/accounts/{id}/scim/v2/Groups | write | scim | Create SCIM Group. |
| PUT | client/v4/accounts/{id}/scim/v2/Groups/{id} | write | scim | Replace SCIM Group. |
| PATCH | client/v4/accounts/{id}/scim/v2/Groups/{id} | write | scim | Patch SCIM Group. |
| DELETE | client/v4/accounts/{id}/scim/v2/Groups/{id} | write | scim | Delete SCIM Group. |
| POST | client/v4/accounts/{id}/scim/v2/Users | write | scim | Create SCIM User. |
| PUT | client/v4/accounts/{id}/scim/v2/Users/{id} | write | scim | Replace SCIM User. |
| PATCH | client/v4/accounts/{id}/scim/v2/Users/{id} | write | scim | Patch SCIM User. |
| DELETE | client/v4/accounts/{id}/scim/v2/Users/{id} | write | scim | Delete SCIM User. |
| GET | `client/v4/accounts/{id}/secondary_dns/**` | read | secondary dns | Every secondary dns read, account-level: acls, peers (4 endpoints; 2 that return credentials are excluded). |
| POST | client/v4/accounts/{id}/secondary_dns/acls | write | secondary dns | Create ACL. |
| PUT | client/v4/accounts/{id}/secondary_dns/acls/{id} | write | secondary dns | Update ACL. |
| DELETE | client/v4/accounts/{id}/secondary_dns/acls/{id} | write | secondary dns | Delete ACL. |
| POST | client/v4/accounts/{id}/secondary_dns/peers | write | secondary dns | Create Peer. |
| PUT | client/v4/accounts/{id}/secondary_dns/peers/{id} | write | secondary dns | Update Peer. |
| DELETE | client/v4/accounts/{id}/secondary_dns/peers/{id} | write | secondary dns | Delete Peer. |
| GET | client/v4/accounts/{id}/secondary_dns/tsigs | write | secondary dns | List TSIGs. |
| POST | client/v4/accounts/{id}/secondary_dns/tsigs | write | secondary dns | Create TSIG. |
| GET | client/v4/accounts/{id}/secondary_dns/tsigs/{id} | write | secondary dns | TSIG Details. |
| PUT | client/v4/accounts/{id}/secondary_dns/tsigs/{id} | write | secondary dns | Update TSIG. |
| DELETE | client/v4/accounts/{id}/secondary_dns/tsigs/{id} | write | secondary dns | Delete TSIG. |
| POST | client/v4/zones/{id}/secondary_dns/force_axfr | write | secondary dns (zone) | Force AXFR. |
| GET | client/v4/zones/{id}/secondary_dns/incoming | read | secondary dns (zone) | Secondary Zone Configuration Details. |
| POST | client/v4/zones/{id}/secondary_dns/incoming | write | secondary dns (zone) | Create Secondary Zone Configuration. |
| PUT | client/v4/zones/{id}/secondary_dns/incoming | write | secondary dns (zone) | Update Secondary Zone Configuration. |
| DELETE | client/v4/zones/{id}/secondary_dns/incoming | write | secondary dns (zone) | Delete Secondary Zone Configuration. |
| GET | client/v4/zones/{id}/secondary_dns/outgoing | read | secondary dns (zone) | Primary Zone Configuration Details. |
| POST | client/v4/zones/{id}/secondary_dns/outgoing | write | secondary dns (zone) | Create Primary Zone Configuration. |
| PUT | client/v4/zones/{id}/secondary_dns/outgoing | write | secondary dns (zone) | Update Primary Zone Configuration. |
| DELETE | client/v4/zones/{id}/secondary_dns/outgoing | write | secondary dns (zone) | Delete Primary Zone Configuration. |
| POST | client/v4/zones/{id}/secondary_dns/outgoing/disable | write | secondary dns (zone) | Disable Outgoing Zone Transfers. |
| POST | client/v4/zones/{id}/secondary_dns/outgoing/enable | write | secondary dns (zone) | Enable Outgoing Zone Transfers. |
| POST | client/v4/zones/{id}/secondary_dns/outgoing/force_notify | write | secondary dns (zone) | Force DNS NOTIFY. |
| GET | client/v4/zones/{id}/secondary_dns/outgoing/status | read | secondary dns (zone) | Get Outgoing Zone Transfer Status. |
| GET | `client/v4/accounts/{id}/secrets_store/**` | read | secrets store | Every secrets store read, account-level: quota, stores (5 endpoints). |
| POST | client/v4/accounts/{id}/secrets_store/stores | write | secrets store | Create a store. |
| DELETE | client/v4/accounts/{id}/secrets_store/stores/{id} | write | secrets store | Delete a store. |
| POST | client/v4/accounts/{id}/secrets_store/stores/{id}/secrets | write | secrets store | Create a secret. |
| DELETE | client/v4/accounts/{id}/secrets_store/stores/{id}/secrets | write | secrets store | Delete secrets. |
| PATCH | client/v4/accounts/{id}/secrets_store/stores/{id}/secrets/{id} | write | secrets store | Patch a secret. |
| DELETE | client/v4/accounts/{id}/secrets_store/stores/{id}/secrets/{id} | write | secrets store | Delete a secret. |
| POST | client/v4/accounts/{id}/secrets_store/stores/{id}/secrets/{id}/duplicate | write | secrets store | Duplicate Secret. |
| GET | `client/v4/accounts/{id}/security-center/**` | read | security center | Every security center read, account-level: insights, partners, state (13 endpoints). |
| POST | client/v4/accounts/{id}/security-center/insights/scans | write | security center | Start On-Demand Account Scan. |
| PATCH | client/v4/accounts/{id}/security-center/insights/{id}/classification | write | security center | Updates Security Center Insight Classification. |
| PUT | client/v4/accounts/{id}/security-center/insights/{id}/dismiss | write | security center | Archives Security Center Insight. |
| POST | client/v4/accounts/{id}/security-center/partners/{id}/settings | write | security center | Updates Partner Integration Settings. |
| PUT | client/v4/accounts/{id}/security-center/state | write | security center | Updates Account State. |
| GET | `client/v4/zones/{id}/security-center/**` | read | security center (zone) | Every security center read, zone-level: insights, partners, securitytxt (10 endpoints). |
| POST | client/v4/zones/{id}/security-center/insights/scans | write | security center (zone) | Start On-Demand Zone Scan. |
| PATCH | client/v4/zones/{id}/security-center/insights/{id}/classification | write | security center (zone) | Updates Zone Security Center Insight Classification. |
| PUT | client/v4/zones/{id}/security-center/insights/{id}/dismiss | write | security center (zone) | Archives Zone Security Center Insight. |
| PUT | client/v4/zones/{id}/security-center/securitytxt | write | security center (zone) | Updates security.txt. |
| DELETE | client/v4/zones/{id}/security-center/securitytxt | write | security center (zone) | Deletes security.txt. |
| GET | client/v4/accounts/{id}/settings/transformations | read | settings | List Image Resizing configurations for account. |
| GET | client/v4/accounts/{id}/settings/transformations/workers/{id} | read | settings | Get Image Transformations setting for a Worker. |
| PUT | client/v4/accounts/{id}/settings/transformations/workers/{id} | write | settings | Set Image Transformations setting for a Worker. |
| DELETE | client/v4/accounts/{id}/settings/transformations/workers/{id} | write | settings | Delete Image Transformations setting for a Worker. |
| GET | client/v4/accounts/{id}/settings/ut-billing | read | settings | Get Unique Transformations billing setting. |
| PATCH | client/v4/accounts/{id}/settings/ut-billing | write | settings | Change Unique Transformations billing setting. |
| GET | `client/v4/zones/{id}/settings/**` | read | settings (zone) | Every settings read, zone-level: aegis, auto origin tls kex, automatic platform optimization, binary ast, csam scanner third party, fonts, google tag gateway, h2 prioritization, image resizing, nel, and more (25 endpoints; 3 that return credentials are excluded). |
| PATCH | client/v4/zones/{id}/settings | write | settings (zone) | Edit multiple zone settings (deprecated). |
| PATCH | client/v4/zones/{id}/settings/aegis | write | settings (zone) | Change aegis setting. |
| DELETE | client/v4/zones/{id}/settings/aegis | write | settings (zone) | Delete aegis setting. |
| PATCH | client/v4/zones/{id}/settings/auto_origin_tls_kex | write | settings (zone) | Patch Auto-Origin TLS KEX enrollment status for the given zone. |
| PATCH | client/v4/zones/{id}/settings/automatic_platform_optimization | write | settings (zone) | Change Automatic Platform Optimization setting. |
| PATCH | client/v4/zones/{id}/settings/binary_ast | write | settings (zone) | Change Binary AST setting. |
| PATCH | client/v4/zones/{id}/settings/csam_scanner_third_party | write | settings (zone) | Update CSAM Scanner setting. |
| PATCH | client/v4/zones/{id}/settings/fonts | write | settings (zone) | Change Cloudflare Fonts setting. |
| PUT | client/v4/zones/{id}/settings/google-tag-gateway/config | write | settings (zone) | Update Google Tag Gateway configuration. |
| PATCH | client/v4/zones/{id}/settings/h2_prioritization | write | settings (zone) | Change HTTP/2 Prioritization setting. |
| PATCH | client/v4/zones/{id}/settings/image_resizing | write | settings (zone) | Change Image Transformations setting. |
| PATCH | client/v4/zones/{id}/settings/nel | write | settings (zone) | Edit NEL setting. |
| PUT | client/v4/zones/{id}/settings/ohttp-gateway | write | settings (zone) | Enable OHTTP Gateway. |
| DELETE | client/v4/zones/{id}/settings/ohttp-gateway | write | settings (zone) | Disable OHTTP Gateway. |
| PATCH | client/v4/zones/{id}/settings/origin_h2_max_streams | write | settings (zone) | Change Origin H2 Max Streams Setting. |
| PATCH | client/v4/zones/{id}/settings/origin_max_http_version | write | settings (zone) | Change Origin Max HTTP Version Setting. |
| PUT | client/v4/zones/{id}/settings/origin_tls_compliance_modes | write | settings (zone) | Replace Origin TLS Compliance Modes setting. |
| PATCH | client/v4/zones/{id}/settings/origin_tls_compliance_modes | write | settings (zone) | Change Origin TLS Compliance Modes setting. |
| DELETE | client/v4/zones/{id}/settings/origin_tls_compliance_modes | write | settings (zone) | Delete Origin TLS Compliance Modes setting. |
| PATCH | client/v4/zones/{id}/settings/rum | write | settings (zone) | Toggle RUM on/off for a zone. |
| PATCH | client/v4/zones/{id}/settings/speed_brain | write | settings (zone) | Change Cloudflare Speed Brain setting. |
| PATCH | client/v4/zones/{id}/settings/ssl_automatic_mode | write | settings (zone) | Patch Automatic SSL/TLS Enrollment status for given zone. |
| PATCH | client/v4/zones/{id}/settings/transformations_allowed_origins | write | settings (zone) | Change Image Transformations Allowed Origins setting. |
| PATCH | client/v4/zones/{id}/settings/transformations_c2pa | write | settings (zone) | Change Image Transformations C2PA setting. |
| PATCH | client/v4/zones/{id}/settings/transformations_config | write | settings (zone) | Change Transformations configuration. |
| GET | client/v4/zones/{id}/settings/zaraz/config | write | settings (zone) | Get Zaraz configuration. |
| PUT | client/v4/zones/{id}/settings/zaraz/config | write | settings (zone) | Update Zaraz configuration. |
| GET | client/v4/zones/{id}/settings/zaraz/export | write | settings (zone) | Export Zaraz configuration. |
| PUT | client/v4/zones/{id}/settings/zaraz/history | write | settings (zone) | Restore Zaraz historical configuration by ID. |
| GET | client/v4/zones/{id}/settings/zaraz/history/configs | write | settings (zone) | Get Zaraz historical configurations by ID(s). |
| POST | client/v4/zones/{id}/settings/zaraz/publish | write | settings (zone) | Publish Zaraz preview configuration. |
| PUT | client/v4/zones/{id}/settings/zaraz/workflow | write | settings (zone) | Update Zaraz workflow. |
| PATCH | client/v4/zones/{id}/settings/{id} | write | settings (zone) | Edit zone setting. |
| GET | `client/v4/accounts/{id}/shares/**` | read | shares | Every shares read, account-level: excluded recipients, recipients, resources (8 endpoints). |
| POST | client/v4/accounts/{id}/shares | write | shares | Trigger a share creation. |
| PUT | client/v4/accounts/{id}/shares/{id} | write | shares | Trigger a share update. |
| DELETE | client/v4/accounts/{id}/shares/{id} | write | shares | Trigger a share deletion. |
| POST | client/v4/accounts/{id}/shares/{id}/excluded-recipients | write | shares | Trigger an account exclusion from a share. |
| PUT | client/v4/accounts/{id}/shares/{id}/excluded-recipients | write | shares | Trigger excluded-account reconciliation on a share. |
| DELETE | client/v4/accounts/{id}/shares/{id}/excluded-recipients/{id} | write | shares | Trigger an account un-exclusion from a share. |
| POST | client/v4/accounts/{id}/shares/{id}/recipients | write | shares | Trigger a recipient addition to a share. |
| PUT | client/v4/accounts/{id}/shares/{id}/recipients | write | shares | Trigger recipient reconciliation on a share. |
| DELETE | client/v4/accounts/{id}/shares/{id}/recipients/{id} | write | shares | Trigger a recipient removal from a share. |
| POST | client/v4/accounts/{id}/shares/{id}/resources | write | shares | Trigger a resource addition to a share. |
| PUT | client/v4/accounts/{id}/shares/{id}/resources/{id} | write | shares | Trigger a resource metadata update in a share. |
| DELETE | client/v4/accounts/{id}/shares/{id}/resources/{id} | write | shares | Trigger a resource deletion from a share. |
| GET | client/v4/accounts/{id}/slurper/jobs | read | slurper | List jobs. |
| POST | client/v4/accounts/{id}/slurper/jobs | write | slurper | Create a job. |
| PUT | client/v4/accounts/{id}/slurper/jobs/abortAll | write | slurper | Abort all jobs. |
| GET | client/v4/accounts/{id}/slurper/jobs/{id} | read | slurper | Get job details. |
| DELETE | client/v4/accounts/{id}/slurper/jobs/{id} | write | slurper | Delete a job. |
| PUT | client/v4/accounts/{id}/slurper/jobs/{id}/abort | write | slurper | Abort a job. |
| GET | client/v4/accounts/{id}/slurper/jobs/{id}/logs | read | slurper | Get job logs. |
| PUT | client/v4/accounts/{id}/slurper/jobs/{id}/pause | write | slurper | Pause a job. |
| GET | client/v4/accounts/{id}/slurper/jobs/{id}/progress | read | slurper | Get job progress. |
| PUT | client/v4/accounts/{id}/slurper/jobs/{id}/resume | write | slurper | Resume a job. |
| PUT | client/v4/accounts/{id}/slurper/source/connectivity-precheck | write | slurper | Check source connectivity. |
| PUT | client/v4/accounts/{id}/slurper/target/connectivity-precheck | write | slurper | Check target connectivity. |
| GET | client/v4/zones/{id}/smart_shield | read | smart shield (zone) | Get Smart Shield Settings. |
| PATCH | client/v4/zones/{id}/smart_shield | write | smart shield (zone) | Patch Smart Shield Settings. |
| GET | client/v4/zones/{id}/smart_shield/cache_reserve_clear | read | smart shield (zone) | Get Cache Reserve Clear. |
| POST | client/v4/zones/{id}/smart_shield/cache_reserve_clear | write | smart shield (zone) | Start Cache Reserve Clear. |
| GET | client/v4/zones/{id}/smart_shield/healthchecks | read | smart shield (zone) | List Health Checks. |
| POST | client/v4/zones/{id}/smart_shield/healthchecks | write | smart shield (zone) | Create Health Check. |
| GET | client/v4/zones/{id}/smart_shield/healthchecks/{id} | read | smart shield (zone) | Health Check Details. |
| PUT | client/v4/zones/{id}/smart_shield/healthchecks/{id} | write | smart shield (zone) | Update Health Check. |
| PATCH | client/v4/zones/{id}/smart_shield/healthchecks/{id} | write | smart shield (zone) | Patch Health Check. |
| DELETE | client/v4/zones/{id}/smart_shield/healthchecks/{id} | write | smart shield (zone) | Delete Health Check. |
| GET | client/v4/zones/{id}/snippets | read | snippets (zone) | List zone snippets. |
| GET | client/v4/zones/{id}/snippets/snippet_rules | read | snippets (zone) | List zone snippet rules. |
| PUT | client/v4/zones/{id}/snippets/snippet_rules | write | snippets (zone) | Update zone snippet rules. |
| DELETE | client/v4/zones/{id}/snippets/snippet_rules | write | snippets (zone) | Delete zone snippet rules. |
| GET | client/v4/zones/{id}/snippets/{id} | read | snippets (zone) | Get a zone snippet. |
| PUT | client/v4/zones/{id}/snippets/{id} | write | snippets (zone) | Update a zone snippet. |
| DELETE | client/v4/zones/{id}/snippets/{id} | write | snippets (zone) | Delete a zone snippet. |
| GET | client/v4/zones/{id}/snippets/{id}/content | read | snippets (zone) | Get a zone snippet content. |
| GET | `client/v4/zones/{id}/spectrum/**` | read | spectrum (zone) | Every spectrum read, zone-level: analytics, apps, protocols (6 endpoints). |
| POST | client/v4/zones/{id}/spectrum/apps | write | spectrum (zone) | Create Spectrum application using a name for the origin. |
| PUT | client/v4/zones/{id}/spectrum/apps/{id} | write | spectrum (zone) | Update Spectrum application configuration using a name for the origin. |
| DELETE | client/v4/zones/{id}/spectrum/apps/{id} | write | spectrum (zone) | Delete Spectrum application. |
| GET | `client/v4/zones/{id}/speed_api/**` | read | speed api (zone) | Every speed api read, zone-level: availabilities, pages, schedule (6 endpoints). |
| POST | client/v4/zones/{id}/speed_api/pages/{id}/tests | write | speed api (zone) | Start page test. |
| DELETE | client/v4/zones/{id}/speed_api/pages/{id}/tests | write | speed api (zone) | Delete all page tests. |
| POST | client/v4/zones/{id}/speed_api/schedule/{id} | write | speed api (zone) | Create scheduled page test. |
| DELETE | client/v4/zones/{id}/speed_api/schedule/{id} | write | speed api (zone) | Delete scheduled page test. |
| GET | `client/v4/zones/{id}/ssl/**` | read | ssl (zone) | Every ssl read, zone-level: certificate packs, recommendation, universal, verification (6 endpoints). |
| POST | client/v4/zones/{id}/ssl/analyze | write | ssl (zone) | Analyze Certificate. |
| POST | client/v4/zones/{id}/ssl/certificate_packs/order | write | ssl (zone) | Order Advanced Certificate Manager Certificate Pack. |
| PATCH | client/v4/zones/{id}/ssl/certificate_packs/{id} | write | ssl (zone) | Restart Validation or Update Advanced Certificate Manager Certificate Pack. |
| DELETE | client/v4/zones/{id}/ssl/certificate_packs/{id} | write | ssl (zone) | Delete Advanced Certificate Manager Certificate Pack. |
| PATCH | client/v4/zones/{id}/ssl/universal/settings | write | ssl (zone) | Edit Universal SSL Settings. |
| PATCH | client/v4/zones/{id}/ssl/verification/{id} | write | ssl (zone) | Update SSL Certificate Pack Validation Method. |
| GET | client/v4/accounts/{id}/sso_connectors | read | sso connectors | Get all SSO connectors. |
| POST | client/v4/accounts/{id}/sso_connectors | write | sso connectors | Initialize new SSO connector. |
| GET | client/v4/accounts/{id}/sso_connectors/{id} | read | sso connectors | Get single SSO connector. |
| PATCH | client/v4/accounts/{id}/sso_connectors/{id} | write | sso connectors | Update SSO connector state. |
| DELETE | client/v4/accounts/{id}/sso_connectors/{id} | write | sso connectors | Delete SSO connector. |
| POST | client/v4/accounts/{id}/sso_connectors/{id}/begin_verification | write | sso connectors | Begin SSO connector verification. |
| GET | `client/v4/accounts/{id}/storage/**` | read | storage | Every storage read, account-level: kv (5 endpoints). |
| POST | client/v4/accounts/{id}/storage/kv/namespaces | write | storage | Create a namespace. |
| PUT | client/v4/accounts/{id}/storage/kv/namespaces/{id} | write | storage | Rename a namespace. |
| DELETE | client/v4/accounts/{id}/storage/kv/namespaces/{id} | write | storage | Delete a namespace. |
| PUT | client/v4/accounts/{id}/storage/kv/namespaces/{id}/bulk | write | storage | Write multiple key-value pairs. |
| DELETE | client/v4/accounts/{id}/storage/kv/namespaces/{id}/bulk | write | storage | Delete multiple key-value pairs (deprecated). |
| POST | client/v4/accounts/{id}/storage/kv/namespaces/{id}/bulk/delete | write | storage | Delete multiple key-value pairs. |
| POST | client/v4/accounts/{id}/storage/kv/namespaces/{id}/bulk/get | read | storage | Get multiple key-value pairs. |
| PUT | client/v4/accounts/{id}/storage/kv/namespaces/{id}/values/{id} | write | storage | Write a key-value pair with optional metadata. |
| DELETE | client/v4/accounts/{id}/storage/kv/namespaces/{id}/values/{id} | write | storage | Delete a key-value pair. |
| GET | `client/v4/accounts/{id}/stream/**` | read | stream | Every stream read, account-level: keys, live inputs, storage usage, usage, watermarks, audio, captions, downloads, embed (14 endpoints; 3 that return credentials are excluded). |
| POST | client/v4/accounts/{id}/stream | write | stream | Initiate video uploads using TUS. |
| POST | client/v4/accounts/{id}/stream/clip | write | stream | Clip videos given a start and end time. |
| POST | client/v4/accounts/{id}/stream/copy | write | stream | Upload videos from a URL. |
| POST | client/v4/accounts/{id}/stream/direct_upload | write | stream | Upload videos via direct upload URLs. |
| POST | client/v4/accounts/{id}/stream/keys | write | stream | Create signing keys. |
| DELETE | client/v4/accounts/{id}/stream/keys/{id} | write | stream | Delete signing keys. |
| POST | client/v4/accounts/{id}/stream/live_inputs | write | stream | Create a live input. |
| GET | client/v4/accounts/{id}/stream/live_inputs/{id} | write | stream | Retrieve a live input. |
| PUT | client/v4/accounts/{id}/stream/live_inputs/{id} | write | stream | Update a live input. |
| DELETE | client/v4/accounts/{id}/stream/live_inputs/{id} | write | stream | Delete a live input. |
| POST | client/v4/accounts/{id}/stream/live_inputs/{id}/disable | write | stream | Disable a live input. |
| POST | client/v4/accounts/{id}/stream/live_inputs/{id}/enable | write | stream | Enable a live input. |
| GET | client/v4/accounts/{id}/stream/live_inputs/{id}/outputs | write | stream | List all outputs associated with a specified live input. |
| POST | client/v4/accounts/{id}/stream/live_inputs/{id}/outputs | write | stream | Create a new output, connected to a live input. |
| PUT | client/v4/accounts/{id}/stream/live_inputs/{id}/outputs/{id} | write | stream | Update an output. |
| DELETE | client/v4/accounts/{id}/stream/live_inputs/{id}/outputs/{id} | write | stream | Delete an output. |
| POST | client/v4/accounts/{id}/stream/live_inputs/{id}/rotate_keys | write | stream | Rotate keys for a live input. |
| POST | client/v4/accounts/{id}/stream/watermarks | write | stream | Create watermark profiles via basic upload. |
| DELETE | client/v4/accounts/{id}/stream/watermarks/{id} | write | stream | Delete watermark profiles. |
| GET | client/v4/accounts/{id}/stream/webhook | write | stream | View webhook. |
| PUT | client/v4/accounts/{id}/stream/webhook | write | stream | Create VOD webhooks. |
| DELETE | client/v4/accounts/{id}/stream/webhook | write | stream | Delete webhooks. |
| POST | client/v4/accounts/{id}/stream/{id} | write | stream | Edit video details. |
| DELETE | client/v4/accounts/{id}/stream/{id} | write | stream | Delete video. |
| POST | client/v4/accounts/{id}/stream/{id}/audio/copy | write | stream | Add audio tracks to a video. |
| PATCH | client/v4/accounts/{id}/stream/{id}/audio/{id} | write | stream | Edit additional audio tracks on a video. |
| DELETE | client/v4/accounts/{id}/stream/{id}/audio/{id} | write | stream | Delete additional audio tracks on a video. |
| PUT | client/v4/accounts/{id}/stream/{id}/captions/{id} | write | stream | Upload captions or subtitles. |
| DELETE | client/v4/accounts/{id}/stream/{id}/captions/{id} | write | stream | Delete captions or subtitles. |
| POST | client/v4/accounts/{id}/stream/{id}/captions/{id}/generate | write | stream | Generate captions or subtitles for a provided language via AI. |
| POST | client/v4/accounts/{id}/stream/{id}/downloads | write | stream | Create downloads (deprecated). |
| DELETE | client/v4/accounts/{id}/stream/{id}/downloads | write | stream | Delete downloads (deprecated). |
| POST | client/v4/accounts/{id}/stream/{id}/downloads/{id} | write | stream | Create download. |
| DELETE | client/v4/accounts/{id}/stream/{id}/downloads/{id} | write | stream | Delete download. |
| POST | client/v4/accounts/{id}/stream/{id}/token | write | stream | Create signed URL tokens for videos. |
| GET | client/v4/zones/{id}/stream/usage | read | stream (zone) | Get zone Stream usage (deprecated). |
| GET | client/v4/zones/{id}/subscription | read | subscription (zone) | Zone Subscription Details. |
| POST | client/v4/zones/{id}/subscription | write | subscription (zone) | Create Zone Subscription. |
| PUT | client/v4/zones/{id}/subscription | write | subscription (zone) | Update Zone Subscription. |
| DELETE | client/v4/zones/{id}/subscription | write | subscription (zone) | Delete Zone Subscription. |
| GET | client/v4/accounts/{id}/subscriptions | read | subscriptions | List Subscriptions. |
| POST | client/v4/accounts/{id}/subscriptions | write | subscriptions | Create Subscription. |
| POST | client/v4/accounts/{id}/subscriptions/cancel-downgrade | write | subscriptions | Cancel Delayed Downgrade. |
| GET | client/v4/accounts/{id}/subscriptions/{id} | read | subscriptions | Get Subscription. |
| PUT | client/v4/accounts/{id}/subscriptions/{id} | write | subscriptions | Update Subscription. |
| DELETE | client/v4/accounts/{id}/subscriptions/{id} | write | subscriptions | Delete Subscription. |
| POST | client/v4/accounts/{id}/subscriptions/{id}/action/append | write | subscriptions | Append Subscription Action. |
| GET | client/v4/accounts/{id}/subscriptions/{id}/cancel-reason | read | subscriptions | Get Cancel Reason. |
| POST | client/v4/accounts/{id}/subscriptions/{id}/cancel-reason | write | subscriptions | Create Cancel Reason. |
| GET | client/v4/zones/{id}/subscriptions | read | subscriptions (zone) | List Subscriptions. |
| POST | client/v4/zones/{id}/subscriptions | write | subscriptions (zone) | Create Zone Subscription. |
| PUT | client/v4/zones/{id}/subscriptions | write | subscriptions (zone) | Update Zone Subscription. |
| DELETE | client/v4/zones/{id}/subscriptions | write | subscriptions (zone) | Delete Zone Subscription. |
| GET | `client/v4/accounts/{id}/tags/**` | read | tags | Every tags read, account-level: keys, resources, summary, values (5 endpoints). |
| PUT | client/v4/accounts/{id}/tags | write | tags | Set tags for an account-level resource. |
| DELETE | client/v4/accounts/{id}/tags | write | tags | Delete tags from an account-level resource. |
| GET | client/v4/zones/{id}/tags | read | tags (zone) | Get tags for a zone-level resource. |
| PUT | client/v4/zones/{id}/tags | write | tags (zone) | Set tags for a zone-level resource. |
| DELETE | client/v4/zones/{id}/tags | write | tags (zone) | Delete tags from a zone-level resource. |
| GET | `client/v4/accounts/{id}/teamnet/**` | read | teamnet | Every teamnet read, account-level: routes, virtual networks (5 endpoints). |
| POST | client/v4/accounts/{id}/teamnet/routes | write | teamnet | Create a tunnel route. |
| POST | client/v4/accounts/{id}/teamnet/routes/network/{id} | write | teamnet | Create a tunnel route (CIDR Endpoint) (deprecated). |
| PATCH | client/v4/accounts/{id}/teamnet/routes/network/{id} | write | teamnet | Update a tunnel route (CIDR Endpoint) (deprecated). |
| DELETE | client/v4/accounts/{id}/teamnet/routes/network/{id} | write | teamnet | Delete a tunnel route (CIDR Endpoint) (deprecated). |
| PATCH | client/v4/accounts/{id}/teamnet/routes/{id} | write | teamnet | Update a tunnel route. |
| DELETE | client/v4/accounts/{id}/teamnet/routes/{id} | write | teamnet | Delete a tunnel route. |
| POST | client/v4/accounts/{id}/teamnet/virtual_networks | write | teamnet | Create a virtual network. |
| PATCH | client/v4/accounts/{id}/teamnet/virtual_networks/{id} | write | teamnet | Update a virtual network. |
| DELETE | client/v4/accounts/{id}/teamnet/virtual_networks/{id} | write | teamnet | Delete a virtual network. |
| GET | client/v4/tenants/{id}/accounts | read | tenants | List tenant accounts. |
| GET | client/v4/tenants/{id}/custom_ns | read | tenants | List Tenant Custom Nameservers. |
| POST | client/v4/tenants/{id}/custom_ns | write | tenants | Add Tenant Custom Nameserver. |
| DELETE | client/v4/tenants/{id}/custom_ns/{id} | write | tenants | Delete Tenant Custom Nameserver. |
| GET | client/v4/zones/{id}/token_validation/config | read | token validation (zone) | List token validation configurations. |
| POST | client/v4/zones/{id}/token_validation/config | write | token validation (zone) | Create a token validation configuration. |
| GET | client/v4/zones/{id}/token_validation/config/{id} | read | token validation (zone) | Get a token validation configuration. |
| PATCH | client/v4/zones/{id}/token_validation/config/{id} | write | token validation (zone) | Edit a token validation configuration. |
| DELETE | client/v4/zones/{id}/token_validation/config/{id} | write | token validation (zone) | Delete a token validation configuration. |
| PUT | client/v4/zones/{id}/token_validation/config/{id}/credentials | write | token validation (zone) | Replace token validation credentials. |
| PATCH | client/v4/zones/{id}/token_validation/config/{id}/credentials | write | token validation (zone) | Edit token validation credentials. |
| GET | client/v4/zones/{id}/token_validation/rules | read | token validation (zone) | List token validation rules. |
| POST | client/v4/zones/{id}/token_validation/rules | write | token validation (zone) | Create a token validation rule. |
| POST | client/v4/zones/{id}/token_validation/rules/bulk | write | token validation (zone) | Create token validation rules. |
| PATCH | client/v4/zones/{id}/token_validation/rules/bulk | write | token validation (zone) | Edit token validation rules. |
| POST | client/v4/zones/{id}/token_validation/rules/preview | write | token validation (zone) | Preview a token validation rule. |
| GET | client/v4/zones/{id}/token_validation/rules/{id} | read | token validation (zone) | Get a token validation rule. |
| PATCH | client/v4/zones/{id}/token_validation/rules/{id} | write | token validation (zone) | Edit a token validation rule. |
| DELETE | client/v4/zones/{id}/token_validation/rules/{id} | write | token validation (zone) | Delete a token validation rule. |
| GET | client/v4/accounts/{id}/tokens | read | tokens | List Tokens. |
| POST | client/v4/accounts/{id}/tokens | write | tokens | Create Token. |
| GET | client/v4/accounts/{id}/tokens/permission_groups | read | tokens | List Permission Groups. |
| GET | client/v4/accounts/{id}/tokens/verify | read | tokens | Verify Token. |
| GET | client/v4/accounts/{id}/tokens/{id} | read | tokens | Token Details. |
| PUT | client/v4/accounts/{id}/tokens/{id} | write | tokens | Update Token. |
| DELETE | client/v4/accounts/{id}/tokens/{id} | write | tokens | Delete Token. |
| PUT | client/v4/accounts/{id}/tokens/{id}/value | write | tokens | Roll Token. |
| GET | client/v4/accounts/{id}/triggers/{id} | read | triggers | Get script triggers. |
| PUT | client/v4/accounts/{id}/triggers/{id} | write | triggers | Replace script triggers. |
| PATCH | client/v4/accounts/{id}/triggers/{id} | write | triggers | Add script triggers. |
| DELETE | client/v4/accounts/{id}/triggers/{id} | write | triggers | Delete script triggers. |
| GET | client/v4/accounts/{id}/tunnels | read | tunnels | List All Tunnels. |
| GET | client/v4/accounts/{id}/tunnels/{id}/hostnames | read | tunnels | List tunnel hostnames. |
| POST | client/v4/accounts/{id}/tunnels/{id}/hostnames | write | tunnels | Create a tunnel hostname. |
| GET | client/v4/accounts/{id}/tunnels/{id}/hostnames/{id} | read | tunnels | Get a tunnel hostname. |
| PATCH | client/v4/accounts/{id}/tunnels/{id}/hostnames/{id} | write | tunnels | Update a tunnel hostname. |
| DELETE | client/v4/accounts/{id}/tunnels/{id}/hostnames/{id} | write | tunnels | Delete a tunnel hostname. |
| GET | client/v4/zones/{id}/url_normalization | read | url normalization (zone) | Get URL Normalization settings. |
| PUT | client/v4/zones/{id}/url_normalization | write | url normalization (zone) | Update URL Normalization settings. |
| DELETE | client/v4/zones/{id}/url_normalization | write | url normalization (zone) | Delete URL Normalization settings. |
| GET | `client/v4/accounts/{id}/urlscanner/**` | read | urlscanner | Every urlscanner read, account-level: response, scan, v2 (11 endpoints). |
| POST | client/v4/accounts/{id}/urlscanner/scan | write | urlscanner | Create URL Scan (deprecated). |
| POST | client/v4/accounts/{id}/urlscanner/v2/bulk | write | urlscanner | Bulk create URL Scans. |
| POST | client/v4/accounts/{id}/urlscanner/v2/scan | write | urlscanner | Create URL Scan. |
| GET | `client/v4/user/**` | read | user | Every user read: analytics, argo, audit logs, billing, communication preferences, firewall, invites, load balancers, load balancing analytics, memberships, and more (32 endpoints). |
| PATCH | client/v4/user | write | user | Edit User. |
| PUT | client/v4/user/communication_preferences | write | user | Update communication preferences. |
| POST | client/v4/user/firewall/access_rules/rules | write | user | Create an IP Access rule. |
| PATCH | client/v4/user/firewall/access_rules/rules/{id} | write | user | Update an IP Access rule. |
| DELETE | client/v4/user/firewall/access_rules/rules/{id} | write | user | Delete an IP Access rule. |
| PATCH | client/v4/user/invites/{id} | write | user | Respond to Invitation. |
| POST | client/v4/user/load_balancers/monitors | write | user | Create Monitor. |
| PUT | client/v4/user/load_balancers/monitors/{id} | write | user | Update Monitor. |
| PATCH | client/v4/user/load_balancers/monitors/{id} | write | user | Patch Monitor. |
| DELETE | client/v4/user/load_balancers/monitors/{id} | write | user | Delete Monitor. |
| POST | client/v4/user/load_balancers/monitors/{id}/preview | write | user | Preview Monitor. |
| POST | client/v4/user/load_balancers/pools | write | user | Create Pool. |
| PATCH | client/v4/user/load_balancers/pools | write | user | Patch Pools. |
| PUT | client/v4/user/load_balancers/pools/{id} | write | user | Update Pool. |
| PATCH | client/v4/user/load_balancers/pools/{id} | write | user | Patch Pool. |
| DELETE | client/v4/user/load_balancers/pools/{id} | write | user | Delete Pool. |
| POST | client/v4/user/load_balancers/pools/{id}/preview | write | user | Preview Pool. |
| DELETE | client/v4/user/organizations/{id} | write | user | Leave Organization (deprecated). |
| POST | client/v4/user/subscriptions | write | user | Create User Subscription. |
| PUT | client/v4/user/subscriptions/{id} | write | user | Update User Subscription. |
| DELETE | client/v4/user/subscriptions/{id} | write | user | Delete User Subscription. |
| POST | client/v4/user/tokens | write | user | Create Token. |
| PUT | client/v4/user/tokens/{id} | write | user | Update Token. |
| DELETE | client/v4/user/tokens/{id} | write | user | Delete Token. |
| PUT | client/v4/user/tokens/{id}/value | write | user | Roll Token. |
| GET | `client/v4/accounts/{id}/vectorize/**` | read | vectorize | Every vectorize read, account-level: indexes, v2 (7 endpoints). |
| POST | client/v4/accounts/{id}/vectorize/indexes | write | vectorize | Create Vectorize Index (deprecated). |
| PUT | client/v4/accounts/{id}/vectorize/indexes/{id} | write | vectorize | Update Vectorize Index (deprecated). |
| DELETE | client/v4/accounts/{id}/vectorize/indexes/{id} | write | vectorize | Delete Vectorize Index (deprecated). |
| POST | client/v4/accounts/{id}/vectorize/indexes/{id}/delete-by-ids | write | vectorize | Delete Vectors By Identifier (deprecated). |
| POST | client/v4/accounts/{id}/vectorize/indexes/{id}/get-by-ids | read | vectorize | Get Vectors By Identifier (deprecated). |
| POST | client/v4/accounts/{id}/vectorize/indexes/{id}/insert | write | vectorize | Insert Vectors (deprecated). |
| POST | client/v4/accounts/{id}/vectorize/indexes/{id}/query | read | vectorize | Query Vectors (deprecated). |
| POST | client/v4/accounts/{id}/vectorize/indexes/{id}/upsert | write | vectorize | Upsert Vectors (deprecated). |
| POST | client/v4/accounts/{id}/vectorize/v2/indexes | write | vectorize | Create Vectorize Index. |
| DELETE | client/v4/accounts/{id}/vectorize/v2/indexes/{id} | write | vectorize | Delete Vectorize Index. |
| POST | client/v4/accounts/{id}/vectorize/v2/indexes/{id}/delete_by_ids | write | vectorize | Delete Vectors By Identifier. |
| POST | client/v4/accounts/{id}/vectorize/v2/indexes/{id}/get_by_ids | read | vectorize | Get Vectors By Identifier. |
| POST | client/v4/accounts/{id}/vectorize/v2/indexes/{id}/insert | write | vectorize | Insert Vectors. |
| POST | client/v4/accounts/{id}/vectorize/v2/indexes/{id}/metadata_index/create | write | vectorize | Create Metadata Index. |
| POST | client/v4/accounts/{id}/vectorize/v2/indexes/{id}/metadata_index/delete | write | vectorize | Delete Metadata Index. |
| POST | client/v4/accounts/{id}/vectorize/v2/indexes/{id}/query | read | vectorize | Query Vectors. |
| POST | client/v4/accounts/{id}/vectorize/v2/indexes/{id}/upsert | write | vectorize | Upsert Vectors. |
| GET | `client/v4/accounts/{id}/vuln_scanner/**` | read | vuln scanner | Every vuln scanner read, account-level: credential sets, scans, target environments (8 endpoints). |
| POST | client/v4/accounts/{id}/vuln_scanner/credential_sets | write | vuln scanner | Create credential set. |
| PUT | client/v4/accounts/{id}/vuln_scanner/credential_sets/{id} | write | vuln scanner | Update credential set. |
| PATCH | client/v4/accounts/{id}/vuln_scanner/credential_sets/{id} | write | vuln scanner | Edit credential set. |
| DELETE | client/v4/accounts/{id}/vuln_scanner/credential_sets/{id} | write | vuln scanner | Delete credential set. |
| POST | client/v4/accounts/{id}/vuln_scanner/credential_sets/{id}/credentials | write | vuln scanner | Create credential. |
| PUT | client/v4/accounts/{id}/vuln_scanner/credential_sets/{id}/credentials/{id} | write | vuln scanner | Update credential. |
| PATCH | client/v4/accounts/{id}/vuln_scanner/credential_sets/{id}/credentials/{id} | write | vuln scanner | Edit credential. |
| DELETE | client/v4/accounts/{id}/vuln_scanner/credential_sets/{id}/credentials/{id} | write | vuln scanner | Delete credential. |
| POST | client/v4/accounts/{id}/vuln_scanner/scans | write | vuln scanner | Create scan. |
| DELETE | client/v4/accounts/{id}/vuln_scanner/scans/{id} | write | vuln scanner | Delete scan. |
| POST | client/v4/accounts/{id}/vuln_scanner/target_environments | write | vuln scanner | Create target environment. |
| PUT | client/v4/accounts/{id}/vuln_scanner/target_environments/{id} | write | vuln scanner | Update target environment. |
| PATCH | client/v4/accounts/{id}/vuln_scanner/target_environments/{id} | write | vuln scanner | Edit target environment. |
| DELETE | client/v4/accounts/{id}/vuln_scanner/target_environments/{id} | write | vuln scanner | Delete target environment. |
| GET | client/v4/accounts/{id}/waiting_rooms | read | waiting rooms | List waiting rooms for account. |
| GET | `client/v4/zones/{id}/waiting_rooms/**` | read | waiting rooms (zone) | Every waiting rooms read, zone-level: settings, events, rules, status (8 endpoints). |
| POST | client/v4/zones/{id}/waiting_rooms | write | waiting rooms (zone) | Create waiting room. |
| POST | client/v4/zones/{id}/waiting_rooms/preview | write | waiting rooms (zone) | Create a custom waiting room page preview. |
| PUT | client/v4/zones/{id}/waiting_rooms/settings | write | waiting rooms (zone) | Update zone-level Waiting Room settings. |
| PATCH | client/v4/zones/{id}/waiting_rooms/settings | write | waiting rooms (zone) | Patch zone-level Waiting Room settings. |
| PUT | client/v4/zones/{id}/waiting_rooms/{id} | write | waiting rooms (zone) | Update waiting room. |
| PATCH | client/v4/zones/{id}/waiting_rooms/{id} | write | waiting rooms (zone) | Patch waiting room. |
| DELETE | client/v4/zones/{id}/waiting_rooms/{id} | write | waiting rooms (zone) | Delete waiting room. |
| POST | client/v4/zones/{id}/waiting_rooms/{id}/events | write | waiting rooms (zone) | Create event. |
| PUT | client/v4/zones/{id}/waiting_rooms/{id}/events/{id} | write | waiting rooms (zone) | Update event. |
| PATCH | client/v4/zones/{id}/waiting_rooms/{id}/events/{id} | write | waiting rooms (zone) | Patch event. |
| DELETE | client/v4/zones/{id}/waiting_rooms/{id}/events/{id} | write | waiting rooms (zone) | Delete event. |
| POST | client/v4/zones/{id}/waiting_rooms/{id}/rules | write | waiting rooms (zone) | Create Waiting Room Rule. |
| PUT | client/v4/zones/{id}/waiting_rooms/{id}/rules | write | waiting rooms (zone) | Replace Waiting Room Rules. |
| PATCH | client/v4/zones/{id}/waiting_rooms/{id}/rules/{id} | write | waiting rooms (zone) | Patch Waiting Room Rule. |
| DELETE | client/v4/zones/{id}/waiting_rooms/{id}/rules/{id} | write | waiting rooms (zone) | Delete Waiting Room Rule. |
| GET | `client/v4/accounts/{id}/warp_connector/**` | read | warp connector | Every warp connector read, account-level: configurations, connections, connectors (5 endpoints; 1 that return credentials is excluded). |
| POST | client/v4/accounts/{id}/warp_connector | write | warp connector | Create a Mesh node. |
| PATCH | client/v4/accounts/{id}/warp_connector/{id} | write | warp connector | Update a Mesh node. |
| DELETE | client/v4/accounts/{id}/warp_connector/{id} | write | warp connector | Delete a Mesh node. |
| PUT | client/v4/accounts/{id}/warp_connector/{id}/configurations | write | warp connector | Update Mesh node HA configuration. |
| PUT | client/v4/accounts/{id}/warp_connector/{id}/failover | write | warp connector | Trigger a manual failover for a Mesh node. |
| GET | client/v4/accounts/{id}/warp_connector/{id}/token | write | warp connector | Get a Mesh node token. |
| GET | `client/v4/zones/{id}/web3/**` | read | web3 (zone) | Every web3 read, zone-level: hostnames (5 endpoints). |
| POST | client/v4/zones/{id}/web3/hostnames | write | web3 (zone) | Create Web3 Hostname. |
| PATCH | client/v4/zones/{id}/web3/hostnames/{id} | write | web3 (zone) | Edit Web3 Hostname. |
| DELETE | client/v4/zones/{id}/web3/hostnames/{id} | write | web3 (zone) | Delete Web3 Hostname. |
| PUT | client/v4/zones/{id}/web3/hostnames/{id}/ipfs_universal_path/content_list | write | web3 (zone) | Update IPFS Universal Path Gateway Content List. |
| POST | client/v4/zones/{id}/web3/hostnames/{id}/ipfs_universal_path/content_list/entries | write | web3 (zone) | Create IPFS Universal Path Gateway Content List Entry. |
| PUT | client/v4/zones/{id}/web3/hostnames/{id}/ipfs_universal_path/content_list/entries/{id} | write | web3 (zone) | Edit IPFS Universal Path Gateway Content List Entry. |
| DELETE | client/v4/zones/{id}/web3/hostnames/{id}/ipfs_universal_path/content_list/entries/{id} | write | web3 (zone) | Delete IPFS Universal Path Gateway Content List Entry. |
| GET | `client/v4/accounts/{id}/workers/**` | read | workers | Every workers read, account-level: account settings, dispatch, domains, durable objects, observability, placement, scripts, scripts search, services, subdomain, and more (58 endpoints; 3 that return credentials are excluded). |
| PUT | client/v4/accounts/{id}/workers/account-settings | write | workers | Configure Workers Account Settings. |
| POST | client/v4/accounts/{id}/workers/assets/upload | write | workers | Upload Worker Assets. |
| POST | client/v4/accounts/{id}/workers/dispatch/namespaces | write | workers | Create Workers for Platforms Dispatch Namespace. |
| PUT | client/v4/accounts/{id}/workers/dispatch/namespaces/{id} | write | workers | Update Workers for Platforms Dispatch Namespace. |
| PATCH | client/v4/accounts/{id}/workers/dispatch/namespaces/{id} | write | workers | Patch Workers for Platforms Dispatch Namespace. |
| DELETE | client/v4/accounts/{id}/workers/dispatch/namespaces/{id} | write | workers | Delete Workers for Platforms Dispatch Namespace. |
| DELETE | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts | write | workers | Delete Workers for Platforms Scripts. |
| PUT | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id} | write | workers | Upload Workers for Platforms Script. |
| DELETE | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id} | write | workers | Delete Workers for Platforms Script. |
| POST | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/assets-upload-session | write | workers | Create Workers for Platforms Assets Upload Session. |
| PUT | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/content | write | workers | Replace Workers for Platforms Script Content. |
| PUT | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/secrets | write | workers | Add a secret to a Workers for Platforms script. |
| PATCH | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/secrets-bulk | write | workers | Patch multiple Workers for Platforms script secrets. |
| DELETE | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/secrets/{id} | write | workers | Delete Workers for Platforms script secret. |
| PATCH | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/settings | write | workers | Patch Workers for Platforms Script Settings. |
| PUT | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/tags | write | workers | Replace Workers for Platforms Script Tags. |
| PUT | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/tags/{id} | write | workers | Create Workers for Platforms Script Tag. |
| PATCH | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/tags/{id} | write | workers | Update Workers for Platforms Script Tag. |
| DELETE | client/v4/accounts/{id}/workers/dispatch/namespaces/{id}/scripts/{id}/tags/{id} | write | workers | Delete Workers for Platforms Script Tag. |
| PUT | client/v4/accounts/{id}/workers/domains | write | workers | Attach Worker Domain. |
| DELETE | client/v4/accounts/{id}/workers/domains/{id} | write | workers | Detach Worker Domain. |
| POST | client/v4/accounts/{id}/workers/durable_objects/namespaces/{id}/query/v2 | write | workers | Query a Durable Object. |
| GET | client/v4/accounts/{id}/workers/observability/destinations | write | workers | Get Destinations. |
| POST | client/v4/accounts/{id}/workers/observability/destinations | write | workers | Create Destination. |
| GET | client/v4/accounts/{id}/workers/observability/destinations/{id} | write | workers | Get Destination. |
| PATCH | client/v4/accounts/{id}/workers/observability/destinations/{id} | write | workers | Update Destination. |
| DELETE | client/v4/accounts/{id}/workers/observability/destinations/{id} | write | workers | Delete Destination. |
| POST | client/v4/accounts/{id}/workers/observability/issues/automations | write | workers | Create an issue automation. |
| PUT | client/v4/accounts/{id}/workers/observability/issues/automations/{id} | write | workers | Update an issue automation. |
| DELETE | client/v4/accounts/{id}/workers/observability/issues/automations/{id} | write | workers | Delete an issue automation. |
| POST | client/v4/accounts/{id}/workers/observability/issues/groups | write | workers | Create an issue group. |
| DELETE | client/v4/accounts/{id}/workers/observability/issues/groups/{id} | write | workers | Dissolve an issue group. |
| POST | client/v4/accounts/{id}/workers/observability/issues/groups/{id}/members | write | workers | Add issue group members. |
| DELETE | client/v4/accounts/{id}/workers/observability/issues/groups/{id}/members/{id} | write | workers | Remove an issue group member. |
| PATCH | client/v4/accounts/{id}/workers/observability/issues/{id} | write | workers | Modify an issue. |
| POST | client/v4/accounts/{id}/workers/observability/issues/{id}/notification-runs | write | workers | Notify about an issue. |
| POST | client/v4/accounts/{id}/workers/observability/metricsexport | write | workers | Upsert Metrics Exports. |
| POST | client/v4/accounts/{id}/workers/observability/queries | write | workers | Save query. |
| PATCH | client/v4/accounts/{id}/workers/observability/queries/{id} | write | workers | Update query. |
| DELETE | client/v4/accounts/{id}/workers/observability/queries/{id} | write | workers | Delete query. |
| POST | client/v4/accounts/{id}/workers/observability/shared/query | write | workers | Create a sharable link to a query result. |
| POST | client/v4/accounts/{id}/workers/observability/telemetry/keys | read | workers | List keys. |
| POST | client/v4/accounts/{id}/workers/observability/telemetry/live-tail | write | workers | Prepare live tail. |
| POST | client/v4/accounts/{id}/workers/observability/telemetry/live-tail/heartbeat | write | workers | Live tail heartbeat. |
| POST | client/v4/accounts/{id}/workers/observability/telemetry/query | write | workers | Run a query. |
| POST | client/v4/accounts/{id}/workers/observability/telemetry/values | read | workers | List values. |
| PUT | client/v4/accounts/{id}/workers/scripts/{id} | write | workers | Upload Worker (deprecated). |
| DELETE | client/v4/accounts/{id}/workers/scripts/{id} | write | workers | Delete Worker (deprecated). |
| POST | client/v4/accounts/{id}/workers/scripts/{id}/assets-upload-session | write | workers | Create Worker Assets Upload Session. |
| PUT | client/v4/accounts/{id}/workers/scripts/{id}/content | write | workers | Replace Worker Script Content (deprecated). |
| POST | client/v4/accounts/{id}/workers/scripts/{id}/deployments | write | workers | Create Worker Deployment. |
| DELETE | client/v4/accounts/{id}/workers/scripts/{id}/deployments/{id} | write | workers | Delete Worker Deployment. |
| PUT | client/v4/accounts/{id}/workers/scripts/{id}/schedules | write | workers | Update Worker Script Schedules (Cron Triggers). |
| PATCH | client/v4/accounts/{id}/workers/scripts/{id}/script-settings | write | workers | Patch Worker Script Settings (deprecated). |
| PUT | client/v4/accounts/{id}/workers/scripts/{id}/secrets | write | workers | Add a secret to a Worker script. |
| PATCH | client/v4/accounts/{id}/workers/scripts/{id}/secrets-bulk | write | workers | Patch multiple Worker script secrets. |
| DELETE | client/v4/accounts/{id}/workers/scripts/{id}/secrets/{id} | write | workers | Delete Worker script secret. |
| PATCH | client/v4/accounts/{id}/workers/scripts/{id}/settings | write | workers | Patch Worker Script and Version Settings (deprecated). |
| POST | client/v4/accounts/{id}/workers/scripts/{id}/subdomain | write | workers | Update Worker Script Subdomain (deprecated). |
| DELETE | client/v4/accounts/{id}/workers/scripts/{id}/subdomain | write | workers | Delete Worker Script Subdomain (deprecated). |
| GET | client/v4/accounts/{id}/workers/scripts/{id}/tails | write | workers | List Worker Tails. |
| POST | client/v4/accounts/{id}/workers/scripts/{id}/tails | write | workers | Start Worker Tail. |
| DELETE | client/v4/accounts/{id}/workers/scripts/{id}/tails/{id} | write | workers | Delete Worker Tail. |
| PUT | client/v4/accounts/{id}/workers/scripts/{id}/usage-model | write | workers | Replace Worker Script Usage Model (deprecated). |
| POST | client/v4/accounts/{id}/workers/scripts/{id}/versions | write | workers | Upload Version (deprecated). |
| PUT | client/v4/accounts/{id}/workers/services/{id}/environments/{id}/content | write | workers | Replace Worker Environment Script Content (deprecated). |
| PATCH | client/v4/accounts/{id}/workers/services/{id}/environments/{id}/settings | write | workers | Patch Worker Environment Settings (deprecated). |
| PUT | client/v4/accounts/{id}/workers/subdomain | write | workers | Create a Workers Subdomain. |
| DELETE | client/v4/accounts/{id}/workers/subdomain | write | workers | Delete Workers Subdomain. |
| POST | client/v4/accounts/{id}/workers/workers | write | workers | Create Worker. |
| PUT | client/v4/accounts/{id}/workers/workers/{id} | write | workers | Update Worker. |
| PATCH | client/v4/accounts/{id}/workers/workers/{id} | write | workers | Edit Worker. |
| DELETE | client/v4/accounts/{id}/workers/workers/{id} | write | workers | Delete Worker. |
| POST | client/v4/accounts/{id}/workers/workers/{id}/previews | write | workers | Create Preview. |
| PUT | client/v4/accounts/{id}/workers/workers/{id}/previews/{id} | write | workers | Update Preview. |
| PATCH | client/v4/accounts/{id}/workers/workers/{id}/previews/{id} | write | workers | Edit Preview. |
| DELETE | client/v4/accounts/{id}/workers/workers/{id}/previews/{id} | write | workers | Delete Preview. |
| POST | client/v4/accounts/{id}/workers/workers/{id}/previews/{id}/deployments | write | workers | Create Preview Deployment. |
| PATCH | client/v4/accounts/{id}/workers/workers/{id}/previews/{id}/deployments/latest | write | workers | Patch Latest Preview Deployment. |
| DELETE | client/v4/accounts/{id}/workers/workers/{id}/previews/{id}/deployments/{id} | write | workers | Delete Preview Deployment. |
| POST | client/v4/accounts/{id}/workers/workers/{id}/previews/{id}/deployments/{id}/profile | write | workers | Profile Preview Deployment. |
| POST | client/v4/accounts/{id}/workers/workers/{id}/versions | write | workers | Create Worker Version. |
| PATCH | client/v4/accounts/{id}/workers/workers/{id}/versions/latest | write | workers | Patch Latest Worker Version. |
| DELETE | client/v4/accounts/{id}/workers/workers/{id}/versions/{id} | write | workers | Delete Worker Version. |
| POST | client/v4/accounts/{id}/workers/workers/{id}/versions/{id}/profile | write | workers | Profile Worker Version. |
| POST | client/v4/workers/builds/deploy_hooks/{id} | write | workers | Trigger deploy hook. |
| GET | client/v4/zones/{id}/workers/routes | read | workers (zone) | List Worker Routes. |
| POST | client/v4/zones/{id}/workers/routes | write | workers (zone) | Create Worker Route. |
| GET | client/v4/zones/{id}/workers/routes/{id} | read | workers (zone) | Get Worker Route. |
| PUT | client/v4/zones/{id}/workers/routes/{id} | write | workers (zone) | Replace Worker Route. |
| DELETE | client/v4/zones/{id}/workers/routes/{id} | write | workers (zone) | Delete Worker Route. |
| GET | `client/v4/accounts/{id}/workflows/**` | read | workflows | Every workflows read, account-level: concurrency, settings, instances, versions (13 endpoints; 1 that return credentials is excluded). |
| POST | client/v4/accounts/{id}/workflows/concurrency | write | workflows | Create a concurrency key. |
| PATCH | client/v4/accounts/{id}/workflows/concurrency/{id} | write | workflows | Update a concurrency key. |
| DELETE | client/v4/accounts/{id}/workflows/concurrency/{id} | write | workflows | Delete a concurrency key. |
| PATCH | client/v4/accounts/{id}/workflows/settings | write | workflows | Update account settings. |
| PUT | client/v4/accounts/{id}/workflows/{id} | write | workflows | Create/modify Workflow. |
| DELETE | client/v4/accounts/{id}/workflows/{id} | write | workflows | Deletes a Workflow. |
| POST | client/v4/accounts/{id}/workflows/{id}/instances | write | workflows | Create a new workflow instance. |
| POST | client/v4/accounts/{id}/workflows/{id}/instances/batch | write | workflows | Batch create new Workflow instances. |
| POST | client/v4/accounts/{id}/workflows/{id}/instances/batch/delete | write | workflows | Batch delete instances of a workflow. |
| POST | client/v4/accounts/{id}/workflows/{id}/instances/batch/terminate | write | workflows | Batch terminate instances of a workflow. |
| DELETE | client/v4/accounts/{id}/workflows/{id}/instances/{id} | write | workflows | Delete a workflow instance. |
| POST | client/v4/accounts/{id}/workflows/{id}/instances/{id}/events/{id} | write | workflows | Send event to instance. |
| PATCH | client/v4/accounts/{id}/workflows/{id}/instances/{id}/status | write | workflows | Change status of instance. |
| GET | client/v4/accounts/{id}/workflows/{id}/instances/{id}/subscribe/token | write | workflows | Create a workflow instance event subscription token. |
| GET | `client/v4/accounts/{id}/zerotrust/**` | read | zerotrust | Every zerotrust read, account-level: connectivity settings, region, regions, routes, subnets (9 endpoints). |
| PATCH | client/v4/accounts/{id}/zerotrust/connectivity_settings | write | zerotrust | Updates the Zero Trust Connectivity Settings. |
| PUT | client/v4/accounts/{id}/zerotrust/region | write | zerotrust | Select region. |
| DELETE | client/v4/accounts/{id}/zerotrust/region | write | zerotrust | Clear active region. |
| POST | client/v4/accounts/{id}/zerotrust/routes/hostname | write | zerotrust | Create hostname route. |
| PATCH | client/v4/accounts/{id}/zerotrust/routes/hostname/{id} | write | zerotrust | Update hostname route. |
| DELETE | client/v4/accounts/{id}/zerotrust/routes/hostname/{id} | write | zerotrust | Delete hostname route. |
| PATCH | client/v4/accounts/{id}/zerotrust/subnets/cloudflare_source/{id} | write | zerotrust | Update Cloudflare Source Subnet. |
| PUT | client/v4/accounts/{id}/zerotrust/subnets/initial_resolved_ip/{id} | write | zerotrust | Update Initial Resolved IP Subnet. |
| POST | client/v4/accounts/{id}/zerotrust/subnets/warp | write | zerotrust | Create WARP IP subnet. |
| PATCH | client/v4/accounts/{id}/zerotrust/subnets/warp/{id} | write | zerotrust | Update WARP IP subnet. |
| DELETE | client/v4/accounts/{id}/zerotrust/subnets/warp/{id} | write | zerotrust | Delete WARP IP subnet. |
| GET | client/v4/zones | read | zones | List Zones. |
| POST | client/v4/zones | write | zones | Create Zone. |
| GET | client/v4/zones/{id} | read | zones | Zone Details. |
| PATCH | client/v4/zones/{id} | write | zones | Edit Zone. |
| DELETE | client/v4/zones/{id} | write | zones | Delete Zone. |
| GET | `client/v4/accounts/{id}/zt_risk_scoring/**` | read | zt risk scoring | Every zt risk scoring read, account-level: behaviors, integrations, summary, event clusters (9 endpoints). |
| PUT | client/v4/accounts/{id}/zt_risk_scoring/behaviors | write | zt risk scoring | Update configuration for risk behaviors. |
| PUT | client/v4/accounts/{id}/zt_risk_scoring/behaviors/high_dlp | write | zt risk scoring | Update the high_dlp risk behavior. |
| PUT | client/v4/accounts/{id}/zt_risk_scoring/behaviors/{id} | write | zt risk scoring | Update a risk behavior. |
| POST | client/v4/accounts/{id}/zt_risk_scoring/integrations | write | zt risk scoring | Create new risk score integration. |
| PUT | client/v4/accounts/{id}/zt_risk_scoring/integrations/{id} | write | zt risk scoring | Update a risk score integration. |
| DELETE | client/v4/accounts/{id}/zt_risk_scoring/integrations/{id} | write | zt risk scoring | Delete a risk score integration. |
| POST | client/v4/accounts/{id}/zt_risk_scoring/{id}/reset | write | zt risk scoring | Clear the risk score for a particular user. |
