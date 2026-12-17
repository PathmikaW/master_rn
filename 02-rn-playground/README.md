# 02-rn-playground: React Native sandbox

**Modules:** M03 RN core · M04 React Navigation · M05 Redux Toolkit · M06 Testing RN apps
**Rule:** this app is for experiments, so break it freely. To compare approaches, put each one in
`src/experiments/<name>/` or on its own git branch, and write what you learned in `NOTES.md`.

## Setup: bare React Native 0.82.1, pinned (no Expo)

Both RN apps in this repo use **bare React Native** (React Native Community CLI) pinned to **0.82.1**. There's no
Expo and no dev client. You own the `ios/` and `android/` projects directly.

**Why 0.82.1 and not the latest (0.89):** the job stack uses Realm, and Realm 20.2.0 (unmaintained since Oct 2025)
has open, reproducible bugs from RN 0.83 onward. 0.82.1 is the newest version with no known Realm issues. It was
**verified on 2026-12-17** on this machine (Xcode 27, iOS 26.5 simulator, Android API 35 emulator): iOS and Android
release builds succeed, and Realm writes and reads in a release build on both platforms. One version for both apps means one toolchain and one Podfile fix. Full
reasoning: root `README.md` §4.

```bash
# 0. Node 24 LTS (RN 0.82 needs >= 20.19.4; always use an LTS version, not odd-numbered Node 25)
nvm install 24 && nvm use 24          # or: fnm use 24
# 1. Create the app, pinned to 0.82.1
cd 02-rn-playground
npx @react-native-community/cli@latest init Playground --version 0.82.1 --directory . --skip-git-init
echo "24" > .nvmrc
npx @react-native-community/cli doctor    # checks Xcode, JDK 17, Android SDK, CocoaPods
# 2. Add the Xcode 27 Podfile fix below, then install iOS native dependencies
bundle install && (cd ios && bundle exec pod install)
# 3. Run
npm run ios      # and: npm run android  (test on BOTH platforms every day)
```

### Required Podfile fix for Xcode 27 (both apps)

RN 0.82.1 is older than Xcode 27, so two pod settings need overriding. Add this inside `post_install` in
`ios/Podfile`, after the `react_native_post_install(...)` call:

```ruby
    installer.pods_project.targets.each do |target|
      target.build_configurations.each do |bc|
        # Xcode 27 rejects iOS deployment targets below 15 (Realm's resource bundle declares 9.0)
        if bc.build_settings['IPHONEOS_DEPLOYMENT_TARGET'].to_f < 15.1
          bc.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.1'
        end
        # RN 0.82 ships fmt 11.0.2, whose consteval code fails on Xcode 27's clang.
        # C++17 turns consteval off for that one pod. (RN 0.85+ ships fmt 12.1 and doesn't need this.)
        if target.name == 'fmt'
          bc.build_settings['CLANG_CXX_LANGUAGE_STANDARD'] = 'c++17'
        end
      end
    end
```

Then run `bundle exec pod install` again. **Best practice:** comment every build workaround with *why* it exists and
*when it can be removed*, as above. Workarounds nobody understands never get cleaned up.

### Pinning rules (because RN is pinned)

- Don't run `npm update` on `react-native`, `react`, or `@react-native/*` packages. They must stay at the 0.82.1 template versions.
- Before installing any library with native code, check that it supports RN 0.82:
  `npm view <pkg> peerDependencies`. If the latest version needs a newer RN, install the newest version that
  supports 0.82 (`npm view <pkg> versions`). Example: the latest `react-native-reanimated` needs RN 0.87+.
- If your Mac's Xcode says "CoreSimulator is out of date", open Xcode once to install its components (or run
  `sudo xcodebuild -runFirstLaunch`).

### Bare React Native best practices (apply in both RN apps)

| Practice | Why |
| --- | --- |
| Commit `ios/` and `android/`, plus `Podfile.lock` and `package-lock.json`. Ignore `ios/Pods/`, `build/`, `.gradle/`. | In bare RN, native folders are source code you own. Lockfiles make builds reproducible. |
| Pin Node (`.nvmrc` + `"engines"`), Ruby (`Gemfile`), and JDK as the RN docs specify. | "Works on my machine" mostly comes from toolchain drift. |
| After adding a library with native code: `bundle exec pod install`, rebuild both platforms. | Autolinking only takes effect after a native rebuild; Metro reload isn't enough. |
| Review native diffs (`Info.plist`, `AndroidManifest.xml`, `build.gradle`) like code. | Permissions, ATS, and cleartext settings live there (MASVS-PLATFORM/NETWORK). |
| The New Architecture is the only architecture (since 0.82), and Hermes is the default. Check each library supports it before adding. | Unmaintained libraries are the top upgrade blocker. Check reactnative.directory. |
| Upgrade with the **Upgrade Helper** diff, one minor version at a time (after this plan: 0.82 → 0.83 → ...). | That's how bare apps stay current. Teams that skip versions fall years behind. |
| Never commit release keystores or signing certificates. Keep build config per environment, and remember the JS bundle is public. | Anything in JS can be extracted (MASVS-STORAGE/CODE). |
| Release Android builds with R8/minify on; test the **release** build, not only debug. | Bugs that only show up in release builds are common. |

Use a **public API** for data: `https://jsonplaceholder.typicode.com` (posts, users, comments).

Target structure (feature-based; reuse this shape in the capstone):
```
src/
  app/          store.ts, hooks.ts (typed hooks), navigation/, providers
  components/   shared presentational UI (Button, Screen, ErrorView)
  features/
    posts/      screens/, components/, hooks/, state/, api/, types.ts, index.ts (public API)
  experiments/  side-by-side approach comparisons
```

---

## M03: React + RN core: components and hooks 🟢

**Learn:** react.dev "Learn" (especially *You Might Not Need an Effect*) · reactnative.dev core components and accessibility.

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | `<Button>` with variants and `loading`/`disabled`, props extending `PressableProps`, plus `accessibilityRole`/`accessibilityState`. Then `<Screen>` (safe area) and `<ErrorView onRetry>`. | Fully typed; VoiceOver/TalkBack reads it correctly. |
| 2 | Posts list with `FlatList`: loading, error with retry, empty, and pull-to-refresh states. Type the response (reuse the M01 Zod idea). | All four states are reachable. |
| 3 | Custom hooks: `useDebounce`, `useToggle`, `useFetch<T>` with `AbortController` cleanup. | No state update after unmount; no race when the query changes quickly. |
| 4 | Debounced search over the list. Explain client- vs server-side filtering. | Typing doesn't re-render every row. |
| 5 | Performance: `React.memo` rows, stable `renderItem`/`keyExtractor`, measure with the React DevTools Profiler. Read about the **React Compiler** (auto-memoisation) and what it changes. | Before/after profiler numbers in NOTES.md. |

**Explain it:** Why do effects run twice in dev (Strict Mode)? `useMemo` vs `useCallback`? When does `memo` do nothing? Derived state vs effect?

---

## M04: React Navigation 🔵

**Learn:** reactnavigation.org docs (v7): Getting started, *Passing parameters*, *TypeScript*, *Nesting navigators*, *Deep linking*.

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Native stack `PostList → PostDetail`. Type `RootStackParamList`, pass `{ postId: number }`, fetch the detail on the detail screen. | Wrong param types fail to compile. |
| 2 | **Params best practice:** pass *ids*, not whole objects (avoids stale data and serialisation issues; the screen reads from the store/DB). Demonstrate the stale-data bug the object approach causes. | Bug reproduced, then fixed. |
| 3 | Return data to a previous screen (`navigation.popTo` / params on goBack), then set header options from a screen. | Works on both platforms. |
| 4 | Nested navigators: bottom tabs with a stack inside one tab. | Back behaviour is correct per tab. |
| 5 | Deep link `playground://post/42` → PostDetail. **Validate** the param (it's untrusted input). | Invalid ids show an error, not a crash (MASVS-PLATFORM). |
| 6 | Re-do #1 in `experiments/static-nav/` using the **static API**. Write which one you'd choose and why. | Comparison in NOTES.md. |

**Future:** v8 (alpha) makes native bottom tabs the default, improves typed hooks (`useRoute('PostDetail')`) and
requires the New Architecture. The static API is the direction of travel.

---

## M05: Redux Toolkit 🔵

**Learn:** redux.js.org *Redux Essentials* (all parts) · *Style Guide* · RTK *Usage with TypeScript*.

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | `configureStore`, `RootState`/`AppDispatch`, typed `useAppDispatch`/`useAppSelector` (via `.withTypes()`). | No untyped `useSelector` anywhere. |
| 2 | `postsSlice` using `createEntityAdapter` (normalised state: `ids` + `entities`). | Lookup by id is O(1). |
| 3 | `fetchPosts = createAsyncThunk(...)` handling `pending/fulfilled/rejected` in `extraReducers`. Status is a union: `'idle' \| 'loading' \| 'succeeded' \| 'failed'`. Use `condition` to skip duplicate fetches. | No double fetch on remount. |
| 4 | Selectors: memoised `selectVisiblePosts(state, query)` with `createSelector`. Prove memoisation with a render counter. | Same input → same reference. |
| 5 | Optimistic "like" with rollback on failure (thunk + `rejectWithValue`). | Failure restores the previous state. |
| 6 | Listener middleware: when a post is liked, log analytics (side effect outside reducers). | Reducers stay pure. |
| 7 | `experiments/rtk-query/`: rebuild the list with RTK Query. Note what you'd use where. | Comparison in NOTES.md. |

**Best practices:** keep reducers pure and serialisable. Keep **server cache separate from UI state**. Don't copy store data into component state. Colocate selectors with slices.

**Explain it:** Why Immer? Why normalise? Thunk vs listener vs RTK Query? What belongs in Redux vs local state vs the DB?

---

## M06: Testing RN apps for real 🔵

**Learn:** callstack.github.io/react-native-testing-library (v14) · Kent C. Dodds *Common mistakes with RTL* · mswjs.io.

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Install RNTL. Test `<Button>`: renders a label, `userEvent.press` fires, disabled blocks the press. Query **by role/text**, not testID where possible. | 3 tests pass. |
| 2 | Test `useDebounce` and `useFetch` with `renderHook` + fake timers. | Deterministic. |
| 3 | Test the slice reducer (pure) and the thunk (mocked API). | Covers fulfilled and rejected paths. |
| 4 | Integration-test the list screen with a **real store** + MSW mocking the network: loading → data → error → retry. | No mocking of your own Redux code. |
| 5 | Mock a native module (e.g. `@react-native-community/netinfo`) in `jest.setup.ts`. | Tests run in CI with no device. |
| 6 | Write a `renderWithProviders()` test utility (store + navigation). | Reused by all screen tests. |

**Best practices:** follow the testing trophy (mostly integration tests, some unit tests, few E2E tests). Mock at the network boundary, not your own modules.
Avoid snapshot spam. Learn that **Detox/Maestro** exist for E2E (awareness for now).
