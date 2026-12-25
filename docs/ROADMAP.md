# NOBOUND — Roadmap

> Status: Early development. This roadmap lists intentions, not
> commitments or completed work. No dates are promised, and no
> milestone below has been achieved yet. Revised following an
> independent V0.1 architecture review of commit `f2834a27`: the BLE
> feasibility spike moves to the front, and authentication/encryption
> move into V0.1 instead of a later phase.

## Principle

Validate the biggest risk first. BLE viability is proven (or
disproven) by measurement before feature work depends on it.

## Milestones

| Milestone | Content | Exit criteria |
| --- | --- | --- |
| **M0 — Decisions** | ADR-001…ADR-006 merged; Noise library evaluation completed and recorded as an update to ADR-004; PRD open questions closed | ADRs in repo; library choice made with written rationale, or explicitly still open with a decision date |
| **M1a — BLE feasibility spike** (parallel with M1b) | Throwaway probe app: advertise, scan, connect, MTU negotiation, bidirectional frame transfer on the device matrix (at least two Android 10 devices on different chipsets, plus newer Android versions and major OEM ROMs) | Measured matrix report: peripheral-mode support, negotiated MTU, GATT 133 frequency, screen-off behavior, each result with device/Android/ROM/commit. Explicit go/no-go: if two Android 10 devices cannot do foreground bidirectional transfer, the transport choice is re-evaluated |
| **M1b — Foundations** (parallel with M1a) | Android project skeleton (Kotlin, minSdk 29), module structure per ADR-001, Room schema, contacts/conversation UI, local-only outbox against the fake transport | Compose/read messages in airplane mode; schema exported; migration-test baseline in place |
| **M2 — Delivery engine** | Protocol layer + delivery engine against fake transport with injected loss/duplication/reordering/link drops | Automated tests pass, including crash-recovery simulation; zero duplicates and zero false `DELIVERED` under the test conditions (test targets, reported with the actual test setup) |
| **M3 — Identity & security** | QR contact exchange, Noise sessions over the fake transport, Keystore-wrapped private key | Noise test vectors pass; man-in-the-middle, replay, and unknown-key attempts rejected in tests |
| **M4 — BLE integration** | BLE transport + foreground-service nearby session + API 29–35 permission flows | Two Android 10 devices meet the foreground targets from the PRD **as measured**; permission flows verified on API 31+ and API 34+ |
| **M5 — Hardening** | Background/interruption/crowded-environment testing, diagnostics export, power measurement | Full device test report with commit SHAs; known-issues list |
| **V0.1 release gate** | All of the above | Hard requirements (zero duplicates shown, zero false `DELIVERED`) met without exception; screen-off capability described honestly in release notes as measured, limited, or to-validate |

## Explicitly not in V0.1

Wi-Fi Direct, Mesh, group conversations, media messages, read
receipts, typing indicators, multi-device, internet relay/fallback,
message editing/recall, sync-conflict handling, automatic transport
selection, boot autostart, default-on screen-off discovery, SQLCipher,
Double Ratchet.

## Later (unscheduled)

- Evaluate Wi-Fi Direct / L2CAP CoC as additional transports behind
  the same transport API.
- Mesh routing layer (requires message-level end-to-end encryption to
  the final recipient and asynchronous key agreement design; envelope
  fields are reserved, nothing is implemented).
- Media messages, group conversations.
