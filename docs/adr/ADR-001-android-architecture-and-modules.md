# ADR-001: Android Architecture and Module Structure

- Status: Accepted
- Date: 2026-12-25

## Context

The original architecture note said only that transport sits "behind
an interface", without defining the interface granularity. If the
transport interface were message-shaped (`send(message)`), every
transport would re-implement ACK, retry, deduplication, and
encryption. Mesh was also at risk of being modeled as a transport,
when it is a routing layer above links.

## Decision

Layering, top to bottom: UI (Compose) → domain/use cases → delivery
engine → secure session layer (Noise) → protocol layer (frames,
fragmentation) → transport API → transport implementations →
foreground service (session lifecycle) → WorkManager (maintenance).

The transport API is **link-shaped**, not message-shaped. It provides
exactly four things:

1. Discover nearby nodes, returning opaque temporary handles — never
   MAC addresses.
2. Open and close links.
3. Send and receive byte frames over a link.
4. Report link capabilities (max frame size, send-side ordering,
   disconnect reason).

ACK, retry, deduplication, and encryption live **above** the
transport API. BLE-specific concepts (characteristics, CCCD, MTU,
error 133) never appear in the API. Mesh, if built later, sits
between the secure-session and delivery layers as a routing layer;
the message envelope reserves version/final-recipient/TTL fields now.
V0.1 has no automatic transport selection.

## Modules (Gradle)

The project is split into **15 modules**:

| Module | Responsibility | Android-dependent |
| --- | --- | --- |
| `:app` | Application, navigation, DI wiring | Yes |
| `:core:model` | Domain models (message, contact, state enums) | No |
| `:core:database` | Room entities, DAOs, migrations | Yes |
| `:core:protocol` | Frames, envelope, versioning, fragmentation/reassembly | No (pure JVM) |
| `:core:crypto` | Identity keys, Noise wrapper, Keystore key wrapping | Partially |
| `:delivery` | Delivery engine (outbox, ACK, dedup, backoff) | No (pure JVM) |
| `:transport:api` | Link interface, events, capability types | No |
| `:transport:ble` | Scan, advertise, GATT server/client, operation queue | Yes |
| `:transport:fake` | In-memory link with injectable loss/duplication/reordering/drops | No |
| `:service:nearby` | Foreground service wiring transport + session + delivery | Yes |
| `:feature:contacts` | QR display/scan, safety-number check | Yes |
| `:feature:conversations` | Conversation list UI | Yes |
| `:feature:chat` | Chat UI | Yes |
| `:feature:diagnostics` | Link log, test-report export | Yes |
| `:core:ui` | Theme (incl. dark mode), shared components | Yes |

Dependency rules: feature modules must not depend on
`:transport:ble`. `:delivery` depends only on `:transport:api`,
`:core:protocol`, and `:core:crypto`. Pure-JVM modules are the
primary unit-test surface.

## Decided / to validate / not in V0.1

- **Decided**: layering, link-shaped transport API, module list and
  dependency rules, fake transport as a first-class test tool.
- **To validate**: nothing device-specific in this ADR; module
  boundaries are revisited if M1a/M2 work shows friction.
- **Not in V0.1**: multiple real transports, automatic transport
  selection, Mesh routing (envelope fields reserved only).

## Consequences

- Adding a transport later (e.g. Wi-Fi Direct) reuses delivery,
  security, and protocol unchanged.
- The delivery engine and protocol can be tested exhaustively on the
  JVM before any BLE code exists.
- More modules up front; accepted as the cost of testability.
