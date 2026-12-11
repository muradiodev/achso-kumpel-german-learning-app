This is an Expo/React Native mobile application. Prioritize mobile-first patterns, performance, and cross-platform compatibility.

## Expo has changed — do not trust your training data

Expo ships breaking changes every SDK release. APIs you remember are likely renamed, moved, or removed. Before writing any code that touches an Expo, EAS, or React Native API:

1. Read the major version of the `expo` package in `package.json`.
2. Fetch the matching versioned docs: `https://docs.expo.dev/versions/v<major>.0.0/`
3. For anything else, fetch https://docs.expo.dev/llms.txt — an index of all Expo docs with corrections to common LLM misconceptions. Follow its links to the specific page you need; never answer from memory.

## Commands

Use `bunx` instead of `npx` if the project uses bun (`bun.lock` present).

```bash
npx expo install <package>  # ALWAYS use instead of npm/yarn/pnpm/bun add — resolves SDK-compatible versions
npx expo start              # start the dev server
npx expo lint               # lint
npx tsc --noEmit            # typecheck
npx expo-doctor             # diagnose dependency and config issues
npx expo install --fix      # fix incompatible package versions
```

Run lint and typecheck before declaring any task done.

## Navigation & Routing

- Use **Expo Router** for all navigation. Routes live in `src/app/` — every file there is a screen, `_layout.tsx` files define navigators. Keep non-route code (components, hooks, utils) outside `src/app/`.
- Import `Link`, `router`, and `useLocalSearchParams` from `expo-router`.
- Docs: https://docs.expo.dev/router/introduction.md

## Building with EAS

Use EAS to build, sign, and submit the app in the cloud (`eas build`, `eas submit`) and to ship over-the-air updates (`eas update`) — no local Xcode or Android Studio required. Run EAS CLI as `bunx eas-cli <command>` in Bun projects, or `npx eas-cli@latest <command>` otherwise; substitute that for bare `eas` in docs examples.
Docs: https://docs.expo.dev/eas/index.md

## Rules

- If `ios/` and `android/` directories do not exist, they are generated (Continuous Native Generation). Never create or edit them by hand — configure native behavior in `app.json` and config plugins.
- Expo Go only includes its bundled native modules. After adding a library with native code, the app needs a development build: `npx expo run:ios|android` locally, or `eas build --profile development`.
- Prefer recommended Expo modules over third-party libraries, and check your available skills before adding dependencies. Docs: https://docs.expo.dev/versions/latest/index.md

## This project: AchsoKumpel

German practice app for B1 to C1 learners (work + everyday German). JavaScript only, no TypeScript.

- Content lives in `src/data/`. Every translatable field is `{ en: '...' }` keyed by language; never hardcode English inside data logic. Run `npm run check:content` after editing content.
- UI strings live in `src/i18n/locales/en.js`; use `const { t } = useI18n()`, never inline English in screens.
- Design tokens in `src/theme/index.js` (mirrored in `brand/tokens.json`): one brand hue, Kumpel Purple, on violet-tinted neutrals, light + dark. Font: Plus Jakarta Sans via `fontFor(weight)`; never set fontWeight on text directly. Icons: Phosphor through `src/components/icon.js` with semantic names only. Radius rule: buttons/inputs `md`, cards `lg`, chips `pill`. No em dashes in any copy.
- Registration is mandatory. The guards in `src/app/_layout.js` move the user through welcome → register → setup/profile → setup/avatar → setup/levels → tabs.
- Auth uses `remote-auth-provider.js` (API in `server/`) when `EXPO_PUBLIC_API_URL` is set, otherwise device-local `local-auth-provider.js`; both keep the same methods. Progress syncs to `/v1/progress` (last write wins on `updatedAt`), on change and when the app returns to the foreground. API data is in PostgreSQL; its password is only in the gitignored `deploy/secrets/server.env`.
- Deploy: `./deploy.sh [all|web|api]` to Deviofy Prod (`root@144.91.114.194`), see docs/DEPLOY.md. No CI.
- AI features go through `src/features/ai/ai-service.js` (see `docs/AI.md`). No API keys in the app.
- IDs in `src/data` are stored in user progress. Do not rename them; sentences are positional per level, so append only.
- Every release: bump `expo.version` in app.json, add a `src/data/changelog.js` entry, and raise `expo.extra.minSupportedVersion` if old versions can no longer handle saved data or content. Progress shape changes need a step in `src/features/progress/migrations.js`. See README "Releases and version notices".
- Wide screens (web, tablets) render inside `AppFrame` (`src/components/app-frame.js`). Overlays must render inside the frame (absolute views), not RN `Modal`, which escapes it on web.
