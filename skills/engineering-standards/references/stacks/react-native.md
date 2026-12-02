# Stack add-on: React Native, Expo, and TypeScript

Apply on top of [criteria.md](../criteria.md) when the project profile lists `react-native`.

## Language and tooling

- TypeScript in strict mode. No `any`, unsafe `as` casts, unchecked `!` assertions, or `@ts-ignore`/`@ts-expect-error` without a justified, disclosed boundary reason.
- TSDoc `/** ... */` is the documentation-comment format for C04.
- One package manager with a committed lockfile; reproducible `lint`, `typecheck`, and `test` scripts.
- A minimal test stack compatible with the installed Expo/React Native version (for example Jest or another supported runner, React Native Testing Library, and Maestro for critical E2E flows when justified).
- Enable ESLint `no-magic-numbers` (or the TypeScript variant) proportionately for C13.

## React rules (C10)

- Follow the rules of hooks, immutable state updates, stable list keys, and correct effect dependencies and cleanup.
- Derive values during render; use effects only for synchronising with external systems.
- Keep rendering pure: no network requests or state mutations during render. No blanket memoisation.
- Functional components only. Extract a custom hook for cohesive reusable or complex UI behaviour, not as a dumping ground (C03).

## Platform rules (C10)

- Use platform-appropriate navigation, `SafeAreaView`/safe-area insets, keyboard avoidance, accessibility roles/labels/states, focus behaviour, Dynamic Type/font scaling, and minimum touch targets.
- Use virtualised lists (`FlatList`, `SectionList`, or a measured alternative) and suitable image handling for catalogue-sized data.
- Prefer Expo-compatible packages and supported cross-platform APIs. Use `.ios.tsx`/`.android.tsx` or `Platform` branches only when behaviour genuinely differs.
- Verify native module compatibility with the Expo workflow in use; do not assume a native package works in Expo Go.
- Check shared UI and runtime changes on both iOS and Android. An iOS pass does not establish Android correctness.
- Keep server state (for example TanStack Query), local UI state, persisted preferences, and domain rules distinct; introduce a state library (for example Zustand) only when the need is demonstrated.

## Structure

Feature-oriented layout; grow layers only when they hold real responsibilities. Illustrative:

```text
src/
  app/          # router entry points (thin)
  features/<feature>/
  shared/       # proven reusable UI and infrastructure
  test/         # shared setup and fixtures, if needed
```

Keep routes thin; features own behaviour. Use public feature entry points when they enforce boundaries; avoid indiscriminate barrel files that cause cycles.

## Security (C11)

- Environment variables embedded in the app bundle (`EXPO_PUBLIC_*`) are public. Never put privileged keys there.
- Store tokens with secure storage (for example `expo-secure-store`), not `AsyncStorage`.
