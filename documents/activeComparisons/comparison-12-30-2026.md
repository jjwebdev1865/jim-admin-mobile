# Comparison: personal-fitness-app vs jims-financial-app

Compared: 30/12/2026 - 07:05 pm
Updated: 31/12/2026 - 02:33 pm
Scope: File structure

## Summary
Both apps use the same core layout: an `App.tsx` + `index.ts` entry, and the same `src/` folders (`components`, `constants`, `data`, `hooks`, `i18n`, `pages`, `store/slices`, `theme`, `types`, `utils`). After two alignment plans, jims-financial-app now has the same Jest/Babel config, CI, co-located tests (35 files, including a test for every page), `EXPLANATION.md` files, and the fitness app's nine `.claude/rules/` plus three of its commands. The main differences left are `README.md`/`eas.json`/`__mocks__/`, the fitness app's remaining `.claude/` commands, agent, and skills, tests for feature components and hooks in the financial app, and a few files that do the same job in different places (feature specs, chat menu, chat helpers, Android icons).

## Changes Since the First Comparison

### After plan 1 (31/12/2026 - 10:00 am)
- jims-financial-app added `babel.config.js`, `jest.config.js`, and `jest.setup.js`.
- jims-financial-app added `.github/workflows/ci.yml`.
- jims-financial-app added 3 co-located test files (`FooterButton.test.tsx`, `subscriptionsSlice.test.ts`, `formatUtils.test.ts`).
- jims-financial-app added an `EXPLANATION.md` to each of its 11 `src/pages/<Feature>/` folders.
- jims-financial-app removed `AGENTS.md`. Neither app has one now.
- personal-fitness-app: no structural changes.

### After plan 2 (31/12/2026 - 02:30 pm, PR #6 and PR #7)
- jims-financial-app went from 3 to 35 test files: every `src/components/common/` component, every page (13 page tests), and every file in `src/utils/`.
- jims-financial-app added `test-utils/` at the app root (`navigation.ts`, `store.ts`), the shared test setup used by its tests.
- jims-financial-app added `.claude/rules/` with the fitness app's nine rules (`accessibility`, `code-style`, `keep-explanations-updated`, `no-empty-props`, `no-inline-styles`, `project-structure`, `safe-area-wrapper`, `state-management`, `theme-colors`) plus its own `testing.md`.
- jims-financial-app added `.claude/commands/` with three of the fitness app's commands: `bump`, `stale-code`, and `update-explanations`.
- jims-financial-app added `src/theme/themeHelpers.ts` (shared styling helpers).
- personal-fitness-app: no structural changes.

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
| .github/workflows/ci.yml | ✅ | ✅ |
| babel.config.js | ✅ | ✅ |
| jest.config.js | ✅ | ✅ |
| jest.setup.js | ✅ | ✅ |
| LICENSE | ❌ | ✅ |
| README.md | ✅ | ❌ |
| GOOGLE_PLAY_DEPLOY.md | ✅ | ❌ |
| eas.json | ✅ | ❌ |
| __mocks__/ | ✅ | ❌ |
| test-utils/ | ❌ | ✅ |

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
- `src/pages/<Feature>/EXPLANATION.md`: one per page folder in both apps (12 in fitness, 11 in financial).
- `src/pages/<Feature>/<Feature>.test.tsx`: a page test in every page folder in both apps.
- `.claude/rules/`: the same nine rule files in both apps.
- `.claude/commands/`: `bump.md`, `stale-code.md`, `update-explanations.md`.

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
- `eas.json`
- `__mocks__/@expo/vector-icons.js`
- `.claude/agents/` (1 file: `test-writer.md`), `.claude/skills/` (5 folders)
- `.claude/commands/`: `coverage`, `new-screen`, `pre-commit`, `recommend-upgrades`, `simplify`
- `src/components/Panels/` (shared panel components, 5 files + tests)
- `src/components/common/`: `AppButton`, `ModalWrapper`, `ThemedDatePicker`
- `src/store/repProgress.ts`
- `src/theme/navigationTheme.test.ts`
- `assets/JimFit.png`, `assets/JimFit-550.png`, `assets/feature-graphic.html` (Play Store listing assets)

## Only in jims-financial-app
- `LICENSE`
- `.claude/settings.json`
- `.claude/rules/testing.md`
- `test-utils/` (2 files: `navigation.ts`, `store.ts`)
- `src/components/common/`: `AccountSharePanel`, `FooterButton`, `PlaceholderPanel`, `ScreenLayout`, `SegmentedTabs`, `ZeroBalancePanel`
- `src/theme/palettes.ts`, `src/theme/themeHelpers.ts`

## Tests
- personal-fitness-app: 101 test files, each next to the file it tests and named `<File>.test.tsx` / `<file>.test.ts`. They cover components, pages, hooks, slices, theme, and utils. Page tests are named `<Feature>.test.tsx`, not `<Feature>Screen.test.tsx`. Jest is configured with `jest.config.js`, `jest.setup.js`, and `__mocks__/`, and runs in CI (`.github/workflows/ci.yml`).
- jims-financial-app: 35 test files, each next to the file it tests and named `<File>.test.tsx` / `<file>.test.ts`. Page tests are named `<Feature>.test.tsx` (for example `src/pages/Debts/DebtsAdd.test.tsx`), matching the fitness app. They cover `src/components/common/` (10), pages (13), utils (11), and one slice. Shared test helpers live in `test-utils/` at the app root. Jest is configured with `jest.config.js` and `jest.setup.js` and runs in CI (`.github/workflows/ci.yml`). There is no `__mocks__/` folder.

| Tested area | personal-fitness-app | jims-financial-app |
| --- | --- | --- |
| src/components/ | 52 | 10 (common/ only) |
| src/hooks/ | 6 | 0 |
| src/pages/ | 12 | 13 |
| src/store/ | 8 | 1 |
| src/theme/ | 1 | 0 |
| src/utils/ | 22 | 11 |

Naming and placement match. The remaining gaps are tests for feature component folders, hooks, slices, and theme in the financial app, and where shared test helpers live (`test-utils/` in financial; the fitness app has none).

## Suggested Alignment

### Update jims-financial-app
- **Remaining tests:** add `<File>.test.tsx` for the feature component folders (`Crypto/`, `Debts/`, `RothIra/`, and so on), `src/hooks/`, the other slices, and `src/theme/`, matching the fitness app's spread.
- **`__mocks__/`:** add it only if a test needs to mock a module such as `@expo/vector-icons`. The current tests pass without it.
- **Feature specs:** move `src/features/mvp/` to `docs/features/` (or `docs/features/mvp/`). Specs are documentation, not source code, so they should not sit inside `src/`.
- **README.md:** add one to match the fitness app.
- **`eas.json`:** add it when the app is ready for builds and store releases, using the fitness app's file as the template.
- **`.claude/`:** consider the fitness app's remaining commands (`coverage`, `pre-commit`, and `new-screen` apply most directly), the `test-writer` agent, and the skills.

### Update personal-fitness-app
- **LICENSE:** add one to match the financial app.
- **Chat menu location:** move `src/data/chatMenu.ts` to `src/constants/chatMenu.ts`. A fixed menu definition is a constant, not data, which matches the financial app's choice.
- **Android icons:** switch `assets/adaptive-icon.png` to the split `android-icon-background/foreground/monochrome.png` layout. It is the current Expo template layout and supports Android themed (monochrome) icons.
- **`.claude/settings.json`:** add it if you want the same Claude permissions setup as the financial app.
- **`.claude/rules/testing.md`:** consider adding it so both apps follow the same testing rule.
- **`test-utils/`:** consider adding a root `test-utils/` for the shared test user, store reset, and navigation stand-in, matching the financial app. With 101 test files, the fitness app has the most to gain from one shared setup.

### Align in both
- **Chat helpers:** pick one name for the chat helper file (`chatUtils.ts` matches the `<topic>Utils.ts` pattern both apps mostly use) and use it in both.
- **Shared common components:** generic layout pieces that exist in only one app (`ScreenLayout`, `SegmentedTabs`, `FooterButton`, `ModalWrapper`, `AppButton`, `ThemedDatePicker`) are candidates for both apps' `src/components/common/`. Only add them where an app needs them; this is a note on where they should live, not a request to copy them.
