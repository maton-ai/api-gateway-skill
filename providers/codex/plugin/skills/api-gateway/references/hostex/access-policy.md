# Hostex access policy

An access policy limits which endpoints Hostex connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/hostex#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Hostex: its 33 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create hostex --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v3/accounts/me"},
    {"method": "GET", "path": "v3/automation/actions"},
    {"method": "GET", "path": "v3/availabilities"},
    {"method": "GET", "path": "v3/channel_accounts"},
    {"method": "GET", "path": "v3/channel_accounts/booking/promotions"},
    {"method": "GET", "path": "v3/listings"},
    {"method": "GET", "path": "v3/expense_items"},
    {"method": "GET", "path": "v3/expense_methods"},
    {"method": "GET", "path": "v3/income_items"},
    {"method": "GET", "path": "v3/income_methods"},
    {"method": "GET", "path": "v3/transactions"},
    {"method": "GET", "path": "v3/knowledge_bases"},
    {"method": "GET", "path": "v3/knowledge_bases/{id}"},
    {"method": "GET", "path": "v3/listings/airbnb/price_and_rules"},
    {"method": "POST", "path": "v3/listings/calendar"},
    {"method": "GET", "path": "v3/listings/vrbo/price_and_rules"},
    {"method": "GET", "path": "v3/pricing_ratios"},
    {"method": "GET", "path": "v3/conversations"},
    {"method": "GET", "path": "v3/conversations/{id}"},
    {"method": "GET", "path": "v3/conversations/{id}/special_offers"},
    {"method": "GET", "path": "v3/groups"},
    {"method": "GET", "path": "v3/properties"},
    {"method": "GET", "path": "v3/tags"},
    {"method": "GET", "path": "v3/reservation_tags"},
    {"method": "GET", "path": "v3/custom_channels"},
    {"method": "GET", "path": "v3/reservations"},
    {"method": "GET", "path": "v3/reservations/{id}/custom_fields"},
    {"method": "GET", "path": "v3/reservations/{id}/guests"},
    {"method": "GET", "path": "v3/reviews"},
    {"method": "GET", "path": "v3/room_types"},
    {"method": "GET", "path": "v3/staffs"},
    {"method": "GET", "path": "v3/tasks"},
    {"method": "GET", "path": "v3/webhooks"}
  ],
  "deny": []
}
```

## Endpoints

The Hostex endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v3/accounts/me | read | accounts | Get Current Account. |
| GET | v3/automation/actions | read | automation | Query upcoming automation actions. |
| DELETE | v3/automation/actions/{id} | write | automation | Delete upcoming automation action. |
| POST | v3/automation/actions/{id}/execute | write | automation | Run an upcoming automation action now. |
| GET | v3/availabilities | read | availability | Query Property Availabilities. |
| POST | v3/availabilities | write | availability | Update Property Availabilities. |
| GET | v3/calendar_share_links | write | calendar share links | List calendar share links. Each URL lets anyone view the calendar. |
| POST | v3/calendar_share_links | write | calendar share links | Create a calendar share link. Returns a public URL anyone can view. |
| DELETE | v3/calendar_share_links/{id} | write | calendar share links | Delete Calendar Share Link. |
| GET | v3/channel_accounts | read | channels | Query Channel Accounts. |
| GET | v3/channel_accounts/booking/promotions | read | channels | Get Booking.com Promotions. |
| POST | v3/channel_accounts/booking/promotions | write | channels | Create Booking.com Promotion. |
| POST | v3/channel_accounts/booking/promotions/excluded_dates | write | channels | Update Booking.com Promotion Excluded Dates. |
| PATCH | v3/channel_accounts/booking/promotions/{id} | write | channels | Update Booking.com Promotion. |
| POST | v3/channel_accounts/booking/promotions/{id}/activate | write | channels | Activate Booking.com Promotion. |
| POST | v3/channel_accounts/booking/promotions/{id}/deactivate | write | channels | Deactivate Booking.com Promotion. |
| GET | v3/listings | read | channels | Query Listings. |
| GET | v3/expense_items | read | incomes and expenses | Query Expense Items. |
| GET | v3/expense_methods | read | incomes and expenses | Query Expense Methods. |
| GET | v3/income_items | read | incomes and expenses | Query Income Items. |
| GET | v3/income_methods | read | incomes and expenses | Query Income Methods. |
| GET | v3/transactions | read | incomes and expenses | Query Incomes & Expenses. |
| POST | v3/transactions | write | incomes and expenses | Create Transaction. |
| PATCH | v3/transactions/{id} | write | incomes and expenses | Update Transaction. |
| DELETE | v3/transactions/{id} | write | incomes and expenses | Delete Transaction. |
| POST | v3/transactions/{id}/attachments | write | incomes and expenses | Add Transaction Attachment. |
| DELETE | v3/transactions/{id}/attachments/{id} | write | incomes and expenses | Delete Transaction Attachment. |
| GET | v3/knowledge_bases | read | knowledge bases | Query Knowledge Bases. |
| POST | v3/knowledge_bases | write | knowledge bases | Create Knowledge Base. |
| GET | v3/knowledge_bases/{id} | read | knowledge bases | Get Knowledge Base Detail. |
| PATCH | v3/knowledge_bases/{id} | write | knowledge bases | Update Knowledge Base. |
| DELETE | v3/knowledge_bases/{id} | write | knowledge bases | Delete Knowledge Base. |
| GET | v3/listings/airbnb/price_and_rules | read | listing calendar | Get Airbnb Listing Price and Rules. |
| POST | v3/listings/airbnb/price_and_rules | write | listing calendar | Update Airbnb Listing Price and Rules. |
| POST | v3/listings/calendar | read | listing calendar | Query listing calendars. |
| POST | v3/listings/inventories | write | listing calendar | Update Listing Inventories. |
| POST | v3/listings/prices | write | listing calendar | Update Listing Prices. |
| POST | v3/listings/restrictions | write | listing calendar | Update Listing Restrictions. |
| GET | v3/listings/vrbo/price_and_rules | read | listing calendar | Get Vrbo Listing Price and Rules. |
| POST | v3/listings/vrbo/price_and_rules | write | listing calendar | Update Vrbo Listing Price and Rules. |
| GET | v3/pricing_ratios | read | listing calendar | Query Pricing Ratios. |
| GET | v3/conversations | read | messages | Query Conversations. |
| GET | v3/conversations/{id} | read | messages | Get Conversation Details. |
| POST | v3/conversations/{id} | write | messages | Send a message to the guest. |
| PATCH | v3/conversations/{id}/note | write | messages | Update Conversation Note. |
| POST | v3/conversations/{id}/preapprovals | write | messages | Send a pre-approval to the guest. |
| GET | v3/conversations/{id}/special_offers | read | messages | Get Special Offers. |
| POST | v3/conversations/{id}/special_offers | write | messages | Send a special offer to the guest. |
| DELETE | v3/conversations/{id}/special_offers/{id} | write | messages | Withdraw Special Offer. |
| GET | v3/groups | read | properties | Query Groups. |
| POST | v3/groups | write | properties | Create Group. |
| PATCH | v3/groups/{id} | write | properties | Update Group. |
| DELETE | v3/groups/{id} | write | properties | Delete Group. |
| GET | v3/properties | read | properties | Query properties. Includes Wi-Fi passwords. |
| POST | v3/properties | write | properties | Create Property. |
| GET | v3/tags | read | properties | Query Tags. |
| POST | v3/tags | write | properties | Create Tag. |
| PATCH | v3/tags/{id} | write | properties | Update Tag. |
| DELETE | v3/tags/{id} | write | properties | Delete Tag. |
| GET | v3/reservation_tags | read | reservation tags | Query Reservation Tags. |
| POST | v3/reservation_tags | write | reservation tags | Create Reservation Tag. |
| DELETE | v3/reservation_tags/{id} | write | reservation tags | Delete Reservation Tag. |
| GET | v3/custom_channels | read | reservations | Query Custom Channels. |
| GET | v3/reservations | read | reservations | Query reservations. Includes guest details, ID images and door-lock codes. |
| POST | v3/reservations | write | reservations | Create Reservation. |
| PATCH | v3/reservations/{id} | write | reservations | Update Reservation Basic Info. |
| DELETE | v3/reservations/{id} | write | reservations | Cancel a reservation. |
| POST | v3/reservations/{id}/allocate | write | reservations | Allocate to Property. |
| POST | v3/reservations/{id}/approve | write | reservations | Approve a reservation request. |
| POST | v3/reservations/{id}/charges | write | reservations | Create Reservation Charge. |
| PATCH | v3/reservations/{id}/check_in_details | write | reservations | Update Check-in Details. |
| GET | v3/reservations/{id}/custom_fields | read | reservations | Query Custom Fields. |
| PATCH | v3/reservations/{id}/custom_fields | write | reservations | Update Custom Fields. |
| POST | v3/reservations/{id}/decline | write | reservations | Decline a reservation request. |
| GET | v3/reservations/{id}/guests | read | reservations | List a reservation’s guests, with ID images. |
| PATCH | v3/reservations/{id}/guests/{id} | write | reservations | Update Guest. |
| POST | v3/reservations/{id}/move_to_box | write | reservations | Move to Box. |
| PUT | v3/reservations/{id}/stay_status | write | reservations | Update Stay Status. |
| POST | v3/reservations/{id}/tags | write | reservations | Add Tag. |
| DELETE | v3/reservations/{id}/tags | write | reservations | Remove Tag. |
| GET | v3/reviews | read | reviews | Query Reviews. |
| POST | v3/reviews/{id} | write | reviews | Post a review of the guest. |
| GET | v3/room_types | read | room types | Query RoomTypes. |
| POST | v3/room_types | write | room types | Create RoomType. |
| GET | v3/staffs | read | tasks | Query Staffs. |
| POST | v3/staffs | write | tasks | Create Staff. |
| PATCH | v3/staffs/{id} | write | tasks | Update Staff. |
| DELETE | v3/staffs/{id} | write | tasks | Delete Staff. |
| GET | v3/tasks | read | tasks | Query Tasks. |
| POST | v3/tasks | write | tasks | Create Task. |
| PATCH | v3/tasks/{id} | write | tasks | Update Task. |
| DELETE | v3/tasks/{id} | write | tasks | Delete Task. |
| GET | v3/webhooks | read | webhooks | Query Webhooks. |
| POST | v3/webhooks | write | webhooks | Create Webhook. |
| PATCH | v3/webhooks/{id} | write | webhooks | Update Webhook. |
| DELETE | v3/webhooks/{id} | write | webhooks | Delete webhook. |
