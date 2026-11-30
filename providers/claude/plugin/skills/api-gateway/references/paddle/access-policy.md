# Paddle access policy

An access policy limits which endpoints Paddle connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/paddle#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Paddle: its 70 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create paddle --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "account"},
    {"method": "GET", "path": "customers/{id}/addresses"},
    {"method": "GET", "path": "customers/{id}/addresses/{id}"},
    {"method": "GET", "path": "adjustments"},
    {"method": "GET", "path": "adjustments/{id}/credit-note"},
    {"method": "GET", "path": "customers/{id}/businesses"},
    {"method": "GET", "path": "customers/{id}/businesses/{id}"},
    {"method": "GET", "path": "checkout-domains"},
    {"method": "GET", "path": "checkout-domains/{id}"},
    {"method": "GET", "path": "countries"},
    {"method": "GET", "path": "currencies"},
    {"method": "GET", "path": "customers"},
    {"method": "GET", "path": "customers/{id}"},
    {"method": "GET", "path": "customers/{id}/credit-balances"},
    {"method": "GET", "path": "discount-groups"},
    {"method": "GET", "path": "discount-groups/{id}"},
    {"method": "GET", "path": "discounts"},
    {"method": "GET", "path": "discounts/{id}"},
    {"method": "GET", "path": "event-types"},
    {"method": "GET", "path": "events"},
    {"method": "GET", "path": "ips"},
    {"method": "GET", "path": "metrics/active-subscribers"},
    {"method": "GET", "path": "metrics/chargebacks"},
    {"method": "GET", "path": "metrics/checkout-conversion"},
    {"method": "POST", "path": "metrics/explore"},
    {"method": "GET", "path": "metrics/explore/entities"},
    {"method": "GET", "path": "metrics/monthly-recurring-revenue"},
    {"method": "GET", "path": "metrics/monthly-recurring-revenue-change"},
    {"method": "GET", "path": "metrics/refunds"},
    {"method": "GET", "path": "metrics/revenue"},
    {"method": "GET", "path": "notifications/{id}/logs"},
    {"method": "GET", "path": "notifications"},
    {"method": "GET", "path": "notifications/{id}"},
    {"method": "GET", "path": "customers/{id}/payment-methods"},
    {"method": "GET", "path": "customers/{id}/payment-methods/{id}"},
    {"method": "GET", "path": "prices"},
    {"method": "GET", "path": "prices/{id}"},
    {"method": "POST", "path": "pricing-preview"},
    {"method": "GET", "path": "products"},
    {"method": "GET", "path": "products/{id}"},
    {"method": "GET", "path": "reports"},
    {"method": "GET", "path": "reports/{id}"},
    {"method": "GET", "path": "reports/{id}/download-url"},
    {"method": "GET", "path": "settings/balance-currency"},
    {"method": "GET", "path": "settings/checkout-features"},
    {"method": "GET", "path": "settings/checkout-payment-methods"},
    {"method": "GET", "path": "settings/checkout-recovery"},
    {"method": "GET", "path": "settings/checkout-styles-overlay"},
    {"method": "GET", "path": "settings/checkout-url"},
    {"method": "GET", "path": "settings/currency-conversions"},
    {"method": "GET", "path": "settings/statement-descriptor"},
    {"method": "GET", "path": "settings/tax"},
    {"method": "GET", "path": "simulations/{id}/runs/{id}/events"},
    {"method": "GET", "path": "simulations/{id}/runs/{id}/events/{id}"},
    {"method": "GET", "path": "simulations/{id}/runs"},
    {"method": "GET", "path": "simulations/{id}/runs/{id}"},
    {"method": "GET", "path": "simulation-types"},
    {"method": "GET", "path": "simulations"},
    {"method": "GET", "path": "simulations/{id}"},
    {"method": "GET", "path": "subscriptions/{id}/history"},
    {"method": "GET", "path": "subscriptions"},
    {"method": "GET", "path": "subscriptions/{id}"},
    {"method": "POST", "path": "subscriptions/{id}/charge/preview"},
    {"method": "PATCH", "path": "subscriptions/{id}/preview"},
    {"method": "GET", "path": "transactions"},
    {"method": "POST", "path": "transactions/preview"},
    {"method": "GET", "path": "transactions/{id}"},
    {"method": "GET", "path": "transactions/{id}/invoice"},
    {"method": "GET", "path": "verifications"},
    {"method": "GET", "path": "verifications/{id}"}
  ],
  "deny": []
}
```

## Endpoints

The Paddle endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | account | read | account | Get account. |
| PATCH | account | write | account | Update account. |
| GET | customers/{id}/addresses | read | addresses | List addresses for a customer. |
| POST | customers/{id}/addresses | write | addresses | Create an address for a customer. |
| GET | customers/{id}/addresses/{id} | read | addresses | Get an address for a customer. |
| PATCH | customers/{id}/addresses/{id} | write | addresses | Update an address for a customer. |
| GET | adjustments | read | adjustments | List adjustments. |
| POST | adjustments | write | adjustments | Create an adjustment. |
| GET | adjustments/{id}/credit-note | read | adjustments | Get a PDF credit note for an adjustment. |
| GET | customers/{id}/businesses | read | businesses | List businesses for a customer. |
| POST | customers/{id}/businesses | write | businesses | Create a business for a customer. |
| GET | customers/{id}/businesses/{id} | read | businesses | Get a business for a customer. |
| PATCH | customers/{id}/businesses/{id} | write | businesses | Update a business for a customer. |
| GET | checkout-domains | read | checkout domains | List checkout domains. |
| GET | checkout-domains/{id} | read | checkout domains | Get a checkout domain. |
| DELETE | checkout-domains/{id} | write | checkout domains | Delete a checkout domain. |
| POST | checkout-domains/{id}/verify-payment-method | write | checkout domains | Verify a payment method for a checkout domain. |
| GET | client-tokens | write | client tokens | List client-side tokens. Kept out of read: returns each client-side token value. |
| POST | client-tokens | write | client tokens | Create a client-side token. |
| GET | client-tokens/{id} | write | client tokens | Get a client-side token. Kept out of read: returns the client-side token value. |
| PATCH | client-tokens/{id} | write | client tokens | Update a client-side token. |
| GET | countries | read | countries | List Paddle countries. |
| GET | currencies | read | currencies | List Paddle currencies. |
| POST | customers/{id}/portal-sessions | write | customer portals | Create a customer portal session. |
| GET | customers | read | customers | List customers. |
| POST | customers | write | customers | Create a customer. |
| GET | customers/{id} | read | customers | Get a customer. |
| PATCH | customers/{id} | write | customers | Update a customer. |
| POST | customers/{id}/auth-token | write | customers | Generate an authentication token for a customer. |
| GET | customers/{id}/credit-balances | read | customers | List credit balances for a customer. |
| GET | discount-groups | read | discount groups | List discount groups. |
| POST | discount-groups | write | discount groups | Create a discount group. |
| GET | discount-groups/{id} | read | discount groups | Get a discount group. |
| PATCH | discount-groups/{id} | write | discount groups | Update a discount group. |
| GET | discounts | read | discounts | List discounts. |
| POST | discounts | write | discounts | Create a discount. |
| GET | discounts/{id} | read | discounts | Get a discount. |
| PATCH | discounts/{id} | write | discounts | Update a discount. |
| GET | event-types | read | event types | List events types. |
| GET | events | read | events | List events. client_token events carry the client-side token, a value Paddle.js uses in browser code; api_key events mask the key. |
| GET | ips | read | ip addresses | Get Paddle IP addresses. |
| GET | metrics/active-subscribers | read | metrics | Get active subscribers metrics. |
| GET | metrics/chargebacks | read | metrics | Get chargeback metrics. |
| GET | metrics/checkout-conversion | read | metrics | Get checkout conversion metrics. |
| POST | metrics/explore | read | metrics | Run an Explore metrics query. |
| GET | metrics/explore/entities | read | metrics | List Explore metric entities. |
| GET | metrics/monthly-recurring-revenue | read | metrics | Get MRR (monthly recurring revenue) metrics. |
| GET | metrics/monthly-recurring-revenue-change | read | metrics | Get MRR change (monthly recurring revenue change) metrics. |
| GET | metrics/refunds | read | metrics | Get refund metrics. |
| GET | metrics/revenue | read | metrics | Get net revenue metrics. |
| GET | notifications/{id}/logs | read | notification logs | List logs for a notification. |
| GET | notification-settings | write | notification settings | List notification settings. Kept out of read: returns each destination’s endpoint_secret_key. |
| POST | notification-settings | write | notification settings | Create a notification setting. |
| GET | notification-settings/{id} | write | notification settings | Get a notification setting. Kept out of read: returns the endpoint_secret_key. |
| PATCH | notification-settings/{id} | write | notification settings | Update a notification setting. |
| DELETE | notification-settings/{id} | write | notification settings | Delete a notification setting. |
| GET | notifications | read | notifications | List notifications. client_token events carry the client-side token, a value Paddle.js uses in browser code; api_key events mask the key. |
| GET | notifications/{id} | read | notifications | Get a notification. client_token events carry the client-side token, a value Paddle.js uses in browser code; api_key events mask the key. |
| POST | notifications/{id}/replay | write | notifications | Replay a notification. |
| GET | customers/{id}/payment-methods | read | payment methods | List payment methods for a customer. |
| GET | customers/{id}/payment-methods/{id} | read | payment methods | Get a payment method for a customer. |
| DELETE | customers/{id}/payment-methods/{id} | write | payment methods | Delete a payment method for a customer. |
| GET | prices | read | prices | List prices. |
| POST | prices | write | prices | Create a price. |
| GET | prices/{id} | read | prices | Get a price. |
| PATCH | prices/{id} | write | prices | Update a price. |
| POST | pricing-preview | read | pricing preview | Preview prices. |
| GET | products | read | products | List products. |
| POST | products | write | products | Create a product. |
| GET | products/{id} | read | products | Get a product. |
| PATCH | products/{id} | write | products | Update a product. |
| GET | reports | read | reports | List reports. |
| POST | reports | write | reports | Create a report. |
| GET | reports/{id} | read | reports | Get a report. |
| GET | reports/{id}/download-url | read | reports | Get a CSV file for a report. |
| GET | settings/balance-currency | read | settings | Get balance currency settings. |
| PATCH | settings/balance-currency | write | settings | Update balance currency settings. |
| GET | settings/checkout-features | read | settings | Get checkout feature settings. |
| PATCH | settings/checkout-features | write | settings | Update checkout feature settings. |
| GET | settings/checkout-payment-methods | read | settings | Get checkout payment method settings. |
| PATCH | settings/checkout-payment-methods | write | settings | Update checkout payment method settings. |
| GET | settings/checkout-recovery | read | settings | Get checkout recovery settings. |
| PATCH | settings/checkout-recovery | write | settings | Update checkout recovery settings. |
| GET | settings/checkout-styles-overlay | read | settings | Get overlay checkout style settings. |
| PATCH | settings/checkout-styles-overlay | write | settings | Update overlay checkout style settings. |
| GET | settings/checkout-url | read | settings | Get checkout URL settings. |
| PATCH | settings/checkout-url | write | settings | Update checkout URL settings. |
| GET | settings/currency-conversions | read | settings | Get currency conversion settings. |
| PATCH | settings/currency-conversions | write | settings | Update currency conversion settings. |
| GET | settings/statement-descriptor | read | settings | Get statement descriptor settings. |
| PATCH | settings/statement-descriptor | write | settings | Update statement descriptor settings. |
| GET | settings/tax | read | settings | Get tax settings. |
| PATCH | settings/tax | write | settings | Update tax settings. |
| GET | simulations/{id}/runs/{id}/events | read | simulation run events | List events for a simulation run. |
| GET | simulations/{id}/runs/{id}/events/{id} | read | simulation run events | Get an event for a simulation run. |
| POST | simulations/{id}/runs/{id}/events/{id}/replay | write | simulation run events | Replay an event for a simulation run. |
| GET | simulations/{id}/runs | read | simulation runs | List runs for a simulation. |
| POST | simulations/{id}/runs | write | simulation runs | Create a run for a simulation. |
| GET | simulations/{id}/runs/{id} | read | simulation runs | Get a run for a simulation. |
| GET | simulation-types | read | simulation types | List simulation types. |
| GET | simulations | read | simulations | List simulations. |
| POST | simulations | write | simulations | Create a simulation. |
| GET | simulations/{id} | read | simulations | Get a simulation. |
| PATCH | simulations/{id} | write | simulations | Update a simulation. |
| GET | subscriptions/{id}/history | read | subscription history | List history for a subscription. |
| GET | subscriptions | read | subscriptions | List subscriptions. The response includes management_urls, customer portal links that open the subscription’s cancel and payment method forms. |
| GET | subscriptions/{id} | read | subscriptions | Get a subscription. The response includes management_urls, customer portal links that open the subscription’s cancel and payment method forms. |
| PATCH | subscriptions/{id} | write | subscriptions | Update a subscription. |
| POST | subscriptions/{id}/activate | write | subscriptions | Activate a trialing subscription. |
| POST | subscriptions/{id}/cancel | write | subscriptions | Cancel a subscription. |
| POST | subscriptions/{id}/charge | write | subscriptions | Create a one-time charge for a subscription. |
| POST | subscriptions/{id}/charge/preview | read | subscriptions | Preview a one-time charge for a subscription. |
| POST | subscriptions/{id}/pause | write | subscriptions | Pause a subscription. |
| PATCH | subscriptions/{id}/preview | read | subscriptions | Preview an update to a subscription. |
| POST | subscriptions/{id}/resume | write | subscriptions | Resume a paused subscription. |
| GET | subscriptions/{id}/update-payment-method-transaction | write | subscriptions | Get a transaction to update payment method. Kept out of read: for an active subscription it creates a new zero-amount transaction. |
| GET | transactions | read | transactions | List transactions. |
| POST | transactions | write | transactions | Create a transaction. |
| POST | transactions/preview | read | transactions | Preview a transaction. |
| GET | transactions/{id} | read | transactions | Get a transaction. |
| PATCH | transactions/{id} | write | transactions | Update a transaction. |
| GET | transactions/{id}/invoice | read | transactions | Get a PDF invoice for a transaction. |
| POST | transactions/{id}/revise | write | transactions | Revise customer information on a billed or completed transaction. |
| GET | verifications | read | verifications | List verifications. |
| GET | verifications/{id} | read | verifications | Get a verification. |
