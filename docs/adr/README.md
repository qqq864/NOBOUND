# Architecture Decision Records

Each ADR records one decision, its status, and what remains to be
validated. Statuses used here:

- **Accepted** — decided; implement as written.
- **Accepted, validation pending** — decided as the direction, but
  specific claims must be proven on real devices before they are
  relied on. Theoretical feasibility is never recorded as a test
  result.
- **Proposed** — not yet decided.

| ADR | Title | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-android-architecture-and-modules.md) | Android architecture and module structure | Accepted |
| [ADR-002](ADR-002-ble-gatt-transport.md) | BLE GATT transport | Accepted, validation pending |
| [ADR-003](ADR-003-identity-and-contact-verification.md) | Identity and contact verification | Accepted, validation pending |
| [ADR-004](ADR-004-noise-protocol-and-library-selection.md) | Noise protocol and library selection | Accepted (protocol); library **not yet selected** |
| [ADR-005](ADR-005-foreground-service-and-workmanager.md) | Foreground service and WorkManager split | Accepted, validation pending |
| [ADR-006](ADR-006-message-delivery-ack-outbox.md) | Message delivery, ACK, and outbox | Accepted, parameters to tune |

These ADRs were written following an independent V0.1 architecture
review of commit `f2834a27`. No code exists yet; nothing here is a
device test result.
