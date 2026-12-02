# Hostex

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `hostex`
**Upstream base URL:** `api.hostex.io`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.hostex.io/v3/properties`
- Gateway: `api.maton.ai/hostex/v3/properties`

The connection holds a Hostex token, created in the Hostex Host Portal under OpenAPI Settings (https://hostex.io/app/api/open-api) → + Add new; the gateway sends it as the `Hostex-Access-Token` header. A token is read-only or writable, fixed when it is created: a write with a read-only token fails with `error_code` `401`. Tokens don't expire; they stop working when deleted, when the Hostex subscription lapses, or when the account is deleted. The connection's metadata holds the `account_id`, read from `v3/accounts/me`.

Paths start with `v3/`. **Errors come back with HTTP status 200**: every response has `error_code` (`200` on success), `error_msg`, and `request_id`, with the result in `data`. Always check `error_code` before using `data`.

### Account

#### Get Current Account

```bash
maton api '/hostex/v3/accounts/me'
```

**Response:**
```json
{
  "request_id": "a1b2c3d4e5f6",
  "error_code": 200,
  "error_msg": "Done.",
  "data": {"account_id": "100123"}
}
```

### Properties

#### List Properties

```bash
maton api '/hostex/v3/properties?offset=0&limit=20'
```

**Query parameters:** `offset`, `limit` (up to 100), `id`, `group_id`, `tag_id`.

**Response:**
```json
{
  "request_id": "a1b2c3d4e5f6",
  "error_code": 200,
  "error_msg": "Done.",
  "data": {
    "properties": [
      {
        "id": 12345678,
        "title": "Seaside Loft",
        "channels": [{"channel_type": "airbnb", "listing_id": "987654321"}],
        "groups": [],
        "tags": [],
        "default_checkin_time": "15:00",
        "default_checkout_time": "11:00",
        "timezone": "America/Los_Angeles",
        "address": "123 Ocean Ave",
        "wifi_ssid": "Loft-Guest",
        "wifi_password": "…",
        "wifi_remarks": ""
      }
    ],
    "total": 1
  }
}
```

`channels` lists the property's linked listings (channel type and listing ID). Groups and tags come from `v3/groups` and `v3/tags`; room types from `v3/room_types`.

#### Tags

```bash
maton api '/hostex/v3/tags'
maton api '/hostex/v3/tags' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Pet friendly", "property_ids": [12345678]}
JSON
```

`PATCH v3/tags/{id}` renames or reassigns a tag (`name`, `color`, `property_ids`, `room_type_ids`); `DELETE v3/tags/{id}` deletes it. Groups work the same way under `v3/groups`.

### Reservations

#### List Reservations

```bash
maton api '/hostex/v3/reservations?start_check_in_date=2026-12-01&end_check_in_date=2026-12-31&limit=20'
```

**Query parameters:** `reservation_code`, `channel_id`, `property_id`, `status` (`wait_accept`, `wait_pay`, `accepted`, `cancelled`, `denied`, `timeout`), `start_check_in_date`, `end_check_in_date`, `start_check_out_date`, `end_check_out_date`, `order_by` (`booked_at` default, `check_in_date`, `check_out_date`, `cancelled_at`, `created_at`; always descending), `channel_type` (`airbnb`, `booking.com`, `vrbo`, `expedia`, `agoda`, `hostex_direct`, and others), `offset`, `limit` (up to 100, default 20).

Returns `data.reservations`, each with its `reservation_code`, `stay_code`, property, channel, dates, guest details, amounts, status, and check-in details. Reservations carry the guest's contact details, ID images, and door-lock codes: pass only the fields the task needs.

#### Reservation Actions

```bash
maton api '/hostex/v3/reservations/{reservation_code}/approve' -X POST
maton api '/hostex/v3/reservations/{reservation_code}/decline' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"decline_reason": "dates_not_available", "decline_message_to_guest": "Sorry, those dates are no longer available."}
JSON
```

`approve` and `decline` answer a booking request; the decline fields are Airbnb only (`decline_reason` is `dates_not_available`, `not_a_good_fit`, `waiting_for_better_reservation`, or `not_comfortable`). `DELETE v3/reservations/{reservation_code}` cancels a reservation. `POST v3/reservations` creates a direct reservation (`property_id`, `custom_channel_id`, `check_in_date`, `check_out_date`, `guest_name`, `currency`, `rate_amount`, `commission_amount`, `received_amount`, `income_method_id`), and `PATCH v3/reservations/{stay_code}` updates its basic info. Per stay: `GET`/`PATCH .../custom_fields`, `GET .../guests` and `PATCH .../guests/{guest_id}`, `PATCH .../check_in_details`, `PUT .../stay_status`, `POST`/`DELETE .../tags`, and `POST v3/reservations/{reservation_code}/charges`.

### Availability and Pricing

#### Get Availability

```bash
maton api '/hostex/v3/availabilities?property_ids=12345678&start_date=2026-12-10&end_date=2026-12-20'
```

`property_ids` (comma-separated, up to 100), `start_date`, and `end_date` are required. A property outside the token's account returns `error_code` `403`.

#### Query Listing Calendars

```bash
maton api '/hostex/v3/listings/calendar' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"start_date": "2026-12-10", "end_date": "2026-12-20", "listings": [{"channel_type": "airbnb", "listing_id": "987654321"}]}
JSON
```

A read despite the `POST`: it returns each listing's daily price, inventory, and restrictions.

#### Update Prices and Availability

```bash
maton api '/hostex/v3/listings/prices' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"channel_type": "airbnb", "listing_id": "987654321", "prices": [{"start_date": "2026-12-24", "end_date": "2026-12-26", "price": 250}]}
JSON
```

`POST v3/availabilities` opens or blocks dates for properties (`property_ids`, `start_date`/`end_date` or `dates`, `available`); `v3/listings/inventories` and `v3/listings/restrictions` set inventory and stay rules per listing. These push to the channels.

### Messaging

#### List Conversations

```bash
maton api '/hostex/v3/conversations?offset=0&limit=20'
```

`offset` is required. `GET v3/conversations/{conversation_id}` returns the conversation's messages and guest.

#### Send a Message

```bash
maton api '/hostex/v3/conversations/{conversation_id}' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"message": "Hi! Check-in is from 3pm; the door code arrives the morning of your stay."}
JSON
```

`jpeg_base64` sends an image instead. `PATCH .../note` updates the internal note; `POST .../preapprovals` and `.../special_offers` send a pre-approval or special offer (Airbnb inquiries).

### Reviews

```bash
maton api '/hostex/v3/reviews?offset=0&limit=20'
```

`offset` and `limit` are required; filter with `reservation_code`, `property_id`, `review_status`, and check-out dates. `POST v3/reviews/{reservation_code}` posts the host's review of the guest or a reply (`host_review_score`, `host_review_content`, `host_reply_content`, `category_ratings`).

### Tasks, Finances, and Webhooks

- **Tasks:** `GET v3/tasks` (filters `start_date`, `end_date`, `staff_id`, `property_id`, `type`, `status`), `POST v3/tasks` (`type`, `expected_date`, `currency`, plus `stay_code` or `property_id`), `PATCH`/`DELETE v3/tasks/{id}`; staff under `v3/staffs`.
- **Incomes and expenses:** `GET v3/transactions` (filters by date, property, reservation, direction, item, method), `POST v3/transactions` (`direction`, `amount`, `item_id`, `payment_method_id`), `PATCH`/`DELETE v3/transactions/{id}`; items and methods under `v3/income_items`, `v3/expense_items`, `v3/income_methods`, `v3/expense_methods`.
- **Webhooks:** `GET v3/webhooks`, `POST v3/webhooks` (`url`, `events`), `PATCH`/`DELETE v3/webhooks/{id}`. A webhook sends reservation and message events to the URL, so create one only for a URL the user controls.
- Also: channel accounts and listings (`v3/channel_accounts`, `v3/listings`), Booking.com promotions, knowledge bases, upcoming automation actions, reservation tags, custom channels, and pricing ratios.

### Notes

- **Always check `error_code`.** HTTP status is 200 even on errors. `401` means the token is invalid or deleted, or a read-only token tried a write; `403` an unauthorized property or resource; `404` not found; `409` a conflict; `420` an account or subscription problem (the token works again when the subscription is renewed); `422` validation; `429` rate limited (wait for `Retry-After`); `500` a Hostex error. Quote `request_id` when reporting a problem to Hostex.
- **Pagination:** `offset` and `limit` (up to 100); lists return `total` where available.
- **Rate limits** per account: 1,200 requests per minute, 6,000 per 10 minutes, 20,000 per hour, 100,000 per day.
- Some endpoints are marked beta by Hostex.
- OAuth is limited to Hostex partners; the connection uses a token.

### Resources

- [Hostex API documentation](https://api-doc.hostex.io/reference/overview)
- [OpenAPI Settings (tokens)](https://hostex.io/app/api/open-api)
- [Maton CLI Manual](https://cli.maton.ai/manual)
