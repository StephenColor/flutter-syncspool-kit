# SyncSpool Kit for Flutter

> ### 🎮 [Try the interactive live demo →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> A clickable HTML demo of the kits in this series — streamed markdown chat, a full voice turn and a kanban board — and all ten kits in one place. No install, no signup.

**English** | [简体中文](README_ZH.md)

**Offline-first sync for Flutter — the part that usually breaks in production.**
A persisted operation queue for optimistic writes, plus the status UI that makes
it legible. **Zero third-party dependencies.**

<p align="center">
  <img src="showcase/screens-overview.png" alt="Eight screens: notes list, offline queue, pending changes, conflict sheet, inspector, log, light theme, 320dp layout" width="900">
</p>

> **This repository is the showcase.** The full source is a commercial kit:
> **[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-syncspool-kit)** ·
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

- **[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-syncspool-kit)** — full source, demo app, README (EN/ZH), CHANGELOG, commercial licence.
- **[Codester — $15](https://www.codester.com/items/77820/syncspool-flutter-offline-first-sync-ui-kit)** — same kit, $15 including the platform fee.

If you find a sync bug this kit does not handle, open an issue and describe the
sequence. I read them.

## Licence

The showcase images and text are © 2026 StephenColor. The kit itself is sold
under a commercial licence — one purchase, unlimited apps, no redistribution of
source. See [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md).

---

## The Flutter Production Suite

Ten zero-dependency Flutter kits, 1,677 tests between them. This one is part of the series — the
[10-in-1 bundle](https://stephencolor.gumroad.com/l/flutter-production-suite) is all ten for **$14.90**, against $19.00 bought one at a time.

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite">
    <img src="showcase/series-cover-1280x720.png" alt="The ten kits of the Flutter Production Suite" width="880">
  </a>
</p>

| # | Kit | What it does |
|---|-----|--------------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | streaming AI chat plus the subscription paywall behind it |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | full-screen voice assistant: waveform, states and barge-in |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | streamed Markdown chat UI with code blocks and tool-call cards |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | six paywall and trial-funnel layouts on one purchase machine |
| 05 | **SyncSpool Kit** *(this kit)* | offline-first sync queue and the sync-status UI for it |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | first-run onboarding, permission priming and a spotlight tour |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | multi-step forms: async validation, branching and draft resume |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | command palette with fuzzy, ranked, faceted search |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | booking slots, agenda and time-zone-safe wall-clock time |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | kanban engine: fractional rank keys, WIP limits, batch undo |

The licence in each repository is the same one: use it in unlimited apps, modify it, ship it closed
source. Bundle buyers get the same ten packages, with a bundle README and a manifest listing every
kit's version and test count.
