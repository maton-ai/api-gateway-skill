# Google Maps access policy

An access policy limits which endpoints Google Maps connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/google-maps#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Google Maps: its 16 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create google-maps --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "POST", "path": "v1:validateAddress"},
    {"method": "GET", "path": "maps/api/elevation/json"},
    {"method": "GET", "path": "maps/api/geocode/json"},
    {"method": "GET", "path": "v4beta/geocode/address/{id}"},
    {"method": "GET", "path": "v4beta/geocode/location/{id}"},
    {"method": "GET", "path": "v4beta/geocode/places/{id}"},
    {"method": "GET", "path": "v1/places/{id}"},
    {"method": "GET", "path": "v1/places/{id}/photos/{id}/media"},
    {"method": "POST", "path": "v1/places:autocomplete"},
    {"method": "POST", "path": "v1/places:searchNearby"},
    {"method": "POST", "path": "v1/places:searchText"},
    {"method": "POST", "path": "directions/v2:computeRoutes"},
    {"method": "POST", "path": "distanceMatrix/v2:computeRouteMatrix"},
    {"method": "GET", "path": "maps/api/directions/json"},
    {"method": "GET", "path": "maps/api/distancematrix/json"},
    {"method": "GET", "path": "maps/api/timezone/json"}
  ],
  "deny": []
}
```

## Endpoints

The Google Maps endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| POST | `v1:provideValidationFeedback` | write | address validation | Send feedback on the outcome of an address validation (Address Validation API). |
| POST | `v1:validateAddress` | read | address validation | Validate and standardize a postal address (Address Validation API). |
| GET | `maps/api/elevation/json` | read | elevation | Get the elevation of locations or a path (Elevation API). |
| GET | `maps/api/geocode/json` | read | geocoding | Geocode or reverse geocode (Geocoding API web service). |
| GET | `v4beta/geocode/address/{id}` | read | geocoding | Geocode an address to coordinates (Geocoding API v4). |
| GET | `v4beta/geocode/location/{id}` | read | geocoding | Reverse geocode a location to addresses (Geocoding API v4). |
| GET | `v4beta/geocode/places/{id}` | read | geocoding | Geocode a place ID (Geocoding API v4). |
| GET | `v1/places/{id}` | read | places | Get a place’s details (Places API (New)). |
| GET | `v1/places/{id}/photos/{id}/media` | read | places | Get a place photo (Places API (New)). |
| POST | `v1/places:autocomplete` | read | places | Autocomplete place and query predictions (Places API (New)). |
| POST | `v1/places:searchNearby` | read | places | Search for places near a location (Places API (New)). |
| POST | `v1/places:searchText` | read | places | Search for places by text query (Places API (New)). |
| POST | `directions/v2:computeRoutes` | read | routes | Compute a route between an origin and a destination (Routes API). |
| POST | `distanceMatrix/v2:computeRouteMatrix` | read | routes | Compute travel distance and time for a matrix of origins and destinations (Routes API). |
| GET | `maps/api/directions/json` | read | routes | Get directions (Directions API web service). |
| GET | `maps/api/distancematrix/json` | read | routes | Get travel distance and time between places (Distance Matrix API web service). |
| GET | `maps/api/timezone/json` | read | time zone | Get the time zone for a location and time (Time Zone API). |
