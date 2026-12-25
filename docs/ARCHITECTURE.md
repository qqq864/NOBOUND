# NOBOUND — Architecture Notes

> Status: Early design notes. No architecture described here is
> implemented yet.

## Principles

- **Offline-first**: the local database is the single source of truth
  for the UI. The network layer synchronizes; it does not drive the UI.
- **Outbox pattern**: outgoing messages are written locally with a
  client-generated unique ID and a state field, then delivered by a
  background process with retry. Receivers deduplicate by message ID.
- **Transport abstraction**: message transport sits behind an interface
  so peer-to-peer delivery and any fallback path can evolve without
  rewriting the UI or storage layers.

## Platform constraints

- Minimum Android version: Android 10 (API 29).
- Scoped storage: use MediaStore / Storage Access Framework for media
  and files; do not request broad storage permissions.
- Background work via WorkManager; do not rely on persistent background
  services.
- Notifications require notification channels.
- Dark theme and gesture navigation must be supported from the start.

## To be defined

- Data model and database schema.
- Identity and contact model.
- Peer discovery and transport protocol.
- Encryption design.
