# Action1 access policy

An access policy limits which endpoints Action1 connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/action1#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Action1: its 70 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create action1 --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/4.0/setting-templates/all"},
    {"method": "GET", "path": "api/4.0/setting-templates/all/{id}"},
    {"method": "GET", "path": "api/4.0/settings/all"},
    {"method": "GET", "path": "api/4.0/settings/all/{id}"},
    {"method": "GET", "path": "api/4.0/endpoints/agent-deployment/{id}"},
    {"method": "GET", "path": "api/4.0/audit/events"},
    {"method": "GET", "path": "api/4.0/audit/events/{id}"},
    {"method": "GET", "path": "api/4.0/audit/export"},
    {"method": "GET", "path": "api/4.0/data-sources/all"},
    {"method": "GET", "path": "api/4.0/data-sources/all/{id}"},
    {"method": "GET", "path": "api/4.0/endpoints/deployers/{id}"},
    {"method": "GET", "path": "api/4.0/endpoints/deployers/{id}/{id}"},
    {"method": "GET", "path": "api/4.0/logs/{id}"},
    {"method": "GET", "path": "api/4.0/endpoints/groups/{id}"},
    {"method": "GET", "path": "api/4.0/endpoints/groups/{id}/{id}"},
    {"method": "GET", "path": "api/4.0/endpoints/groups/{id}/{id}/contents"},
    {"method": "GET", "path": "api/4.0/endpoints/managed/{id}"},
    {"method": "GET", "path": "api/4.0/endpoints/managed/{id}/{id}"},
    {"method": "GET", "path": "api/4.0/endpoints/managed/{id}/{id}/missing-updates"},
    {"method": "GET", "path": "api/4.0/endpoints/status/{id}"},
    {"method": "GET", "path": "api/4.0/enterprise"},
    {"method": "GET", "path": "api/4.0/installed-software/{id}/data"},
    {"method": "GET", "path": "api/4.0/installed-software/{id}/data/{id}"},
    {"method": "GET", "path": "api/4.0/installed-software/{id}/errors"},
    {"method": "GET", "path": "api/4.0/automations/instances/{id}"},
    {"method": "GET", "path": "api/4.0/automations/instances/{id}/{id}"},
    {"method": "GET", "path": "api/4.0/automations/instances/{id}/{id}/endpoint-results"},
    {"method": "GET", "path": "api/4.0/automations/instances/{id}/{id}/endpoint-results/{id}/details"},
    {"method": "GET", "path": "api/4.0/signatures/all"},
    {"method": "GET", "path": "api/4.0/signatures/all/{id}"},
    {"method": "GET", "path": "api/4.0/organizations"},
    {"method": "GET", "path": "api/4.0/reportdata/{id}/{id}/data"},
    {"method": "GET", "path": "api/4.0/reportdata/{id}/{id}/data/{id}/drilldown"},
    {"method": "GET", "path": "api/4.0/reportdata/{id}/{id}/data/{id}/export"},
    {"method": "GET", "path": "api/4.0/reportdata/{id}/{id}/errors"},
    {"method": "GET", "path": "api/4.0/reportdata/{id}/{id}/export"},
    {"method": "GET", "path": "api/4.0/reports/all"},
    {"method": "GET", "path": "api/4.0/reports/all/{id}"},
    {"method": "GET", "path": "api/4.0/me/report-subscriptions"},
    {"method": "GET", "path": "api/4.0/permissions"},
    {"method": "GET", "path": "api/4.0/roles"},
    {"method": "GET", "path": "api/4.0/roles/{id}"},
    {"method": "GET", "path": "api/4.0/roles/{id}/users"},
    {"method": "GET", "path": "api/4.0/automations/schedules/{id}"},
    {"method": "GET", "path": "api/4.0/automations/schedules/{id}/{id}"},
    {"method": "GET", "path": "api/4.0/automations/schedules/{id}/{id}/deployment-statuses"},
    {"method": "GET", "path": "api/4.0/scripts/all"},
    {"method": "GET", "path": "api/4.0/scripts/all/{id}"},
    {"method": "GET", "path": "api/4.0/search/{id}"},
    {"method": "GET", "path": "api/4.0/software-repository/{id}"},
    {"method": "GET", "path": "api/4.0/software-repository/{id}/match-conflicts"},
    {"method": "GET", "path": "api/4.0/software-repository/{id}/{id}"},
    {"method": "GET", "path": "api/4.0/software-repository/{id}/{id}/match-conflicts"},
    {"method": "GET", "path": "api/4.0/software-repository/{id}/{id}/versions/{id}"},
    {"method": "GET", "path": "api/4.0/subscription/enterprise"},
    {"method": "GET", "path": "api/4.0/subscription/usage/enterprise"},
    {"method": "GET", "path": "api/4.0/subscription/usage/organizations"},
    {"method": "GET", "path": "api/4.0/subscription/usage/organizations/{id}"},
    {"method": "GET", "path": "api/4.0/updates/{id}"},
    {"method": "GET", "path": "api/4.0/updates/{id}/{id}"},
    {"method": "GET", "path": "api/4.0/updates/{id}/{id}/versions/{id}/endpoints"},
    {"method": "GET", "path": "api/4.0/me"},
    {"method": "GET", "path": "api/4.0/users"},
    {"method": "GET", "path": "api/4.0/users/{id}"},
    {"method": "GET", "path": "api/4.0/users/{id}/roles"},
    {"method": "GET", "path": "api/4.0/CVE-descriptions/{id}"},
    {"method": "GET", "path": "api/4.0/vulnerabilities/{id}"},
    {"method": "GET", "path": "api/4.0/vulnerabilities/{id}/{id}"},
    {"method": "GET", "path": "api/4.0/vulnerabilities/{id}/{id}/endpoints"},
    {"method": "GET", "path": "api/4.0/vulnerabilities/{id}/{id}/remediations"}
  ],
  "deny": []
}
```

## Endpoints

The Action1 endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | api/4.0/setting-templates/all | read | advanced settings | Listing setting templates. |
| GET | api/4.0/setting-templates/all/{id} | read | advanced settings | Getting a setting template. |
| GET | api/4.0/settings/all | read | advanced settings | List advanced settings. |
| POST | api/4.0/settings/all | write | advanced settings | Creating a new setting. |
| GET | api/4.0/settings/all/{id} | read | advanced settings | Getting setting configuration. |
| PATCH | api/4.0/settings/all/{id} | write | advanced settings | Updating a setting. |
| DELETE | api/4.0/settings/all/{id} | write | advanced settings | Deleting a setting. |
| GET | api/4.0/endpoints/agent-deployment/{id} | read | agent deployment | Getting Agent Deployment settings. |
| PATCH | api/4.0/endpoints/agent-deployment/{id} | write | agent deployment | Updating Agent Deployment settings. |
| GET | api/4.0/audit/events | read | audit trail | Get audit records of user actions. |
| GET | api/4.0/audit/events/{id} | read | audit trail | Get an audit record by its ID. |
| GET | api/4.0/audit/export | read | audit trail | Export of audit trail data. |
| POST | api/4.0/endpoints/managed/{id}/{id}/control | write | control requests | Create Endpoint Control request. |
| GET | api/4.0/data-sources/all | read | data sources | Listing data sources. |
| POST | api/4.0/data-sources/all | write | data sources | Creating a data source. |
| GET | api/4.0/data-sources/all/{id} | read | data sources | Getting a specific data source. |
| PATCH | api/4.0/data-sources/all/{id} | write | data sources | Updating a custom data source. |
| DELETE | api/4.0/data-sources/all/{id} | write | data sources | Deleting a custom data source. |
| GET | api/4.0/endpoints/deployer-installation/{id}/windowsEXE | write | deployers | Getting Deployer installation URL. Kept out of read: returns the organization’s deployer installer URL, which enrolls new deployers. |
| GET | api/4.0/endpoints/deployers/{id} | read | deployers | List deployers. |
| GET | api/4.0/endpoints/deployers/{id}/{id} | read | deployers | Getting a specific Deployer. |
| DELETE | api/4.0/endpoints/deployers/{id}/{id} | write | deployers | Delete a deployer. |
| GET | api/4.0/endpoints/deployment-payloads/{id} | write | deployment payloads | Retrieve deployment payloads for an organization. Kept out of read: deployment payloads carry agent installation details. |
| POST | api/4.0/endpoints/deployment-payloads/{id} | write | deployment payloads | Create a new deployment payload for an organization. |
| GET | api/4.0/endpoints/deployment-payloads/{id}/{id} | write | deployment payloads | Retrieve specific deployment payload for an organization. Kept out of read: deployment payloads carry agent installation details. |
| GET | api/4.0/logs/{id} | read | diagnostic logging | Getting diagnostic logs. |
| GET | api/4.0/endpoints/groups/{id} | read | endpoint group management | Listing endpoint groups. |
| POST | api/4.0/endpoints/groups/{id} | write | endpoint group management | Creating a new group. |
| GET | api/4.0/endpoints/groups/{id}/{id} | read | endpoint group management | Getting an endpoint group. |
| PATCH | api/4.0/endpoints/groups/{id}/{id} | write | endpoint group management | Changing group settings. |
| DELETE | api/4.0/endpoints/groups/{id}/{id} | write | endpoint group management | Deleting an endpoint group. |
| GET | api/4.0/endpoints/groups/{id}/{id}/contents | read | endpoint group management | Listing endpoints from the group. |
| POST | api/4.0/endpoints/groups/{id}/{id}/contents | write | endpoint group management | Manually removing or adding endpoints to the group. |
| GET | api/4.0/endpoints/agent-installation/{id}/{id} | write | endpoints | Getting the URL for agent installation. Kept out of read: returns the organization’s agent installer URL, which enrolls new endpoints. |
| GET | api/4.0/endpoints/managed/{id} | read | endpoints | Listing all endpoints. |
| GET | api/4.0/endpoints/managed/{id}/{id} | read | endpoints | Getting a specific endpoint. |
| PATCH | api/4.0/endpoints/managed/{id}/{id} | write | endpoints | Changing an endpoint comment or name. |
| GET | api/4.0/endpoints/managed/{id}/{id}/missing-updates | read | endpoints | Getting missing updates for an endpoint. |
| GET | api/4.0/endpoints/status/{id} | read | endpoints | Checking endpoint status. |
| GET | api/4.0/enterprise | read | enterprise object | Getting enterprise settings. |
| PATCH | api/4.0/enterprise | write | enterprise object | Updating enterprise settings. |
| POST | api/4.0/enterprise/request-closure | write | enterprise object | Closing the entire enterprise associated with Action1 account. |
| POST | api/4.0/enterprise/revoke-closure | write | enterprise object | Revoking account closure. |
| GET | api/4.0/installed-software/{id}/data | read | installed software inventory | Getting installed apps. |
| GET | api/4.0/installed-software/{id}/data/{id} | read | installed software inventory | Getting installed apps on a specific endpoint. |
| GET | api/4.0/installed-software/{id}/errors | read | installed software inventory | Getting apps report errors. |
| POST | api/4.0/installed-software/{id}/requery | write | installed software inventory | Re-querying installed apps. |
| POST | api/4.0/installed-software/{id}/requery/{id} | write | installed software inventory | Re-querying installed apps on a specific endpoint. |
| GET | api/4.0/automations/instances/{id} | read | instances | Listing automation instances. |
| POST | api/4.0/automations/instances/{id} | write | instances | Applying a automation. |
| GET | api/4.0/automations/instances/{id}/{id} | read | instances | Getting a specific instance. |
| GET | api/4.0/automations/instances/{id}/{id}/endpoint-results | read | instances | List the per-endpoint results of an automation instance. |
| GET | api/4.0/automations/instances/{id}/{id}/endpoint-results/{id}/details | read | instances | Getting details of a specific endpoint. |
| POST | api/4.0/automations/instances/{id}/{id}/stop | write | instances | Stopping a automation. |
| GET | api/4.0/keychains/all/{id}/records | write | keychain store | Getting all keychain records. Kept out of read: returns the keychain’s stored credential records. |
| POST | api/4.0/keychains/all/{id}/records | write | keychain store | Creating a new keychain record. |
| GET | api/4.0/signatures/all | read | object signatures | List object signatures. |
| POST | api/4.0/signatures/all | write | object signatures | Creating a signature. |
| GET | api/4.0/signatures/all/{id} | read | object signatures | Getting a specific signature. |
| GET | api/4.0/organizations | read | organization object | Listing organizations. |
| POST | api/4.0/organizations | write | organization object | Create an organization. |
| PATCH | api/4.0/organizations/{id} | write | organization object | Updating organization settings. |
| DELETE | api/4.0/organizations/{id} | write | organization object | Deleting an organization. |
| POST | api/4.0/endpoints/managed/{id}/{id}/remote-sessions | write | remote sessions | Starting a new remote session. |
| GET | api/4.0/endpoints/managed/{id}/{id}/remote-sessions/{id} | write | remote sessions | Getting a remote session. Kept out of read: returns the remote session URL, which controls the endpoint. |
| PATCH | api/4.0/endpoints/managed/{id}/{id}/remote-sessions/{id} | write | remote sessions | Switching a current monitor. |
| GET | api/4.0/reportdata/{id}/{id}/data | read | report data | Getting report rows. |
| GET | api/4.0/reportdata/{id}/{id}/data/{id}/drilldown | read | report data | Drilling down to details. |
| GET | api/4.0/reportdata/{id}/{id}/data/{id}/export | read | report data | Exporting report details. |
| GET | api/4.0/reportdata/{id}/{id}/errors | read | report data | Getting report errors. |
| GET | api/4.0/reportdata/{id}/{id}/export | read | report data | Exporting a report. |
| POST | api/4.0/reportdata/{id}/{id}/requery | write | report data | Re-querying a report. |
| GET | api/4.0/reports/all | read | report definition objects | Listing reports. |
| POST | api/4.0/reports/all/custom | write | report definition objects | Creating a custom report. |
| PATCH | api/4.0/reports/all/custom/{id} | write | report definition objects | Updating a custom report. |
| DELETE | api/4.0/reports/all/custom/{id} | write | report definition objects | Deleting a custom report. |
| GET | api/4.0/reports/all/{id} | read | report definition objects | Listing reports and categories. |
| GET | api/4.0/me/report-subscriptions | read | report subscriptions | Listing report subscriptions. |
| POST | api/4.0/me/report-subscriptions | write | report subscriptions | Creating a new report subscription. |
| PATCH | api/4.0/me/report-subscriptions/{id} | write | report subscriptions | Updating the report subscription. |
| DELETE | api/4.0/me/report-subscriptions/{id} | write | report subscriptions | Deleting the report subscription. |
| GET | api/4.0/permissions | read | role-based access control | Listing permission templates. |
| GET | api/4.0/roles | read | role-based access control | Listing roles. |
| POST | api/4.0/roles | write | role-based access control | Creating a role. |
| GET | api/4.0/roles/{id} | read | role-based access control | Getting a specific role. |
| PATCH | api/4.0/roles/{id} | write | role-based access control | Updating a specific role. |
| DELETE | api/4.0/roles/{id} | write | role-based access control | Deleting a specific role. |
| POST | api/4.0/roles/{id}/clone | write | role-based access control | Cloning a role. |
| GET | api/4.0/roles/{id}/users | read | role-based access control | Listing users in a specific role. |
| POST | api/4.0/roles/{id}/users/{id} | write | role-based access control | Assigning user to a specific role. |
| DELETE | api/4.0/roles/{id}/users/{id} | write | role-based access control | Unassigning user from a specific role. |
| GET | api/4.0/automations/schedules/{id} | read | schedules | Listing automation schedules. |
| POST | api/4.0/automations/schedules/{id} | write | schedules | Create a automation schedule. |
| GET | api/4.0/automations/schedules/{id}/{id} | read | schedules | Getting a specific automation schedule. |
| PATCH | api/4.0/automations/schedules/{id}/{id} | write | schedules | Updating a automation schedule. |
| DELETE | api/4.0/automations/schedules/{id}/{id} | write | schedules | Deleting a automation schedule. |
| GET | api/4.0/automations/schedules/{id}/{id}/deployment-statuses | read | schedules | Getting the deployment statuses of a automation. |
| GET | api/4.0/scripts/all | read | script library | Listing scripts. |
| POST | api/4.0/scripts/all | write | script library | Creating a custom script. |
| GET | api/4.0/scripts/all/{id} | read | script library | Getting a specific script. |
| PATCH | api/4.0/scripts/all/{id} | write | script library | Updating a custom script. |
| DELETE | api/4.0/scripts/all/{id} | write | script library | Deleting a custom script. |
| GET | api/4.0/search/{id} | read | search | Search an organization’s endpoints, software and other objects by name. |
| GET | api/4.0/software-repository/{id} | read | software repository | List Software Repository packages. |
| POST | api/4.0/software-repository/{id} | write | software repository | Create new Software Repository package. |
| GET | api/4.0/software-repository/{id}/match-conflicts | read | software repository | Check for Software Repository package matching conflicts before creating a new package version. |
| GET | api/4.0/software-repository/{id}/{id} | read | software repository | Get Software Repository package settings. |
| PATCH | api/4.0/software-repository/{id}/{id} | write | software repository | Update Software Repository package settings. |
| DELETE | api/4.0/software-repository/{id}/{id} | write | software repository | Delete custom Software Repository package. |
| POST | api/4.0/software-repository/{id}/{id}/clone | write | software repository | Clone Software Repository package. |
| GET | api/4.0/software-repository/{id}/{id}/match-conflicts | read | software repository | Check for package matching conflicts when editing and existing package version. |
| POST | api/4.0/software-repository/{id}/{id}/versions | write | software repository | Create new version in Software Repository package. |
| GET | api/4.0/software-repository/{id}/{id}/versions/{id} | read | software repository | Get version in Software Repository package. |
| PATCH | api/4.0/software-repository/{id}/{id}/versions/{id} | write | software repository | Modify version in Software Repository package. |
| DELETE | api/4.0/software-repository/{id}/{id}/versions/{id} | write | software repository | Delete version from Software Repository package. |
| POST | api/4.0/software-repository/{id}/{id}/versions/{id}/upload | write | software repository | Initialize package file upload. |
| PUT | api/4.0/software-repository/{id}/{id}/versions/{id}/upload | write | software repository | Upload package file chunks. |
| GET | api/4.0/subscription/enterprise | read | subscription | Getting enterprise license information. |
| POST | api/4.0/subscription/enterprise/quote | write | subscription | Requesting a quote. |
| POST | api/4.0/subscription/enterprise/trial | write | subscription | Request a free trial or its extension. |
| GET | api/4.0/subscription/usage/enterprise | read | subscription | Getting usage statistics for an enterprise. |
| GET | api/4.0/subscription/usage/organizations | read | subscription | Getting usage statistics for organizations. |
| GET | api/4.0/subscription/usage/organizations/{id} | read | subscription | Getting usage statistics for a specific organization. |
| GET | api/4.0/updates/{id} | read | updates (patches) | Listing missing updates. |
| POST | api/4.0/updates/{id}/approvals | write | updates (patches) | Approving, declining, or resetting updates in bulk. |
| GET | api/4.0/updates/{id}/{id} | read | updates (patches) | Listing updates for a package. |
| GET | api/4.0/updates/{id}/{id}/versions/{id}/endpoints | read | updates (patches) | Listing endpoints missing a specific update. |
| GET | api/4.0/me | read | users management | Get the current user settings. |
| PATCH | api/4.0/me | write | users management | Update the current user settings. |
| GET | api/4.0/users | read | users management | Listing users. |
| POST | api/4.0/users | write | users management | Create new user. |
| GET | api/4.0/users/{id} | read | users management | Get a user. |
| PATCH | api/4.0/users/{id} | write | users management | Update a user. |
| DELETE | api/4.0/users/{id} | write | users management | Delete a user. |
| GET | api/4.0/users/{id}/roles | read | users management | List the roles assigned to a user. |
| GET | api/4.0/CVE-descriptions/{id} | read | vulnerability management | Detailed information on a specific vulnerability in general (not for an organization), including CVE details like attack vector. |
| GET | api/4.0/vulnerabilities/{id} | read | vulnerability management | List of all vulnerable software within the organization. |
| GET | api/4.0/vulnerabilities/{id}/{id} | read | vulnerability management | Detailed information on a specific vulnerability within an organization, including CVE details like attack vector. |
| GET | api/4.0/vulnerabilities/{id}/{id}/endpoints | read | vulnerability management | Lists endpoints in an organization affected by a specific vulnerability. |
| GET | api/4.0/vulnerabilities/{id}/{id}/remediations | read | vulnerability management | Lists past remediation actions for a specific vulnerability. |
| POST | api/4.0/vulnerabilities/{id}/{id}/remediations | write | vulnerability management | Documents applied compensating controls for a specific vulnerability. |
| PATCH | api/4.0/vulnerabilities/{id}/{id}/remediations/{id} | write | vulnerability management | Updates record of compensating controls when remediation changes. |
| DELETE | api/4.0/vulnerabilities/{id}/{id}/remediations/{id} | write | vulnerability management | Deletes remediation record of compensating controls. |
