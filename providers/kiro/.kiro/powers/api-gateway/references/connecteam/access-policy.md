# Connecteam access policy

An access policy limits which endpoints Connecteam connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/connecteam#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Connecteam: its 68 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create connecteam --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "me"},
    {"method": "GET", "path": "assets/v1/asset/{id}"},
    {"method": "POST", "path": "attachments/v1/files/download-url"},
    {"method": "GET", "path": "attachments/v1/files/{id}"},
    {"method": "GET", "path": "time-clock/breadcrumbs/v1/report/{id}"},
    {"method": "GET", "path": "time-clock/breadcrumbs/v1/report/{id}/download"},
    {"method": "GET", "path": "chat/v1/conversations"},
    {"method": "GET", "path": "company-policies/v1/pay-rule-policies"},
    {"method": "GET", "path": "company-policies/v1/pay-rule-policies/{id}/assignments"},
    {"method": "GET", "path": "company-policies/v1/pay-rules"},
    {"method": "GET", "path": "company-policies/v1/scheduling-rule-policies"},
    {"method": "GET", "path": "company-policies/v1/scheduling-rule-policies/{id}/assignments"},
    {"method": "GET", "path": "company-policies/v1/users/{id}/scheduling-rule-policies"},
    {"method": "GET", "path": "company-policies/v1/users/{id}/working-hours"},
    {"method": "GET", "path": "company-policies/v1/working-hours-policies"},
    {"method": "GET", "path": "daily-info/v1/daily-note/{id}"},
    {"method": "GET", "path": "documents/v1/documents"},
    {"method": "GET", "path": "documents/v1/user-documents"},
    {"method": "GET", "path": "forms/v1/forms"},
    {"method": "GET", "path": "forms/v1/forms/{id}"},
    {"method": "GET", "path": "forms/v1/forms/{id}/form-submissions"},
    {"method": "GET", "path": "forms/v1/forms/{id}/form-submissions/{id}"},
    {"method": "GET", "path": "forms/v1/forms/{id}/questions/{id}"},
    {"method": "GET", "path": "jobs/v1/custom-fields"},
    {"method": "GET", "path": "jobs/v1/jobs"},
    {"method": "GET", "path": "jobs/v1/jobs/{id}"},
    {"method": "GET", "path": "onboarding/v1/packs"},
    {"method": "GET", "path": "onboarding/v1/packs/{id}/assignments"},
    {"method": "GET", "path": "pay-rates/v1/pay-rates"},
    {"method": "GET", "path": "publishers/v1/publishers"},
    {"method": "GET", "path": "sales/v1/daily-sales"},
    {"method": "GET", "path": "sales/v1/locations"},
    {"method": "GET", "path": "scheduler/v1/schedulers"},
    {"method": "GET", "path": "scheduler/v1/schedulers/user-unavailability"},
    {"method": "GET", "path": "scheduler/v1/schedulers/{id}/custom-fields"},
    {"method": "GET", "path": "scheduler/v1/schedulers/{id}/shift-layers"},
    {"method": "GET", "path": "scheduler/v1/schedulers/{id}/shift-layers/{id}/values"},
    {"method": "GET", "path": "scheduler/v1/schedulers/{id}/shifts"},
    {"method": "GET", "path": "scheduler/v1/schedulers/{id}/shifts/auto-assign/{id}"},
    {"method": "GET", "path": "scheduler/v1/schedulers/{id}/shifts/{id}"},
    {"method": "GET", "path": "scheduler/v1/schedulers/{id}/unavailabilities"},
    {"method": "GET", "path": "scheduler/v2/schedulers/user-unavailability"},
    {"method": "GET", "path": "scheduler/v2/schedulers/{id}/shifts"},
    {"method": "GET", "path": "scheduler/v2/schedulers/{id}/shifts/auto-assign/{id}"},
    {"method": "GET", "path": "scheduler/v2/schedulers/{id}/shifts/{id}"},
    {"method": "GET", "path": "tasks/v1/taskboards"},
    {"method": "GET", "path": "tasks/v1/taskboards/{id}/labels"},
    {"method": "GET", "path": "tasks/v1/taskboards/{id}/tasks"},
    {"method": "GET", "path": "tasks/v1/taskboards/{id}/tasks/{id}/sub-tasks"},
    {"method": "GET", "path": "time-clock/v1/time-clocks"},
    {"method": "GET", "path": "time-clock/v1/time-clocks/{id}/geofences"},
    {"method": "GET", "path": "time-clock/v1/time-clocks/{id}/geofences/{id}"},
    {"method": "GET", "path": "time-clock/v1/time-clocks/{id}/manual-breaks"},
    {"method": "GET", "path": "time-clock/v1/time-clocks/{id}/shift-attachments"},
    {"method": "GET", "path": "time-clock/v1/time-clocks/{id}/time-activities"},
    {"method": "GET", "path": "time-clock/v1/time-clocks/{id}/timesheet"},
    {"method": "GET", "path": "time-off/v1/policy-types"},
    {"method": "GET", "path": "time-off/v1/policy-types/{id}/balances"},
    {"method": "GET", "path": "time-off/v1/requests"},
    {"method": "GET", "path": "users/v1/custom-field-categories"},
    {"method": "GET", "path": "users/v1/custom-fields"},
    {"method": "GET", "path": "users/v1/custom-fields/{id}/options"},
    {"method": "GET", "path": "users/v1/pending-users"},
    {"method": "GET", "path": "users/v1/performance-indicators"},
    {"method": "GET", "path": "users/v1/smart-group-segments"},
    {"method": "GET", "path": "users/v1/smart-groups"},
    {"method": "GET", "path": "users/v1/users"},
    {"method": "GET", "path": "users/v1/users/{id}/assignments"}
  ],
  "deny": []
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/connecteam#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The Connecteam endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | me | read | account | Retrieve the account information. |
| GET | assets/v1/asset/{id} | read | assets | Retrieve all metadata associated with a specified asset. |
| PUT | attachments/v1/files/complete-upload/{id} | write | attachments | Finalizes the upload process for the attachment identified by the fileId. |
| POST | attachments/v1/files/download-url | read | attachments | Generates a time limited URL for downloading a file. |
| POST | attachments/v1/files/generate-upload-url | write | attachments | Generates a pre-signed URL that can be used to securely upload an attachment to the cloud. |
| GET | attachments/v1/files/{id} | read | attachments | Retrieve detailed information about a previously uploaded attachment identified by the fileId. |
| POST | time-clock/breadcrumbs/v1/report | write | breadcrumbs | Initiate a breadcrumbs report for a specific date. |
| GET | time-clock/breadcrumbs/v1/report/{id} | read | breadcrumbs | Get the status of a breadcrumbs report task. |
| GET | time-clock/breadcrumbs/v1/report/{id}/download | read | breadcrumbs | Stream the breadcrumbs JSON report directly from S3. |
| GET | chat/v1/conversations | read | chat | Retrieves a list of team chats and/or channels associated with the account. |
| POST | chat/v1/conversations | write | chat | Creates a team chat or channel as the authenticated user. |
| POST | chat/v1/conversations/privateMessage/{id} | write | chat | Send a private message to a specified user within the account. |
| POST | chat/v1/conversations/{id}/message | write | chat | Sends a new message to a specific chat, whether it’s channel or a team chat. |
| GET | company-policies/v1/pay-rule-policies | read | company policies | Retrieve a list of policies associated with the account. |
| GET | company-policies/v1/pay-rule-policies/{id}/assignments | read | company policies | Retrieve all assignments for a specific pay rule policy that are in effect on the given date. |
| PUT | company-policies/v1/pay-rule-policies/{id}/assignments | write | company policies | Assign user to specified pay rule policy. |
| DELETE | company-policies/v1/pay-rule-policies/{id}/assignments/{id} | write | company policies | Remove a specific assignment from a pay rule policy. |
| PUT | company-policies/v1/pay-rule-policies/{id}/pay-rules/{id} | write | company policies | Add an existing pay rule to the specified pay rule policy. |
| DELETE | company-policies/v1/pay-rule-policies/{id}/pay-rules/{id} | write | company policies | Remove a pay rule from the specified pay rule policy. |
| GET | company-policies/v1/pay-rules | read | company policies | Retrieve a list of pay rules associated with the account. |
| GET | company-policies/v1/scheduling-rule-policies | read | company policies | Retrieve a list of scheduling rule policies associated with the account. |
| DELETE | company-policies/v1/scheduling-rule-policies/{id} | write | company policies | Delete a scheduling rule policy and all its assignments. |
| GET | company-policies/v1/scheduling-rule-policies/{id}/assignments | read | company policies | Retrieve all assignments for a specific scheduling rule policy. |
| PUT | company-policies/v1/scheduling-rule-policies/{id}/assignments | write | company policies | Assign one or more users to the specified scheduling rule policy. |
| GET | company-policies/v1/users/{id}/scheduling-rule-policies | read | company policies | Retrieve the scheduling rule policies assigned to a user, including employee-profile custom rules. |
| GET | company-policies/v1/users/{id}/working-hours | read | company policies | Retrieve the working hours assigned to a user. |
| PUT | company-policies/v1/users/{id}/working-hours | write | company policies | Create or replace custom working hours for a user. |
| DELETE | company-policies/v1/users/{id}/working-hours | write | company policies | Remove custom working hours for a user. |
| GET | company-policies/v1/working-hours-policies | read | company policies | Retrieve shared working hours policies for the account, including disabled policies. |
| PUT | company-policies/v1/working-hours-policies/{id}/assignments | write | company policies | Assign users to the specified working hours policy. |
| DELETE | company-policies/v1/working-hours-policies/{id}/assignments/{id} | write | company policies | Remove a user's assignment to this working hours policy. |
| GET | daily-info/v1/daily-note/{id} | read | dailynote | Get a single note by its unique identifier. |
| PUT | daily-info/v1/daily-note/{id} | write | dailynote | Update a single note by its unique identifier. |
| DELETE | daily-info/v1/daily-note/{id} | write | dailynote | Delete a single note by its unique identifier. |
| POST | daily-info/v1/daily-notes | write | dailynote | Create a note under a specified schedule for a specific date. |
| GET | documents/v1/documents | read | documents | Retrieve the document templates the caller is authorized to view, with each document's type and expiration configuration. |
| GET | documents/v1/user-documents | read | documents | Retrieve which documents are assigned to which users, through document packs the caller is authorized to view, together with each user's status on each document. |
| PUT | documents/v1/users/{id}/documents/{id}/entry | write | documents | Upload a document entry for a user against a specified document. |
| GET | forms/v1/forms | read | forms | Retrieve a list of forms associated with the account. |
| GET | forms/v1/forms/{id} | read | forms | Retrieve single form information by its unique ID. |
| GET | forms/v1/forms/{id}/form-submissions | read | forms | Retrieve a list of form submissions by form ID. |
| GET | forms/v1/forms/{id}/form-submissions/{id} | read | forms | Retrieve a single form submission by form submission ID. |
| PUT | forms/v1/forms/{id}/form-submissions/{id} | write | forms | Update a single form submission by form submission ID. |
| GET | forms/v1/forms/{id}/questions/{id} | read | forms | Retrieve the list of selectable options for a dropdown-type question within a specified form. |
| POST | forms/v1/forms/{id}/questions/{id} | write | forms | Add a new value option under a specified question. |
| PUT | forms/v1/forms/{id}/questions/{id}/options/{id} | write | forms | Update the label of an existing option in a dropdown-type question within a specified form. |
| DELETE | forms/v1/forms/{id}/questions/{id}/options/{id} | write | forms | Delete an existing selectable option from a dropdown-type question within a specified form. |
| GET | jobs/v1/custom-fields | read | jobs | Retrieves all resource custom fields associated with the account. |
| GET | jobs/v1/jobs | read | jobs | Get a list of job objects relevant to instance id (scheduler id or time clock id). |
| POST | jobs/v1/jobs | write | jobs | Create individual or multiple jobs under a specified scheduler. |
| GET | jobs/v1/jobs/{id} | read | jobs | Retrieve a single job information by its unique ID. |
| PUT | jobs/v1/jobs/{id} | write | jobs | Update a single job by its unique identifier. |
| DELETE | jobs/v1/jobs/{id} | write | jobs | Delete a single job or sub-job by its unique identifier. |
| GET | onboarding/v1/packs | read | onboarding | Retrieve all onboarding packs for the company. |
| GET | onboarding/v1/packs/{id}/assignments | read | onboarding | Retrieve all user assignments for a specific onboarding pack. |
| POST | onboarding/v1/packs/{id}/assignments | write | onboarding | Assign one or more users to a specific onboarding pack. |
| GET | pay-rates/v1/pay-rates | read | pay rates | Retrieves pay rate information for one or more users within your organization. |
| PUT | pay-rates/v1/pay-rates | write | pay rates | Creates or updates pay rates for one or more users. |
| DELETE | pay-rates/v1/pay-rates/users/{id}/{id} | write | pay rates | Deletes a specific pay rate entry for a user. |
| GET | publishers/v1/publishers | read | publishers | Retrieves a list of custom publishers associated with the account. |
| GET | sales/v1/daily-sales | read | sales | Retrieve daily sales totals per location for a date range. |
| GET | sales/v1/locations | read | sales | Retrieve a list of locations associated with the account. |
| POST | sales/v1/locations | write | sales | Create a new location entity, which can be used to sync sales data with third-party systems. |
| PUT | sales/v1/locations/{id}/daily-sales | write | sales | Set projected sales for a single location for one or more days in a single request. |
| POST | sales/v1/transactions | write | sales | Create new sale transactions for specified locations. |
| DELETE | sales/v1/transactions | write | sales | Delete transactions within a specified time period. |
| DELETE | sales/v1/transactions/{id} | write | sales | Delete single transaction by its ID. |
| GET | scheduler/v1/schedulers | read | schedule | Retrieve a list of schedulers associated with the account. |
| GET | scheduler/v1/schedulers/user-unavailability | read | schedule | Retrieve a list of user unavailabilities, approved time-off requests and assigned shifts. |
| GET | scheduler/v1/schedulers/{id}/custom-fields | read | schedule | Retrieves all shift custom fields associated with the scheduler. |
| GET | scheduler/v1/schedulers/{id}/shift-layers | read | schedule | Retrieve a list of shift layers under a specified schedule. |
| GET | scheduler/v1/schedulers/{id}/shift-layers/{id}/values | read | schedule | Retrieve the possible values of a shift layer. |
| GET | scheduler/v1/schedulers/{id}/shifts | read | schedule | Retrieve a list of shifts under a specific schedule. |
| POST | scheduler/v1/schedulers/{id}/shifts | write | schedule | Create single or multiple shifts under a specific schedule. |
| PUT | scheduler/v1/schedulers/{id}/shifts | write | schedule | Update single or multiple shifts under a specific schedule. |
| DELETE | scheduler/v1/schedulers/{id}/shifts | write | schedule | Delete single or multiple shifts in a specified schedule. |
| POST | scheduler/v1/schedulers/{id}/shifts/auto-assign | write | schedule | Initiate a request to auto-assign shifts by their IDs. |
| GET | scheduler/v1/schedulers/{id}/shifts/auto-assign/{id} | read | schedule | Retrieve the status of an auto-assign request using its unique request ID. |
| GET | scheduler/v1/schedulers/{id}/shifts/{id} | read | schedule | Retrieve single shift information by its unique ID. |
| DELETE | scheduler/v1/schedulers/{id}/shifts/{id} | write | schedule | Delete a single shift by its unique ID. |
| GET | scheduler/v1/schedulers/{id}/unavailabilities | read | schedule | Retrieve a list of unavailabilities under a specific schedule filtered by date range. |
| POST | scheduler/v1/schedulers/{id}/unavailability | write | schedule | Create a single unavailability in the specified schedule for a designated user on a given date. |
| DELETE | scheduler/v1/schedulers/{id}/unavailability/{id} | write | schedule | Delete existing unavailability by its unavailability ID. |
| GET | scheduler/v2/schedulers/user-unavailability | read | schedule | Retrieve a list of user unavailabilities, approved time-off requests and assigned shifts. |
| GET | scheduler/v2/schedulers/{id}/shifts | read | schedule | Retrieve a list of shifts under a specific schedule. |
| POST | scheduler/v2/schedulers/{id}/shifts | write | schedule | Create single or multiple shifts under a specific schedule. |
| PUT | scheduler/v2/schedulers/{id}/shifts | write | schedule | Update single or multiple shifts under a specific schedule. |
| DELETE | scheduler/v2/schedulers/{id}/shifts | write | schedule | Delete single or multiple shifts in a specified schedule. |
| POST | scheduler/v2/schedulers/{id}/shifts/auto-assign | write | schedule | Initiate a request to auto-assign shifts by their IDs. |
| GET | scheduler/v2/schedulers/{id}/shifts/auto-assign/{id} | read | schedule | Retrieve the status of an auto-assign request using its unique request ID. |
| GET | scheduler/v2/schedulers/{id}/shifts/{id} | read | schedule | Retrieve single shift information by its unique ID. |
| DELETE | scheduler/v2/schedulers/{id}/shifts/{id} | write | schedule | Delete a single shift by its unique ID. |
| GET | settings/v1/webhooks | write | settings | Retrieves a list of webhook settings associated with the account. Kept out of read: returns webhook destination URLs, which often work as secrets. |
| POST | settings/v1/webhooks | write | settings | Create individual webhook settings under specified details. |
| GET | settings/v1/webhooks/{id} | write | settings | Retrieve single webhook information by its unique ID. Kept out of read: returns the webhook destination URL, which often works as a secret. |
| PUT | settings/v1/webhooks/{id} | write | settings | Update an existing webhook settings by its unique ID. |
| DELETE | settings/v1/webhooks/{id} | write | settings | Delete a single webhook configuration by its unique ID. |
| GET | tasks/v1/taskboards | read | tasks | Retrieve a list of task boards associated with the account. |
| GET | tasks/v1/taskboards/{id}/labels | read | tasks | Retrieve a list of task labels associated with the account. |
| GET | tasks/v1/taskboards/{id}/tasks | read | tasks | Retrieves a list of tasks under a specified task board. |
| POST | tasks/v1/taskboards/{id}/tasks | write | tasks | Create quick task for specified users by their ID, detailing information such as title, due date and description. |
| PUT | tasks/v1/taskboards/{id}/tasks/{id} | write | tasks | Update a quick task under a specified task board. |
| DELETE | tasks/v1/taskboards/{id}/tasks/{id} | write | tasks | Delete quick task under a specified task board. |
| GET | tasks/v1/taskboards/{id}/tasks/{id}/sub-tasks | read | tasks | Retrieve a list of sub-tasks under a specified parent task. |
| POST | tasks/v1/taskboards/{id}/tasks/{id}/sub-tasks | write | tasks | Create a single sub-task under a specified parent task. |
| PUT | tasks/v1/taskboards/{id}/tasks/{id}/sub-tasks/{id} | write | tasks | Update a single sub-task under a specified parent task. |
| DELETE | tasks/v1/taskboards/{id}/tasks/{id}/sub-tasks/{id} | write | tasks | Delete a single sub-task under a specified parent task. |
| GET | time-clock/v1/time-clocks | read | time clock | Retrieve a list of time clocks associated with the account. |
| POST | time-clock/v1/time-clocks/{id}/clock-in | write | time clock | Record the start time for the work period of an employee. |
| POST | time-clock/v1/time-clocks/{id}/clock-out | write | time clock | Record the end time for the work period of an employee. |
| GET | time-clock/v1/time-clocks/{id}/geofences | read | time clock | Get all geofences for a specified time clock. |
| POST | time-clock/v1/time-clocks/{id}/geofences | write | time clock | Create one or more geofences for the specified time clock. |
| GET | time-clock/v1/time-clocks/{id}/geofences/{id} | read | time clock | Get a geofence site under a specified time clock. |
| DELETE | time-clock/v1/time-clocks/{id}/geofences/{id} | write | time clock | Delete a geofence site under a specified time clock. |
| GET | time-clock/v1/time-clocks/{id}/manual-breaks | read | time clock | Get multiple manual breaks of a time clock. |
| POST | time-clock/v1/time-clocks/{id}/manual-breaks/clock-out | write | time clock | End the currently open manual break for an employee. |
| POST | time-clock/v1/time-clocks/{id}/manual-breaks/{id}/clock-in | write | time clock | Start a manual break for an employee. |
| GET | time-clock/v1/time-clocks/{id}/shift-attachments | read | time clock | Get shift attachments of a time clock. |
| GET | time-clock/v1/time-clocks/{id}/time-activities | read | time clock | Retrieve a list of time activities in under a specified time clock. |
| POST | time-clock/v1/time-clocks/{id}/time-activities | write | time clock | Create multiple time activities in a time clock. |
| PUT | time-clock/v1/time-clocks/{id}/time-activities | write | time clock | Update time activities for users assigned to a specific time clock. |
| DELETE | time-clock/v1/time-clocks/{id}/time-activities/{id} | write | time clock | Deletes a single time activity (a punch shift or a manual break) from a specified time clock. |
| GET | time-clock/v1/time-clocks/{id}/timesheet | read | time clock | Retrieves detailed work records for each employee within a specified date range. |
| PUT | time-clock/v1/time-clocks/{id}/users/{id}/lock-days | write | time clock | Locks or unlocks one or more calendar days for a specific user on a given Time Clock. |
| GET | time-off/v1/policy-types | read | time off | Retrieve a list of policy types associated with the account. |
| GET | time-off/v1/policy-types/{id}/balances | read | time off | Retrieve a list of user time-off balances within a policy type. |
| PUT | time-off/v1/policy-types/{id}/balances/{id} | write | time off | Update user time-off balance within a policy type. |
| GET | time-off/v1/requests | read | time off | Retrieve a paginated list of time-off requests whose date range overlaps the requested window, with optional filtering by employees and statuses. |
| POST | time-off/v1/requests | write | time off | Create a new time-off request for a user under a specified policy. |
| PUT | time-off/v1/requests/{id} | write | time off | Update an existing time-off request. |
| PUT | time-off/v1/time-off-policies/{id}/assignments | write | time off | Assign user to specified time-off policy. |
| POST | users/v1/admins | write | users | Promote an existing user to an admin. |
| GET | users/v1/custom-field-categories | read | users | Retrieves all custom fields categories associated with the account. |
| GET | users/v1/custom-fields | read | users | Retrieves all custom fields associated with the account. |
| POST | users/v1/custom-fields | write | users | Create individual or multiple custom fields associated with the account under a specific category. |
| PUT | users/v1/custom-fields | write | users | Update custom fields settings by their unique ID. |
| DELETE | users/v1/custom-fields | write | users | Delete individual or multiple custom fields associated with the account by their unique ID. |
| GET | users/v1/custom-fields/{id}/options | read | users | Retrieve a list of all dropdown value options under a specified custom field. |
| POST | users/v1/custom-fields/{id}/options | write | users | Add new option for a specified custom field. |
| PUT | users/v1/custom-fields/{id}/options/{id} | write | users | Update the value for an option under a specified custom field. |
| DELETE | users/v1/custom-fields/{id}/options/{id} | write | users | Delete the value for an option under a specified custom field. |
| GET | users/v1/pending-users | read | users | List pending user join requests, optionally filtered by IDs and/or status. |
| POST | users/v1/pending-users | write | users | Create request to new users that will appear to admin in pending approval. |
| PUT | users/v1/pending-users | write | users | Approve or reject pending user requests by ID. |
| DELETE | users/v1/pending-users | write | users | Delete multiple pending user requests by their IDs. |
| PUT | users/v1/pending-users/{id} | write | users | Update an existing pending user request. |
| DELETE | users/v1/pending-users/{id} | write | users | Hard delete pending user request based on user id. |
| GET | users/v1/performance-indicators | read | users | Retrieve the metric indicators of the performance data associated with account. |
| GET | users/v1/smart-group-segments | read | users | Retrieves all smart group segments associated with the account. |
| POST | users/v1/smart-group-segments | write | users | Create a new segment for smart groups associated with the account. |
| GET | users/v1/smart-groups | read | users | Retrieves a list of smart groups associated with the account. |
| POST | users/v1/smart-groups | write | users | Create a new smart group under a specified segment. |
| PUT | users/v1/smart-groups/{id} | write | users | Update an existing smart group by its unique identifier. |
| DELETE | users/v1/smart-groups/{id} | write | users | Delete existing smart group by its unique identifier. |
| GET | users/v1/users | read | users | Retrieves a list of all users associated with the account. |
| POST | users/v1/users | write | users | Create individual or multiple users associated with the account using the provided details. |
| PUT | users/v1/users | write | users | Update individual or multiple users associated with the account using the provided details. |
| DELETE | users/v1/users | write | users | Archive or permanently delete individual or multiple users associated with the account by their unique userID. |
| DELETE | users/v1/users/{id} | write | users | Delete or archive user associated with the account. |
| GET | users/v1/users/{id}/assignments | read | users | Retrieve a list of assigned assets of a specified user within the account. |
| POST | users/v1/users/{id}/notes | write | users | Create new note on the profile of the specified user. |
| POST | users/v1/users/{id}/payslips | write | users | Upload a payslip for a user for a specified period. |
| PUT | users/v1/users/{id}/performance/{id} | write | users | Update or add performance data values for a specific user on a given date. |
