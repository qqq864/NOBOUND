# NOBOUND

**Offline-first Android P2P Messenger**

> **Status: Early development**
>
> NOBOUND is in the early development stage. There is no functional chat
> implementation, no release, and no stable API yet. Everything described
> below as a feature is a design goal, not a completed or tested capability.

## About

NOBOUND is a planned native Android messaging app built around an
offline-first model: messages and conversations are stored on the device
first, and synchronization happens when connectivity is available, instead
of the app depending on a constant connection to a central server.

The long-term goal is peer-to-peer message delivery where possible, so
communication does not rely on a single central service.

## Core goals

- **Offline-first** — compose, read, and organize messages without a
  network connection; outgoing messages queue locally and send when a
  connection becomes available.
- **Peer-to-peer delivery** — direct device-to-device message exchange
  where the network allows it, with fallback paths to be defined during
  development.
- **Local data ownership** — the on-device database is the source of
  truth for the UI; the network layer only synchronizes.
- **Native Android experience** — a Kotlin codebase designed for Android
  phones first, not a wrapped web app.

## Platform

- Platform: Android (native)
- Minimum Android version: Android 10 (API 29)
- Language: Kotlin

## Project status

This repository currently contains project documentation and repository
scaffolding only. No chat functionality has been implemented yet.

- Product requirements: [docs/PRD.md](docs/PRD.md)
- Architecture notes: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- Roadmap: [docs/ROADMAP.md](docs/ROADMAP.md)

## Contributing

Contributions are welcome once the initial structure is in place. Please
read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or a pull
request.

## Security

Please read [SECURITY.md](SECURITY.md) for how to report security issues.
Do not post sensitive vulnerability details in public issues.

## License

Licensed under the [Apache License 2.0](LICENSE).
