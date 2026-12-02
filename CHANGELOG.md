# Changelog

All notable changes to `flutter_syncspool_kit`. The kit is sold as source; each
release is a complete drop-in replacement for `lib/`.

## 1.0.0 — 2026-12-02

First release.

### The queue

- `SyncOperation` — immutable operation with kind (`create` / `update` /
  `delete`), entity, entity ID, payload, the base payload and version it was
  written against, attempt count, next attempt time, status, last error and an
  optional parked conflict.
- `SyncQueue` — a `ChangeNotifier` engine with `create`, `update`, `delete`,
  `syncNow`, `retry`, `retryAllFailed`, `discard`, `resolveConflict`,
  `setOnline`, `pause`, `resume`, `switchAccount`, `setConflictPolicy`,
  `resumeWithAuth`, `clearLog`, and a broadcast `events` stream
  (`SyncApplied`, `SyncRetryScheduled`, `SyncFailed`, `SyncDiscarded`,
  `SyncConflictRaised`, `SyncConflictResolved`, `SyncIdsReconciled`,
  `SyncAuthRequired`).
- `SyncStore` with `MemorySyncStore` and `JsonStringSyncStore` (plugs into
  `shared_preferences`, a file or any string store). Schema-versioned snapshot;
  a newer schema is ignored instead of half-parsed.
- `SyncTransport` — one method, plus `GuardedTransport` that turns thrown errors
  into retryable responses so a bad adapter cannot kill the queue.
- `BackoffPolicy` — exponential, capped, jittered, deterministic when seeded.
- `SyncScheduler` with a `Timer` implementation and a manual one for tests.

### Correctness rules encoded

- Every transition is persisted before the request leaves and before events are
  emitted; an operation persisted as `sending` recovers as `retrying`.
- Per-entity FIFO; a failed or conflicted head blocks only its own entity.
- Coalescing applies only to operations that have never been attempted, so an
  idempotency key is never reused with a changed payload.
- A delete queued behind an in-flight create waits and is retargeted to the
  server ID.
- Temp IDs are reconciled in `entityId` and recursively inside payload maps and
  lists; the mapping is persisted.
- 401/403 pauses the queue without spending attempts; 429 honours `retryAfter`;
  400/422 dead-letters immediately.
- Merge loops are capped (`maxConflictRetries`) and parked for a decision.
- Late responses for discarded operations are ignored.
- Retry times more than 24 hours out are clamped to now.

### The UI

- `SyncStatusChip` — saved / syncing / waiting / offline / paused / failed /
  conflict, compact mode, tappable.
- `SyncBanner` — offline, failed, conflict and blocked states with an action.
- `SyncBadge` — per-row status, optional label, attempts in the tooltip.
- `PendingChangesSheet` — every operation with status, retry countdown, retry and
  discard; retry-all for failures; empty state.
- `ConflictSheet` — field-by-field Mine/Server diff, Merge / Keep mine / Keep
  theirs / Discard.
- `SyncInspectorScreen` — queue summary, filters (all / queued / failed /
  conflicts), expandable operation JSON with copy, pause control and a timeline
  log.
- Light and dark palettes derived from the host app's `ColorScheme`.

### The demo

- *Field Notes*: a notes client on a fake versioned server with an offline
  switch, 1.2 s latency, injected failures and a remote-edit button that
  produces a genuine conflict.

### Verified

- `flutter analyze` — no issues on Flutter 3.50.0 / Dart 3.14.0.
- `flutter test` — **94 tests** passing, including 320 dp at 3.0× text, 360 dp at
  2.0× text, both themes, status-bar icon contrast and keyboard dismissal.
- ZIP re-tested from a clean directory: analyze clean, 94 tests green.
