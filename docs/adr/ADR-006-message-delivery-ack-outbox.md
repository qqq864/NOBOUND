# ADR-006: Message Delivery, ACK, and Outbox

- Status: Accepted, parameters to tune from measurements
- Date: 2026-12-25

## Context

The original PRD states (`queued / sending / sent / failed`) were
ambiguous: "sent" could mean "written to the BLE buffer" or "received
by the peer", and users care about the latter. There were also no
receiver states, no crash-recovery rule, no backoff/expiry policy,
and deduplication by bare message ID without sender binding.

## Decision

### States

- Outbound: `QUEUED → TRANSMITTING → DELIVERED`, or `FAILED`
  (optional `CANCELLED` later). UI wording: 排队中 / 发送中 / 已送达 /
  发送失败. The word "sent" （已发送） is not used as a state.
- Inbound: `RECEIVED → READ` (local only; V0.1 sends no read
  receipts).
- `DELIVERED` means exactly: the receiver committed the message to
  its database and returned an authenticated ACK.

### Sender lifecycle

1. On send, write `message` (`QUEUED`) and `outbox` rows in **one
   transaction**; UI shows 排队中 immediately.
2. When a link to the contact exists **and** the peer identity is
   authenticated via Noise, the delivery engine takes due `QUEUED`
   entries, marks them `TRANSMITTING`, and sets a **lease** (initial
   value ~60 s, to tune).
3. Messages are Noise-encrypted, fragmented, and sent over the link.
4. On ACK (batchable; carries a list of `message_id`s, inside the
   Noise session), mark `DELIVERED` and delete the outbox row in one
   transaction.
5. On link drop or lease expiry: back to `QUEUED`, attempt count +1,
   next attempt by exponential backoff with jitter.
6. On expiry (initial value ~7 days, configurable) or permanent error
   (e.g. contact identity mismatch): `FAILED`. Manual retry returns
   `FAILED` to `QUEUED` with attempt count reset.
7. **Crash recovery**: on cold start, every `TRANSMITTING` entry with
   an expired lease returns to `QUEUED`.

### Receiver lifecycle

1. Reassemble, Noise-decrypt. Authentication failure: drop and
   disconnect.
2. Check `(sender_id, message_id)`:
   - Already present: do not store again, but **still ACK** (the
     previous ACK was presumably lost).
   - Absent: insert `message` (`RECEIVED`) and update the conversation
     in one transaction.
3. **ACK only after the transaction commits.** A crash before commit
   means the sender retries; nothing is lost.
4. Opening the conversation marks `READ` locally.

### Storage rules

- `message` (display) and `outbox` (scheduling) are separate tables;
  the outbox holds only in-flight entries.
- Unique index `(sender_id, message_id)`; `message_id` is
  sender-generated (UUID/ULID) and travels inside the encrypted
  payload, so deduplication keys are authenticated.
- Deleting a received message soft-deletes it (tombstone, body
  cleared) so retransmission is deduplicated, not redisplayed.
  Tombstones are cleaned after a retention period by WorkManager.
- Ordering by local sort key, never by the peer's clock.
- `transport_log` diagnostics ring buffer records link events (error
  codes, RSSI, MTU) with anonymized peer handles, never message
  bodies.

### Threat-to-mechanism summary

| Threat | Mechanism |
| --- | --- |
| Duplicates | `(sender_id, message_id)` unique key inside encrypted payload; tombstones |
| Loss | At-least-once + ACK-after-commit + lease/crash recovery; only ACK means delivered |
| In-session replay | Noise counter nonces (strictly increasing) |
| Cross-session replay | Fresh ephemeral keys per handshake; old ciphertext undecryptable |
| Forged ACK | ACK inside the authenticated Noise session |
| Advertising tracking | Random rotating token; no identity in advertisements |

## Decided / to validate / not in V0.1

- **Decided**: state machine, lease-based recovery, ACK-after-commit,
  batched ACKs, backoff with jitter, expiry to `FAILED`, tombstones,
  separate message/outbox tables.
- **To validate / tune**: lease duration, backoff curve, expiry
  default, ACK batching window, behavior under the M2 fault-injection
  tests (loss/duplication/reordering/drops) and M4/M5 device tests.
  Test targets — zero duplicates shown, zero false `DELIVERED` — are
  requirements to demonstrate, not results.
- **Not in V0.1**: read receipts, typing indicators, message
  edit/recall, multi-device delivery, Mesh store-and-forward.
