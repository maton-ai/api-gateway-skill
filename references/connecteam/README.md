# Connecteam

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `connecteam`
**Upstream base URL:** `api.connecteam.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.connecteam.com/users/v1/users`
- Gateway: `api.maton.ai/connecteam/users/v1/users`

The connection holds a Connecteam API key, created in Connecteam under Settings → API Keys → Add API key; API access needs the Expert plan or higher. The connection also holds the account's region: `api.connecteam.com`, or `api-au.connecteam.com` for accounts that sign in at `app-au.connecteam.com`. The gateway sends the key in the `X-API-KEY` header and strips a trailing slash. The connection's metadata holds the `company_id` and `company_name`, read from `me`.

Paths start with the hub name and version, such as `users/v1/`, `scheduler/v1/`, or `time-clock/v1/`. Responses wrap their result in `data`, and lists add a `paging` object.

### Account

```bash
maton api '/connecteam/me'
```

**Response:**
```json
{"requestId": "6f1c2a7e-0b3d-4c8e-9a51-2d7e4f1b8c90", "data": {"companyId": "9f1c2a7e", "companyName": "Acme"}}
```

### Users

#### List Users

```bash
maton api '/connecteam/users/v1/users?limit=50&offset=0'
maton api '/connecteam/users/v1/users?emailAddresses=sam@example.com&userStatus=all'
```

**Query parameters:**
- `limit` - 1 to 500, default 10; `offset` - From `paging.offset` of the previous page
- `userIds`, `fullNames`, `phoneNumbers` (`+<country code><number>`), `emailAddresses` - Lists; repeat the parameter for several values. `fullNames` must match the first and last name exactly, ignoring case
- `userStatus` - `active` (default), `archived`, or `all`
- `createdAt`, `modifiedAt`, `lastLogin`, `archivedAt` - Unix seconds; only users created, changed, logged in, or archived after that time
- `sort` - `created_at`, with `order` `asc` or `desc`

**Response:**
```json
{
  "requestId": "e40bff49-5e00-4549-a2d2-e339026d0ac3",
  "data": {
    "users": [
      {
        "userId": 7031021,
        "firstName": "Sam",
        "lastName": "Park",
        "phoneNumber": "+15555550101",
        "email": "sam@example.com",
        "userType": "user",
        "isArchived": false,
        "customFields": [
          {"customFieldId": 6208755, "name": "Title", "type": "str", "value": "Solution Engineer"},
          {"customFieldId": 6208760, "name": "Direct manager", "type": "directManager", "value": 7053346},
          {"customFieldId": 6663247, "name": "Onboarded?", "type": "dropdown", "value": [{"id": 2, "value": "yes"}]}
        ],
        "createdAt": 1712573537,
        "modifiedAt": 1723640035,
        "lastLogin": 1723640035,
        "smartGroupsIds": [2359154, 2359155]
      }
    ]
  },
  "paging": {"offset": 50}
}
```

Phone number is the unique key for an employee; email is required only for admins and owners. Timestamps are Unix seconds. Keep paging until a page returns fewer users than `limit`.

#### List Custom Fields

```bash
maton api '/connecteam/users/v1/custom-fields?customFieldTypes=dropdown&limit=50'
```

**Response:**
```json
{"data": {"customFields": [{"id": 6208757, "name": "Team", "type": "dropdown", "categoryId": 1929551, "isRequired": false, "isVisibleToUsers": false, "isEditableForUsers": false, "isMultiSelect": true, "dropdownOptions": [{"id": 0, "value": "Team 1", "isDisabled": false, "isDeleted": false}, {"id": 1, "value": "Team 2", "isDisabled": false, "isDeleted": false}]}]}, "paging": {"offset": 1}}
```

Filter with `customFieldIds`, `categoryIds`, `customFieldNames`, or `customFieldTypes` (`email`, `date`, `phone`, `number`, `str`, `dropdown`, `file`, `directManager`, `birthday`, `link`, `location`). Use the field `id` as `customFieldId`, and a dropdown option's `id`, when setting values on users. `users/v1/custom-field-categories` lists the categories.

#### Add Users

```bash
maton api '/connecteam/users/v1/users' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
[{"firstName": "Sam", "lastName": "Park", "phoneNumber": "+15555550101", "userType": "user", "email": "sam@example.com", "customFields": [{"customFieldId": 6208755, "value": "Cleaner"}, {"customFieldId": 6208757, "value": [{"id": 1}]}]}]
JSON
```

**Response:**
```json
{"requestId": "0c1d2e3f-a8e2-4457-9909-4a5b6c7d8e9f", "data": {"results": [{"userId": 8015532, "firstName": "Sam", "lastName": "Park", "phoneNumber": "+1(555) 5550101", "userType": "user", "customFields": [], "isArchived": false}]}}
```

The body is always an array, up to 25 users; `firstName`, `lastName`, `phoneNumber`, and `userType` are required. Dropdown fields take a list of option `id`s; other types take `YYYY-MM-DD` dates, plain numbers, text, a URL for files, or the manager's `userId`. Add `?sendActivation=true` to text each new employee an invite to the app (off by default). `POST users/v1/admins` promotes an existing user to admin.

#### Update Users

```bash
maton api '/connecteam/users/v1/users' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
[{"userId": 7031021, "lastName": "Park-Lee", "customFields": [{"customFieldId": 6208760, "value": 7053346}]}]
JSON
```

**Response:**
```json
{"requestId": "6eb6a2e9-37c8-42ab-962d-0ab75e60ea7c", "data": {"count": 1, "users": [{"userId": 7031021, "firstName": "Sam", "lastName": "Park-Lee", "phoneNumber": "+15555550101", "userType": "user", "email": "sam@example.com", "isArchived": false, "modifiedAt": 1722862168}]}}
```

Only the fields sent change; each item needs `userId`, or `phoneNumber` with `?editUsersByPhone=true`. `"isArchived": true` archives a `user` (admins and owners return `400`), and `"isArchived": false` with the `userId` restores one. An admin's email can't be changed through the API. `POST users/v1/users/{userId}/notes` with `text` (under 1000 characters) and an optional `title` adds a note to an employee's profile.

#### Archive or Delete Users

```bash
maton api '/connecteam/users/v1/users' -X DELETE -H 'Content-Type: application/json' --input - <<'JSON'
[7031021, 7031022]
JSON
maton api '/connecteam/users/v1/users/{userId}?deletionType=delete' -X DELETE
```

**Note:** `{userId}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"requestId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "data": {"success": true}}
```

`deletionType` is `archive` (the default) or `delete`. Archiving an admin demotes them to `user` first, and owners can't be archived or deleted. `delete` is permanent, logs the user out of every device, and is limited to 25 users per request; an archived user must be restored before it can be deleted.

### Scheduler

#### List Schedulers and Shifts

```bash
maton api '/connecteam/scheduler/v1/schedulers'
maton api '/connecteam/scheduler/v1/schedulers/{schedulerId}/shifts?startTime=1796601600&endTime=1797206400&limit=100'
maton api '/connecteam/scheduler/v1/schedulers/{schedulerId}/shifts/{shiftId}'
```

**Note:** `{schedulerId}` and `{shiftId}` stand for real values; fill each of them in before sending the request.

**Query parameters:**
- `startTime`, `endTime` - Required, Unix seconds, at most 92 days apart (unless `shiftId` is sent); shifts overlapping the range are returned
- `assignedUserIds`, `jobId`, `shiftId` - Lists; repeat for several values
- `isOpenShift`, `isPublished`, `isRequireAdminApproval` (only with `isOpenShift=true`), `title`
- `sort` - `created_at` or `updated_at`, with `order`; `limit` 1 to 500 (default 10), `offset`

**Response:**
```json
{
  "requestId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "data": {
    "shifts": [
      {
        "id": "6784dacb3c07733b0a849f49",
        "title": "Morning Shift",
        "assignedUserIds": [9170357],
        "startTime": 1796738400,
        "endTime": 1796767200,
        "timezone": "America/New_York",
        "isOpenShift": false,
        "isPublished": true,
        "jobId": "d4ad7232-576f-2ff6-c57d-8240f1089b00",
        "locationData": {"isReferencedToJob": true, "gps": {"address": "123 Main Street, New York, NY"}},
        "notes": [{"type": "html", "html": "<p>Remember to check inventory</p>"}],
        "statuses": [{"statusId": "status-001", "status": "accepted", "assignedUserId": 9170357, "creationTime": 1796600000}],
        "breaks": [{"id": "break-001", "name": "Lunch", "type": "unpaid", "startTime": 720, "duration": 30}]
      }
    ]
  },
  "paging": {"offset": 1}
}
```

Schedulers come back in `data.schedulers` with `schedulerId`, `name`, `timezone`, and `isArchived`. Break `startTime` is minutes from midnight (720 is noon). Status values include `accepted`, `checked_in`, `completed`, `rejected`, and `claimed`. On accounts migrated to Connecteam's newer scheduler, v1 returns one shift per assigned user and `scheduler/v2/...` returns one shift per group; v2 returns `403` on accounts that aren't migrated.

#### Check a User's Availability

```bash
maton api '/connecteam/scheduler/v1/schedulers/user-unavailability?userId=9170357&startTime=1796601600&endTime=1797206400'
```

Returns `data.userUnavailabilities` with the user's marked unavailability and approved time off (`type` `unavailability` or `timeOff`, with `startTime` and `endTime` as `{timestamp, timezone}`) and assigned shifts across every scheduler. `scheduler/v1/schedulers/{schedulerId}/unavailabilities` lists one schedule's entries for a range.

#### Create Shifts

```bash
maton api '/connecteam/scheduler/v1/schedulers/{schedulerId}/shifts?notifyUsers=false' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
[{"startTime": 1796738400, "endTime": 1796767200, "title": "Morning Shift", "isPublished": true, "assignedUserIds": [9170357], "breaks": [{"name": "Lunch", "type": "unpaid", "startTime": 720, "duration": 30}], "notes": [{"html": "<p>Arrive 15 minutes early</p>"}]}]
JSON
```

**Note:** `{schedulerId}` stands for a real value; fill it in before sending the request.

Returns the created shifts in `data.shifts`, in the list shape. The body is an array of 1 to 500 shifts, each with `startTime`, `endTime` (Unix seconds, at most 24 hours apart), and a `title` or `jobId`. A published shift that isn't open needs one assigned user; open shifts (`isOpenShift`) take none, and drafts (`isPublished: false`) are hidden from employees. `notifyUsers` defaults to `true` and pushes a notification to the assigned employees of published shifts.

#### Update or Delete Shifts

```bash
maton api '/connecteam/scheduler/v1/schedulers/{schedulerId}/shifts' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
[{"shiftId": "6784dacb3c07733b0a849f49", "endTime": 1796770800, "notes": [{"html": "<p>Extended for inventory count</p>"}], "shouldAppendNotes": true}]
JSON
maton api '/connecteam/scheduler/v1/schedulers/{schedulerId}/shifts' -X DELETE -H 'Content-Type: application/json' --input - <<'JSON'
{"shiftsIds": ["6784dacb3c07733b0a849f49"]}
JSON
maton api '/connecteam/scheduler/v1/schedulers/{schedulerId}/shifts/{shiftId}' -X DELETE
```

**Note:** `{schedulerId}` and `{shiftId}` stand for real values; fill each of them in before sending the request.

Updates need `shiftId` and change only the fields sent, but `notes` replaces the existing notes unless `shouldAppendNotes` is `true`. Bulk delete takes up to 20 IDs and returns `data.shiftsIds`. All three accept `notifyUsers`, which notifies employees of published shifts.

### Time Clock

#### Time Clocks and Time Activities

```bash
maton api '/connecteam/time-clock/v1/time-clocks'
maton api '/connecteam/time-clock/v1/time-clocks/{timeClockId}/time-activities?startDate=2026-12-01&endDate=2026-12-07&activityTypes=shift'
```

**Note:** `{timeClockId}` stands for a real value; fill it in before sending the request.

**Query parameters:**
- `startDate`, `endDate` - Required, `YYYY-MM-DD`, at most 92 days apart
- `userIds`, `jobIds`, `manualBreakIds`, `policyTypeIds` - Lists
- `activityTypes` - `shift`, `manual_break`, or `time_off`

**Response:**
```json
{
  "requestId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "data": {
    "timeActivitiesByUsers": [
      {"userId": 9170357, "manualBreaks": [], "timeOffs": [], "shifts": [
        {"id": "666edfbac1ed5f748fabd3d2", "start": {"timestamp": 1796738280, "timezone": "America/New_York", "source": {"type": "mobile"}}, "end": {"timestamp": 1796767200, "timezone": "America/New_York", "source": {"type": "mobile"}}, "jobId": "job-123", "schedulerShiftId": "sched-789", "employeeNote": "Completed delivery route", "managerNote": "", "isAutoClockOut": false}
      ]}
    ]
  }
}
```

Time clocks come back in `data.timeClocks` with `id`, `name`, and `isArchived`. `end` is null while the employee is still clocked in. `source.type` is `mobile`, `pc`, `kiosk`, `nfc`, `api`, `admin`, or `autoClockOut`.

#### Timesheet Totals

```bash
maton api '/connecteam/time-clock/v1/time-clocks/{timeClockId}/timesheet?startDate=2026-12-01&endDate=2026-12-14&isApproved=true'
```

**Note:** `{timeClockId}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"data": {"startDate": "2026-12-01", "endDate": "2026-12-14", "users": [{"userId": 9170357, "dailyRecords": [{"date": "2026-12-02", "dailyTotalHours": 8.5, "dailyTotalWorkHours": 8.0, "dailyTotalPaidBreakHours": 0.5, "dailyTotalUnpaidBreakHours": 0.5, "isApproved": true, "isSubmitted": true, "isLocked": false, "payItems": [{"hours": 8.0, "payRule": {"id": "pay-rule-001", "code": "REG", "type": "regular"}, "actualPayRate": 25.0, "totalPay": 200.0}]}]}]}}
```

The range is at most 45 days. Hours are decimal (8.5 is 8 hours 30 minutes) with automatic unpaid breaks already deducted; pay appears only if pay rates are set up. Also filter by `userIds`, `groupIds`, `jobIds`, `isSubmitted`, and `isLocked`.

#### Clock In and Out

```bash
maton api '/connecteam/time-clock/v1/time-clocks/{timeClockId}/clock-in' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"userId": 9170357, "jobId": "job-123", "timezone": "America/New_York"}
JSON
maton api '/connecteam/time-clock/v1/time-clocks/{timeClockId}/clock-out' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"userId": 9170357}
JSON
```

**Note:** `{timeClockId}` stands for a real value; fill it in before sending the request.

**Response** (clock-in):
```json
{"requestId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "data": {"shift": {"id": "shift-abc123", "userId": 9170357, "start": {"timestamp": 1796738400, "timezone": "America/New_York", "source": {"type": "api"}}, "jobId": "job-123", "schedulerShiftId": null, "createdAt": 1796738400}}}
```

The punch time is when the request arrives unless `timestamp` (Unix seconds, not in the future, at most 12 hours back) is sent. The user must be assigned to the time clock, `jobId` is required when the clock enforces jobs, and clock-out closes the user's open shift.

#### Create, Update, or Delete Time Activities

```bash
maton api '/connecteam/time-clock/v1/time-clocks/{timeClockId}/time-activities' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"timeActivities": [{"userId": 9170357, "shifts": [{"start": {"timestamp": 1796738400, "timezone": "America/New_York"}, "end": {"timestamp": 1796767200, "timezone": "America/New_York"}, "jobId": "job-123", "managerNote": "Added for missed punch"}], "manualbreaks": []}]}
JSON
maton api '/connecteam/time-clock/v1/time-clocks/{timeClockId}/time-activities' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"timeActivities": [{"userId": 9170357, "shifts": [{"id": "{timeActivityId}", "end": {"timestamp": 1796770800, "timezone": "America/New_York"}, "managerNote": "Adjusted per employee request"}], "manualbreaks": []}]}
JSON
maton api '/connecteam/time-clock/v1/time-clocks/{timeClockId}/time-activities/{timeActivityId}' -X DELETE
```

**Note:** `{timeClockId}` and `{timeActivityId}` stand for real values; fill each of them in before sending the request.

Create takes up to 100 users with up to 50 shifts and 50 manual breaks each (the key is `manualbreaks`, and a break needs its break type `id`). Updates change only the fields sent on each `id`. Delete removes one shift or manual break and returns empty `data`. Days that are locked or approved on the timesheet can't be changed (`HAS_LOCKED_DAYS`).

### Time Off

#### Policy Types and Balances

```bash
maton api '/connecteam/time-off/v1/policy-types'
maton api '/connecteam/time-off/v1/policy-types/{policyTypeId}/balances?userIds=9170357&limit=50'
```

**Note:** `{policyTypeId}` stands for a real value; fill it in before sending the request.

**Response** (`policy-types`):
```json
{"requestId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "data": {"policyTypes": [{"id": "pt-vacation-001", "name": "Vacation", "policies": [{"id": "pol-vac-ft-001", "name": "Vacation - Full-time", "unit": "days", "accrualType": "fixed"}]}]}}
```

Balances come back as `{"userId": 9170357, "units": "days", "balance": 15.5, "policyId": "pol-vac-ft-001"}`, 1 to 100 per page. `PUT .../balances/{userId}` with `{"balance": 20.0}` sets the balance to that value; it does not add to it.

#### List Time-Off Requests

```bash
maton api '/connecteam/time-off/v1/requests?startDate=2026-12-01&endDate=2026-12-31&statuses=pending&statuses=approved&limit=50'
```

**Response:**
```json
{"data": {"requests": [{"id": "665f1a2b3c4d5e6f7a8b9c0d", "userId": 12345, "policyTypeId": "63a1b2c3d4e5f60718293a4b", "status": "approved", "isAllDay": true, "startDate": "2026-12-10", "endDate": "2026-12-12", "startTime": "00:00:00", "endTime": "23:59:59", "timezone": "America/New_York", "duration": {"units": "hours", "amount": 22.0}, "employeeNote": "Family trip", "managerNote": "", "timeClockId": 4815162342}]}, "paging": {"offset": 1, "total": 1}}
```

`startDate` and `endDate` are required and at most 365 days apart; any request overlapping the range is returned. Without `statuses` only `approved` requests come back (`pending` and `denied` are the others). `duration`, the balance deducted, appears only on approved requests. `limit` is 1 to 100; stop when `paging.offset` reaches `paging.total`.

#### Create or Update a Request

```bash
maton api '/connecteam/time-off/v1/requests' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"userId": 9170357, "policyTypeId": "pt-vacation-001", "isAllDay": true, "startDate": "2026-12-21", "endDate": "2026-12-23", "timezone": "America/New_York", "status": "pending", "employeeNote": "Holiday travel"}
JSON
maton api '/connecteam/time-off/v1/requests/{requestId}' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"status": "approved", "managerNote": "Approved"}
JSON
```

**Note:** `{requestId}` stands for a real value; fill it in before sending the request.

Both return the request in the list shape. `userId`, `policyTypeId`, `isAllDay`, `startDate`, `endDate`, `timezone`, and `status` are required to create; a partial day (`isAllDay: false`) needs `startTime` and `endTime` (`HH:MM:SS`) on a single date. `timeClockId` shows the time off on that clock's timesheet. Updates change only the fields sent, and `employeeNote` can't be updated. There is no delete; set `status` to `denied` instead.

### Jobs

```bash
maton api '/connecteam/jobs/v1/jobs?instanceIds={schedulerId}&includeDeleted=false&limit=100'
maton api '/connecteam/jobs/v1/jobs/{jobId}'
```

**Note:** `{schedulerId}` and `{jobId}` stand for real values; fill each of them in before sending the request.

**Response** (`jobs/{jobId}`):
```json
{"requestId": "abc123-def456", "data": {"job": {"jobId": "9fdebf1f-0c69-4914-89d2-8f86c3e5f47d", "title": "Delivery Driver", "code": "DD-001", "color": "#3968BB", "description": "Delivery operations", "gps": {"address": "123 Main St", "longitude": -73.93, "latitude": 40.71}, "isDeleted": false, "assign": {"type": "both", "userIds": [7031021], "groupIds": []}, "parentId": null, "subJobs": [], "instanceIds": [6833518], "customFields": []}}}
```

The list returns `data.jobs` in the same shape. `instanceIds` are scheduler or time clock IDs; deleted jobs are included unless `includeDeleted=false`; also filter by `jobIds`, `jobNames`, or `jobCodes`. `POST jobs/v1/jobs` takes an array of up to 500 jobs, each with `title` and `instanceIds`; `PUT` and `DELETE jobs/v1/jobs/{jobId}` change or remove one job or sub-job (a job's last sub-job can't be deleted).

### Tasks

#### Task Boards and Tasks

```bash
maton api '/connecteam/tasks/v1/taskboards'
maton api '/connecteam/tasks/v1/taskboards/{taskBoardId}/tasks?status=published&limit=50'
```

**Note:** `{taskBoardId}` stands for a real value; fill it in before sending the request.

**Response** (`tasks`):
```json
{"data": {"tasks": [{"id": "task-abc123", "title": "Complete safety inspection", "userIds": [9170357, 9170358], "status": "published", "type": "oneTime", "startTime": 1796601600, "dueDate": 1796940000, "labelIds": ["label-123"], "isArchived": false, "subTasks": [{"id": "subtask-001", "title": "Check fire extinguishers", "isCompleted": true}], "description": [{"type": "html", "html": "<p>Monthly safety inspection checklist</p>"}]}]}, "paging": {"offset": 1}}
```

Boards come back in `data.taskBoards` with `id`, `name`, and `isArchived`. Filter tasks by `taskIds`, `labelIds`, `userIds`, or `status` (`draft`, `published`, `completed`, or `all`, the default); `limit` is 1 to 100. `.../{taskBoardId}/labels` lists label IDs and `.../tasks/{taskId}/sub-tasks` lists sub-tasks.

#### Create, Update, or Delete a Task

```bash
maton api '/connecteam/tasks/v1/taskboards/{taskBoardId}/tasks' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Restock aisle 4", "userIds": [9170357], "status": "published", "dueDate": 1796940000, "subTasks": [{"title": "Check inventory"}], "description": {"content": "Use the back-room stock first."}}
JSON
maton api '/connecteam/tasks/v1/taskboards/{taskBoardId}/tasks/{taskId}' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Restock aisle 4", "userIds": [9170357], "status": "completed"}
JSON
maton api '/connecteam/tasks/v1/taskboards/{taskBoardId}/tasks/{taskId}' -X DELETE
```

**Note:** `{taskBoardId}` and `{taskId}` stand for real values; fill each of them in before sending the request.

Create returns the task with its `id`; delete returns empty `data`. `title`, `userIds`, and `status` are required on both create and update. Several `userIds` make one shared group task; send separate requests for individual tasks. `dueDate` and `startTime` are Unix seconds, and attachments sent on update replace the existing ones.

### Chat

#### Conversations and Publishers

```bash
maton api '/connecteam/chat/v1/conversations?limit=100'
maton api '/connecteam/publishers/v1/publishers'
```

**Response** (`conversations`):
```json
{"requestId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "data": {"conversations": [{"id": "conv-abc123", "title": "Warehouse Team", "type": "team"}, {"id": "conv-def456", "title": "Company Announcements", "type": "channel"}]}, "paging": {"offset": 2}}
```

Only team chats and channels are listed, not private conversations, up to 100 per page. Publishers come back in `data.publishers` with `id`, `name`, and `imageUrl`; messages sent through the API are posted under one of them, set up in Connecteam under Settings → Feed settings.

#### Send a Message

```bash
maton api '/connecteam/chat/v1/conversations/{conversationId}/message' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"senderId": 12345, "text": "Reminder: the store opens at 8:00 tomorrow."}
JSON
maton api '/connecteam/chat/v1/conversations/privateMessage/{userId}' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"senderId": 12345, "text": "Hi Sam, your shift tomorrow moved to 10:00."}
JSON
```

**Note:** `{conversationId}` and `{userId}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"requestId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "data": {}}
```

`senderId` is a publisher `id`, and `text` is up to 1000 characters. The message reaches the conversation's members as soon as it is sent. A private message joins the publisher's existing conversation with that user or starts one. `attachments` takes `[{"type": "image" | "file", "fileId": "..."}]` from the attachments upload, with at most one non-image file.

#### Create a Conversation

```bash
maton api '/connecteam/chat/v1/conversations' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Warehouse Team", "type": "team", "assignedUserIds": [12345, 67890], "adminUserIds": [12345]}
JSON
```

Returns `data.conversation` with its `id` and settings. `type` is `team` (every member can post) or `channel` (only admins post); `assignedUserIds` or `assignedSmartGroupIds` is required, and admins must also be members. Needs an owner-level API key.

### Forms

```bash
maton api '/connecteam/forms/v1/forms?name=inspection&limit=50'
maton api '/connecteam/forms/v1/forms/{formId}/form-submissions?submittingStartTimestamp=1796083200&limit=50'
```

**Note:** `{formId}` stands for a real value; fill it in before sending the request.

Forms come back in `data.forms` with `formId`, `formName`, `createdAt`, `lastUpdatedAt`, `questions` (each with `questionId`, `title`, and `questionType`), and `settings`; `startDate` and `endDate` filter by creation date and `limit` goes up to 300. Submissions come back in `data.formSubmissions` with `formSubmissionId`, `submittingUserId`, `submissionTimestamp`, `answers`, and `managerFields`; filter by `userIds`, `submittingStartTimestamp`, and `submittingEndTime` (Unix seconds), up to 100 per page. `PUT .../form-submissions/{formSubmissionId}` changes manager fields only, never the employee's answers.

### Pay Rates

#### Get Pay Rates

```bash
maton api '/connecteam/pay-rates/v1/pay-rates?startDate=2026-01-01&endDate=2026-12-31&userIds=12345'
```

**Response:**
```json
{"data": {"payRatesByUsers": [{"userId": 12345, "payRate": {"effectiveDate": "2026-01-01", "rateType": "hourly", "isDefaultRateEnabled": true, "defaultRate": 25.5, "isResourceRateEnabled": true, "resourcesRates": [{"resourceId": "100", "rate": 30.0, "isUsingDefaultRate": false}], "createdBy": 99999, "createdAt": 1767225600}}], "paging": {"offset": 1}}}
```

`startDate` and `endDate` are required and at most 365 days apart. Results include every rate effective in the range plus the one in effect at `startDate`. Also filter by `rateType` (`hourly`, `monthly`, `yearly`) and `resourceIds`; `isIncludeHistory=true` adds each entry's `modifications`. `limit` defaults to 100 (max 500). Fields that don't apply are left out rather than null.

#### Set or Delete Pay Rates

```bash
maton api '/connecteam/pay-rates/v1/pay-rates' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"payRatesByUsers": [{"userId": 12345, "payRate": {"effectiveDate": "2027-01-01", "rateType": "hourly", "isDefaultRateEnabled": true, "defaultRate": 27.0}}]}
JSON
maton api '/connecteam/pay-rates/v1/pay-rates/users/{userId}/{effectiveDate}' -X DELETE
```

**Note:** `{userId}` and `{effectiveDate}` stand for real values; fill each of them in before sending the request.

`PUT` returns the saved rates in the `GET` shape. It replaces any existing entry for the same user and `effectiveDate` and adds a new one otherwise, for up to 500 users. Rates must be above 0, and `defaultRate` is required while `isDefaultRateEnabled` is true. With `isResourceRateEnabled`, list every job that needs its own rate in `resourcesRates`. Approved or locked timesheet days on or after the effective date reject the whole request with `409 HAS_LOCKED_DAYS`.

### More Endpoints

The connection reaches the rest of the Connecteam API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/connecteam#permissions. They include smart groups and segments, pending user requests, performance indicators, users' assigned assets, onboarding packs, documents and per-user document status, daily notes, shift layers and shift custom fields, auto-assign status, time clock geofences, manual breaks and shift attachments, breadcrumbs (GPS) reports, company policies (pay rules, scheduling rules, and working hours), sales locations and daily sales, and attachment metadata and download links. Webhook settings (`settings/v1/webhooks`) are writes only, because they return destination URLs.

### Notes

- **Plans and hubs:** each hub (Operations, Communications, HR & Skills) is reachable only if the account's plan includes it at Expert or higher; otherwise Connecteam refuses its endpoints.
- **Errors:** `400` an invalid request, `401` a wrong or revoked key, `403` an endpoint the plan doesn't include, `404` not found, `429` rate limited.
- **Rate limits:** per account, 100 requests a minute and 10,000 a day on Expert, 200 and 20,000 on Enterprise; `x-ratelimit-minute-*` and `x-ratelimit-day-*` headers show what is left.

### Resources

- [Connecteam API documentation](https://developer.connecteam.com/)
- [Connecteam connection guide](https://www.maton.ai/docs/connections/connecteam)
- [Maton CLI Manual](https://cli.maton.ai/manual)
