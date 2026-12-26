# Changelog

All notable changes to `flutter_syncspool_kit`. The kit is sold as source; each
release is a complete drop-in replacement for `lib/`.

## 1.1.1 — 2026-12-26

### Fixed

- **Coalescing is scoped to the active account.** Enqueueing an update after
  `switchAccount()` could merge another account's write for the same entity id
  into an operation owned by the previous account. That operation was never
  sent under the new account, so the edit stayed queued forever. Pending
  operations are now coalesced only with operations of the same `accountId`,
  and one account's queued operations no longer block the same entity for
  another account (`_nextEligible`), nor receive a version/base payload
  acknowledged for another account.
- **`resolveConflict(…, ConflictChoice.merge)` re-sends under a fresh
  operation id.** The merge branch reused the parked operation's id — the
  idempotency key — with a rewritten payload, breaking the contract that a new
  payload never reuses an old key. It now builds a new operation exactly like
  `keepLocal` and the automatic merge.
- **Disposing the queue while async work is pending no longer throws
  `A SyncQueue was used after being disposed.`** Every public async entry point
  (`init`, `create` / `update` / `delete`, `syncNow`, `retry`, `retryAllFailed`,
  `discard`, `resolveConflict`, `switchAccount`, `clearLog`) and the internal
  send/response paths now re-check `_disposed` after every `await`, and all
  notifications go through a guarded `_notify()`.

### Tests

- 6 new tests (110 total): account-scoped coalescing and delivery, the merge
  operation id, and disposal right after `syncNow()`, `create()`, `update()` /
  `delete()`, plus disposal while a request is in flight. Removing the fixes
  makes them fail.
- `flutter analyze` — no issues. `flutter test` — **110 tests** passing.

## 1.1.0 — 2026-12-03

### Fixed

- **A write queued behind another write no longer races a version only this
  device knows about.** `SyncQueue._applySuccess` now passes the `serverVersion`
  of an acknowledged create, update or delete (and the record the server says it
  stores) down to the operations still queued for the same entity. Before this,
  two edits made while the first one was on the wire left the second one based on
  the version from before the first edit: a versioned backend answered it with a
  `409` for a race that never happened, and a backend that trusts the client
  silently overwrote a record the app had already moved past.
- Only operations that have never been on the wire are rebased. One that was
  attempted and failed keeps the version it was written against, so a genuine
  conflict is still raised instead of being papered over.
- The acknowledged record becomes the queued operation's `basePayload`, so
  `changedFields` — and therefore `fieldMerge` — sees only what the user actually
  changed since the server's own state.
- The advanced `baseVersion` is persisted with the queue, so restarting the app
  cannot bring back the stale base version.

### Tests

- 10 new tests in `test/engine/sync_version_passthrough_test.dart`: create →
  update, update → update, update → delete queued while the first is in flight,
  an acknowledgement without a version, a queued operation with a newer base
  version of its own, a different entity left untouched, restart persistence, an
  end-to-end run against the in-memory versioned `FakeServer` (two writes, no
  conflict), and a stale base version that must still produce a real conflict.
  Removing the fix fails 6 of the 10.
- `flutter test` — **104 tests** passing (94 + 10).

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
