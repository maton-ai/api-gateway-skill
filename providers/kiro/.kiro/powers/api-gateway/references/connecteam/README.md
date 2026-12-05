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

```bash
maton api '/connecteam/users/v1/users?limit=20&offset=0'
maton api '/connecteam/users/v1/custom-fields'
```

**Response:**
```json
{
  "requestId": "…",
  "data": {
    "users": [
      {"userId": 9001, "firstName": "Alex", "lastName": "Lee", "email": "you@example.com", "phoneNumber": "+15550100", "userType": "user", "isArchived": false, "customFields": []}
    ]
  },
  "paging": {"offset": 0, "total": 1}
}
```

`limit` defaults to 10; page with `offset`. Filter with `userIds`, `userStatus` (`active`, `archived`, or `all`), and similar parameters. `POST users/v1/users` adds employees, `PUT users/v1/users` updates them, and `pay-rates/v1/pay-rates` reads and sets pay rates.

### Scheduler

```bash
maton api '/connecteam/scheduler/v1/schedulers'
maton api '/connecteam/scheduler/v1/schedulers/{schedulerId}/shifts?startTime=1764547200&endTime=1765152000'
```

`startTime` and `endTime` are Unix seconds and required; the range can't exceed 92 days. `POST`, `PUT`, and `DELETE` on `.../shifts` create, change, and delete shifts.

### Time Clock and Time Off

```bash
maton api '/connecteam/time-clock/v1/time-clocks'
maton api '/connecteam/time-clock/v1/time-clocks/{timeClockId}/time-activities?startDate=2026-12-01&endDate=2026-12-07'
maton api '/connecteam/time-off/v1/requests?startDate=2026-12-01&endDate=2026-12-31'
```

`startDate` and `endDate` are `YYYY-MM-DD` and required. Time activities are clock-ins, clock-outs, and breaks per user; time-off requests return any request overlapping the range.

### Jobs, Tasks, Chat, and More

- **Jobs:** `GET jobs/v1/jobs` lists the jobs used in schedules and time clocks.
- **Tasks:** `GET tasks/v1/taskboards` and `.../{taskBoardId}/tasks`.
- **Chat:** `GET chat/v1/conversations`; `POST .../{conversationId}/message` sends a message.
- **Daily info, forms, and documents:** `daily-info/v1/daily-note/{id}` and `daily-info/v1/daily-notes`, `forms/v1/forms`, and `documents/v1/documents`.
- **Attachments:** `POST attachments/v1/files/download-url` returns a temporary download link for a file.

### Notes

- **Plans and hubs:** each hub (Operations, Communications, HR & Skills) is reachable only if the account's plan includes it at Expert or higher; otherwise Connecteam refuses its endpoints.
- **Errors:** `400` an invalid request, `401` a wrong or revoked key, `403` an endpoint the plan doesn't include, `404` not found, `429` rate limited.
- **Rate limits:** per account, 100 requests a minute and 10,000 a day on Expert, 200 and 20,000 on Enterprise; `x-ratelimit-minute-*` and `x-ratelimit-day-*` headers show what is left.

### Resources

- [Connecteam API documentation](https://developer.connecteam.com/)
- [Connecteam connection guide](https://www.maton.ai/docs/connections/connecteam)
- [Maton CLI Manual](https://cli.maton.ai/manual)
