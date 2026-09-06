# master_rn




# RN Practice Build — "Vitals" (a HealthKit-backed tracker app)

> **Purpose of this document:** This is not a spec for Claude Code to implement. It's a
> **learning contract**. I already have production React Native experience — this project
> exists to re-sharpen syntax, drill the New Architecture, and practice patterns I don't
> use daily (native HealthKit integration, RTK Query, MMKV, feature-based architecture).
> I write 100% of the code myself. Claude Code's job is to teach, review, and guide —
> never to generate application code for me. Full rules are in **"Rules for Claude Code"**
> below — read that section first, every session.

---

## 0. Context (why this project, why these choices)

I'm brushing up for React Native Lead / senior mobile interviews. My prep notes already
cover the *theory* (New Architecture internals, MVVM-via-hooks, feature-based vs
layer-based folders, MMKV vs AsyncStorage, offline strategy, auth token storage, etc.).
This project is the **hands-on lab** for that theory — every architectural decision below
is deliberately chosen to give me something real to point at in an interview, not just
a flashcard answer.

---

## 1. The decision I need locked in: RN CLI (bare) vs Expo

**Answer: plain React Native CLI, bare workflow, latest stable (0.87.x as of Aug 2026),
initialized from scratch.** Not Expo (managed or bare-with-dev-client) for the main build.

Why:

- **HealthKit is the whole point of this project**, and it's a native-only API (Swift).
  The best current binding, [`@kingstinct/react-native-healthkit`](https://github.com/kingstinct/react-native-healthkit),
  is built on **Nitro Modules** (a JSI/New-Architecture native module system) — using it
  means hand-linking a native dependency, touching the Podfile, and reading Swift-facing
  types. That's exactly the "native integration" muscle I want to rebuild, and it's most
  transparent in a bare project where I own the `ios/` folder directly.
- Expo *can* do this via a custom dev client + prebuild, but that adds a config-plugin
  abstraction layer on top of the native linking I'm specifically trying to practice.
  Learning Expo's plugin system is a legitimate skill, but it's a *different* skill than
  the one this project targets.
- **New Architecture (Fabric/JSI/TurboModules) ships enabled by default** on current RN,
  so I get that practice either way — but debugging a native build issue (pod install,
  signing, Xcode scheme) is a recurring "how did you diagnose a native-only crash"
  interview theme, and that's only visible in a bare project.
- `react-native-mmkv` (v3+) is also JSI-based and needs a custom native build — same
  reasoning applies.

**One caveat:** HealthKit is iOS-only and needs a Mac + Xcode + iOS Simulator (or device).
You don't need a real Apple Watch — the iOS Simulator's **Health app lets you manually
add sample data** (steps, heart rate, etc.) for testing. If Android parity matters later,
the equivalent is Health Connect — treat that as an explicit stretch/out-of-scope item,
not part of the one-day core.

---

## 2. What I added to your original list, and why

| You had                  | I added                                                                               | Why                                                                                                                                                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Redux (client state)     | —                                                                                    | Kept, but see §4 — clarifying what it's actually for                                                                                                                                                                                |
| React RTK (server state) | **RTK Query specifically**, wired through a **custom `axiosBaseQuery`** | RTK Query*is* the server-state layer inside Redux Toolkit — this resolves the "RTK vs Axios" overlap into one real, interview-common pattern instead of a conflict                                                                 |
| Redux Thunk              | Kept, scoped down                                                                     | RTK's`configureStore` already includes thunk middleware by default — no separate package needed. I kept it as a concept, but pointed it at HealthKit (a non-REST async source) instead of REST calls, where RTK Query already wins |
| MMKV                     | Same,**plus `redux-persist` + a tiny MMKV storage adapter**                   | So you practice both raw MMKV*and* the redux-persist integration pattern — both come up                                                                                                                                            |
| Tailwind CSS             | **NativeWind v4** (Tailwind's actual compiler, not a Tailwind-alike)            | That's the standard way to get real Tailwind syntax in RN today                                                                                                                                                                       |
| —                       | **TypeScript, strict mode**                                                     | Non-negotiable for interview credibility and for HealthKit's typed bindings to be worth anything                                                                                                                                      |
| —                       | **React Navigation** (native-stack + bottom-tabs)                               | You need*some* navigation library for "a complete app"; this is the ecosystem default                                                                                                                                               |
| —                       | **React Hook Form + Zod**                                                       | Forms + runtime validation at the API/native boundary — ties directly to your TS notes on validating untrusted boundaries                                                                                                            |
| —                       | **Reanimated + Gesture Handler**                                                | New Architecture's UI-thread animation story; also a NativeWind peer dependency                                                                                                                                                       |
| —                       | **FlashList** (over FlatList)                                                   | One list screen practiced with both, so you can*feel* the difference, not just recite it                                                                                                                                            |
| —                       | **ESLint + Prettier + Husky + commitlint**                                      | Enforces the Conventional Commits you asked for, and is table-stakes "best practice"                                                                                                                                                  |
| —                       | **Jest + React Native Testing Library** (1–2 tests, stretch)                   | Cheap to add, and "testing strategy" is a named JD topic in your prep notes                                                                                                                                                           |
| —                       | **`react-native-keychain`** (stretch, one screen only)                        | Your prep notes are explicit that tokens belong in Keychain/Keystore, never AsyncStorage/MMKV — worth 20 minutes to have actually typed that once                                                                                    |

I did **not** add: Firebase, Sentry/Crashlytics, CI/CD, CodePush/EAS Update, or a real
backend. Those are real JD topics but they're operational/infra concepts you can speak to
conceptually — they don't need a working local instance to "click," and adding them would
blow the timebox for near-zero extra learning density. Say so if you disagree and want any
of them folded in as a later phase.

---

## 3. Final stack

| Layer                | Choice                                                                            |
| -------------------- | --------------------------------------------------------------------------------- |
| Framework            | React Native CLI, latest stable (bare), TypeScript strict                         |
| Architecture         | New Architecture (Fabric/TurboModules) — on by default, verify it's not disabled |
| Folder structure     | Feature-based (see §6)                                                           |
| Styling              | NativeWind v4 (Tailwind)                                                          |
| Navigation           | React Navigation (native-stack + bottom-tabs)                                     |
| Client state         | Redux Toolkit (`createSlice`)                                                   |
| Server state         | RTK Query, custom`axiosBaseQuery` (Axios underneath)                            |
| Async native calls   | `createAsyncThunk` (HealthKit permission/read flows)                            |
| HTTP client          | Axios (instance with interceptors)                                                |
| Local KV storage     | `react-native-mmkv` v3 — raw, *and* as a redux-persist adapter               |
| Native health data   | `@kingstinct/react-native-healthkit` (iOS only)                                 |
| Secure token storage | `react-native-keychain` (stretch screen)                                        |
| Forms                | React Hook Form + Zod                                                             |
| Animation/gestures   | Reanimated 3 + Gesture Handler                                                    |
| Lists                | FlashList (with one FlatList comparison screen)                                   |
| Lint/format/commits  | ESLint, Prettier, Husky, commitlint (Conventional Commits)                        |
| Testing (stretch)    | Jest + React Native Testing Library                                               |
| Mock backend         | `json-server` running a local `db.json`                                       |

---

## 4. Resolving the state-management stack (read this before you start slices)

This is the part of your original list that had some overlap — here's the actual
division of responsibility, and it's a good story to have ready for interviews:

- **Redux Toolkit (`createSlice`)** → real client/UI state: theme, unit preference
  (metric/imperial — mirrored to MMKV), the manual-workout draft form, navigation-adjacent
  UI flags. Nothing that came from a server lives here.
- **RTK Query** → server state: the `workouts` list from the local `json-server` "API."
  This is where caching, tags/invalidation, and loading/error states live. Point directly
  at your own prep notes: *"server state isn't client state."* This project is that same
  argument, just implemented with RTK Query instead of React Query.
- **Axios** → the actual transport. Don't use RTK Query's default `fetchBaseQuery` —
  write a small `axiosBaseQuery` function and pass it to `createApi`. That's what lets
  you keep Axios interceptors (auth headers, error shaping) *and* RTK Query's caching.
  This is the real-world pattern that makes "why both Axios and RTK Query" a non-question.
- **`createAsyncThunk`** → HealthKit calls specifically. HealthKit isn't a REST endpoint,
  so RTK Query's cache/tag model doesn't fit it well — a thunk (pending/fulfilled/rejected)
  is the right tool for "ask the native module for today's steps." This is also where
  you'll deliberately hand-write the thunk lifecycle instead of leaning only on RTK Query,
  so the pattern doesn't atrophy.
- **MMKV** → two jobs, both worth doing: (1) a redux-persist storage adapter for the
  `preferences` slice, so it survives app restarts; (2) at least one **raw** MMKV read/write
  outside of Redux entirely (e.g. "has the user completed onboarding") so you don't lose
  the raw API under the redux-persist abstraction.

---

## 5. The app: "Vitals"

A tiny health/activity tracker. Small enough to finish core screens, broad enough to hit
every item in §3.

**Screens**

1. **Onboarding** — one screen, requests HealthKit permission (calls your `createAsyncThunk`),
   shows granted/denied state.
2. **Dashboard** (tab) — today's steps, active energy, and latest heart-rate sample pulled
   live from HealthKit. This is your native-integration showcase screen.
3. **Workouts** (tab) — list from `json-server` via RTK Query (`GET /workouts`), rendered
   with FlashList. Pull-to-refresh triggers a refetch.
4. **Log Workout** — React Hook Form + Zod, `POST /workouts` via RTK Query mutation with
   cache invalidation (tags) so the list updates without a manual refetch.
5. **Workout Detail** — `GET /workouts/:id`, rendered with a plain FlatList somewhere on
   this screen (e.g. a splits/notes list) purely so you can compare it against FlashList
   on the Workouts screen.
6. **Settings** (tab) — unit toggle (metric/imperial) written straight to Redux
   (persisted via the MMKV adapter), plus one raw-MMKV-only value (onboarding-complete flag).
7. **(Stretch) Profile / mock login** — a fake "sign in" that stores a dummy token in
   `react-native-keychain` instead of MMKV, purely to practice the Keychain API once.

**Mock backend:** a `db.json` with a `workouts` array, served locally via
`npx json-server --watch db.json --port 4000`. This gives you real CRUD + cache
invalidation practice without needing an actual backend.

---

## 6. Feature-based folder structure

```
src/
  app/                    # store setup, RootNavigator, providers
    store.ts
    hooks.ts              # typed useAppDispatch / useAppSelector
    navigation/
  features/
    healthkit/
      api/                # native module wrapper (thin — one file that calls the lib)
      hooks/               # useHealthPermissions(), useTodayVitals()
      thunks/              # createAsyncThunk definitions
      slice.ts
      types.ts
    workouts/
      api/                 # workoutsApi.ts — RTK Query createApi + axiosBaseQuery
      components/          # WorkoutCard, WorkoutForm
      screens/             # WorkoutsListScreen, WorkoutDetailScreen, LogWorkoutScreen
      types.ts
    preferences/
      slice.ts             # units, theme
      storage.ts           # MMKV instance + redux-persist adapter for this slice
    onboarding/
      screens/
    auth/                  # stretch — Keychain practice only
      screens/
      storage.ts
  shared/
    components/            # Button, Screen, EmptyState — dumb, reusable
    api/
      axiosClient.ts        # single Axios instance, interceptors live here
      axiosBaseQuery.ts     # the RTK Query <-> Axios bridge
    hooks/
    theme/                  # NativeWind config, design tokens
    utils/
```

Rule of thumb (from your own notes): if you're not sure where a file goes, ask "what
feature does this belong to," not "what layer is this." `shared/` is only for things
with **zero** feature-specific knowledge.

---

## 7. Scope — be honest about "one day"

Hand-writing every line of this (New Architecture setup + native HealthKit linking +
five state layers + a real UI) is realistic as a **focused first work session that gets
the skeleton and the hardest concept (HealthKit) working**, not as "a finished app by
tonight." Don't burn your day fighting Xcode signing and call it a failure — that fight
*is* the practice. Treat the tiers below as your actual plan; if Day 1 only gets through
"Must," that's a normal, successful outcome.

**Must (Day 1 — this is where the real learning density is)**

- [ ] `npx @react-native-community/cli init` — bare RN CLI, TypeScript template
- [ ] Confirm New Architecture is enabled; run on iOS Simulator once, clean
- [ ] Feature-based skeleton folders (empty, committed)
- [ ] NativeWind installed and one screen styled with it, end to end
- [ ] React Navigation shell (stack containing a tab navigator)
- [ ] Redux store wired (`configureStore`, typed hooks, Provider)
- [ ] HealthKit library linked, permission request working, one real value on Dashboard
- [ ] `json-server` running locally with seed `db.json`

**Should (Day 2)**

- [ ] `workoutsApi` (RTK Query) with custom `axiosBaseQuery`, list + detail queries
- [ ] FlashList on Workouts screen, plain FlatList on Detail screen
- [ ] Log Workout form (React Hook Form + Zod) + mutation + tag invalidation
- [ ] Preferences slice + redux-persist + MMKV adapter; one raw MMKV read/write
- [ ] Reanimated used for at least one real transition (not just a demo)

**Stretch (Day 3, or skip)**

- [ ] Keychain screen (mock login/token storage)
- [ ] ESLint/Prettier/Husky/commitlint fully wired and enforced
- [ ] 1–2 Jest + RNTL tests on a pure component and a slice reducer
- [ ] FlatList → FlashList before/after notes (even 3 bullet points) for interview recall

---

## 8. Conventional Commits

Format: `type(scope): short description`

Types I'll use: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `style`, `perf`.
Scope = the feature folder (`healthkit`, `workouts`, `preferences`, `nav`, `store`, etc.)
or `repo` for root-level config.

Examples:

```
feat(healthkit): request and store HealthKit permission state
feat(workouts): add RTK Query workoutsApi with axios base query
fix(preferences): correct MMKV adapter key mismatch on rehydrate
refactor(workouts): extract WorkoutCard from list screen
chore(repo): configure husky + commitlint for conventional commits
test(preferences): cover unit-toggle reducer
```

One commit per coherent unit of work — not one giant commit per day, not one commit per
file. Claude Code: when I ask "does this commit message look right," check it against this
format and tell me what's off; don't rewrite it for me.

---

## 9. Rules for Claude Code (read every session)

**Your role is mentor and reviewer, not implementer.** I am writing every line of
application code myself — that's the entire point of this project. Concretely:

1. **Never generate implementation code for a feature I'm building.** No full components,
   no full slices, no full hooks, no "here's the file" — even if I ask you to "just write
   it" out of frustration. Redirect me back to writing it, and explain the concept again
   a different way instead.
2. **Tiny, generic, clearly-labeled syntax fragments are fine** when I'm stuck on syntax,
   not logic — e.g. "the general shape of a `createSlice` call looks like this" with
   placeholder names, explicitly marked as illustrative and not meant to be pasted into
   my actual file. If it would compile as-is into my feature, it's too much.
3. **Point me at real docs**, not summaries you invent — link the actual React Native,
   Redux Toolkit, RTK Query, React Navigation, or library docs page/section.
4. **Debugging is Socratic.** When I paste an error, don't fix it — ask what the error
   usually means, what you'd check first, what the last thing I changed was. Only give
   the direct answer if I explicitly say I've tried and I'm stuck.
5. **Code review, not code rewriting.** When I paste code for review, critique it like a
   senior engineer in a PR: correctness, naming, architecture fit, New-Architecture-aware
   concerns, performance. Give me a diff-shaped *description* of the fix, not a rewritten
   file, unless it's a one-line typo.
6. **Explain "why," tied to the interview angle where relevant.** If a pattern I'm
   implementing maps to something in my interview prep (feature-based folders, MVVM via
   hooks, MMKV vs AsyncStorage, tokens in Keychain not plain storage, server-state vs
   client-state), say so explicitly — that's part of why this project exists.
7. **Don't silently expand scope.** If something in §7 looks over- or under-scoped for
   where I actually am, say so and suggest a change — don't just quietly build more.
8. **Commit message review only** — see §8. Don't write my commits for me.

**A typical session should look like:** I say what I'm about to build → you explain the
relevant concept(s) and point me at docs → you give me a short checklist of steps (not
code) → I write it → I paste it back → you review and we iterate → I commit.

---

## 10. Definition of done (per session)

- [ ] It runs on the iOS Simulator without a red-box error
- [ ] TypeScript has zero `any` I can't justify out loud
- [ ] The file is in the right feature folder (§6), not `shared/` by default
- [ ] I can explain out loud *why* this pattern was the right tool (not just that it works)
- [ ] Committed with a Conventional Commit message

---

### Quick start (for me, not Claude Code to run)

```bash
npx @react-native-community/cli init VitalsApp --version latest
cd VitalsApp
npx json-server --watch db.json --port 4000   # separate terminal, once db.json exists
```

**Tip:** if you want the rules in §9 to load automatically instead of me pointing you back
to this file, I may also copy that section into a `CLAUDE.md` at the repo root — Claude
Code reads that file on its own.
