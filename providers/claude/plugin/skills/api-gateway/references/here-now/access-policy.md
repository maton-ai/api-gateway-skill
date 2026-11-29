# here.now access policy

An access policy limits which endpoints here.now connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/here-now#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for here.now: its 47 read-only endpoints, plus deny rules for the 1 write endpoint a read rule would otherwise match. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create here-now --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v1/analytics"},
    {"method": "GET", "path": "api/v1/publishes/{id}/analytics"},
    {"method": "GET", "path": "api/v1/me/email-change"},
    {"method": "GET", "path": "api/v1/me/payment-methods"},
    {"method": "GET", "path": "api/v1/registrar/check/{id}"},
    {"method": "GET", "path": "api/v1/registrar/domains"},
    {"method": "GET", "path": "api/v1/registrar/payment-method"},
    {"method": "GET", "path": "api/v1/registrar/search"},
    {"method": "GET", "path": "api/v1/registrar/{id}"},
    {"method": "GET", "path": "api/v1/registrar/{id}/records"},
    {"method": "GET", "path": "api/v1/domains"},
    {"method": "GET", "path": "api/v1/domains/{id}"},
    {"method": "GET", "path": "api/v1/handle"},
    {"method": "GET", "path": "api/v1/links"},
    {"method": "GET", "path": "api/v1/links/**"},
    {"method": "GET", "path": "api/v1/mounts"},
    {"method": "GET", "path": "api/v1/mounts/**"},
    {"method": "GET", "path": "api/v1/publish/{id}/primary-domain"},
    {"method": "GET", "path": "api/v1/vanity-urls"},
    {"method": "GET", "path": "api/v1/vanity-urls/domain"},
    {"method": "GET", "path": "api/v1/vanity-urls/subdomain"},
    {"method": "GET", "path": "api/v1/vanity-urls/subdomain/availability"},
    {"method": "GET", "path": "api/v1/drives"},
    {"method": "GET", "path": "api/v1/drives/{id}"},
    {"method": "GET", "path": "api/v1/drives/{id}/files"},
    {"method": "GET", "path": "api/v1/drives/{id}/files/**"},
    {"method": "GET", "path": "api/v1/drives/{id}/tokens"},
    {"method": "GET", "path": "api/v1/folders"},
    {"method": "GET", "path": "api/v1/profile"},
    {"method": "GET", "path": "api/v1/profile/sites"},
    {"method": "GET", "path": "api/v1/publishes/{id}/data/{id}"},
    {"method": "GET", "path": "api/v1/publishes/{id}/data/{id}/{id}"},
    {"method": "GET", "path": "api/v1/publish/{id}"},
    {"method": "GET", "path": "api/v1/publish/{id}/access"},
    {"method": "GET", "path": "api/v1/publish/{id}/files"},
    {"method": "GET", "path": "api/v1/publish/{id}/files/**"},
    {"method": "GET", "path": "api/v1/publish/{id}/versions"},
    {"method": "GET", "path": "api/v1/publishes"},
    {"method": "GET", "path": "api/v1/publishes/search"},
    {"method": "GET", "path": "api/v1/me/variables"},
    {"method": "GET", "path": "api/v1/accounts"},
    {"method": "GET", "path": "api/v1/accounts/subdomain-availability"},
    {"method": "GET", "path": "api/v1/accounts/{id}/domain-rules"},
    {"method": "GET", "path": "api/v1/accounts/{id}/invites"},
    {"method": "GET", "path": "api/v1/accounts/{id}/members"},
    {"method": "GET", "path": "api/v1/accounts/{id}/site-labels"},
    {"method": "GET", "path": "api/v1/me/invites"}
  ],
  "deny": [
    {"method": "GET", "path": "api/v1/drives/default"}
  ]
}
```

## Endpoints

The here.now endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | `api/v1/analytics` | read | analytics | Get account analytics. |
| GET | `api/v1/publishes/{id}/analytics` | read | analytics | Get Site analytics. |
| DELETE | `api/v1/me/email-change` | write | auth | Cancel the pending email change. |
| GET | `api/v1/me/email-change` | read | auth | Pending account email change. |
| POST | `api/v1/me/email-change` | write | auth | Start moving the account to a new email address. |
| POST | `api/v1/me/email-change/confirm` | write | auth | Confirm the email change with the emailed code. |
| GET | `api/v1/me/keys` | write | auth | List API keys. Kept out of read: returns every API key on the account in plaintext. |
| POST | `api/v1/me/keys` | write | auth | Create a named API key. |
| DELETE | `api/v1/me/keys/{id}` | write | auth | Revoke an API key. |
| GET | `api/v1/me/payment-methods` | read | billing | Saved payment methods and the account default. |
| POST | `api/v1/me/payment-methods` | write | billing | Get a hosted page where the user saves a card. |
| PUT | `api/v1/me/payment-methods/default` | write | billing | Make a saved method the account default. |
| DELETE | `api/v1/me/payment-methods/{id}` | write | billing | Remove a saved payment method. |
| GET | `api/v1/registrar/check/{id}` | read | domain purchasing | Authoritative availability and price for one domain. |
| GET | `api/v1/registrar/domains` | read | domain purchasing | List domains bought through here.now. |
| GET | `api/v1/registrar/payment-method` | read | domain purchasing | Saved card and accepted payment methods for domain purchases (alias). |
| POST | `api/v1/registrar/payment-method` | write | domain purchasing | Get a hosted page where the user saves a card (alias). |
| PUT | `api/v1/registrar/payment-method` | write | domain purchasing | Make a saved method the account default (alias). |
| DELETE | `api/v1/registrar/payment-method/{id}` | write | domain purchasing | Remove a saved payment method (alias). |
| POST | `api/v1/registrar/purchase` | write | domain purchasing | Buy a domain and connect it. |
| GET | `api/v1/registrar/search` | read | domain purchasing | Search domains to buy. |
| GET | `api/v1/registrar/{id}` | read | domain purchasing | One purchased domain. |
| PATCH | `api/v1/registrar/{id}` | write | domain purchasing | Turn auto-renew on or off. |
| GET | `api/v1/registrar/{id}/records` | read | domain purchasing | DNS records at the registrar. |
| PUT | `api/v1/registrar/{id}/records` | write | domain purchasing | Replace the editable DNS records. |
| GET | `api/v1/registrar/{id}/transfer` | write | domain purchasing | Transfer-out authorization code. Kept out of read: returns the domain’s transfer authorization code. |
| GET | `api/v1/domains` | read | domains | List custom domains. |
| POST | `api/v1/domains` | write | domains | Add a custom domain. |
| DELETE | `api/v1/domains/{id}` | write | domains | Remove a custom domain. |
| GET | `api/v1/domains/{id}` | read | domains | Get custom domain status. |
| DELETE | `api/v1/handle` | write | domains | Release the vanity subdomain (alias). |
| GET | `api/v1/handle` | read | domains | Get the vanity subdomain and its mounts. |
| POST | `api/v1/handle` | write | domains | Turn on the vanity subdomain (alias). |
| GET | `api/v1/links` | read | domains | List subdomain handle or domain links (deprecated alias of /api/v1/mounts). |
| POST | `api/v1/links` | write | domains | Create a link (deprecated alias of POST /api/v1/mounts). |
| DELETE | `api/v1/links/**` | write | domains | Delete a link (deprecated alias of DELETE /api/v1/mounts/{mount_path}). |
| GET | `api/v1/links/**` | read | domains | Get a link (deprecated alias of GET /api/v1/mounts/{mount_path}). |
| PATCH | `api/v1/links/**` | write | domains | Update a link (deprecated alias of PATCH /api/v1/mounts/{mount_path}). |
| GET | `api/v1/mounts` | read | domains | List vanity subdomain or domain mounts. |
| POST | `api/v1/mounts` | write | domains | Mount a Site at a vanity subdomain/domain path. |
| DELETE | `api/v1/mounts/**` | write | domains | Delete a mount. |
| GET | `api/v1/mounts/**` | read | domains | Get a mount. |
| PATCH | `api/v1/mounts/**` | write | domains | Update a mount. |
| GET | `api/v1/publish/{id}/primary-domain` | read | domains | Get a Site’s primary domain. |
| PUT | `api/v1/publish/{id}/primary-domain` | write | domains | Set or clear a Site’s primary domain. |
| GET | `api/v1/vanity-urls` | read | domains | Both vanity roots at a glance. |
| DELETE | `api/v1/vanity-urls/domain` | write | domains | Turn off the vanity domain. |
| GET | `api/v1/vanity-urls/domain` | read | domains | Vanity domain state. |
| PUT | `api/v1/vanity-urls/domain` | write | domains | Turn on the vanity domain. |
| POST | `api/v1/vanity-urls/domain/provisioning` | write | domains | Retry vanity domain provisioning. |
| POST | `api/v1/vanity-urls/name-existing-sites` | write | domains | Name the Sites that predate the vanity subdomain. |
| DELETE | `api/v1/vanity-urls/subdomain` | write | domains | Release the vanity subdomain. |
| GET | `api/v1/vanity-urls/subdomain` | read | domains | Vanity subdomain state. |
| PUT | `api/v1/vanity-urls/subdomain` | write | domains | Turn on the vanity subdomain. |
| GET | `api/v1/vanity-urls/subdomain/availability` | read | domains | Is a vanity subdomain name available. |
| POST | `api/v1/vanity-urls/subdomain/provisioning` | write | domains | Retry vanity subdomain provisioning. |
| GET | `api/v1/drives` | read | drives | List account Drives. |
| POST | `api/v1/drives` | write | drives | Create a Drive. |
| GET | `api/v1/drives/default` | write | drives | Get or create the default Drive. Kept out of read: creates the default Drive when it is missing. |
| DELETE | `api/v1/drives/{id}` | write | drives | Soft-delete a Drive. |
| GET | `api/v1/drives/{id}` | read | drives | Get Drive details. |
| PATCH | `api/v1/drives/{id}` | write | drives | Patch Drive metadata. |
| GET | `api/v1/drives/{id}/files` | read | drives | List Drive files. |
| PATCH | `api/v1/drives/{id}/files` | write | drives | Apply a batch of Drive file operations. |
| DELETE | `api/v1/drives/{id}/files/**` | write | drives | Delete a Drive file or prefix. |
| GET | `api/v1/drives/{id}/files/**` | read | drives | Read a Drive file. |
| POST | `api/v1/drives/{id}/files/finalize` | write | drives | Finalize a staged Drive upload. |
| POST | `api/v1/drives/{id}/files/move` | write | drives | Move a Drive file. |
| POST | `api/v1/drives/{id}/files/uploads` | write | drives | Stage a Drive file write. |
| GET | `api/v1/drives/{id}/tokens` | read | drives | List Drive tokens. |
| POST | `api/v1/drives/{id}/tokens` | write | drives | Create a scoped Drive token. |
| DELETE | `api/v1/drives/{id}/tokens/{id}` | write | drives | Revoke a Drive token. |
| GET | `api/v1/folders` | read | folders | List the account’s folders. |
| POST | `api/v1/folders` | write | folders | Create a folder. |
| DELETE | `api/v1/folders/{id}` | write | folders | Delete a folder. |
| PATCH | `api/v1/folders/{id}` | write | folders | Rename a folder. |
| GET | `api/v1/profile` | read | profiles | Get profile settings. |
| PATCH | `api/v1/profile` | write | profiles | Update profile settings. |
| GET | `api/v1/profile/sites` | read | profiles | List Sites on profile. |
| POST | `api/v1/profile/sites` | write | profiles | Add Site to profile. |
| DELETE | `api/v1/profile/sites/{id}` | write | profiles | Remove Site from profile. |
| PATCH | `api/v1/profile/username` | write | profiles | Change profile username. |
| GET | `api/v1/publishes/{id}/data/{id}` | read | site data | List Site Data records. |
| POST | `api/v1/publishes/{id}/data/{id}` | write | site data | Create a Site Data record. |
| DELETE | `api/v1/publishes/{id}/data/{id}/{id}` | write | site data | Delete a Site Data record. |
| GET | `api/v1/publishes/{id}/data/{id}/{id}` | read | site data | Get a Site Data record. |
| PATCH | `api/v1/publishes/{id}/data/{id}/{id}` | write | site data | Patch a Site Data record. |
| POST | `api/v1/publish` | write | sites | Create a Site. |
| POST | `api/v1/publish/from-drive` | write | sites | Publish a Drive version as a Site. |
| DELETE | `api/v1/publish/{id}` | write | sites | Delete a Site. |
| GET | `api/v1/publish/{id}` | read | sites | Get Site details. |
| PUT | `api/v1/publish/{id}` | write | sites | Update an existing Site. |
| GET | `api/v1/publish/{id}/access` | read | sites | Read the Site access policy. |
| PATCH | `api/v1/publish/{id}/access` | write | sites | Update Site access mode and allowlists. |
| POST | `api/v1/publish/{id}/access/invites` | write | sites | Send invite emails for an existing access policy. |
| POST | `api/v1/publish/{id}/claim` | write | sites | Claim an anonymous Site. |
| POST | `api/v1/publish/{id}/duplicate` | write | sites | Duplicate a Site. |
| GET | `api/v1/publish/{id}/files` | read | sites | List the live version’s files. |
| GET | `api/v1/publish/{id}/files/**` | read | sites | Read one file from the live version. |
| POST | `api/v1/publish/{id}/finalize` | write | sites | Finalize a pending Site version. |
| PATCH | `api/v1/publish/{id}/metadata` | write | sites | Patch Site metadata and access controls. |
| POST | `api/v1/publish/{id}/uploads/refresh` | write | sites | Refresh upload URLs for a pending Site version. |
| GET | `api/v1/publish/{id}/versions` | read | sites | List a Site’s published versions. |
| DELETE | `api/v1/publish/{id}/versions/{id}` | write | sites | Permanently delete a recorded version. |
| POST | `api/v1/publish/{id}/versions/{id}/restore` | write | sites | Restore a recorded version as the live Site. |
| GET | `api/v1/publishes` | read | sites | List account Sites. |
| GET | `api/v1/publishes/search` | read | sites | Search account Sites. |
| POST | `api/v1/support` | write | support | Send an authenticated support request. |
| GET | `api/v1/me/variables` | read | variables | List service variables. |
| DELETE | `api/v1/me/variables/{id}` | write | variables | Delete a service variable. |
| PUT | `api/v1/me/variables/{id}` | write | variables | Create or update a service variable. |
| GET | `api/v1/accounts` | read | workspaces | List accounts available to the caller. |
| POST | `api/v1/accounts` | write | workspaces | Create a workspace. |
| GET | `api/v1/accounts/subdomain-availability` | read | workspaces | Check workspace subdomain availability. |
| DELETE | `api/v1/accounts/{id}` | write | workspaces | Delete a workspace. |
| PATCH | `api/v1/accounts/{id}` | write | workspaces | Rename a workspace or set its icon. |
| GET | `api/v1/accounts/{id}/domain-rules` | read | workspaces | List auto-join domain rules. |
| POST | `api/v1/accounts/{id}/domain-rules` | write | workspaces | Create an auto-join domain rule. |
| POST | `api/v1/accounts/{id}/domain-rules/apply` | write | workspaces | Join a workspace via a matching domain rule. |
| DELETE | `api/v1/accounts/{id}/domain-rules/{id}` | write | workspaces | Disable an auto-join domain rule. |
| GET | `api/v1/accounts/{id}/invites` | read | workspaces | List pending workspace invites. |
| POST | `api/v1/accounts/{id}/invites` | write | workspaces | Send a workspace invite. |
| DELETE | `api/v1/accounts/{id}/invites/{id}` | write | workspaces | Revoke a workspace invite. |
| POST | `api/v1/accounts/{id}/invites/{id}/accept` | write | workspaces | Accept a workspace invite. |
| POST | `api/v1/accounts/{id}/invites/{id}/decline` | write | workspaces | Decline a workspace invite. |
| GET | `api/v1/accounts/{id}/members` | read | workspaces | List workspace members. |
| POST | `api/v1/accounts/{id}/members` | write | workspaces | Add a workspace member directly. |
| DELETE | `api/v1/accounts/{id}/members/{id}` | write | workspaces | Remove a member or leave the workspace. |
| PATCH | `api/v1/accounts/{id}/members/{id}` | write | workspaces | Change a member’s role. |
| POST | `api/v1/accounts/{id}/provisioning` | write | workspaces | Provision a workspace subdomain. |
| GET | `api/v1/accounts/{id}/site-labels` | read | workspaces | List workspace Site labels. |
| POST | `api/v1/accounts/{id}/site-labels` | write | workspaces | Assign a workspace Site label. |
| DELETE | `api/v1/accounts/{id}/site-labels/{id}` | write | workspaces | Remove a workspace Site label. |
| PATCH | `api/v1/accounts/{id}/site-labels/{id}` | write | workspaces | Rename a workspace Site label. |
| GET | `api/v1/me/invites` | read | workspaces | List the caller’s pending workspace invites. |
