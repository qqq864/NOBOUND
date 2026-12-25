# ADR-004: Noise Protocol and Library Selection

- Status: Accepted (protocol framework); implementation library **not yet selected**
- Date: 2026-12-25

## Context

Encryption was previously scheduled for a late phase, after P2P
delivery. That ordering is rejected: it would ship a window where
anyone nearby can read, forge, and replay messages, and retrofitting
authentication onto a fixed wire format is expensive. Authentication
and encryption are V0.1 requirements.

Hand-assembling X25519 + AES-GCM is also rejected. Primitives are not
a protocol: no peer authentication (man-in-the-middle), no KDF, no
forward secrecy, and AES-GCM fails catastrophically if a nonce ever
repeats. Doing this correctly (counter nonces, per-direction keys,
versioned associated data, key confirmation) amounts to re-inventing
Noise, badly.

## Decision

- Use the **Noise Protocol Framework** for session establishment and
  transport encryption, above the protocol/transport layers
  (encrypt first, then fragment; the GATT layer stays unencrypted).
- Primary pattern candidate: **`Noise_KK_25519_ChaChaPoly_SHA256`**,
  because both parties already know each other's static public keys
  from QR exchange (ADR-003). An AESGCM variant is acceptable if the
  selected library supports it better. `Noise_XX` is the alternative
  if hiding identity during the handshake becomes a requirement; with
  XX, the peer's static key is checked against contacts after the
  handshake and unknown keys are disconnected.
- Noise provides: mutual authentication, fresh ephemeral keys per
  session (forward secrecy, cross-session replay resistance), HKDF
  key derivation, counter nonces (no nonce reuse), and in-session
  replay/reordering detection.
- ACKs travel inside the Noise session and are therefore
  authenticated. `message_id` is inside the encrypted payload.
- **No hand-written cryptographic primitives**, ever.

## Library selection — explicitly not decided

No Noise implementation library is selected by this ADR, and no
document may claim otherwise. Candidates to evaluate in M0 include
mature options such as Tink, libsodium bindings, and maintained Noise
implementations for Java/Kotlin/Android. Evaluation criteria:

1. Correct Noise implementation with published test-vector results.
2. Works on **API 29–32**, where the platform JCA has no XDH/X25519
   provider (platform XDH arrives in API 33); the library must supply
   X25519 itself on those versions.
3. Maintenance status, release cadence, and security-audit history.
4. License compatibility with Apache-2.0.
5. APK size and native-code (ABI) implications.
6. API ergonomics from Kotlin and testability on the JVM.

The evaluation outcome, with rationale, is recorded by updating this
ADR in M0. Until then, "library maturity on Android" is an open M0
risk, not a solved problem.

## Decided / to validate / not in V0.1

- **Decided**: Noise framework; KK as primary pattern candidate;
  encryption above transport; authenticated ACKs; no custom crypto.
- **To validate / decide in M0**: library selection per criteria
  above; KK vs XX final pattern choice; ChaChaPoly vs AESGCM variant;
  handshake behavior under BLE fragmentation and link drops;
  test-vector verification in CI.
- **Not in V0.1**: Double Ratchet, X3DH-style asynchronous key
  agreement, message-level encryption for untrusted Mesh relays
  (envelope fields reserved only), post-quantum handshakes.

## Consequences

- Security depends on the selected library's quality — hence the
  explicit M0 evaluation gate before M3 implementation.
- Session establishment adds round trips over a slow link; handshake
  size/latency over BLE is a measured M4 concern, not an assumption.
