# Tessie access policy

An access policy limits which endpoints Tessie connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/tessie#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Tessie: its 24 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create tessie --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "{id}/drivers"},
    {"method": "GET", "path": "{id}/roles"},
    {"method": "GET", "path": "{id}/fleet_telemetry_config"},
    {"method": "GET", "path": "battery_health"},
    {"method": "GET", "path": "charging_invoices"},
    {"method": "GET", "path": "vehicles"},
    {"method": "GET", "path": "{id}/battery"},
    {"method": "GET", "path": "{id}/battery_health"},
    {"method": "GET", "path": "{id}/charges"},
    {"method": "GET", "path": "{id}/consumption_since_charge"},
    {"method": "GET", "path": "{id}/drives"},
    {"method": "GET", "path": "{id}/firmware_alerts"},
    {"method": "GET", "path": "{id}/idles"},
    {"method": "GET", "path": "{id}/last_idle_state"},
    {"method": "GET", "path": "{id}/location"},
    {"method": "GET", "path": "{id}/map"},
    {"method": "GET", "path": "{id}/path"},
    {"method": "GET", "path": "{id}/plate"},
    {"method": "GET", "path": "{id}/release_notes/{id}"},
    {"method": "GET", "path": "{id}/state"},
    {"method": "GET", "path": "{id}/states"},
    {"method": "GET", "path": "{id}/status"},
    {"method": "GET", "path": "{id}/tire_pressure"},
    {"method": "GET", "path": "{id}/weather"}
  ],
  "deny": []
}
```

## Endpoints

The Tessie endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| POST | {id}/command/disable_guest | write | driver management | Disable Guest Mode. Acts on the vehicle. |
| POST | {id}/command/enable_guest | write | driver management | Enable Guest Mode. Acts on the vehicle. |
| GET | {id}/drivers | read | driver management | Get Drivers. |
| POST | {id}/drivers/{id}/delete | write | driver management | Delete Driver. |
| GET | {id}/invitations | write | driver management | Get Invitations. Kept out of read: returns pending invitations’ share links and codes, which grant access to the vehicle. |
| POST | {id}/invitations | write | driver management | Create an Invitation. |
| POST | {id}/invitations/{id}/revoke | write | driver management | Revoke an Invitation. |
| GET | {id}/roles | read | driver management | Get Roles. |
| POST | {id}/roles | write | driver management | Set Roles. |
| DELETE | {id}/fleet_telemetry_config | write | telemetry configuration | Delete Telemetry Config. |
| GET | {id}/fleet_telemetry_config | read | telemetry configuration | Get Telemetry Config. |
| POST | {id}/fleet_telemetry_config | write | telemetry configuration | Set Telemetry Config. |
| POST | {id}/command/activate_front_trunk | write | vehicle commands | Front Trunk. Acts on the vehicle. |
| POST | {id}/command/activate_rear_trunk | write | vehicle commands | Rear Trunk. Acts on the vehicle. |
| POST | {id}/command/add_charge_schedule | write | vehicle commands | Add Charge Schedule. Acts on the vehicle. |
| POST | {id}/command/add_precondition_schedule | write | vehicle commands | Add Precondition Schedule. Acts on the vehicle. |
| POST | {id}/command/cancel_software_update | write | vehicle commands | Cancel Software Update. Acts on the vehicle. |
| POST | {id}/command/clear_speed_limit_pin | write | vehicle commands | Clear Speed Limit PIN. Acts on the vehicle. |
| POST | {id}/command/close_charge_port | write | vehicle commands | Close Charge Port. Acts on the vehicle. |
| POST | {id}/command/close_sunroof | write | vehicle commands | Close Sunroof. Acts on the vehicle. |
| POST | {id}/command/close_tonneau | write | vehicle commands | Close Tonneau. Acts on the vehicle. |
| POST | {id}/command/close_windows | write | vehicle commands | Close Windows. Acts on the vehicle. |
| POST | {id}/command/disable_keep_accessory_power_mode | write | vehicle commands | Disable Keep Accessory Power Mode. Acts on the vehicle. |
| POST | {id}/command/disable_low_power_mode | write | vehicle commands | Disable Low Power Mode. Acts on the vehicle. |
| POST | {id}/command/disable_sentry | write | vehicle commands | Disable Sentry Mode. Acts on the vehicle. |
| POST | {id}/command/disable_speed_limit | write | vehicle commands | Disable Speed Limit. Acts on the vehicle. |
| POST | {id}/command/disable_valet | write | vehicle commands | Disable Valet Mode. Acts on the vehicle. |
| POST | {id}/command/enable_keep_accessory_power_mode | write | vehicle commands | Enable Keep Accessory Power Mode. Acts on the vehicle. |
| POST | {id}/command/enable_low_power_mode | write | vehicle commands | Enable Low Power Mode. Acts on the vehicle. |
| POST | {id}/command/enable_sentry | write | vehicle commands | Enable Sentry Mode. Acts on the vehicle. |
| POST | {id}/command/enable_speed_limit | write | vehicle commands | Enable Speed Limit. Acts on the vehicle. |
| POST | {id}/command/enable_valet | write | vehicle commands | Enable Valet Mode. Acts on the vehicle. |
| POST | {id}/command/flash | write | vehicle commands | Flash Lights. Acts on the vehicle. |
| POST | {id}/command/honk | write | vehicle commands | Honk. Acts on the vehicle. |
| POST | {id}/command/lock | write | vehicle commands | Lock. Acts on the vehicle. |
| POST | {id}/command/open_charge_port | write | vehicle commands | Open Charge Port. Acts on the vehicle. |
| POST | {id}/command/open_tonneau | write | vehicle commands | Open Tonneau. Acts on the vehicle. |
| POST | {id}/command/remote_boombox | write | vehicle commands | Boombox. Acts on the vehicle. |
| POST | {id}/command/remote_start | write | vehicle commands | Enable Keyless Driving. Acts on the vehicle. |
| POST | {id}/command/remove_charge_schedule | write | vehicle commands | Remove Charge Schedule. Acts on the vehicle. |
| POST | {id}/command/remove_precondition_schedule | write | vehicle commands | Remove Precondition Schedule. Acts on the vehicle. |
| POST | {id}/command/schedule_software_update | write | vehicle commands | Schedule Software Update. Acts on the vehicle. |
| POST | {id}/command/set_bioweapon_mode | write | vehicle commands | Set Bio Defense Mode. Acts on the vehicle. |
| POST | {id}/command/set_cabin_overheat_protection | write | vehicle commands | Set Cabin Overheat Protection. Acts on the vehicle. |
| POST | {id}/command/set_charge_limit | write | vehicle commands | Set Charge Limit. Acts on the vehicle. |
| POST | {id}/command/set_charging_amps | write | vehicle commands | Set Charging Amps. Acts on the vehicle. |
| POST | {id}/command/set_climate_keeper_mode | write | vehicle commands | Set Climate Keeper Mode. Acts on the vehicle. |
| POST | {id}/command/set_cop_temp | write | vehicle commands | Set Cabin Overheat Protection Temp. Acts on the vehicle. |
| POST | {id}/command/set_scheduled_charging | write | vehicle commands | Set Scheduled Charging. Acts on the vehicle. |
| POST | {id}/command/set_scheduled_departure | write | vehicle commands | Set Scheduled Departure. Acts on the vehicle. |
| POST | {id}/command/set_seat_cool | write | vehicle commands | Set Seat Cooling. Acts on the vehicle. |
| POST | {id}/command/set_seat_heat | write | vehicle commands | Set Seat Heating. Acts on the vehicle. |
| POST | {id}/command/set_speed_limit | write | vehicle commands | Set Speed Limit. Acts on the vehicle. |
| POST | {id}/command/set_temperatures | write | vehicle commands | Set Temperature. Acts on the vehicle. |
| POST | {id}/command/share | write | vehicle commands | Share. Acts on the vehicle. |
| POST | {id}/command/start_charging | write | vehicle commands | Start Charging. Acts on the vehicle. |
| POST | {id}/command/start_climate | write | vehicle commands | Start Climate. Acts on the vehicle. |
| POST | {id}/command/start_max_defrost | write | vehicle commands | Start Defrost. Acts on the vehicle. |
| POST | {id}/command/start_steering_wheel_heater | write | vehicle commands | Start Steering Wheel Heater. Acts on the vehicle. |
| POST | {id}/command/stop_charging | write | vehicle commands | Stop Charging. Acts on the vehicle. |
| POST | {id}/command/stop_climate | write | vehicle commands | Stop Climate. Acts on the vehicle. |
| POST | {id}/command/stop_max_defrost | write | vehicle commands | Stop Defrost. Acts on the vehicle. |
| POST | {id}/command/stop_steering_wheel_heater | write | vehicle commands | Stop Steering Wheel Heater. Acts on the vehicle. |
| POST | {id}/command/trigger_homelink | write | vehicle commands | Trigger HomeLink. Acts on the vehicle. |
| POST | {id}/command/unlock | write | vehicle commands | Unlock. Acts on the vehicle. |
| POST | {id}/command/vent_sunroof | write | vehicle commands | Vent Sunroof. Acts on the vehicle. |
| POST | {id}/command/vent_windows | write | vehicle commands | Vent Windows. Acts on the vehicle. |
| POST | {id}/wake | write | vehicle commands | Wake. Acts on the vehicle. |
| GET | battery_health | read | vehicle data | Get Battery Health. |
| GET | charging_invoices | read | vehicle data | Get All Charging Invoices. |
| GET | vehicles | read | vehicle data | Get Vehicles. The vehicle state can include a backseat_token from Tesla, which is a credential. |
| GET | {id}/battery | read | vehicle data | Get Battery. |
| GET | {id}/battery_health | read | vehicle data | Get Battery Health Measurements. |
| GET | {id}/charges | read | vehicle data | Get Charges. |
| POST | {id}/charges/{id}/set_cost | write | vehicle data | Set Charge Cost. |
| GET | {id}/consumption_since_charge | read | vehicle data | Get Consumption. |
| GET | {id}/drives | read | vehicle data | Get Drives. Returns the vehicle’s precise location history. |
| POST | {id}/drives/set_tag | write | vehicle data | Set Drive Tag. |
| GET | {id}/firmware_alerts | read | vehicle data | Get Firmware Alerts. |
| GET | {id}/idles | read | vehicle data | Get Idles. |
| GET | {id}/last_idle_state | read | vehicle data | Get Last Idle State. |
| GET | {id}/location | read | vehicle data | Get Location. Returns the vehicle’s current coordinates and address. |
| GET | {id}/map | read | vehicle data | Get Map. |
| GET | {id}/path | read | vehicle data | Get Driving Path. Returns the vehicle’s precise location history. |
| GET | {id}/plate | read | vehicle data | Get License Plate. |
| POST | {id}/plate | write | vehicle data | Set License Plate. |
| GET | {id}/release_notes/{id} | read | vehicle data | Get Release Notes. |
| GET | {id}/state | read | vehicle data | Get Vehicle. The vehicle state can include a backseat_token from Tesla, which is a credential. |
| GET | {id}/states | read | vehicle data | Get Historical States. |
| GET | {id}/status | read | vehicle data | Get Status. |
| GET | {id}/tire_pressure | read | vehicle data | Get Tire Pressure. |
| GET | {id}/weather | read | vehicle data | Get Weather. |
