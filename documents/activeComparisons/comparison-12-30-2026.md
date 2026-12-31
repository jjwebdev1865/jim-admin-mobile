# Comparison: personal-fitness-app vs jims-financial-app

Compared: 30/12/2026 - 07:05 pm
Scope: File structure

## Summary
Both apps use the same core layout: `App.tsx` + `index.ts` entry, and the same `src/` folders (`components`, `constants`, `data`, `hooks`, `i18n`, `pages`, `store/slices`, `theme`, `types`, `utils`). The biggest gaps are around tooling and documentation. personal-fitness-app has tests next to every file (101 test files), Jest/Babel/EAS config, CI, per-page `EXPLANATION.md` files, and a full `.claude/` setup. jims-financial-app has none of these. A few files that do the same job sit in different places (feature specs, chat menu data, Android icons).

## Root Files
| File | personal-fitness-app | jims-financial-app |
| --- | --- | --- |
| .gitignore | ✅ | ✅ |
| App.tsx | ✅ | ✅ |
| index.ts | ✅ | ✅ |
| app.json | ✅ | ✅ |
| package.json | ✅ | ✅ |
| package-lock.json | ✅ | ✅ |
| tsconfig.json | ✅ | ✅ |
| eslint.config.js | ✅ | ✅ |
| CLAUDE.md | ✅ | ✅ |
| AGENTS.md | ❌ | ✅ |
| LICENSE | ❌ | ✅ |
| README.md | ✅ | ❌ |
| GOOGLE_PLAY_DEPLOY.md | ✅ | ❌ |
| babel.config.js | ✅ | ❌ |
| eas.json | ✅ | ❌ |
| jest.config.js | ✅ | ❌ |
| jest.setup.js | ✅ | ❌ |

## Entry Point and Routing
- personal-fitness-app: `index.ts` registers `App.tsx`. Screens live in `src/pages/<Feature>/<Feature>Screen.tsx`. No Expo Router `app/` folder.
- jims-financial-app: same, with `index.ts` registering `App.tsx` and screens in `src/pages/<Feature>/<Feature>Screen.tsx`. No Expo Router `app/` folder.

The two apps match here.

## Source Folders
| Folder | personal-fitness-app | jims-financial-app |
| --- | --- | --- |
| src/components/ | ✅ | ✅ |
| src/components/common/ | ✅ | ✅ |
| src/components/Chat/ | ✅ | ✅ |
| src/components/Drawer/ | ✅ | ✅ |
| src/components/Home/ | ✅ | ✅ |
| src/components/Settings/ | ✅ | ✅ |
| src/components/Panels/ | ✅ | ❌ |
| src/constants/ | ✅ | ✅ |
| src/data/ | ✅ | ✅ |
| src/features/ | ❌ | ✅ |
| src/hooks/ | ✅ | ✅ |
| src/i18n/ (+ locales/en.ts, i18next.d.ts) | ✅ | ✅ |
| src/pages/ | ✅ | ✅ |
| src/store/ + src/store/slices/ | ✅ | ✅ |
| src/theme/ | ✅ | ✅ |
| src/types/ | ✅ | ✅ |
| src/utils/ | ✅ | ✅ |

Feature folders under `components/` and `pages/` (for example `WorkoutHistory/`, `RothIra/`) are specific to each app and are not listed as misalignments.

### Shared files inside shared folders
- `src/components/index.ts`, plus an `index.ts` barrel in every component folder (both apps).
- `src/components/Chat/`: the same four components in both (`ChatHeaderButton`, `ChatMessage`, `ChatOption`, `ChatTypingIndicator`).
- `src/components/common/`: `AppButtonIcon`, `BackHeader`, `ConfirmModal`, `Header`.
- `src/constants/`: `constants.ts`, `index.ts`.
- `src/hooks/`: `useChatSummaries`, `useReduceMotion`, `useThemeColors`.
- `src/store/slices/`: `chatSlice`, `preferencesSlice`.
- `src/theme/`: `colors.ts`, `index.ts`, `navigationTheme.ts`.
- `src/types/`: `chat.types.ts`, `navigation.types.ts`, `index.ts`.
- `src/utils/`: `errorReporter.ts`.

## Likely the Same Thing in a Different Place
- `docs/features/` (8 files) ↔ `src/features/mvp/` (7 files): numbered feature specs (`01_...md`, `02_...md`).
- `src/data/chatMenu.ts` ↔ `src/constants/chatMenu.ts`: the chat bot's menu definition.
- `src/store/progressStore.ts` ↔ `src/store/financeStore.ts`: the root store that combines the slices. Each name fits its app, but the file has a different name in each.
- `src/utils/chatSummaries.ts` ↔ `src/utils/chatUtils.ts`: chat helper functions used by the `useChatSummaries` hook.
- `assets/adaptive-icon.png` ↔ `assets/android-icon-background.png`, `android-icon-foreground.png`, `android-icon-monochrome.png`: the Android adaptive icon. The fitness app uses a single image; the financial app uses the newer split layout from the Expo template.
- `src/components/ErrorBoundary.tsx` ↔ `src/components/InactivityLogout.tsx`: both are app-wide wrapper components at the root of `src/components/`. They do different jobs, but they follow the same placement pattern.

## Only in personal-fitness-app
- `README.md`
- `GOOGLE_PLAY_DEPLOY.md`
- `babel.config.js`, `jest.config.js`, `jest.setup.js`
- `eas.json`
- `__mocks__/@expo/vector-icons.js`
- `.github/workflows/ci.yml`
- `.claude/agents/` (1 file), `.claude/commands/` (8 files), `.claude/rules/` (9 files), `.claude/skills/` (5 files)
- `src/pages/<Feature>/EXPLANATION.md` (one per page, 12 files)
- `src/components/Panels/` (shared panel components, 5 files + tests)
- `src/components/common/`: `AppButton`, `ModalWrapper`, `ThemedDatePicker`
- `src/store/repProgress.ts`
- `src/theme/navigationTheme.test.ts`
- `assets/JimFit.png`, `assets/JimFit-550.png`, `assets/feature-graphic.html` (Play Store listing assets)

## Only in jims-financial-app
- `AGENTS.md`
- `LICENSE`
- `.claude/settings.json`
- `src/components/common/`: `AccountSharePanel`, `FooterButton`, `PlaceholderPanel`, `ScreenLayout`, `SegmentedTabs`, `ZeroBalancePanel`
- `src/theme/palettes.ts`

## Tests
- personal-fitness-app: 101 test files, each next to the file it tests and named `<File>.test.tsx` / `<file>.test.ts`. They cover components, pages, hooks, slices, theme, and utils. Page tests are named `<Feature>.test.tsx`, not `<Feature>Screen.test.tsx`. Jest is configured with `jest.config.js`, `jest.setup.js`, and `__mocks__/`, and runs in CI (`.github/workflows/ci.yml`).
- jims-financial-app: no tests, no Jest config, and no CI.

## Suggested Alignment

### Update jims-financial-app
- **Tests and test tooling:** add `jest.config.js`, `jest.setup.js`, `babel.config.js`, and `__mocks__/`, and put `<File>.test.tsx` next to each file like the fitness app does. This is the largest gap, and the fitness app's layout is proven.
- **CI:** add `.github/workflows/ci.yml` to match the fitness app, so lint and tests run on every push.
- **Page docs:** add an `EXPLANATION.md` to each `src/pages/<Feature>/` folder, matching the fitness app's convention.
- **Feature specs:** move `src/features/mvp/` to `docs/features/` (or `docs/features/mvp/`). Specs are documentation, not source, and should not sit inside `src/`.
- **README.md:** add one to match the fitness app.
- **`eas.json`:** add it when the app is ready for builds and store releases, using the fitness app's file as the template.
- **`.claude/`:** consider bringing over the fitness app's `rules/` and `commands/`. Several of them (code style, theme colors, project structure, no inline styles) apply to both apps.

### Update personal-fitness-app
- **AGENTS.md and LICENSE:** add both to match the financial app.
- **Chat menu location:** move `src/data/chatMenu.ts` to `src/constants/chatMenu.ts`. A fixed menu definition is a constant, not data, which matches the financial app's choice.
- **Android icons:** switch `assets/adaptive-icon.png` to the split `android-icon-background/foreground/monochrome.png` layout. It is the current Expo template layout and supports Android themed (monochrome) icons.
- **`.claude/settings.json`:** add it if you want the same Claude permissions setup as the financial app.

### Align in both
- **Chat helpers:** pick one name for the chat helper file (`chatUtils.ts` matches the `<topic>Utils.ts` pattern both apps mostly use) and use it in both.
- **Shared common components:** generic layout pieces that exist in only one app (`ScreenLayout`, `SegmentedTabs`, `FooterButton`, `ModalWrapper`, `AppButton`, `ThemedDatePicker`) are candidates for both apps' `src/components/common/`. Only add them where an app needs them; this is a note on where they should live, not a request to copy them.
