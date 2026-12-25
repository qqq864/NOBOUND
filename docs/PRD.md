# NOBOUND — Product Requirements Document

> Status: Draft for early development. Nothing in this document describes
> implemented or tested functionality.

## 1. Overview

NOBOUND is a planned native Android messenger with an offline-first,
peer-to-peer design. Messages are stored on the device first and
synchronized when connectivity allows.

## 2. Target platform

- Android native app, written in Kotlin.
- Minimum Android version: Android 10 (API 29).

## 3. Problem

Conventional messengers assume a constant connection to a central server.
When connectivity is poor, intermittent, or unavailable, composing and
reading messages should still work, and sending should resume
automatically instead of failing.

## 4. Core goals (V0.1 scope to be confirmed)

- Local conversation and message storage as the source of truth.
- Compose messages offline; queue them in an outbox and send when a
  connection is available.
- Visible message states (queued, sending, sent, failed) with retry.
- One-to-one text messaging as the first complete flow.

## 5. Longer-term goals

- Peer-to-peer message delivery where the network allows it.
- Group conversations.
- Media messages.
- End-to-end encryption design and review.

## 6. Non-goals for the first version

- Voice and video calls.
- Public channels or social feeds.
- Cross-platform clients.

## 7. Open questions

- Identity model: how users are identified and how contacts are added.
- Transport: which peer-to-peer mechanisms and fallbacks to use.
- Synchronization and conflict handling rules.
- Encryption protocol selection and key management.

These questions must be answered in design documents before the related
features are implemented.
