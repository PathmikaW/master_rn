# 03-offline-app: capstone "Field Inspections" (offline-first)

**Modules:** M07 Architecture · M08 Realm · M09 Offline sync · M10 Action queue · M11 Security · M12 Perf/CI/New Arch · M13 Defence

**The app:** field workers create and update inspections (title, notes, status, checklist) where connectivity is bad.
The app must **show local data instantly**, **accept edits offline**, **survive app kills**, and **sync when the
network returns**. That's the same problem your new team's app solves.

```
03-offline-app/
  app/      React Native app
  server/   mock REST backend (Node + Express): latency/failure switches for testing
  docs/     ADRs, threat model, architecture diagram
```

> **Setup:** bare React Native, latest stable. Follow the setup and best practices in
> [`02-rn-playground/README.md`](../02-rn-playground/README.md), then create the app in `app/`.
>
> **Realm compatibility spike (first hour of Day 8, required, strictly time-boxed):** Realm's last release (20.2.0,
> Aug 2025) is **officially tested only up to RN 0.80** and is no longer maintained. Before building anything, install
> `realm` + `@realm/react` in a fresh RN 0.89 app, open a Realm, and write and read one object on **both** iOS and
> Android (debug **and** release builds).
> - ✅ Works on 0.89: continue on the latest RN.
> - ❌ Anything fails within the hour: re-create `app/` on **RN 0.82.x** (the newest version with no known Realm
>   issues; New Architecture only, like the latest). Don't step back one minor at a time.
> - Either way, record the result in `docs/adr/000-rn-and-realm-versions.md`.
>
> Known community-reported issues to watch for:
> | RN | Issue |
> | --- | --- |
> | 0.80–0.82 | ✅ No known open issues (the 0.80/0.81 Android crash was fixed in 20.2.0) |
> | 0.83+ (React 19.2) | ⚠️ [#7086](https://github.com/realm/realm-js/issues/7086): debug-build crash "Accessing object which has been invalidated or deleted" when live `useQuery` objects go straight into the UI and are then changed in a write. The M07 rule (map Realm objects to plain objects before the UI) largely avoids it. |
> | 0.86+ | ⚠️ [#7157](https://github.com/realm/realm-js/issues/7157): iOS link errors **only** with `use_frameworks!` (often needed for Firebase). The default template doesn't use it. |
> | 0.89 | ❓ No reports yet |
>
> Don't use unvetted community forks of Realm without a review (supply-chain risk, MASVS-CODE). Raise this risk
> with your team: every Realm app on RN 0.83+ is exposed to it.

---

## M07: Architecture and separation of concerns 🟣

**Target architecture (data flows one way):**
```
UI (screens, components)          renders; no Realm/fetch/storage imports
  ↓ hooks (useInspections)        glue: selectors + dispatch, or Realm live queries
State (RTK slices, thunks)        UI/session/sync status; orchestration
  ↓
Repository (InspectionRepository) the ONLY place that knows Realm *and* the API exist
  ↓                ↓
Local (Realm)    Remote (apiClient)   + Sync engine / Outbox (core/sync)
```

```
app/src/
  app/                 store, navigation, providers
  features/inspections/
    ui/  state/  data/ (repository, api, realm schema, mappers)  domain/ (types, pure rules)
  core/
    db/  network/  sync/  security/
```

| # | Exercise | Done when |
| --- | --- | --- |
| 0 | Realm compatibility spike (see the box above) + ADR-000. | Realm opens, writes, and reads on both platforms, or you've picked a fallback RN version. |
| 1 | Build `server/`: `GET /inspections?since=`, `POST` (honours an `Idempotency-Key` header), `PATCH /:id` (uses a `version` field → 409 on conflict). Add `POST /__chaos {latencyMs, failRate, offline}`. | `curl` can make it slow or flaky. |
| 2 | Scaffold the app with the folder layout above. Enforce the boundaries with ESLint `no-restricted-imports` (UI can't import `realm` or `core/network`). | A forbidden import fails lint. |
| 3 | `apiClient`: base URL from config, timeout, typed errors (`NetworkError`, `HttpError(status)`), Zod validation of responses. | Errors are classified (needed by the queue). |
| 4 | ADR-001 in `docs/`: "Realm holds entities; Redux holds UI and sync state". | You can defend it. |

**Key decision to understand:** **never put Realm objects in Redux.** They're live, mutable, and non-serialisable. Either
the UI reads entities from Realm (`useQuery`) and Redux holds only status, or mappers convert them into plain objects first.
Learn both. Know which one your team uses and why.

---

## M08: Realm 🟣

**Learn:** Realm JS README + `@realm/react` README (GitHub `realm/realm-js`). Older MongoDB docs still explain the
concepts well; **ignore all Atlas/Device Sync pages** (that product is deprecated).

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Schemas: `Inspection` (primaryKey `_id`, indexed `updatedAt`), embedded `ChecklistItem` list, plus a `syncStatus` field. | Opens with no errors. |
| 2 | CRUD in `realm.write()` transactions inside the repository. Use `UpdateMode.Modified` for upserts from the server. | Upserting the same server payload twice changes nothing. |
| 3 | `RealmProvider`, `useQuery` with filter/sort (`status == "draft" SORT(updatedAt DESC)`), `useObject`. The list updates live after a write. | No manual refresh needed. |
| 4 | **Migration:** add a `priority` field, bump `schemaVersion`, write `onMigration`. | Old data survives the upgrade. |
| 5 | **Encryption (MASVS-STORAGE/CRYPTO):** generate a 64-byte key on first launch, store it in Keychain/Keystore (`react-native-keychain`), open Realm with `encryptionKey`. | DB file is unreadable without the key; the key is never in JS source or AsyncStorage. |
| 6 | Testing: run the repository against an in-memory Realm (`inMemory: true`) in Jest. | Repo tests don't need a device. |
| 7 | Spike (2h max): the same list on **op-sqlite** or **WatermelonDB**. Write the trade-offs in an ADR. | You can discuss Realm's future knowledgeably. |

**Why mobile apps cache locally:** instant start (no spinner), works offline, fewer requests (battery, data costs),
survives flaky networks. The cost is that you now own consistency, migrations, and data-at-rest security.

**Explain it:** What is a write transaction and why is it required? Live objects vs plain snapshots? What breaks if you skip a migration? What should *never* be stored in Realm unencrypted?

---

## M09: Offline-first sync 🟣

**Principle:** the UI only ever reads **local** data. The network only ever writes **into** local data.

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | `useNetworkStatus` (NetInfo) + offline banner. Treat `isInternetReachable`, not just `isConnected`, as the signal. | Airplane mode shows the banner. |
| 2 | **Pull sync:** `GET /inspections?since=lastSyncedAt` → upsert into Realm → store the new `lastSyncedAt`. | Second sync transfers only the changes. |
| 3 | Sync triggers: app start, app returns to foreground (`AppState`), network regained, pull-to-refresh. Make sure two syncs can't run at once (a lock). | No duplicate concurrent syncs. |
| 4 | Sync status in Redux (`idle/syncing/error`, `lastSyncedAt`), shown in the UI. | User always knows data freshness. |
| 5 | **Conflicts:** use the server's `version` → 409. Implement *server-wins + keep local copy for review*. Write an ADR comparing last-write-wins, server-wins, field-level merge, and CRDTs. | Conflict shows to the user; no silent data loss. |

---

## M10: Offline action queue (outbox pattern) 🟣

Port the M10a logic from `01-ts-lab` (that's why you built it pure).

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Persist the queue **in Realm** (`QueuedAction` schema). Write the entity change **and** the enqueue in **one** transaction. | Kill the app between them and nothing is lost or half-written. |
| 2 | Optimistic UI: the item appears immediately with a "pending" badge; it becomes "synced" on success or "failed" with a retry button. | States visible in the UI. |
| 3 | Queue processor: FIFO, one in flight per entity, backoff + jitter, classify errors (retry vs dead-letter), sends the `Idempotency-Key`. | `__chaos failRate:0.5` still ends with every action synced exactly once. |
| 4 | **Restart recovery:** on launch, reset `in_flight` → `pending`, then resume. | Force-quit mid-sync, relaunch, and it completes. |
| 5 | Push before pull: drain the outbox, then pull, so stale server data doesn't overwrite local edits. | Test proves the ordering. |
| 6 | Awareness: background sync (`react-native-background-fetch` / BackgroundTasks) and OS limits on it. | You can explain why it's "best effort". |

**Explain it:** Outbox vs "just retry the fetch"? What guarantees exactly-once *effects* with at-least-once delivery? What happens to a queued update for a record the server deleted?

---

## M11: Mobile security: OWASP Mobile Top 10 (2024) + MASVS v2.1 🔴

**Learn:** mas.owasp.org (MASVS, MASTG v2, MASWE, MAS checklist) · owasp.org Mobile Top 10.

Write `docs/threat-model.md` (assets, attackers, entry points), then fix and verify each item:

| MASVS | Control on the capstone | Verify by |
| --- | --- | --- |
| STORAGE | Tokens in Keychain/Keystore only; Realm encrypted; nothing sensitive in AsyncStorage, logs, or screenshots; wipe DB + keys + queue on logout | Inspect the app sandbox on a simulator |
| CRYPTO | Platform keystore, no hand-rolled crypto, no hardcoded keys | grep the bundle for secrets |
| AUTH | Short-lived access token + refresh; 401 → refresh once → logout; queued actions survive re-auth safely | Expire a token mid-queue |
| NETWORK | HTTPS only (ATS / `cleartextTrafficPermitted=false`); understand pinning trade-offs (rotation, outages) | Proxy with mitmproxy/Charles |
| PLATFORM | Validate deep link params; no sensitive data in params; minimal permissions | Fire a malicious deep link |
| CODE | `npm audit`, lockfile, Dependabot/Renovate; input validation (Zod); no debug code in release | CI job |
| RESILIENCE | Know when root/jailbreak detection and obfuscation help (and that Hermes bytecode isn't protection) | Write the decision as an ADR |
| PRIVACY | Data minimisation, iOS Privacy Manifest, no PII in analytics or crash logs | Review Sentry events |

**Best practice:** security is *risk-based*. Pick the MASVS profile (L1 baseline / L2 sensitive data) that fits the
app, and explain the choice.

---

## M12: Performance, observability, CI, New Architecture 🔴

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Seed 10k inspections. Profile the list; fix it with memoised rows, `getItemLayout`, and paging Realm results (or FlashList). | Smooth scroll; before/after numbers recorded. |
| 2 | Sentry (or similar) behind an `observability` interface, plus an error boundary. Scrub PII. | Crash shows up, no PII in it. |
| 3 | GitHub Actions: `lint`, `tsc --noEmit`, `jest --coverage` on every PR. | Red PR on a type error. |
| 4 | New Architecture study: Fabric, TurboModules, Codegen, JSI. Write a minimal TurboModule spec (e.g. `getBatteryLevel`). | You can draw old bridge vs JSI. |

---

## M13: Capstone defence ⭐

- `docs/architecture.md`: one diagram plus a 1-page explanation, written for a new teammate.
- 5+ ADRs (state split, Realm vs alternatives, conflict strategy, queue design, security profile).
- Record yourself giving a 20-minute walkthrough. Then have Claude play a sceptical senior reviewer and grill you.
