# NOBOUND — Architecture

> Status: Early development. This document records design decisions for
> V0.1. Nothing described here is implemented yet, and no statement in
> this document is a device test result. Items marked **To validate**
> are theoretically feasible but unproven on real hardware.
>
> Decision records: see [adr/](adr/README.md). This document was revised
> following an independent V0.1 architecture review of commit
> `f2834a27`.

## Principles

- **Offline-first**: the local database (Room) is the single source of
  truth for the UI. The network/transport layer synchronizes; it does
  not drive the UI.
- **Outbox pattern**: outgoing messages are written locally first, then
  delivered by a delivery engine with retry. See
  [ADR-006](adr/ADR-006-message-delivery-ack-outbox.md).
- **At-least-once delivery + idempotent receive**: duplicates are
  expected and deduplicated; loss is prevented by acknowledging only
  after the receiver has committed the message to its database.
- **Authenticated encryption from V0.1**: identity authentication and
  encryption are not a later phase. See
  [ADR-003](adr/ADR-003-identity-and-contact-verification.md) and
  [ADR-004](adr/ADR-004-noise-protocol-and-library-selection.md).
- **User-controlled nearby mode**: BLE scanning/advertising runs only
  inside a foreground service that the user explicitly starts and can
  stop. There is no always-on background discovery in V0.1. See
  [ADR-005](adr/ADR-005-foreground-service-and-workmanager.md).
- **Transport is a link, not a message pipe**: ACK, retry,
  deduplication, and encryption live above the transport interface so a
  future transport reuses them. See
  [ADR-001](adr/ADR-001-android-architecture-and-modules.md) and
  [ADR-002](adr/ADR-002-ble-gatt-transport.md).

## Layers (top to bottom)

1. **UI** (Jetpack Compose): reads Room data flows, writes user intents
   (send message, toggle nearby mode) only.
2. **Domain / use cases**: send message, add contact, start/stop
   nearby mode.
3. **Delivery engine**: outbox scheduling, ACK handling,
   deduplication, retry with backoff. It does not know which transport
   is in use.
4. **Secure session layer**: Noise handshake and frame encryption over
   any link. In V0.1 (direct link) this is also the end-to-end
   encryption.
5. **Protocol layer**: frame format, versioning, fragmentation and
   reassembly. Pure Kotlin, unit-testable on the JVM.
6. **Transport API**: nearby node discovery, link establishment,
   bidirectional frame transfer, link capability reporting.
7. **Transport implementations**: BLE GATT in V0.1, plus an in-memory
   fake transport for tests.
8. **Foreground service**: lifecycle container for a nearby session,
   started by the user.
9. **WorkManager**: maintenance work only (cleanup, expiry, backlog
   reminder notifications). WorkManager never runs a BLE session.

## Modules (Gradle)

The project is split into **15 Gradle modules**. See
[ADR-001](adr/ADR-001-android-architecture-and-modules.md) for the
module list and dependency rules. In short: `:core:protocol` and
`:delivery` are pure JVM and heavily tested; feature modules must not
depend on `:transport:ble`; `:delivery` depends only on
`:transport:api`, `:core:protocol`, and `:core:crypto`.

## Transport: BLE GATT (V0.1 first experimental transport)

BLE is the first and only real transport in V0.1, scoped narrowly:
text messages only, only with already-added contacts, only while the
user has nearby mode on. Full design in
[ADR-002](adr/ADR-002-ble-gatt-transport.md): one custom GATT service
with RX (write with response) and TX (notify) characteristics, every
device acting as both central and peripheral, rotating anonymous
advertising tokens, serialized GATT operations, application-level
fragmentation, no system pairing/bonding.

**Not in V0.1**: Wi-Fi Direct, Mesh routing, Google Nearby Connections
(depends on Google Mobile Services, which many devices in the target
market lack, and is closed source), L2CAP CoC, extended advertising.
Mesh, if built later, is a routing layer above the transport, not a
transport itself; the message envelope reserves version/final-recipient
/TTL fields for that possibility.

**To validate** (no device results exist yet): peripheral advertising
support per chipset, negotiated MTU per device, GATT error 133
frequency, OEM background-kill behavior, screen-off behavior, power
consumption, and whether the Android 12+ `neverForLocation` scan
filtering (below) affects discovery of NOBOUND's own custom
advertisements — this is an explicit M1a measurement item, and no
claim of "no impact" is made before it is measured. A BLE feasibility spike (milestone M1a in
[ROADMAP.md](ROADMAP.md)) must produce a measured device matrix before
the transport is treated as viable.

## Identity and security

- Identity is a long-term X25519 static key pair; the public key
  fingerprint is the safety number. Contacts are added only by
  in-person QR code exchange in V0.1; no trust-on-first-use over BLE.
  See [ADR-003](adr/ADR-003-identity-and-contact-verification.md).
- Sessions use the Noise Protocol Framework. The implementation
  library is **not yet selected**; selection criteria and candidates
  are recorded in
  [ADR-004](adr/ADR-004-noise-protocol-and-library-selection.md).
  Hand-rolling X25519 + AES-GCM is explicitly rejected: primitives are
  not a protocol (no authentication, no KDF, no forward secrecy,
  catastrophic nonce-reuse risk).
- Threat model (V0.1): defend against nearby eavesdropping, active
  man-in-the-middle, contact impersonation, replay, tracking via fixed
  advertising content, and basic connection flooding. Out of scope:
  compromised/rooted OS, advanced traffic analysis, unlocked device in
  an attacker's hands.
- Private keys are never stored in plaintext: the identity private key
  is encrypted with an AES key held in Android Keystore. Note that the
  platform JCA XDH (X25519) provider is only available from API 33, so
  on API 29–32 the selected crypto library must supply X25519 itself.
  **To validate** on target devices.

## Message delivery

States — outbound: `QUEUED → TRANSMITTING → DELIVERED`, with
`FAILED` after expiry/permanent error and manual retry back to
`QUEUED`. Inbound: `RECEIVED → READ` (local only; no read receipts in
V0.1). `DELIVERED` means the receiver committed the message to its
database and returned an authenticated ACK — never merely "written to
the BLE buffer". The word "sent" is not used as a state. Full
lifecycle, lease-based crash recovery, backoff, and deduplication
rules: [ADR-006](adr/ADR-006-message-delivery-ack-outbox.md).

## Data model (Room)

Tables: `local_identity`, `contact`, `conversation`, `message`,
`outbox`, `transport_log` (diagnostics ring buffer, no message bodies).
Key rules:

- Unique index on `(sender_id, message_id)` for deduplication;
  `message_id` travels inside the encrypted payload, so it is
  authenticated.
- `message` (display) and `outbox` (delivery scheduling) are separate
  tables; state changes to both happen in one transaction.
- Deleted received messages become tombstones (body cleared) so a
  retransmission is not shown as new; tombstones are cleaned up after
  a retention period.
- Ordering uses a local sort key, never the peer's clock.
- MAC addresses are never used as identity.
- Schema export and migration tests from the first version.
- Whole-database encryption (e.g. SQLCipher) is **not in V0.1**; V0.1
  relies on Android file-based encryption, recorded in the threat
  model.

## Android version and permission differences (API 29–35)

Minimum supported version is Android 10 (API 29). The app targets a
current API level; behavior differences that affect V0.1:

| API | What changes for NOBOUND |
| --- | --- |
| 29–30 (Android 10–11) | BLE scanning requires runtime `ACCESS_FINE_LOCATION` **and** device location services switched on; legacy `BLUETOOTH` / `BLUETOOTH_ADMIN` permissions. Whether a foreground service can keep scanning with the screen off without `ACCESS_BACKGROUND_LOCATION` is **to validate**. V0.1 does not request `ACCESS_BACKGROUND_LOCATION`. |
| 31 (Android 12) | New runtime permissions `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE`; legacy Bluetooth/location permissions capped with `maxSdkVersion="30"`. `BLUETOOTH_SCAN` declared with `neverForLocation` since scan results are never used to derive location. Caveat: with `neverForLocation`, Android filters some BLE beacon advertisements (known cases include iBeacon- and Eddystone-format packets) out of scan results. NOBOUND advertises a custom service, not a beacon format, but whether its advertisements are ever filtered on any Android version/OEM ROM is **to validate** in M1a; it is not assumed to be unaffected. Foreground services generally cannot be started from the background — nearby mode starts from foreground UI. |
| 32 (Android 12L) | No new Bluetooth/notification permission relevant to V0.1; API 31 rules apply. |
| 33 (Android 13) | `POST_NOTIFICATIONS` runtime permission for notifications (including the foreground-service notification visibility and backlog reminders). Denial does not block starting the foreground service, but the notification may be hidden, so the app must request it and explain why. |
| 34 (Android 14) | Every foreground service must declare a type in the manifest and the matching permission. Nearby mode uses type `connectedDevice` + `FOREGROUND_SERVICE_CONNECTED_DEVICE`, and at least one granted Bluetooth runtime permission is a start prerequisite. |
| 35 (Android 15) | `dataSync`/`mediaProcessing` foreground services get a cumulative runtime cap — one reason nearby mode uses `connectedDevice`, not `dataSync`. Some service types cannot be started from `BOOT_COMPLETED`; V0.1 does not start anything at boot regardless. |

QR contact exchange needs the `CAMERA` runtime permission on all
supported versions. Notification channels are required on all
supported versions. Scoped storage rules apply, but V0.1 has no media
messages, so no storage permission is requested.

## Background execution

One rule, stated once here and decided in
[ADR-005](adr/ADR-005-foreground-service-and-workmanager.md): the only
long-running component allowed is a user-started, user-visible,
user-stoppable `connectedDevice` foreground service that runs only
during a nearby session. WorkManager handles maintenance only and must
never start BLE silently in the background.

## Testing stance

- Pure-JVM modules (`:core:protocol`, `:delivery`) get automated tests
  with a fake transport that injects loss, duplication, reordering,
  and link drops. Targets (not results): zero duplicate messages shown,
  zero false `DELIVERED`.
- Device testing follows a matrix across Android versions and OEM
  ROMs; every recorded result must name device model, Android/ROM
  version, and app commit SHA. Until such a report exists, all
  reliability, range, latency, and power statements are **to
  validate**.
