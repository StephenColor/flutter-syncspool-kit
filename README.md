# SyncSpool Kit for Flutter

**English** | [简体中文](README_ZH.md)

**Offline-first sync for Flutter — the part that usually breaks in production.**
A persisted operation queue for optimistic writes, plus the status UI that makes
it legible. **Zero third-party dependencies.**

<p align="center">
  <img src="showcase/screens-overview.png" alt="Eight screens: notes list, offline queue, pending changes, conflict sheet, inspector, log, light theme, 320dp layout" width="900">
</p>

> **This repository is the showcase.** The full source is a commercial kit:
> **[Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-syncspool-kit)** ·
> [Codester — $15](https://www.codester.com/items/77820/syncspool-flutter-offline-first-sync-ui-kit)

## Why another sync helper

Most apps do not fail at "call the API". They fail at the four cases nobody
demos:

1. A request times out **after** the server committed — and gets retried.
2. Two offline edits are merged **after** the first attempt left the device, so
   one idempotency key carries two payloads.
3. A record created offline gets a real ID, but other queued operations still
   reference the temporary one.
4. A failed write is skipped, later writes go through, and the server ends up in
   a state the user never saw.

SyncSpool Kit is the queue that takes those four seriously.

<p align="center">
  <img src="showcase/screen-2-offline-queue.png" width="260">
  <img src="showcase/screen-4-conflict-sheet.png" width="260">
  <img src="showcase/screen-5-inspector-queue.png" width="260">
</p>

## What is in the kit

| | |
| --- | --- |
| **Queue** | Persisted operations, per-entity FIFO, safe coalescing, jittered backoff, dead letters, manual retry/discard, idempotency keys, temp-ID reconciliation, acknowledged-version passthrough, account scoping, clock-skew guard |
| **Conflicts** | Server wins / client wins / field merge / ask the user, merge-loop cap, field-by-field sheet |
| **UI** | Status chip, offline banner, per-row badges, pending-changes sheet with countdown, sync inspector with filters, JSON copy and timeline log |
| **Demo** | *Field Notes* on a fake versioned server — offline switch, 1.2 s latency, injected failures, remote-edit conflict |
| **Quality** | `flutter analyze` clean, **104 tests**, light/dark, 320 dp at 3.0× text |

<p align="center">
  <img src="showcase/demo.gif" alt="Offline edit queues, reconnects, syncs" width="300">
</p>

## How it looks in code

```dart
final queue = SyncQueue(
  store: JsonStringSyncStore(read: ..., write: ...), // shared_preferences, a file
  transport: MyApiTransport(),                      // one method, any backend
  conflictPolicy: ConflictPolicy.askUser,
);
await queue.init();

// Apply locally first, then record the intent.
await queue.update(
  entity: 'note',
  entityId: note.id,
  payload: {'title': nextTitle},
  basePayload: {'title': note.title},
  baseVersion: note.version,
);
```

The server contract is one table: success with `serverId`/`serverRecord`/
`serverVersion`; conflict with the current record; retryable (with optional
`retryAfter`); auth required; rejected. The operation id travels as the
`Idempotency-Key` header.

## The four rules the engine keeps

- **Persist before send** — every transition hits the store before the request
  and before the event. An in-flight operation recovers as a retry.
- **Only the head of an entity moves** — a failed write blocks its own record's
  later writes, nothing else.
- **Coalesce only before the first attempt** — an operation that reached the
  server is never mutated.
- **Rewrite temp ids everywhere** — in `entityId` and recursively inside
  payloads, then persist the mapping.

## Screens

| | |
| --- | --- |
| ![Notes](showcase/screen-1-notes-dark.png) | ![Pending changes](showcase/screen-3-pending-changes.png) |
| ![Conflict](showcase/screen-4-conflict-sheet.png) | ![Inspector log](showcase/screen-6-inspector-log.png) |
| ![Light](showcase/screen-7-notes-light.png) | ![320dp](showcase/screen-8-narrow-320.png) |

## Get it

- **[Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-syncspool-kit)** — full source, demo app, README (EN/ZH), CHANGELOG, commercial licence.
- **[Codester — $15](https://www.codester.com/items/77820/syncspool-flutter-offline-first-sync-ui-kit)** — same kit, $15 including the platform fee.

If you find a sync bug this kit does not handle, open an issue and describe the
sequence. I read them.

## Licence

The showcase images and text are © 2026 StephenColor. The kit itself is sold
under a commercial licence — one purchase, unlimited apps, no redistribution of
source. See [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md).
