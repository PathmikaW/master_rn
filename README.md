# master_rn: 3-Week Mobile Engineer Ramp-Up

A **3-week, day-by-day** hands-on plan to get job-ready on this stack, with Claude-based AI development learned
alongside it. Every concept from the job brief is covered. Deeper exercises stay in each folder's README for later.

**Job stack:** React Native + TypeScript · React Navigation · Redux Toolkit · Realm · Jest
**Job concepts:** offline-first · offline action queue · separation of concerns
**Applied throughout:** industry best practices · OWASP Mobile Top 10 · OWASP MASVS v2.1 / MASTG v2

> Last reviewed: **2026-12-17**. The plan's decisions are **locked**: see "Locked decisions" in [`CLAUDE.md`](CLAUDE.md).
> Change them only on purpose, and record the change there.

---

## 1. Repo layout

| Folder | What it is | Used in |
| --- | --- | --- |
| [`01-ts-lab/`](01-ts-lab/) | Plain TypeScript + Jest, no simulator. Fast feedback for pure logic. | Week 1 (Days 1–2), Week 2 (Day 12) |
| [`02-rn-playground/`](02-rn-playground/) | Throwaway RN app for components, hooks, navigation, Redux, and tests. Try alternative approaches in `src/experiments/`. | Week 1 |
| [`03-offline-app/`](03-offline-app/) | **Capstone**: offline-first "Field Inspections" app + mock backend, built like the job's project. | Weeks 2–3 |
| [`ai-lab/`](ai-lab/) | Claude AI development track: Claude Code, skills, hooks, MCP, Claude API, Agent SDK. | Practised every week |
| [`VitalsApp/`](VitalsApp/) | Old app, **left untouched**. Not part of the plan. | — |

[`CLAUDE.md`](CLAUDE.md) tells Claude to act as a mentor in this repo: hints first, full solutions only when you say "solve it".

**Exercise references** like `M05 #1–4` mean module M05, exercises 1–4, in that folder's README. Exercises not
listed in the day plan are **deeper practice**. Do them later if the job needs it.

---

## 2. How each day works (about 4 hours)

1. **Learn (about 45 min):** read the linked docs (section 6) for the day's topics.
2. **Build (about 2.5 h):** do the listed exercises yourself. Ask Claude for hints, not answers.
3. **Test:** each exercise has a "Done when" check. Most are Jest tests.
4. **Teach back (about 15 min):** answer the module's "Explain it" questions in `NOTES.md` without looking.
5. **Commit:** one branch per day (`feat/d04-navigation`), Conventional Commits, merged through a PR, with a tag at
   the end of each week. See [CONTRIBUTING.md](CONTRIBUTING.md).

Day 7 of each week is review and catch-up: finish what slipped, then redo the teach-back questions.

---

## 3. The 3-week plan

### Week 1: Foundations + the job's core stack

| Day | Topics | Do | AI practice |
| --- | --- | --- | --- |
| 1 | **TypeScript:** strict mode, unions and narrowing, generics, utility types, typing API data (`unknown` + Zod), DTO vs domain model | `01-ts-lab` setup, M01 #1, #2, #4 | A1 #1, #2, #5: CLAUDE.md, permissions (deny `.env`), prompts with verification criteria |
| 2 | **Jest:** matchers, mocks vs spies, fake timers, async tests, TDD, retry with backoff + jitter | M02 #1–3 | A1 #3: use plan mode for M02 #3 |
| 3 | **RN core:** functional components, typed props, FlatList states, accessibility, hooks, custom hooks with cleanup, re-render performance, React Compiler | `02-rn-playground` setup, M03 #1–3, read #5 | A1 #4: context hygiene (`/clear`, `/compact`) |
| 4 | **React Navigation:** native stack, typed params, pass ids not objects, nested tabs, deep links + validation, static vs dynamic API, v8 changes | M04 #1, #2, #4, #5 | Let Claude explain one concept you got wrong |
| 5 | **Redux Toolkit:** store + typed hooks, slices, `createEntityAdapter`, `createAsyncThunk` lifecycle, memoised selectors, RTK Query (read) | M05 #1–4 | A2 #1: explore → plan → code → verify on M05 #3 |
| 6 | **Redux side effects + testing:** optimistic update with rollback, listener middleware, RN Testing Library, `renderHook`, thunk tests, MSW, mocking native modules | M05 #5, M06 #1, #3, #4 | A2 #2, #3: TDD with Claude, `/code-review` your branch |
| 7 | **Review + catch-up** | Finish slipped work, teach-back for M01–M06 | Save your 5 best prompts in `ai-lab/prompts/` |

### Week 2: Architecture, Realm, offline-first, action queue (capstone)

| Day | Topics | Do | AI practice |
| --- | --- | --- | --- |
| 8 | **Realm smoke test** (15 min) · **Separation of concerns:** UI → state → repository → local/remote; feature folders; ESLint import boundaries; typed API errors; mock backend with failure switches | M07 #0–3, write ADR-001 (#4) | Have Claude critique your layer boundaries |
| 9 | **Realm basics:** schemas, primary keys, indexes, write transactions, upserts, `@realm/react` (`RealmProvider`, `useQuery`, `useObject`), live results, why apps cache locally | M08 #1–3 | Read the Realm note (section 4) |
| 10 | **Realm in production:** migrations (`schemaVersion`), encryption key in Keychain (MASVS-STORAGE/CRYPTO), in-memory Realm for Jest, alternatives (op-sqlite, WatermelonDB) | M08 #4–6, read #7 | A2 #4: debug with hypotheses, not fixes |
| 11 | **Offline-first sync:** NetInfo + `isInternetReachable`, pull/delta sync with `lastSyncedAt`, sync triggers (start, foreground, reconnect), sync lock, sync status in Redux, conflict strategies (LWW, server-wins, merge, CRDT) | M09 #1–4, conflict ADR from #5 | — |
| 12 | **Action queue, pure logic:** outbox pattern, client UUIDs as idempotency keys, FIFO per entity, retryable vs fatal errors, dead-letter, coalescing, crash recovery | M10a #1, #2, #4 in `01-ts-lab` | A3 #1 (`rn-feature` skill), A3 #4 (format + typecheck hook) |
| 13 | **Action queue in the app:** queue persisted in Realm in the same transaction as the entity change, optimistic UI states, processor with backoff + `Idempotency-Key`, restart recovery, push before pull, background sync limits | M10 #1–5, read #6 | Use the mock server's chaos switch to prove exactly-once effects |
| 14 | **Review + catch-up** | Kill-the-app test: edit offline → force-quit → relaunch → reconnect. Everything should sync once. | Teach-back M07–M10 |

### Week 3: Production grade, AI depth, and defence

| Day | Topics | Do | AI practice |
| --- | --- | --- | --- |
| 15 | **Security I:** threat model, OWASP Mobile Top 10 (2024), MASVS STORAGE, CRYPTO, AUTH (token refresh, logout wipe), NETWORK (HTTPS only, pinning trade-offs) | `docs/threat-model.md`, M11 table rows STORAGE → NETWORK | A3 #2 (`masvs-check` skill) |
| 16 | **Security II:** PLATFORM (deep links, permissions), CODE (dependency audit, input validation), RESILIENCE (when root detection is worth it), PRIVACY (minimisation, privacy manifest, PII in logs), MASTG/MASWE self-audit, L1 vs L2 profiles | M11 remaining rows | A4 #1, #3: connect an MCP server; MCP security |
| 17 | **Performance + CI + New Architecture:** list profiling with 10k rows, FlashList, Sentry with PII scrubbing, GitHub Actions (lint, `tsc`, jest), Fabric / TurboModules / Codegen / JSI | M12 #1, #3, read #2 and #4 | `/security-review` on the capstone |
| 18 | **Claude API:** Messages API, structured outputs, streaming + errors, tool use, prompt caching, evals; never ship API keys in a mobile app | A5 #1, #2, #4, read #5–7 | (the whole day is AI) |
| 19 | **AI at team scale:** headless `claude -p`, GitHub Actions PR review, subagents, worktrees, plugins, Agent SDK, OWASP Top 10 for LLM apps | A6 #1, #4; A3 #3 (test-writer subagent) | (the whole day is AI) |
| 20 | **Capstone defence:** architecture doc + diagram, ADRs (state split, Realm, conflicts, queue, security profile) | M13 | Claude plays a sceptical senior reviewer of your docs |
| 21 | **Mock interview + buffer** | Give a 20-minute walkthrough out loud; redo every "Explain it" question | Write your personal AI working agreement (A6 #5) |

### If you fall behind

Protect these, in order. They are exactly what the job brief lists:
1. Days 9–13 (Realm, offline sync, action queue)
2. Days 4–6 (Navigation, Redux Toolkit, Jest)
3. Day 8 (separation of concerns)

Days 17–19 can shrink to reading the topics and answering the questions.

---

## 4. Platform, versions, and the Realm situation

**Platform decision:** **bare React Native 0.82.1, pinned for both RN apps** (React Native Community CLI). No Expo
and no dev client. Use **Node 24 LTS**. Setup, the Xcode 27 Podfile fix, and the pinning rules are in
[`02-rn-playground/README.md`](02-rn-playground/README.md).

**Why 0.82.1 (the safest choice, not the newest):**
- Realm is the job's riskiest dependency. Realm 20.2.0 is officially tested only up to RN 0.80 and has been
  unmaintained since Oct 2025. Users report it working on 0.80–0.82, with open bugs from 0.83 (a debug-build crash
  with live `useQuery` objects in lists, which is exactly what Day 9 practises) and 0.86 (iOS linking with `use_frameworks!`).
- **Verified on 2026-12-17** (Xcode 27, iOS 26.5 simulator, Android API 35 emulator), comparing 0.82.1 against 0.85.3:

  | | 0.82.1 ✅ chosen | 0.85.3 |
  | --- | --- | --- |
  | iOS release build | ✅ (2 Podfile fixes) | ✅ (1 Podfile fix) |
  | Android release build | ✅ | ✅ |
  | Realm write + read, Android release build | ✅ | ✅ |
  | Realm write + read, iOS release build (simulator) | ✅ | not run |
  | Known Realm bugs | none | #7086 (debug builds) |

- Trade-off accepted: 0.82 is outside React Native's supported-release window (no more patches), and newer Xcode
  versions may need more Podfile fixes. Fine for a 3-week learning plan. Upgrading it later with the Upgrade Helper is
  good practice.

Versions this repo uses (pinned by the 0.82.1 template or checked on npm on 2026-12-17):

| Package | Version | Notes |
| --- | --- | --- |
| react-native / react | **0.82.1** / 19.1.1 | New Architecture only (since 0.82); Hermes default. Latest RN is 0.89 |
| @react-navigation/native | 7.x | Supports 0.82. v8 (alpha): native bottom tabs by default, typed hooks |
| @reduxjs/toolkit | 2.x | RTK Query included |
| realm / @realm/react | 20.2.0 / 0.20.0 | No sync; unmaintained since Oct 2025 |
| jest / @testing-library/react-native | 29.x (template) / 14.x | Keep the template's Jest. RNTL 14 supports RN ≥ 0.78 |
| react-native-keychain | 11.x | Needs RN ≥ 0.82 ✅ |

**Realm, now and next:** MongoDB deprecated Atlas Device Sync and the Device SDKs (end of life 30 Sept 2025). The
**on-device database continues** as a community-maintained open-source project **without sync**. Teams like yours
build their own sync and action queue against their own API, which is what Week 2 covers. Know the risks
(maintenance, RN compatibility, eventual replacement) and the alternatives, but learn Realm properly: it's what the
team uses. Details are in [`03-offline-app/README.md`](03-offline-app/README.md).

---

## 5. Security checklist (MASVS v2.1)

| Group | Where you practise it |
| --- | --- |
| STORAGE / CRYPTO | Day 10 (Realm encryption, key in Keychain), Day 15 |
| AUTH / NETWORK | Day 8 (API client), Day 15 |
| PLATFORM | Day 4 (deep link validation), Day 16 |
| CODE | Day 1 (validate all input with Zod), Days 16–17 (audit, CI) |
| RESILIENCE / PRIVACY | Day 16 |

---

## 6. Reference links (for further study)

**TypeScript and Jest**
- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/intro.html
- Zod: https://zod.dev
- Jest docs: https://jestjs.io/docs/getting-started · Timer mocks: https://jestjs.io/docs/timer-mocks

**React and React Native**
- React Learn: https://react.dev/learn · You Might Not Need an Effect: https://react.dev/learn/you-might-not-need-an-effect
- React Compiler: https://react.dev/learn/react-compiler
- React Native docs: https://reactnative.dev/docs/getting-started · Accessibility: https://reactnative.dev/docs/accessibility
- Performance: https://reactnative.dev/docs/performance · FlashList: https://shopify.github.io/flash-list/
- New Architecture: https://reactnative.dev/architecture/landing-page · RN blog: https://reactnative.dev/blog
- Environment setup (bare RN): https://reactnative.dev/docs/set-up-your-environment
- React Native Community CLI: https://github.com/react-native-community/cli
- Upgrade Helper: https://react-native-community.github.io/upgrade-helper/
- Release builds: Android https://reactnative.dev/docs/signed-apk-android · iOS https://reactnative.dev/docs/publishing-to-app-store

**React Navigation**
- Getting started: https://reactnavigation.org/docs/getting-started
- Params: https://reactnavigation.org/docs/params · TypeScript: https://reactnavigation.org/docs/typescript
- Nesting: https://reactnavigation.org/docs/nesting-navigators · Deep linking: https://reactnavigation.org/docs/deep-linking
- v8 upgrade guide: https://reactnavigation.org/docs/8.x/upgrading-from-7.x/

**Redux Toolkit**
- Redux Essentials: https://redux.js.org/tutorials/essentials/part-1-overview-concepts
- Style Guide: https://redux.js.org/style-guide/
- Usage with TypeScript: https://redux-toolkit.js.org/usage/usage-with-typescript
- createEntityAdapter: https://redux-toolkit.js.org/api/createEntityAdapter
- Listener middleware: https://redux-toolkit.js.org/api/createListenerMiddleware
- RTK Query: https://redux-toolkit.js.org/rtk-query/overview

**Testing**
- React Native Testing Library: https://callstack.github.io/react-native-testing-library/
- Common mistakes with RTL: https://kentcdodds.com/blog/common-mistakes-with-react-testing-library
- MSW: https://mswjs.io/docs · E2E: Maestro https://maestro.dev · Detox https://wix.github.io/Detox/

**Realm and local data**
- realm-js repo: https://github.com/realm/realm-js
- @realm/react: https://github.com/realm/realm-js/tree/main/packages/realm-react
- Device Sync deprecation: https://github.com/realm/realm-js/discussions/6884
- Archived React Native SDK docs (good for concepts; skip the Sync pages): https://www.mongodb.com/docs/atlas/device-sdks/sdk/react-native/
- Alternatives: op-sqlite https://github.com/OP-Engineering/op-sqlite · WatermelonDB https://watermelondb.dev · PowerSync https://www.powersync.com

**Offline-first and action queues**
- NetInfo: https://github.com/react-native-netinfo/react-native-netinfo
- Local-first software (Ink & Switch): https://www.inkandswitch.com/local-first/
- Transactional outbox pattern: https://microservices.io/patterns/data/transactional-outbox.html
- Idempotent requests (Stripe): https://docs.stripe.com/api/idempotent_requests
- Exponential backoff and jitter (AWS): https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/

**Mobile security**
- OWASP MAS project (MASVS, MASTG, MASWE): https://mas.owasp.org
- MASVS: https://mas.owasp.org/MASVS/ · MASTG: https://mas.owasp.org/MASTG/ · MASWE: https://mas.owasp.org/MASWE/
- MAS checklists: https://mas.owasp.org/checklists/
- OWASP Mobile Top 10: https://owasp.org/www-project-mobile-top-10/
- React Native security guide: https://reactnative.dev/docs/security
- react-native-keychain: https://github.com/oblador/react-native-keychain
- Sentry for React Native: https://docs.sentry.io/platforms/react-native/

**Claude and AI development**
- Claude Code docs: https://code.claude.com/docs
- Claude Agent SDK: https://code.claude.com/docs/en/agent-sdk
- Claude API docs: https://platform.claude.com/docs
- Model Context Protocol: https://modelcontextprotocol.io
- Claude Code GitHub Action: https://github.com/anthropics/claude-code-action
- Anthropic engineering blog: https://www.anthropic.com/engineering
- OWASP Top 10 for LLM Applications: https://genai.owasp.org/llm-top-10/

---

## 7. Progress tracker

- [ ] D1 TypeScript · [ ] D2 Jest · [ ] D3 RN core · [ ] D4 Navigation · [ ] D5 Redux · [ ] D6 Redux + testing · [ ] D7 Review
- [ ] D8 Architecture · [ ] D9 Realm basics · [ ] D10 Realm production · [ ] D11 Sync · [ ] D12 Queue logic · [ ] D13 Queue in app · [ ] D14 Review
- [ ] D15 Security I · [ ] D16 Security II · [ ] D17 Perf/CI/New Arch · [ ] D18 Claude API · [ ] D19 AI at scale · [ ] D20 Defence · [ ] D21 Mock interview
