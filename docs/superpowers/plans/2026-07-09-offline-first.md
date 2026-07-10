# Offline-First Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **Spec:** `docs/superpowers/specs/2026-07-09-offline-first-design.md`
>
> **Constraint:** Do not change visual design, navigation, or business rules. Prefer extending existing services over rewrites. User previously requested no unsolicited git commits during analysis; when executing this plan, commit per task only if the user/session allows commits.

**Goal:** Convert the existing app to local-first reads/writes with a robust sync queue, incremental pull, and offline room usage—starting with an expenses vertical slice.

**Architecture:** Keep Angular services as the component API. Persist via Capacitor SQLite (native + jeep-sqlite web). SyncEngine handles coalesce, dependency order, single-flight push, then cursor-based pull to Supabase. Components stay unchanged except minimal load/indicator wiring.

**Tech Stack:** Ionic Angular 20, Capacitor 8, `@capacitor-community/sqlite`, `@capacitor/network`, Supabase JS, Jasmine/Karma.

**Vertical slices:** S0 storage → S1 queue primitives → S2 expense push → S3 expense pull → S4 refs → S5 rooms/periods cache → S6 dashboard/gates → S7 auth/UI → S8 remote migration polish.

---

## File structure (locked decisions)

| Path | Responsibility |
|---|---|
| `src/app/data/local/local-database.service.ts` | SQLite connection, migrations, transactions |
| `src/app/data/local/local-store.service.ts` | Entity CRUD + queue persistence (split later only if file becomes unwieldy) |
| `src/app/data/sync/coalesce-queue.ts` | Pure coalescing of `SyncQueueItem[]` |
| `src/app/data/sync/dependency-order.ts` | Pure sort of queue ops by entity graph |
| `src/app/data/sync/sync-engine.service.ts` | Orchestrates process/push/pull; gradually absorbs `SyncQueueService` logic |
| `src/app/data/remote/pull.service.ts` | Supabase incremental pull client |
| `src/app/core/services/sync-queue.service.ts` | Facade kept for UI; delegates to SyncEngine during migration |
| `src/app/core/services/expense.service.ts` | Local-first expense API |
| `src/app/shared/utils/sync.utils.ts` | `newId`, `classifySyncError`, constants |
| `supabase/migrations/0009_sync_cursors_and_soft_deletes.sql` | Server `updated_at` + pull RPC + soft deletes |

Pure functions (`coalesce-queue`, `dependency-order`) are unit-tested without Angular TestBed.

---

## Slice S0 — Local DB on all platforms + migration harness

### Task 1: Transaction helper on LocalDatabaseService

**Files:**
- Modify: `src/app/data/local/local-database.service.ts`
- Test: `src/app/data/local/local-database.service.spec.ts` (create)

- [ ] **Step 1: Write the failing test**

```typescript
import { LocalDatabaseService } from './local-database.service';

describe('LocalDatabaseService transactions', () => {
  it('exposes withTransaction that runs the callback', async () => {
    const db = new LocalDatabaseService();
    // Spy-friendly: method must exist
    expect(typeof (db as unknown as { withTransaction: unknown }).withTransaction).toBe('function');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx ng test --no-watch --browsers=ChromeHeadless --include=**/local-database.service.spec.ts`  
Expected: FAIL (method missing or suite error)

- [ ] **Step 3: Write minimal implementation**

Add to `LocalDatabaseService`:

```typescript
async withTransaction<T>(fn: (db: SQLiteDBConnection) => Promise<T>): Promise<T> {
  const database = await this.getConnection();
  await database.execute('BEGIN;');
  try {
    const result = await fn(database);
    await database.execute('COMMIT;');
    return result;
  } catch (error) {
    try {
      await database.execute('ROLLBACK;');
    } catch {
      // ignore rollback errors
    }
    throw error;
  }
}
```

- [ ] **Step 4: Re-run test — expect PASS**

- [ ] **Step 5: Commit** (if commits enabled)

```bash
git add src/app/data/local/local-database.service.ts src/app/data/local/local-database.service.spec.ts
git commit -m "feat(local-db): add withTransaction helper"
```

---

### Task 2: Enable local DB init on web (remove native-only gate in app bootstrap)

**Files:**
- Modify: `src/app/app.component.ts`
- Test: `src/app/app.component.spec.ts`

- [ ] **Step 1: Write/adjust failing expectation**

In `app.component.spec.ts`, assert that construction triggers local DB initialize even when Capacitor is not native—mock `LocalDatabaseService.initialize` and `SyncQueueService.start`, and spy `Capacitor.isNativePlatform` to return `false`; expect `initialize` still called after the change.

- [ ] **Step 2: Run test — expect FAIL** (initialize not called on web today)

- [ ] **Step 3: Minimal implementation**

In `app.component.ts` constructor / init:

```typescript
void this.initLocal();

private async initLocal(): Promise<void> {
  await this.localDatabase.initialize();
  this.syncQueue.start();
  if (Capacitor.isNativePlatform()) {
    await App.addListener('resume', () => void this.syncQueue.process('resume'));
  } else if (typeof document !== 'undefined') {
    document.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'visible') {
        void this.syncQueue.process('resume');
      }
    });
  }
}
```

Remove the early `if (Capacitor.isNativePlatform())` that skipped DB init.

Ensure jeep-sqlite web assets are initialized per `@capacitor-community/sqlite` docs if `initialize()` throws on web—add the minimal `window` custom element bootstrap required by the plugin in `main.ts` only if tests/runtime require it.

- [ ] **Step 4: Run test — PASS**

- [ ] **Step 5: Commit**

```bash
git commit -m "feat: initialize local SQLite on web and native"
```

---

### Task 3: Schema v5 — add `entity_id` + `updated_at` to sync_queue

**Files:**
- Modify: `src/app/data/local/local-database.service.ts` (bump `schemaVersion` to 5, add `applyVersion5Schema`)
- Test: `src/app/data/local/local-database.service.spec.ts`

- [ ] **Step 1: Failing test**

```typescript
it('migrates to schema version 5 with sync_queue.entity_id', async () => {
  // After initialize, meta schema_version must be >= 5
  // and PRAGMA table_info(sync_queue) must include entity_id and updated_at
});
```

(Use real initialize in browser with jeep-sqlite, or unit-test the SQL statements array exported/tested via a package-private method `buildVersion5Statements(): string[]` containing `entity_id` / `updated_at`.)

Prefer testing statement list if full SQLite in Karma is flaky:

```typescript
expect(service.buildVersion5Statements().join('\n')).toContain('entity_id');
expect(service.buildVersion5Statements().join('\n')).toContain('updated_at');
```

- [ ] **Step 2: Run — FAIL**

- [ ] **Step 3: Implement `applyVersion5Schema`**

Rebuild `sync_queue` (CHECK constraints cannot ALTER) copying existing rows, setting `entity_id` from JSON `payload.id` when possible:

```sql
entity_id TEXT NOT NULL DEFAULT '',
updated_at TEXT
```

Bump `schemaVersion = 5`.

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(local-db): schema v5 sync_queue entity_id and updated_at"
```

---

## Slice S1 — Queue primitives (pure + store)

### Task 4: Coalesce queue operations (pure function)

**Files:**
- Create: `src/app/data/sync/coalesce-queue.ts`
- Test: `src/app/data/sync/coalesce-queue.spec.ts`

- [ ] **Step 1: Write failing tests**

```typescript
import { coalesceQueue } from './coalesce-queue';
import { SyncQueueItem } from '../../core/models';

function item(partial: Partial<SyncQueueItem> & Pick<SyncQueueItem, 'localId' | 'entityType' | 'operation' | 'payload'>): SyncQueueItem {
  return {
    attemptCount: 0,
    status: 'pending_sync',
    ...partial,
  };
}

describe('coalesceQueue', () => {
  it('merges create + updates into one create with latest payload', () => {
    const result = coalesceQueue([
      item({ localId: 'e1', entityType: 'expense', operation: 'create', payload: { id: 'e1', amount: 1 } }),
      item({ localId: 'e1:update', entityType: 'expense', operation: 'update', payload: { id: 'e1', amount: 2 } }),
      item({ localId: 'e1:update2', entityType: 'expense', operation: 'update', payload: { id: 'e1', amount: 3 } }),
    ]);
    expect(result.length).toBe(1);
    expect(result[0].operation).toBe('create');
    expect((result[0].payload as { amount: number }).amount).toBe(3);
  });

  it('drops create + delete for never-synced entity', () => {
    const result = coalesceQueue([
      item({ localId: 'e1', entityType: 'expense', operation: 'create', payload: { id: 'e1' } }),
      item({ localId: 'e1:delete', entityType: 'expense', operation: 'delete', payload: { id: 'e1' } }),
    ]);
    expect(result).toEqual([]);
  });

  it('collapses update + delete into delete', () => {
    const result = coalesceQueue([
      item({ localId: 'e1:update', entityType: 'expense', operation: 'update', payload: { id: 'e1', amount: 9 } }),
      item({ localId: 'e1:delete', entityType: 'expense', operation: 'delete', payload: { id: 'e1' } }),
    ]);
    expect(result.length).toBe(1);
    expect(result[0].operation).toBe('delete');
  });

  it('merges multiple updates into one', () => {
    const result = coalesceQueue([
      item({ localId: 'a', entityType: 'category', operation: 'update', payload: { id: 'c1', name: 'A' } }),
      item({ localId: 'b', entityType: 'category', operation: 'update', payload: { id: 'c1', name: 'B' } }),
    ]);
    expect(result.length).toBe(1);
    expect((result[0].payload as { name: string }).name).toBe('B');
  });
});
```

- [ ] **Step 2: Run — FAIL** (`coalesceQueue` not found)

- [ ] **Step 3: Implement**

```typescript
import { SyncQueueItem } from '../../core/models';

function entityKey(item: SyncQueueItem): string {
  const id = (item.payload as { id?: string })?.id ?? item.localId;
  return `${item.entityType}:${id}`;
}

export function coalesceQueue(items: SyncQueueItem[]): SyncQueueItem[] {
  const groups = new Map<string, SyncQueueItem[]>();
  for (const item of items) {
    const key = entityKey(item);
    const list = groups.get(key) ?? [];
    list.push(item);
    groups.set(key, list);
  }

  const output: SyncQueueItem[] = [];
  for (const group of groups.values()) {
    const merged = coalesceGroup(group);
    if (merged) {
      output.push(merged);
    }
  }
  return output;
}

function coalesceGroup(group: SyncQueueItem[]): SyncQueueItem | null {
  let op: SyncQueueItem | null = null;
  for (const item of group) {
    if (!op) {
      op = { ...item };
      continue;
    }
    if (op.operation === 'create' && item.operation === 'update') {
      op = { ...op, payload: { ...(op.payload as object), ...(item.payload as object) } };
    } else if (op.operation === 'update' && item.operation === 'update') {
      op = { ...op, payload: { ...(op.payload as object), ...(item.payload as object) }, localId: item.localId };
    } else if (op.operation === 'create' && item.operation === 'delete') {
      return null;
    } else if (op.operation === 'update' && item.operation === 'delete') {
      op = { ...item };
    } else if (op.operation === 'delete') {
      // ignore subsequent ops
    } else {
      op = { ...item };
    }
  }
  return op;
}
```

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(sync): add coalesceQueue pure helper"
```

---

### Task 5: Dependency order (pure function)

**Files:**
- Create: `src/app/data/sync/dependency-order.ts`
- Test: `src/app/data/sync/dependency-order.spec.ts`

- [ ] **Step 1: Failing tests**

```typescript
import { sortByDependency } from './dependency-order';

describe('sortByDependency', () => {
  it('orders category before expense', () => {
    const sorted = sortByDependency([
      { localId: 'e', entityType: 'expense', operation: 'create', payload: { id: 'e1' }, attemptCount: 0, status: 'pending_sync' },
      { localId: 'c', entityType: 'category', operation: 'create', payload: { id: 'c1' }, attemptCount: 0, status: 'pending_sync' },
    ]);
    expect(sorted.map((i) => i.entityType)).toEqual(['category', 'expense']);
  });

  it('orders beneficiary and payer before expense', () => {
    const sorted = sortByDependency([
      { localId: 'e', entityType: 'expense', operation: 'create', payload: {}, attemptCount: 0, status: 'pending_sync' },
      { localId: 'p', entityType: 'payer', operation: 'create', payload: {}, attemptCount: 0, status: 'pending_sync' },
      { localId: 'b', entityType: 'beneficiary', operation: 'create', payload: {}, attemptCount: 0, status: 'pending_sync' },
    ]);
    expect(sorted[sorted.length - 1].entityType).toBe('expense');
  });
});
```

- [ ] **Step 2: FAIL**

- [ ] **Step 3: Implement**

```typescript
import { SyncEntityType, SyncQueueItem } from '../../core/models';

const RANK: Record<SyncEntityType, number> = {
  category: 10,
  beneficiary: 10,
  payer: 10,
  expense: 20,
};

export function sortByDependency(items: SyncQueueItem[]): SyncQueueItem[] {
  return [...items].sort((a, b) => {
    const rankDiff = (RANK[a.entityType] ?? 100) - (RANK[b.entityType] ?? 100);
    if (rankDiff !== 0) {
      return rankDiff;
    }
    return a.createdAt && b.createdAt
      ? a.createdAt.localeCompare(b.createdAt)
      : a.localId.localeCompare(b.localId);
  });
}
```

Note: add optional `createdAt?: string` on `SyncQueueItem` if not already mapped from DB (it exists on DB rows; ensure `mapQueueItem` sets it).

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(sync): add dependency ordering helper"
```

---

### Task 6: LocalStore.writeAndEnqueue transactional API

**Files:**
- Modify: `src/app/data/local/local-store.service.ts`
- Modify: `src/app/core/models/domain.models.ts` (ensure `createdAt` on `SyncQueueItem` if needed)
- Test: `src/app/data/local/local-store.service.spec.ts` (create; mock `LocalDatabaseService.withTransaction`)

- [ ] **Step 1: Failing test**

```typescript
it('writeAndEnqueue runs mutate and enqueue inside withTransaction', async () => {
  const withTransaction = jasmine.createSpy('withTransaction').and.callFake(async (fn: (db: unknown) => Promise<void>) => fn({}));
  // provide LocalDatabaseService mock
  // call store.writeAndEnqueue(async (db) => { ... }, queueItem)
  expect(withTransaction).toHaveBeenCalled();
});
```

- [ ] **Step 2: FAIL**

- [ ] **Step 3: Implement**

```typescript
async writeAndEnqueue(
  mutate: (db: SQLiteDBConnection) => Promise<void>,
  item: SyncQueueItem,
): Promise<void> {
  await this.db.withTransaction(async (database) => {
    await mutate(database);
    await database.run(
      `INSERT INTO sync_queue
         (local_id, entity_type, entity_id, operation, payload, attempt_count, status, created_at, updated_at)
       VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
       ON CONFLICT(local_id) DO UPDATE SET
         operation = excluded.operation,
         payload = excluded.payload,
         status = excluded.status,
         updated_at = excluded.updated_at;`,
      [
        item.localId,
        item.entityType,
        (item.payload as { id?: string })?.id ?? '',
        item.operation,
        JSON.stringify(item.payload),
        item.attemptCount,
        item.status,
        nowIso(),
        nowIso(),
      ],
    );
  });
}
```

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(local-store): transactional writeAndEnqueue"
```

---

### Task 7: Recover stuck `syncing` rows on process start

**Files:**
- Modify: `src/app/data/local/local-store.service.ts`
- Modify: `src/app/core/services/sync-queue.service.ts`
- Test: `src/app/core/services/sync-queue.service.spec.ts`

- [ ] **Step 1: Failing test**

```typescript
it('reclaims syncing queue rows to pending_sync before processing', async () => {
  spyOn(Capacitor, 'isNativePlatform').and.returnValue(true);
  store.reclaimSyncing.and.resolveTo();
  store.listQueue.and.resolveTo([]);
  const service = TestBed.inject(SyncQueueService);
  await service.process('start');
  expect(store.reclaimSyncing).toHaveBeenCalled();
});
```

Add `reclaimSyncing` to the LocalStore spy list in `beforeEach`.

- [ ] **Step 2: FAIL**

- [ ] **Step 3: Implement**

```typescript
// LocalStore
async reclaimSyncing(): Promise<void> {
  const db = await this.connection();
  await db.run(
    `UPDATE sync_queue SET status = 'pending_sync', updated_at = ? WHERE status = 'syncing';`,
    [nowIso()],
  );
}
```

At start of `SyncQueueService.process`, after online checks:

```typescript
await this.store.reclaimSyncing();
```

Also change `enabled` to allow web once DB works:

```typescript
private get enabled(): boolean {
  return this.supabase.isConfigured;
}
```

(Remove native-only gate for sync processing.)

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(sync): reclaim stuck syncing rows; enable sync on web"
```

---

### Task 8: Do not stop entire queue on one transient failure

**Files:**
- Modify: `src/app/core/services/sync-queue.service.ts`
- Test: `src/app/core/services/sync-queue.service.spec.ts`

- [ ] **Step 1: Failing test**

Simulate `listQueue` returning two items; first `replay` throws retryable error; assert second item still attempted (spy `from` / internal replay). Prefer extracting `processItems(items)` for testability.

```typescript
it('continues processing independent items after a retryable failure', async () => {
  // arrange two pending items; first fails with network error; second succeeds
  // expect both attempted
});
```

- [ ] **Step 2: FAIL** (current code `break`s)

- [ ] **Step 3: Replace `break` with `continue`** for retryable errors; keep conflict handling; still single-flight via `_syncing`.

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "fix(sync): continue queue after transient item failure"
```

---

### Task 9: Integrate coalesce + dependency sort into process()

**Files:**
- Modify: `src/app/core/services/sync-queue.service.ts`
- Test: `src/app/core/services/sync-queue.service.spec.ts`

- [ ] **Step 1: Failing test**

```typescript
it('processes category create before expense create when both pending', async () => {
  // listQueue returns expense then category
  // assert client.from call order: categories then expenses
});
```

- [ ] **Step 2: FAIL**

- [ ] **Step 3: In `process`**

```typescript
import { coalesceQueue } from '../../data/sync/coalesce-queue';
import { sortByDependency } from '../../data/sync/dependency-order';

const queue = sortByDependency(coalesceQueue(await this.store.listQueue()));
```

When coalesce drops create+delete, also delete local orphan expense via store helper if needed (call `deleteExpenseLocal` for dropped creates)—add unit test for that side effect in Task 10 if deferred.

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(sync): coalesce and dependency-sort before push"
```

---

## Slice S2 — Expenses vertical slice (local-first + push)

### Task 10: ExpenseService.listByMonth always local-first

**Files:**
- Modify: `src/app/core/services/expense.service.ts`
- Test: `src/app/core/services/expense.service.spec.ts` (create)

- [ ] **Step 1: Failing tests**

```typescript
describe('ExpenseService.listByMonth', () => {
  it('returns local rows immediately without waiting for remote', async () => {
    store.listExpensesByMonth.and.resolveTo([makeExpense()]);
    connectivity.isOnline.and.resolveTo(true);
    // remote fetch spy that never resolves
    const result = await service.listByMonth('room-1', '2026-05');
    expect(result.length).toBe(1);
  });

  it('returns local rows when offline', async () => {
    connectivity.isOnline.and.resolveTo(false);
    store.listExpensesByMonth.and.resolveTo([makeExpense()]);
    const result = await service.listByMonth('room-1', '2026-05');
    expect(result[0].id).toBe('exp-1');
  });
});
```

- [ ] **Step 2: FAIL** (web path hits remote; native waits on remote when online)

- [ ] **Step 3: Implement**

```typescript
async listByMonth(roomId: string, monthKey: string): Promise<Expense[]> {
  const local = await this.store.listExpensesByMonth(roomId, monthKey);
  if (await this.connectivity.isOnline()) {
    void this.refreshMonthFromRemote(roomId, monthKey);
  }
  return local;
}

private async refreshMonthFromRemote(roomId: string, monthKey: string): Promise<void> {
  try {
    const remote = await this.fetchRemoteByMonth(roomId, monthKey);
    await this.store.cacheRemoteExpenses(remote);
  } catch {
    // ignore; pull engine will retry
  }
}
```

Remove `if (!this.native) return fetchRemote...` branch for list. Keep a temporary remote-only fallback only if `store.listExpensesByMonth` throws because DB not ready—prefer fixing DB init instead.

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(expenses): local-first listByMonth"
```

---

### Task 11: ExpenseService.create/update/softDelete always local+queue (all platforms)

**Files:**
- Modify: `src/app/core/services/expense.service.ts`
- Test: `src/app/core/services/expense.service.spec.ts`

- [ ] **Step 1: Failing tests**

```typescript
it('create writes local and enqueues without calling supabase insert', async () => {
  auth.userId = 'user-1';
  const created = await service.create({ roomId: 'r', categoryId: 'c', amount: 10, expenseDate: '2026-05-01', beneficiaryIds: ['b'] });
  expect(created.id).toBeTruthy();
  expect(store.upsertExpense).toHaveBeenCalled();
  expect(syncQueue.enqueueCreate).toHaveBeenCalled();
  expect(client.from).not.toHaveBeenCalled();
});
```

- [ ] **Step 2: FAIL** on web path

- [ ] **Step 3: Delete remote-only branches** in `create` / `update` / `softDelete`; always use local + queue. Prefer `writeAndEnqueue` once ExpenseService is wired to it (can be same task or immediate follow-up Task 11b).

Minimal create body:

```typescript
async create(input: NewExpenseInput): Promise<Expense> {
  const userId = this.auth.userId;
  if (!userId) throw new Error('NOT_AUTHENTICATED');
  const expense: Expense = {
    id: newId(),
    roomId: input.roomId,
    categoryId: input.categoryId,
    amount: input.amount,
    description: input.description?.trim() || undefined,
    expenseDate: input.expenseDate,
    monthKey: monthKeyFromDateString(input.expenseDate),
    beneficiaryIds: input.beneficiaryIds,
    createdBy: userId,
    createdAt: nowIso(),
    syncStatus: 'pending_sync',
  };
  await this.store.upsertExpense(expense, 'pending_sync');
  await this.syncQueue.enqueueCreate(expense);
  void this.syncQueue.process('expense-create');
  return expense;
}
```

Same pattern for update/softDelete (already native).

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(expenses): local-first writes on all platforms"
```

---

### Task 12: Mark queue item `syncing` during replay + idempotent upsert coverage

**Files:**
- Modify: `src/app/core/services/sync-queue.service.ts`
- Test: `src/app/core/services/sync-queue.service.spec.ts`

- [ ] **Step 1: Failing test**

```typescript
it('sets queue status to syncing before remote upsert', async () => {
  // one create item; mock successful upsert chain
  // expect setQueueStatus(..., 'syncing') before from().upsert
});
```

- [ ] **Step 2: FAIL**

- [ ] **Step 3: Before `replay`**, `await this.store.setQueueStatus(item.localId, 'syncing');` — adjust `setQueueStatus` so transitioning to `syncing` does not always increment `attempt_count` (add overload or separate `markProcessing`). Prefer:

```typescript
async markQueueProcessing(localId: string): Promise<void> {
  const db = await this.connection();
  await db.run(
    `UPDATE sync_queue SET status = 'syncing', last_attempt_at = ?, updated_at = ? WHERE local_id = ?;`,
    [nowIso(), nowIso(), localId],
  );
}
```

Keep attempt increment only on failure.

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(sync): mark queue items syncing during push"
```

---

### Task 13: Room main load — do not block expenses on remote room/period failures

**Files:**
- Modify: `src/app/features/rooms/pages/room-main/room-main.page.ts`
- Test: optional shallow test; if none exists, manual acceptance checklist in commit message is insufficient—add a small pure helper test instead:

**Create:** `src/app/features/rooms/pages/room-main/room-main.loader.ts`

```typescript
export async function loadRoomMainData(deps: {
  getRoom: () => Promise<unknown>;
  getRole: () => Promise<unknown>;
  listCategories: () => Promise<unknown>;
  listBeneficiaries: () => Promise<unknown>;
  getPeriod: () => Promise<unknown>;
  listExpenses: () => Promise<unknown>;
}): Promise<{
  room: unknown;
  role: unknown;
  categories: unknown;
  beneficiaries: unknown;
  period: unknown;
  expenses: unknown;
  partial: boolean;
}> {
  const expenses = await deps.listExpenses();
  const settled = await Promise.allSettled([
    deps.getRoom(),
    deps.getRole(),
    deps.listCategories(),
    deps.listBeneficiaries(),
    deps.getPeriod(),
  ]);
  const value = <T>(i: number, fallback: T): T =>
    settled[i].status === 'fulfilled' ? (settled[i] as PromiseFulfilledResult<T>).value : fallback;
  return {
    expenses,
    room: value(0, null),
    role: value(1, null),
    categories: value(2, []),
    beneficiaries: value(3, []),
    period: value(4, null),
    partial: settled.some((s) => s.status === 'rejected'),
  };
}
```

- [ ] **Step 1: Test loader returns expenses even if getRoom rejects**

- [ ] **Step 2: FAIL**

- [ ] **Step 3: Implement helper + wire `room-main.page.ts` `load()` to use it; show toast only when `partial && !expenses.length` is false—toast soft warning if partial.

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "fix(room-main): keep expenses visible when remote metadata fails"
```

---

### Task 14: S2 acceptance tests (integration-style unit)

**Files:**
- Create: `src/app/data/sync/expense-sync.integration.spec.ts`

Cover with mocks:

1. Offline create → queue has create  
2. Process online → upsert called with same id twice → still one removeQueueItem  
3. Mutex: overlapping `process()` calls → second returns immediately while first runs  

- [ ] Implement tests first (FAIL), then fix gaps in SyncQueueService until PASS.

- [ ] Commit

```bash
git commit -m "test(sync): expense vertical slice acceptance coverage"
```

**S2 exit criteria:** expenses create/list/update/delete work offline; survive restart (manual on device); sync without duplicates; room-main shows local expenses if metadata remote fails.

---

## Slice S3 — Incremental pull (expenses)

### Task 15: Supabase migration — updated_at triggers + pull RPC

**Files:**
- Create: `supabase/migrations/0009_sync_cursors_and_soft_deletes.sql`

- [ ] **Step 1: Write migration SQL (review as “test” via `supabase db lint` / apply on local)**

```sql
-- updated_at touch trigger
create or replace function public.set_updated_at()
returns trigger language plpgsql as $$
begin
  new.updated_at = now();
  return new;
end;
$$;

-- attach to expenses, categories, beneficiaries, payers, rooms, periods, period_payer_status
-- backfill: update ... set updated_at = coalesce(updated_at, created_at);

alter table public.categories add column if not exists deleted_at timestamptz;
alter table public.beneficiaries add column if not exists deleted_at timestamptz;
alter table public.payers add column if not exists deleted_at timestamptz;

create index if not exists idx_expenses_room_updated on public.expenses(room_id, updated_at);
-- similar indexes for other tables

create or replace function public.pull_room_changes(p_room_id uuid, p_since timestamptz)
returns jsonb
language plpgsql
security definer
set search_path = public
as $$
declare
  v_now timestamptz := now();
begin
  if not public.is_room_member(p_room_id) then
    raise exception 'NOT_MEMBER';
  end if;
  return jsonb_build_object(
    'server_time', v_now,
    'expenses', (select coalesce(jsonb_agg(to_jsonb(e)), '[]'::jsonb) from public.expenses e
                 where e.room_id = p_room_id and coalesce(e.updated_at, e.created_at) > coalesce(p_since, '-infinity'::timestamptz)),
    'categories', (select coalesce(jsonb_agg(to_jsonb(c)), '[]'::jsonb) from public.categories c
                   where c.room_id = p_room_id and coalesce(c.updated_at, c.created_at) > coalesce(p_since, '-infinity'::timestamptz)),
    'beneficiaries', (select coalesce(jsonb_agg(to_jsonb(b)), '[]'::jsonb) from public.beneficiaries b
                      where b.room_id = p_room_id and coalesce(b.updated_at, b.created_at) > coalesce(p_since, '-infinity'::timestamptz)),
    'payers', (select coalesce(jsonb_agg(to_jsonb(p)), '[]'::jsonb) from public.payers p
               where p.room_id = p_room_id and coalesce(p.updated_at, p.created_at) > coalesce(p_since, '-infinity'::timestamptz)),
    'periods', (select coalesce(jsonb_agg(to_jsonb(per)), '[]'::jsonb) from public.periods per
                where per.room_id = p_room_id and coalesce(per.updated_at, per.created_at) > coalesce(p_since, '-infinity'::timestamptz))
  );
end;
$$;

grant execute on function public.pull_room_changes(uuid, timestamptz) to authenticated;
```

Include expense_beneficiaries for returned expense ids (second query inside RPC or client follow-up). Prefer embedding beneficiary links in RPC for atomic pull.

- [ ] **Step 2: Apply locally** `npx supabase db reset` or `supabase migration up` — expect success

- [ ] **Step 3: Commit**

```bash
git commit -m "feat(db): sync updated_at triggers, soft deletes, pull_room_changes"
```

---

### Task 16: PullService + cursor in meta

**Files:**
- Create: `src/app/data/remote/pull.service.ts`
- Create: `src/app/data/remote/pull.service.spec.ts`
- Modify: `src/app/data/local/local-store.service.ts` (`getCursor` / `setCursor` / `applyPullBatch`)

- [ ] **Step 1: Failing tests for cursor round-trip and applyPullBatch soft-deletes**

```typescript
it('applyPullBatch upserts expenses and hides soft-deleted', async () => { /* ... */ });
it('setCursor stores sync_cursor:room:{id}', async () => { /* ... */ });
```

- [ ] **Step 2: FAIL**

- [ ] **Step 3: Implement PullService**

```typescript
@Injectable({ providedIn: 'root' })
export class PullService {
  private readonly supabase = inject(SupabaseService);
  private readonly store = inject(LocalStore);

  async pullRoom(roomId: string): Promise<void> {
    const since = await this.store.getCursor(`sync_cursor:room:${roomId}`);
    const { data, error } = await this.supabase.client.rpc('pull_room_changes', {
      p_room_id: roomId,
      p_since: since,
    });
    if (error) throw error;
    const payload = data as {
      server_time: string;
      expenses: unknown[];
      categories: unknown[];
      beneficiaries: unknown[];
      payers: unknown[];
      periods: unknown[];
    };
    await this.store.applyPullBatch(roomId, payload);
    await this.store.setCursor(`sync_cursor:room:${roomId}`, payload.server_time);
  }
}
```

`applyPullBatch` must run in `withTransaction` and **not** overwrite local rows with `sync_status` in (`pending_sync`,`syncing`,`conflict`) for the same id (pending local wins until pushed).

- [ ] **Step 4: PASS + commit**

```bash
git commit -m "feat(sync): incremental pull service and cursors"
```

---

### Task 17: SyncQueueService.process — push then pull

**Files:**
- Modify: `src/app/core/services/sync-queue.service.ts`
- Test: `src/app/core/services/sync-queue.service.spec.ts`

- [ ] **Step 1: Failing test** — after push loop, `pullService.pullRoom` called when `process` given room context OR pulls all cached room ids from store.

Add `process(reason, opts?: { roomId?: string })`.

- [ ] **Step 2: Implement pull after push; failures in pull set `lastError` but do not clear queue**

- [ ] **Step 3: PASS + commit**

```bash
git commit -m "feat(sync): run incremental pull after push"
```

**S3 exit criteria:** remote expense edit appears locally after sync; deleted remote expense disappears locally; cursor advances only on full success; pending local rows not clobbered.

---

## Slice S4 — Reference entities

### Task 18: Soft-delete local categories/beneficiaries/payers

**Files:**
- Modify: `local-database.service.ts` (v6 columns `deleted_at`)
- Modify: `local-store.service.ts` (list filters `deleted_at IS NULL`; delete → soft)
- Modify: `category.service.ts`, `beneficiary.service.ts`, `payer.service.ts`
- Tests: service specs for soft delete + enqueue

- [ ] TDD each service: delete marks `deleted_at`, enqueues delete, list hides row.

- [ ] Sync replay: prefer remote soft delete update; if column exists use it; else keep hard delete remote with conflict on FK.

- [ ] Commit per entity or one commit:

```bash
git commit -m "feat(refs): soft-delete categories beneficiaries payers locally"
```

---

### Task 19: Reference services local-first reads (like expenses)

**Files:** category/beneficiary/payer services

- [ ] Tests: offline list returns store; online returns store then background refresh.

- [ ] Remove “online fetch blocks” paths.

- [ ] Commit

```bash
git commit -m "feat(refs): local-first list for categories beneficiaries payers"
```

---

## Slice S5 — Rooms + periods cache

### Task 20: Schema v7 rooms, room_users, periods, period_payer_status

**Files:** `local-database.service.ts`, `local-store.service.ts`

- [ ] Test migration statements include `CREATE TABLE IF NOT EXISTS rooms`.

- [ ] Implement cache upserts + list methods.

- [ ] Commit

```bash
git commit -m "feat(local-db): cache tables for rooms periods membership"
```

---

### Task 21: RoomService local-first list/get/role

**Files:** `room.service.ts`, `room.service.spec.ts`

- [ ] `listMyRooms`: return local cache first; refresh remote in background when online.

- [ ] `getRoom` / `getMyRole`: local first.

- [ ] `createRoom` / `archiveRoom` / member mutations: still remote; on failure offline throw typed `REQUIRES_NETWORK`.

- [ ] Commit

```bash
git commit -m "feat(rooms): local-first room list and get"
```

---

### Task 22: PeriodService cache reads; mutations online-only

**Files:** `period.service.ts`, specs

- [ ] `getPeriod` / `listPeriods` / `listPayerStatus` local-first.

- [ ] `closePeriod` / `reopenPeriod` / `markPayerPaid` / `saveFinalMessage`: require online; on success write through to local cache.

- [ ] Commit

```bash
git commit -m "feat(periods): cache reads; keep RPC mutations online"
```

---

### Task 23: Wire pull batch to apply rooms/periods

**Files:** `pull.service.ts`, `local-store.service.ts`

- [ ] Extend `applyPullBatch` for periods (and room row if included later).

- [ ] Commit

```bash
git commit -m "feat(pull): apply period changes from pull_room_changes"
```

**S5 exit criteria:** cold start offline opens last room with name, role, period status, expenses from cache.

---

## Slice S6 — Dashboard + online gates

### Task 24: DashboardService from local expenses

**Files:** `dashboard.service.ts`, spec

- [ ] `monthlyTotals` / `categoryBreakdown` compute from `LocalStore` expense lists (add `listExpensesForRoom(roomId)`).

- [ ] Commit

```bash
git commit -m "feat(dashboard): aggregate from local expenses"
```

---

### Task 25: InvitationService offline guard

**Files:** `invitation.service.ts`

- [ ] If offline, methods throw/return empty with clear error code `REQUIRES_NETWORK`; room-list catches and shows empty invites.

- [ ] Commit

```bash
git commit -m "fix(invites): degrade gracefully offline"
```

---

## Slice S7 — Auth / connectivity / UI signals

### Task 26: Sync state model for session_expired

**Files:** `sync-queue.service.ts` or `sync-engine.service.ts`, `auth.service.ts`

- [ ] On push failure messages matching JWT/expired, set signal `authRequired` without clearing queue/DB.

- [ ] Test: pending ops remain after simulated 401.

- [ ] Commit

```bash
git commit -m "feat(sync): pause on expired session without wiping local data"
```

---

### Task 27: Minimal UI indicators

**Files:** `room-main.page.ts`, `sync-status.page.ts`, i18n `en.ts`/`es.ts`

- [ ] Show offline when `connectivity.online() === false`.

- [ ] Show session message when `authRequired`.

- [ ] No layout redesign—reuse pills/buttons.

- [ ] Commit

```bash
git commit -m "feat(ui): offline and session sync indicators"
```

---

## Slice S8 — Hardening + docs

### Task 28: Backoff helper

**Files:** `src/app/data/sync/backoff.ts`, spec

```typescript
export function nextBackoffMs(attemptCount: number): number {
  const base = Math.min(60_000, 1000 * 2 ** Math.max(0, attemptCount - 1));
  return base;
}
```

Skip item if `last_attempt_at + backoff > now` (unit test).

- [ ] Commit

```bash
git commit -m "feat(sync): exponential backoff between retries"
```

---

### Task 29: Conflict discard/retry for categories (parity with expenses)

**Files:** `sync-queue.service.ts` `discard`/`retry`

- [ ] Extend discard/retry for category/beneficiary/payer.

- [ ] Tests.

- [ ] Commit

```bash
git commit -m "feat(sync): retry and discard for reference entities"
```

---

### Task 30: Documentation update

**Files:**
- Modify: `docs/IMPLEMENTATION_PLAN.md` (short pointer to offline-first spec)
- Modify: `docs/superpowers/specs/2026-07-09-offline-first-design.md` status → Implemented slices checklist

- [ ] No product behavior change.

- [ ] Commit if docs commits allowed

```bash
git commit -m "docs: record offline-first implementation status"
```

---

## Subagent-driven execution guide

Run **one task per subagent**. Each subagent must:

1. Read the task steps exactly.
2. Write the failing test first.
3. Run the specified `ng test --include=...` command.
4. Implement minimal code.
5. Re-run tests.
6. Stop for parent review before the next task.

**Suggested batches:**

| Batch | Tasks | Slice |
|---|---|---|
| 1 | 1–3 | S0 |
| 2 | 4–9 | S1 |
| 3 | 10–14 | S2 (first demoable offline expenses) |
| 4 | 15–17 | S3 |
| 5 | 18–19 | S4 |
| 6 | 20–23 | S5 |
| 7 | 24–27 | S6–S7 |
| 8 | 28–30 | S8 |

Do not start Batch 4 until S2 acceptance (Task 14) is green.

---

## Plan self-review

| Spec requirement | Tasks |
|---|---|
| Local-first reads | 10, 19, 21, 22, 24 |
| Local-first writes + queue | 6, 11, 18 |
| Transactional write+enqueue | 1, 6 |
| Coalesce / deps / single-flight / recover processing | 4, 5, 7, 8, 9, 12 |
| Incremental pull + server cursor | 15–17, 23 |
| Soft deletes | 15, 18 |
| Conflicts / session | 26, 29 |
| Connectivity triggers | existing + 2, 27 |
| Web + native storage | 2, 3 |
| Minimal UI | 13, 27 |
| Vertical slice expenses first | 10–14 before 15+ |
| Tests for 15 scenarios | 4–9, 14, 16, 17, 26, 28 |

**Placeholder scan:** Migration SQL in Task 15 is concrete; jeep-sqlite web bootstrap called out as conditional in Task 2 if runtime requires it.  
**Type consistency:** statuses remain `pending_sync` | `syncing` | `synced` | `sync_failed` | `conflict`; entity types match `SyncEntityType`.

---

## Acceptance checklist (global)

- [ ] Offline open last room with cached data  
- [ ] Offline expense CRUD + immediate UI + restart persistence  
- [ ] Queue survives restart; sync on reconnect; no duplicates  
- [ ] Remote changes pull down; deletes propagate  
- [ ] Category-before-expense ordering  
- [ ] No parallel sync; transient error keeps other ops  
- [ ] Session expired keeps local pending  
- [ ] Conflict visible on sync-status  
- [ ] Supabase down: local app still works  
