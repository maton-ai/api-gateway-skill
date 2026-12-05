# GitLab access policy

An access policy limits which endpoints GitLab connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/gitlab#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for GitLab: its 601 read-only endpoints, plus deny rules for the 1 write endpoint a read rule would otherwise match. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create gitlab --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v4/ai/duo_workflows/code_review/custom_instructions"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/list_tools"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/workflows/agent_privileges"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/workflows/{id}"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/workflows/{id}/capsules"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/workflows/{id}/catalog_items"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/workflows/{id}/checkpoints"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/workflows/{id}/checkpoints/by_thread_ts"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/workflows/{id}/checkpoints/{id}"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/workflows/{id}/events"},
    {"method": "GET", "path": "api/v4/ai/duo_workflows/ws"},
    {"method": "GET", "path": "api/v4/analytics/code_review"},
    {"method": "GET", "path": "api/v4/analytics/group_activity/issues_count"},
    {"method": "GET", "path": "api/v4/analytics/group_activity/merge_requests_count"},
    {"method": "GET", "path": "api/v4/analytics/group_activity/new_members_count"},
    {"method": "GET", "path": "api/v4/audit_events"},
    {"method": "GET", "path": "api/v4/audit_events/{id}"},
    {"method": "GET", "path": "api/v4/avatar"},
    {"method": "GET", "path": "api/v4/bulk_imports"},
    {"method": "GET", "path": "api/v4/bulk_imports/entities"},
    {"method": "GET", "path": "api/v4/bulk_imports/{id}"},
    {"method": "GET", "path": "api/v4/bulk_imports/{id}/entities"},
    {"method": "GET", "path": "api/v4/bulk_imports/{id}/entities/{id}"},
    {"method": "GET", "path": "api/v4/bulk_imports/{id}/entities/{id}/failures"},
    {"method": "GET", "path": "api/v4/ci/catalog/bundled_components"},
    {"method": "GET", "path": "api/v4/ci/catalog/bundled_components/component"},
    {"method": "GET", "path": "api/v4/ci/catalog/bundled_components/version"},
    {"method": "GET", "path": "api/v4/dependency_list_exports/{id}"},
    {"method": "GET", "path": "api/v4/dependency_list_exports/{id}/download"},
    {"method": "GET", "path": "api/v4/deploy_keys"},
    {"method": "GET", "path": "api/v4/deploy_tokens"},
    {"method": "GET", "path": "api/v4/events"},
    {"method": "POST", "path": "api/v4/glql"},
    {"method": "GET", "path": "api/v4/glql/schema"},
    {"method": "GET", "path": "api/v4/groups"},
    {"method": "GET", "path": "api/v4/groups/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/(-/)epics/{id}/epics"},
    {"method": "GET", "path": "api/v4/groups/{id}/(-/)search"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/epics"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/epics/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/epics/{id}/issues"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/children"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/closing_merge_requests"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/current_user_todos"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/discussions"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/discussions/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/discussions/{id}/notes"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/discussions/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/email_participants"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/feature_flags"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/linked_items"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/linked_resources"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/notes"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/related_branches"},
    {"method": "GET", "path": "api/v4/groups/{id}/-/work_items/{id}/related_merge_requests"},
    {"method": "GET", "path": "api/v4/groups/{id}/access_requests"},
    {"method": "GET", "path": "api/v4/groups/{id}/access_tokens"},
    {"method": "GET", "path": "api/v4/groups/{id}/access_tokens/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/applications"},
    {"method": "GET", "path": "api/v4/groups/{id}/applications/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/approval_rules"},
    {"method": "GET", "path": "api/v4/groups/{id}/audit_events"},
    {"method": "GET", "path": "api/v4/groups/{id}/audit_events/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/avatar"},
    {"method": "GET", "path": "api/v4/groups/{id}/badges"},
    {"method": "GET", "path": "api/v4/groups/{id}/badges/render"},
    {"method": "GET", "path": "api/v4/groups/{id}/badges/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/billable_members"},
    {"method": "GET", "path": "api/v4/groups/{id}/billable_members/{id}/indirect"},
    {"method": "GET", "path": "api/v4/groups/{id}/billable_members/{id}/memberships"},
    {"method": "GET", "path": "api/v4/groups/{id}/boards"},
    {"method": "GET", "path": "api/v4/groups/{id}/boards/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/boards/{id}/lists"},
    {"method": "GET", "path": "api/v4/groups/{id}/boards/{id}/lists/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/deploy_tokens"},
    {"method": "GET", "path": "api/v4/groups/{id}/deploy_tokens/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/descendant_groups"},
    {"method": "GET", "path": "api/v4/groups/{id}/dora/metrics"},
    {"method": "GET", "path": "api/v4/groups/{id}/enterprise_users"},
    {"method": "GET", "path": "api/v4/groups/{id}/enterprise_users/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epic_boards"},
    {"method": "GET", "path": "api/v4/groups/{id}/epic_boards/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epic_boards/{id}/lists"},
    {"method": "GET", "path": "api/v4/groups/{id}/epic_boards/{id}/lists/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/award_emoji/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/discussions"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/discussions/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/discussions/{id}/notes"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/discussions/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/issues"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/notes"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/notes/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/notes/{id}/award_emoji/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/related_epics"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/resource_label_events"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/resource_label_events/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/resource_state_events"},
    {"method": "GET", "path": "api/v4/groups/{id}/epics/{id}/resource_state_events/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/export/download"},
    {"method": "GET", "path": "api/v4/groups/{id}/export_relations/download"},
    {"method": "GET", "path": "api/v4/groups/{id}/export_relations/status"},
    {"method": "GET", "path": "api/v4/groups/{id}/groups/shared"},
    {"method": "GET", "path": "api/v4/groups/{id}/invitations"},
    {"method": "GET", "path": "api/v4/groups/{id}/invited_groups"},
    {"method": "GET", "path": "api/v4/groups/{id}/issues"},
    {"method": "GET", "path": "api/v4/groups/{id}/issues_statistics"},
    {"method": "GET", "path": "api/v4/groups/{id}/iterations"},
    {"method": "GET", "path": "api/v4/groups/{id}/labels"},
    {"method": "GET", "path": "api/v4/groups/{id}/labels/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/manage/personal_access_tokens"},
    {"method": "GET", "path": "api/v4/groups/{id}/manage/resource_access_tokens"},
    {"method": "GET", "path": "api/v4/groups/{id}/manage/ssh_keys"},
    {"method": "GET", "path": "api/v4/groups/{id}/member_roles"},
    {"method": "GET", "path": "api/v4/groups/{id}/members"},
    {"method": "GET", "path": "api/v4/groups/{id}/members/all"},
    {"method": "GET", "path": "api/v4/groups/{id}/members/all/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/members/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/merge_request_approval_setting"},
    {"method": "GET", "path": "api/v4/groups/{id}/merge_requests"},
    {"method": "GET", "path": "api/v4/groups/{id}/milestones"},
    {"method": "GET", "path": "api/v4/groups/{id}/milestones/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/milestones/{id}/burndown_events"},
    {"method": "GET", "path": "api/v4/groups/{id}/milestones/{id}/issues"},
    {"method": "GET", "path": "api/v4/groups/{id}/milestones/{id}/merge_requests"},
    {"method": "GET", "path": "api/v4/groups/{id}/notification_settings"},
    {"method": "GET", "path": "api/v4/groups/{id}/packages"},
    {"method": "GET", "path": "api/v4/groups/{id}/pending_members"},
    {"method": "GET", "path": "api/v4/groups/{id}/placeholder_reassignments"},
    {"method": "GET", "path": "api/v4/groups/{id}/projects"},
    {"method": "GET", "path": "api/v4/groups/{id}/projects/shared"},
    {"method": "GET", "path": "api/v4/groups/{id}/protected_branches"},
    {"method": "GET", "path": "api/v4/groups/{id}/protected_branches/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/protected_environments"},
    {"method": "GET", "path": "api/v4/groups/{id}/protected_environments/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/provisioned_users"},
    {"method": "GET", "path": "api/v4/groups/{id}/push_rule"},
    {"method": "GET", "path": "api/v4/groups/{id}/registry/repositories"},
    {"method": "GET", "path": "api/v4/groups/{id}/related_epic_links"},
    {"method": "GET", "path": "api/v4/groups/{id}/releases"},
    {"method": "GET", "path": "api/v4/groups/{id}/runners"},
    {"method": "GET", "path": "api/v4/groups/{id}/saml/identities"},
    {"method": "GET", "path": "api/v4/groups/{id}/saml/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/saml_group_links"},
    {"method": "GET", "path": "api/v4/groups/{id}/saml_group_links/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/saml_users"},
    {"method": "GET", "path": "api/v4/groups/{id}/scim/identities"},
    {"method": "GET", "path": "api/v4/groups/{id}/scim/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/service_accounts"},
    {"method": "GET", "path": "api/v4/groups/{id}/service_accounts/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/service_accounts/{id}/personal_access_tokens"},
    {"method": "GET", "path": "api/v4/groups/{id}/ssh_certificates"},
    {"method": "GET", "path": "api/v4/groups/{id}/subgroups"},
    {"method": "GET", "path": "api/v4/groups/{id}/transfer_locations"},
    {"method": "GET", "path": "api/v4/groups/{id}/uploads"},
    {"method": "GET", "path": "api/v4/groups/{id}/uploads/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/uploads/{id}/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/wiki_pages/{id}/notes"},
    {"method": "GET", "path": "api/v4/groups/{id}/wiki_pages/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/groups/{id}/wikis"},
    {"method": "GET", "path": "api/v4/groups/{id}/wikis/{id}"},
    {"method": "GET", "path": "api/v4/issues"},
    {"method": "GET", "path": "api/v4/issues/{id}"},
    {"method": "GET", "path": "api/v4/issues_statistics"},
    {"method": "GET", "path": "api/v4/job"},
    {"method": "GET", "path": "api/v4/jobs/{id}/sbom_scans/{id}"},
    {"method": "GET", "path": "api/v4/keys"},
    {"method": "GET", "path": "api/v4/keys/{id}"},
    {"method": "POST", "path": "api/v4/markdown"},
    {"method": "GET", "path": "api/v4/mcp"},
    {"method": "GET", "path": "api/v4/member_roles"},
    {"method": "GET", "path": "api/v4/merge_requests"},
    {"method": "GET", "path": "api/v4/metadata"},
    {"method": "GET", "path": "api/v4/namespaces"},
    {"method": "GET", "path": "api/v4/namespaces/storage/limit_exclusions"},
    {"method": "GET", "path": "api/v4/namespaces/{id}"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/children"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/closing_merge_requests"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/current_user_todos"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/discussions"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id}"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id}/notes"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/email_participants"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/feature_flags"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/linked_items"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/linked_resources"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/notes"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/related_branches"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/-/work_items/{id}/related_merge_requests"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/exists"},
    {"method": "GET", "path": "api/v4/namespaces/{id}/gitlab_subscription"},
    {"method": "GET", "path": "api/v4/notification_settings"},
    {"method": "GET", "path": "api/v4/occurrences/vulnerabilities"},
    {"method": "GET", "path": "api/v4/organizations/{id}/users"},
    {"method": "GET", "path": "api/v4/organizations/{id}/users/{id}"},
    {"method": "GET", "path": "api/v4/packages/terraform/modules/v1/{id}/{id}/{id}"},
    {"method": "GET", "path": "api/v4/packages/terraform/modules/v1/{id}/{id}/{id}/versions"},
    {"method": "GET", "path": "api/v4/packages/terraform/modules/v1/{id}/{id}/{id}/{id}"},
    {"method": "GET", "path": "api/v4/pages/domains"},
    {"method": "GET", "path": "api/v4/personal_access_tokens"},
    {"method": "GET", "path": "api/v4/personal_access_tokens/self"},
    {"method": "GET", "path": "api/v4/personal_access_tokens/self/associations"},
    {"method": "GET", "path": "api/v4/personal_access_tokens/{id}"},
    {"method": "GET", "path": "api/v4/pipelines"},
    {"method": "GET", "path": "api/v4/project_aliases"},
    {"method": "GET", "path": "api/v4/project_aliases/{id}"},
    {"method": "GET", "path": "api/v4/projects"},
    {"method": "GET", "path": "api/v4/projects/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/(-/)search"},
    {"method": "GET", "path": "api/v4/projects/{id}/(-/)search/semantic"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/children"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/closing_merge_requests"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/current_user_todos"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/discussions"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/discussions/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/discussions/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/discussions/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/email_participants"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/feature_flags"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/linked_items"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/linked_resources"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/related_branches"},
    {"method": "GET", "path": "api/v4/projects/{id}/-/work_items/{id}/related_merge_requests"},
    {"method": "GET", "path": "api/v4/projects/{id}/access_requests"},
    {"method": "GET", "path": "api/v4/projects/{id}/access_tokens"},
    {"method": "GET", "path": "api/v4/projects/{id}/access_tokens/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/ai_agent/sessions"},
    {"method": "GET", "path": "api/v4/projects/{id}/alert_management_alerts/{id}/metric_images"},
    {"method": "GET", "path": "api/v4/projects/{id}/analytics/deployment_frequency"},
    {"method": "GET", "path": "api/v4/projects/{id}/approval_rules"},
    {"method": "GET", "path": "api/v4/projects/{id}/approval_rules/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/approval_settings"},
    {"method": "GET", "path": "api/v4/projects/{id}/approvals"},
    {"method": "GET", "path": "api/v4/projects/{id}/attestations/signing_certificates"},
    {"method": "GET", "path": "api/v4/projects/{id}/attestations/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/attestations/{id}/download"},
    {"method": "GET", "path": "api/v4/projects/{id}/audit_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/audit_events/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/avatar"},
    {"method": "GET", "path": "api/v4/projects/{id}/badges"},
    {"method": "GET", "path": "api/v4/projects/{id}/badges/render"},
    {"method": "GET", "path": "api/v4/projects/{id}/badges/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/boards"},
    {"method": "GET", "path": "api/v4/projects/{id}/boards/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/boards/{id}/lists"},
    {"method": "GET", "path": "api/v4/projects/{id}/boards/{id}/lists/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/ci/lint"},
    {"method": "POST", "path": "api/v4/projects/{id}/ci/lint"},
    {"method": "GET", "path": "api/v4/projects/{id}/cluster_agents"},
    {"method": "GET", "path": "api/v4/projects/{id}/cluster_agents/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/cluster_agents/{id}/tokens"},
    {"method": "GET", "path": "api/v4/projects/{id}/cluster_agents/{id}/tokens/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/cluster_agents/{id}/url_configurations"},
    {"method": "GET", "path": "api/v4/projects/{id}/cluster_agents/{id}/url_configurations/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/dependencies"},
    {"method": "GET", "path": "api/v4/projects/{id}/deploy_keys"},
    {"method": "GET", "path": "api/v4/projects/{id}/deploy_keys/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/deploy_tokens"},
    {"method": "GET", "path": "api/v4/projects/{id}/deploy_tokens/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/deployments"},
    {"method": "GET", "path": "api/v4/projects/{id}/deployments/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/deployments/{id}/merge_requests"},
    {"method": "GET", "path": "api/v4/projects/{id}/dora/metrics"},
    {"method": "GET", "path": "api/v4/projects/{id}/environments"},
    {"method": "GET", "path": "api/v4/projects/{id}/environments/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/error_tracking/settings"},
    {"method": "GET", "path": "api/v4/projects/{id}/events"},
    {"method": "GET", "path": "api/v4/projects/{id}/export"},
    {"method": "GET", "path": "api/v4/projects/{id}/export/download"},
    {"method": "GET", "path": "api/v4/projects/{id}/export_relations/download"},
    {"method": "GET", "path": "api/v4/projects/{id}/export_relations/status"},
    {"method": "GET", "path": "api/v4/projects/{id}/external_status_checks"},
    {"method": "GET", "path": "api/v4/projects/{id}/feature_flags"},
    {"method": "GET", "path": "api/v4/projects/{id}/feature_flags/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/feature_flags_settings"},
    {"method": "GET", "path": "api/v4/projects/{id}/feature_flags_user_lists"},
    {"method": "GET", "path": "api/v4/projects/{id}/feature_flags_user_lists/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/forks"},
    {"method": "GET", "path": "api/v4/projects/{id}/freeze_periods"},
    {"method": "GET", "path": "api/v4/projects/{id}/freeze_periods/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/google_cloud/setup/runner_deployment_project.sh"},
    {"method": "GET", "path": "api/v4/projects/{id}/groups"},
    {"method": "GET", "path": "api/v4/projects/{id}/import"},
    {"method": "GET", "path": "api/v4/projects/{id}/invitations"},
    {"method": "GET", "path": "api/v4/projects/{id}/invited_groups"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/award_emoji/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/closed_by"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/discussions"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/discussions/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/discussions/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/discussions/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/links"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/links/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/metric_images"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/notes/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/notes/{id}/award_emoji/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/participants"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/related_merge_requests"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_iteration_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_iteration_events/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_label_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_label_events/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_milestone_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_milestone_events/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_state_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_state_events/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_weight_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/resource_weight_events/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/time_stats"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues/{id}/user_agent_detail"},
    {"method": "GET", "path": "api/v4/projects/{id}/issues_statistics"},
    {"method": "GET", "path": "api/v4/projects/{id}/iterations"},
    {"method": "GET", "path": "api/v4/projects/{id}/job_token_scope"},
    {"method": "GET", "path": "api/v4/projects/{id}/job_token_scope/allowlist"},
    {"method": "GET", "path": "api/v4/projects/{id}/job_token_scope/groups_allowlist"},
    {"method": "GET", "path": "api/v4/projects/{id}/jobs"},
    {"method": "GET", "path": "api/v4/projects/{id}/jobs/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/labels"},
    {"method": "GET", "path": "api/v4/projects/{id}/labels/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/languages"},
    {"method": "GET", "path": "api/v4/projects/{id}/members"},
    {"method": "GET", "path": "api/v4/projects/{id}/members/all"},
    {"method": "GET", "path": "api/v4/projects/{id}/members/all/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/members/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_request_approval_setting"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/approval_rules"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/approval_rules/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/approval_state"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/approvals"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/award_emoji/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/blockees"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/blocks"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/blocks/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/changes"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/closes_issues"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/commits"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/context_commits"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/diffs"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/discussions"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/discussions/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/discussions/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/discussions/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/draft_notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/draft_notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/merge_ref"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/notes/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/notes/{id}/award_emoji/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/participants"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/pipelines"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/raw_diffs"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/related_issues"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/resource_label_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/resource_label_events/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/resource_milestone_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/resource_milestone_events/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/resource_state_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/resource_state_events/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/reviewers"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/status_checks"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/time_stats"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/versions"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_requests/{id}/versions/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_trains"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_trains/merge_requests/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/merge_trains/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/milestones"},
    {"method": "GET", "path": "api/v4/projects/{id}/milestones/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/milestones/{id}/burndown_events"},
    {"method": "GET", "path": "api/v4/projects/{id}/milestones/{id}/issues"},
    {"method": "GET", "path": "api/v4/projects/{id}/milestones/{id}/merge_requests"},
    {"method": "GET", "path": "api/v4/projects/{id}/mirror/pull"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/get"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/get-by-name"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/list"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/metrics/get-history"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/model-versions/get"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/model-versions/get-download-uri"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/alias"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/get"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/search"},
    {"method": "GET", "path": "api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/get"},
    {"method": "GET", "path": "api/v4/projects/{id}/notification_settings"},
    {"method": "GET", "path": "api/v4/projects/{id}/packages"},
    {"method": "GET", "path": "api/v4/projects/{id}/packages/go/{id}/@v/list"},
    {"method": "GET", "path": "api/v4/projects/{id}/packages/go/{id}/@v/{id}.info"},
    {"method": "GET", "path": "api/v4/projects/{id}/packages/protection/rules"},
    {"method": "GET", "path": "api/v4/projects/{id}/packages/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/packages/{id}/package_files"},
    {"method": "GET", "path": "api/v4/projects/{id}/packages/{id}/pipelines"},
    {"method": "GET", "path": "api/v4/projects/{id}/pages"},
    {"method": "GET", "path": "api/v4/projects/{id}/pages/domains"},
    {"method": "GET", "path": "api/v4/projects/{id}/pages/domains/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/pages_access"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipeline_schedules"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipeline_schedules/{id}/pipelines"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipelines"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipelines/latest"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipelines/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipelines/{id}/bridges"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipelines/{id}/jobs"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipelines/{id}/test_report"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipelines/{id}/test_report_summary"},
    {"method": "GET", "path": "api/v4/projects/{id}/pipelines/{id}/trigger_jobs"},
    {"method": "GET", "path": "api/v4/projects/{id}/protected_branches"},
    {"method": "GET", "path": "api/v4/projects/{id}/protected_branches/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/protected_environments"},
    {"method": "GET", "path": "api/v4/projects/{id}/protected_environments/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/protected_tags"},
    {"method": "GET", "path": "api/v4/projects/{id}/protected_tags/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/push_rule"},
    {"method": "GET", "path": "api/v4/projects/{id}/registry/protection/repository/rules"},
    {"method": "GET", "path": "api/v4/projects/{id}/registry/protection/tag/rules"},
    {"method": "GET", "path": "api/v4/projects/{id}/registry/repositories"},
    {"method": "GET", "path": "api/v4/projects/{id}/registry/repositories/{id}/tags"},
    {"method": "GET", "path": "api/v4/projects/{id}/registry/repositories/{id}/tags/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/relation-imports"},
    {"method": "GET", "path": "api/v4/projects/{id}/releases"},
    {"method": "GET", "path": "api/v4/projects/{id}/releases/permalink/latest"},
    {"method": "GET", "path": "api/v4/projects/{id}/releases/permalink/latest/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/releases/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/releases/{id}/assets/links"},
    {"method": "GET", "path": "api/v4/projects/{id}/releases/{id}/assets/links/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/releases/{id}/downloads/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/remote_mirrors"},
    {"method": "GET", "path": "api/v4/projects/{id}/remote_mirrors/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/remote_mirrors/{id}/public_key"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/archive"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/blobs/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/blobs/{id}/raw"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/branches"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/branches/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/changed_paths"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/changelog"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/comments"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/diff"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/discussions"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/discussions/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/discussions/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/discussions/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/merge_requests"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/refs"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/sequence"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/signature"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/commits/{id}/statuses"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/compare"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/contributors"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/diff_stats"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/diverging_commits"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/files/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/files/{id}/blame"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/files/{id}/raw"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/health"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/merge_base"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/tags"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/tags/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/tags/{id}/signature"},
    {"method": "GET", "path": "api/v4/projects/{id}/repository/tree"},
    {"method": "GET", "path": "api/v4/projects/{id}/resource_groups"},
    {"method": "GET", "path": "api/v4/projects/{id}/resource_groups/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/resource_groups/{id}/current_job"},
    {"method": "GET", "path": "api/v4/projects/{id}/resource_groups/{id}/upcoming_jobs"},
    {"method": "GET", "path": "api/v4/projects/{id}/runners"},
    {"method": "GET", "path": "api/v4/projects/{id}/secure_files"},
    {"method": "GET", "path": "api/v4/projects/{id}/secure_files/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/security_settings"},
    {"method": "GET", "path": "api/v4/projects/{id}/service_accounts"},
    {"method": "GET", "path": "api/v4/projects/{id}/service_accounts/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/service_accounts/{id}/personal_access_tokens"},
    {"method": "GET", "path": "api/v4/projects/{id}/share_locations"},
    {"method": "GET", "path": "api/v4/projects/{id}/snapshot"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/award_emoji/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/discussions"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/discussions/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/discussions/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/discussions/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/files/{id}/{id}/raw"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/notes/{id}/award_emoji"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/notes/{id}/award_emoji/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/raw"},
    {"method": "GET", "path": "api/v4/projects/{id}/snippets/{id}/user_agent_detail"},
    {"method": "GET", "path": "api/v4/projects/{id}/starrers"},
    {"method": "GET", "path": "api/v4/projects/{id}/statistics"},
    {"method": "GET", "path": "api/v4/projects/{id}/storage"},
    {"method": "GET", "path": "api/v4/projects/{id}/templates/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/templates/{id}/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/terraform/state_protection_rules"},
    {"method": "GET", "path": "api/v4/projects/{id}/transfer_locations"},
    {"method": "GET", "path": "api/v4/projects/{id}/uploads"},
    {"method": "GET", "path": "api/v4/projects/{id}/uploads/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/uploads/{id}/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/users"},
    {"method": "GET", "path": "api/v4/projects/{id}/vulnerabilities"},
    {"method": "GET", "path": "api/v4/projects/{id}/vulnerabilities/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/vulnerabilities/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/vulnerability_findings"},
    {"method": "GET", "path": "api/v4/projects/{id}/wiki_pages/{id}/notes"},
    {"method": "GET", "path": "api/v4/projects/{id}/wiki_pages/{id}/notes/{id}"},
    {"method": "GET", "path": "api/v4/projects/{id}/wikis"},
    {"method": "GET", "path": "api/v4/projects/{id}/wikis/{id}"},
    {"method": "GET", "path": "api/v4/registry/repositories/{id}"},
    {"method": "GET", "path": "api/v4/runners"},
    {"method": "GET", "path": "api/v4/runners/all"},
    {"method": "GET", "path": "api/v4/runners/router/discovery"},
    {"method": "GET", "path": "api/v4/runners/{id}"},
    {"method": "GET", "path": "api/v4/runners/{id}/jobs"},
    {"method": "GET", "path": "api/v4/runners/{id}/managers"},
    {"method": "GET", "path": "api/v4/runners/{id}/projects"},
    {"method": "GET", "path": "api/v4/search"},
    {"method": "GET", "path": "api/v4/security/vulnerability_archive_exports/{id}"},
    {"method": "GET", "path": "api/v4/security/vulnerability_archive_exports/{id}/download"},
    {"method": "GET", "path": "api/v4/security/vulnerability_exports/{id}"},
    {"method": "GET", "path": "api/v4/security/vulnerability_exports/{id}/download"},
    {"method": "GET", "path": "api/v4/service_accounts"},
    {"method": "GET", "path": "api/v4/snippets"},
    {"method": "GET", "path": "api/v4/snippets/all"},
    {"method": "GET", "path": "api/v4/snippets/public"},
    {"method": "GET", "path": "api/v4/snippets/{id}"},
    {"method": "GET", "path": "api/v4/snippets/{id}/files/{id}/{id}/raw"},
    {"method": "GET", "path": "api/v4/snippets/{id}/raw"},
    {"method": "GET", "path": "api/v4/snippets/{id}/user_agent_detail"},
    {"method": "GET", "path": "api/v4/templates/dockerfiles"},
    {"method": "GET", "path": "api/v4/templates/dockerfiles/{id}"},
    {"method": "GET", "path": "api/v4/templates/gitignores"},
    {"method": "GET", "path": "api/v4/templates/gitignores/{id}"},
    {"method": "GET", "path": "api/v4/templates/gitlab_ci_ymls"},
    {"method": "GET", "path": "api/v4/templates/gitlab_ci_ymls/{id}"},
    {"method": "GET", "path": "api/v4/templates/licenses"},
    {"method": "GET", "path": "api/v4/templates/licenses/{id}"},
    {"method": "GET", "path": "api/v4/todos"},
    {"method": "GET", "path": "api/v4/topics"},
    {"method": "GET", "path": "api/v4/topics/{id}"},
    {"method": "GET", "path": "api/v4/user"},
    {"method": "GET", "path": "api/v4/user/activities"},
    {"method": "GET", "path": "api/v4/user/emails"},
    {"method": "GET", "path": "api/v4/user/emails/{id}"},
    {"method": "GET", "path": "api/v4/user/gpg_keys"},
    {"method": "GET", "path": "api/v4/user/gpg_keys/{id}"},
    {"method": "GET", "path": "api/v4/user/keys"},
    {"method": "GET", "path": "api/v4/user/keys/{id}"},
    {"method": "GET", "path": "api/v4/user/preferences"},
    {"method": "GET", "path": "api/v4/user/status"},
    {"method": "GET", "path": "api/v4/user/support_pin"},
    {"method": "GET", "path": "api/v4/user_counts"},
    {"method": "GET", "path": "api/v4/users"},
    {"method": "GET", "path": "api/v4/users/{id}"},
    {"method": "GET", "path": "api/v4/users/{id}/associations_count"},
    {"method": "GET", "path": "api/v4/users/{id}/contributed_projects"},
    {"method": "GET", "path": "api/v4/users/{id}/emails"},
    {"method": "GET", "path": "api/v4/users/{id}/events"},
    {"method": "GET", "path": "api/v4/users/{id}/followers"},
    {"method": "GET", "path": "api/v4/users/{id}/following"},
    {"method": "GET", "path": "api/v4/users/{id}/gpg_keys"},
    {"method": "GET", "path": "api/v4/users/{id}/gpg_keys/{id}"},
    {"method": "GET", "path": "api/v4/users/{id}/impersonation_tokens"},
    {"method": "GET", "path": "api/v4/users/{id}/impersonation_tokens/{id}"},
    {"method": "GET", "path": "api/v4/users/{id}/keys"},
    {"method": "GET", "path": "api/v4/users/{id}/keys/{id}"},
    {"method": "GET", "path": "api/v4/users/{id}/memberships"},
    {"method": "GET", "path": "api/v4/users/{id}/project_deploy_keys"},
    {"method": "GET", "path": "api/v4/users/{id}/projects"},
    {"method": "GET", "path": "api/v4/users/{id}/starred_projects"},
    {"method": "GET", "path": "api/v4/users/{id}/status"},
    {"method": "GET", "path": "api/v4/users/{id}/support_pin"},
    {"method": "GET", "path": "api/v4/version"},
    {"method": "GET", "path": "api/v4/vulnerabilities/{id}"},
    {"method": "GET", "path": "api/v4/vulnerabilities/{id}/issue_links"},
    {"method": "GET", "path": "api/v4/web_commits/public_key"}
  ],
  "deny": [
    {"method": "GET", "path": "api/v4/packages/terraform/modules/v1/{id}/{id}/{id}/download"}
  ]
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/gitlab#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The GitLab endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| POST | api/graphql (queries only) | write | graphql | Run GraphQL queries: read projects, groups, issues, merge requests, pipelines and users. Kept out of read: queries can also read CI/CD variable values, job logs and other secrets. |
| POST | api/graphql (mutations only) | write | graphql | Run GraphQL mutations: create or change issues, merge requests, labels, notes and other objects. |
| POST | api/v4/ai/duo_workflows/agent_workflows | write | gitlab duo workflows | Create workflow persistence (agent-initiated, limited privileges). |
| POST | api/v4/ai/duo_workflows/code_review/add_comments | write | gitlab duo workflows | Add code review comments to a merge request. |
| GET | api/v4/ai/duo_workflows/code_review/custom_instructions | read | gitlab duo workflows | Fetch the Duo Code Review custom instructions for a merge request. |
| POST | api/v4/ai/duo_workflows/direct_access | write | gitlab duo workflows | Connection details for accessing Duo Agent Platform Service directly. |
| GET | api/v4/ai/duo_workflows/list_tools | read | gitlab duo workflows | List Duo Agent Platform tools. |
| POST | api/v4/ai/duo_workflows/revoke_token | write | gitlab duo workflows | Revoke ai_workflows token. |
| POST | api/v4/ai/duo_workflows/tools/risk_assessment/results | write | gitlab duo workflows | Submit risk assessment results for a merge request. |
| POST | api/v4/ai/duo_workflows/workflows | write | gitlab duo workflows | Create a flow. |
| GET | api/v4/ai/duo_workflows/workflows/agent_privileges | read | gitlab duo workflows | List all agent privileges. |
| GET | api/v4/ai/duo_workflows/workflows/{id} | read | gitlab duo workflows | Get workflow details. |
| PATCH | api/v4/ai/duo_workflows/workflows/{id} | write | gitlab duo workflows | Update the workflow status. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/audit_events | write | gitlab duo workflows | Ingest AI audit events from Duo Workflow Service. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/capsules | read | gitlab duo workflows | List session capsules. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/capsules | write | gitlab duo workflows | Upload a session capsule. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/capsules/authorize | write | gitlab duo workflows | Authorize a session capsule upload. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/capsules/{id}/download | write | gitlab duo workflows | Download a session capsule. Kept out of read: the response can carry secret values. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/catalog_items | read | gitlab duo workflows | Get the AI Catalog item a workflow runs, with its sub-items. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/checkpoint_writes_batch | write | gitlab duo workflows | Create multiple workflow checkpoint writes. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/checkpoints | read | gitlab duo workflows | List all workflow checkpoints. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/checkpoints | write | gitlab duo workflows | Create workflow checkpoint. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/checkpoints/by_thread_ts | read | gitlab duo workflows | Get a workflow checkpoint reconstructed from incremental blobs. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/checkpoints/{id} | read | gitlab duo workflows | Get details on a workflow checkpoint. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/events | read | gitlab duo workflows | List all workflow events. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/events | write | gitlab duo workflows | Create workflow event. |
| PUT | api/v4/ai/duo_workflows/workflows/{id}/events/{id} | write | gitlab duo workflows | Update workflow event. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/execute | write | gitlab duo workflows | Request Duo Workflows server-side execution connection details. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/restart | write | gitlab duo workflows | Restart a failed or stopped workflow as a new session. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/resume | write | gitlab duo workflows | Resume a paused or idle workflow. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/session_files | write | gitlab duo workflows | Upload a session file. |
| POST | api/v4/ai/duo_workflows/workflows/{id}/session_files/authorize | write | gitlab duo workflows | Workhorse authorize a session file upload. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/session_files/{id} | write | gitlab duo workflows | Get a session file with its contents. Kept out of read: the response can carry secret values. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/session_files/{id}/raw | write | gitlab duo workflows | Download a session file. Kept out of read: the response can carry secret values. |
| GET | api/v4/ai/duo_workflows/workflows/{id}/trace.jsonl | write | gitlab duo workflows | Get workflow trace as JSONL. Kept out of read: the response can carry secret values. |
| GET | api/v4/ai/duo_workflows/ws | read | gitlab duo workflows | Get Duo Workflows WebSocket connection details. |
| POST | api/v4/ai/llm/git_command | write | gitlab duo | Generate Git commands from natural text. |
| POST | api/v4/ai/third_party_agents/direct_access | write | gitlab duo | Get connection details for third party agents. |
| GET | api/v4/analytics/code_review | read | code review analytics | List code review information about project. |
| GET | api/v4/analytics/group_activity/issues_count | read | analytics | Retrieve count of recently created issues for a group. |
| GET | api/v4/analytics/group_activity/merge_requests_count | read | analytics | Retrieve count of recently created merge requests for a group. |
| GET | api/v4/analytics/group_activity/new_members_count | read | analytics | Retrieve count of members recently added to a group. |
| GET | api/v4/audit_events | read | audit events | List all instance audit events. |
| GET | api/v4/audit_events/{id} | read | audit events | Retrieve an instance audit event. |
| GET | api/v4/avatar | read | avatars | Return avatar url for a user. |
| GET | api/v4/bulk_imports | read | imports | List all group or project migrations. |
| POST | api/v4/bulk_imports | write | imports | Start a group or project migration. |
| GET | api/v4/bulk_imports/entities | read | imports | List all group or project migration entities. |
| GET | api/v4/bulk_imports/{id} | read | imports | Retrieve a group or project migration. |
| POST | api/v4/bulk_imports/{id}/cancel | write | imports | Cancel a migration. |
| GET | api/v4/bulk_imports/{id}/entities | read | imports | List all group or project migration entities. |
| GET | api/v4/bulk_imports/{id}/entities/{id} | read | imports | Retrieve a group or project migration entity. |
| GET | api/v4/bulk_imports/{id}/entities/{id}/failures | read | imports | List all failed import records for a migration entity. |
| POST | api/v4/chat/completions | write | gitlab duo | Generate a Chat response. |
| GET | api/v4/ci/catalog/bundled_components | read | ci catalog | List bundled CI/CD catalog components. |
| GET | api/v4/ci/catalog/bundled_components/component | read | ci catalog | Get a bundled CI/CD catalog component. |
| GET | api/v4/ci/catalog/bundled_components/version | read | ci catalog | Get a bundled CI/CD catalog version. |
| POST | api/v4/code_suggestions/completions | write | code suggestions | Generate code completions. |
| POST | api/v4/code_suggestions/connection_details | write | code suggestions | Retrieve connection details. |
| POST | api/v4/code_suggestions/direct_access | write | code suggestions | Retrieve direct connection details for the AI Gateway. |
| POST | api/v4/code_suggestions/enabled | write | code suggestions | Validate status of Code Suggestions. |
| POST | api/v4/container_registry_event/events | write | container registry | Receives notifications from the container registry when an operation occurs. |
| GET | api/v4/dependency_list_exports/{id} | read | dependency management | Retrieve a single dependency list export. |
| GET | api/v4/dependency_list_exports/{id}/download | read | dependency management | Download dependency list export. |
| GET | api/v4/deploy_keys | read | deploy resources | List all deploy keys. |
| POST | api/v4/deploy_keys | write | deploy resources | Create a deploy key. |
| GET | api/v4/deploy_tokens | read | deploy resources | List all deploy tokens. |
| GET | api/v4/discover-cert-based-clusters | write | clusters | List all certificate-based clusters. Kept out of read: the response can carry secret values. |
| POST | api/v4/duo_code_review/evaluations | write | gitlab duo | Evaluate code review. |
| GET | api/v4/events | read | events | List all events. |
| POST | api/v4/glql | read | glql | Execute a GLQL query. |
| GET | api/v4/glql/schema | read | glql | Retrieve the GLQL schema. |
| GET | api/v4/groups | read | groups | List all groups. |
| POST | api/v4/groups | write | groups | Create a group. |
| POST | api/v4/groups/import | write | group import and export | Create a group import. |
| POST | api/v4/groups/import/authorize | write | group import and export | Workhorse authorize the group import upload. |
| GET | api/v4/groups/{id} | read | groups | Retrieve a group. |
| PUT | api/v4/groups/{id} | write | groups | Update group attributes. |
| DELETE | api/v4/groups/{id} | write | groups | Schedule a group for deletion. |
| POST | api/v4/groups/{id}/(-/)epics | write | epics | Create a new epic. |
| PUT | api/v4/groups/{id}/(-/)epics/{id} | write | epics | Update an epic. |
| DELETE | api/v4/groups/{id}/(-/)epics/{id} | write | epics | Destroy an epic. |
| GET | api/v4/groups/{id}/(-/)epics/{id}/epics | read | epics | Get related epics. |
| POST | api/v4/groups/{id}/(-/)epics/{id}/epics | write | epics | Create and relate epic to a parent. |
| POST | api/v4/groups/{id}/(-/)epics/{id}/epics/{id} | write | epics | Relate epics. |
| PUT | api/v4/groups/{id}/(-/)epics/{id}/epics/{id} | write | epics | Reorder child epics. |
| DELETE | api/v4/groups/{id}/(-/)epics/{id}/epics/{id} | write | epics | Remove epics relation. |
| POST | api/v4/groups/{id}/(-/)epics/{id}/issues/{id} | write | epics | Add an issue to an epic. |
| PUT | api/v4/groups/{id}/(-/)epics/{id}/issues/{id} | write | epics | Update a related epic link. |
| DELETE | api/v4/groups/{id}/(-/)epics/{id}/issues/{id} | write | epics | Remove an issue from the epic. |
| GET | api/v4/groups/{id}/(-/)search | read | search | Search on GitLab within a group. |
| GET | api/v4/groups/{id}/-/epics | read | epics | List all group epics. |
| GET | api/v4/groups/{id}/-/epics/{id} | read | epics | Get details of an epic. |
| GET | api/v4/groups/{id}/-/epics/{id}/issues | read | epics | List all issues for an epic. |
| GET | api/v4/groups/{id}/-/packages/maven/{id}/{id} | write | packages | Download the maven package file for a group. Kept out of read: the response can carry secret values. |
| GET | api/v4/groups/{id}/-/work_items | read | work items | List work items in a group. |
| POST | api/v4/groups/{id}/-/work_items | write | work items | Create a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id} | read | work items | Get a work item in a group. |
| PATCH | api/v4/groups/{id}/-/work_items/{id} | write | work items | Update a work item in a group. |
| DELETE | api/v4/groups/{id}/-/work_items/{id} | write | work items | Delete a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/award_emoji | read | work items | List emoji reactions on a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/children | read | work items | List child work items of a work item in a group. |
| POST | api/v4/groups/{id}/-/work_items/{id}/children/{id} | write | work items | Attach a child work item to a work item in a group. |
| PUT | api/v4/groups/{id}/-/work_items/{id}/children/{id} | write | work items | Reorder a child work item in a group. |
| DELETE | api/v4/groups/{id}/-/work_items/{id}/children/{id} | write | work items | Detach a child work item from a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/closing_merge_requests | read | work items | List closing merge requests of a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/current_user_todos | read | work items | List current user to-do items on a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/discussions | read | work items | List discussions on a work item in a group. |
| POST | api/v4/groups/{id}/-/work_items/{id}/discussions | write | work items | Create a discussion on a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/discussions/{id} | read | work items | Get a discussion on a work item in a group. |
| PUT | api/v4/groups/{id}/-/work_items/{id}/discussions/{id} | write | work items | Resolve or unresolve a discussion on a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/discussions/{id}/notes | read | work items | List notes in a discussion on a work item in a group. |
| POST | api/v4/groups/{id}/-/work_items/{id}/discussions/{id}/notes | write | work items | Create a note in a discussion on a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/discussions/{id}/notes/{id} | read | work items | Get a note in a discussion on a work item in a group. |
| PUT | api/v4/groups/{id}/-/work_items/{id}/discussions/{id}/notes/{id} | write | work items | Update a note in a discussion on a work item in a group. |
| DELETE | api/v4/groups/{id}/-/work_items/{id}/discussions/{id}/notes/{id} | write | work items | Delete a note from a discussion on a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/email_participants | read | work items | List email participants of a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/feature_flags | read | work items | List feature flags of a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/linked_items | read | work items | List linked items of a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/linked_resources | read | work items | List linked resources of a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/notes | read | work items | List notes on a work item in a group. |
| POST | api/v4/groups/{id}/-/work_items/{id}/notes | write | work items | Create a note on a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/notes/{id} | read | work items | Get a note on a work item. |
| PUT | api/v4/groups/{id}/-/work_items/{id}/notes/{id} | write | work items | Update a note on a work item. |
| DELETE | api/v4/groups/{id}/-/work_items/{id}/notes/{id} | write | work items | Delete a note on a work item. |
| GET | api/v4/groups/{id}/-/work_items/{id}/related_branches | read | work items | List related branches of a work item in a group. |
| GET | api/v4/groups/{id}/-/work_items/{id}/related_merge_requests | read | work items | List related merge requests of a work item in a group. |
| GET | api/v4/groups/{id}/access_requests | read | access requests | List all access requests for a group. |
| POST | api/v4/groups/{id}/access_requests | write | access requests | Request access to a group. |
| DELETE | api/v4/groups/{id}/access_requests/{id} | write | access requests | Deny an access request. |
| PUT | api/v4/groups/{id}/access_requests/{id}/approve | write | access requests | Approve an access request. |
| GET | api/v4/groups/{id}/access_tokens | read | access tokens | List all group access tokens. |
| POST | api/v4/groups/{id}/access_tokens | write | access tokens | Create a group access token. |
| POST | api/v4/groups/{id}/access_tokens/self/rotate | write | access tokens | Rotate a group access token. |
| GET | api/v4/groups/{id}/access_tokens/{id} | read | access tokens | Retrieve details on a group access token. |
| DELETE | api/v4/groups/{id}/access_tokens/{id} | write | access tokens | Revoke a group access token. |
| POST | api/v4/groups/{id}/access_tokens/{id}/rotate | write | access tokens | Rotate a group access token. |
| GET | api/v4/groups/{id}/applications | read | group applications | List all group applications. |
| POST | api/v4/groups/{id}/applications | write | group applications | Create a group application. |
| GET | api/v4/groups/{id}/applications/{id} | read | group applications | Retrieve a group application. |
| PUT | api/v4/groups/{id}/applications/{id} | write | group applications | Update a group application. |
| DELETE | api/v4/groups/{id}/applications/{id} | write | group applications | Delete a group application. |
| GET | api/v4/groups/{id}/approval_rules | read | approval rules | List all approval rules for a group. |
| POST | api/v4/groups/{id}/approval_rules | write | approval rules | Create an approval rule for a group. |
| PUT | api/v4/groups/{id}/approval_rules/{id} | write | approval rules | Update group approval rule. |
| POST | api/v4/groups/{id}/archive | write | groups | Archive a group. |
| GET | api/v4/groups/{id}/audit_events | read | audit events | List all group audit events. |
| GET | api/v4/groups/{id}/audit_events/{id} | read | groups | Retrieve a group audit event. |
| GET | api/v4/groups/{id}/avatar | read | avatars | Download a group avatar. |
| GET | api/v4/groups/{id}/badges | read | badges | List all badges for a group. |
| POST | api/v4/groups/{id}/badges | write | badges | Create a badge for a group. |
| GET | api/v4/groups/{id}/badges/render | read | badges | Retrieve a badge preview for a group. |
| GET | api/v4/groups/{id}/badges/{id} | read | badges | Retrieve a badge for a group. |
| PUT | api/v4/groups/{id}/badges/{id} | write | badges | Update a badge for a group. |
| DELETE | api/v4/groups/{id}/badges/{id} | write | badges | Delete a badge from a group. |
| GET | api/v4/groups/{id}/billable_members | read | groups | List all billable group members. |
| DELETE | api/v4/groups/{id}/billable_members/{id} | write | members | Remove a billable member from a group. |
| GET | api/v4/groups/{id}/billable_members/{id}/indirect | read | members | List all indirect memberships for a billable group member. |
| GET | api/v4/groups/{id}/billable_members/{id}/memberships | read | members | List all memberships for a billable group member. |
| GET | api/v4/groups/{id}/boards | read | boards | List all group issue boards in a group. |
| POST | api/v4/groups/{id}/boards | write | boards | Create a group issue board. |
| GET | api/v4/groups/{id}/boards/{id} | read | boards | Retrieve a group issue board. |
| PUT | api/v4/groups/{id}/boards/{id} | write | boards | Update a group issue board. |
| DELETE | api/v4/groups/{id}/boards/{id} | write | boards | Delete a group issue board. |
| GET | api/v4/groups/{id}/boards/{id}/lists | read | boards | List all group issue board lists. |
| POST | api/v4/groups/{id}/boards/{id}/lists | write | boards | Create a group issue board list. |
| GET | api/v4/groups/{id}/boards/{id}/lists/{id} | read | boards | Retrieve a group issue board list. |
| PUT | api/v4/groups/{id}/boards/{id}/lists/{id} | write | boards | Update a group issue board list. |
| DELETE | api/v4/groups/{id}/boards/{id}/lists/{id} | write | boards | Delete a group issue board list. |
| GET | api/v4/groups/{id}/clusters | write | clusters | List all group clusters. Kept out of read: the response can carry secret values. |
| POST | api/v4/groups/{id}/clusters/user | write | clusters | Create a group cluster. |
| GET | api/v4/groups/{id}/clusters/{id} | write | clusters | Retrieve a group cluster. Kept out of read: the response can carry secret values. |
| PUT | api/v4/groups/{id}/clusters/{id} | write | clusters | Update a group cluster. |
| DELETE | api/v4/groups/{id}/clusters/{id} | write | clusters | Delete a group cluster. |
| POST | api/v4/groups/{id}/dependency_list_exports | write | dependency management | Create a dependency list export. |
| DELETE | api/v4/groups/{id}/dependency_proxy/cache | write | dependency proxy | Purge the dependency proxy for a group. |
| GET | api/v4/groups/{id}/deploy_tokens | read | deploy resources | List all group deploy tokens. |
| POST | api/v4/groups/{id}/deploy_tokens | write | deploy resources | Create a group deploy token. |
| GET | api/v4/groups/{id}/deploy_tokens/{id} | read | deploy resources | Retrieve a group deploy token. |
| DELETE | api/v4/groups/{id}/deploy_tokens/{id} | write | deploy resources | Delete a group deploy token. |
| GET | api/v4/groups/{id}/descendant_groups | read | groups | List all descendant groups. |
| GET | api/v4/groups/{id}/dora/metrics | read | dora metrics | Retrieve group-level DORA metrics. |
| GET | api/v4/groups/{id}/enterprise_users | read | enterprise users | List all enterprise users. |
| GET | api/v4/groups/{id}/enterprise_users/{id} | read | enterprise users | Retrieve an enterprise user. |
| PATCH | api/v4/groups/{id}/enterprise_users/{id} | write | enterprise users | Update an enterprise user. |
| DELETE | api/v4/groups/{id}/enterprise_users/{id} | write | enterprise users | Delete an enterprise user. |
| PATCH | api/v4/groups/{id}/enterprise_users/{id}/disable_two_factor | write | enterprise users | Disable two-factor authentication for an enterprise user. |
| GET | api/v4/groups/{id}/epic_boards | read | epics | List all epic boards in a group. |
| GET | api/v4/groups/{id}/epic_boards/{id} | read | epics | Retrieve a group epic board. |
| GET | api/v4/groups/{id}/epic_boards/{id}/lists | read | epics | List all group epic board lists. |
| GET | api/v4/groups/{id}/epic_boards/{id}/lists/{id} | read | epics | Retrieve a group epic board list. |
| GET | api/v4/groups/{id}/epics | read | epics | List all group epics. |
| GET | api/v4/groups/{id}/epics/{id} | read | epics | Get details of an epic. |
| GET | api/v4/groups/{id}/epics/{id}/award_emoji | read | award emoji | List all emoji reactions for an epic. |
| POST | api/v4/groups/{id}/epics/{id}/award_emoji | write | award emoji | Add an emoji reaction to an epic. |
| GET | api/v4/groups/{id}/epics/{id}/award_emoji/{id} | read | award emoji | Retrieve an emoji reaction from an epic. |
| DELETE | api/v4/groups/{id}/epics/{id}/award_emoji/{id} | write | award emoji | Delete an emoji reaction from an epic. |
| GET | api/v4/groups/{id}/epics/{id}/discussions | read | discussions | List all discussions for an epic. |
| POST | api/v4/groups/{id}/epics/{id}/discussions | write | discussions | Create an epic discussion. |
| GET | api/v4/groups/{id}/epics/{id}/discussions/{id} | read | discussions | Retrieve a discussion for an epic. |
| PUT | api/v4/groups/{id}/epics/{id}/discussions/{id} | write | discussions | Resolve or unresolve an epic discussion. |
| GET | api/v4/groups/{id}/epics/{id}/discussions/{id}/notes | read | discussions | List comments in an epic discussion. |
| POST | api/v4/groups/{id}/epics/{id}/discussions/{id}/notes | write | discussions | Add a comment to an epic discussion. |
| GET | api/v4/groups/{id}/epics/{id}/discussions/{id}/notes/{id} | read | discussions | Retrieve a comment from an epic discussion. |
| PUT | api/v4/groups/{id}/epics/{id}/discussions/{id}/notes/{id} | write | discussions | Update a comment in an epic discussion. |
| DELETE | api/v4/groups/{id}/epics/{id}/discussions/{id}/notes/{id} | write | discussions | Delete a comment from an epic discussion. |
| GET | api/v4/groups/{id}/epics/{id}/issues | read | epics | List all issues for an epic. |
| GET | api/v4/groups/{id}/epics/{id}/notes | read | notes | List all epic notes. |
| POST | api/v4/groups/{id}/epics/{id}/notes | write | notes | Create an epic note. |
| GET | api/v4/groups/{id}/epics/{id}/notes/{id} | read | notes | Retrieve an epic note. |
| PUT | api/v4/groups/{id}/epics/{id}/notes/{id} | write | notes | Update an epic note. |
| DELETE | api/v4/groups/{id}/epics/{id}/notes/{id} | write | notes | Delete an epic note. |
| GET | api/v4/groups/{id}/epics/{id}/notes/{id}/award_emoji | read | award emoji | List all emoji reactions for an epic comment. |
| POST | api/v4/groups/{id}/epics/{id}/notes/{id}/award_emoji | write | award emoji | Add an emoji reaction to an epic comment. |
| GET | api/v4/groups/{id}/epics/{id}/notes/{id}/award_emoji/{id} | read | award emoji | Retrieve an emoji reaction from an epic comment. |
| DELETE | api/v4/groups/{id}/epics/{id}/notes/{id}/award_emoji/{id} | write | award emoji | Delete an emoji reaction from an epic comment. |
| GET | api/v4/groups/{id}/epics/{id}/related_epics | read | epics | List all linked epics for an epic. |
| POST | api/v4/groups/{id}/epics/{id}/related_epics | write | epics | Create a related epic link. |
| DELETE | api/v4/groups/{id}/epics/{id}/related_epics/{id} | write | epics | Delete a related epic link. |
| GET | api/v4/groups/{id}/epics/{id}/resource_label_events | read | resource events | List all group epic label events. |
| GET | api/v4/groups/{id}/epics/{id}/resource_label_events/{id} | read | resource events | Retrieve an epic label event. |
| GET | api/v4/groups/{id}/epics/{id}/resource_state_events | read | resource events | List all group epic state events. |
| GET | api/v4/groups/{id}/epics/{id}/resource_state_events/{id} | read | resource events | Retrieve an epic state event. |
| POST | api/v4/groups/{id}/epics/{id}/todo | write | epics | Create a to-do item for an epic. |
| POST | api/v4/groups/{id}/export | write | group import and export | Create a group export. |
| GET | api/v4/groups/{id}/export/download | read | group import and export | Retrieve a group export download. |
| POST | api/v4/groups/{id}/export_relations | write | group import and export | Schedule a relations export for a group. |
| GET | api/v4/groups/{id}/export_relations/download | read | group import and export | Download a relations export for a group. |
| GET | api/v4/groups/{id}/export_relations/status | read | group import and export | Retrieve the status of an relations export for a group. |
| GET | api/v4/groups/{id}/groups/shared | read | groups | List all shared groups. |
| GET | api/v4/groups/{id}/hooks | write | hooks | List all group hooks. Kept out of read: the response can carry secret values. |
| POST | api/v4/groups/{id}/hooks | write | hooks | Create a group hook. |
| GET | api/v4/groups/{id}/hooks/{id} | write | hooks | Retrieve a group hook. Kept out of read: the response can carry secret values. |
| PUT | api/v4/groups/{id}/hooks/{id} | write | hooks | Update a group hook. |
| DELETE | api/v4/groups/{id}/hooks/{id} | write | hooks | Delete a group hook. |
| PUT | api/v4/groups/{id}/hooks/{id}/custom_headers/{id} | write | hooks | Update a custom header. |
| DELETE | api/v4/groups/{id}/hooks/{id}/custom_headers/{id} | write | hooks | Delete a custom header. |
| GET | api/v4/groups/{id}/hooks/{id}/events | write | hooks | List all events. Kept out of read: the response can carry secret values. |
| POST | api/v4/groups/{id}/hooks/{id}/events/{id}/resend | write | hooks | Resend a webhook event. |
| POST | api/v4/groups/{id}/hooks/{id}/test/{id} | write | hooks | Trigger a test webhook. |
| PUT | api/v4/groups/{id}/hooks/{id}/url_variables/{id} | write | hooks | Update a URL variable. |
| DELETE | api/v4/groups/{id}/hooks/{id}/url_variables/{id} | write | hooks | Delete a URL variable. |
| GET | api/v4/groups/{id}/integrations | write | integrations | List all active integrations. Kept out of read: the response can carry secret values. |
| PUT | api/v4/groups/{id}/integrations/apple-app-store | write | integrations | Create or update the Apple App Store integration. |
| PUT | api/v4/groups/{id}/integrations/asana | write | integrations | Create or update the Asana integration. |
| PUT | api/v4/groups/{id}/integrations/assembla | write | integrations | Create or update the Assembla integration. |
| PUT | api/v4/groups/{id}/integrations/bamboo | write | integrations | Create or update the Bamboo integration. |
| PUT | api/v4/groups/{id}/integrations/bugzilla | write | integrations | Create or update the Bugzilla integration. |
| PUT | api/v4/groups/{id}/integrations/buildkite | write | integrations | Create or update the Buildkite integration. |
| PUT | api/v4/groups/{id}/integrations/campfire | write | integrations | Create or update the Campfire integration. |
| PUT | api/v4/groups/{id}/integrations/clickup | write | integrations | Create or update the Clickup integration. |
| PUT | api/v4/groups/{id}/integrations/confluence | write | integrations | Create or update the Confluence integration. |
| PUT | api/v4/groups/{id}/integrations/custom-issue-tracker | write | integrations | Create or update the Custom Issue Tracker integration. |
| PUT | api/v4/groups/{id}/integrations/datadog | write | integrations | Create or update the Datadog integration. |
| PUT | api/v4/groups/{id}/integrations/diffblue-cover | write | integrations | Create or update the Diffblue Cover integration. |
| PUT | api/v4/groups/{id}/integrations/discord | write | integrations | Create or update the Discord integration. |
| PUT | api/v4/groups/{id}/integrations/drone-ci | write | integrations | Create or update the Drone Ci integration. |
| PUT | api/v4/groups/{id}/integrations/emails-on-push | write | integrations | Create or update the Emails On Push integration. |
| PUT | api/v4/groups/{id}/integrations/ewm | write | integrations | Create or update the Ewm integration. |
| PUT | api/v4/groups/{id}/integrations/external-wiki | write | integrations | Create or update the External Wiki integration. |
| PUT | api/v4/groups/{id}/integrations/git-guardian | write | integrations | Create or update the Git Guardian integration. |
| PUT | api/v4/groups/{id}/integrations/github | write | integrations | Create or update the Github integration. |
| PUT | api/v4/groups/{id}/integrations/gitlab-slack-application | write | integrations | Create or update the Gitlab Slack Application integration. |
| PUT | api/v4/groups/{id}/integrations/google-cloud-platform-artifact-registry | write | integrations | Create or update the Google Cloud Platform Artifact Registry integration. |
| PUT | api/v4/groups/{id}/integrations/google-cloud-platform-workload-identity-federation | write | integrations | Create or update the Google Cloud Platform Workload Identity Federation integration. |
| PUT | api/v4/groups/{id}/integrations/google-play | write | integrations | Create or update the Google Play integration. |
| PUT | api/v4/groups/{id}/integrations/hangouts-chat | write | integrations | Create or update the Hangouts Chat integration. |
| PUT | api/v4/groups/{id}/integrations/harbor | write | integrations | Create or update the Harbor integration. |
| PUT | api/v4/groups/{id}/integrations/irker | write | integrations | Create or update the Irker integration. |
| PUT | api/v4/groups/{id}/integrations/jenkins | write | integrations | Create or update the Jenkins integration. |
| PUT | api/v4/groups/{id}/integrations/jira | write | integrations | Create or update the Jira integration. |
| PUT | api/v4/groups/{id}/integrations/jira-cloud-app | write | integrations | Create or update the Jira Cloud App integration. |
| PUT | api/v4/groups/{id}/integrations/linear | write | integrations | Create or update the Linear integration. |
| PUT | api/v4/groups/{id}/integrations/matrix | write | integrations | Create or update the Matrix integration. |
| PUT | api/v4/groups/{id}/integrations/mattermost | write | integrations | Create or update the Mattermost integration. |
| PUT | api/v4/groups/{id}/integrations/mattermost-slash-commands | write | integrations | Create or update the Mattermost Slash Commands integration. |
| PUT | api/v4/groups/{id}/integrations/microsoft-teams | write | integrations | Create or update the Microsoft Teams integration. |
| PUT | api/v4/groups/{id}/integrations/mock-ci | write | integrations | Create or update the Mock Ci integration. |
| PUT | api/v4/groups/{id}/integrations/mock-monitoring | write | integrations | Create or update the Mock Monitoring integration. |
| PUT | api/v4/groups/{id}/integrations/packagist | write | integrations | Create or update the Packagist integration. |
| PUT | api/v4/groups/{id}/integrations/phorge | write | integrations | Create or update the Phorge integration. |
| PUT | api/v4/groups/{id}/integrations/pipelines-email | write | integrations | Create or update the Pipelines Email integration. |
| PUT | api/v4/groups/{id}/integrations/pivotaltracker | write | integrations | Create or update the Pivotaltracker integration. |
| PUT | api/v4/groups/{id}/integrations/pumble | write | integrations | Create or update the Pumble integration. |
| PUT | api/v4/groups/{id}/integrations/pushover | write | integrations | Create or update the Pushover integration. |
| PUT | api/v4/groups/{id}/integrations/redmine | write | integrations | Create or update the Redmine integration. |
| PUT | api/v4/groups/{id}/integrations/slack | write | integrations | Create or update the Slack integration. |
| PUT | api/v4/groups/{id}/integrations/squash-tm | write | integrations | Create or update the Squash Tm integration. |
| PUT | api/v4/groups/{id}/integrations/teamcity | write | integrations | Create or update the Teamcity integration. |
| PUT | api/v4/groups/{id}/integrations/telegram | write | integrations | Create or update the Telegram integration. |
| PUT | api/v4/groups/{id}/integrations/unify-circuit | write | integrations | Create or update the Unify Circuit integration. |
| PUT | api/v4/groups/{id}/integrations/webex-teams | write | integrations | Create or update the Webex Teams integration. |
| PUT | api/v4/groups/{id}/integrations/workday | write | integrations | Create or update the Workday integration. |
| PUT | api/v4/groups/{id}/integrations/youtrack | write | integrations | Create or update the Youtrack integration. |
| PUT | api/v4/groups/{id}/integrations/zentao | write | integrations | Create or update the Zentao integration. |
| GET | api/v4/groups/{id}/integrations/{id} | write | integrations | Retrieve integration settings. Kept out of read: the response can carry secret values. |
| DELETE | api/v4/groups/{id}/integrations/{id} | write | integrations | Disable an integration. |
| GET | api/v4/groups/{id}/invitations | read | invitations | List all pending invitations for a group. |
| POST | api/v4/groups/{id}/invitations | write | invitations | Add a member to a group. |
| PUT | api/v4/groups/{id}/invitations/{id} | write | invitations | Update an invitation to a group. |
| DELETE | api/v4/groups/{id}/invitations/{id} | write | invitations | Delete an invitation to a group. |
| GET | api/v4/groups/{id}/invited_groups | read | groups | List all invited groups. |
| GET | api/v4/groups/{id}/issues | read | groups | List all issues for a group. |
| GET | api/v4/groups/{id}/issues_statistics | read | groups | Retrieve issues statistics for a group. |
| GET | api/v4/groups/{id}/iterations | read | iterations | List all group iterations. |
| GET | api/v4/groups/{id}/labels | read | labels | List all group labels. |
| POST | api/v4/groups/{id}/labels | write | labels | Create a group label. |
| PUT | api/v4/groups/{id}/labels | write | labels | Update a group label. |
| DELETE | api/v4/groups/{id}/labels | write | labels | Delete a group label. |
| GET | api/v4/groups/{id}/labels/{id} | read | labels | Retrieve a group label. |
| PUT | api/v4/groups/{id}/labels/{id} | write | labels | Update a group label. |
| DELETE | api/v4/groups/{id}/labels/{id} | write | labels | Delete a group label. |
| POST | api/v4/groups/{id}/labels/{id}/subscribe | write | resource subscriptions | Subscribe to a group label. |
| POST | api/v4/groups/{id}/labels/{id}/unsubscribe | write | resource subscriptions | Unsubscribe to a group label. |
| GET | api/v4/groups/{id}/manage/personal_access_tokens | read | group credentials inventory | List all personal access tokens for a group. |
| DELETE | api/v4/groups/{id}/manage/personal_access_tokens/{id} | write | group credentials inventory | Revoke a personal access token for an enterprise user. |
| POST | api/v4/groups/{id}/manage/personal_access_tokens/{id}/rotate | write | group credentials inventory | Rotate a personal access token for an enterprise user. |
| GET | api/v4/groups/{id}/manage/resource_access_tokens | read | group credentials inventory | List all group and project access tokens for a group. |
| DELETE | api/v4/groups/{id}/manage/resource_access_tokens/{id} | write | group credentials inventory | Revoke a group or project access token for a group. |
| POST | api/v4/groups/{id}/manage/resource_access_tokens/{id}/rotate | write | group credentials inventory | Rotate a group or project access token for a group. |
| GET | api/v4/groups/{id}/manage/ssh_keys | read | group credentials inventory | List all SSH keys for a group. |
| DELETE | api/v4/groups/{id}/manage/ssh_keys/{id} | write | group credentials inventory | Delete an SSH key for an enterprise user. |
| GET | api/v4/groups/{id}/member_roles | read | member roles | List all group member roles. |
| POST | api/v4/groups/{id}/member_roles | write | member roles | Add a member role to a group. |
| DELETE | api/v4/groups/{id}/member_roles/{id} | write | member roles | Remove member role of a group. |
| GET | api/v4/groups/{id}/members | read | members | List all direct members of a group. |
| POST | api/v4/groups/{id}/members | write | members | Add a member to a group. |
| GET | api/v4/groups/{id}/members/all | read | members | List all members of a group. |
| GET | api/v4/groups/{id}/members/all/{id} | read | members | Retrieve a group member. |
| POST | api/v4/groups/{id}/members/approve_all | write | members | Approve all pending group members. |
| GET | api/v4/groups/{id}/members/{id} | read | members | Retrieve a direct group member. |
| PUT | api/v4/groups/{id}/members/{id} | write | members | Update a group member. |
| DELETE | api/v4/groups/{id}/members/{id} | write | members | Remove a member from a group. |
| PUT | api/v4/groups/{id}/members/{id}/approve | write | members | Approve a group member. |
| POST | api/v4/groups/{id}/members/{id}/override | write | members | Set override flag for a member of a group. |
| DELETE | api/v4/groups/{id}/members/{id}/override | write | members | Remove an LDAP access level override. |
| PUT | api/v4/groups/{id}/members/{id}/state | write | members | Update group membership state for a user. |
| GET | api/v4/groups/{id}/merge_request_approval_setting | read | merge request approvals | Retrieve MR approval settings for a group. |
| PUT | api/v4/groups/{id}/merge_request_approval_setting | write | merge request approvals | Update MR approval settings for a group. |
| GET | api/v4/groups/{id}/merge_requests | read | merge requests | List all group merge requests. |
| GET | api/v4/groups/{id}/milestones | read | milestones | List all group milestones. |
| POST | api/v4/groups/{id}/milestones | write | milestones | Create a group milestone. |
| GET | api/v4/groups/{id}/milestones/{id} | read | milestones | Retrieve a group milestone. |
| PUT | api/v4/groups/{id}/milestones/{id} | write | milestones | Update a group milestone. |
| DELETE | api/v4/groups/{id}/milestones/{id} | write | milestones | Delete a group milestone. |
| GET | api/v4/groups/{id}/milestones/{id}/burndown_events | read | milestones | List all burndown chart events for a milestone. |
| GET | api/v4/groups/{id}/milestones/{id}/issues | read | milestones | List all issues assigned to a single milestone. |
| GET | api/v4/groups/{id}/milestones/{id}/merge_requests | read | milestones | List all merge requests assigned to a single milestone. |
| GET | api/v4/groups/{id}/notification_settings | read | notification settings | Retrieve notification settings for a group. |
| PUT | api/v4/groups/{id}/notification_settings | write | notification settings | Update notification settings for a group. |
| GET | api/v4/groups/{id}/packages | read | packages | List all packages for a group. |
| GET | api/v4/groups/{id}/pending_members | read | members | List all pending group members. |
| GET | api/v4/groups/{id}/placeholder_reassignments | read | groups | Retrieve pending reassignments. |
| POST | api/v4/groups/{id}/placeholder_reassignments | write | groups | Reassign placeholders. |
| POST | api/v4/groups/{id}/placeholder_reassignments/authorize | write | groups | Workhorse authorization for the reassignment CSV file. |
| GET | api/v4/groups/{id}/projects | read | groups | List all projects in a group. |
| GET | api/v4/groups/{id}/projects/shared | read | groups | List all shared projects. |
| POST | api/v4/groups/{id}/projects/{id} | write | groups | Transfer a project to a group. |
| GET | api/v4/groups/{id}/protected_branches | read | protected branches | List all protected branches. |
| POST | api/v4/groups/{id}/protected_branches | write | protected branches | Protect a repository branch. |
| GET | api/v4/groups/{id}/protected_branches/{id} | read | protected branches | Retrieve a protected branch. |
| PATCH | api/v4/groups/{id}/protected_branches/{id} | write | protected branches | Update a protected branch. |
| DELETE | api/v4/groups/{id}/protected_branches/{id} | write | protected branches | Unprotect repository branches. |
| GET | api/v4/groups/{id}/protected_environments | read | protected environments | List all protected environments for a group. |
| POST | api/v4/groups/{id}/protected_environments | write | protected environments | Protect an environment for a group. |
| GET | api/v4/groups/{id}/protected_environments/{id} | read | protected environments | Retrieve a protected environment for a group. |
| PUT | api/v4/groups/{id}/protected_environments/{id} | write | protected environments | Update a protected environment for a group. |
| DELETE | api/v4/groups/{id}/protected_environments/{id} | write | protected environments | Unprotect a group environment. |
| GET | api/v4/groups/{id}/provisioned_users | read | groups | List all provisioned users. |
| GET | api/v4/groups/{id}/push_rule | read | push rules | Retrieve the push rules of a group. |
| POST | api/v4/groups/{id}/push_rule | write | push rules | Add push rules to a group. |
| PUT | api/v4/groups/{id}/push_rule | write | push rules | Update push rules of a group. |
| DELETE | api/v4/groups/{id}/push_rule | write | push rules | Delete the push rules of a group. |
| GET | api/v4/groups/{id}/registry/repositories | read | container registry | List all registry repositories for a group. |
| GET | api/v4/groups/{id}/related_epic_links | read | epics | List all related epic links for a group. |
| GET | api/v4/groups/{id}/releases | read | releases | List all releases in a group. |
| POST | api/v4/groups/{id}/restore | write | groups | Restore a group. |
| GET | api/v4/groups/{id}/runners | read | runners | List all runners in a group. |
| POST | api/v4/groups/{id}/runners/reset_registration_token | write | runners | Reset the runner registration token for a group. |
| GET | api/v4/groups/{id}/saml/identities | read | provider identities | Retrieve SAML identities for a group. |
| GET | api/v4/groups/{id}/saml/{id} | read | provider identities | Retrieve a SAML identity. |
| PATCH | api/v4/groups/{id}/saml/{id} | write | provider identities | Update `extern_uid` field for a SAML identity. |
| DELETE | api/v4/groups/{id}/saml/{id} | write | provider identities | Delete a SAML identity. |
| GET | api/v4/groups/{id}/saml_group_links | read | saml group links | Lists SAML group links. |
| POST | api/v4/groups/{id}/saml_group_links | write | saml group links | Add SAML group link. |
| GET | api/v4/groups/{id}/saml_group_links/{id} | read | saml group links | Get SAML group link. |
| DELETE | api/v4/groups/{id}/saml_group_links/{id} | write | saml group links | Delete SAML group link. |
| GET | api/v4/groups/{id}/saml_users | read | groups | List all SAML users. |
| GET | api/v4/groups/{id}/scim/identities | read | provider identities | Retrieve SCIM identities for a group. |
| GET | api/v4/groups/{id}/scim/{id} | read | provider identities | Retrieve a SCIM identity. |
| PATCH | api/v4/groups/{id}/scim/{id} | write | provider identities | Update `extern_uid` field for a SCIM identity. |
| DELETE | api/v4/groups/{id}/scim/{id} | write | provider identities | Delete a SCIM identity. |
| PUT | api/v4/groups/{id}/security_settings | write | groups | Update group security settings. |
| GET | api/v4/groups/{id}/service_accounts | read | service accounts | List all group service accounts. |
| POST | api/v4/groups/{id}/service_accounts | write | service accounts | Create a group service account. |
| GET | api/v4/groups/{id}/service_accounts/{id} | read | service accounts | Get a single group service account. |
| PATCH | api/v4/groups/{id}/service_accounts/{id} | write | service accounts | Update a group service account. |
| DELETE | api/v4/groups/{id}/service_accounts/{id} | write | service accounts | Delete a group service account. |
| GET | api/v4/groups/{id}/service_accounts/{id}/personal_access_tokens | read | access tokens | List all personal access tokens for a group service account. |
| POST | api/v4/groups/{id}/service_accounts/{id}/personal_access_tokens | write | access tokens | Create a personal access token for a group service account. |
| DELETE | api/v4/groups/{id}/service_accounts/{id}/personal_access_tokens/{id} | write | access tokens | Revoke a personal access token for a group service account. |
| POST | api/v4/groups/{id}/service_accounts/{id}/personal_access_tokens/{id}/rotate | write | access tokens | Rotate a personal access token for a group service account. |
| POST | api/v4/groups/{id}/share | write | groups | Add a group to a group. |
| DELETE | api/v4/groups/{id}/share/{id} | write | groups | Remove a group from a group. |
| DELETE | api/v4/groups/{id}/shared_projects/{id} | write | groups | Remove a shared project from a group. |
| GET | api/v4/groups/{id}/ssh_certificates | read | keys | List all group SSH certificates. |
| POST | api/v4/groups/{id}/ssh_certificates | write | keys | Add a group SSH certificate. |
| DELETE | api/v4/groups/{id}/ssh_certificates/{id} | write | keys | Delete a group SSH certificate. |
| GET | api/v4/groups/{id}/subgroups | read | groups | List all subgroups. |
| POST | api/v4/groups/{id}/transfer | write | groups | Transfer a group. |
| GET | api/v4/groups/{id}/transfer_locations | read | groups | List all transfer locations for a group. |
| POST | api/v4/groups/{id}/transfer_to_organization | write | groups | Transfer a group to an organization. |
| POST | api/v4/groups/{id}/unarchive | write | groups | Unarchive a group. |
| GET | api/v4/groups/{id}/uploads | read | groups | List all uploads for a group. |
| POST | api/v4/groups/{id}/uploads | write | groups | Upload a file to a group. |
| POST | api/v4/groups/{id}/uploads/authorize | write | groups | Workhorse authorize the file upload. |
| GET | api/v4/groups/{id}/uploads/{id} | read | groups | Download an uploaded file by ID. |
| DELETE | api/v4/groups/{id}/uploads/{id} | write | groups | Delete an uploaded file by ID. |
| GET | api/v4/groups/{id}/uploads/{id}/{id} | read | groups | Download an uploaded file by secret and filename. |
| DELETE | api/v4/groups/{id}/uploads/{id}/{id} | write | groups | Delete an uploaded file by secret and filename. |
| GET | api/v4/groups/{id}/variables | write | ci variables | List all group variables. Kept out of read: the response can carry secret values. |
| POST | api/v4/groups/{id}/variables | write | ci variables | Create a group variable. |
| GET | api/v4/groups/{id}/variables/{id} | write | ci variables | Retrieve details of a group variable. Kept out of read: the response can carry secret values. |
| PUT | api/v4/groups/{id}/variables/{id} | write | ci variables | Update a group variable. |
| DELETE | api/v4/groups/{id}/variables/{id} | write | ci variables | Delete a group variable. |
| GET | api/v4/groups/{id}/wiki_pages/{id}/notes | read | notes | List all wiki page meta notes. |
| POST | api/v4/groups/{id}/wiki_pages/{id}/notes | write | notes | Create a wiki page meta note. |
| GET | api/v4/groups/{id}/wiki_pages/{id}/notes/{id} | read | notes | Retrieve a wiki page meta note. |
| PUT | api/v4/groups/{id}/wiki_pages/{id}/notes/{id} | write | notes | Update a wiki page meta note. |
| DELETE | api/v4/groups/{id}/wiki_pages/{id}/notes/{id} | write | notes | Delete a wiki page meta note. |
| GET | api/v4/groups/{id}/wikis | read | wikis | List all wiki pages for a group. |
| POST | api/v4/groups/{id}/wikis | write | wikis | Create a wiki page for a group. |
| POST | api/v4/groups/{id}/wikis/attachments | write | wikis | Upload an attachment to a group wiki. |
| GET | api/v4/groups/{id}/wikis/{id} | read | wikis | Retrieve a wiki page for a group. |
| PUT | api/v4/groups/{id}/wikis/{id} | write | wikis | Update a wiki page for a group. |
| DELETE | api/v4/groups/{id}/wikis/{id} | write | wikis | Delete a wiki page for a group. |
| GET | api/v4/hooks | write | hooks | List all system hooks. Kept out of read: the response can carry secret values. |
| POST | api/v4/hooks | write | hooks | Create a system hook. |
| GET | api/v4/hooks/{id} | write | hooks | Retrieve a system hook. Kept out of read: the response can carry secret values. |
| POST | api/v4/hooks/{id} | write | hooks | Create a test run. |
| PUT | api/v4/hooks/{id} | write | hooks | Update a system hook. |
| DELETE | api/v4/hooks/{id} | write | hooks | Delete a system hook. |
| PUT | api/v4/hooks/{id}/custom_headers/{id} | write | hooks | Update a custom header. |
| DELETE | api/v4/hooks/{id}/custom_headers/{id} | write | hooks | Delete a custom header. |
| PUT | api/v4/hooks/{id}/url_variables/{id} | write | hooks | Update a URL variable. |
| DELETE | api/v4/hooks/{id}/url_variables/{id} | write | hooks | Delete a URL variable. |
| POST | api/v4/import/bitbucket | write | project import | Import repository from Bitbucket Cloud. |
| POST | api/v4/import/bitbucket_server | write | project import | Import repository from Bitbucket Server. |
| POST | api/v4/import/github | write | project import | Import a repository from GitHub. |
| POST | api/v4/import/github/cancel | write | project import | Cancel a GitHub project import. |
| POST | api/v4/import/github/gists | write | imports | Import GitHub gists into GitLab snippets. |
| POST | api/v4/integrations/slack/events | write | integrations | Receive Slack events. |
| POST | api/v4/integrations/slack/interactions | write | integrations | Process Slack interaction events. |
| POST | api/v4/integrations/slack/options | write | integrations | Get Slack interactive component options. |
| GET | api/v4/issues | read | issues | List all issues for the currently authenticated user. |
| GET | api/v4/issues/{id} | read | issues | Retrieve an issue. |
| GET | api/v4/issues_statistics | read | issues | Retrieve issues statistics for the currently authenticated user. |
| GET | api/v4/job | read | ci jobs | Retrieve a job by job token. |
| PUT | api/v4/jobs/{id} | write | jobs | Update a job. |
| GET | api/v4/jobs/{id}/artifacts | write | jobs | Download job artifacts. Kept out of read: the response can carry secret values. |
| POST | api/v4/jobs/{id}/artifacts | write | jobs | Upload job artifacts. |
| POST | api/v4/jobs/{id}/artifacts/authorize | write | jobs | Authorize artifacts upload. |
| GET | api/v4/jobs/{id}/runtime_environment_key | write | jobs | Get the runtime environment key for a job. Kept out of read: the response can carry secret values. |
| POST | api/v4/jobs/{id}/sbom_scans | write | software composition analysis | Upload an SBOM file. |
| POST | api/v4/jobs/{id}/sbom_scans/authorize | write | software composition analysis | Authorize SBOM file upload. |
| GET | api/v4/jobs/{id}/sbom_scans/{id} | read | software composition analysis | Download an SBOM scan result. |
| POST | api/v4/jobs/{id}/sbom_scans/{id} | write | software composition analysis | Reuse SBOM scan results. |
| PATCH | api/v4/jobs/{id}/trace | write | jobs | Update the trace of a job. |
| GET | api/v4/keys | read | keys | Retrieve user by SSH key fingerprint. |
| GET | api/v4/keys/{id} | read | keys | Retrieve user by SSH key ID. |
| POST | api/v4/markdown | read | markdown | Render Markdown content. |
| GET | api/v4/mcp | read | mcp | Get MCP response listener. |
| POST | api/v4/mcp | write | mcp | Create MCP request handler. |
| GET | api/v4/member_roles | read | member roles | List all instance member roles. |
| POST | api/v4/member_roles | write | member roles | Create an instance member role. |
| DELETE | api/v4/member_roles/{id} | write | member roles | Delete an instance member role. |
| GET | api/v4/merge_requests | read | merge requests | List all merge requests. |
| GET | api/v4/metadata | read | metadata | Retrieve metadata information for this GitLab instance. |
| GET | api/v4/namespaces | read | namespaces | List all namespaces. |
| GET | api/v4/namespaces/storage/limit_exclusions | read | namespaces | Retrieve all limit exclusions. |
| GET | api/v4/namespaces/{id} | read | namespaces | Retrieve namespace details. |
| PUT | api/v4/namespaces/{id} | write | namespaces | Update a namespace. |
| GET | api/v4/namespaces/{id}/-/work_items | read | work items | List work items. |
| POST | api/v4/namespaces/{id}/-/work_items | write | work items | Create a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id} | read | work items | Get a work item. |
| PATCH | api/v4/namespaces/{id}/-/work_items/{id} | write | work items | Update a work item. |
| DELETE | api/v4/namespaces/{id}/-/work_items/{id} | write | work items | Delete a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/award_emoji | read | work items | List emoji reactions on a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/children | read | work items | List child work items of a work item. |
| POST | api/v4/namespaces/{id}/-/work_items/{id}/children/{id} | write | work items | Attach a child work item. |
| PUT | api/v4/namespaces/{id}/-/work_items/{id}/children/{id} | write | work items | Reorder a child work item. |
| DELETE | api/v4/namespaces/{id}/-/work_items/{id}/children/{id} | write | work items | Detach a child work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/closing_merge_requests | read | work items | List closing merge requests of a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/current_user_todos | read | work items | List current user to-do items on a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/discussions | read | work items | List discussions on a work item. |
| POST | api/v4/namespaces/{id}/-/work_items/{id}/discussions | write | work items | Create a discussion on a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id} | read | work items | Get a discussion on a work item. |
| PUT | api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id} | write | work items | Resolve or unresolve a discussion on a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id}/notes | read | work items | List notes in a discussion on a work item. |
| POST | api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id}/notes | write | work items | Create a note in a discussion on a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id}/notes/{id} | read | work items | Get a note in a discussion on a work item. |
| PUT | api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id}/notes/{id} | write | work items | Update a note in a discussion on a work item. |
| DELETE | api/v4/namespaces/{id}/-/work_items/{id}/discussions/{id}/notes/{id} | write | work items | Delete a note from a discussion on a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/email_participants | read | work items | List email participants of a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/feature_flags | read | work items | List feature flags of a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/linked_items | read | work items | List linked items of a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/linked_resources | read | work items | List linked resources of a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/notes | read | work items | List notes on a work item. |
| POST | api/v4/namespaces/{id}/-/work_items/{id}/notes | write | work items | Create a note on a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/notes/{id} | read | work items | Get a note on a work item. |
| PUT | api/v4/namespaces/{id}/-/work_items/{id}/notes/{id} | write | work items | Update a note on a work item. |
| DELETE | api/v4/namespaces/{id}/-/work_items/{id}/notes/{id} | write | work items | Delete a note on a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/related_branches | read | work items | List related branches of a work item. |
| GET | api/v4/namespaces/{id}/-/work_items/{id}/related_merge_requests | read | work items | List related merge requests of a work item. |
| GET | api/v4/namespaces/{id}/exists | read | namespaces | Verify namespace availability. |
| GET | api/v4/namespaces/{id}/gitlab_subscription | read | namespaces | Retrieve namespace subscription. |
| POST | api/v4/namespaces/{id}/storage/limit_exclusion | write | namespaces | Creates a storage limit exclusion for a Namespace. |
| DELETE | api/v4/namespaces/{id}/storage/limit_exclusion | write | namespaces | Removes a storage limit exclusion for a Namespace. |
| GET | api/v4/notification_settings | read | notification settings | Retrieve global notification settings. |
| PUT | api/v4/notification_settings | write | notification settings | Update global notification settings. |
| GET | api/v4/occurrences/vulnerabilities | read | dependency management | Get vulnerabilities. |
| POST | api/v4/organizations | write | organizations | Create an organization. |
| DELETE | api/v4/organizations/{id} | write | organizations | Soft-delete an organization. |
| POST | api/v4/organizations/{id}/restore | write | organizations | Restore a soft-deleted organization. |
| POST | api/v4/organizations/{id}/transfer_users | write | organizations | Transfer users to an organization. |
| GET | api/v4/organizations/{id}/users | read | organizations | List organization users. |
| POST | api/v4/organizations/{id}/users | write | organizations | Add a user to an organization. |
| GET | api/v4/organizations/{id}/users/{id} | read | organizations | Get an organization user. |
| PUT | api/v4/organizations/{id}/users/{id} | write | organizations | Update an organization user. |
| DELETE | api/v4/organizations/{id}/users/{id} | write | organizations | Remove a user from an organization. |
| GET | api/v4/packages/maven/{id}/{id} | write | packages | Download the maven package file for the instance. Kept out of read: the response can carry secret values. |
| GET | api/v4/packages/terraform/modules/v1/{id}/{id}/{id} | read | terraform | Retrieve latest version for a module. |
| GET | api/v4/packages/terraform/modules/v1/{id}/{id}/{id}/download | write | terraform | Retrieve download URL for latest module version. Kept out of read: the response can carry secret values. |
| GET | api/v4/packages/terraform/modules/v1/{id}/{id}/{id}/versions | read | terraform | List all available versions for a module. |
| GET | api/v4/packages/terraform/modules/v1/{id}/{id}/{id}/{id} | read | terraform | Get details about specific version of a module. |
| GET | api/v4/packages/terraform/modules/v1/{id}/{id}/{id}/{id}/download | write | terraform | Get download location for specific version of a module. Kept out of read: the response can carry secret values. |
| GET | api/v4/packages/terraform/modules/v1/{id}/{id}/{id}/{id}/file | write | terraform | Download specific version of a module. Kept out of read: the response can carry secret values. |
| GET | api/v4/pages/domains | read | gitlab pages | List all Pages domains. |
| GET | api/v4/personal_access_tokens | read | access tokens | List all personal access tokens. |
| GET | api/v4/personal_access_tokens/self | read | access tokens | Retrieve a personal access token. |
| DELETE | api/v4/personal_access_tokens/self | write | access tokens | Revoke a personal access token. |
| GET | api/v4/personal_access_tokens/self/associations | read | access tokens | List all token associations. |
| POST | api/v4/personal_access_tokens/self/rotate | write | access tokens | Rotate a personal access token. |
| GET | api/v4/personal_access_tokens/{id} | read | access tokens | Retrieve a personal access token. |
| DELETE | api/v4/personal_access_tokens/{id} | write | access tokens | Revoke a personal access token. |
| POST | api/v4/personal_access_tokens/{id}/rotate | write | access tokens | Rotate a personal access token. |
| GET | api/v4/pipelines | read | pipelines | List pipelines triggered by the authenticated user. |
| POST | api/v4/pipelines/{id}/dependency_list_exports | write | dependency management | Create a dependency list export. |
| GET | api/v4/project_aliases | read | project alias | List all project aliases. |
| POST | api/v4/project_aliases | write | project alias | Create a project alias. |
| GET | api/v4/project_aliases/{id} | read | project alias | Retrieve a project alias. |
| DELETE | api/v4/project_aliases/{id} | write | project alias | Delete a project alias. |
| GET | api/v4/projects | read | projects | List all projects. |
| POST | api/v4/projects | write | projects | Create a project. |
| POST | api/v4/projects/import | write | project import | Import a project from a local archive. |
| POST | api/v4/projects/import-relation | write | project import | Import project resources. |
| POST | api/v4/projects/import-relation/authorize | write | project import | Authorize project relation import. |
| POST | api/v4/projects/import/authorize | write | project import | Workhorse authorize the project import upload. |
| POST | api/v4/projects/remote-import | write | project import | Import a project from a remote archive. |
| POST | api/v4/projects/remote-import-s3 | write | project import | Import a project from an AWS S3 bucket. |
| POST | api/v4/projects/user/{id} | write | projects | Create a project for a user. |
| GET | api/v4/projects/{id} | read | projects | Retrieve a project. |
| PUT | api/v4/projects/{id} | write | projects | Update a project. |
| DELETE | api/v4/projects/{id} | write | projects | Delete a project. |
| GET | api/v4/projects/{id}/(-/)search | read | search | Search a project. |
| GET | api/v4/projects/{id}/(-/)search/semantic | read | search | Search project code using natural language. |
| GET | api/v4/projects/{id}/-/work_items | read | work items | List work items in a project. |
| POST | api/v4/projects/{id}/-/work_items | write | work items | Create a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id} | read | work items | Get a work item in a project. |
| PATCH | api/v4/projects/{id}/-/work_items/{id} | write | work items | Update a work item in a project. |
| DELETE | api/v4/projects/{id}/-/work_items/{id} | write | work items | Delete a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/award_emoji | read | work items | List emoji reactions on a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/children | read | work items | List child work items of a work item in a project. |
| POST | api/v4/projects/{id}/-/work_items/{id}/children/{id} | write | work items | Attach a child work item to a work item in a project. |
| PUT | api/v4/projects/{id}/-/work_items/{id}/children/{id} | write | work items | Reorder a child work item in a project. |
| DELETE | api/v4/projects/{id}/-/work_items/{id}/children/{id} | write | work items | Detach a child work item from a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/closing_merge_requests | read | work items | List closing merge requests of a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/current_user_todos | read | work items | List current user to-do items on a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/discussions | read | work items | List discussions on a work item in a project. |
| POST | api/v4/projects/{id}/-/work_items/{id}/discussions | write | work items | Create a discussion on a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/discussions/{id} | read | work items | Get a discussion on a work item in a project. |
| PUT | api/v4/projects/{id}/-/work_items/{id}/discussions/{id} | write | work items | Resolve or unresolve a discussion on a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/discussions/{id}/notes | read | work items | List notes in a discussion on a work item in a project. |
| POST | api/v4/projects/{id}/-/work_items/{id}/discussions/{id}/notes | write | work items | Create a note in a discussion on a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/discussions/{id}/notes/{id} | read | work items | Get a note in a discussion on a work item in a project. |
| PUT | api/v4/projects/{id}/-/work_items/{id}/discussions/{id}/notes/{id} | write | work items | Update a note in a discussion on a work item in a project. |
| DELETE | api/v4/projects/{id}/-/work_items/{id}/discussions/{id}/notes/{id} | write | work items | Delete a note from a discussion on a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/email_participants | read | work items | List email participants of a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/feature_flags | read | work items | List feature flags of a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/linked_items | read | work items | List linked items of a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/linked_resources | read | work items | List linked resources of a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/notes | read | work items | List notes on a work item in a project. |
| POST | api/v4/projects/{id}/-/work_items/{id}/notes | write | work items | Create a note on a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/notes/{id} | read | work items | Get a note on a work item. |
| PUT | api/v4/projects/{id}/-/work_items/{id}/notes/{id} | write | work items | Update a note on a work item. |
| DELETE | api/v4/projects/{id}/-/work_items/{id}/notes/{id} | write | work items | Delete a note on a work item. |
| GET | api/v4/projects/{id}/-/work_items/{id}/related_branches | read | work items | List related branches of a work item in a project. |
| GET | api/v4/projects/{id}/-/work_items/{id}/related_merge_requests | read | work items | List related merge requests of a work item in a project. |
| GET | api/v4/projects/{id}/access_requests | read | access requests | List all access requests for a project. |
| POST | api/v4/projects/{id}/access_requests | write | access requests | Request access to a project. |
| DELETE | api/v4/projects/{id}/access_requests/{id} | write | access requests | Deny an access request. |
| PUT | api/v4/projects/{id}/access_requests/{id}/approve | write | access requests | Approve an access request. |
| GET | api/v4/projects/{id}/access_tokens | read | access tokens | List all project access tokens. |
| POST | api/v4/projects/{id}/access_tokens | write | access tokens | Create a project access token. |
| POST | api/v4/projects/{id}/access_tokens/self/rotate | write | access tokens | Rotate a project access token. |
| GET | api/v4/projects/{id}/access_tokens/{id} | read | access tokens | Retrieve details on a project access token. |
| DELETE | api/v4/projects/{id}/access_tokens/{id} | write | access tokens | Revoke a project access token. |
| POST | api/v4/projects/{id}/access_tokens/{id}/rotate | write | access tokens | Rotate a project access token. |
| POST | api/v4/projects/{id}/ai_agent/audit_events | write | projects | Ingest external agent audit events. |
| POST | api/v4/projects/{id}/ai_agent/identities | write | projects | Register an external agent identity. |
| GET | api/v4/projects/{id}/ai_agent/sessions | read | projects | List external agent sessions for a project. |
| POST | api/v4/projects/{id}/ai_agent/sessions | write | projects | Create an external agent session. |
| PATCH | api/v4/projects/{id}/ai_agent/sessions/{id} | write | projects | Complete or fail an external agent session. |
| GET | api/v4/projects/{id}/alert_management_alerts/{id}/metric_images | read | alert management | List all metric images. |
| POST | api/v4/projects/{id}/alert_management_alerts/{id}/metric_images | write | alert management | Upload a metric image. |
| POST | api/v4/projects/{id}/alert_management_alerts/{id}/metric_images/authorize | write | alert management | Workhorse authorize metric image file upload. |
| PUT | api/v4/projects/{id}/alert_management_alerts/{id}/metric_images/{id} | write | alert management | Update a metric image. |
| DELETE | api/v4/projects/{id}/alert_management_alerts/{id}/metric_images/{id} | write | alert management | Delete a metric image. |
| GET | api/v4/projects/{id}/analytics/deployment_frequency | read | analytics | List deployment frequencies for the project. |
| GET | api/v4/projects/{id}/approval_rules | read | approval rules | List all approval rules for a project. |
| POST | api/v4/projects/{id}/approval_rules | write | approval rules | Create an approval rule for a project. |
| GET | api/v4/projects/{id}/approval_rules/{id} | read | approval rules | Retrieve an approval rule for a project. |
| PUT | api/v4/projects/{id}/approval_rules/{id} | write | approval rules | Update an approval rule for a project. |
| DELETE | api/v4/projects/{id}/approval_rules/{id} | write | approval rules | Delete an approval rule for a project. |
| GET | api/v4/projects/{id}/approval_settings | read | approval rules | Get all project approval rules. |
| POST | api/v4/projects/{id}/approval_settings/rules | write | approval rules | Create new approval rule. |
| PUT | api/v4/projects/{id}/approval_settings/rules/{id} | write | approval rules | Update approval rule. |
| DELETE | api/v4/projects/{id}/approval_settings/rules/{id} | write | approval rules | Delete an approval rule. |
| GET | api/v4/projects/{id}/approvals | read | project approvals | Retrieve approval configuration for a project. |
| POST | api/v4/projects/{id}/approvals | write | project approvals | Create or update approval configuration for a project. |
| POST | api/v4/projects/{id}/archive | write | projects | Archive a project. |
| DELETE | api/v4/projects/{id}/artifacts | write | job artifacts | Delete all job artifacts in a project. |
| GET | api/v4/projects/{id}/attestations/signing_certificates | read | attestations | List all signing certificates for a project. |
| GET | api/v4/projects/{id}/attestations/{id} | read | attestations | List all attestations for a project. |
| GET | api/v4/projects/{id}/attestations/{id}/download | read | attestations | Retrieve an attestation bundle. |
| GET | api/v4/projects/{id}/audit_events | read | projects | List all project audit events. |
| GET | api/v4/projects/{id}/audit_events/{id} | read | projects | Retrieve a project audit event. |
| GET | api/v4/projects/{id}/avatar | read | avatars | Download a project avatar. |
| GET | api/v4/projects/{id}/badges | read | badges | List all badges for a project. |
| POST | api/v4/projects/{id}/badges | write | badges | Create a badge for a project. |
| GET | api/v4/projects/{id}/badges/render | read | badges | Retrieve a badge preview for a project. |
| GET | api/v4/projects/{id}/badges/{id} | read | badges | Retrieve a badge for a project. |
| PUT | api/v4/projects/{id}/badges/{id} | write | badges | Update a badge for a project. |
| DELETE | api/v4/projects/{id}/badges/{id} | write | badges | Delete a badge from a project. |
| GET | api/v4/projects/{id}/boards | read | boards | List all project issue boards. |
| POST | api/v4/projects/{id}/boards | write | boards | Create an issue board. |
| GET | api/v4/projects/{id}/boards/{id} | read | boards | Retrieve an issue board. |
| PUT | api/v4/projects/{id}/boards/{id} | write | boards | Update an issue board. |
| DELETE | api/v4/projects/{id}/boards/{id} | write | boards | Delete an issue board. |
| GET | api/v4/projects/{id}/boards/{id}/lists | read | boards | List all board lists in an issue board. |
| POST | api/v4/projects/{id}/boards/{id}/lists | write | boards | Create an issue board list. |
| GET | api/v4/projects/{id}/boards/{id}/lists/{id} | read | boards | Retrieve a board list. |
| PUT | api/v4/projects/{id}/boards/{id}/lists/{id} | write | boards | Update position of a board list. |
| DELETE | api/v4/projects/{id}/boards/{id}/lists/{id} | write | boards | Delete a list from an issue board. |
| POST | api/v4/projects/{id}/catalog/publish | write | ci catalog | Publish a new component project release as version to the CI/CD catalog. |
| GET | api/v4/projects/{id}/ci/lint | read | ci lint | Validate existing CI/CD configuration. |
| POST | api/v4/projects/{id}/ci/lint | read | ci lint | Validate a CI/CD configuration. |
| GET | api/v4/projects/{id}/cluster_agents | read | cluster agents | List all agents. |
| POST | api/v4/projects/{id}/cluster_agents | write | cluster agents | Create an agent. |
| GET | api/v4/projects/{id}/cluster_agents/{id} | read | cluster agents | Retrieve details on an agent. |
| DELETE | api/v4/projects/{id}/cluster_agents/{id} | write | cluster agents | Delete an agent. |
| GET | api/v4/projects/{id}/cluster_agents/{id}/tokens | read | cluster agents | List all agent tokens. |
| POST | api/v4/projects/{id}/cluster_agents/{id}/tokens | write | cluster agents | Create an agent token. |
| GET | api/v4/projects/{id}/cluster_agents/{id}/tokens/{id} | read | cluster agents | Retrieve an agent token. |
| DELETE | api/v4/projects/{id}/cluster_agents/{id}/tokens/{id} | write | cluster agents | Revoke an agent token. |
| GET | api/v4/projects/{id}/cluster_agents/{id}/url_configurations | read | cluster agents | List all agent URL configurations. |
| POST | api/v4/projects/{id}/cluster_agents/{id}/url_configurations | write | cluster agents | Create an agent URL configuration. |
| GET | api/v4/projects/{id}/cluster_agents/{id}/url_configurations/{id} | read | cluster agents | Retrieve an agent URL configuration. |
| DELETE | api/v4/projects/{id}/cluster_agents/{id}/url_configurations/{id} | write | cluster agents | Delete an agent URL configuration. |
| GET | api/v4/projects/{id}/clusters | write | clusters | List all clusters in a project. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/clusters/user | write | clusters | Add a cluster to a project. |
| GET | api/v4/projects/{id}/clusters/{id} | write | clusters | Retrieve a cluster from a project. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/clusters/{id} | write | clusters | Update a cluster in a project. |
| DELETE | api/v4/projects/{id}/clusters/{id} | write | clusters | Delete cluster from a project. |
| PATCH | api/v4/projects/{id}/compliance_external_controls/{id}/status | write | compliance policy settings | Set status of an external control. |
| POST | api/v4/projects/{id}/create_ci_config | write | projects | Create a CI configuration merge request. |
| GET | api/v4/projects/{id}/dependencies | read | dependency management | List all project dependencies. |
| POST | api/v4/projects/{id}/dependency_list_exports | write | dependency management | Create a dependency list export. |
| GET | api/v4/projects/{id}/dependency_proxy/packages/maven/{id}/{id} | write | dependency proxy | Proxy the download of a maven package file at a project level. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/dependency_proxy/packages/npm/{id}/-/{id} | write | dependency proxy | Proxy the download of a NPM package tarball. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/deploy_keys | read | deploy resources | List all deploy keys for project. |
| POST | api/v4/projects/{id}/deploy_keys | write | deploy resources | Add a deploy key for a project. |
| GET | api/v4/projects/{id}/deploy_keys/{id} | read | deploy resources | Retrieve a deploy key. |
| PUT | api/v4/projects/{id}/deploy_keys/{id} | write | deploy resources | Update a deploy key. |
| DELETE | api/v4/projects/{id}/deploy_keys/{id} | write | deploy resources | Delete a deploy key. |
| POST | api/v4/projects/{id}/deploy_keys/{id}/enable | write | deploy resources | Enable a deploy key. |
| GET | api/v4/projects/{id}/deploy_tokens | read | deploy resources | List all project deploy tokens. |
| POST | api/v4/projects/{id}/deploy_tokens | write | deploy resources | Create a project deploy token. |
| GET | api/v4/projects/{id}/deploy_tokens/{id} | read | deploy resources | Retrieve a project deploy token. |
| DELETE | api/v4/projects/{id}/deploy_tokens/{id} | write | deploy resources | Delete a project deploy token. |
| GET | api/v4/projects/{id}/deployments | read | deploy resources | List all project deployments. |
| POST | api/v4/projects/{id}/deployments | write | deploy resources | Create a deployment. |
| GET | api/v4/projects/{id}/deployments/{id} | read | deploy resources | Retrieve a deployment. |
| PUT | api/v4/projects/{id}/deployments/{id} | write | deploy resources | Update a deployment. |
| DELETE | api/v4/projects/{id}/deployments/{id} | write | deploy resources | Delete a deployment. |
| POST | api/v4/projects/{id}/deployments/{id}/approval | write | deploy resources | Approve or reject a deployment. |
| GET | api/v4/projects/{id}/deployments/{id}/merge_requests | read | deploy resources | List all merge requests associated with a deployment. |
| GET | api/v4/projects/{id}/dora/metrics | read | dora metrics | Retrieve project-level DORA metrics. |
| GET | api/v4/projects/{id}/environments | read | environments | List all environments. |
| POST | api/v4/projects/{id}/environments | write | environments | Create an environment. |
| DELETE | api/v4/projects/{id}/environments/review_apps | write | environments | Schedule multiple stopped review apps for deletion. |
| POST | api/v4/projects/{id}/environments/stop_stale | write | environments | Stop stale environments. |
| GET | api/v4/projects/{id}/environments/{id} | read | environments | Retrieve an environment. |
| PUT | api/v4/projects/{id}/environments/{id} | write | environments | Update an existing environment. |
| DELETE | api/v4/projects/{id}/environments/{id} | write | environments | Delete an environment. |
| POST | api/v4/projects/{id}/environments/{id}/stop | write | environments | Stop an environment. |
| GET | api/v4/projects/{id}/error_tracking/client_keys | write | error tracking | List all project client keys. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/error_tracking/client_keys | write | error tracking | Create a client key. |
| DELETE | api/v4/projects/{id}/error_tracking/client_keys/{id} | write | error tracking | Delete a client key. |
| GET | api/v4/projects/{id}/error_tracking/settings | read | error tracking | Retrieve Error Tracking settings for a project. |
| PUT | api/v4/projects/{id}/error_tracking/settings | write | error tracking | Create Error Tracking settings for a project. |
| PATCH | api/v4/projects/{id}/error_tracking/settings | write | error tracking | Update Error Tracking settings for a project. |
| GET | api/v4/projects/{id}/events | read | events | List all visible events for a project. |
| GET | api/v4/projects/{id}/export | read | project import | Retrieve the status of a project export. |
| POST | api/v4/projects/{id}/export | write | project import | Export a project. |
| GET | api/v4/projects/{id}/export/download | read | project import | Download a project export. |
| POST | api/v4/projects/{id}/export_relations | write | project import | Schedule a relations export for a project. |
| GET | api/v4/projects/{id}/export_relations/download | read | project import | Download a relations export for a project. |
| GET | api/v4/projects/{id}/export_relations/status | read | project import | Retrieve the status of an relations export for a project. |
| GET | api/v4/projects/{id}/external_status_checks | read | external status checks | Retrieve project external status check services. |
| POST | api/v4/projects/{id}/external_status_checks | write | external status checks | Create external status check service. |
| PUT | api/v4/projects/{id}/external_status_checks/{id} | write | external status checks | Update external status check service. |
| DELETE | api/v4/projects/{id}/external_status_checks/{id} | write | external status checks | Delete external status check service. |
| GET | api/v4/projects/{id}/feature_flags | read | feature flags | List all feature flags for a project. |
| POST | api/v4/projects/{id}/feature_flags | write | feature flags | Create a feature flag. |
| GET | api/v4/projects/{id}/feature_flags/{id} | read | feature flags | Retrieve a feature flag. |
| PUT | api/v4/projects/{id}/feature_flags/{id} | write | feature flags | Update a feature flag. |
| DELETE | api/v4/projects/{id}/feature_flags/{id} | write | feature flags | Delete a feature flag. |
| GET | api/v4/projects/{id}/feature_flags_settings | read | feature flags | Retrieve feature flag settings. |
| PUT | api/v4/projects/{id}/feature_flags_settings | write | feature flags | Update feature flag settings. |
| GET | api/v4/projects/{id}/feature_flags_user_lists | read | feature flags | List all feature flag user lists for a project. |
| POST | api/v4/projects/{id}/feature_flags_user_lists | write | feature flags | Create a feature flag user list. |
| GET | api/v4/projects/{id}/feature_flags_user_lists/{id} | read | feature flags | Retrieve a feature flag user list. |
| PUT | api/v4/projects/{id}/feature_flags_user_lists/{id} | write | feature flags | Update a feature flag user list. |
| DELETE | api/v4/projects/{id}/feature_flags_user_lists/{id} | write | feature flags | Delete feature flag user list. |
| POST | api/v4/projects/{id}/fork | write | projects | Create a fork of a project. |
| DELETE | api/v4/projects/{id}/fork | write | projects | Delete a fork relationship. |
| POST | api/v4/projects/{id}/fork/{id} | write | projects | Create a fork relationship. |
| GET | api/v4/projects/{id}/forks | read | projects | List all forks of a project. |
| GET | api/v4/projects/{id}/freeze_periods | read | freeze periods | List all freeze periods. |
| POST | api/v4/projects/{id}/freeze_periods | write | freeze periods | Create a freeze period. |
| GET | api/v4/projects/{id}/freeze_periods/{id} | read | freeze periods | Retrieve a freeze period. |
| PUT | api/v4/projects/{id}/freeze_periods/{id} | write | freeze periods | Update a freeze period. |
| DELETE | api/v4/projects/{id}/freeze_periods/{id} | write | freeze periods | Delete a freeze period. |
| POST | api/v4/projects/{id}/github/webhooks | write | project import | Receive a GitHub webhook delivery for an OAuth-connected repository. |
| GET | api/v4/projects/{id}/google_cloud/setup/integrations.sh | write | project google cloud integration | Retrieve setup script for Google Cloud integration. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/google_cloud/setup/runner_deployment_project.sh | read | project google cloud integration | Retrieve configuration script for Google Cloud runner provisioning. |
| GET | api/v4/projects/{id}/groups | read | projects | List all ancestor groups. |
| GET | api/v4/projects/{id}/hooks | write | hooks | List all webhooks for a project. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/hooks | write | hooks | Add a webhook to a project. |
| GET | api/v4/projects/{id}/hooks/{id} | write | hooks | Retrieve a project webhook. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/hooks/{id} | write | hooks | Update a project webhook. |
| DELETE | api/v4/projects/{id}/hooks/{id} | write | hooks | Delete a project webhook. |
| PUT | api/v4/projects/{id}/hooks/{id}/custom_headers/{id} | write | hooks | Update a custom header. |
| DELETE | api/v4/projects/{id}/hooks/{id}/custom_headers/{id} | write | hooks | Delete a custom header. |
| GET | api/v4/projects/{id}/hooks/{id}/events | write | hooks | List all events. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/hooks/{id}/events/{id}/resend | write | hooks | Resend a webhook event. |
| POST | api/v4/projects/{id}/hooks/{id}/test/{id} | write | hooks | Trigger a test webhook. |
| PUT | api/v4/projects/{id}/hooks/{id}/url_variables/{id} | write | hooks | Update a URL variable. |
| DELETE | api/v4/projects/{id}/hooks/{id}/url_variables/{id} | write | hooks | Delete a URL variable. |
| POST | api/v4/projects/{id}/housekeeping | write | projects | Start the housekeeping task for a project. |
| GET | api/v4/projects/{id}/import | read | project import | Retrieve the status of a project import. |
| POST | api/v4/projects/{id}/import/git | write | project import | Import a project from a Git URL. |
| POST | api/v4/projects/{id}/import/github/sync/restore | write | project import | Restore GitHub updates with a new personal access token. |
| POST | api/v4/projects/{id}/import_project_members/{id} | write | projects | Import members. |
| GET | api/v4/projects/{id}/integrations | write | integrations | List all active integrations. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/integrations/apple-app-store | write | integrations | Create or update the Apple App Store integration. |
| PUT | api/v4/projects/{id}/integrations/asana | write | integrations | Create or update the Asana integration. |
| PUT | api/v4/projects/{id}/integrations/assembla | write | integrations | Create or update the Assembla integration. |
| PUT | api/v4/projects/{id}/integrations/bamboo | write | integrations | Create or update the Bamboo integration. |
| PUT | api/v4/projects/{id}/integrations/bugzilla | write | integrations | Create or update the Bugzilla integration. |
| PUT | api/v4/projects/{id}/integrations/buildkite | write | integrations | Create or update the Buildkite integration. |
| PUT | api/v4/projects/{id}/integrations/campfire | write | integrations | Create or update the Campfire integration. |
| PUT | api/v4/projects/{id}/integrations/clickup | write | integrations | Create or update the Clickup integration. |
| PUT | api/v4/projects/{id}/integrations/confluence | write | integrations | Create or update the Confluence integration. |
| PUT | api/v4/projects/{id}/integrations/custom-issue-tracker | write | integrations | Create or update the Custom Issue Tracker integration. |
| PUT | api/v4/projects/{id}/integrations/datadog | write | integrations | Create or update the Datadog integration. |
| PUT | api/v4/projects/{id}/integrations/diffblue-cover | write | integrations | Create or update the Diffblue Cover integration. |
| PUT | api/v4/projects/{id}/integrations/discord | write | integrations | Create or update the Discord integration. |
| PUT | api/v4/projects/{id}/integrations/drone-ci | write | integrations | Create or update the Drone Ci integration. |
| PUT | api/v4/projects/{id}/integrations/emails-on-push | write | integrations | Create or update the Emails On Push integration. |
| PUT | api/v4/projects/{id}/integrations/ewm | write | integrations | Create or update the Ewm integration. |
| PUT | api/v4/projects/{id}/integrations/external-wiki | write | integrations | Create or update the External Wiki integration. |
| PUT | api/v4/projects/{id}/integrations/git-guardian | write | integrations | Create or update the Git Guardian integration. |
| PUT | api/v4/projects/{id}/integrations/github | write | integrations | Create or update the Github integration. |
| PUT | api/v4/projects/{id}/integrations/gitlab-slack-application | write | integrations | Create or update the Gitlab Slack Application integration. |
| PUT | api/v4/projects/{id}/integrations/google-cloud-platform-artifact-registry | write | integrations | Create or update the Google Cloud Platform Artifact Registry integration. |
| PUT | api/v4/projects/{id}/integrations/google-cloud-platform-workload-identity-federation | write | integrations | Create or update the Google Cloud Platform Workload Identity Federation integration. |
| PUT | api/v4/projects/{id}/integrations/google-play | write | integrations | Create or update the Google Play integration. |
| PUT | api/v4/projects/{id}/integrations/hangouts-chat | write | integrations | Create or update the Hangouts Chat integration. |
| PUT | api/v4/projects/{id}/integrations/harbor | write | integrations | Create or update the Harbor integration. |
| PUT | api/v4/projects/{id}/integrations/irker | write | integrations | Create or update the Irker integration. |
| PUT | api/v4/projects/{id}/integrations/jenkins | write | integrations | Create or update the Jenkins integration. |
| PUT | api/v4/projects/{id}/integrations/jira | write | integrations | Create or update the Jira integration. |
| PUT | api/v4/projects/{id}/integrations/jira-cloud-app | write | integrations | Create or update the Jira Cloud App integration. |
| PUT | api/v4/projects/{id}/integrations/linear | write | integrations | Create or update the Linear integration. |
| PUT | api/v4/projects/{id}/integrations/matrix | write | integrations | Create or update the Matrix integration. |
| PUT | api/v4/projects/{id}/integrations/mattermost | write | integrations | Create or update the Mattermost integration. |
| PUT | api/v4/projects/{id}/integrations/mattermost-slash-commands | write | integrations | Create or update the Mattermost Slash Commands integration. |
| POST | api/v4/projects/{id}/integrations/mattermost_slash_commands/trigger | write | integrations | Trigger a slash command for mattermost-slash-commands. |
| PUT | api/v4/projects/{id}/integrations/microsoft-teams | write | integrations | Create or update the Microsoft Teams integration. |
| PUT | api/v4/projects/{id}/integrations/mock-ci | write | integrations | Create or update the Mock Ci integration. |
| PUT | api/v4/projects/{id}/integrations/mock-monitoring | write | integrations | Create or update the Mock Monitoring integration. |
| PUT | api/v4/projects/{id}/integrations/packagist | write | integrations | Create or update the Packagist integration. |
| PUT | api/v4/projects/{id}/integrations/phorge | write | integrations | Create or update the Phorge integration. |
| PUT | api/v4/projects/{id}/integrations/pipelines-email | write | integrations | Create or update the Pipelines Email integration. |
| PUT | api/v4/projects/{id}/integrations/pivotaltracker | write | integrations | Create or update the Pivotaltracker integration. |
| PUT | api/v4/projects/{id}/integrations/pumble | write | integrations | Create or update the Pumble integration. |
| PUT | api/v4/projects/{id}/integrations/pushover | write | integrations | Create or update the Pushover integration. |
| PUT | api/v4/projects/{id}/integrations/redmine | write | integrations | Create or update the Redmine integration. |
| PUT | api/v4/projects/{id}/integrations/slack | write | integrations | Create or update the Slack integration. |
| PUT | api/v4/projects/{id}/integrations/squash-tm | write | integrations | Create or update the Squash Tm integration. |
| PUT | api/v4/projects/{id}/integrations/teamcity | write | integrations | Create or update the Teamcity integration. |
| PUT | api/v4/projects/{id}/integrations/telegram | write | integrations | Create or update the Telegram integration. |
| PUT | api/v4/projects/{id}/integrations/unify-circuit | write | integrations | Create or update the Unify Circuit integration. |
| PUT | api/v4/projects/{id}/integrations/webex-teams | write | integrations | Create or update the Webex Teams integration. |
| PUT | api/v4/projects/{id}/integrations/workday | write | integrations | Create or update the Workday integration. |
| PUT | api/v4/projects/{id}/integrations/youtrack | write | integrations | Create or update the Youtrack integration. |
| PUT | api/v4/projects/{id}/integrations/zentao | write | integrations | Create or update the Zentao integration. |
| GET | api/v4/projects/{id}/integrations/{id} | write | integrations | Retrieve integration settings. Kept out of read: the response can carry secret values. |
| DELETE | api/v4/projects/{id}/integrations/{id} | write | integrations | Disable an integration. |
| GET | api/v4/projects/{id}/invitations | read | invitations | List all pending invitations for a project. |
| POST | api/v4/projects/{id}/invitations | write | invitations | Add a member to a project. |
| PUT | api/v4/projects/{id}/invitations/{id} | write | invitations | Update an invitation to a project. |
| DELETE | api/v4/projects/{id}/invitations/{id} | write | invitations | Delete an invitation to a project. |
| GET | api/v4/projects/{id}/invited_groups | read | projects | List all invited groups in a project. |
| GET | api/v4/projects/{id}/issues | read | projects | List all project issues. |
| POST | api/v4/projects/{id}/issues | write | projects | Create an issue. |
| GET | api/v4/projects/{id}/issues/{id} | read | projects | Retrieve a project issue. |
| PUT | api/v4/projects/{id}/issues/{id} | write | projects | Update an issue. |
| DELETE | api/v4/projects/{id}/issues/{id} | write | projects | Delete an issue. |
| POST | api/v4/projects/{id}/issues/{id}/add_spent_time | write | issues | Add spent time for an issue. |
| GET | api/v4/projects/{id}/issues/{id}/award_emoji | read | award emoji | List all emoji reactions for an issue. |
| POST | api/v4/projects/{id}/issues/{id}/award_emoji | write | award emoji | Add an emoji reaction to an issue. |
| GET | api/v4/projects/{id}/issues/{id}/award_emoji/{id} | read | award emoji | Retrieve an emoji reaction from an issue. |
| DELETE | api/v4/projects/{id}/issues/{id}/award_emoji/{id} | write | award emoji | Delete an emoji reaction from an issue. |
| POST | api/v4/projects/{id}/issues/{id}/clone | write | projects | Clone an issue. |
| GET | api/v4/projects/{id}/issues/{id}/closed_by | read | projects | List all merge requests that close an issue on merge. |
| GET | api/v4/projects/{id}/issues/{id}/discussions | read | discussions | List all discussions for an issue. |
| POST | api/v4/projects/{id}/issues/{id}/discussions | write | discussions | Create an issue discussion. |
| GET | api/v4/projects/{id}/issues/{id}/discussions/{id} | read | discussions | Retrieve a discussion for an issue. |
| PUT | api/v4/projects/{id}/issues/{id}/discussions/{id} | write | discussions | Resolve or unresolve an issue discussion. |
| GET | api/v4/projects/{id}/issues/{id}/discussions/{id}/notes | read | discussions | List comments in an issue discussion. |
| POST | api/v4/projects/{id}/issues/{id}/discussions/{id}/notes | write | discussions | Add a comment to an issue discussion. |
| GET | api/v4/projects/{id}/issues/{id}/discussions/{id}/notes/{id} | read | discussions | Retrieve a comment from an issue discussion. |
| PUT | api/v4/projects/{id}/issues/{id}/discussions/{id}/notes/{id} | write | discussions | Update a comment in an issue discussion. |
| DELETE | api/v4/projects/{id}/issues/{id}/discussions/{id}/notes/{id} | write | discussions | Delete a comment from an issue discussion. |
| GET | api/v4/projects/{id}/issues/{id}/links | read | issues | List all issue links. |
| POST | api/v4/projects/{id}/issues/{id}/links | write | issues | Create an issue link. |
| GET | api/v4/projects/{id}/issues/{id}/links/{id} | read | issues | Retrieve an issue link. |
| DELETE | api/v4/projects/{id}/issues/{id}/links/{id} | write | issues | Delete an issue link. |
| GET | api/v4/projects/{id}/issues/{id}/metric_images | read | metric images | List all metric images for an incident. |
| POST | api/v4/projects/{id}/issues/{id}/metric_images | write | metric images | Upload a metric image for an incident. |
| POST | api/v4/projects/{id}/issues/{id}/metric_images/authorize | write | metric images | Authorize metric image upload. |
| PUT | api/v4/projects/{id}/issues/{id}/metric_images/{id} | write | metric images | Update a metric image for an incident. |
| DELETE | api/v4/projects/{id}/issues/{id}/metric_images/{id} | write | metric images | Delete a metric image from an incident. |
| POST | api/v4/projects/{id}/issues/{id}/move | write | projects | Move an issue. |
| GET | api/v4/projects/{id}/issues/{id}/notes | read | notes | List all issue notes. |
| POST | api/v4/projects/{id}/issues/{id}/notes | write | notes | Create an issue note. |
| GET | api/v4/projects/{id}/issues/{id}/notes/{id} | read | notes | Retrieve an issue note. |
| PUT | api/v4/projects/{id}/issues/{id}/notes/{id} | write | notes | Update an issue note. |
| DELETE | api/v4/projects/{id}/issues/{id}/notes/{id} | write | notes | Delete an issue note. |
| GET | api/v4/projects/{id}/issues/{id}/notes/{id}/award_emoji | read | award emoji | List all emoji reactions for an issue comment. |
| POST | api/v4/projects/{id}/issues/{id}/notes/{id}/award_emoji | write | award emoji | Add an emoji reaction to an issue comment. |
| GET | api/v4/projects/{id}/issues/{id}/notes/{id}/award_emoji/{id} | read | award emoji | Retrieve an emoji reaction from an issue comment. |
| DELETE | api/v4/projects/{id}/issues/{id}/notes/{id}/award_emoji/{id} | write | award emoji | Delete an emoji reaction from an issue comment. |
| GET | api/v4/projects/{id}/issues/{id}/participants | read | issues | List all participants in an issue. |
| GET | api/v4/projects/{id}/issues/{id}/related_merge_requests | read | issues | List all merge requests related to an issue. |
| PUT | api/v4/projects/{id}/issues/{id}/reorder | write | projects | Update the order of an issue. |
| POST | api/v4/projects/{id}/issues/{id}/reset_spent_time | write | issues | Reset spent time for an issue. |
| POST | api/v4/projects/{id}/issues/{id}/reset_time_estimate | write | issues | Reset the estimated time for an issue. |
| GET | api/v4/projects/{id}/issues/{id}/resource_iteration_events | read | resource events | List all issue iteration events. |
| GET | api/v4/projects/{id}/issues/{id}/resource_iteration_events/{id} | read | resource events | Retrieve an issue iteration event. |
| GET | api/v4/projects/{id}/issues/{id}/resource_label_events | read | resource events | List all project issue label events. |
| GET | api/v4/projects/{id}/issues/{id}/resource_label_events/{id} | read | resource events | Retrieve an issue label event. |
| GET | api/v4/projects/{id}/issues/{id}/resource_milestone_events | read | resource events | List all project issue milestone events. |
| GET | api/v4/projects/{id}/issues/{id}/resource_milestone_events/{id} | read | resource events | Retrieve an issue milestone event. |
| GET | api/v4/projects/{id}/issues/{id}/resource_state_events | read | resource events | List all project issue state events. |
| GET | api/v4/projects/{id}/issues/{id}/resource_state_events/{id} | read | resource events | Retrieve an issue state event. |
| GET | api/v4/projects/{id}/issues/{id}/resource_weight_events | read | resource events | List all project issue weight events. |
| GET | api/v4/projects/{id}/issues/{id}/resource_weight_events/{id} | read | resource events | Retrieve single issue weight event. |
| POST | api/v4/projects/{id}/issues/{id}/subscribe | write | resource subscriptions | Subscribe to an issue. |
| POST | api/v4/projects/{id}/issues/{id}/time_estimate | write | issues | Set the estimated time for an issue. |
| GET | api/v4/projects/{id}/issues/{id}/time_stats | read | issues | Retrieve time tracking stats for an issue. |
| POST | api/v4/projects/{id}/issues/{id}/todo | write | to-dos | Create a to-do item for an issuable. |
| POST | api/v4/projects/{id}/issues/{id}/unsubscribe | write | resource subscriptions | Unsubscribe to an issue. |
| GET | api/v4/projects/{id}/issues/{id}/user_agent_detail | read | issues | Retrieve user agent details for an issue. |
| GET | api/v4/projects/{id}/issues_statistics | read | projects | Retrieve issues statistics for a project. |
| GET | api/v4/projects/{id}/iterations | read | iterations | List all project iterations. |
| GET | api/v4/projects/{id}/job_token_scope | read | projects job token scope | Retrieve the CI/CD job token access settings for a project. |
| PATCH | api/v4/projects/{id}/job_token_scope | write | projects job token scope | Update the CI/CD job token access settings for a project. |
| GET | api/v4/projects/{id}/job_token_scope/allowlist | read | projects job token scope | List all projects in a CI/CD job token allowlist. |
| POST | api/v4/projects/{id}/job_token_scope/allowlist | write | projects job token scope | Add a project to a CI/CD job token allowlist. |
| DELETE | api/v4/projects/{id}/job_token_scope/allowlist/{id} | write | projects job token scope | Delete a project from a CI/CD job token allowlist. |
| GET | api/v4/projects/{id}/job_token_scope/groups_allowlist | read | projects job token scope | List all groups in a CI/CD job token allowlist. |
| POST | api/v4/projects/{id}/job_token_scope/groups_allowlist | write | projects job token scope | Add a group to a CI/CD job token allowlist. |
| DELETE | api/v4/projects/{id}/job_token_scope/groups_allowlist/{id} | write | projects job token scope | Delete a group from a CI/CD job token allowlist. |
| GET | api/v4/projects/{id}/jobs | read | ci jobs | List all jobs for a project. |
| GET | api/v4/projects/{id}/jobs/artifacts/{id}/download | write | job artifacts | Retrieve job artifacts. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/jobs/artifacts/{id}/raw/{id} | write | job artifacts | Download a specific file from artifacts archive from a ref. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/jobs/{id} | read | ci jobs | Retrieve a job. |
| GET | api/v4/projects/{id}/jobs/{id}/artifacts | write | job artifacts | Download an artifact from a job. Kept out of read: the response can carry secret values. |
| DELETE | api/v4/projects/{id}/jobs/{id}/artifacts | write | job artifacts | Delete job artifacts. |
| POST | api/v4/projects/{id}/jobs/{id}/artifacts/keep | write | job artifacts | Retain job artifacts. |
| GET | api/v4/projects/{id}/jobs/{id}/artifacts/tree | write | job artifacts | List all files in an artifacts archive. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/jobs/{id}/artifacts/{id} | write | job artifacts | Download a specific file from artifacts archive. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/jobs/{id}/cancel | write | ci jobs | Cancel a job. |
| POST | api/v4/projects/{id}/jobs/{id}/erase | write | ci jobs | Erase a job. |
| POST | api/v4/projects/{id}/jobs/{id}/play | write | ci jobs | Run a job. |
| POST | api/v4/projects/{id}/jobs/{id}/retry | write | ci jobs | Retry a job. |
| GET | api/v4/projects/{id}/jobs/{id}/trace | write | ci jobs | Get a trace of a specific job of a project. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/labels | read | labels | List all project labels. |
| POST | api/v4/projects/{id}/labels | write | labels | Create a project label. |
| PUT | api/v4/projects/{id}/labels | write | labels | Update an existing label. At least one optional parameter is required. |
| DELETE | api/v4/projects/{id}/labels | write | labels | Delete an existing label. |
| PUT | api/v4/projects/{id}/labels/promote | write | labels | Promote a label to a group label. |
| GET | api/v4/projects/{id}/labels/{id} | read | labels | Retrieve a project label. |
| PUT | api/v4/projects/{id}/labels/{id} | write | labels | Update a project label. |
| DELETE | api/v4/projects/{id}/labels/{id} | write | labels | Delete a project label. |
| PUT | api/v4/projects/{id}/labels/{id}/promote | write | labels | Promote a project label to a group label. |
| POST | api/v4/projects/{id}/labels/{id}/subscribe | write | resource subscriptions | Subscribe to a project label. |
| POST | api/v4/projects/{id}/labels/{id}/unsubscribe | write | resource subscriptions | Unsubscribe to a project label. |
| GET | api/v4/projects/{id}/languages | read | projects | Retrieve programming language usage information. |
| GET | api/v4/projects/{id}/members | read | members | List all direct members of a project. |
| POST | api/v4/projects/{id}/members | write | members | Add a member to a project. |
| GET | api/v4/projects/{id}/members/all | read | members | List all members of a project. |
| GET | api/v4/projects/{id}/members/all/{id} | read | members | Retrieve a project member. |
| GET | api/v4/projects/{id}/members/{id} | read | members | Retrieve a direct project member. |
| PUT | api/v4/projects/{id}/members/{id} | write | members | Update a project member. |
| DELETE | api/v4/projects/{id}/members/{id} | write | members | Remove a member from a project. |
| GET | api/v4/projects/{id}/merge_request_approval_setting | read | merge request approvals | Retrieve MR approval settings for a project. |
| PUT | api/v4/projects/{id}/merge_request_approval_setting | write | merge request approvals | Update MR approval settings for a project. |
| GET | api/v4/projects/{id}/merge_requests | read | merge requests | List all project merge requests. |
| POST | api/v4/projects/{id}/merge_requests | write | merge requests | Create a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id} | read | merge requests | Retrieve a merge request. |
| PUT | api/v4/projects/{id}/merge_requests/{id} | write | merge requests | Update a merge request. |
| DELETE | api/v4/projects/{id}/merge_requests/{id} | write | merge requests | Delete a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/add_spent_time | write | merge requests | Add spent time for a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/approval_rules | read | merge request approvals | List all approval rules for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/approval_rules | write | merge request approvals | Create an approval rule for a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/approval_rules/{id} | read | merge request approvals | Retrieve an approval rule for a specific merge request. |
| PUT | api/v4/projects/{id}/merge_requests/{id}/approval_rules/{id} | write | merge request approvals | Update an approval rule for a merge request. |
| DELETE | api/v4/projects/{id}/merge_requests/{id}/approval_rules/{id} | write | merge request approvals | Delete an approval rule for a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/approval_state | read | merge request approvals | Retrieve approval details for a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/approvals | read | merge request approvals | Retrieve approval state for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/approvals | write | merge request approvals | Change approval-related configuration. |
| POST | api/v4/projects/{id}/merge_requests/{id}/approve | write | merge request approvals | Approve merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/award_emoji | read | award emoji | List all emoji reactions for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/award_emoji | write | award emoji | Add an emoji reaction to a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/award_emoji/{id} | read | award emoji | Retrieve an emoji reaction from a merge request. |
| DELETE | api/v4/projects/{id}/merge_requests/{id}/award_emoji/{id} | write | award emoji | Delete an emoji reaction from a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/blockees | read | merge requests | Retrieve blocked merge requests. |
| GET | api/v4/projects/{id}/merge_requests/{id}/blocks | read | merge requests | List all dependencies for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/blocks | write | merge requests | Create a merge request dependency. |
| GET | api/v4/projects/{id}/merge_requests/{id}/blocks/{id} | read | merge requests | Retrieve a merge request dependency. |
| DELETE | api/v4/projects/{id}/merge_requests/{id}/blocks/{id} | write | merge requests | Remove a merge request dependency. |
| POST | api/v4/projects/{id}/merge_requests/{id}/cancel_auto_merge | write | merge requests | Cancel auto merge. |
| POST | api/v4/projects/{id}/merge_requests/{id}/cancel_merge_when_pipeline_succeeds | write | merge requests | Cancel merge when pipeline succeeds. |
| GET | api/v4/projects/{id}/merge_requests/{id}/changes | read | merge requests | Retrieve merge request changes. |
| GET | api/v4/projects/{id}/merge_requests/{id}/closes_issues | read | merge requests | List all issues that close on merge. |
| GET | api/v4/projects/{id}/merge_requests/{id}/commits | read | merge requests | Retrieve merge request commits. |
| GET | api/v4/projects/{id}/merge_requests/{id}/context_commits | read | merge requests | List all context commits for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/context_commits | write | merge requests | Create context commits for a merge request. |
| DELETE | api/v4/projects/{id}/merge_requests/{id}/context_commits | write | merge requests | Delete context commits from a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/diffs | read | merge requests | List all merge request diffs. |
| GET | api/v4/projects/{id}/merge_requests/{id}/discussions | read | discussions | List all discussions for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/discussions | write | discussions | Create a merge request discussion. |
| GET | api/v4/projects/{id}/merge_requests/{id}/discussions/{id} | read | discussions | Retrieve a discussion for a merge request. |
| PUT | api/v4/projects/{id}/merge_requests/{id}/discussions/{id} | write | discussions | Resolve or unresolve a merge request discussion. |
| GET | api/v4/projects/{id}/merge_requests/{id}/discussions/{id}/notes | read | discussions | List comments in a merge request discussion. |
| POST | api/v4/projects/{id}/merge_requests/{id}/discussions/{id}/notes | write | discussions | Add a comment to a merge request discussion. |
| GET | api/v4/projects/{id}/merge_requests/{id}/discussions/{id}/notes/{id} | read | discussions | Retrieve a comment from a merge request discussion. |
| PUT | api/v4/projects/{id}/merge_requests/{id}/discussions/{id}/notes/{id} | write | discussions | Update a comment in a merge request discussion. |
| DELETE | api/v4/projects/{id}/merge_requests/{id}/discussions/{id}/notes/{id} | write | discussions | Delete a comment from a merge request discussion. |
| GET | api/v4/projects/{id}/merge_requests/{id}/draft_notes | read | draft notes | List all merge request draft notes. |
| POST | api/v4/projects/{id}/merge_requests/{id}/draft_notes | write | draft notes | Create a draft note. |
| POST | api/v4/projects/{id}/merge_requests/{id}/draft_notes/bulk_publish | write | draft notes | Publish all pending draft notes. |
| GET | api/v4/projects/{id}/merge_requests/{id}/draft_notes/{id} | read | draft notes | Retrieve a draft note. |
| PUT | api/v4/projects/{id}/merge_requests/{id}/draft_notes/{id} | write | draft notes | Update a draft note. |
| DELETE | api/v4/projects/{id}/merge_requests/{id}/draft_notes/{id} | write | draft notes | Delete a draft note. |
| PUT | api/v4/projects/{id}/merge_requests/{id}/draft_notes/{id}/publish | write | draft notes | Publish a draft note. |
| PUT | api/v4/projects/{id}/merge_requests/{id}/merge | write | merge requests | Merge a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/merge_ref | read | merge requests | Merge to default merge ref path. |
| GET | api/v4/projects/{id}/merge_requests/{id}/notes | read | notes | List all merge request notes. |
| POST | api/v4/projects/{id}/merge_requests/{id}/notes | write | notes | Create a merge request note. |
| GET | api/v4/projects/{id}/merge_requests/{id}/notes/{id} | read | notes | Retrieve a merge request note. |
| PUT | api/v4/projects/{id}/merge_requests/{id}/notes/{id} | write | notes | Update a merge request note. |
| DELETE | api/v4/projects/{id}/merge_requests/{id}/notes/{id} | write | notes | Delete a merge request note. |
| GET | api/v4/projects/{id}/merge_requests/{id}/notes/{id}/award_emoji | read | award emoji | List all emoji reactions for a merge request comment. |
| POST | api/v4/projects/{id}/merge_requests/{id}/notes/{id}/award_emoji | write | award emoji | Add an emoji reaction to a merge request comment. |
| GET | api/v4/projects/{id}/merge_requests/{id}/notes/{id}/award_emoji/{id} | read | award emoji | Retrieve an emoji reaction from a merge request comment. |
| DELETE | api/v4/projects/{id}/merge_requests/{id}/notes/{id}/award_emoji/{id} | write | award emoji | Delete an emoji reaction from a merge request comment. |
| GET | api/v4/projects/{id}/merge_requests/{id}/participants | read | merge requests | Retrieve merge request participants. |
| GET | api/v4/projects/{id}/merge_requests/{id}/pipelines | read | merge requests | List all merge request pipelines. |
| POST | api/v4/projects/{id}/merge_requests/{id}/pipelines | write | merge requests | Create a merge request pipeline. |
| GET | api/v4/projects/{id}/merge_requests/{id}/raw_diffs | read | merge requests | Retrieve merge request raw diffs. |
| PUT | api/v4/projects/{id}/merge_requests/{id}/rebase | write | merge requests | Rebase a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/related_issues | read | merge requests | List all issues related to the merge request. |
| PUT | api/v4/projects/{id}/merge_requests/{id}/reset_approvals | write | merge request approvals | Reset approvals for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/reset_spent_time | write | merge requests | Reset spent time for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/reset_time_estimate | write | merge requests | Reset the estimated time for a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/resource_label_events | read | resource events | List all project merge request label events. |
| GET | api/v4/projects/{id}/merge_requests/{id}/resource_label_events/{id} | read | resource events | Retrieve a merge request label event. |
| GET | api/v4/projects/{id}/merge_requests/{id}/resource_milestone_events | read | resource events | List all project merge request milestone events. |
| GET | api/v4/projects/{id}/merge_requests/{id}/resource_milestone_events/{id} | read | resource events | Retrieve a merge request milestone event. |
| GET | api/v4/projects/{id}/merge_requests/{id}/resource_state_events | read | resource events | List all project merge request state events. |
| GET | api/v4/projects/{id}/merge_requests/{id}/resource_state_events/{id} | read | resource events | Retrieve a merge request state event. |
| GET | api/v4/projects/{id}/merge_requests/{id}/reviewers | read | merge requests | Retrieve merge request reviewers. |
| POST | api/v4/projects/{id}/merge_requests/{id}/status_check_responses | write | external status checks | Update status of an external status check. |
| GET | api/v4/projects/{id}/merge_requests/{id}/status_checks | read | external status checks | List all status checks for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/status_checks/{id}/retry | write | external status checks | Retry failed status check for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/subscribe | write | resource subscriptions | Subscribe to a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/suggested_reviewers | write | gitlab duo workflows | Set the AI-recommended reviewers for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/time_estimate | write | merge requests | Set the estimated time for a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/time_stats | read | merge requests | Retrieve time tracking stats for a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/todo | write | to-dos | Create a to-do item for an issuable. |
| POST | api/v4/projects/{id}/merge_requests/{id}/unapprove | write | merge request approvals | Unapprove a merge request. |
| POST | api/v4/projects/{id}/merge_requests/{id}/unsubscribe | write | resource subscriptions | Unsubscribe to a merge request. |
| GET | api/v4/projects/{id}/merge_requests/{id}/versions | read | merge requests | Retrieve merge request diff versions. |
| GET | api/v4/projects/{id}/merge_requests/{id}/versions/{id} | read | merge requests | Retrieve a merge request diff version. |
| GET | api/v4/projects/{id}/merge_trains | read | merge trains | List all merge trains for a project. |
| GET | api/v4/projects/{id}/merge_trains/merge_requests/{id} | read | merge trains | Retrieve merge train status. |
| POST | api/v4/projects/{id}/merge_trains/merge_requests/{id} | write | merge trains | Add a merge request to a merge train. |
| GET | api/v4/projects/{id}/merge_trains/{id} | read | merge trains | List all merge requests in a merge train. |
| GET | api/v4/projects/{id}/milestones | read | milestones | List all project milestones. |
| POST | api/v4/projects/{id}/milestones | write | milestones | Create a project milestone. |
| GET | api/v4/projects/{id}/milestones/{id} | read | milestones | Retrieve a project milestone. |
| PUT | api/v4/projects/{id}/milestones/{id} | write | milestones | Update a project milestone. |
| DELETE | api/v4/projects/{id}/milestones/{id} | write | milestones | Delete a project milestone. |
| GET | api/v4/projects/{id}/milestones/{id}/burndown_events | read | milestones | List all burndown chart events for a milestone. |
| GET | api/v4/projects/{id}/milestones/{id}/issues | read | milestones | List all issues for a project milestone. |
| GET | api/v4/projects/{id}/milestones/{id}/merge_requests | read | milestones | List all merge requests for a project milestone. |
| POST | api/v4/projects/{id}/milestones/{id}/promote | write | milestones | Promote a project milestone to a group milestone. |
| GET | api/v4/projects/{id}/mirror/pull | read | project mirrors | Retrieve project pull mirror details. |
| POST | api/v4/projects/{id}/mirror/pull | write | project mirrors | Start the pull mirroring process for a project. |
| PUT | api/v4/projects/{id}/mirror/pull | write | project mirrors | Update project pull mirroring settings. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow-artifacts/artifacts | write | mlops | MLflow artifact API. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow-artifacts/artifacts/{id}/{id} | write | mlops | Get MLflow artifact file. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/create | write | mlops | Create experiment. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/delete | write | mlops | Delete an experiment. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/get | read | mlops | Fetch experiment by experiment_id. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/get-by-name | read | mlops | Fetch experiment by experiment_name. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/list | read | mlops | List experiments. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/search | write | mlops | Search experiments. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/experiments/set-experiment-tag | write | mlops | Sets a tag for an experiment. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/metrics/get-history | read | mlops | Gets metric history for a run. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/model-versions/create | write | mlops | Creates a Model Version. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/model-versions/get | read | mlops | Fetch model version by name and version. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/model-versions/get-download-uri | read | mlops | Fetch the download URI for the model version. |
| PATCH | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/model-versions/update | write | mlops | Updates a Model Version. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/alias | read | mlops | Gets a Model Version by alias. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/create | write | mlops | Creates a Registered Model. |
| DELETE | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/delete | write | mlops | Delete a Registered Model by Name. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/get | read | mlops | Fetch a Registered Model by Name. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/get-latest-versions | write | mlops | Fetch the latest Model Version for the given Registered Model Name. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/search | read | mlops | Search Registered Models within a project. |
| PATCH | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/registered-models/update | write | mlops | Update a Registered Model by Name. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/create | write | mlops | Creates a Run. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/delete | write | mlops | Delete a run. |
| GET | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/get | read | mlops | Gets an MLFlow Run, which maps to GitLab Candidates. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/log-batch | write | mlops | Logs multiple parameters and metrics. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/log-metric | write | mlops | Logs a metric to a run. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/log-parameter | write | mlops | Logs a parameter to a run. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/search | write | mlops | Searches runs/candidates within a project. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/set-tag | write | mlops | Sets a tag for a run. |
| POST | api/v4/projects/{id}/ml/mlflow/api/2.0/mlflow/runs/update | write | mlops | Updates a Run. |
| GET | api/v4/projects/{id}/notification_settings | read | notification settings | Retrieve notification settings for a project. |
| PUT | api/v4/projects/{id}/notification_settings | write | notification settings | Update notification settings for a project. |
| GET | api/v4/projects/{id}/packages | read | packages | List all packages for a project. |
| GET | api/v4/projects/{id}/packages/generic/{id}/{id}/{id} | write | packages | Download package file. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/packages/generic/{id}/{id}/{id} | write | packages | Upload package file. |
| PUT | api/v4/projects/{id}/packages/generic/{id}/{id}/{id}/authorize | write | packages | Workhorse authorize generic package file. |
| GET | api/v4/projects/{id}/packages/generic/{id}/{id}/{id}/{id} | write | packages | Download package file. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/packages/generic/{id}/{id}/{id}/{id} | write | packages | Upload package file. |
| PUT | api/v4/projects/{id}/packages/generic/{id}/{id}/{id}/{id}/authorize | write | packages | Workhorse authorize generic package file. |
| GET | api/v4/projects/{id}/packages/go/{id}/@v/list | read | packages | List. |
| GET | api/v4/projects/{id}/packages/go/{id}/@v/{id}.info | read | packages | Version metadata. |
| GET | api/v4/projects/{id}/packages/go/{id}/@v/{id}.mod | write | packages | Download module file. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/packages/go/{id}/@v/{id}.zip | write | packages | Download module source. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/packages/maven/{id}/{id} | write | packages | Download the maven package file for a project. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/packages/maven/{id}/{id} | write | packages | Upload the maven package file. |
| PUT | api/v4/projects/{id}/packages/maven/{id}/{id}/authorize | write | packages | Workhorse authorize the maven package file upload. |
| GET | api/v4/projects/{id}/packages/ml_models/{id}/files/{id} | write | ml model registry | Download an ml_model package file. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/packages/ml_models/{id}/files/{id} | write | ml model registry | Workhorse upload model package file. |
| PUT | api/v4/projects/{id}/packages/ml_models/{id}/files/{id}/authorize | write | ml model registry | Workhorse authorize model package file. |
| GET | api/v4/projects/{id}/packages/ml_models/{id}/files/{id}/{id} | write | ml model registry | Download an ml_model package file. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/packages/ml_models/{id}/files/{id}/{id} | write | ml model registry | Workhorse upload model package file. |
| PUT | api/v4/projects/{id}/packages/ml_models/{id}/files/{id}/{id}/authorize | write | ml model registry | Workhorse authorize model package file. |
| GET | api/v4/projects/{id}/packages/protection/rules | read | projects | List all package protection rules. |
| POST | api/v4/projects/{id}/packages/protection/rules | write | projects | Create a package protection rule. |
| PATCH | api/v4/projects/{id}/packages/protection/rules/{id} | write | projects | Update a package protection rule. |
| DELETE | api/v4/projects/{id}/packages/protection/rules/{id} | write | projects | Delete a package protection rule. |
| GET | api/v4/projects/{id}/packages/terraform/modules/{id}/{id} | write | terraform | Download the latest version of a module. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/packages/terraform/modules/{id}/{id}/{id} | write | terraform | Download a specific version of a module. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/packages/terraform/modules/{id}/{id}/{id}/file | write | terraform | Upload Terraform Module package file. |
| PUT | api/v4/projects/{id}/packages/terraform/modules/{id}/{id}/{id}/file/authorize | write | terraform | Workhorse authorize Terraform Module package file. |
| GET | api/v4/projects/{id}/packages/{id} | read | packages | Retrieve a project package. |
| DELETE | api/v4/projects/{id}/packages/{id} | write | packages | Delete a project package. |
| GET | api/v4/projects/{id}/packages/{id}/package_files | read | packages | List all package files. |
| DELETE | api/v4/projects/{id}/packages/{id}/package_files/{id} | write | packages | Delete a package file. |
| GET | api/v4/projects/{id}/packages/{id}/package_files/{id}/download | write | packages | Download a package file. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/packages/{id}/pipelines | read | packages | List all package pipelines. |
| GET | api/v4/projects/{id}/pages | read | gitlab pages | Retrieve Pages settings for a project. |
| PATCH | api/v4/projects/{id}/pages | write | gitlab pages | Update Pages settings for a project. |
| DELETE | api/v4/projects/{id}/pages | write | gitlab pages | Unpublish Pages. |
| GET | api/v4/projects/{id}/pages/domains | read | gitlab pages | List all Pages domains in a project. |
| POST | api/v4/projects/{id}/pages/domains | write | gitlab pages | Create Pages domain. |
| GET | api/v4/projects/{id}/pages/domains/{id} | read | gitlab pages | Retrieve a Pages domain. |
| PUT | api/v4/projects/{id}/pages/domains/{id} | write | gitlab pages | Update Pages domain. |
| DELETE | api/v4/projects/{id}/pages/domains/{id} | write | gitlab pages | Delete Pages domain. |
| PUT | api/v4/projects/{id}/pages/domains/{id}/verify | write | gitlab pages | Verify Pages domain. |
| GET | api/v4/projects/{id}/pages_access | read | projects | Verify Pages access to a project. |
| POST | api/v4/projects/{id}/pipeline | write | pipelines | Create a pipeline. |
| GET | api/v4/projects/{id}/pipeline_schedules | read | pipeline schedules | List all pipeline schedules. |
| POST | api/v4/projects/{id}/pipeline_schedules | write | pipeline schedules | Create a pipeline schedule. |
| GET | api/v4/projects/{id}/pipeline_schedules/{id} | write | pipeline schedules | Retrieve a pipeline schedule. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/pipeline_schedules/{id} | write | pipeline schedules | Update a pipeline schedule. |
| DELETE | api/v4/projects/{id}/pipeline_schedules/{id} | write | pipeline schedules | Delete a pipeline schedule. |
| GET | api/v4/projects/{id}/pipeline_schedules/{id}/pipelines | read | pipeline schedules | List all pipelines triggered by a pipeline schedule. |
| POST | api/v4/projects/{id}/pipeline_schedules/{id}/play | write | pipeline schedules | Run a pipeline schedule. |
| POST | api/v4/projects/{id}/pipeline_schedules/{id}/take_ownership | write | pipeline schedules | Create or update ownership of a pipeline schedule. |
| POST | api/v4/projects/{id}/pipeline_schedules/{id}/variables | write | pipeline schedules | Create a variable for a pipeline schedule. |
| GET | api/v4/projects/{id}/pipeline_schedules/{id}/variables/{id} | write | pipeline schedules | Retrieve a variable for a pipeline schedule. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/pipeline_schedules/{id}/variables/{id} | write | pipeline schedules | Update a variable for a pipeline schedule. |
| DELETE | api/v4/projects/{id}/pipeline_schedules/{id}/variables/{id} | write | pipeline schedules | Delete a variable for a pipeline schedule. |
| GET | api/v4/projects/{id}/pipelines | read | pipelines | List all project pipelines. |
| GET | api/v4/projects/{id}/pipelines/latest | read | pipelines | Retrieve the latest pipeline. |
| GET | api/v4/projects/{id}/pipelines/{id} | read | pipelines | Retrieve a pipeline. |
| DELETE | api/v4/projects/{id}/pipelines/{id} | write | pipelines | Delete a pipeline. |
| GET | api/v4/projects/{id}/pipelines/{id}/bridges | read | pipelines | List all bridge jobs by pipeline. |
| POST | api/v4/projects/{id}/pipelines/{id}/cancel | write | pipelines | Cancel all jobs for a pipeline. |
| GET | api/v4/projects/{id}/pipelines/{id}/jobs | read | pipelines | List all jobs by pipeline. |
| PUT | api/v4/projects/{id}/pipelines/{id}/metadata | write | pipelines | Update pipeline metadata. |
| POST | api/v4/projects/{id}/pipelines/{id}/retry | write | pipelines | Retry jobs in a pipeline. |
| GET | api/v4/projects/{id}/pipelines/{id}/test_report | read | pipelines | Retrieve a test report for a pipeline. |
| GET | api/v4/projects/{id}/pipelines/{id}/test_report_summary | read | pipelines | Retrieve a test report summary for a pipeline. |
| GET | api/v4/projects/{id}/pipelines/{id}/trigger_jobs | read | pipelines | List all trigger jobs by pipeline. |
| GET | api/v4/projects/{id}/pipelines/{id}/variables | write | pipelines | List all pipeline variables. Kept out of read: the response can carry secret values. |
| GET | api/v4/projects/{id}/protected_branches | read | protected branches | List all protected branches. |
| POST | api/v4/projects/{id}/protected_branches | write | protected branches | Protect repository branches. |
| GET | api/v4/projects/{id}/protected_branches/{id} | read | protected branches | Retrieve a protected branch or wildcard protected branch. |
| PATCH | api/v4/projects/{id}/protected_branches/{id} | write | protected branches | Update a protected branch. |
| DELETE | api/v4/projects/{id}/protected_branches/{id} | write | protected branches | Unprotect repository branches. |
| GET | api/v4/projects/{id}/protected_environments | read | protected environments | List all protected environments for a project. |
| POST | api/v4/projects/{id}/protected_environments | write | protected environments | Protect an environment for a project. |
| GET | api/v4/projects/{id}/protected_environments/{id} | read | protected environments | Retrieve a protected environment for a project. |
| PUT | api/v4/projects/{id}/protected_environments/{id} | write | protected environments | Update a protected environment for a project. |
| DELETE | api/v4/projects/{id}/protected_environments/{id} | write | protected environments | Unprotect a protected environment for a project. |
| GET | api/v4/projects/{id}/protected_tags | read | protected tags | List all protected tags. |
| POST | api/v4/projects/{id}/protected_tags | write | protected tags | Protect a repository tag. |
| GET | api/v4/projects/{id}/protected_tags/{id} | read | protected tags | Retrieve a protected tag or wildcard protected tag. |
| DELETE | api/v4/projects/{id}/protected_tags/{id} | write | protected tags | Unprotect repository tags. |
| GET | api/v4/projects/{id}/push_rule | read | push rules | Retrieve the push rules of a project. |
| POST | api/v4/projects/{id}/push_rule | write | push rules | Add push rules to a project. |
| PUT | api/v4/projects/{id}/push_rule | write | push rules | Update push rules of a project. |
| DELETE | api/v4/projects/{id}/push_rule | write | push rules | Delete the push rules of a project. |
| POST | api/v4/projects/{id}/ref/{id}/trigger/pipeline | write | ci triggers | Trigger a pipeline with a token. |
| GET | api/v4/projects/{id}/registry/protection/repository/rules | read | projects | List all container repository protection rules. |
| POST | api/v4/projects/{id}/registry/protection/repository/rules | write | projects | Create a container repository protection rule. |
| PATCH | api/v4/projects/{id}/registry/protection/repository/rules/{id} | write | projects | Update a container repository protection rule. |
| DELETE | api/v4/projects/{id}/registry/protection/repository/rules/{id} | write | projects | Delete a container repository protection rule. |
| GET | api/v4/projects/{id}/registry/protection/tag/rules | read | projects | List all container registry protection tag rules. |
| POST | api/v4/projects/{id}/registry/protection/tag/rules | write | projects | Create a container registry protection tag rule. |
| PATCH | api/v4/projects/{id}/registry/protection/tag/rules/{id} | write | projects | Update a container registry protection tag rule. |
| DELETE | api/v4/projects/{id}/registry/protection/tag/rules/{id} | write | projects | Delete a container registry protection tag rule. |
| GET | api/v4/projects/{id}/registry/repositories | read | container registry | List all registry repositories for a project. |
| DELETE | api/v4/projects/{id}/registry/repositories/{id} | write | container registry | Delete registry repository. |
| GET | api/v4/projects/{id}/registry/repositories/{id}/tags | read | container registry | List all registry repository tags for a project. |
| DELETE | api/v4/projects/{id}/registry/repositories/{id}/tags | write | container registry | Delete multiple registry repository tags. |
| GET | api/v4/projects/{id}/registry/repositories/{id}/tags/{id} | read | container registry | Retrieve details of a registry repository tag. |
| DELETE | api/v4/projects/{id}/registry/repositories/{id}/tags/{id} | write | container registry | Delete a registry repository tag. |
| GET | api/v4/projects/{id}/relation-imports | read | project import | Retrieve the status of a project resource import. |
| GET | api/v4/projects/{id}/releases | read | releases | List all releases in a project. |
| POST | api/v4/projects/{id}/releases | write | releases | Create a release. |
| GET | api/v4/projects/{id}/releases/permalink/latest | read | releases | Get the latest project release. |
| GET | api/v4/projects/{id}/releases/permalink/latest/{id} | read | releases | Get the latest project release. |
| GET | api/v4/projects/{id}/releases/{id} | read | releases | Retrieve a release by tag name. |
| PUT | api/v4/projects/{id}/releases/{id} | write | releases | Update a release. |
| DELETE | api/v4/projects/{id}/releases/{id} | write | releases | Delete a release. |
| GET | api/v4/projects/{id}/releases/{id}/assets/links | read | releases | List all release links. |
| POST | api/v4/projects/{id}/releases/{id}/assets/links | write | releases | Create a release link. |
| GET | api/v4/projects/{id}/releases/{id}/assets/links/{id} | read | releases | Retrieve a release link. |
| PUT | api/v4/projects/{id}/releases/{id}/assets/links/{id} | write | releases | Update a release link. |
| DELETE | api/v4/projects/{id}/releases/{id}/assets/links/{id} | write | releases | Delete a release link. |
| GET | api/v4/projects/{id}/releases/{id}/downloads/{id} | read | releases | Download a project release asset file. |
| POST | api/v4/projects/{id}/releases/{id}/evidence | write | releases | Generate release evidence. |
| GET | api/v4/projects/{id}/remote_mirrors | read | remote mirrors | List all remote mirrors for a project. |
| POST | api/v4/projects/{id}/remote_mirrors | write | remote mirrors | Create a push mirror. |
| GET | api/v4/projects/{id}/remote_mirrors/{id} | read | remote mirrors | Retrieve a remote mirror for a project. |
| PUT | api/v4/projects/{id}/remote_mirrors/{id} | write | remote mirrors | Update a remote mirror in a project. |
| DELETE | api/v4/projects/{id}/remote_mirrors/{id} | write | remote mirrors | Delete a remote mirror from a project. |
| GET | api/v4/projects/{id}/remote_mirrors/{id}/public_key | read | remote mirrors | Retrieve a public key for a remote mirror. |
| POST | api/v4/projects/{id}/remote_mirrors/{id}/sync | write | remote mirrors | Force push mirror update. |
| GET | api/v4/projects/{id}/repository/archive | read | repositories | Retrieve file archive from a repository. |
| POST | api/v4/projects/{id}/repository/blobs/batch | write | repositories | Get contents of multiple files in a single request. |
| GET | api/v4/projects/{id}/repository/blobs/{id} | read | repositories | Retrieve a blob from a repository. |
| GET | api/v4/projects/{id}/repository/blobs/{id}/raw | read | repositories | Retrieve raw blob content. |
| GET | api/v4/projects/{id}/repository/branches | read | branches | List all repository branches. |
| POST | api/v4/projects/{id}/repository/branches | write | branches | Create a repository branch. |
| GET | api/v4/projects/{id}/repository/branches/{id} | read | branches | Retrieve a repository branch. |
| DELETE | api/v4/projects/{id}/repository/branches/{id} | write | branches | Delete a repository branch. |
| PUT | api/v4/projects/{id}/repository/branches/{id}/protect | write | branches | Protect a single branch. |
| PUT | api/v4/projects/{id}/repository/branches/{id}/unprotect | write | branches | Unprotect a single branch. |
| GET | api/v4/projects/{id}/repository/changed_paths | read | repositories | List files changed between two commits. |
| GET | api/v4/projects/{id}/repository/changelog | read | repositories | Generate changelog data. |
| POST | api/v4/projects/{id}/repository/changelog | write | repositories | Add changelog data to file. |
| GET | api/v4/projects/{id}/repository/commits | read | commits | List all repository commits. |
| POST | api/v4/projects/{id}/repository/commits | write | commits | Create a commit. |
| GET | api/v4/projects/{id}/repository/commits/{id} | read | commits | Retrieve a commit. |
| POST | api/v4/projects/{id}/repository/commits/{id}/cherry_pick | write | commits | Cherry-pick a commit. |
| GET | api/v4/projects/{id}/repository/commits/{id}/comments | read | commits | List all commit comments. |
| POST | api/v4/projects/{id}/repository/commits/{id}/comments | write | commits | Create a comment on a commit. |
| GET | api/v4/projects/{id}/repository/commits/{id}/diff | read | commits | Retrieve a commit diff. |
| GET | api/v4/projects/{id}/repository/commits/{id}/discussions | read | discussions | List all discussions for a commit. |
| POST | api/v4/projects/{id}/repository/commits/{id}/discussions | write | discussions | Create a commit discussion. |
| GET | api/v4/projects/{id}/repository/commits/{id}/discussions/{id} | read | discussions | Retrieve a discussion for a commit. |
| GET | api/v4/projects/{id}/repository/commits/{id}/discussions/{id}/notes | read | discussions | List comments in a commit discussion. |
| POST | api/v4/projects/{id}/repository/commits/{id}/discussions/{id}/notes | write | discussions | Add a comment to a commit discussion. |
| GET | api/v4/projects/{id}/repository/commits/{id}/discussions/{id}/notes/{id} | read | discussions | Retrieve a comment from a commit discussion. |
| PUT | api/v4/projects/{id}/repository/commits/{id}/discussions/{id}/notes/{id} | write | discussions | Update a comment in a commit discussion. |
| DELETE | api/v4/projects/{id}/repository/commits/{id}/discussions/{id}/notes/{id} | write | discussions | Delete a comment from a commit discussion. |
| GET | api/v4/projects/{id}/repository/commits/{id}/merge_requests | read | commits | List all merge requests associated with a commit. |
| GET | api/v4/projects/{id}/repository/commits/{id}/refs | read | commits | List all references a commit is pushed to. |
| POST | api/v4/projects/{id}/repository/commits/{id}/revert | write | commits | Revert a commit. |
| GET | api/v4/projects/{id}/repository/commits/{id}/sequence | read | commits | Retrieve a commit sequence. |
| GET | api/v4/projects/{id}/repository/commits/{id}/signature | read | commits | Retrieve a commit signature. |
| GET | api/v4/projects/{id}/repository/commits/{id}/statuses | read | commit statuses | List all commit statuses. |
| GET | api/v4/projects/{id}/repository/compare | read | repositories | Compare branches, tags, or commits. |
| GET | api/v4/projects/{id}/repository/contributors | read | repositories | Retrieve contributors metrics. |
| GET | api/v4/projects/{id}/repository/diff_stats | read | repositories | Get diff statistics between two commits. |
| GET | api/v4/projects/{id}/repository/diverging_commits | read | repositories | Retrieve diverging commit counts between two refs. |
| GET | api/v4/projects/{id}/repository/files/{id} | read | files | Retrieve a file from a repository. |
| POST | api/v4/projects/{id}/repository/files/{id} | write | files | Create a file in a repository. |
| PUT | api/v4/projects/{id}/repository/files/{id} | write | files | Update a file in a repository. |
| DELETE | api/v4/projects/{id}/repository/files/{id} | write | files | Delete a file in a repository. |
| GET | api/v4/projects/{id}/repository/files/{id}/blame | read | files | Retrieve file blame history from a repository. |
| GET | api/v4/projects/{id}/repository/files/{id}/raw | read | files | Retrieve a raw file from a repository. |
| GET | api/v4/projects/{id}/repository/health | read | repositories | Retrieve repository health statistics. |
| GET | api/v4/projects/{id}/repository/merge_base | read | repositories | Retrieve a merge base. |
| DELETE | api/v4/projects/{id}/repository/merged_branches | write | branches | Delete all merged branches. |
| PUT | api/v4/projects/{id}/repository/submodules/{id} | write | submodules | Update a submodule reference. |
| GET | api/v4/projects/{id}/repository/tags | read | tags | List all project repository tags. |
| POST | api/v4/projects/{id}/repository/tags | write | tags | Create a tag. |
| GET | api/v4/projects/{id}/repository/tags/{id} | read | tags | Retrieve a single repository tag. |
| DELETE | api/v4/projects/{id}/repository/tags/{id} | write | tags | Delete a tag. |
| GET | api/v4/projects/{id}/repository/tags/{id}/signature | read | tags | Retrieve X.509 signature of a tag. |
| GET | api/v4/projects/{id}/repository/tree | read | repositories | List all repository trees in a project. |
| POST | api/v4/projects/{id}/repository_size | write | projects | Start a task to recalculate repository size for a project. |
| GET | api/v4/projects/{id}/resource_groups | read | ci resource groups | List all resource groups. |
| GET | api/v4/projects/{id}/resource_groups/{id} | read | ci resource groups | Retrieve a resource group. |
| PUT | api/v4/projects/{id}/resource_groups/{id} | write | ci resource groups | Update a resource group. |
| GET | api/v4/projects/{id}/resource_groups/{id}/current_job | read | ci resource groups | Retrieve current job for a resource group. |
| GET | api/v4/projects/{id}/resource_groups/{id}/upcoming_jobs | read | ci resource groups | List all upcoming jobs for a resource group. |
| POST | api/v4/projects/{id}/restore | write | projects | Restore a project marked for deletion. |
| GET | api/v4/projects/{id}/runners | read | runners | List all runners for a project. |
| POST | api/v4/projects/{id}/runners | write | runners | Assign a runner to a project. |
| POST | api/v4/projects/{id}/runners/reset_registration_token | write | runners | Reset the runner registration token for a project. |
| DELETE | api/v4/projects/{id}/runners/{id} | write | runners | Unassign a runner from a project. |
| GET | api/v4/projects/{id}/secure_files | read | secure files | List all secure files for a project. |
| POST | api/v4/projects/{id}/secure_files | write | secure files | Create a secure file. |
| GET | api/v4/projects/{id}/secure_files/{id} | read | secure files | Retrieve details of a secure file. |
| DELETE | api/v4/projects/{id}/secure_files/{id} | write | secure files | Delete a secure file. |
| GET | api/v4/projects/{id}/secure_files/{id}/download | write | secure files | Download a secure file. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/security_scans/sast/{id} | write | security scans | Scan a file for vulnerabilities. |
| GET | api/v4/projects/{id}/security_settings | read | projects | List all project security settings. |
| PUT | api/v4/projects/{id}/security_settings | write | projects | Update project security settings. |
| GET | api/v4/projects/{id}/service_accounts | read | service accounts | List all project service accounts. |
| POST | api/v4/projects/{id}/service_accounts | write | service accounts | Create a project service account. |
| GET | api/v4/projects/{id}/service_accounts/{id} | read | service accounts | Get a single project service account. |
| PATCH | api/v4/projects/{id}/service_accounts/{id} | write | service accounts | Update a project service account. |
| DELETE | api/v4/projects/{id}/service_accounts/{id} | write | service accounts | Delete a project service account. |
| GET | api/v4/projects/{id}/service_accounts/{id}/personal_access_tokens | read | access tokens | List all personal access tokens for a project service account. |
| POST | api/v4/projects/{id}/service_accounts/{id}/personal_access_tokens | write | access tokens | Create a personal access token for a project service account. |
| DELETE | api/v4/projects/{id}/service_accounts/{id}/personal_access_tokens/{id} | write | access tokens | Revoke a personal access token for a project service account. |
| POST | api/v4/projects/{id}/service_accounts/{id}/personal_access_tokens/{id}/rotate | write | access tokens | Rotate a personal access token for a project service account. |
| GET | api/v4/projects/{id}/services | write | integrations | List all active integrations. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/services/apple-app-store | write | integrations | Create or update the Apple App Store integration. |
| PUT | api/v4/projects/{id}/services/asana | write | integrations | Create or update the Asana integration. |
| PUT | api/v4/projects/{id}/services/assembla | write | integrations | Create or update the Assembla integration. |
| PUT | api/v4/projects/{id}/services/bamboo | write | integrations | Create or update the Bamboo integration. |
| PUT | api/v4/projects/{id}/services/bugzilla | write | integrations | Create or update the Bugzilla integration. |
| PUT | api/v4/projects/{id}/services/buildkite | write | integrations | Create or update the Buildkite integration. |
| PUT | api/v4/projects/{id}/services/campfire | write | integrations | Create or update the Campfire integration. |
| PUT | api/v4/projects/{id}/services/clickup | write | integrations | Create or update the Clickup integration. |
| PUT | api/v4/projects/{id}/services/confluence | write | integrations | Create or update the Confluence integration. |
| PUT | api/v4/projects/{id}/services/custom-issue-tracker | write | integrations | Create or update the Custom Issue Tracker integration. |
| PUT | api/v4/projects/{id}/services/datadog | write | integrations | Create or update the Datadog integration. |
| PUT | api/v4/projects/{id}/services/diffblue-cover | write | integrations | Create or update the Diffblue Cover integration. |
| PUT | api/v4/projects/{id}/services/discord | write | integrations | Create or update the Discord integration. |
| PUT | api/v4/projects/{id}/services/drone-ci | write | integrations | Create or update the Drone Ci integration. |
| PUT | api/v4/projects/{id}/services/emails-on-push | write | integrations | Create or update the Emails On Push integration. |
| PUT | api/v4/projects/{id}/services/ewm | write | integrations | Create or update the Ewm integration. |
| PUT | api/v4/projects/{id}/services/external-wiki | write | integrations | Create or update the External Wiki integration. |
| PUT | api/v4/projects/{id}/services/git-guardian | write | integrations | Create or update the Git Guardian integration. |
| PUT | api/v4/projects/{id}/services/github | write | integrations | Create or update the Github integration. |
| PUT | api/v4/projects/{id}/services/gitlab-slack-application | write | integrations | Create or update the Gitlab Slack Application integration. |
| PUT | api/v4/projects/{id}/services/google-cloud-platform-artifact-registry | write | integrations | Create or update the Google Cloud Platform Artifact Registry integration. |
| PUT | api/v4/projects/{id}/services/google-cloud-platform-workload-identity-federation | write | integrations | Create or update the Google Cloud Platform Workload Identity Federation integration. |
| PUT | api/v4/projects/{id}/services/google-play | write | integrations | Create or update the Google Play integration. |
| PUT | api/v4/projects/{id}/services/hangouts-chat | write | integrations | Create or update the Hangouts Chat integration. |
| PUT | api/v4/projects/{id}/services/harbor | write | integrations | Create or update the Harbor integration. |
| PUT | api/v4/projects/{id}/services/irker | write | integrations | Create or update the Irker integration. |
| PUT | api/v4/projects/{id}/services/jenkins | write | integrations | Create or update the Jenkins integration. |
| PUT | api/v4/projects/{id}/services/jira | write | integrations | Create or update the Jira integration. |
| PUT | api/v4/projects/{id}/services/jira-cloud-app | write | integrations | Create or update the Jira Cloud App integration. |
| PUT | api/v4/projects/{id}/services/linear | write | integrations | Create or update the Linear integration. |
| PUT | api/v4/projects/{id}/services/matrix | write | integrations | Create or update the Matrix integration. |
| PUT | api/v4/projects/{id}/services/mattermost | write | integrations | Create or update the Mattermost integration. |
| PUT | api/v4/projects/{id}/services/mattermost-slash-commands | write | integrations | Create or update the Mattermost Slash Commands integration. |
| POST | api/v4/projects/{id}/services/mattermost_slash_commands/trigger | write | integrations | Trigger a slash command for mattermost-slash-commands. |
| PUT | api/v4/projects/{id}/services/microsoft-teams | write | integrations | Create or update the Microsoft Teams integration. |
| PUT | api/v4/projects/{id}/services/mock-ci | write | integrations | Create or update the Mock Ci integration. |
| PUT | api/v4/projects/{id}/services/mock-monitoring | write | integrations | Create or update the Mock Monitoring integration. |
| PUT | api/v4/projects/{id}/services/packagist | write | integrations | Create or update the Packagist integration. |
| PUT | api/v4/projects/{id}/services/phorge | write | integrations | Create or update the Phorge integration. |
| PUT | api/v4/projects/{id}/services/pipelines-email | write | integrations | Create or update the Pipelines Email integration. |
| PUT | api/v4/projects/{id}/services/pivotaltracker | write | integrations | Create or update the Pivotaltracker integration. |
| PUT | api/v4/projects/{id}/services/pumble | write | integrations | Create or update the Pumble integration. |
| PUT | api/v4/projects/{id}/services/pushover | write | integrations | Create or update the Pushover integration. |
| PUT | api/v4/projects/{id}/services/redmine | write | integrations | Create or update the Redmine integration. |
| PUT | api/v4/projects/{id}/services/slack | write | integrations | Create or update the Slack integration. |
| PUT | api/v4/projects/{id}/services/squash-tm | write | integrations | Create or update the Squash Tm integration. |
| PUT | api/v4/projects/{id}/services/teamcity | write | integrations | Create or update the Teamcity integration. |
| PUT | api/v4/projects/{id}/services/telegram | write | integrations | Create or update the Telegram integration. |
| PUT | api/v4/projects/{id}/services/unify-circuit | write | integrations | Create or update the Unify Circuit integration. |
| PUT | api/v4/projects/{id}/services/webex-teams | write | integrations | Create or update the Webex Teams integration. |
| PUT | api/v4/projects/{id}/services/workday | write | integrations | Create or update the Workday integration. |
| PUT | api/v4/projects/{id}/services/youtrack | write | integrations | Create or update the Youtrack integration. |
| PUT | api/v4/projects/{id}/services/zentao | write | integrations | Create or update the Zentao integration. |
| GET | api/v4/projects/{id}/services/{id} | write | integrations | Retrieve integration settings. Kept out of read: the response can carry secret values. |
| DELETE | api/v4/projects/{id}/services/{id} | write | integrations | Disable an integration. |
| POST | api/v4/projects/{id}/share | write | projects | Share a project with a group. |
| DELETE | api/v4/projects/{id}/share/{id} | write | projects | Delete a shared project link in a group. |
| GET | api/v4/projects/{id}/share_locations | read | projects | List all groups available to invite to a project. |
| GET | api/v4/projects/{id}/snapshot | read | project snapshots | Download snapshot of a Git repository. |
| GET | api/v4/projects/{id}/snippets | read | snippets | List all snippets for a project. |
| POST | api/v4/projects/{id}/snippets | write | snippets | Create a project snippet. |
| GET | api/v4/projects/{id}/snippets/{id} | read | snippets | Retrieve a project snippet. |
| PUT | api/v4/projects/{id}/snippets/{id} | write | snippets | Update a project snippet. |
| DELETE | api/v4/projects/{id}/snippets/{id} | write | snippets | Delete a project snippet. |
| GET | api/v4/projects/{id}/snippets/{id}/award_emoji | read | award emoji | List all emoji reactions for a snippet. |
| POST | api/v4/projects/{id}/snippets/{id}/award_emoji | write | award emoji | Add an emoji reaction to a snippet. |
| GET | api/v4/projects/{id}/snippets/{id}/award_emoji/{id} | read | award emoji | Retrieve an emoji reaction from a snippet. |
| DELETE | api/v4/projects/{id}/snippets/{id}/award_emoji/{id} | write | award emoji | Delete an emoji reaction from a snippet. |
| GET | api/v4/projects/{id}/snippets/{id}/discussions | read | discussions | List all discussions for a snippet. |
| POST | api/v4/projects/{id}/snippets/{id}/discussions | write | discussions | Create a snippet discussion. |
| GET | api/v4/projects/{id}/snippets/{id}/discussions/{id} | read | discussions | Retrieve a discussion for a snippet. |
| GET | api/v4/projects/{id}/snippets/{id}/discussions/{id}/notes | read | discussions | List comments in a snippet discussion. |
| POST | api/v4/projects/{id}/snippets/{id}/discussions/{id}/notes | write | discussions | Add a comment to a snippet discussion. |
| GET | api/v4/projects/{id}/snippets/{id}/discussions/{id}/notes/{id} | read | discussions | Retrieve a comment from a snippet discussion. |
| PUT | api/v4/projects/{id}/snippets/{id}/discussions/{id}/notes/{id} | write | discussions | Update a comment in a snippet discussion. |
| DELETE | api/v4/projects/{id}/snippets/{id}/discussions/{id}/notes/{id} | write | discussions | Delete a comment from a snippet discussion. |
| GET | api/v4/projects/{id}/snippets/{id}/files/{id}/{id}/raw | read | snippets | Retrieve snippet repository file content. |
| GET | api/v4/projects/{id}/snippets/{id}/notes | read | notes | List all snippet notes. |
| POST | api/v4/projects/{id}/snippets/{id}/notes | write | notes | Create a snippet note. |
| GET | api/v4/projects/{id}/snippets/{id}/notes/{id} | read | notes | Retrieve a snippet note. |
| PUT | api/v4/projects/{id}/snippets/{id}/notes/{id} | write | notes | Update a snippet note. |
| DELETE | api/v4/projects/{id}/snippets/{id}/notes/{id} | write | notes | Delete a snippet note. |
| GET | api/v4/projects/{id}/snippets/{id}/notes/{id}/award_emoji | read | award emoji | List all emoji reactions for a snippet comment. |
| POST | api/v4/projects/{id}/snippets/{id}/notes/{id}/award_emoji | write | award emoji | Add an emoji reaction to a snippet comment. |
| GET | api/v4/projects/{id}/snippets/{id}/notes/{id}/award_emoji/{id} | read | award emoji | Retrieve an emoji reaction from a snippet comment. |
| DELETE | api/v4/projects/{id}/snippets/{id}/notes/{id}/award_emoji/{id} | write | award emoji | Delete an emoji reaction from a snippet comment. |
| GET | api/v4/projects/{id}/snippets/{id}/raw | read | snippets | Retrieve a raw project snippet. |
| GET | api/v4/projects/{id}/snippets/{id}/user_agent_detail | read | snippets | Retrieve user agent details for a project snippet. |
| POST | api/v4/projects/{id}/star | write | projects | Star a project. |
| GET | api/v4/projects/{id}/starrers | read | projects | List all users who starred a project. |
| GET | api/v4/projects/{id}/statistics | read | projects | Retrieve the statistics of the last 30 days. |
| POST | api/v4/projects/{id}/statuses/{id} | write | commit statuses | Create or update a commit pipeline status. |
| GET | api/v4/projects/{id}/storage | read | projects | Retrieve the path to repository storage. |
| GET | api/v4/projects/{id}/templates/{id} | read | project templates | List all templates of a particular type. |
| GET | api/v4/projects/{id}/templates/{id}/{id} | read | project templates | Retrieve a template of a particular type. |
| GET | api/v4/projects/{id}/terraform/state/{id} | write | terraform | Retrieve a Terraform state. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/terraform/state/{id} | write | terraform | Create or update a Terraform state. |
| DELETE | api/v4/projects/{id}/terraform/state/{id} | write | terraform | Delete a Terraform state. |
| POST | api/v4/projects/{id}/terraform/state/{id}/authorize | write | terraform | Authorize Terraform state upload. |
| POST | api/v4/projects/{id}/terraform/state/{id}/lock | write | terraform | Lock a Terraform state. |
| DELETE | api/v4/projects/{id}/terraform/state/{id}/lock | write | terraform | Unlock a Terraform state. |
| GET | api/v4/projects/{id}/terraform/state/{id}/versions/{id} | write | terraform | Retrieve a Terraform state version. Kept out of read: the response can carry secret values. |
| DELETE | api/v4/projects/{id}/terraform/state/{id}/versions/{id} | write | terraform | Delete a Terraform state version. |
| GET | api/v4/projects/{id}/terraform/state_protection_rules | read | projects | List all Terraform state protection rules for a project. |
| POST | api/v4/projects/{id}/terraform/state_protection_rules | write | projects | Create a Terraform state protection rule for a project. |
| PATCH | api/v4/projects/{id}/terraform/state_protection_rules/{id} | write | projects | Update a Terraform state protection rule for a project. |
| DELETE | api/v4/projects/{id}/terraform/state_protection_rules/{id} | write | projects | Delete a Terraform state protection rule. |
| PUT | api/v4/projects/{id}/transfer | write | projects | Transfer a project to another namespace. |
| GET | api/v4/projects/{id}/transfer_locations | read | projects | List all transferable namespaces for a project. |
| POST | api/v4/projects/{id}/trigger/pipeline | write | ci triggers | Trigger a pipeline with a token. |
| GET | api/v4/projects/{id}/triggers | write | ci triggers | List all project trigger tokens. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/triggers | write | ci triggers | Create a trigger token. |
| GET | api/v4/projects/{id}/triggers/{id} | write | ci triggers | Retrieve trigger token details. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/triggers/{id} | write | ci triggers | Update a pipeline trigger token. |
| DELETE | api/v4/projects/{id}/triggers/{id} | write | ci triggers | Delete a pipeline trigger token. |
| POST | api/v4/projects/{id}/unarchive | write | projects | Unarchive a project. |
| POST | api/v4/projects/{id}/unstar | write | projects | Unstar a project. |
| GET | api/v4/projects/{id}/uploads | read | projects | List all uploads. |
| POST | api/v4/projects/{id}/uploads | write | projects | Create an upload. |
| POST | api/v4/projects/{id}/uploads/authorize | write | projects | Workhorse authorize the file upload. |
| GET | api/v4/projects/{id}/uploads/{id} | read | projects | Download an uploaded file by ID. |
| DELETE | api/v4/projects/{id}/uploads/{id} | write | projects | Delete an uploaded file by ID. |
| GET | api/v4/projects/{id}/uploads/{id}/{id} | read | projects | Download an uploaded file by secret and filename. |
| DELETE | api/v4/projects/{id}/uploads/{id}/{id} | write | projects | Delete an uploaded file by secret and filename. |
| GET | api/v4/projects/{id}/users | read | projects | List all members of a project. |
| GET | api/v4/projects/{id}/variables | write | ci variables | List all project variables. Kept out of read: the response can carry secret values. |
| POST | api/v4/projects/{id}/variables | write | ci variables | Create a variable. |
| GET | api/v4/projects/{id}/variables/{id} | write | ci variables | Retrieve a single variable. Kept out of read: the response can carry secret values. |
| PUT | api/v4/projects/{id}/variables/{id} | write | ci variables | Update a variable. |
| DELETE | api/v4/projects/{id}/variables/{id} | write | ci variables | Delete a variable. |
| GET | api/v4/projects/{id}/vulnerabilities | read | vulnerabilities | List all project vulnerabilities. |
| POST | api/v4/projects/{id}/vulnerabilities | write | vulnerabilities | Create a new vulnerability. |
| GET | api/v4/projects/{id}/vulnerabilities/{id}/notes | read | notes | List all vulnerability notes. |
| POST | api/v4/projects/{id}/vulnerabilities/{id}/notes | write | notes | Create a vulnerability note. |
| GET | api/v4/projects/{id}/vulnerabilities/{id}/notes/{id} | read | notes | Retrieve a vulnerability note. |
| PUT | api/v4/projects/{id}/vulnerabilities/{id}/notes/{id} | write | notes | Update a vulnerability note. |
| DELETE | api/v4/projects/{id}/vulnerabilities/{id}/notes/{id} | write | notes | Delete a vulnerability note. |
| GET | api/v4/projects/{id}/vulnerability_findings | read | vulnerabilities | List all project vulnerability findings. |
| GET | api/v4/projects/{id}/wiki_pages/{id}/notes | read | notes | List all wiki page meta notes. |
| POST | api/v4/projects/{id}/wiki_pages/{id}/notes | write | notes | Create a wiki page meta note. |
| GET | api/v4/projects/{id}/wiki_pages/{id}/notes/{id} | read | notes | Retrieve a wiki page meta note. |
| PUT | api/v4/projects/{id}/wiki_pages/{id}/notes/{id} | write | notes | Update a wiki page meta note. |
| DELETE | api/v4/projects/{id}/wiki_pages/{id}/notes/{id} | write | notes | Delete a wiki page meta note. |
| GET | api/v4/projects/{id}/wikis | read | wikis | List all wiki pages for a project. |
| POST | api/v4/projects/{id}/wikis | write | wikis | Create a wiki page for a project. |
| POST | api/v4/projects/{id}/wikis/attachments | write | wikis | Upload an attachment to a project wiki. |
| GET | api/v4/projects/{id}/wikis/{id} | read | wikis | Retrieve a wiki page for a project. |
| PUT | api/v4/projects/{id}/wikis/{id} | write | wikis | Update a wiki page for a project. |
| DELETE | api/v4/projects/{id}/wikis/{id} | write | wikis | Delete a wiki page for a project. |
| GET | api/v4/registry/repositories/{id} | read | container registry | Retrieve details of a container registry repository. |
| GET | api/v4/runners | read | runners | List all available runners. |
| POST | api/v4/runners | write | ci runners | Create a runner. |
| DELETE | api/v4/runners | write | ci runners | Delete a registered runner. |
| GET | api/v4/runners/all | read | runners | List all runners. |
| DELETE | api/v4/runners/managers | write | ci runners | Delete a registered runner manager. |
| POST | api/v4/runners/reset_registration_token | write | runners | Reset the runner registration token for the instance. |
| GET | api/v4/runners/router/discovery | read | ci runners | Discover Job Router information. |
| GET | api/v4/runners/{id} | read | runners | Retrieve details on a runner. |
| PUT | api/v4/runners/{id} | write | runners | Update a runner. |
| DELETE | api/v4/runners/{id} | write | runners | Delete a runner. |
| GET | api/v4/runners/{id}/jobs | read | runners | List all jobs processed by a runner. |
| GET | api/v4/runners/{id}/managers | read | runners | List all managers for a runner. |
| GET | api/v4/runners/{id}/projects | read | runners | Get projects associated with a runner. |
| POST | api/v4/runners/{id}/reset_authentication_token | write | runners | Reset an authentication token for a runner. |
| GET | api/v4/search | read | search | Search an instance. |
| POST | api/v4/security/groups/{id}/vulnerability_exports | write | vulnerabilities | Create a group-level vulnerability export. |
| POST | api/v4/security/projects/{id}/vulnerability_archive_exports | write | vulnerabilities | Create an export for archived vulnerabilities. |
| POST | api/v4/security/projects/{id}/vulnerability_exports | write | vulnerabilities | Create a project-level vulnerability export. |
| GET | api/v4/security/vulnerability_archive_exports/{id} | read | vulnerabilities | Retrieve a vulnerability archive export. |
| GET | api/v4/security/vulnerability_archive_exports/{id}/download | read | vulnerabilities | Download a vulnerability archive export. |
| POST | api/v4/security/vulnerability_exports | write | vulnerabilities | Create an instance-level vulnerability export. |
| GET | api/v4/security/vulnerability_exports/{id} | read | vulnerabilities | Retrieve a vulnerability export. |
| GET | api/v4/security/vulnerability_exports/{id}/download | read | vulnerabilities | Download a vulnerability export. |
| GET | api/v4/service_accounts | read | service accounts | List all instance service accounts. |
| POST | api/v4/service_accounts | write | service accounts | Create an instance service account. |
| PATCH | api/v4/service_accounts/{id} | write | service accounts | Update an instance service account. |
| POST | api/v4/slack/trigger | write | integrations | Trigger a global slack command. |
| GET | api/v4/snippets | read | snippets | List all snippets for current user. |
| POST | api/v4/snippets | write | snippets | Create a snippet. |
| GET | api/v4/snippets/all | read | snippets | List all snippets. |
| GET | api/v4/snippets/public | read | snippets | List all public snippets. |
| GET | api/v4/snippets/{id} | read | snippets | Retrieve a snippet. |
| PUT | api/v4/snippets/{id} | write | snippets | Update snippet. |
| DELETE | api/v4/snippets/{id} | write | snippets | Delete snippet. |
| GET | api/v4/snippets/{id}/files/{id}/{id}/raw | read | snippets | Retrieve snippet file content. |
| GET | api/v4/snippets/{id}/raw | read | snippets | Retrieve a raw snippet. |
| GET | api/v4/snippets/{id}/user_agent_detail | read | snippets | Retrieve user agent details for a snippet. |
| PUT | api/v4/suggestions/batch_apply | write | suggestions | Apply multiple suggestions to a merge request. |
| PUT | api/v4/suggestions/{id}/apply | write | suggestions | Apply a suggestion to a merge request. |
| GET | api/v4/templates/dockerfiles | read | templates | List all Dockerfile templates. |
| GET | api/v4/templates/dockerfiles/{id} | read | templates | Retrieve a Dockerfile template. |
| GET | api/v4/templates/gitignores | read | templates | List all .gitignore templates. |
| GET | api/v4/templates/gitignores/{id} | read | templates | Retrieve a .gitignore template. |
| GET | api/v4/templates/gitlab_ci_ymls | read | templates | List all GitLab CI/CD YAML templates. |
| GET | api/v4/templates/gitlab_ci_ymls/{id} | read | templates | Retrieve a GitLab CI/CD YAML template. |
| GET | api/v4/templates/licenses | read | templates | List all license templates. |
| GET | api/v4/templates/licenses/{id} | read | templates | Retrieve a license template. |
| GET | api/v4/todos | read | to-dos | List all to-do items. |
| POST | api/v4/todos/mark_as_done | write | to-dos | Mark all to-do items as done. |
| POST | api/v4/todos/{id}/mark_as_done | write | to-dos | Mark a to-do item as done. |
| GET | api/v4/topics | read | project topics | List all topics. |
| POST | api/v4/topics | write | project topics | Create a project topic. |
| POST | api/v4/topics/merge | write | project topics | Merge topics. |
| GET | api/v4/topics/{id} | read | project topics | Retrieve a topic. |
| PUT | api/v4/topics/{id} | write | project topics | Update a project topic. |
| DELETE | api/v4/topics/{id} | write | project topics | Delete a project topic. |
| GET | api/v4/user | read | users | Retrieve current user details. |
| GET | api/v4/user/activities | read | users | List all activity for a user. |
| PUT | api/v4/user/avatar | write | avatars | Upload an avatar. |
| GET | api/v4/user/emails | read | users | List all email addresses for a user. |
| POST | api/v4/user/emails | write | users | Add an email address. |
| GET | api/v4/user/emails/{id} | read | users | Retrieve details on an email address. |
| DELETE | api/v4/user/emails/{id} | write | users | Delete an email address. |
| GET | api/v4/user/gpg_keys | read | keys | List all GPG keys. |
| POST | api/v4/user/gpg_keys | write | keys | Add a GPG key. |
| GET | api/v4/user/gpg_keys/{id} | read | keys | Retrieve a GPG key. |
| DELETE | api/v4/user/gpg_keys/{id} | write | keys | Delete a GPG key. |
| POST | api/v4/user/gpg_keys/{id}/revoke | write | keys | Revoke a GPG key. |
| GET | api/v4/user/keys | read | keys | List all SSH keys. |
| POST | api/v4/user/keys | write | keys | Add an SSH key. |
| GET | api/v4/user/keys/{id} | read | keys | Retrieve an SSH key. |
| DELETE | api/v4/user/keys/{id} | write | keys | Delete an SSH key. |
| POST | api/v4/user/personal_access_tokens | write | access tokens | Create a personal access token. |
| GET | api/v4/user/preferences | read | users | Retrieve your user preferences. |
| PUT | api/v4/user/preferences | write | users | Update your user preferences. |
| POST | api/v4/user/runners | write | users | Create a runner owned by currently authenticated user. |
| GET | api/v4/user/status | read | users | Retrieve your user status. |
| PUT | api/v4/user/status | write | users | Set a user status. |
| PATCH | api/v4/user/status | write | users | Update a user status. |
| GET | api/v4/user/support_pin | read | users | Retrieve Support PIN. |
| POST | api/v4/user/support_pin | write | users | Create a Support PIN. |
| PUT | api/v4/user/{id}/credit_card_validation | write | users | Update a user's credit_card_validation. |
| GET | api/v4/user_counts | read | users | Return the user specific counts. |
| GET | api/v4/users | read | users | List all users. |
| POST | api/v4/users | write | users | Create a user. |
| GET | api/v4/users/{id} | read | users | Retrieve a user. |
| PUT | api/v4/users/{id} | write | users | Update a user. |
| DELETE | api/v4/users/{id} | write | users | Delete a user. |
| POST | api/v4/users/{id}/activate | write | users | Reactivate a user. |
| POST | api/v4/users/{id}/approve | write | users | Approve access to a user. |
| GET | api/v4/users/{id}/associations_count | read | users | Retrieve association counts for a user. |
| POST | api/v4/users/{id}/ban | write | users | Ban a user. |
| POST | api/v4/users/{id}/block | write | users | Block access to a user. |
| GET | api/v4/users/{id}/contributed_projects | read | projects | List all projects contributions for a user. |
| POST | api/v4/users/{id}/deactivate | write | users | Deactivate a user. |
| PATCH | api/v4/users/{id}/disable_two_factor | write | users | Disable two-factor authentication for a user. |
| GET | api/v4/users/{id}/emails | read | users | List all email addresses for a user. |
| POST | api/v4/users/{id}/emails | write | users | Add an email address for a user. |
| DELETE | api/v4/users/{id}/emails/{id} | write | users | Delete an email address for a user. |
| GET | api/v4/users/{id}/events | read | events | Retrieve contribution events for a user. |
| POST | api/v4/users/{id}/follow | write | users | Follow a user. |
| GET | api/v4/users/{id}/followers | read | users | List all accounts that follow a user. |
| GET | api/v4/users/{id}/following | read | users | List all accounts followed by a user. |
| GET | api/v4/users/{id}/gpg_keys | read | keys | List all GPG keys for a user. |
| POST | api/v4/users/{id}/gpg_keys | write | keys | Add a GPG key for a user. |
| GET | api/v4/users/{id}/gpg_keys/{id} | read | keys | Retrieve a GPG key for a user. |
| DELETE | api/v4/users/{id}/gpg_keys/{id} | write | keys | Delete a GPG key for a user. |
| POST | api/v4/users/{id}/gpg_keys/{id}/revoke | write | keys | Revoke a GPG key for a user. |
| DELETE | api/v4/users/{id}/identities/{id} | write | users | Delete authentication identity from a user. |
| GET | api/v4/users/{id}/impersonation_tokens | read | access tokens | List all impersonation tokens for a user. |
| POST | api/v4/users/{id}/impersonation_tokens | write | access tokens | Create an impersonation token. |
| GET | api/v4/users/{id}/impersonation_tokens/{id} | read | access tokens | Retrieve an impersonation token for a user. |
| DELETE | api/v4/users/{id}/impersonation_tokens/{id} | write | access tokens | Revoke an impersonation token. |
| GET | api/v4/users/{id}/keys | read | keys | List all SSH keys for a user. |
| POST | api/v4/users/{id}/keys | write | keys | Add an SSH key for a user. |
| GET | api/v4/users/{id}/keys/{id} | read | keys | Retrieve an SSH key for a user. |
| DELETE | api/v4/users/{id}/keys/{id} | write | keys | Delete an SSH key for a user. |
| GET | api/v4/users/{id}/memberships | read | users | List all project and group memberships for a user. |
| POST | api/v4/users/{id}/personal_access_tokens | write | access tokens | Create a personal access token for a user. |
| DELETE | api/v4/users/{id}/phone_number | write | users | Delete the phone number of a user. |
| GET | api/v4/users/{id}/project_deploy_keys | read | deploy resources | List all project deploy keys for a user. |
| GET | api/v4/users/{id}/projects | read | projects | List all personal projects for a user. |
| POST | api/v4/users/{id}/reject | write | users | Reject access to a user. |
| GET | api/v4/users/{id}/starred_projects | read | projects | List all projects starred by a user. |
| GET | api/v4/users/{id}/status | read | users | Retrieve the status of a user. |
| GET | api/v4/users/{id}/support_pin | read | users | Retrieve a Support PIN for a user. |
| POST | api/v4/users/{id}/support_pin/revoke | write | users | Revoke a Support PIN for a user. |
| POST | api/v4/users/{id}/unban | write | users | Unban a user. |
| POST | api/v4/users/{id}/unblock | write | users | Unblock access to a user. |
| POST | api/v4/users/{id}/unfollow | write | users | Unfollow a user. |
| GET | api/v4/version | read | metadata | Retrieves version information for the GitLab instance. |
| GET | api/v4/vulnerabilities/{id} | read | vulnerabilities | Retrieve a vulnerability. |
| POST | api/v4/vulnerabilities/{id}/confirm | write | vulnerabilities | Confirm a vulnerability. |
| POST | api/v4/vulnerabilities/{id}/dismiss | write | vulnerabilities | Dismiss a vulnerability. |
| POST | api/v4/vulnerabilities/{id}/flags/ai_detection | write | vulnerabilities | Update AI False Positive Detection results. |
| GET | api/v4/vulnerabilities/{id}/issue_links | read | vulnerabilities | Get related issues for a vulnerability. |
| POST | api/v4/vulnerabilities/{id}/issue_links | write | vulnerabilities | Relate an issue to a vulnerability. |
| DELETE | api/v4/vulnerabilities/{id}/issue_links/{id} | write | vulnerabilities | Delete a link between an issue and a vulnerability. |
| POST | api/v4/vulnerabilities/{id}/resolve | write | vulnerabilities | Resolve a vulnerability. |
| POST | api/v4/vulnerabilities/{id}/revert | write | vulnerabilities | Revert a vulnerability to detected state. |
| GET | api/v4/web_commits/public_key | read | web commits | Retrieve the public signing key. |
