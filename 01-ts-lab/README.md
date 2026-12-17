# 01-ts-lab: TypeScript + Jest without React Native

**Modules:** M01 TypeScript · M02 Jest + TDD · M10a the offline queue algorithm, done in pure TypeScript
**Why plain TypeScript first:** feedback in milliseconds, no simulator. Most bugs in offline-first apps are in *logic*
(queue ordering, retries, conflict rules), and logic belongs in pure, testable functions. That separation of
concerns is the core idea of the whole job.

## Setup (your first hands-on step)

```bash
cd 01-ts-lab
npm init -y
npm i -D typescript jest ts-jest @types/jest
npm i zod
npx tsc --init          # then set "strict": true, "noUncheckedIndexedAccess": true
npx ts-jest config:init
```

Layout: `src/<topic>/<thing>.ts` with `src/<topic>/<thing>.test.ts` next to it. Write your teach-back answers in `NOTES.md`.

---

## M01: TypeScript for app developers 🟢

**Learn:** TS Handbook (Everyday Types, Narrowing, Generics, Utility Types) · Zod docs.

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Model an `Inspection` (`id`, `title`, `status: 'draft' \| 'submitted' \| 'approved'`, `updatedAt`, optional `notes`). Write `canEdit(i)` with exhaustive narrowing (`never` check in `default`). | Adding a new status makes the compiler fail until it's handled. |
| 2 | Discriminated union `Result<T, E> = { ok: true; value: T } \| { ok: false; error: E }`. Write `map` and `unwrapOr`. | Tests pass; no `as` casts. |
| 3 | Generic `groupBy<T, K extends PropertyKey>(items, keyFn)`, plus `Pick`/`Omit`/`Partial` to derive `InspectionDraft` and `InspectionPatch` types from `Inspection`. | Types are derived, not copied. |
| 4 | **Typing API data:** write a Zod schema for the API's inspection JSON and `parseInspection(json: unknown): Result<Inspection, string>`. Convert ISO date strings → `Date` in one *mapper* (API DTO → domain model). | Malformed payloads return `ok: false` instead of throwing; the DTO type and domain type are separate. |
| 5 | Type a tiny `apiClient.get<T>(path, schema)` that returns validated `T`. | Callers never see `any`. |

**Best practices:** never trust `JSON.parse` output, because response types are *claims*, not facts (MASVS-CODE: validate
input from untrusted sources). Keep DTOs (wire format) separate from domain models. Use `unknown` over `any`. Use `satisfies` for config objects.

**Explain it:** `interface` vs `type`? Why is `as` dangerous? What does `noUncheckedIndexedAccess` catch? Why validate at runtime if TS already types it?

---

## M02: Jest fundamentals + TDD 🟢

**Learn:** jestjs.io docs (Getting Started, Matchers, Mock Functions, Timer Mocks, Async).

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | TDD a `formatRelativeTime(date, now)`: write failing tests first (red → green → refactor). | You committed the failing test before the implementation. |
| 2 | `debounce(fn, ms)` tested with `jest.useFakeTimers()`. | No real waiting in tests. |
| 3 | `fetchWithRetry(fn, { retries, baseDelayMs })` with **exponential backoff + jitter**. Test with fake timers and a mocked `Math.random`. | Tests prove delays of about 1×, 2×, 4× and give up after N. |
| 4 | Mock a module (`jest.mock('./clock')`) and spy (`jest.spyOn`). | You can explain mock vs spy vs stub. |
| 5 | Run `npx jest --coverage`, then find one *untested branch* and test it. | Coverage is a pointer to gaps, not a target. |

**Best practices:** test behaviour, not implementation. Use Arrange-Act-Assert. One reason to fail per test. Inject time and randomness (`now`, `random`) to keep tests deterministic.

---

## M10a: The offline action queue, pure logic 🟣 (Week 2, Day 12)

Build the *brain* of the queue here with zero React Native, then plug it into the capstone in M10.

```ts
type QueuedAction = {
  id: string;               // client-generated UUID = idempotency key
  type: 'inspection/create' | 'inspection/update';
  payload: unknown;
  createdAt: number;
  attempts: number;
  nextAttemptAt: number;
  status: 'pending' | 'in_flight' | 'failed' | 'dead';
  lastError?: string;
};
```

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | `enqueue`, `nextReady(queue, now)`: FIFO, only actions whose `nextAttemptAt <= now`. | Order is preserved per entity. |
| 2 | `onFailure(action, error, now)`: retryable (network, 5xx, 429) → backoff; non-retryable (400, 422) → `dead`. | Table-driven tests (`it.each`) cover every error class. |
| 3 | **Coalescing:** `create` + `update` on the same unsent entity merge into one `create`. | Fewer requests; tests prove it. |
| 4 | `processQueue(storage, transport, clock)` with injected interfaces. Use an in-memory storage fake. | Simulated "crash" mid-run (an `in_flight` item on restart) is recovered as `pending`. |

**Explain it:** Why client-generated IDs? What makes a retry safe (idempotency)? Why jitter? What's a dead-letter queue for?
