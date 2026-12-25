# NOBOUND — Product Requirements Document

> Status: Draft for early development, revised following an independent
> V0.1 architecture review of commit `f2834a27`. Nothing in this
> document describes implemented or tested functionality. Items marked
> **To validate** are theoretical until measured on real devices.

## 1. Overview

NOBOUND is a planned native Android messenger with an offline-first,
peer-to-peer design. Messages are stored on the device first and
delivered over a direct nearby link when one is available. Local
direct delivery does not depend on internet connectivity: if one
device is online and the other is offline, the online device does not
act as an internet relay in V0.1.

## 2. Target platform

- Android native app, written in Kotlin.
- Minimum Android version: Android 10 (API 29).
- Permission and background-execution differences across API 29–35 are
  specified in [ARCHITECTURE.md](ARCHITECTURE.md#android-version-and-permission-differences-api-29-35).

## 3. Problem

Conventional messengers assume a constant connection to a central
server. When connectivity is poor, intermittent, or unavailable,
composing and reading messages should still work, and sending should
resume automatically instead of failing — and the user should be able
to tell whether the other person actually received a message.

## 4. V0.1 scope (decided)

- **Text messages only**, one-to-one, **only with contacts already
  added** by in-person QR code exchange (see
  [ADR-003](adr/ADR-003-identity-and-contact-verification.md)).
- **BLE GATT is the first and only real transport**, used only while
  the user has manually enabled "nearby mode" (see
  [ADR-002](adr/ADR-002-ble-gatt-transport.md)).
- Local conversation/message storage as the source of truth; compose
  fully offline.
- Outbox queue with visible, unambiguous message states:
  `QUEUED` (排队中) → `TRANSMITTING` (发送中) → `DELIVERED` (已送达,
  meaning the receiver stored the message and acknowledged it), or
  `FAILED` (发送失败) with manual retry. The ambiguous state "sent"
  is not used. See
  [ADR-006](adr/ADR-006-message-delivery-ack-outbox.md).
- **Authentication and encryption are in V0.1**, via the Noise
  Protocol Framework. The implementation library is not yet selected
  (see [ADR-004](adr/ADR-004-noise-protocol-and-library-selection.md)).
- Single message size limit of roughly 4 KB (exact limit to be fixed
  in the protocol design).
- Diagnostics screen/log export for device testing (no message bodies
  in logs).

## 5. Explicitly not in V0.1

Wi-Fi Direct, Mesh routing, group conversations, media messages, read
receipts, typing indicators, multi-device support, internet relay or
fallback, message editing/recall, sync-conflict handling (one-to-one
append-only messages have no conflicts to resolve), automatic
transport selection, boot autostart, default-on screen-off discovery,
whole-database encryption (SQLCipher), Double Ratchet, voice/video
calls, public channels, cross-platform clients.

## 6. Reliability requirements

- Zero duplicate messages shown in the UI (hard requirement).
- Zero messages shown as `DELIVERED` that the receiver does not have
  (hard requirement).
- At-least-once delivery with receiver-side deduplication; ACK only
  after the receiver commits to its database.
- Crash recovery: messages stuck in `TRANSMITTING` return to `QUEUED`
  after their lease expires.
- Discovery-to-link latency and foreground delivery-rate figures are
  **targets to validate** on real devices, not results. Screen-off
  behavior and power consumption are recorded as measured, with no
  V0.1 threshold promised.

## 7. Security requirements

- Defend against: nearby eavesdropping, active man-in-the-middle,
  contact impersonation, replay, tracking via fixed advertising
  content, basic connection flooding (rate limiting).
- Not defended in V0.1: compromised/rooted OS, advanced traffic
  analysis, unlocked device in an attacker's hands.
- No trust-on-first-use: unknown keys are rejected; identity change of
  a known contact must warn the user.
- Private keys never stored in plaintext (Keystore-wrapped).

## 8. Former open questions — disposition

The previous draft listed identity, transport, synchronization, and
encryption as open questions. They are prerequisites for V0.1, not
things to explore during feature work, and are now decided or scoped
in ADRs:

- Identity/contact model → [ADR-003](adr/ADR-003-identity-and-contact-verification.md) (decided; details to validate).
- Transport → [ADR-002](adr/ADR-002-ble-gatt-transport.md) (BLE decided for V0.1; viability to validate by spike).
- Encryption protocol → [ADR-004](adr/ADR-004-noise-protocol-and-library-selection.md) (Noise decided; library not yet selected).
- Synchronization/conflict handling → removed: not applicable to
  append-only one-to-one messages in V0.1.
- Background execution → [ADR-005](adr/ADR-005-foreground-service-and-workmanager.md) (decided; Android 10 screen-off scanning to validate).
- Delivery/ACK/outbox → [ADR-006](adr/ADR-006-message-delivery-ack-outbox.md) (decided; parameters to tune from measurements).
