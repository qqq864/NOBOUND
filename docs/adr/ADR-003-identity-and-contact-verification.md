# ADR-003: Identity and Contact Verification

- Status: Accepted, validation pending
- Date: 2026-12-25

## Context

A separate identity/authentication design is required, but it must not
be invented from primitives. Deduplicating by client-generated
message ID alone, without binding to an authenticated sender identity,
lets an attacker pre-inject a colliding ID to suppress a real message
or replay old ones. V0.1 therefore needs authenticated identity
before any message exchange.

## Decision

- Each device generates a long-term **X25519 static key pair**.
  Identity **is** the public key; its fingerprint is shown as a
  safety number. `contact_id` is derived from the public-key
  fingerprint. MAC addresses are never identity.
- **Contacts are added only by in-person QR code exchange** (mutual
  scan, or one scan plus safety-number comparison). V0.1 has no
  trust-on-first-use over BLE: an unknown key attempting a handshake
  is rejected.
- If a known contact's identity key changes, the app warns the user
  and does not silently accept the new key.
- QR payload format is versioned and contains only what contact
  exchange needs (public key, display name, protocol version). Exact
  encoding is fixed in the protocol design before implementation.
- Private key storage: the identity private key is encrypted with an
  AES key generated and held in **Android Keystore**, and only the
  ciphertext is stored in the database. Rationale: Android Keystore
  does not hold X25519 keys for this use, and the platform JCA XDH
  (X25519) provider exists only from API 33, so on API 29–32 the
  crypto library must provide X25519 (see ADR-004). Whether the
  wrapping approach behaves identically across target OEM devices is
  **to validate**.
- Camera permission (`CAMERA`, runtime, all supported API levels) is
  requested only for QR scanning, with a manual safety-number entry
  fallback to be designed if camera access is denied.

## Decided / to validate / not in V0.1

- **Decided**: key-as-identity, QR-only contact addition, no TOFU,
  identity-change warning, Keystore-wrapped private key.
- **To validate**: Keystore AES wrapping behavior on target devices
  (including StrongBox availability differences — not required);
  QR payload size/scannability; safety-number UX.
- **Not in V0.1**: remote contact discovery, username/phone-number
  identity, key backup/transfer, multi-device identity, revocation.

## Consequences

- Adding a contact requires physical proximity (or another trusted
  channel for the QR image) — an accepted V0.1 limitation that buys
  strong authentication without any server.
- Losing the device means losing the identity in V0.1; this must be
  stated to users when identity is created.
