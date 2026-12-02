# Neon access policy

An access policy limits which endpoints Neon connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/neon#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Neon: its 71 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create neon --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/ai_gateway"},
    {"method": "GET", "path": "api/v2/api_keys"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/auth"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/auth/allow_localhost"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/auth/domains"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/auth/email_and_password"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/auth/oauth-provider/clients"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/auth/oauth-provider/clients/{id}"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/auth/plugins/oauth-provider"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/auth/plugins/phone-number"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/auth/webhooks"},
    {"method": "GET", "path": "api/v2/projects/{id}/auth/domains"},
    {"method": "GET", "path": "api/v2/projects/{id}/auth/integrations"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/count"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/anonymized_status"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/compare_schema"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/databases"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/databases/{id}"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/endpoints"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/masking_rules"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/roles"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/roles/{id}"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/schema"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/buckets"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/buckets/{id}/objects"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/buckets/{id}/objects/{id}/download"},
    {"method": "GET", "path": "api/v2/consumption_history/projects"},
    {"method": "GET", "path": "api/v2/consumption_history/v2/branches"},
    {"method": "GET", "path": "api/v2/consumption_history/v2/projects"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/data-api/{id}"},
    {"method": "GET", "path": "api/v2/projects/{id}/endpoints"},
    {"method": "GET", "path": "api/v2/projects/{id}/endpoints/{id}"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/custom-domains"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/functions"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/functions/{id}"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/triggers"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/triggers/{id}"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/logs/fields"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/logs/fields/{id}/values"},
    {"method": "GET", "path": "api/v2/projects/{id}/operations"},
    {"method": "GET", "path": "api/v2/projects/{id}/operations/{id}"},
    {"method": "GET", "path": "api/v2/organizations/{id}"},
    {"method": "GET", "path": "api/v2/organizations/{id}/api_keys"},
    {"method": "GET", "path": "api/v2/organizations/{id}/billing/spending_limit"},
    {"method": "GET", "path": "api/v2/organizations/{id}/invitations"},
    {"method": "GET", "path": "api/v2/organizations/{id}/members"},
    {"method": "GET", "path": "api/v2/organizations/{id}/members/{id}"},
    {"method": "GET", "path": "api/v2/organizations/{id}/vpc/region/{id}/vpc_endpoints"},
    {"method": "GET", "path": "api/v2/organizations/{id}/vpc/region/{id}/vpc_endpoints/{id}"},
    {"method": "GET", "path": "api/v2/organizations/{id}/vpc/vpc_endpoints"},
    {"method": "GET", "path": "api/v2/projects"},
    {"method": "GET", "path": "api/v2/projects/count"},
    {"method": "GET", "path": "api/v2/projects/shared"},
    {"method": "GET", "path": "api/v2/projects/{id}"},
    {"method": "GET", "path": "api/v2/projects/{id}/advisors"},
    {"method": "GET", "path": "api/v2/projects/{id}/available_preload_libraries"},
    {"method": "GET", "path": "api/v2/projects/{id}/jwks"},
    {"method": "GET", "path": "api/v2/projects/{id}/members"},
    {"method": "GET", "path": "api/v2/projects/{id}/permissions"},
    {"method": "GET", "path": "api/v2/projects/{id}/vpc_endpoints"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/realtime"},
    {"method": "GET", "path": "api/v2/regions"},
    {"method": "GET", "path": "api/v2/regions/{id}/vpc_endpoint_services"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/backup_schedule"},
    {"method": "GET", "path": "api/v2/projects/{id}/snapshots"},
    {"method": "GET", "path": "api/v2/projects/{id}/branches/{id}/storage"},
    {"method": "GET", "path": "api/v2/auth"},
    {"method": "GET", "path": "api/v2/users/me"},
    {"method": "GET", "path": "api/v2/users/me/organizations"}
  ],
  "deny": []
}
```

## Endpoints

The Neon endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | api/v2/projects/{id}/branches/{id}/ai_gateway | read | ai gateway | Get branch AI Gateway endpoint. |
| GET | api/v2/api_keys | read | api key | List API keys. |
| POST | api/v2/api_keys | write | api key | Create API key. |
| DELETE | api/v2/api_keys/{id} | write | api key | Revoke API key. |
| DELETE | api/v2/projects/{id}/branches/{id}/auth | write | auth | Disable Neon Auth for the branch. |
| GET | api/v2/projects/{id}/branches/{id}/auth | read | auth | Retrieve Neon Auth details for the branch. |
| POST | api/v2/projects/{id}/branches/{id}/auth | write | auth | Enable Neon Auth for the branch. |
| GET | api/v2/projects/{id}/branches/{id}/auth/allow_localhost | read | auth | Retrieve localhost allow setting. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/allow_localhost | write | auth | Update localhost allow setting. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/config | write | auth | Update auth configuration. |
| DELETE | api/v2/projects/{id}/branches/{id}/auth/domains | write | auth | Delete domain from redirect_uri whitelist. |
| GET | api/v2/projects/{id}/branches/{id}/auth/domains | read | auth | List domains in redirect_uri whitelist. |
| POST | api/v2/projects/{id}/branches/{id}/auth/domains | write | auth | Add domain to redirect_uri whitelist. |
| GET | api/v2/projects/{id}/branches/{id}/auth/email_and_password | read | auth | Retrieve email and password configuration. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/email_and_password | write | auth | Update email and password configuration. |
| GET | api/v2/projects/{id}/branches/{id}/auth/email_provider | write | auth | Retrieve email provider configuration. Kept out of read: can return the SMTP server’s password. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/email_provider | write | auth | Update email provider configuration. |
| POST | api/v2/projects/{id}/branches/{id}/auth/email_provider/test | write | auth | Send test email using the saved email provider. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/logs_export | write | auth | Update Neon Auth logs export setting. |
| GET | api/v2/projects/{id}/branches/{id}/auth/oauth-provider/clients | read | auth | List OAuth clients. |
| POST | api/v2/projects/{id}/branches/{id}/auth/oauth-provider/clients | write | auth | Create an OAuth client. |
| DELETE | api/v2/projects/{id}/branches/{id}/auth/oauth-provider/clients/{id} | write | auth | Delete an OAuth client. |
| GET | api/v2/projects/{id}/branches/{id}/auth/oauth-provider/clients/{id} | read | auth | Retrieve an OAuth client. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/oauth-provider/clients/{id} | write | auth | Update an OAuth client. |
| POST | api/v2/projects/{id}/branches/{id}/auth/oauth-provider/clients/{id}/rotate_secret | write | auth | Rotate an OAuth client secret. |
| GET | api/v2/projects/{id}/branches/{id}/auth/oauth_providers | write | auth | List OAuth providers for the branch. Kept out of read: returns the OAuth providers’ client secrets. |
| POST | api/v2/projects/{id}/branches/{id}/auth/oauth_providers | write | auth | Add an OAuth provider. |
| DELETE | api/v2/projects/{id}/branches/{id}/auth/oauth_providers/{id} | write | auth | Delete OAuth provider. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/oauth_providers/{id} | write | auth | Update OAuth provider. |
| GET | api/v2/projects/{id}/branches/{id}/auth/plugins | write | auth | Retrieve Neon Auth plugin configurations. Kept out of read: can return the SMTP password and OAuth client secrets. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/plugins/magic-link | write | auth | Update magic link plugin configuration. |
| GET | api/v2/projects/{id}/branches/{id}/auth/plugins/oauth-provider | read | auth | Retrieve OAuth provider plugin configuration. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/plugins/oauth-provider | write | auth | Update OAuth provider plugin configuration. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/plugins/organization | write | auth | Update organization plugin configuration. |
| GET | api/v2/projects/{id}/branches/{id}/auth/plugins/phone-number | read | auth | Retrieve phone number plugin configuration. |
| PATCH | api/v2/projects/{id}/branches/{id}/auth/plugins/phone-number | write | auth | Update phone number plugin configuration. |
| POST | api/v2/projects/{id}/branches/{id}/auth/send_test_email | write | auth | Send test email. |
| POST | api/v2/projects/{id}/branches/{id}/auth/users | write | auth | Create new auth user. |
| DELETE | api/v2/projects/{id}/branches/{id}/auth/users/{id} | write | auth | Delete auth user. |
| PUT | api/v2/projects/{id}/branches/{id}/auth/users/{id}/role | write | auth | Update auth user role. |
| GET | api/v2/projects/{id}/branches/{id}/auth/webhooks | read | auth | Retrieve Neon Auth webhook configuration. |
| PUT | api/v2/projects/{id}/branches/{id}/auth/webhooks | write | auth | Update Neon Auth webhook configuration. |
| POST | api/v2/projects/auth/create | write | auth (legacy) | Create Neon Auth integration. |
| POST | api/v2/projects/auth/keys | write | auth (legacy) | Create Auth Provider SDK keys. |
| POST | api/v2/projects/auth/transfer_ownership | write | auth (legacy) | Transfer Neon-managed auth project to your own account. |
| POST | api/v2/projects/auth/user | write | auth (legacy) | Create new auth user. |
| DELETE | api/v2/projects/{id}/auth/domains | write | auth (legacy) | Delete trusted redirect URI domain. |
| GET | api/v2/projects/{id}/auth/domains | read | auth (legacy) | List trusted redirect URI domains. |
| POST | api/v2/projects/{id}/auth/domains | write | auth (legacy) | Add trusted redirect URI domain. |
| GET | api/v2/projects/{id}/auth/email_server | write | auth (legacy) | Retrieve email server configuration. Kept out of read: can return the SMTP server’s password. |
| PATCH | api/v2/projects/{id}/auth/email_server | write | auth (legacy) | Update email server configuration. |
| DELETE | api/v2/projects/{id}/auth/integration/{id} | write | auth (legacy) | Delete integration with auth provider. |
| GET | api/v2/projects/{id}/auth/integrations | read | auth (legacy) | List active integrations with auth providers. |
| GET | api/v2/projects/{id}/auth/oauth_providers | write | auth (legacy) | List OAuth providers. Kept out of read: returns the OAuth providers’ client secrets. |
| POST | api/v2/projects/{id}/auth/oauth_providers | write | auth (legacy) | Add an OAuth provider. |
| DELETE | api/v2/projects/{id}/auth/oauth_providers/{id} | write | auth (legacy) | Delete OAuth provider. |
| PATCH | api/v2/projects/{id}/auth/oauth_providers/{id} | write | auth (legacy) | Update OAuth provider. |
| DELETE | api/v2/projects/{id}/auth/users/{id} | write | auth (legacy) | Delete auth user. |
| POST | api/v2/projects/{id}/branch_anonymized | write | branch | Create anonymized branch. |
| GET | api/v2/projects/{id}/branches | read | branch | List branches. |
| POST | api/v2/projects/{id}/branches | write | branch | Create branch. |
| GET | api/v2/projects/{id}/branches/count | read | branch | Retrieve number of branches. |
| DELETE | api/v2/projects/{id}/branches/{id} | write | branch | Delete branch. |
| GET | api/v2/projects/{id}/branches/{id} | read | branch | Retrieve branch details. |
| PATCH | api/v2/projects/{id}/branches/{id} | write | branch | Update branch. |
| POST | api/v2/projects/{id}/branches/{id}/anonymize | write | branch | Start anonymization. |
| GET | api/v2/projects/{id}/branches/{id}/anonymized_status | read | branch | Retrieve anonymized branch status. |
| GET | api/v2/projects/{id}/branches/{id}/compare_schema | read | branch | Compare database schema. |
| GET | api/v2/projects/{id}/branches/{id}/databases | read | branch | List databases. |
| POST | api/v2/projects/{id}/branches/{id}/databases | write | branch | Create database. |
| DELETE | api/v2/projects/{id}/branches/{id}/databases/{id} | write | branch | Delete database. |
| GET | api/v2/projects/{id}/branches/{id}/databases/{id} | read | branch | Retrieve database details. |
| PATCH | api/v2/projects/{id}/branches/{id}/databases/{id} | write | branch | Update database. |
| GET | api/v2/projects/{id}/branches/{id}/endpoints | read | branch | List branch endpoints. |
| POST | api/v2/projects/{id}/branches/{id}/finalize_restore | write | branch | Finalize branch restore from snapshot. |
| GET | api/v2/projects/{id}/branches/{id}/masking_rules | read | branch | Retrieve masking rules. |
| PATCH | api/v2/projects/{id}/branches/{id}/masking_rules | write | branch | Update masking rules. |
| POST | api/v2/projects/{id}/branches/{id}/restore | write | branch | Restore branch to a historical state. |
| GET | api/v2/projects/{id}/branches/{id}/roles | read | branch | List roles. |
| POST | api/v2/projects/{id}/branches/{id}/roles | write | branch | Create role. |
| DELETE | api/v2/projects/{id}/branches/{id}/roles/{id} | write | branch | Delete role. |
| GET | api/v2/projects/{id}/branches/{id}/roles/{id} | read | branch | Retrieve role details. |
| POST | api/v2/projects/{id}/branches/{id}/roles/{id}/reset_password | write | branch | Reset role password. |
| GET | api/v2/projects/{id}/branches/{id}/roles/{id}/reveal_password | write | branch | Retrieve role password. Kept out of read: returns the role’s password. |
| GET | api/v2/projects/{id}/branches/{id}/schema | read | branch | Retrieve database schema. |
| POST | api/v2/projects/{id}/branches/{id}/set_as_default | write | branch | Set branch as default. |
| GET | api/v2/projects/{id}/branches/{id}/buckets | read | buckets | List buckets on the branch. |
| POST | api/v2/projects/{id}/branches/{id}/buckets | write | buckets | Create a bucket on the branch. |
| DELETE | api/v2/projects/{id}/branches/{id}/buckets/{id} | write | buckets | Delete a bucket on the branch. |
| GET | api/v2/projects/{id}/branches/{id}/buckets/{id}/objects | read | buckets | List objects in a bucket. |
| DELETE | api/v2/projects/{id}/branches/{id}/buckets/{id}/objects-by-prefix | write | buckets | Delete every object under a key prefix (folder) in a bucket. |
| DELETE | api/v2/projects/{id}/branches/{id}/buckets/{id}/objects/{id} | write | buckets | Delete an object in a bucket. |
| GET | api/v2/projects/{id}/branches/{id}/buckets/{id}/objects/{id}/download | read | buckets | Download an object’s bytes. |
| POST | api/v2/projects/{id}/branches/{id}/buckets/{id}/objects/{id}/presign | write | buckets | Presign an upload or download for an object in a bucket. |
| GET | api/v2/consumption_history/projects | read | consumption | Retrieve project consumption metrics (legacy plans). |
| GET | api/v2/consumption_history/v2/branches | read | consumption | Retrieve branch consumption metrics. |
| GET | api/v2/consumption_history/v2/projects | read | consumption | Retrieve project consumption metrics. |
| GET | api/v2/projects/{id}/branches/{id}/credentials | write | credentials | List credentials on the branch. Kept out of read: returns the branch’s credentials. |
| POST | api/v2/projects/{id}/branches/{id}/credentials | write | credentials | Issue a scoped credential on the branch. |
| DELETE | api/v2/projects/{id}/branches/{id}/credentials/{id} | write | credentials | Revoke a credential. |
| POST | api/v2/projects/{id}/branches/{id}/credentials/{id}/reveal | write | credentials | Reveal a credential’s secrets. |
| POST | api/v2/projects/{id}/branches/{id}/credentials/{id}/rotate | write | credentials | Rotate a credential’s secrets. |
| DELETE | api/v2/projects/{id}/branches/{id}/data-api/{id} | write | dataapi | Delete Neon Data API. |
| GET | api/v2/projects/{id}/branches/{id}/data-api/{id} | read | dataapi | Retrieve Neon Data API configuration. |
| PATCH | api/v2/projects/{id}/branches/{id}/data-api/{id} | write | dataapi | Update Neon Data API. |
| POST | api/v2/projects/{id}/branches/{id}/data-api/{id} | write | dataapi | Create Neon Data API. |
| GET | api/v2/projects/{id}/endpoints | read | endpoint | List compute endpoints. |
| POST | api/v2/projects/{id}/endpoints | write | endpoint | Create compute endpoint. |
| DELETE | api/v2/projects/{id}/endpoints/{id} | write | endpoint | Delete compute endpoint. |
| GET | api/v2/projects/{id}/endpoints/{id} | read | endpoint | Retrieve compute endpoint details. |
| PATCH | api/v2/projects/{id}/endpoints/{id} | write | endpoint | Update compute endpoint. |
| POST | api/v2/projects/{id}/endpoints/{id}/restart | write | endpoint | Restart compute endpoint. |
| POST | api/v2/projects/{id}/endpoints/{id}/start | write | endpoint | Start compute endpoint. |
| POST | api/v2/projects/{id}/endpoints/{id}/suspend | write | endpoint | Suspend compute endpoint. |
| GET | api/v2/projects/{id}/branches/{id}/custom-domains | read | functions | List the custom domains on a branch. |
| POST | api/v2/projects/{id}/branches/{id}/custom-domains | write | functions | Register a custom domain on a branch. |
| DELETE | api/v2/projects/{id}/branches/{id}/custom-domains/{id} | write | functions | Delete a custom domain from a branch. |
| GET | api/v2/projects/{id}/branches/{id}/functions | read | functions | List functions on the branch. |
| DELETE | api/v2/projects/{id}/branches/{id}/functions/{id} | write | functions | Delete a function on the branch. |
| GET | api/v2/projects/{id}/branches/{id}/functions/{id} | read | functions | Get function details. |
| PATCH | api/v2/projects/{id}/branches/{id}/functions/{id} | write | functions | Update a function. |
| POST | api/v2/projects/{id}/branches/{id}/functions/{id}/deployments | write | functions | Deploy code to a function. |
| GET | api/v2/projects/{id}/branches/{id}/triggers | read | functions | List triggers on the branch. |
| POST | api/v2/projects/{id}/branches/{id}/triggers | write | functions | Create a trigger. |
| DELETE | api/v2/projects/{id}/branches/{id}/triggers/{id} | write | functions | Delete a trigger. |
| GET | api/v2/projects/{id}/branches/{id}/triggers/{id} | read | functions | Get a trigger. |
| PATCH | api/v2/projects/{id}/branches/{id}/triggers/{id} | write | functions | Update a trigger. |
| GET | api/v2/projects/{id}/branches/{id}/logs/fields | read | logs | List branch log fields. |
| GET | api/v2/projects/{id}/branches/{id}/logs/fields/{id}/values | read | logs | List branch log field values. |
| POST | api/v2/projects/{id}/branches/{id}/logs/query | write | logs | Query branch logs. |
| GET | api/v2/projects/{id}/operations | read | operation | List operations. |
| GET | api/v2/projects/{id}/operations/{id} | read | operation | Retrieve operation details. |
| GET | api/v2/organizations/{id} | read | organizations | Retrieve organization details. |
| GET | api/v2/organizations/{id}/api_keys | read | organizations | List organization API keys. |
| POST | api/v2/organizations/{id}/api_keys | write | organizations | Create organization API key. |
| DELETE | api/v2/organizations/{id}/api_keys/{id} | write | organizations | Revoke organization API key. |
| DELETE | api/v2/organizations/{id}/billing/spending_limit | write | organizations | Remove organization spending notification threshold. |
| GET | api/v2/organizations/{id}/billing/spending_limit | read | organizations | Retrieve organization spending notification threshold. |
| PUT | api/v2/organizations/{id}/billing/spending_limit | write | organizations | Set organization spending notification threshold. |
| GET | api/v2/organizations/{id}/invitations | read | organizations | List organization invitations. |
| POST | api/v2/organizations/{id}/invitations | write | organizations | Create organization invitations. |
| GET | api/v2/organizations/{id}/members | read | organizations | List organization members. |
| DELETE | api/v2/organizations/{id}/members/{id} | write | organizations | Remove organization member. |
| GET | api/v2/organizations/{id}/members/{id} | read | organizations | Retrieve organization member details. |
| PATCH | api/v2/organizations/{id}/members/{id} | write | organizations | Update role for organization member. |
| POST | api/v2/organizations/{id}/projects/transfer | write | organizations | Transfer projects between organizations. |
| GET | api/v2/organizations/{id}/vpc/region/{id}/vpc_endpoints | read | organizations | List VPC endpoints. |
| DELETE | api/v2/organizations/{id}/vpc/region/{id}/vpc_endpoints/{id} | write | organizations | Delete VPC endpoint. |
| GET | api/v2/organizations/{id}/vpc/region/{id}/vpc_endpoints/{id} | read | organizations | Retrieve VPC endpoint details. |
| POST | api/v2/organizations/{id}/vpc/region/{id}/vpc_endpoints/{id} | write | organizations | Assign or update VPC endpoint. |
| GET | api/v2/organizations/{id}/vpc/vpc_endpoints | read | organizations | List VPC endpoints across all regions. |
| GET | api/v2/projects | read | project | List projects. |
| POST | api/v2/projects | write | project | Create project. |
| GET | api/v2/projects/count | read | project | Retrieve projects count. |
| GET | api/v2/projects/shared | read | project | List shared projects. |
| DELETE | api/v2/projects/{id} | write | project | Delete project. |
| GET | api/v2/projects/{id} | read | project | Retrieve project details. |
| PATCH | api/v2/projects/{id} | write | project | Update project. |
| GET | api/v2/projects/{id}/advisors | read | project | Get advisor issues. |
| GET | api/v2/projects/{id}/available_preload_libraries | read | project | List available shared preload libraries. |
| GET | api/v2/projects/{id}/connection_uri | write | project | Retrieve connection URI. Kept out of read: returns a connection string that includes the role’s password. |
| GET | api/v2/projects/{id}/jwks | read | project | List JWKS URLs. |
| POST | api/v2/projects/{id}/jwks | write | project | Add JWKS URL. |
| DELETE | api/v2/projects/{id}/jwks/{id} | write | project | Delete JWKS URL. |
| GET | api/v2/projects/{id}/members | read | project | List org members and their project roles. |
| DELETE | api/v2/projects/{id}/members/{id}/role | write | project | Remove an org member’s role on a project. |
| PUT | api/v2/projects/{id}/members/{id}/role | write | project | Set an org member’s role on a project. |
| GET | api/v2/projects/{id}/permissions | read | project | List project access. |
| POST | api/v2/projects/{id}/permissions | write | project | Grant project access. |
| DELETE | api/v2/projects/{id}/permissions/{id} | write | project | Revoke project access. |
| POST | api/v2/projects/{id}/recover | write | project | Recover a deleted project. |
| POST | api/v2/projects/{id}/transfer_requests | write | project | Create a project transfer request. |
| PUT | api/v2/projects/{id}/transfer_requests/{id} | write | project | Accept a project transfer request. |
| GET | api/v2/projects/{id}/vpc_endpoints | read | project | List VPC endpoint restrictions. |
| DELETE | api/v2/projects/{id}/vpc_endpoints/{id} | write | project | Delete VPC endpoint restriction. |
| POST | api/v2/projects/{id}/vpc_endpoints/{id} | write | project | Set VPC endpoint restriction. |
| DELETE | api/v2/projects/{id}/branches/{id}/realtime | write | realtime | Disable Realtime. |
| GET | api/v2/projects/{id}/branches/{id}/realtime | read | realtime | Retrieve Realtime state. |
| POST | api/v2/projects/{id}/branches/{id}/realtime | write | realtime | Enable Realtime. |
| POST | api/v2/projects/{id}/branches/{id}/realtime/rotate_secret | write | realtime | Rotate the Realtime shared secret. |
| GET | api/v2/projects/{id}/branches/{id}/realtime/secret | write | realtime | Retrieve the Realtime shared secret. Kept out of read: returns the Realtime shared secret. |
| GET | api/v2/regions | read | region | List supported regions. |
| GET | api/v2/regions/{id}/vpc_endpoint_services | read | region | List VPC endpoint service names for a region. |
| GET | api/v2/projects/{id}/branches/{id}/backup_schedule | read | snapshot | Retrieve backup schedule. |
| PUT | api/v2/projects/{id}/branches/{id}/backup_schedule | write | snapshot | Update backup schedule. |
| POST | api/v2/projects/{id}/branches/{id}/snapshot | write | snapshot | Create snapshot. |
| GET | api/v2/projects/{id}/snapshots | read | snapshot | List project snapshots. |
| DELETE | api/v2/projects/{id}/snapshots/{id} | write | snapshot | Delete snapshot. |
| PATCH | api/v2/projects/{id}/snapshots/{id} | write | snapshot | Update snapshot. |
| POST | api/v2/projects/{id}/snapshots/{id}/restore | write | snapshot | Restore snapshot. |
| GET | api/v2/projects/{id}/branches/{id}/storage | read | storage | Get branch object storage state. |
| GET | api/v2/auth | read | users | Retrieve request authentication details. |
| GET | api/v2/users/me | read | users | Retrieve current user details. |
| GET | api/v2/users/me/organizations | read | users | List organizations for the current user. |
| POST | api/v2/users/me/projects/transfer | write | users | Transfer projects from personal account to organization. |
