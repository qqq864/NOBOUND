# ADR-005: Foreground Service and WorkManager Split

- Status: Accepted, validation pending
- Date: 2026-12-25

## Context

The original architecture note assigned all background work to
WorkManager and ruled out persistent background services. That
directly conflicts with BLE: scanning, advertising, and GATT connections need
a living process for the duration of a session. WorkManager cannot
provide one — periodic work has a 15-minute minimum interval, timing
is system-chosen, and execution is time-bounded. Conversely, an
always-on background service is unacceptable for battery, store
policy, and user trust.

## Decision

The blanket WorkManager rule is replaced with: **the only long-running
component allowed is a user-started, user-visible, user-stoppable
foreground service of type `connectedDevice`, running only during a
nearby session.**

| Scenario | Component |
| --- | --- |
| User enables nearby mode: scan, advertise, connect, transfer | Foreground service (`connectedDevice`), started from foreground UI |
| Nearby mode idle auto-off | The foreground service's own timer |
| Outbox backlog while nearby mode is off | WorkManager posts a "N messages waiting" notification; it must **not** start BLE silently in the background |
| Message expiry to `FAILED`, diagnostics-log and tombstone cleanup | WorkManager periodic work |
| Boot autostart | Not in V0.1 |

Rules:

- **Not `dataSync` type**: from Android 15 (API 35) it has a
  cumulative runtime cap; `connectedDevice` matches the actual use.
- **No `ACCESS_BACKGROUND_LOCATION`** in V0.1 (store-review burden and
  user-trust cost).
- The service shows a persistent notification with a stop action
  while nearby mode is on.
- WorkManager never runs a BLE session.

## API 29–35 specifics

- **API 29–30**: BLE scanning needs runtime `ACCESS_FINE_LOCATION`
  plus device location services on; legacy `BLUETOOTH` /
  `BLUETOOTH_ADMIN` permissions. Foreground-service types exist as
  manifest metadata from API 29. Whether scanning continues with the
  screen off under a `connectedDevice` service without
  `ACCESS_BACKGROUND_LOCATION` — and whether also declaring the
  `location` type on these versions changes that — is **to validate**
  in the M1a spike. This ADR deliberately does not pre-decide the
  `location` type: declaring it has permission and start-prerequisite
  consequences on newer versions, so the manifest declaration is
  finalized from M1a measurements.
- **API 31**: runtime `BLUETOOTH_SCAN` (declared with
  `neverForLocation`), `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE`.
  `neverForLocation` limitation: with this flag, Android filters some
  BLE beacon advertisements (known cases include iBeacon- and
  Eddystone-format packets) out of scan results, because those are
  the advertisements most usable for positioning. NOBOUND's custom
  service advertisement is not a beacon format, but whether it is
  ever filtered — on any Android version or OEM ROM — is **to
  validate** in the M1a spike (scan for NOBOUND advertisements with
  and without the flag on the device matrix). Until measured, no
  claim is made that discovery is unaffected; if filtering is
  observed, the fallback is dropping `neverForLocation` and
  accepting the location-permission requirement on API 31+.
  legacy permissions capped at `maxSdkVersion="30"`. Foreground
  services generally cannot be started from the background, so nearby
  mode starts from foreground UI.
- **API 32**: no relevant new permission; API 31 rules apply.
- **API 33**: `POST_NOTIFICATIONS` runtime permission. Denial does not
  prevent the service from starting, but its notification may be
  hidden; request the permission with an explanation before first
  enabling nearby mode.
- **API 34**: service type declaration is mandatory;
  `FOREGROUND_SERVICE_CONNECTED_DEVICE` permission required in
  addition to `FOREGROUND_SERVICE`; at least one granted Bluetooth
  runtime permission is a start prerequisite.
- **API 35**: `dataSync`/`mediaProcessing` runtime caps (avoided by
  using `connectedDevice`); some types cannot start from
  `BOOT_COMPLETED` (V0.1 starts nothing at boot).

OEM ROM background-kill behavior (Xiaomi, Huawei/Honor, OPPO, vivo,
Samsung, etc.) is part of the device matrix and **to validate**; the
app must degrade honestly (e.g. tell the user nearby mode was
stopped) rather than pretend to be running.

## Decided / to validate / not in V0.1

- **Decided**: split of responsibilities above; `connectedDevice`
  type; no `dataSync`; no background-location permission; no boot
  autostart; WorkManager maintenance-only.
- **To validate**: API 29–30 screen-off scanning without background
  location; whether the `location` FGS type is needed on API 29–30;
  OEM kill behavior and restart UX; idle auto-off interval; power
  consumption of a nearby session; impact of `neverForLocation` scan
  filtering on discovery of NOBOUND's custom advertisements (M1a).
- **Not in V0.1**: always-on discovery, boot autostart, background
  BLE start by WorkManager, companion-device-manager association.
