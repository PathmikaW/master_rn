# master_rn — React Native Live Coding Practice

Prep repo for a React Native senior/lead interview. The live coding round is **max 1 hour**,
so tasks are small and focused — each one checks a specific piece of RN knowledge, not a
whole app.

The app lives in [`VitalsApp/`](VitalsApp/) — a fresh RN CLI project (RN 0.87, React 19,
TypeScript), currently just a "Hello, World!" screen.

Current state: no Redux, no navigation, bare `react-test-renderer` (no RNTL yet).

---

## How to use this

1. Do **Task 0** first — it scaffolds the feature-based structure everything else plugs into.
2. Then work through Part 1 (high probability). Do a full pass, then a second pass for depth.
3. While coding, say the mapped JD point out loud — the interview scores communication too.

**If you only have time for four:** Task 1, 4, 5, 7.

**Suggested order**
- Pass 1 (muscle memory): `0 → 1 → 2 → 3 → 6 → 4 → 5 → 7 → 8`
- Pass 2 (depth): `9 → 10 → 11 → 12 → 13 → 14 → 15`, then skim Part 3 as talking points.

---

## Part 0 — Foundation

### Task 0: Feature-based architecture skeleton (~20 min)

Set up the folder structure everything else plugs into. This is what "feature based mobile
architectures" means in the JD.

```
src/
  app/                # store, navigation root, providers
    store.ts
    hooks.ts          # typed useAppDispatch / useAppSelector
  components/          # shared dumb UI (Button, Card, Screen, Input)
  hooks/              # shared hooks (useDebounce, useToggle)
  services/
    api/
      client.ts       # axios instance + interceptors
    storage/          # secure storage wrapper
  theme/              # colors, spacing, typography
  utils/
  features/
    <feature>/
      components/      # feature-only components
      screens/
      hooks/
      state/          # slice + thunks + selectors
      services/        # feature API calls
      types.ts
      index.ts         # public API (barrel) — only export what other features may use
```

**Talking points:** separation of concerns, feature isolation, barrel files as public API
boundaries, shared vs feature-local decision ("what feature does this belong to", not
"what layer").

---

## Part 1 — High probability (drill all of these)

### Task 1: FlatList screen with API fetch + loading/error/empty states
Fetch a list (`jsonplaceholder` users/posts), render in `FlatList`. Handle: spinner while
loading, error view with retry, empty state, pull-to-refresh. Type the response.
→ JD: REST integration, functional components, hooks, reusable components.

### Task 2: Custom hooks
Write from memory: `useDebounce<T>`, `useToggle`, `usePrevious`, `useFetch<T>` (with
cleanup / cancellation via `AbortController` or an `isMounted` guard).
→ JD: React hooks, reusable hooks.

### Task 3: Debounced search / filter over the list
Add a `TextInput` that filters Task 1's list, debounced 300ms with `useDebounce`. Discuss
client-side vs server-side filtering.
→ JD: hooks, performance.

### Task 4: React Navigation — stack + typed routes + params
Install `@react-navigation/native` + `native-stack`. `List → Detail`, pass a typed `id`
param, fetch detail on the detail screen. Type `RootStackParamList`, `useNavigation`,
`useRoute`.
→ JD: React Navigation, typed routes, stack navigation.

### Task 5: Redux Toolkit slice + async thunk + selector
`createSlice` for a `posts` feature. `createAsyncThunk` to fetch; handle
`pending/fulfilled/rejected` in `extraReducers` with the builder callback. Memoized
selector with `createSelector`. Typed `useAppSelector` / `useAppDispatch`.
→ JD: Redux Toolkit, async workflows, selectors.

### Task 6: Reusable `<Button>` component
Variants (`primary | secondary | ghost`), sizes, `loading`, `disabled`, `leftIcon`, TS
props extending `PressableProps`, `testID`, accessibility props. Then `<Screen>` (SafeArea +
padding) and `<Input>`.
→ JD: reusable components, accessibility, TypeScript.

### Task 7: Write tests
Add `@testing-library/react-native`. Test: (a) `<Button>` renders label + fires `onPress`,
disabled blocks press; (b) a hook via `renderHook`; (c) the list screen shows loading then
data (mock fetch/axios).
→ JD: Jest, RNTL, unit + integration tests.

### Task 8: Performance / fix re-renders
Given a list that re-renders every row on any state change: fix with `React.memo`,
`useCallback` for `renderItem`, `keyExtractor`, `getItemLayout`. Explain `useMemo` vs
`useCallback`, when `memo` does nothing.
→ JD: performance, consistent cross-platform behavior.

---

## Part 2 — Medium probability

### Task 9: Axios client with interceptors
`axios.create` with `baseURL`, request interceptor injecting a bearer token, response
interceptor for 401 → refresh-and-retry, generic retry with exponential backoff for
network errors.
→ JD: Axios, interceptors, auth, retry handling.

### Task 10: Network connectivity handling
`@react-native-community/netinfo`, a `useNetworkStatus` hook, an offline banner, block/queue
requests when offline.
→ JD: network connectivity management.

### Task 11: Offline caching (persist last response)
Cache the list response to `AsyncStorage` (or MMKV), read-through cache on mount, revalidate
in background (stale-while-revalidate). Discuss how Realm improves this (schema, queries,
migrations).
→ JD: caching, offline data handling, Realm concepts.

### Task 12: Form with validation
Login or profile form: controlled inputs, validation (email, required, min length), error
messages, submit disabled until valid, `KeyboardAvoidingView`. Optionally `react-hook-form`.
→ JD: features end-to-end, reusable components.

### Task 13: Theme / dark mode via Context
`ThemeProvider` + `useTheme`, tokens for colors/spacing, respond to `useColorScheme`, toggle
override.
→ JD: reusable architecture, cross-platform consistency.

### Task 14: Nested navigators + tabs + deep linking
Bottom tabs with a stack inside one tab. `linking` config mapping `vitalsapp://post/42` to
Detail. Explain the `screens` config and path params.
→ JD: nested navigators, deep linking.

### Task 15: Secure storage wrapper
`react-native-keychain` (or encrypted storage) wrapper: `saveToken / getToken / clear`.
Discuss secure storage vs AsyncStorage, TLS, certificate pinning conceptually.
→ JD: mobile security, secure storage.

---

## Part 3 — Lower probability, strong signal if asked

- **Task 16: Pagination / infinite scroll** — `onEndReached`, page state, append, dedupe, footer spinner.
- **Task 17: Native module concept** — sketch a TurboModule spec file, explain Codegen, JSI bridge, old vs new arch. Likely a talk item.
- **Task 18: Highcharts in a WebView** — `react-native-webview` with injected data; white-label theming.
- **Task 19: HealthKit / Health Connect** — permissions flow, reading step count, platform differences. Talk item.
- **Task 20: Sentry / analytics wrapper** — swappable `analytics.track()` abstraction; error boundary + Sentry init.

---

## JD coverage map

| JD area | Tasks |
| --- | --- |
| Hooks, functional components, TS | 1, 2, 3, 6, 8 |
| Redux Toolkit (thunks, selectors) | 5 |
| React Navigation (typed, nested, deep linking) | 4, 14 |
| Feature-based architecture | 0, all |
| Axios (interceptors, auth, retry, connectivity) | 9, 10 |
| Realm / offline / caching | 11 |
| Native modules / TurboModules | 17 |
| Jest / RNTL | 7 |
| Firebase / Sentry / analytics | 20 |
| Mobile security (secure storage, TLS, pinning) | 15 |
| HealthKit / Highcharts / WebView / white label | 18, 19 |
