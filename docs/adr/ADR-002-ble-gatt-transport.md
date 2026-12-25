# ADR-002: BLE GATT Transport

- Status: Accepted, validation pending
- Date: 2026-12-25

## Context

V0.1 needs a first real transport. Candidates considered: BLE GATT,
Wi-Fi Direct, Google Nearby Connections.

- Wi-Fi Direct shows system dialogs, requires group-owner negotiation,
  and conflicts easily with the device's Wi-Fi connection. Poor first
  transport.
- Nearby Connections depends on Google Mobile Services, which many
  devices in the target market do not have, and is closed source. It
  also conflicts with the "no central service dependency" goal.
- BLE is available on effectively all target devices and needs no
  infrastructure. Its reliability, however, cannot be assumed:
  peripheral-mode support varies by chipset, GATT error 133 occurs in
  the field, and OEM ROMs kill background processes aggressively.
  Reliability must come from application-level ACK and retry
  (ADR-006), not from BLE itself.

## Decision

BLE GATT is the first and only real transport in V0.1, narrowly
scoped: **text only, already-added contacts only, only while the user
has nearby mode manually enabled.**

Design:

- One custom GATT service, two characteristics:
  - RX: central writes with **Write With Response** (built-in flow
    control).
  - TX: peripheral sends via **Notify**, serialized — wait for
    `onNotificationSent` before sending the next packet.
- Every device runs **both** roles simultaneously: advertising + GATT
  server, and scanning + GATT client.
- Simultaneous-connection race: advertisements carry a **random,
  periodically rotating short token** (no identity, nickname, or fixed
  ID, to prevent tracking). The side with the lexicographically
  smaller token initiates the connection; the other waits. On timeout,
  roles reverse and retry.
- After connecting, request a larger MTU (247 or 517). The negotiated
  result varies by device — **to validate**. The application does its
  own fragmentation/reassembly regardless; V0.1 caps a single message
  at roughly 4 KB.
- **All GATT operations go through a single serialized queue**, each
  with a timeout. On failure, `close()` and reconnect with backoff.
  `connectGatt` uses LE transport with autoConnect off. Connection
  priority is raised during transfer.
- **No system pairing/bonding** (dialogs, inconsistent OEM behavior).
  All security is application-layer Noise (ADR-004); the GATT layer
  is unencrypted.
- At startup, check peripheral advertising support. Devices without
  it can only scan/connect as central; the UI must say so explicitly
  instead of failing silently.
- Respect platform scan limits (e.g. scan-start rate limits, and
  unfiltered scans returning nothing with the screen off on older
  Android versions). Nearby mode uses filtered scans.

## Decided / to validate / not in V0.1

- **Decided**: BLE as V0.1 transport with the scope and design above;
  no pairing/bonding; anonymous rotating advertising token.
- **To validate** (M1a spike, measured device matrix — no results
  exist yet): peripheral-mode support per chipset; negotiated MTU;
  GATT 133 frequency; simultaneous-connection race behavior;
  screen-off scan/connect behavior per Android version and OEM ROM;
  range and throughput; power consumption; 2.4 GHz Wi-Fi coexistence;
  whether Android 12+ `neverForLocation` scan filtering ever removes
  NOBOUND's custom advertisements from scan results (see ADR-005).
  If two Android 10 devices cannot sustain foreground bidirectional
  transfer, this decision is re-opened.
- **Not in V0.1**: Wi-Fi Direct, Mesh, Nearby Connections, L2CAP CoC,
  extended advertising (re-evaluate in V0.2 with device data).

## Consequences

- Throughput is low; acceptable for text, and the 4 KB cap keeps
  transfer times bounded.
- Two devices that both lack peripheral mode cannot talk to each
  other in V0.1; the UI must communicate this.
- All reliability guarantees come from ADR-006, so link drops are a
  normal event, not an error path.
