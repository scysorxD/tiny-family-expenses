# Offline-First Design — tiny-family-expenses

**Date:** 2026-07-09  
**Status:** Approved analysis formalized (awaiting user review of this written spec)  
**Scope:** Adapt the existing Ionic/Angular/Capacitor/Supabase app to true offline-first behavior without rewriting UI, navigation, or business rules.

---

## 1. Goal

The app must remain usable without internet:

- Open and read previously downloaded data.
- Create, edit, and delete data offline with immediate UI feedback.
- Persist pending changes across app restarts.
- Sync automatically when connectivity and session allow.
- Receive changes made on other devices via incremental pull.

Supabase remains the remote source of truth. The UI reads and writes the local database first.

## 2. Non-goals

- No rewrite of the application.
- No visual redesign or navigation changes.
- No business-rule changes (roles, closed months, category deactivation, etc.).
- No WhatsApp-style background sync while the app is fully closed.
- No automatic wipe of local data on transient auth/network errors.
- Do not migrate every entity in one shot; ship a vertical slice first.

## 3. Current state (baseline)

### Already present

- Capacitor SQLite (`LocalDatabaseService`, schema v4) + `LocalStore`.
- Sync queue + `SyncQueueService` for `expense`, `category`, `beneficiary`, `payer` on **native only**.
- Local UUID generation (`newId`) on native writes.
- Soft delete for expenses (local + remote).
- Connectivity service, resume/reconnect/manual sync triggers.
- Sync status page and room-main pending/conflict badges.
- Auth session persistence via supabase-js.

### Gaps

- Web path is online-only (`Capacitor.isNativePlatform()` gates local DB and queue).
- Several screens block on remote calls (`rooms`, `periods`, members, invitations, dashboard).
- Reads are often remote-first when online (spinner even if local cache exists).
- Write + enqueue are not transactional.
- No operation coalescing; weak dependency ordering; one failure can stop the whole queue.
- No incremental pull / sync cursors.
- Reference entities use hard delete locally before remote confirmation.
- `updated_at` on Supabase is not a reliable incremental cursor (nullable, not always touched, no dedicated pull RPC).

## 4. Target architecture

```text
Components (unchanged public UX)
    ↓
Existing domain services (ExpenseService, CategoryService, …)
    ↓
LocalStore / local repositories  ←── primary read/write
    ↓
Local DB (SQLite native; jeep-sqlite/web adapter)
    ↓
SyncEngine (queue + coalesce + deps + push + pull)
    ↓
Supabase (PostgREST + RPCs + Auth)
```

### Rules

1. Components must not call Supabase directly (already true; keep it).
2. Domain services keep their public method signatures where possible.
3. Domain services become local-first; remote access moves behind the sync engine / remote adapters.
4. Connectivity decides *when* to attempt sync, not whether the UI can function.
5. “Online” ≠ “Supabase healthy”; treat network, Supabase down, session expired, transient, permanent, and conflict as distinct states.

## 5. Platform strategy

| Platform | Local DB |
|---|---|
| Android / native Capacitor | `@capacitor-community/sqlite` (already used) |
| Browser / `ng serve` | Same plugin’s web path (`jeep-sqlite`), behind the same `LocalDatabaseService` API |

`localStorage` is forbidden for business entities. Capacitor Preferences remains only for lightweight keys such as `last_room_id`.

**Decision:** Enable local DB on web in the same milestone as the storage abstraction so the vertical slice is testable without a device.

## 6. Entities

### Offline-required (read + local write + sync)

| Entity | Local write | Remote sync | Notes |
|---|---|---|---|
| `expenses` | yes | queue push/pull | Soft delete; UUID client-side |
| `expense_beneficiaries` | yes | part of expense op | Not a separate queue entity |
| `categories` | yes | queue | Soft delete preferred |
| `beneficiaries` | yes | queue | Soft delete preferred |
| `payers` | yes | queue | Soft delete preferred |

### Offline-required (read/cache; writes mostly online in slice 1)

| Entity | Local cache | Offline write in slice 1 |
|---|---|---|
| `rooms` | yes | no (create/archive require connection) |
| `room_users` (current user’s role) | yes | no |
| `periods` (status + message fields) | yes | no for close/reopen/message |
| `period_payer_status` | yes | no for mark paid |

### Online-only (slice 1)

- Auth signup / login / password reset / email verify.
- Room create, archive, member remove, invitations.
- RPCs: `close_period`, `reopen_period`, `mark_payer_paid`.
- `get_suggested_categories` (fallback: local usage order).

After caching rooms/periods, those screens must still **open offline** using cache; mutating RPCs show a clear “requires connection” message.

## 7. Local schema (target)

Extend current schema (v4 → v5+). Keep existing tables; add columns/tables incrementally.

### Existing (keep)

- `meta(key, value)`
- `categories`, `expenses`, `expense_beneficiaries`, `beneficiaries`, `payers`, `sync_queue`

### Add / evolve

```text
rooms(
  id, name, currency, include_detail_in_message,
  created_by, created_at, updated_at, archived_at, sync_status
)

room_users(
  id, room_id, user_id, role, created_at, sync_status
)

periods(
  id, room_id, month_key, status,
  system_total, system_amount_per_payer, payer_count,
  final_message, message_generated_at, message_updated_at,
  closed_by, closed_at, reopened_by, reopened_at,
  created_at, updated_at, sync_status
)

period_payer_status(
  id, period_id, payer_id, amount_due, status,
  paid_at, marked_paid_by, created_at, updated_at, sync_status
)
```

Reference tables gain `deleted_at` + `sync_status` (beneficiaries/payers currently lack full sync metadata).

### Sync queue shape

Keep compatibility with current rows; evolve toward:

```text
sync_queue(
  local_id TEXT PK,          -- stable op key, e.g. expense:{id} or expense:{id}:delete
  entity_type TEXT,          -- expense|category|beneficiary|payer
  entity_id TEXT,            -- domain id
  operation TEXT,            -- create|update|delete
  payload TEXT,              -- JSON
  status TEXT,               -- pending_sync|syncing|synced|sync_failed|conflict
  attempt_count INTEGER,
  last_attempt_at TEXT,
  error_message TEXT,
  created_at TEXT,
  updated_at TEXT            -- new
)
```

**Status naming:** keep existing app statuses (`pending_sync`, `syncing`, `sync_failed`, …) to avoid UI churn. Map conceptually to pending/processing/failed.

### Meta keys

- `schema_version`
- `sync_cursor:room:{roomId}` — server-confirmed cursor string
- `last_sync_at`
- `last_sync_error`

## 8. Read path

1. Return local data immediately.
2. Render UI from local data.
3. Do not block the screen on Supabase when local rows exist.
4. If online + session valid, kick background sync (push then pull).
5. Apply remote changes to local DB; UI refreshes via existing reload patterns / signals.

Empty local + offline → empty state, not infinite spinner.  
Empty local + online → show lightweight loading only for the first fetch of that scope.

## 9. Write path

For create / update / delete of syncable entities:

1. Generate UUID locally (`newId`) for creates.
2. Persist entity change locally.
3. Enqueue sync operation.
4. Steps 2–3 must be **one SQLite transaction**.
5. Update UI immediately from local state.
6. Trigger background `SyncEngine.process` (debounced).
7. Never wait on Supabase for the user-facing save.

### Deletes

- Expenses: soft delete (`deleted_at`) locally + queue `delete` (matches remote).
- Categories / beneficiaries / payers: soft delete locally + queue; hard remote delete only if product still uses hard delete remotely—prefer adding remote `deleted_at` in the minimal migration. Until remote soft delete exists, push may translate local soft delete to remote hard delete **only when unused**; if remote rejects, mark conflict.
- Create-then-delete fully offline: coalesce removes both ops and hard-deletes local row.

## 10. Sync engine

### Triggers

- App start (after local DB init + session restore)
- App resume (foreground)
- Network reconnect
- After local write (debounce ~300–500ms)
- Entering a room
- Manual “Sync now”

### Push algorithm

1. Reclaim stuck `syncing` → `pending_sync`.
2. Load pending/failed ops.
3. Coalesce per `entity_id`.
4. Sort by dependency order (not only `created_at`).
5. Single-flight mutex (no concurrent process runs).
6. For each op: mark `syncing` → idempotent remote call → update local confirmed row → remove queue row / mark synced.
7. Transient error: increment attempts, backoff, set `pending_sync` or `sync_failed` after max attempts; **continue** with independent ops.
8. Permanent / business error: `conflict`; do not drop the local change.

### Dependency order

```text
category, beneficiary, payer  →  expense
```

Within the same entity: respect coalesced single op.  
Deletes of parents wait until child pending ops for that parent are handled or coalesced away.

### Coalescing rules

| Sequence | Result |
|---|---|
| create + N updates | one `create` with final payload |
| N updates | one `update` with final payload |
| create + delete (never synced) | drop both; hard-delete local |
| update + delete | one `delete` |
| delete + anything | keep `delete` (ignore later updates) |

### Pull algorithm

1. After successful push attempt cycle (even if some conflicts remain).
2. Read cursor `sync_cursor:room:{roomId}` (or bootstrap null → initial scoped fetch).
3. Call Supabase pull RPC / filtered queries with server cursor.
4. Apply inserts/updates/deletes in one local transaction.
5. Advance cursor only if the full pull for that room succeeds.
6. Cursor value must be server-generated (`updated_at` max or explicit sync seq)—never device clock alone.

### Idempotency

Remote writes use client UUIDs + `upsert` on `id` for creates. Replaying a create must not duplicate rows.

## 11. Conflict strategy

| Situation | Handling |
|---|---|
| Closed period / archived room | `conflict`; sync-status UI: retry after reopen or discard |
| FK / unique violations | `conflict` |
| Inactive category on expense sync | allow if category exists (per product spec) |
| Concurrent edits | server `updated_at` wins for pull; if local pending diverges after reject → conflict |
| Membership lost while offline | conflict; keep local + queue; do not wipe DB |
| Session expired | pause push; keep local; banner to re-auth; resume queue after session |

User-visible messages only; no raw Postgres/SQLite errors.

## 12. Auth & connectivity

- Restore persisted session offline → allow local app use.
- New authentication requires network.
- Token refresh failure offline → local data stays; sync paused with explicit state `session_expired`.
- Never clear local DB on transient auth errors.
- Distinguish: `offline` | `online_supabase_down` | `session_expired` | `syncing` | `pending` | `conflict`.

## 13. Supabase migrations (minimal)

1. Ensure `updated_at` is set on UPDATE for syncable tables (trigger).
2. Backfill `updated_at = coalesce(updated_at, created_at)` where null.
3. Indexes for incremental pull, e.g. `(room_id, updated_at)` on expenses/categories/beneficiaries/payers/periods.
4. Add `deleted_at` to categories/beneficiaries/payers **or** document hard-delete + pull tombstone strategy; prefer soft delete for multi-device consistency.
5. RPC `pull_room_changes(p_room_id uuid, p_since timestamptz)` returning changed rows (including soft-deleted) and a `server_time` cursor.
6. Keep existing RLS and closed-month triggers; client must not bypass them.

No destructive rewrites of existing production data.

## 14. UI integration (minimal)

Reuse existing sync badges and `sync-status` page. Add only:

- Offline indicator when `!online`.
- Syncing / pending / last sync / error / conflict (extend current signals).
- Per-expense sync icons already present—keep.
- Clear copy when an online-only action is attempted offline.

No layout redesign.

## 15. Vertical slicing strategy

Ship end-to-end slices; each slice is independently testable by a subagent.

| Slice | Delivers |
|---|---|
| **S0** | Web-capable local DB + schema migrations harness |
| **S1** | Queue primitives: transaction, coalesce, deps, recover processing, non-stopping errors |
| **S2** | Expense local-first read/write + push (vertical) |
| **S3** | Incremental pull for expenses (+ beneficiaries) |
| **S4** | Categories / beneficiaries / payers soft-delete + ordered sync |
| **S5** | Rooms + periods cache; room-main offline open |
| **S6** | Dashboard from local; online-only gates for RPCs/invites |
| **S7** | Auth/connectivity states + UI polish |
| **S8** | Supabase pull migration hardening + docs |

S2 is the first user-visible offline-first milestone.

## 16. Testing requirements

Mandatory scenarios (unit and/or integration):

1. Load local data without network.
2. Create record offline.
3. UI shows change immediately.
4. Change survives app restart (local DB).
5. Op stored in queue.
6. On reconnect, op syncs.
7. Replay does not duplicate.
8. Remote changes land in local DB.
9. Deletes propagate (soft delete).
10. Dependencies sync in order.
11. No concurrent sync runs.
12. Error does not delete pending ops.
13. Expired session does not lose pending ops.
14. Conflict visible and resolvable (retry/discard).
15. App works if Supabase is down but local data exists.

Stack: existing Jasmine/Karma unit tests; integration tests against local DB adapter; Playwright only if explicitly added later (not required to start S0–S2).

## 17. File ownership (design-level)

| Area | Primary files |
|---|---|
| Local DB | `src/app/data/local/local-database.service.ts` |
| Local repos | `src/app/data/local/local-store.service.ts` (+ possible splits) |
| Sync | `src/app/core/services/sync-queue.service.ts` → evolve / extract `data/sync/*` |
| Domain services | `expense|category|beneficiary|payer|room|period|dashboard.service.ts` |
| Remote mappers | `src/app/data/remote/supabase.mappers.ts` |
| App init | `src/app/app.component.ts` |
| Migrations | `supabase/migrations/0009_*.sql` |
| Models/utils | `domain.models.ts`, `sync.utils.ts` |

## 18. Acceptance summary

Done when:

- Native and web use local-first for expenses (S2) and then remaining offline-required entities.
- Room main opens offline with cached room/role/period/expenses.
- Queue is transactional, coalesced, dependency-aware, single-flight, and recoverable.
- Push + incremental pull work; conflicts are user-visible.
- Existing business rules still enforced by Supabase on sync.
- No unrelated redesign; public service APIs largely preserved.

---

## Spec self-review

- Placeholders: none intentional; soft-delete remote for refs explicitly prefers migration over ambiguous tombstones.
- Consistency: statuses keep current names; architecture matches slices.
- Scope: one design; implementation plan splits into atomic TDD tasks / vertical slices.
- Ambiguity resolved: web gets jeep-sqlite; RPC mutations stay online-only in slice 1; expense vertical slice first.
