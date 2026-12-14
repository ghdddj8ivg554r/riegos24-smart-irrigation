# Riegos24 local Wi-Fi bridge prototype

## Goal
Remove the runtime dependency on Tuya IoT Core for supported Wi-Fi relay devices while retaining the existing 2-channel relay and the Riegos24 multi-tenant backend. No production cutover is part of this prototype.

## Known constraints
- The relay is described by the user as model "2-433", with Wi-Fi 2.4 GHz, Bluetooth and 433.92 MHz RF / EV1527, and is powered from a nominal 24 V source. AC vs DC is not yet confirmed.
- Exact Wi-Fi module/chip, Tuya protocol version, device datapoints, LAN support, and Local Key availability are unknown.
- Site networking is Wi-Fi only; no Ethernet connection is available at the relay location.
- The user may use a low-cost always-on local host, but does not want a full computer purchase unless necessary.
- Existing Render production remains on main. Work only on multi-tenant branch until lab verification.

## Candidate architecture
1. The relay remains on the site's 2.4 GHz Wi-Fi.
2. A low-cost always-on host at the site runs Home Assistant OS (e.g. Raspberry Pi 4/5 or supported mini PC) and the Tuya Local integration, if the exact relay is supported.
3. A dedicated Riegos24 bridge agent on that host maintains an outbound TLS WebSocket connection to the Riegos24 backend on Render. Do not expose Home Assistant or open inbound router ports.
4. Render authenticates each bridge with a per-installation revocable credential; it authorizes commands against installation membership and records desired state / acknowledgements.
5. The bridge sends commands to Home Assistant's local API; Home Assistant / Tuya Local sends local LAN commands to the relay.
6. The bridge reports actual state, connectivity and command acknowledgements to Render. A command is not marked successful merely because it was queued.
7. On loss of internet or backend connectivity, local Home Assistant automations provide bounded safety behavior; the exact safe policy must be defined and tested for irrigation before deployment.

## Important feasibility caveat
Tuya Local does not make every Tuya device compatible. It generally requires device IP/host, device ID, Local Key and a supported protocol version/device datapoint definition. Some devices permit only one local client connection. Local Key may be obtained through supported account/device configuration flows; do not request or store Smart Life passwords in Riegos24. Do not assume that an expired IoT Core subscription makes Local Key retrieval possible or impossible without testing the account and device-specific path.

If the relay is not supported by Tuya Local, inspect the physical module marking and firmware/chip before considering OpenBeken or another firmware. Never flash until exact hardware and pin mapping are verified; preserve the original firmware/configuration and establish a recovery path.

## Prototype phases
### Phase 0 — identify and preserve
- Photograph actual relay board/module markings without opening energized equipment.
- Identify exact Tuya product ID/model, chip/module marking, and device datapoints.
- Confirm supply label: 24 V AC or 24 V DC. Do not infer from listing copy.
- Record existing zone mapping and interlock/retained/pulse mode.
- Reserve a DHCP address for the relay on the site Wi-Fi if router permits.

### Phase 1 — local-only proof
- Use a temporary Home Assistant instance on existing spare hardware if available; otherwise choose a low-cost supported host only after relay compatibility is established.
- Install Tuya Local and attempt discovery/configuration without removing or re-pairing the device.
- Obtain device ID, IP, Local Key and protocol version through a supported route; store secrets only in the local host's secret store.
- Verify read state and one channel at a time, then off, then second channel. Confirm interlock behavior and feedback. Do not use a live irrigation valve until a safe test load / isolated bench test passes.
- If Local Key or support is unavailable, stop; evaluate alternate device-local protocol only after hardware identification.

### Phase 2 — Riegos24 bridge
- Build a small bridge agent with outbound WSS/TLS, per-installation credential rotation, heartbeat, command IDs, idempotency, expiry, and acknowledgements.
- Keep Home Assistant API credentials local to the site; never expose them to browsers or Render.
- Backend validates tenant membership and bridge-to-installation assignment before dispatch.
- Enforce one active zone per installation, hard maximum run duration, command timeout, fail-safe OFF policy, and manual override.
- Distinguish desired state from reported physical state. Mark unavailable/unknown when heartbeat or state feedback expires.

### Phase 3 — safe irrigation logic
- Keep schedules and weather decisions centrally coordinated, but execute a locally cached schedule if connectivity loss behavior is explicitly approved.
- Local watchdog must turn outputs OFF at max runtime and prevent simultaneous zones if that is the installation's required hydraulic policy.
- If state cannot be verified, do not start a new watering sequence.
- Test power loss, Wi-Fi loss, internet loss, Render restart, duplicate commands, delayed acknowledgements, and reconnection.

### Phase 4 — multi-tenant pilot
- Pilot one installation only, then two independent installations.
- Verify cross-tenant isolation, bridge credential revocation, reconnect, event audit, and no production impact.
- Production migration only after explicit user approval and rollback plan.

## Initial decision
Preferred path: Home Assistant + Tuya Local + Riegos24 outbound bridge agent. No ESP32 or firmware flashing in the first prototype. The relay supply type and actual module are still unknown; electrical changes are out of scope until confirmed by a qualified person.
