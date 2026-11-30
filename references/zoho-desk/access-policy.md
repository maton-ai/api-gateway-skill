# Zoho Desk access policy

An access policy limits which endpoints Zoho Desk connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/zoho-desk#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Zoho Desk: its 321 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create zoho-desk --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v1/accountsDeduplication/defaultFieldName"},
    {"method": "GET", "path": "api/v1/groupAccountDuplicateValues"},
    {"method": "GET", "path": "api/v1/groupAccounts"},
    {"method": "GET", "path": "api/v1/accounts/{id}/followers"},
    {"method": "GET", "path": "api/v1/accounts/{id}/timeEntry"},
    {"method": "GET", "path": "api/v1/accounts/{id}/timeEntrySummation"},
    {"method": "GET", "path": "api/v1/accounts"},
    {"method": "GET", "path": "api/v1/accounts/count"},
    {"method": "GET", "path": "api/v1/accounts/{id}"},
    {"method": "GET", "path": "api/v1/accounts/{id}/contacts"},
    {"method": "GET", "path": "api/v1/accounts/{id}/contracts"},
    {"method": "GET", "path": "api/v1/accounts/{id}/history"},
    {"method": "GET", "path": "api/v1/accounts/{id}/products"},
    {"method": "GET", "path": "api/v1/accounts/{id}/tickets"},
    {"method": "GET", "path": "api/v1/contracts/count"},
    {"method": "GET", "path": "api/v1/accounts/{id}/attachments"},
    {"method": "GET", "path": "api/v1/accounts/{id}/comments"},
    {"method": "GET", "path": "api/v1/accounts/{id}/comments/{id}"},
    {"method": "GET", "path": "api/v1/allActiveTimers"},
    {"method": "GET", "path": "api/v1/myActiveTimers"},
    {"method": "GET", "path": "api/v1/tasks/{id}/activeTimer"},
    {"method": "GET", "path": "api/v1/tickets/{id}/activeTimer"},
    {"method": "GET", "path": "api/v1/tickets/{id}/activities"},
    {"method": "GET", "path": "api/v1/actors"},
    {"method": "GET", "path": "api/v1/actors/{id}"},
    {"method": "GET", "path": "api/v1/agentAvailability"},
    {"method": "GET", "path": "api/v1/agentAvailabilityConfig"},
    {"method": "GET", "path": "api/v1/offlineAgents"},
    {"method": "GET", "path": "api/v1/onlineAgents"},
    {"method": "GET", "path": "api/v1/agentChannelPreferences"},
    {"method": "GET", "path": "api/v1/myChannelPreferences"},
    {"method": "GET", "path": "api/v1/agents"},
    {"method": "GET", "path": "api/v1/agents/allCounts"},
    {"method": "GET", "path": "api/v1/agents/count"},
    {"method": "GET", "path": "api/v1/agents/email/{id}"},
    {"method": "GET", "path": "api/v1/agents/zuid/{id}"},
    {"method": "GET", "path": "api/v1/agents/{id}"},
    {"method": "GET", "path": "api/v1/agents/{id}/photo"},
    {"method": "GET", "path": "api/v1/agentsByIds"},
    {"method": "GET", "path": "api/v1/deletedAgents"},
    {"method": "GET", "path": "api/v1/myEntityPreferences"},
    {"method": "GET", "path": "api/v1/myPreferences"},
    {"method": "GET", "path": "api/v1/myinfo"},
    {"method": "GET", "path": "api/v1/articleFeedbacks"},
    {"method": "GET", "path": "api/v1/articleFeedbacks/{id}"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/feedbacks"},
    {"method": "GET", "path": "api/v1/displayPreferences"},
    {"method": "GET", "path": "api/v1/articleDashboard/counts"},
    {"method": "GET", "path": "api/v1/articleDashboard/reports"},
    {"method": "GET", "path": "api/v1/articleDashboard/statistics"},
    {"method": "GET", "path": "api/v1/articleInsights/interactedUsers"},
    {"method": "GET", "path": "api/v1/articleTags"},
    {"method": "GET", "path": "api/v1/articleTranslations"},
    {"method": "GET", "path": "api/v1/articleTranslations/count"},
    {"method": "GET", "path": "api/v1/articleTranslations/search"},
    {"method": "GET", "path": "api/v1/articleTranslations/searchByTag"},
    {"method": "GET", "path": "api/v1/articleTranslations/{id}"},
    {"method": "GET", "path": "api/v1/articles"},
    {"method": "GET", "path": "api/v1/articles/articleByPermalink"},
    {"method": "POST", "path": "api/v1/articles/checkPermalinkAvailability"},
    {"method": "GET", "path": "api/v1/articles/count"},
    {"method": "GET", "path": "api/v1/articles/interactedUsers"},
    {"method": "POST", "path": "api/v1/articles/preview"},
    {"method": "GET", "path": "api/v1/articles/searchKeywords"},
    {"method": "GET", "path": "api/v1/articles/trends"},
    {"method": "GET", "path": "api/v1/articles/{id}"},
    {"method": "GET", "path": "api/v1/articles/{id}/history"},
    {"method": "GET", "path": "api/v1/articles/{id}/insights"},
    {"method": "GET", "path": "api/v1/articles/{id}/interactedUsers"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/answer"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/attachments"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/attachments/{id}/content"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/externalImages"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/history"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/insights"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/interactedUsers"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/interactedUsers/count"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/permalinks"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/usedTickets"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/versionDiff"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/versions"},
    {"method": "GET", "path": "api/v1/articles/{id}/trends"},
    {"method": "GET", "path": "api/v1/kbCategory/{id}/articles"},
    {"method": "GET", "path": "api/v1/kbCategory/{id}/repositionArticles"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/comments"},
    {"method": "GET", "path": "api/v1/articles/{id}/translations/{id}/comments/{id}"},
    {"method": "GET", "path": "api/v1/kbComments/moderatedComments"},
    {"method": "GET", "path": "api/v1/kbComments/moderatedComments/count"},
    {"method": "GET", "path": "api/v1/automationFeatureCount"},
    {"method": "GET", "path": "api/v1/availableBadgeIcons"},
    {"method": "GET", "path": "api/v1/tickets/{id}/blueprint"},
    {"method": "GET", "path": "api/v1/tickets/{id}/transitions/{id}/attachments/{id}/content"},
    {"method": "GET", "path": "api/v1/tickets/{id}/transitions/{id}/form"},
    {"method": "POST", "path": "api/v1/tickets/{id}/transitions/{id}/validateFieldUpdates"},
    {"method": "GET", "path": "api/v1/bug/{id}/tickets"},
    {"method": "GET", "path": "api/v1/calls"},
    {"method": "GET", "path": "api/v1/calls/{id}"},
    {"method": "GET", "path": "api/v1/tickets/{id}/calls"},
    {"method": "GET", "path": "api/v1/calls/{id}/attachments"},
    {"method": "GET", "path": "api/v1/calls/{id}/comments"},
    {"method": "GET", "path": "api/v1/calls/{id}/comments/{id}"},
    {"method": "GET", "path": "api/v1/contactsDeduplication/defaultFieldName"},
    {"method": "GET", "path": "api/v1/groupContactDuplicateValues"},
    {"method": "GET", "path": "api/v1/groupContacts"},
    {"method": "GET", "path": "api/v1/contacts/{id}/followers"},
    {"method": "GET", "path": "api/v1/contacts/{id}/timeEntry"},
    {"method": "GET", "path": "api/v1/contacts/{id}/timeEntrySummation"},
    {"method": "GET", "path": "api/v1/contacts"},
    {"method": "GET", "path": "api/v1/contacts/contactsByIds"},
    {"method": "GET", "path": "api/v1/contacts/count"},
    {"method": "GET", "path": "api/v1/contacts/{id}"},
    {"method": "GET", "path": "api/v1/contacts/{id}/accounts"},
    {"method": "GET", "path": "api/v1/contacts/{id}/helpCenters"},
    {"method": "GET", "path": "api/v1/contacts/{id}/history"},
    {"method": "GET", "path": "api/v1/contacts/{id}/products"},
    {"method": "GET", "path": "api/v1/contacts/{id}/profiles"},
    {"method": "GET", "path": "api/v1/contacts/{id}/statistics"},
    {"method": "GET", "path": "api/v1/contacts/{id}/tickets"},
    {"method": "GET", "path": "api/v1/contacts/{id}/attachments"},
    {"method": "GET", "path": "api/v1/contacts/{id}/comments"},
    {"method": "GET", "path": "api/v1/contacts/{id}/comments/{id}"},
    {"method": "GET", "path": "api/v1/contracts"},
    {"method": "GET", "path": "api/v1/contracts/{id}"},
    {"method": "GET", "path": "api/v1/contracts/{id}/comments"},
    {"method": "GET", "path": "api/v1/contracts/{id}/comments/{id}"},
    {"method": "GET", "path": "api/v1/customerHappiness"},
    {"method": "GET", "path": "api/v1/customerHappiness/count"},
    {"method": "GET", "path": "api/v1/customerHappiness/{id}/content"},
    {"method": "GET", "path": "api/v1/customerHappinessLinkHolder"},
    {"method": "GET", "path": "api/v1/dashboards/backlogTickets"},
    {"method": "GET", "path": "api/v1/dashboards/createdTickets"},
    {"method": "GET", "path": "api/v1/dashboards/onholdTickets"},
    {"method": "GET", "path": "api/v1/dashboards/reopenedTickets"},
    {"method": "GET", "path": "api/v1/dashboards/responseCount"},
    {"method": "GET", "path": "api/v1/dashboards/responseTime"},
    {"method": "GET", "path": "api/v1/dashboards/solvedTickets"},
    {"method": "GET", "path": "api/v1/dashboards/ticketsResolutionTime"},
    {"method": "GET", "path": "api/v1/dataSharingRules"},
    {"method": "GET", "path": "api/v1/departments"},
    {"method": "GET", "path": "api/v1/departments/checkExists"},
    {"method": "GET", "path": "api/v1/departments/count"},
    {"method": "GET", "path": "api/v1/departments/{id}"},
    {"method": "GET", "path": "api/v1/departments/{id}/agents"},
    {"method": "GET", "path": "api/v1/departments/{id}/associableAgents"},
    {"method": "GET", "path": "api/v1/departments/{id}/logo"},
    {"method": "GET", "path": "api/v1/departmentsByIds"},
    {"method": "GET", "path": "api/v1/myDepartments"},
    {"method": "GET", "path": "api/v1/availableDependencyMappings"},
    {"method": "GET", "path": "api/v1/dependencyMappings"},
    {"method": "GET", "path": "api/v1/domains"},
    {"method": "GET", "path": "api/v1/getMyFollowedEntities"},
    {"method": "GET", "path": "api/v1/{id}/{id}/followers"},
    {"method": "GET", "path": "api/v1/{id}/{id}/followersCount"},
    {"method": "GET", "path": "api/v1/events"},
    {"method": "GET", "path": "api/v1/events/{id}"},
    {"method": "GET", "path": "api/v1/tickets/{id}/events"},
    {"method": "GET", "path": "api/v1/events/{id}/attachments"},
    {"method": "GET", "path": "api/v1/events/{id}/comments"},
    {"method": "GET", "path": "api/v1/events/{id}/comments/{id}"},
    {"method": "GET", "path": "api/v1/fields"},
    {"method": "GET", "path": "api/v1/fields/{id}"},
    {"method": "GET", "path": "api/v1/finance/invoices/{id}/tickets"},
    {"method": "GET", "path": "api/v1/groups/{id}/users"},
    {"method": "GET", "path": "api/v1/helpCenters"},
    {"method": "GET", "path": "api/v1/helpCenters/{id}"},
    {"method": "GET", "path": "api/v1/im/bots"},
    {"method": "GET", "path": "api/v1/im/bots/{id}"},
    {"method": "GET", "path": "api/v1/im/channels"},
    {"method": "GET", "path": "api/v1/im/channels/{id}"},
    {"method": "GET", "path": "api/v1/im/metrics/agents"},
    {"method": "GET", "path": "api/v1/im/metrics/conversations/timeseries"},
    {"method": "GET", "path": "api/v1/im/metrics/messages/timeseries"},
    {"method": "GET", "path": "api/v1/im/metrics/payment/timeseries"},
    {"method": "GET", "path": "api/v1/im/metrics/sessions/timeseries"},
    {"method": "GET", "path": "api/v1/im/sessions/{id}/attachments/{id}"},
    {"method": "GET", "path": "api/v1/jiraIssue/{id}/tickets"},
    {"method": "GET", "path": "api/v1/kbCategories/breadCrumbTree"},
    {"method": "GET", "path": "api/v1/kbRootCategories"},
    {"method": "GET", "path": "api/v1/kbRootCategories/categoryTreeByPermalink"},
    {"method": "GET", "path": "api/v1/kbRootCategories/{id}"},
    {"method": "GET", "path": "api/v1/kbRootCategories/{id}/categoryTree"},
    {"method": "GET", "path": "api/v1/kbRootCategories/{id}/reviewOwners"},
    {"method": "GET", "path": "api/v1/kbRootCategories/{id}/sections"},
    {"method": "GET", "path": "api/v1/kbRootCategories/{id}/translations/{id}/permalinks"},
    {"method": "GET", "path": "api/v1/kbRootCategories/{id}/users"},
    {"method": "GET", "path": "api/v1/kbSections/{id}"},
    {"method": "GET", "path": "api/v1/kbSections/{id}/translations/{id}/permalinks"},
    {"method": "GET", "path": "api/v1/articleTranslations/trashedTranslations"},
    {"method": "GET", "path": "api/v1/articleTranslations/trashedTranslations/count"},
    {"method": "GET", "path": "api/v1/kbCategory/trashedCategories"},
    {"method": "GET", "path": "api/v1/kbCategory/trashedCategories/count"},
    {"method": "GET", "path": "api/v1/kbComments/trashedComments"},
    {"method": "GET", "path": "api/v1/kbComments/trashedComments/count"},
    {"method": "GET", "path": "api/v1/labels/{id}/users"},
    {"method": "GET", "path": "api/v1/layouts"},
    {"method": "GET", "path": "api/v1/layouts/standardLayoutFormat"},
    {"method": "GET", "path": "api/v1/layouts/{id}"},
    {"method": "GET", "path": "api/v1/myForm"},
    {"method": "GET", "path": "api/v1/licenses/features"},
    {"method": "GET", "path": "api/v1/licenses/plan"},
    {"method": "GET", "path": "api/v1/countries"},
    {"method": "GET", "path": "api/v1/languages"},
    {"method": "GET", "path": "api/v1/timeZones"},
    {"method": "GET", "path": "api/v1/modules"},
    {"method": "GET", "path": "api/v1/myAccessibleModules"},
    {"method": "GET", "path": "api/v1/organizationModules"},
    {"method": "GET", "path": "api/v1/organizationModules/{id}"},
    {"method": "GET", "path": "api/v1/emailFailureAlerts"},
    {"method": "GET", "path": "api/v1/myPendingApprovals"},
    {"method": "GET", "path": "api/v1/customFieldCount"},
    {"method": "GET", "path": "api/v1/organizationFields"},
    {"method": "GET", "path": "api/v1/organizationFields/{id}"},
    {"method": "GET", "path": "api/v1/organizationFields/{id}/criteriaReferences"},
    {"method": "GET", "path": "api/v1/organizationFields/{id}/permissions"},
    {"method": "GET", "path": "api/v1/accessibleOrganizations"},
    {"method": "GET", "path": "api/v1/organizations"},
    {"method": "GET", "path": "api/v1/organizations/{id}"},
    {"method": "GET", "path": "api/v1/organizations/{id}/favicon"},
    {"method": "GET", "path": "api/v1/organizations/{id}/logo"},
    {"method": "GET", "path": "api/v1/tickets/{id}/pins"},
    {"method": "GET", "path": "api/v1/products/{id}/attachments"},
    {"method": "GET", "path": "api/v1/products"},
    {"method": "GET", "path": "api/v1/products/searchDuplicates"},
    {"method": "GET", "path": "api/v1/products/{id}"},
    {"method": "GET", "path": "api/v1/products/{id}/accounts"},
    {"method": "GET", "path": "api/v1/products/{id}/contacts"},
    {"method": "GET", "path": "api/v1/products/{id}/tickets"},
    {"method": "GET", "path": "api/v1/lightAgentProfile"},
    {"method": "GET", "path": "api/v1/myProfile"},
    {"method": "GET", "path": "api/v1/myProfilePermissions"},
    {"method": "GET", "path": "api/v1/profiles"},
    {"method": "GET", "path": "api/v1/profiles/count"},
    {"method": "GET", "path": "api/v1/profiles/{id}"},
    {"method": "GET", "path": "api/v1/profiles/{id}/agents"},
    {"method": "GET", "path": "api/v1/personalRole"},
    {"method": "GET", "path": "api/v1/roles"},
    {"method": "GET", "path": "api/v1/roles/count"},
    {"method": "GET", "path": "api/v1/roles/{id}"},
    {"method": "GET", "path": "api/v1/roles/{id}/agents"},
    {"method": "GET", "path": "api/v1/rolesByIds"},
    {"method": "GET", "path": "api/v1/accounts/search"},
    {"method": "GET", "path": "api/v1/activities/search"},
    {"method": "GET", "path": "api/v1/articles/search"},
    {"method": "GET", "path": "api/v1/calls/search"},
    {"method": "GET", "path": "api/v1/contacts/search"},
    {"method": "GET", "path": "api/v1/events/search"},
    {"method": "GET", "path": "api/v1/products/search"},
    {"method": "GET", "path": "api/v1/search"},
    {"method": "GET", "path": "api/v1/tasks/search"},
    {"method": "GET", "path": "api/v1/tickets/search"},
    {"method": "GET", "path": "api/v1/{id}/search"},
    {"method": "GET", "path": "api/v1/reports/staticReports/agentAvailability"},
    {"method": "GET", "path": "api/v1/reports/staticReports/agentPerformanceReport"},
    {"method": "GET", "path": "api/v1/reports/staticReports/incomingThreads"},
    {"method": "GET", "path": "api/v1/reports/staticReports/lifeCycleReport"},
    {"method": "GET", "path": "api/v1/reports/staticReports/reopenTickets"},
    {"method": "GET", "path": "api/v1/reports/staticReports/resolutionTime"},
    {"method": "GET", "path": "api/v1/reports/staticReports/responseTime"},
    {"method": "GET", "path": "api/v1/reports/staticReports/slaReports"},
    {"method": "GET", "path": "api/v1/reports/staticReports/stagingReports"},
    {"method": "GET", "path": "api/v1/tasks/{id}/timeEntry"},
    {"method": "GET", "path": "api/v1/tasks/{id}/timeEntry/{id}"},
    {"method": "GET", "path": "api/v1/tasks/{id}/timeEntrySummation"},
    {"method": "GET", "path": "api/v1/tasks/{id}/timer"},
    {"method": "GET", "path": "api/v1/tasks"},
    {"method": "GET", "path": "api/v1/tasks/count"},
    {"method": "GET", "path": "api/v1/tasks/{id}"},
    {"method": "GET", "path": "api/v1/tickets/{id}/tasks"},
    {"method": "GET", "path": "api/v1/tasks/{id}/attachments"},
    {"method": "GET", "path": "api/v1/tasks/{id}/comments"},
    {"method": "GET", "path": "api/v1/tasks/{id}/comments/{id}"},
    {"method": "GET", "path": "api/v1/agents/{id}/teams"},
    {"method": "GET", "path": "api/v1/departments/{id}/teams"},
    {"method": "GET", "path": "api/v1/roles/{id}/teams"},
    {"method": "GET", "path": "api/v1/teams"},
    {"method": "GET", "path": "api/v1/teams/{id}"},
    {"method": "GET", "path": "api/v1/teams/{id}/associables"},
    {"method": "GET", "path": "api/v1/teams/{id}/members"},
    {"method": "GET", "path": "api/v1/tickets/{id}/conversations"},
    {"method": "GET", "path": "api/v1/tickets/{id}/latestThread"},
    {"method": "GET", "path": "api/v1/tickets/{id}/threads"},
    {"method": "GET", "path": "api/v1/tickets/{id}/threads/{id}"},
    {"method": "GET", "path": "api/v1/tickets/{id}/threads/{id}/originalContent"},
    {"method": "GET", "path": "api/v1/tickets/{id}/approvals"},
    {"method": "GET", "path": "api/v1/tickets/{id}/approvals/{id}"},
    {"method": "GET", "path": "api/v1/tickets/{id}/attachments"},
    {"method": "GET", "path": "api/v1/ticketsCount"},
    {"method": "GET", "path": "api/v1/ticketsCountByFieldValues"},
    {"method": "GET", "path": "api/v1/tickets/{id}/followers"},
    {"method": "GET", "path": "api/v1/recentTicketTags"},
    {"method": "GET", "path": "api/v1/tags/search"},
    {"method": "GET", "path": "api/v1/tags/{id}/tickets"},
    {"method": "GET", "path": "api/v1/tags/{id}/ticketsCount"},
    {"method": "GET", "path": "api/v1/ticketTags"},
    {"method": "GET", "path": "api/v1/tickets/{id}/tags"},
    {"method": "GET", "path": "api/v1/tickets/{id}/timeEntry"},
    {"method": "GET", "path": "api/v1/tickets/{id}/timeEntry/{id}"},
    {"method": "GET", "path": "api/v1/tickets/{id}/timeEntryByBillingType"},
    {"method": "GET", "path": "api/v1/tickets/{id}/timeEntrySummation"},
    {"method": "GET", "path": "api/v1/tickets/{id}/timer"},
    {"method": "GET", "path": "api/v1/agentsTicketsCount"},
    {"method": "GET", "path": "api/v1/associatedTickets"},
    {"method": "GET", "path": "api/v1/ticketQueueView/count"},
    {"method": "GET", "path": "api/v1/tickets"},
    {"method": "GET", "path": "api/v1/tickets/archivedTickets"},
    {"method": "GET", "path": "api/v1/tickets/{id}"},
    {"method": "GET", "path": "api/v1/tickets/{id}/History"},
    {"method": "GET", "path": "api/v1/tickets/{id}/articleSuggestion"},
    {"method": "GET", "path": "api/v1/tickets/{id}/resolution"},
    {"method": "GET", "path": "api/v1/tickets/{id}/resolutionHistory"},
    {"method": "GET", "path": "api/v1/tickets/{id}/comments"},
    {"method": "GET", "path": "api/v1/tickets/{id}/comments/{id}"},
    {"method": "GET", "path": "api/v1/tickets/{id}/comments/{id}/history"},
    {"method": "GET", "path": "api/v1/users"},
    {"method": "GET", "path": "api/v1/users/{id}"},
    {"method": "GET", "path": "api/v1/users/{id}/groups"},
    {"method": "GET", "path": "api/v1/users/{id}/labels"},
    {"method": "GET", "path": "api/v1/lastAccessedView"},
    {"method": "GET", "path": "api/v1/views"}
  ],
  "deny": []
}
```

## Endpoints

The Zoho Desk endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| PATCH | api/v1/accountContactMapping/{id} | write | account contact mapping | Update an account-contact mapping. |
| GET | api/v1/accountsDeduplication/defaultFieldName | read | account deduplication | Get Default Field Name. |
| POST | api/v1/accountsDeduplication/defaultFieldName | write | account deduplication | Set default field for account deduplication. |
| GET | api/v1/groupAccountDuplicateValues | read | account deduplication | List duplicate accounts. |
| GET | api/v1/groupAccounts | read | account deduplication | List details of duplicate accounts. |
| POST | api/v1/accounts/{id}/addFollowers | write | account followers | Add account followers. |
| GET | api/v1/accounts/{id}/followers | read | account followers | Get account followers. |
| POST | api/v1/accounts/{id}/removeFollowers | write | account followers | Remove account followers. |
| GET | api/v1/accounts/{id}/timeEntry | read | account time entry | List Account Time Entries. |
| GET | api/v1/accounts/{id}/timeEntrySummation | read | account time entry | Get summation of Account Time Entries. |
| GET | api/v1/accounts | read | accounts | List accounts. |
| POST | api/v1/accounts | write | accounts | Create Account. |
| GET | api/v1/accounts/count | read | accounts | List all accounts count. |
| POST | api/v1/accounts/moveToTrash | write | accounts | Delete Accounts. |
| POST | api/v1/accounts/updateMany | write | accounts | Update many accounts. |
| GET | api/v1/accounts/{id} | read | accounts | Get Account. |
| PATCH | api/v1/accounts/{id} | write | accounts | Update Account. |
| POST | api/v1/accounts/{id}/associateProducts | write | accounts | Associate products with an account. |
| GET | api/v1/accounts/{id}/contacts | read | accounts | List Associated contacts. |
| GET | api/v1/accounts/{id}/contracts | read | accounts | Get Contracts. |
| GET | api/v1/accounts/{id}/history | read | accounts | Get account history. |
| POST | api/v1/accounts/{id}/merge | write | accounts | Merge Accounts. |
| GET | api/v1/accounts/{id}/products | read | accounts | List products by account. |
| GET | api/v1/accounts/{id}/tickets | read | accounts | List tickets by account. |
| GET | api/v1/contracts/count | read | accounts | List all contracts count. |
| GET | api/v1/accounts/{id}/attachments | read | accounts attachments | List Account attachments. |
| POST | api/v1/accounts/{id}/attachments | write | accounts attachments | Create Account attachment. |
| DELETE | api/v1/accounts/{id}/attachments/{id} | write | accounts attachments | Delete Account attachment. |
| GET | api/v1/accounts/{id}/comments | read | accounts comments | List all account comments. |
| POST | api/v1/accounts/{id}/comments | write | accounts comments | Create an account comment. |
| GET | api/v1/accounts/{id}/comments/{id} | read | accounts comments | Get an account comment. |
| PATCH | api/v1/accounts/{id}/comments/{id} | write | accounts comments | Update an account comment. |
| DELETE | api/v1/accounts/{id}/comments/{id} | write | accounts comments | Delete an account comment. |
| GET | api/v1/allActiveTimers | read | active timer | List active timers. |
| GET | api/v1/myActiveTimers | read | active timer | Get Active Timer for an Agent. |
| GET | api/v1/tasks/{id}/activeTimer | read | active timer | List task timers. |
| GET | api/v1/tickets/{id}/activeTimer | read | active timer | List ticket timers. |
| GET | api/v1/tickets/{id}/activities | read | activities | List ticket activities. |
| GET | api/v1/actors | read | actors | Get Actors by Ids. |
| GET | api/v1/actors/{id} | read | actors | Get Actor Details. |
| GET | api/v1/agentAvailability | read | agent availability | Get Current Availability. |
| GET | api/v1/agentAvailabilityConfig | read | agent availability | Get Agent Availability Configuration. |
| GET | api/v1/offlineAgents | read | agent availability | Get Offline Agents. |
| GET | api/v1/onlineAgents | read | agent availability | Get Online Agents. |
| GET | api/v1/agentChannelPreferences | read | agent channel preference | Get mail phone and chat, im preference of provided agent. |
| GET | api/v1/myChannelPreferences | read | agent channel preference | Get mail phone and chat preference of current agent. |
| GET | api/v1/agents | read | agents | List agents. |
| GET | api/v1/agents/allCounts | read | agents | Get all agents count. |
| GET | api/v1/agents/count | read | agents | Get agents count. |
| GET | api/v1/agents/email/{id} | read | agents | Get agent by email ID. |
| GET | api/v1/agents/zuid/{id} | read | agents | Get an agent by ZUID. |
| GET | api/v1/agents/{id} | read | agents | Get agent. |
| GET | api/v1/agents/{id}/photo | read | agents | Get agent photo. |
| GET | api/v1/agentsByIds | read | agents | Get agent details by agentId. |
| GET | api/v1/deletedAgents | read | agents | List Deleted Agents. |
| GET | api/v1/myEntityPreferences | read | agents | Get My Entity Preferences. |
| GET | api/v1/myPreferences | read | agents | Get My Preferences. |
| GET | api/v1/myinfo | read | agents | Get My Information. |
| GET | api/v1/articleFeedbacks | read | article feedback | Get Article Feedback Comments. |
| GET | api/v1/articleFeedbacks/{id} | read | article feedback | Get details of feedback comment. |
| PATCH | api/v1/articleFeedbacks/{id} | write | article feedback | Update Article Feedback. |
| DELETE | api/v1/articleFeedbacks/{id} | write | article feedback | Delete Article Feedback. |
| POST | api/v1/articleFeedbacks/{id}/addAsTicket | write | article feedback | Convert Article Feedback to Ticket. |
| POST | api/v1/articleFeedbacks/{id}/resolution | write | article feedback | Add Article Feedback Resolution. |
| GET | api/v1/articles/{id}/translations/{id}/feedbacks | read | article feedback | Get Article Translation Feedback comments. |
| POST | api/v1/articles/{id}/translations/{id}/feedbacks | write | article feedback | Create Article Feedback. |
| GET | api/v1/displayPreferences | read | article views | Get Article View Display Preference. |
| POST | api/v1/displayPreferences | write | article views | Update Article View Display Preference. |
| POST | api/v1/articleAttachments | write | articles | Upload Article Attachments. |
| GET | api/v1/articleDashboard/counts | read | articles | Get Article Translation Action Counts. |
| GET | api/v1/articleDashboard/reports | read | articles | Get Top Article Translations. |
| POST | api/v1/articleDashboard/reports/generate | write | articles | Generate Top Articles Report. |
| GET | api/v1/articleDashboard/statistics | read | articles | Get KB Article Statistics. |
| GET | api/v1/articleInsights/interactedUsers | read | articles | Retrieves users who interacted with a translation, with extended filtering by action source. |
| GET | api/v1/articleTags | read | articles | Get Tags Associated with Articles. |
| GET | api/v1/articleTranslations | read | articles | Get Multiple Article Translations. |
| GET | api/v1/articleTranslations/count | read | articles | Get Article Translation Count. |
| GET | api/v1/articleTranslations/search | read | articles | Search translations. |
| GET | api/v1/articleTranslations/searchByTag | read | articles | Search article translations by tag. |
| POST | api/v1/articleTranslations/updateMany | write | articles | Update Article Translations. |
| GET | api/v1/articleTranslations/{id} | read | articles | Get Article Translation by Translation ID. |
| GET | api/v1/articles | read | articles | List articles. |
| POST | api/v1/articles | write | articles | Create an article. |
| GET | api/v1/articles/articleByPermalink | read | articles | Get Article Translation by Permalink. |
| POST | api/v1/articles/checkPermalinkAvailability | read | articles | Validate permalink. |
| GET | api/v1/articles/count | read | articles | Get article count. |
| GET | api/v1/articles/interactedUsers | read | articles | Get Knowledge Base Interacted Users. |
| POST | api/v1/articles/moveToTrash | write | articles | Move articles to trash. |
| POST | api/v1/articles/preview | read | articles | Preview article. |
| POST | api/v1/articles/scheduleAutoTranslate | write | articles | Restart Article Auto-Translation. |
| GET | api/v1/articles/searchKeywords | read | articles | Get Keyword Metrics. |
| POST | api/v1/articles/stopAutoTranslate | write | articles | Stop Article Auto-Translation. |
| GET | api/v1/articles/trends | read | articles | Get Knowledge Base Trend. |
| POST | api/v1/articles/updateMany | write | articles | Update Articles. |
| POST | api/v1/articles/uploadExternalImagesToGallery | write | articles | Migrate External Images to KB Gallery. |
| GET | api/v1/articles/{id} | read | articles | Get article. |
| PATCH | api/v1/articles/{id} | write | articles | Update an article. |
| GET | api/v1/articles/{id}/history | read | articles | Get Article History. |
| GET | api/v1/articles/{id}/insights | read | articles | Get Article Insights. |
| POST | api/v1/articles/{id}/insights/reset | write | articles | Reset Metrics of All Article Translations. |
| GET | api/v1/articles/{id}/interactedUsers | read | articles | Get Article Interacted Users. |
| GET | api/v1/articles/{id}/translations | read | articles | Get translations of an article. |
| POST | api/v1/articles/{id}/translations | write | articles | Add translation. |
| GET | api/v1/articles/{id}/translations/{id} | read | articles | Get article translation. |
| PATCH | api/v1/articles/{id}/translations/{id} | write | articles | Update Article Translation. |
| GET | api/v1/articles/{id}/translations/{id}/answer | read | articles | Get Article Translation Answer. |
| POST | api/v1/articles/{id}/translations/{id}/associateAttachments | write | articles | Attach Files to Article Translation. |
| GET | api/v1/articles/{id}/translations/{id}/attachments | read | articles | Get Article Translation Attachments. |
| POST | api/v1/articles/{id}/translations/{id}/attachments | write | articles | Upload and Attach File to Article Translation. |
| GET | api/v1/articles/{id}/translations/{id}/attachments/{id}/content | read | articles | Download article translation attachment. |
| POST | api/v1/articles/{id}/translations/{id}/clone | write | articles | Clone Article Translation. |
| POST | api/v1/articles/{id}/translations/{id}/discardDrafts | write | articles | Discard Article Translation Draft. |
| POST | api/v1/articles/{id}/translations/{id}/dissociateAttachments | write | articles | Remove File Attachments from Article Translation. |
| GET | api/v1/articles/{id}/translations/{id}/externalImages | read | articles | Extract Translation External Image URLs. |
| GET | api/v1/articles/{id}/translations/{id}/history | read | articles | Get Article Translation History. |
| GET | api/v1/articles/{id}/translations/{id}/insights | read | articles | Get Article Translation Insights. |
| POST | api/v1/articles/{id}/translations/{id}/insights/reset | write | articles | Reset Metrics of an Article Translation. |
| GET | api/v1/articles/{id}/translations/{id}/interactedUsers | read | articles | Get Article Translation Interacted Users. |
| GET | api/v1/articles/{id}/translations/{id}/interactedUsers/count | read | articles | Get Article Translation Interacted Users Count. |
| POST | api/v1/articles/{id}/translations/{id}/like | write | articles | Like Article Translation. |
| POST | api/v1/articles/{id}/translations/{id}/moveToTrash | write | articles | Trash an article translation. |
| GET | api/v1/articles/{id}/translations/{id}/permalinks | read | articles | Get permalinks of translation. |
| POST | api/v1/articles/{id}/translations/{id}/permalinks | write | articles | Update Article Translation Permalinks. |
| POST | api/v1/articles/{id}/translations/{id}/permalinks/add | write | articles | Update Article Translation Permalink. |
| POST | api/v1/articles/{id}/translations/{id}/permalinks/removeSecondaryPermalink | write | articles | Delete Article Translation Redirection Permalink. |
| POST | api/v1/articles/{id}/translations/{id}/restoreVersion | write | articles | Restore Article Translation Version. |
| POST | api/v1/articles/{id}/translations/{id}/undoVote | write | articles | Undo Article Translation Vote. |
| POST | api/v1/articles/{id}/translations/{id}/uploadExternalImagesToGallery | write | articles | Migrate Translation External Images to KB Gallery. |
| GET | api/v1/articles/{id}/translations/{id}/usedTickets | read | articles | Get Translation Associated Tickets. |
| GET | api/v1/articles/{id}/translations/{id}/versionDiff | read | articles | Generate Article Translation Version Difference. |
| GET | api/v1/articles/{id}/translations/{id}/versions | read | articles | Get Article Translation Versions. |
| GET | api/v1/articles/{id}/trends | read | articles | Get Article Trend. |
| POST | api/v1/convertCloudDocumentToHtml | write | articles | Import File from Cloud. |
| GET | api/v1/kbCategory/{id}/articles | read | articles | Get Articles Under a Category. |
| GET | api/v1/kbCategory/{id}/repositionArticles | read | articles | Get articles for manual sorting. |
| POST | api/v1/kbCategory/{id}/repositionArticles | write | articles | Update article position. |
| POST | api/v1/tickets/{id}/notifyArticleUsage | write | articles | Map articles to tickets. |
| GET | api/v1/articles/{id}/translations/{id}/comments | read | articles comments | Get Article Translation Comments. |
| POST | api/v1/articles/{id}/translations/{id}/comments | write | articles comments | Create Article Translation Comment. |
| GET | api/v1/articles/{id}/translations/{id}/comments/{id} | read | articles comments | Get Article Translation Comment. |
| PATCH | api/v1/articles/{id}/translations/{id}/comments/{id} | write | articles comments | Update Article Translation Comment. |
| DELETE | api/v1/articles/{id}/translations/{id}/comments/{id} | write | articles comments | Delete Article Translation Comment. |
| POST | api/v1/articles/{id}/translations/{id}/comments/{id}/convertAsTicket | write | articles comments | Convert Article Translation Comment to Ticket. |
| POST | api/v1/kbComments/approve | write | articles comments | Approve Article Translation Comments. |
| GET | api/v1/kbComments/moderatedComments | read | articles comments | Get Moderated KB Comments. |
| GET | api/v1/kbComments/moderatedComments/count | read | articles comments | Get Moderated KB Comment Count. |
| POST | api/v1/kbComments/moveToTrash | write | articles comments | Move KB Comments to Recycle Bin. |
| GET | api/v1/automationFeatureCount | read | automation feature count | Get Automation Feature Count. |
| GET | api/v1/availableBadgeIcons | read | badgification | List available icons. |
| POST | api/v1/blueprints/revokeMany | write | blueprints | Revoke Blueprint for Multiple Tickets. |
| GET | api/v1/tickets/{id}/blueprint | read | blueprints | Get Ticket Blueprint. |
| POST | api/v1/tickets/{id}/revokeBlueprint | write | blueprints | Revoke Blueprint from Ticket. |
| DELETE | api/v1/tickets/{id}/transitions/{id}/attachments/{id} | write | blueprints | Delete attachment of a transition draft. |
| GET | api/v1/tickets/{id}/transitions/{id}/attachments/{id}/content | read | blueprints | Get attachment of a transition draft. |
| POST | api/v1/tickets/{id}/transitions/{id}/discardDraft | write | blueprints | Delete the during actions transition draft. |
| GET | api/v1/tickets/{id}/transitions/{id}/form | read | blueprints | Get During transition form. |
| POST | api/v1/tickets/{id}/transitions/{id}/perform | write | blueprints | Perform Transition. |
| POST | api/v1/tickets/{id}/transitions/{id}/saveDraft | write | blueprints | Save the during actions transition draft. |
| POST | api/v1/tickets/{id}/transitions/{id}/validateFieldUpdates | read | blueprints | Validate transition field updates. |
| GET | api/v1/bug/{id}/tickets | read | bug tracker | Get Linked Tickets by Bug Id. |
| GET | api/v1/calls | read | calls | List calls. |
| POST | api/v1/calls | write | calls | Create call. |
| POST | api/v1/calls/moveToTrash | write | calls | Delete calls. |
| POST | api/v1/calls/updateMany | write | calls | Update many calls. |
| GET | api/v1/calls/{id} | read | calls | Get call. |
| PATCH | api/v1/calls/{id} | write | calls | Update call. |
| POST | api/v1/calls/{id}/clearLiveCall | write | calls | Clear live call mapping from an activity. |
| GET | api/v1/tickets/{id}/calls | read | calls | List calls by ticket. |
| GET | api/v1/calls/{id}/attachments | read | calls attachments | List all attachments. |
| POST | api/v1/calls/{id}/attachments | write | calls attachments | Create an attachment. |
| DELETE | api/v1/calls/{id}/attachments/{id} | write | calls attachments | Delete an attachment. |
| GET | api/v1/calls/{id}/comments | read | calls comments | List all call comments. |
| POST | api/v1/calls/{id}/comments | write | calls comments | Create a call comment. |
| GET | api/v1/calls/{id}/comments/{id} | read | calls comments | Get a call comment. |
| PATCH | api/v1/calls/{id}/comments/{id} | write | calls comments | Update a call comment. |
| DELETE | api/v1/calls/{id}/comments/{id} | write | calls comments | Delete a call comment. |
| GET | api/v1/channels | write | channels | List configured channels. Kept out of read: returns each email channel’s SMTP password. |
| GET | api/v1/contactsDeduplication/defaultFieldName | read | contact deduplication | Get name of default field. |
| POST | api/v1/contactsDeduplication/defaultFieldName | write | contact deduplication | Set default field for contact deduplication. |
| GET | api/v1/groupContactDuplicateValues | read | contact deduplication | List duplicate contacts. |
| GET | api/v1/groupContacts | read | contact deduplication | List details of duplicate contacts. |
| POST | api/v1/contacts/{id}/addFollowers | write | contact followers | Add contact followers. |
| GET | api/v1/contacts/{id}/followers | read | contact followers | Get contact followers. |
| POST | api/v1/contacts/{id}/removeFollowers | write | contact followers | Remove contact followers. |
| GET | api/v1/contacts/{id}/timeEntry | read | contact time entry | List Contact Time Entries. |
| GET | api/v1/contacts/{id}/timeEntrySummation | read | contact time entry | Get summation of Contact Time Entries. |
| GET | api/v1/contacts | read | contacts | List contacts. |
| POST | api/v1/contacts | write | contacts | Create Contact. |
| GET | api/v1/contacts/contactsByIds | read | contacts | List Contacts By Ids. |
| GET | api/v1/contacts/count | read | contacts | Get contacts count. |
| POST | api/v1/contacts/inviteAsEndUser | write | contacts | Invite multiple contacts to help center. |
| POST | api/v1/contacts/markSpam | write | contacts | Mark contact as spam. |
| POST | api/v1/contacts/moveToTrash | write | contacts | Delete Contacts. |
| POST | api/v1/contacts/updateMany | write | contacts | Update many contacts. |
| GET | api/v1/contacts/{id} | read | contacts | Get Contact. |
| PATCH | api/v1/contacts/{id} | write | contacts | Update a contact. |
| GET | api/v1/contacts/{id}/accounts | read | contacts | List accounts of contact. |
| PATCH | api/v1/contacts/{id}/accounts/{id}/dissociate | write | contacts | Dissociate account from contact. |
| POST | api/v1/contacts/{id}/approveEndUserInvite | write | contacts | Approve contact for help center. |
| POST | api/v1/contacts/{id}/associateAccounts | write | contacts | Associate accounts with contact. |
| POST | api/v1/contacts/{id}/associateProducts | write | contacts | Associate products with a contact. |
| POST | api/v1/contacts/{id}/dissociateAccounts | write | contacts | Dissociate accounts from contact. |
| GET | api/v1/contacts/{id}/helpCenters | read | contacts | Get status of contact in help centers. |
| GET | api/v1/contacts/{id}/history | read | contacts | Get contact history. |
| POST | api/v1/contacts/{id}/inviteAsEndUser | write | contacts | Invite contact to help center. |
| POST | api/v1/contacts/{id}/merge | write | contacts | Merge Contacts. |
| DELETE | api/v1/contacts/{id}/photo | write | contacts | Delete contact photo. |
| GET | api/v1/contacts/{id}/products | read | contacts | List products by contact. |
| GET | api/v1/contacts/{id}/profiles | read | contacts | Get Contact Profiles. |
| POST | api/v1/contacts/{id}/rejectEndUserInvite | write | contacts | Reject contact for help center. |
| GET | api/v1/contacts/{id}/statistics | read | contacts | Get contact statistics. |
| GET | api/v1/contacts/{id}/tickets | read | contacts | List tickets by contact. |
| GET | api/v1/contacts/{id}/attachments | read | contacts attachments | List Contact Attachments. |
| POST | api/v1/contacts/{id}/attachments | write | contacts attachments | Create Contact Attachment. |
| DELETE | api/v1/contacts/{id}/attachments/{id} | write | contacts attachments | Delete Contact attachment. |
| GET | api/v1/contacts/{id}/comments | read | contacts comments | List all contact comments. |
| POST | api/v1/contacts/{id}/comments | write | contacts comments | Create a contact comment. |
| GET | api/v1/contacts/{id}/comments/{id} | read | contacts comments | Get a contact comment. |
| PATCH | api/v1/contacts/{id}/comments/{id} | write | contacts comments | Update a contact comment. |
| DELETE | api/v1/contacts/{id}/comments/{id} | write | contacts comments | Delete a contact comment. |
| GET | api/v1/contracts | read | contracts | Get Contracts. |
| GET | api/v1/contracts/{id} | read | contracts | Get Contract. |
| GET | api/v1/contracts/{id}/comments | read | contracts comments | Get Contract Comments. |
| GET | api/v1/contracts/{id}/comments/{id} | read | contracts comments | Get Contract Comment. |
| GET | api/v1/customerHappiness | read | customer feedback | List all customer feedback. |
| GET | api/v1/customerHappiness/count | read | customer feedback | Get customer feedback count. |
| GET | api/v1/customerHappiness/{id}/content | read | customer feedback | Get the customer feedback content. |
| GET | api/v1/customerHappinessLinkHolder | read | customer feedback | Get the customer feedback placeholder link. |
| GET | api/v1/dashboards/backlogTickets | read | dashboards | Get unresolved tickets count. |
| GET | api/v1/dashboards/createdTickets | read | dashboards | Get created tickets count. |
| GET | api/v1/dashboards/onholdTickets | read | dashboards | Get on hold tickets count. |
| GET | api/v1/dashboards/reopenedTickets | read | dashboards | Get reopened tickets count. |
| GET | api/v1/dashboards/responseCount | read | dashboards | Get total response count. |
| GET | api/v1/dashboards/responseTime | read | dashboards | Get response times. |
| GET | api/v1/dashboards/solvedTickets | read | dashboards | Get closed tickets count. |
| GET | api/v1/dashboards/ticketsResolutionTime | read | dashboards | Get resolution times. |
| GET | api/v1/dataSharingRules | read | data sharing rules | Get data sharing rules. |
| GET | api/v1/departments | read | departments | List departments. |
| GET | api/v1/departments/checkExists | read | departments | Check for duplicate departments. |
| GET | api/v1/departments/count | read | departments | Get department count. |
| GET | api/v1/departments/{id} | read | departments | Get department. |
| GET | api/v1/departments/{id}/agents | read | departments | List agents in department. |
| GET | api/v1/departments/{id}/associableAgents | read | departments | Get associable agents in a department. |
| GET | api/v1/departments/{id}/logo | read | departments | Get department logo. |
| GET | api/v1/departmentsByIds | read | departments | Get department details by department IDs. |
| GET | api/v1/myDepartments | read | departments | List my departments. |
| GET | api/v1/availableDependencyMappings | read | dependency mappings | Get possible dependency mappings in a layout. |
| GET | api/v1/dependencyMappings | read | dependency mappings | List dependency mappings in a layout. |
| POST | api/v1/agents/{id}/{id}/{id}/display | write | display entity | Auto Display an Entity. |
| GET | api/v1/domains | read | domain mapping | List domains. |
| GET | api/v1/getMyFollowedEntities | read | entity followers | Get My followed entities. |
| POST | api/v1/{id}/{id}/follow | write | entity followers | Follow the Entity. |
| GET | api/v1/{id}/{id}/followers | read | entity followers | Get Entity followers details. |
| GET | api/v1/{id}/{id}/followersCount | read | entity followers | Get Entity followers count. |
| POST | api/v1/{id}/{id}/unfollow | write | entity followers | UnFollow the entity. |
| GET | api/v1/events | read | events | List events. |
| POST | api/v1/events | write | events | Create event. |
| POST | api/v1/events/moveToTrash | write | events | Delete events. |
| POST | api/v1/events/updateMany | write | events | Update many events. |
| GET | api/v1/events/{id} | read | events | Get event. |
| PATCH | api/v1/events/{id} | write | events | Update event. |
| GET | api/v1/tickets/{id}/events | read | events | List events by ticket. |
| GET | api/v1/events/{id}/attachments | read | events attachments | List all attachments. |
| POST | api/v1/events/{id}/attachments | write | events attachments | Create an attachment. |
| DELETE | api/v1/events/{id}/attachments/{id} | write | events attachments | Delete an attachment. |
| GET | api/v1/events/{id}/comments | read | events comments | List all event comments. |
| POST | api/v1/events/{id}/comments | write | events comments | Create a event comment. |
| GET | api/v1/events/{id}/comments/{id} | read | events comments | Get a event comment. |
| PATCH | api/v1/events/{id}/comments/{id} | write | events comments | Update a event comment. |
| DELETE | api/v1/events/{id}/comments/{id} | write | events comments | Delete a event comment. |
| GET | api/v1/fields | read | fields | Get fields in a module. |
| GET | api/v1/fields/{id} | read | fields | Get a Field. |
| GET | api/v1/finance/invoices/{id}/tickets | read | finance | Get tickets for invoices. |
| GET | api/v1/groups/{id}/users | read | groups | List users in a group. |
| POST | api/v1/groups/{id}/users/add | write | groups | Add users to group. |
| POST | api/v1/groups/{id}/users/remove | write | groups | Remove users from group. |
| GET | api/v1/helpCenters | read | help center | Get Help Centers. |
| GET | api/v1/helpCenters/{id} | read | help center | Get Help Center. |
| GET | api/v1/im/bots | read | im bot | Get IM Bots. |
| GET | api/v1/im/bots/{id} | read | im bot | Get IM Bot. |
| GET | api/v1/im/channels | read | im channel | List Channels. |
| GET | api/v1/im/channels/{id} | read | im channel | Get a Channel. |
| GET | api/v1/im/metrics/agents | read | im metrics | Get Agents Metrics. |
| GET | api/v1/im/metrics/conversations/timeseries | read | im metrics | Get Conversation Time-Series Metrics. |
| GET | api/v1/im/metrics/messages/timeseries | read | im metrics | Get Message Time-Series Metrics. |
| GET | api/v1/im/metrics/payment/timeseries | read | im metrics | Get Payment Time-Series Metrics. |
| GET | api/v1/im/metrics/sessions/timeseries | read | im metrics | Get Session Metrics. |
| GET | api/v1/im/sessions/{id}/attachments/{id} | read | im session | Get Attachment Content. |
| GET | api/v1/jiraIssue/{id}/tickets | read | jira | Get Linked Tickets by Jira Issue Id. |
| GET | api/v1/kbCategories/breadCrumbTree | read | kb categories | Get Breadcrumb Details. |
| POST | api/v1/kbCategoryLogo | write | kb categories | Upload logo image. |
| GET | api/v1/kbRootCategories | read | kb categories | List root categories. |
| POST | api/v1/kbRootCategories | write | kb categories | Create root category. |
| GET | api/v1/kbRootCategories/categoryTreeByPermalink | read | kb categories | Get Category Tree by Permalink. |
| POST | api/v1/kbRootCategories/reorder | write | kb categories | Reorder Root Categories. |
| GET | api/v1/kbRootCategories/{id} | read | kb categories | Get root category. |
| GET | api/v1/kbRootCategories/{id}/categoryTree | read | kb categories | Get category tree. |
| POST | api/v1/kbRootCategories/{id}/kbSections | write | kb categories | Create Section under Root Category. |
| POST | api/v1/kbRootCategories/{id}/moderators/add | write | kb categories | Add moderators. |
| POST | api/v1/kbRootCategories/{id}/moderators/remove | write | kb categories | Remove moderators. |
| GET | api/v1/kbRootCategories/{id}/reviewOwners | read | kb categories | Get review owners. |
| POST | api/v1/kbRootCategories/{id}/reviewOwners/add | write | kb categories | Add review owner. |
| POST | api/v1/kbRootCategories/{id}/reviewOwners/remove | write | kb categories | Remove review owner. |
| GET | api/v1/kbRootCategories/{id}/sections | read | kb categories | Get Sections. |
| PATCH | api/v1/kbRootCategories/{id}/translations/{id} | write | kb categories | Update Root Category Translation. |
| GET | api/v1/kbRootCategories/{id}/translations/{id}/permalinks | read | kb categories | Get Root Category Permalinks. |
| POST | api/v1/kbRootCategories/{id}/translations/{id}/permalinks | write | kb categories | Update Root Category Permalinks. |
| POST | api/v1/kbRootCategories/{id}/translations/{id}/permalinks/add | write | kb categories | Create Root Category Permalink. |
| POST | api/v1/kbRootCategories/{id}/translations/{id}/permalinks/remove | write | kb categories | Delete Root Category Permalink. |
| GET | api/v1/kbRootCategories/{id}/users | read | kb categories | Get Category Users. |
| POST | api/v1/kbSections | write | kb categories | Create a section. |
| POST | api/v1/kbSections/reorder | write | kb categories | Reorder Sections. |
| GET | api/v1/kbSections/{id} | read | kb categories | Get a section. |
| PATCH | api/v1/kbSections/{id} | write | kb categories | Update a section. |
| POST | api/v1/kbSections/{id}/kbSections | write | kb categories | Create Section under Section. |
| GET | api/v1/kbSections/{id}/translations/{id}/permalinks | read | kb categories | Get Section Permalinks. |
| POST | api/v1/kbSections/{id}/translations/{id}/permalinks | write | kb categories | Update Section Permalinks. |
| POST | api/v1/kbSections/{id}/translations/{id}/permalinks/add | write | kb categories | Add a permalink to a section. |
| POST | api/v1/kbSections/{id}/translations/{id}/permalinks/remove | write | kb categories | Removes a permalink from a section translation. |
| GET | api/v1/articleTranslations/trashedTranslations | read | kb recycle bin | Get Trashed Article Translations. |
| GET | api/v1/articleTranslations/trashedTranslations/count | read | kb recycle bin | Get Trashed Article Translations Count. |
| POST | api/v1/articleTranslations/trashedTranslations/delete | write | kb recycle bin | Delete Trashed Article Translations. |
| POST | api/v1/articleTranslations/trashedTranslations/restore | write | kb recycle bin | Restore Trashed Article Translations. |
| GET | api/v1/kbCategory/trashedCategories | read | kb recycle bin | Get Trashed KB Categories. |
| GET | api/v1/kbCategory/trashedCategories/count | read | kb recycle bin | Get Trashed KB Categories Count. |
| GET | api/v1/kbComments/trashedComments | read | kb recycle bin | Get Trashed KB Comments. |
| GET | api/v1/kbComments/trashedComments/count | read | kb recycle bin | Get Trashed KB Comments Count. |
| POST | api/v1/kbComments/trashedComments/delete | write | kb recycle bin | Delete Trashed KB Comments. |
| POST | api/v1/kbComments/trashedComments/restore | write | kb recycle bin | Restore Trashed KB Comments. |
| GET | api/v1/labels/{id}/users | read | labels | List users under a label. |
| POST | api/v1/labels/{id}/users/add | write | labels | Assign label to users. |
| POST | api/v1/labels/{id}/users/remove | write | labels | Remove users under a label. |
| GET | api/v1/layouts | read | layouts | List Layouts. |
| GET | api/v1/layouts/standardLayoutFormat | read | layouts | Standard Layout Format. |
| GET | api/v1/layouts/{id} | read | layouts | Get Layout. |
| GET | api/v1/myForm | read | layouts | Get MyForm. |
| GET | api/v1/licenses/features | read | license | Get All License Feature Details. |
| GET | api/v1/licenses/plan | read | license | Get License Plan Details. |
| GET | api/v1/countries | read | locales | List all countries. |
| GET | api/v1/languages | read | locales | List all languages. |
| GET | api/v1/timeZones | read | locales | List all time zones. |
| GET | api/v1/departments/{id}/mailConfigurations | write | mail configurations | List department-level MailConfigurations. Kept out of read: returns the department’s mail server settings, which can include the SMTP password. |
| GET | api/v1/modules | read | modules | Get modules. |
| GET | api/v1/myAccessibleModules | read | modules | Get modules accessible to current user profile. |
| GET | api/v1/organizationModules | read | modules | Get Modules. |
| GET | api/v1/organizationModules/{id} | read | modules | Get Module. |
| GET | api/v1/emailFailureAlerts | read | notification | List email delivery failure alerts. |
| PATCH | api/v1/emailFailureAlerts | write | notification | Clear email delivery failure alerts. |
| GET | api/v1/myPendingApprovals | read | notification | Get my pending approvals. |
| GET | api/v1/customFieldCount | read | organization fields | Get Custom Field Count. |
| GET | api/v1/organizationFields | read | organization fields | Get organization fields in a module. |
| GET | api/v1/organizationFields/{id} | read | organization fields | Get Field. |
| GET | api/v1/organizationFields/{id}/criteriaReferences | read | organization fields | Get organization custom fields criteria references. |
| GET | api/v1/organizationFields/{id}/permissions | read | organization fields | Get Field Permissions. |
| GET | api/v1/accessibleOrganizations | read | organizations | Get accessible organizations. |
| GET | api/v1/organizations | read | organizations | Get all organizations. |
| GET | api/v1/organizations/{id} | read | organizations | Get organization. |
| GET | api/v1/organizations/{id}/favicon | read | organizations | Get organization favicon. |
| GET | api/v1/organizations/{id}/logo | read | organizations | Get organization logo. |
| GET | api/v1/tickets/{id}/pins | read | pinned conversations | Get pins of a ticket. |
| POST | api/v1/tickets/{id}/pins | write | pinned conversations | Create a pin on the ticket. |
| POST | api/v1/tickets/{id}/pins/unpin | write | pinned conversations | Unpin a ticket’s pin. |
| GET | api/v1/products/{id}/attachments | read | product attachments | List all attachments. |
| POST | api/v1/products/{id}/attachments | write | product attachments | Create an attachment. |
| DELETE | api/v1/products/{id}/attachments/{id} | write | product attachments | Delete an attachment. |
| GET | api/v1/products | read | products | List products. |
| POST | api/v1/products | write | products | Create product. |
| POST | api/v1/products/moveToTrash | write | products | Move Products to trash. |
| GET | api/v1/products/searchDuplicates | read | products | Search for duplicate records. |
| GET | api/v1/products/{id} | read | products | Get product. |
| PATCH | api/v1/products/{id} | write | products | Update product. |
| GET | api/v1/products/{id}/accounts | read | products | List accounts associated with product. |
| POST | api/v1/products/{id}/associateAccounts | write | products | Associate accounts with a product. |
| POST | api/v1/products/{id}/associateContacts | write | products | Associate contacts with a product. |
| GET | api/v1/products/{id}/contacts | read | products | List contacts associated with product. |
| GET | api/v1/products/{id}/tickets | read | products | List tickets by products. |
| GET | api/v1/lightAgentProfile | read | profiles | Get light agent profile. |
| GET | api/v1/myProfile | read | profiles | Get my profile details. |
| GET | api/v1/myProfilePermissions | read | profiles | Get my profile permissions. |
| GET | api/v1/profiles | read | profiles | List profiles. |
| GET | api/v1/profiles/count | read | profiles | Get profile count. |
| GET | api/v1/profiles/{id} | read | profiles | Get profile. |
| GET | api/v1/profiles/{id}/agents | read | profiles | List agents by profile. |
| GET | api/v1/personalRole | read | roles | Get personal role. |
| GET | api/v1/roles | read | roles | List roles. |
| GET | api/v1/roles/count | read | roles | Get role count. |
| GET | api/v1/roles/{id} | read | roles | Get role. |
| GET | api/v1/roles/{id}/agents | read | roles | List agents by role. |
| GET | api/v1/rolesByIds | read | roles | List roles by role IDs. |
| GET | api/v1/accounts/search | read | search | Search Accounts. |
| GET | api/v1/activities/search | read | search | Search Activities. |
| GET | api/v1/articles/search | read | search | Search Articles. |
| GET | api/v1/calls/search | read | search | Search Calls. |
| GET | api/v1/contacts/search | read | search | Search Contacts. |
| GET | api/v1/events/search | read | search | Search Events. |
| GET | api/v1/products/search | read | search | Search Products. |
| GET | api/v1/search | read | search | Search across modules. |
| GET | api/v1/tasks/search | read | search | Search Tasks. |
| GET | api/v1/tickets/search | read | search | Search Tickets. |
| GET | api/v1/{id}/search | read | search | Search  Records. |
| GET | api/v1/reports/staticReports/agentAvailability | read | static reports | Get Agent Availability Static Report. |
| GET | api/v1/reports/staticReports/agentPerformanceReport | read | static reports | Get Agent Performance Static Report. |
| GET | api/v1/reports/staticReports/incomingThreads | read | static reports | Get Incoming Threads Static Report. |
| GET | api/v1/reports/staticReports/lifeCycleReport | read | static reports | Get LifeCycle Static Report. |
| GET | api/v1/reports/staticReports/reopenTickets | read | static reports | Get Reopened Tickets Static Report. |
| GET | api/v1/reports/staticReports/resolutionTime | read | static reports | Get Resolution Time Static Report. |
| GET | api/v1/reports/staticReports/responseTime | read | static reports | Get Response Time Static Report. |
| GET | api/v1/reports/staticReports/slaReports | read | static reports | Get SLA Static Report. |
| GET | api/v1/reports/staticReports/stagingReports | read | static reports | Get Ticket Staging Static Report. |
| GET | api/v1/tasks/{id}/timeEntry | read | task time entry | List Task Time Entries. |
| POST | api/v1/tasks/{id}/timeEntry | write | task time entry | Add a Task Time Entry. |
| GET | api/v1/tasks/{id}/timeEntry/{id} | read | task time entry | Get a Task Time Entry. |
| PATCH | api/v1/tasks/{id}/timeEntry/{id} | write | task time entry | Update a Task Time Entry. |
| DELETE | api/v1/tasks/{id}/timeEntry/{id} | write | task time entry | Delete a Task Time Entry. |
| GET | api/v1/tasks/{id}/timeEntrySummation | read | task time entry | Get summation of Task Time Entries. |
| GET | api/v1/tasks/{id}/timer | read | task timer | Get Task Timer. |
| POST | api/v1/tasks/{id}/timer | write | task timer | Performs Task Timer actions. |
| GET | api/v1/tasks | read | tasks | List tasks. |
| POST | api/v1/tasks | write | tasks | Create task. |
| GET | api/v1/tasks/count | read | tasks | List all tasks count. |
| POST | api/v1/tasks/moveToTrash | write | tasks | Delete tasks. |
| POST | api/v1/tasks/updateMany | write | tasks | Update many tasks. |
| GET | api/v1/tasks/{id} | read | tasks | Get task. |
| PATCH | api/v1/tasks/{id} | write | tasks | Update task. |
| GET | api/v1/tickets/{id}/tasks | read | tasks | List tasks by ticket. |
| GET | api/v1/tasks/{id}/attachments | read | tasks attachments | List Task attachments. |
| POST | api/v1/tasks/{id}/attachments | write | tasks attachments | Create Task attachment. |
| DELETE | api/v1/tasks/{id}/attachments/{id} | write | tasks attachments | Delete Task attachment. |
| GET | api/v1/tasks/{id}/comments | read | tasks comments | List all task comments. |
| POST | api/v1/tasks/{id}/comments | write | tasks comments | Create a task comment. |
| GET | api/v1/tasks/{id}/comments/{id} | read | tasks comments | Get a task comment. |
| PATCH | api/v1/tasks/{id}/comments/{id} | write | tasks comments | Update a task comment. |
| DELETE | api/v1/tasks/{id}/comments/{id} | write | tasks comments | Delete a task comment. |
| GET | api/v1/agents/{id}/teams | read | teams | List associated teams of agent. |
| GET | api/v1/departments/{id}/teams | read | teams | List teams in department. |
| GET | api/v1/roles/{id}/teams | read | teams | List associated teams for a role. |
| GET | api/v1/teams | read | teams | List teams from all associated departments. |
| GET | api/v1/teams/{id} | read | teams | Get team. |
| GET | api/v1/teams/{id}/associables | read | teams | List associable teams. |
| GET | api/v1/teams/{id}/members | read | teams | List details of team members. |
| GET | api/v1/tickets/{id}/conversations | read | threads | List conversations. |
| POST | api/v1/tickets/{id}/draftReply | write | threads | Draft Email Reply. |
| PATCH | api/v1/tickets/{id}/draftReply/{id} | write | threads | Update Draft. |
| GET | api/v1/tickets/{id}/latestThread | read | threads | Get Latest thread. |
| POST | api/v1/tickets/{id}/sendReply | write | threads | Send Reply via Integrated Custom Channels. |
| GET | api/v1/tickets/{id}/threads | read | threads | List all threads. |
| GET | api/v1/tickets/{id}/threads/{id} | read | threads | Get a thread. |
| DELETE | api/v1/tickets/{id}/threads/{id}/attachments/{id} | write | threads | Delete attachment. |
| GET | api/v1/tickets/{id}/threads/{id}/originalContent | read | threads | Get Original Mail Content. |
| POST | api/v1/tickets/{id}/threads/{id}/sendForReview | write | threads | Send For Review. |
| GET | api/v1/tickets/{id}/approvals | read | ticket approvals | List approvals. |
| POST | api/v1/tickets/{id}/approvals | write | ticket approvals | Create approval. |
| GET | api/v1/tickets/{id}/approvals/{id} | read | ticket approvals | Get approval. |
| PATCH | api/v1/tickets/{id}/approvals/{id} | write | ticket approvals | Update approval. |
| GET | api/v1/tickets/{id}/attachments | read | ticket attachments | List ticket attachments. |
| POST | api/v1/tickets/{id}/attachments | write | ticket attachments | Create Ticket attachment. |
| PATCH | api/v1/tickets/{id}/attachments/{id} | write | ticket attachments | Update Ticket attachment. |
| DELETE | api/v1/tickets/{id}/attachments/{id} | write | ticket attachments | Delete Ticket attachment. |
| GET | api/v1/ticketsCount | read | ticket count | Get ticket count. |
| GET | api/v1/ticketsCountByFieldValues | read | ticket count | Get ticket count by field. |
| POST | api/v1/tickets/{id}/addFollowers | write | ticket followers | Add ticket followers. |
| GET | api/v1/tickets/{id}/followers | read | ticket followers | Get ticket followers. |
| POST | api/v1/tickets/{id}/removeFollowers | write | ticket followers | Remove ticket followers. |
| GET | api/v1/recentTicketTags | read | ticket tags | List recent tags. |
| POST | api/v1/recentTicketTags/{id} | write | ticket tags | Update recent tags. |
| GET | api/v1/tags/search | read | ticket tags | Search tags. |
| PUT | api/v1/tags/{id} | write | ticket tags | Rename Tag. |
| DELETE | api/v1/tags/{id} | write | ticket tags | Delete Tag. |
| PATCH | api/v1/tags/{id}/replace | write | ticket tags | Replace the specified tags. |
| GET | api/v1/tags/{id}/tickets | read | ticket tags | List tickets by tag. |
| GET | api/v1/tags/{id}/ticketsCount | read | ticket tags | Get ticket count by tag. |
| GET | api/v1/ticketTags | read | ticket tags | List ticket tags. |
| POST | api/v1/tickets/{id}/associateTag | write | ticket tags | Associate Tag. |
| POST | api/v1/tickets/{id}/dissociateTag | write | ticket tags | Dissociate Tag. |
| GET | api/v1/tickets/{id}/tags | read | ticket tags | List tags in a ticket. |
| GET | api/v1/tickets/{id}/timeEntry | read | ticket time entry | List Ticket Time Entries. |
| POST | api/v1/tickets/{id}/timeEntry | write | ticket time entry | Add Ticket Time Entry. |
| GET | api/v1/tickets/{id}/timeEntry/{id} | read | ticket time entry | Get Ticket Time Entry. |
| PATCH | api/v1/tickets/{id}/timeEntry/{id} | write | ticket time entry | Update Ticket Time Entry. |
| DELETE | api/v1/tickets/{id}/timeEntry/{id} | write | ticket time entry | Delete Ticket Time Entry. |
| GET | api/v1/tickets/{id}/timeEntryByBillingType | read | ticket time entry | Get Ticket Time Entries by Billing Type. |
| GET | api/v1/tickets/{id}/timeEntrySummation | read | ticket time entry | Get summation of Ticket Time Entries. |
| GET | api/v1/tickets/{id}/timer | read | ticket timer | Get Ticket Timer. |
| POST | api/v1/tickets/{id}/timer | write | ticket timer | Performs Ticket Timer actions. |
| GET | api/v1/agentsTicketsCount | read | tickets | Get Agents Tickets Count. |
| GET | api/v1/associatedTickets | read | tickets | Get Agent-followed Tickets. |
| POST | api/v1/closeTickets | write | tickets | Close Tickets. |
| GET | api/v1/ticketQueueView/count | read | tickets | List all ticketQueueView count. |
| GET | api/v1/tickets | read | tickets | Get Tickets. |
| POST | api/v1/tickets | write | tickets | Create Ticket. |
| GET | api/v1/tickets/archivedTickets | read | tickets | Get Archived Tickets. |
| POST | api/v1/tickets/markSpam | write | tickets | Mark Tickets as Spam. |
| POST | api/v1/tickets/moveToTrash | write | tickets | Delete Tickets. |
| POST | api/v1/tickets/updateMany | write | tickets | Update Field in Multiple Tickets. |
| GET | api/v1/tickets/{id} | read | tickets | Get Ticket. |
| PATCH | api/v1/tickets/{id} | write | tickets | Update Ticket. |
| GET | api/v1/tickets/{id}/History | read | tickets | Get Ticket History. |
| GET | api/v1/tickets/{id}/articleSuggestion | read | tickets | Get Suggested Help Articles for Ticket. |
| POST | api/v1/tickets/{id}/executeSkillbasedAssignment | write | tickets | Execute Skill Based Ticket Assignment. |
| POST | api/v1/tickets/{id}/markAsRead | write | tickets | Mark Ticket as Read. |
| POST | api/v1/tickets/{id}/markAsUnRead | write | tickets | Mark Ticket as Unread. |
| POST | api/v1/tickets/{id}/merge | write | tickets | Merge Tickets. |
| POST | api/v1/tickets/{id}/move | write | tickets | Move Ticket. |
| POST | api/v1/tickets/{id}/recalculateSkills | write | tickets | Recalculate Ticket Skills. |
| GET | api/v1/tickets/{id}/resolution | read | tickets | Get Ticket Resolution. |
| PATCH | api/v1/tickets/{id}/resolution | write | tickets | Update Ticket Resolution. |
| DELETE | api/v1/tickets/{id}/resolution | write | tickets | Delete Ticket Resolution. |
| GET | api/v1/tickets/{id}/resolutionHistory | read | tickets | Get Ticket Resolution History. |
| POST | api/v1/tickets/{id}/threads/{id}/split | write | tickets | Split Tickets. |
| GET | api/v1/tickets/{id}/comments | read | tickets comments | List all ticket comments. |
| POST | api/v1/tickets/{id}/comments | write | tickets comments | Create ticket comment. |
| GET | api/v1/tickets/{id}/comments/{id} | read | tickets comments | Get ticket comment. |
| PATCH | api/v1/tickets/{id}/comments/{id} | write | tickets comments | Update ticket comment. |
| DELETE | api/v1/tickets/{id}/comments/{id} | write | tickets comments | Delete ticket comment. |
| GET | api/v1/tickets/{id}/comments/{id}/history | read | tickets comments | Get a ticket comment history. |
| GET | api/v1/users | read | users | List help center users. |
| GET | api/v1/users/{id} | read | users | Get details of user. |
| PATCH | api/v1/users/{id} | write | users | Update details of user. |
| POST | api/v1/users/{id}/anonymize | write | users | Anonymize user. |
| POST | api/v1/users/{id}/badges/associate | write | users | Add Badges to a user. |
| POST | api/v1/users/{id}/badges/dissociate | write | users | Remove Badges from user. |
| GET | api/v1/users/{id}/groups | read | users | List user groups. |
| POST | api/v1/users/{id}/groups/associate | write | users | Add user to groups. |
| POST | api/v1/users/{id}/groups/dissociate | write | users | Remove user from groups. |
| GET | api/v1/users/{id}/labels | read | users | List labels of user. |
| POST | api/v1/users/{id}/labels/assign | write | users | Assign labels to user. |
| POST | api/v1/users/{id}/labels/remove | write | users | Remove labels from user. |
| GET | api/v1/lastAccessedView | read | views | Get Last Accessed View. |
| GET | api/v1/views | read | views | List Views. |
