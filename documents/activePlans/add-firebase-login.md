> **⚠️ Engineer: research required before continuing.**
> This plan adds the following new packages. Research each one and understand how it works before starting the steps below:
> - `firebase`: The Firebase JS SDK. It provides email/password sign-in, password reset emails, and a signed-in session that persists through AsyncStorage. The JS SDK was chosen over `@react-native-firebase/*` because auth is the only service needed, it runs in Expo Go, and it needs no native config or config plugin. Expo supports `firebase@12.0.0` and above only. Read https://docs.expo.dev/guides/using-firebase/ and https://expo.fyi/firebase-js-auth-setup (the `initializeAuth` + `getReactNativePersistence(AsyncStorage)` setup).
>
> Install command (run from the repo root):
> ```bash
> cd apps/jims-financial-app && npx expo install "firebase@^13.5.1"
> ```

# Plan: Add Firebase login to jims-financial-app

## Persona Log
- planner1 wrote the initial plan - 29/12/2026 - 02:56 pm
- architect1 analyzed and architected the plan - 29/12/2026 - 03:08 pm

## Summary
Replace the financial app's mock sign-in with real authentication through Firebase, so users are verified by Firebase when they log in. Users still see the same mock financial data as today, matched to them by email. Settings also gets a one-tap option to switch between the two test users.

## Risks and Assumptions
- Assumption: Firebase email/password sign-in is the only sign-in method. Users sign in with their email. Usernames are no longer accepted.
- Assumption: The two existing test users (Jim Jiracek and John Smith) are recreated as Firebase accounts with the same emails. Their mock data is found by matching the signed-in email.
- Assumption: The app keeps its current behavior around sign-in: the session survives an app restart, sign-out after inactivity still works, and a failed sign-in shows the same error whether the email or the password was wrong.
- Assumption: No Firebase project exists yet. Creating and configuring it is part of this plan.
- Risk: The one-tap test-user switch is available in all builds and does not ask for a password. Firebase still needs credentials to sign someone in, so the test users' credentials (or an equivalent bypass) must ship inside the app. Anyone with the app could then sign in as either test user. This is acceptable only while the app holds mock data, and it must be removed or locked down before real data is added.
- Risk: Firebase configuration values and test credentials must not be committed in a way that exposes secrets. Firebase client config is public by design, but test passwords and any admin keys are not.
- Risk: A signed-in Firebase user whose email matches no mock user has no data to show. The app needs a defined behavior for this case (see Open Questions).
- Risk: Sign-in now needs a network connection. Offline and slow-network behavior must be handled so users are not left on a spinner.
- Risk: Adding Firebase may require native configuration and could affect how the app is built and run (for example, whether Expo Go still works).
- The plain-text demo passwords used by the mock sign-in are removed from the normal sign-in path.

## Open Questions
- What should happen when someone signs in with a valid Firebase account whose email has no mock data: block the sign-in with a message, or let them in with empty screens?
- Should the login screen's existing demo account list stay, be removed, or change to only fill in the email?
- Where should the test-user switch sit in Settings, and should it show which test user is currently signed in?
- Should switching test users clear in-session changes (added subscriptions, debts, Roth IRA edits), the same way signing out does today?
- Who owns the Firebase project (which Google account), and are separate development and production projects needed?
- What wording should the forgot-password flow use, and where should the reset email link send the user?

## Impacted Apps
- jims-financial-app: Its sign-in, saved session, sign-out, login screen, and Settings screen all change, and it gains a Firebase dependency. No shared code or other apps are affected.

## Scope
- In scope:
  - Creating and configuring a Firebase project with email/password sign-in enabled.
  - Creating the two test users in Firebase.
  - Signing in with email and password, checked by Firebase.
  - Keeping the user signed in across app restarts, and restoring the session on launch.
  - Signing out, both manually and after inactivity.
  - Showing clear errors for wrong credentials, no network, and too many attempts.
  - Forgot password: sending a password reset email from the login screen.
  - Matching the signed-in user to their existing mock financial data by email.
  - A Settings option to switch between the two test users in one tap, in all builds.
  - Updating the app's documentation for the new sign-in setup.
- Out of scope:
  - Creating an account or signing up.
  - Social sign-in (Google, Apple, and others).
  - Moving any financial data to Firebase. All balances, subscriptions, debts, and other data stay mocked.
  - Changing how or when the inactivity sign-out happens.
  - Changes to personal-fitness-app or bar-app.

## Tasks
- [ ] 1. A Firebase project exists with email/password sign-in turned on, and the two test users are created in it (depends on: none)
- [ ] 2. The financial app is connected to the Firebase project and still builds and runs on iOS and Android (depends on: 1)
- [ ] 3. Signing in with a test user's email and password is checked by Firebase. Wrong credentials, no network, and too many attempts each show a clear message (depends on: 2)
- [ ] 4. After sign-in, each test user sees the same mock financial data they see today, matched by email (depends on: 3)
- [ ] 5. A signed-in user stays signed in after closing and reopening the app, without seeing the login screen flash first (depends on: 3)
- [ ] 6. Signing out, manually or after inactivity, ends the Firebase session and returns to the login screen with any in-session changes cleared (depends on: 3)
- [ ] 7. A "Forgot password" option on the login screen sends a Firebase password reset email (depends on: 2)
- [ ] 8. Settings shows an option to switch between the two test users, and one tap signs in as the other user and shows their data (depends on: 4, 6)
- [ ] 9. The mock password-based sign-in is removed, and the login screen accepts email only (depends on: 3, 8)
- [ ] 10. The app's documentation explains how to set up Firebase, where the configuration lives, and how the test users and the switch work (depends on: 1, 8)

## Acceptance Criteria
- Signing in with a test user's correct email and password opens Home with that user's data.
- Signing in with a wrong password or unknown email shows the sign-in error and stays on the login screen. The message does not reveal which part was wrong.
- Signing in with no network shows a clear message instead of an endless spinner.
- Typing a username instead of an email does not sign in.
- Closing and reopening the app keeps the user signed in, and the login screen does not flash first.
- Signing out returns to the login screen, and reopening the app does not sign the user back in.
- The inactivity sign-out still works as it does today and still shows its notice.
- "Forgot password" sends a reset email to a test user's address, and the user can sign in with the new password.
- In Settings, one tap switches from Jim Jiracek to John Smith (and back), and the app then shows the other user's data with no password prompt.
- The Firebase console shows sign-in activity for the test users.
- No test password or private Firebase key is committed to the repository.

## Architecture and Implementation

All paths are relative to `apps/jims-financial-app/`. Everything is app-local: no other app uses auth, and nothing goes into shared code.

### Decisions confirmed with the user (29/12/2026)
These answer the plan's Open Questions:
- **Email with no mock data:** block the sign-in. Show a message, then sign out of Firebase.
- **Demo account list:** keep it as it is. Tapping a row still fills in the email and the password.
- **Switching test users:** clears in-session changes the same way sign-out does.
- **Firebase projects:** one project for now.

### Design overview
- **Firebase owns the credential and the session. The app keeps its user directory.** `src/data/users.ts` stays the source of names, emails, and `EMockUserId` values. A Firebase user is mapped to a directory entry by email, and `IUser.id` stays an `EMockUserId` value. Because of this, every per-user hook and data record (`useUserSubscriptions`, `useUserDebts`, `appearance.ts`, and the rest) keeps working with no changes. The Firebase `uid` is not put in `IUser`, because no task needs it.
- **`currentUser` stays the only auth flag.** `App.tsx`, the stack swap, the splash held off `isSessionRestored`, and `InactivityLogout` keep their current design.
- **Test passwords leave the repository.** Passwords move from `src/data/users.ts` into `.env.local`, which is already gitignored by `.env*.local`. They are read through `EXPO_PUBLIC_*` variables. They still ship in the app bundle, because the demo list and the one-tap switch need them (see the risk in the plan). The repository holds only `.env.example`. The old passwords are already in git history, so the Firebase test users must get **new** passwords.
- **Firebase code lives in two modules.** `src/utils/firebase.ts` sets up the SDK. `src/utils/authUtils.ts` stays the only module that talks to the auth backend, as its header comment already plans. The store and screens never import `firebase/*`.

### Task 1: A Firebase project exists with email/password sign-in turned on, and the two test users are created in it

**Architecture Summary**
- Changes: Console setup only. No code changes.
- Location: Firebase console, plus a local `.env.local` that is never committed.
- Patterns reused: None.
- New dependency: none

**Implementation Steps**
1. In the Firebase console, create the project and register a **Web app**. The JS SDK uses the web config. Copy `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, and `appId`. (depends on: none)
2. Under Authentication > Sign-in method, enable **Email/Password**. Leave Email link and every other provider off. Leave **email enumeration protection** on, which is the default. This makes wrong-email and wrong-password failures both return `auth/invalid-credential`, which matches the app's single `SIGN_IN_ERROR_KEY`. (depends on: 1)
3. Under Authentication > Users, add `jim.jiracek2@gmail.com` and `test.user2@gmail.com`. Their emails must match `src/data/users.ts` exactly. Give each a **new** password. Do not reuse `Password1!` or `Password2!`, which are in git history. (depends on: 2)
4. Under Authentication > Templates, review the password reset email's sender name and wording. (depends on: 2)

**Validation**
- Both users appear in the console's Users list, and Email/Password shows as enabled.

### Task 2: The financial app is connected to the Firebase project and still builds and runs on iOS and Android
New dependency: `firebase`

**Architecture Summary**
- Changes: Add the Firebase JS SDK, an env-based config, and a single auth instance with AsyncStorage persistence.
- Location: App-local, in `src/utils/firebase.ts`.
- Patterns reused: `@react-native-async-storage/async-storage`, which is already a dependency. Expo's built-in `EXPO_PUBLIC_*` env inlining, so no new config package is needed.
- New dependency: `firebase@^13.5.1`, installed with `npx expo install` as `AGENTS.md` requires.

**Implementation Steps**
1. Install the package with the command at the top of this plan. (depends on: none)
2. Create `.env.example` (committed) listing `EXPO_PUBLIC_FIREBASE_API_KEY`, `EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN`, `EXPO_PUBLIC_FIREBASE_PROJECT_ID`, `EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET`, `EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`, and `EXPO_PUBLIC_FIREBASE_APP_ID`, plus `EXPO_PUBLIC_TEST_USER_JIM_PASSWORD` and `EXPO_PUBLIC_TEST_USER_2_PASSWORD` for Task 8, all with empty values. Create `.env.local` (gitignored) with the real values. Confirm `git status` does not show `.env.local`. (depends on: 1)
3. Create `src/utils/firebase.ts`. Build the config from `process.env.EXPO_PUBLIC_FIREBASE_*`, written out one at a time because Expo only inlines static references. Call `initializeApp`, then export one `auth` from `initializeAuth(app, { persistence: getReactNativePersistence(AsyncStorage) })`. Use `initializeAuth`, not `getAuth`, because without the persistence option the session does not survive a restart. Guard against a second `initializeApp` on Fast Refresh with `getApps().length`. If any required env value is missing, throw an error that names the variable. A missing `.env.local` should fail loudly at startup, not as a vague `auth/invalid-api-key` at sign-in. (depends on: 2)
4. If TypeScript cannot find `getReactNativePersistence` (it is exported from the React Native build of `firebase/auth`), add the type declaration recommended by the SDK version installed. Check the Firebase release notes; do not guess. (depends on: 3)
5. Add `"auth"` to `TErrorCategory` in `src/utils/errorReporter.ts`, for Firebase failures that are not the user's fault. (depends on: none)

**Validation**
- `npx tsc --noEmit` and `npx expo lint` pass.
- `npx expo start` opens in Expo Go on iOS and Android with no red screen. Temporarily removing one env value shows the named error.
- `npx expo-doctor` reports no incompatible versions.

### Task 3: Signing in with a test user's email and password is checked by Firebase. Wrong credentials, no network, and too many attempts each show a clear message

**Architecture Summary**
- Changes: `authenticate` becomes asynchronous and calls `signInWithEmailAndPassword`, then maps the result to an `IUser` by email. Firebase error codes become a small set of translation keys. `authSlice.signIn` drops the fake delay and stores the new error keys.
- Location: App-local, in `src/utils/authUtils.ts` and `src/store/slices/authSlice.ts`.
- Patterns reused: Constants that hold a translation key (`SIGN_IN_ERROR_KEY`). `TAuthMessageKey` in `authSlice`. The existing double-submit guard and the error row on `LoginScreen`.
- New dependency: none (uses `firebase` from Task 2)

**Implementation Steps**
1. In `src/constants/constants.ts`, add `SIGN_IN_NETWORK_ERROR_KEY = "login.signInNetworkError"`, `SIGN_IN_TOO_MANY_ATTEMPTS_KEY = "login.signInTooManyAttempts"`, `SIGN_IN_NO_DATA_KEY = "login.signInNoData"`, and `SIGN_IN_UNKNOWN_ERROR_KEY = "login.signInUnknownError"`. Remove `MOCK_AUTH_LATENCY_MS`. Add the matching strings to `login` in `src/i18n/locales/en.ts`, and change `signInError` to say "email" instead of "username". (depends on: none)
2. Rewrite `src/utils/authUtils.ts`:
   - Add `findUserByEmail(email): IUser | null`, which matches the directory case-insensitively.
   - Make `authenticate(email, password)` an `async` function that returns a result union, `{ ok: true; user: IUser } | { ok: false; errorKey: TSignInErrorKey }`. Define the union in `src/types/user.types.ts`. Keep the key literals in constants, because `src/types/` is type-only.
   - Map these error codes:
     - `auth/invalid-credential`, `auth/invalid-email`, `auth/user-not-found`, `auth/wrong-password`, and `auth/user-disabled` map to `SIGN_IN_ERROR_KEY`.
     - `auth/network-request-failed` maps to the network key.
     - `auth/too-many-requests` maps to the too-many-attempts key.
     - Anything else maps to the unknown key and is passed to `reportError({ category: "auth" })`.
   - If Firebase accepts the user but `findUserByEmail` finds no match, call `signOut(auth)` and return `SIGN_IN_NO_DATA_KEY`. (depends on: Task 2, step 1)
3. In `authSlice.signIn`, remove `delay` and `MOCK_AUTH_LATENCY_MS`, await `authenticate`, and store `errorKey` in `signInError`. Widen `TAuthMessageKey` to cover the new keys. Keep the `isSigningIn` guard and the `boolean` return value. (depends on: 2)

**Validation**
- `npx tsc --noEmit` passes. The i18n typing turns a missing `en.ts` key into a compile error.
- Manual check: the right password signs in. A wrong password and an unknown email show the same message. Airplane mode shows the network message. Repeated failures eventually show the too-many-attempts message. A Firebase user added with an email that is not in the directory is blocked and shows the no-data message.

### Task 4: After sign-in, each test user sees the same mock financial data they see today, matched by email

**Architecture Summary**
- Changes: No new code beyond Task 3. `findUserByEmail` returns the directory `IUser`, whose `id` is the `EMockUserId`, so every per-user hook resolves exactly as it does today.
- Location: App-local, in `src/utils/authUtils.ts` (already changed).
- Patterns reused: `isMockUserId` and the per-user hooks pattern in `AGENTS.md`.
- New dependency: none

**Implementation Steps**
1. Confirm that `users.ts` emails match the Firebase users exactly, apart from case. Update the `users.ts` header comment: the file is now the profile directory keyed by email, and Firebase holds the credentials. (depends on: Task 3)

**Validation**
- Manual check: sign in as each user, and compare Home, Subscriptions, Debts, Roth IRA, 401k, Brokerage, Crypto, and the Settings colors against the current mock build.

### Task 5: A signed-in user stays signed in after closing and reopening the app, without seeing the login screen flash first

**Architecture Summary**
- Changes: `restoreSession` waits for Firebase to load its saved session, then maps `auth.currentUser.email` to an `IUser`. The AsyncStorage `SESSION_STORAGE_KEY` is no longer the session.
- Location: App-local, in `src/store/slices/authSlice.ts` and `src/utils/authUtils.ts`.
- Patterns reused: The splash in `App.tsx`. `isSessionRestored` set in a `finally`. Discarding a saved session that no longer maps to a user.
- New dependency: none

**Implementation Steps**
1. In `authUtils`, add `restoreFirebaseUser(): Promise<IUser | null>`. It awaits `auth.authStateReady()` and reads `auth.currentUser`. If that user's email is not in the directory, it calls `signOut(auth)` and returns `null`. (depends on: Task 3)
2. In `authSlice.restoreSession`, replace the AsyncStorage read with `restoreFirebaseUser()`. Keep the `try`/`catch`/`finally` shape. Also remove the old key with `AsyncStorage.removeItem(SESSION_STORAGE_KEY)` once, so the mock build's leftover id is cleaned up. (depends on: 1)
3. In `authSlice.signIn`, remove the `AsyncStorage.setItem(SESSION_STORAGE_KEY, …)` call, because Firebase now persists the session. (depends on: 2)
4. In `src/constants/constants.ts`, rename `SESSION_STORAGE_KEY` to `LEGACY_SESSION_STORAGE_KEY`. Keep its value, because it is the on-disk contract being cleaned up. Rewrite its comment, which currently says a real token "belongs in expo-secure-store". Firebase's JS SDK manages its own refresh token in AsyncStorage through `getReactNativePersistence`, and this plan accepts that. Note it in the docs in Task 10. (depends on: 3)

**Validation**
- Manual check: sign in, kill the app, and reopen it. The splash shows, then Home, with no login frame. Reopen in airplane mode: the user is still signed in, because Firebase restores the session from local storage.

### Task 6: Signing out, manually or after inactivity, ends the Firebase session and returns to the login screen with any in-session changes cleared

**Architecture Summary**
- Changes: `endSession` also calls Firebase `signOut`. The code that resets in-session state is pulled into a helper so Task 8 can reuse it.
- Location: App-local, in `src/store/slices/authSlice.ts` and `src/utils/authUtils.ts`.
- Patterns reused: "Clear state first, then touch storage" in `endSession`. `InactivityLogout` and `Drawer`'s sign-out are unchanged.
- New dependency: none

**Implementation Steps**
1. In `authUtils`, add `signOutOfFirebase(): Promise<void>`, which wraps `signOut(auth)`. (depends on: Task 2)
2. In `authSlice`, move the per-user map resets (`addedSubscriptionsByUser` through `hasVisitedChatByUser`) into a module-level `SESSION_RESET_STATE` const. `endSession` spreads that const, then awaits `signOutOfFirebase()` in a `try`/`catch` that calls `reportError({ category: "auth" })`. State is still cleared **before** the network call. (depends on: 1)
3. Remove the `AsyncStorage.removeItem(SESSION_STORAGE_KEY)` from `endSession` that Task 5 made redundant. (depends on: 2, Task 5)

**Validation**
- Manual check: sign out from the drawer, then reopen the app. The login screen shows. Repeat with the inactivity timer. To test quickly, temporarily lower the timeout locally and do not commit the change. The inactivity notice still shows. Added subscriptions and debts are gone after signing back in.

### Task 7: A "Forgot password" option on the login screen sends a Firebase password reset email

**Architecture Summary**
- Changes: A text link under the password field calls `sendPasswordResetEmail` for the email typed in the form. The result shows inline in the same notice and error rows the login screen already uses. No new screen or route is added, because the logged-out stack has only Login.
- Location: App-local, in `src/utils/authUtils.ts`, `src/store/slices/authSlice.ts`, and `src/pages/Login/LoginScreen.tsx`.
- Patterns reused: `signOutNotice`-style info row, the `signInError` row, and translation-key constants.
- New dependency: none

**Implementation Steps**
1. Add these constants and their `login` strings in `en.ts`:
   - `RESET_EMAIL_SENT_KEY`. Its text is neutral, for example "If an account exists for that email, we've sent a reset link." Never confirm that the account exists.
   - `RESET_EMAIL_NEEDS_EMAIL_KEY`, which asks the user to enter their email first.
   - Strings for the link label and its accessibility label.
   (depends on: Task 3)
2. In `authUtils`, add `requestPasswordReset(email)`. It maps `auth/network-request-failed` to the network key and treats `auth/user-not-found` and `auth/invalid-email` as **success**, to avoid revealing which emails have accounts. (depends on: 1)
3. In `authSlice`, add `isSendingReset`, `passwordResetNotice`, and `requestPasswordReset(email)`. `clearSignInError` also clears `passwordResetNotice`. (depends on: 2)
4. In `LoginScreen`, add the "Forgot password?" link between the password field and the error row. It is disabled while signing in or sending, shows `RESET_EMAIL_NEEDS_EMAIL_KEY` when the email box is empty, and shows the notice row on success. (depends on: 3)

**Validation**
- Lint and typecheck pass.
- Manual check: with a test user's email, a reset email arrives. After resetting, the new password signs in. An unknown email shows the same neutral message. An empty box asks for an email. Airplane mode shows the network message.
- Note: resetting a test user's password makes the matching `.env.local` value stale, which breaks the demo list and the switch for that user until the value is updated. Task 10 documents this.

### Task 8: Settings shows an option to switch between the two test users, and one tap signs in as the other user and shows their data

**Architecture Summary**
- Changes: A new "Test users" panel in Settings lists the directory accounts, with a check on the current one. Tapping another account calls a new `switchTestUser(userId)` store action. It signs in to Firebase with that user's env password, resets the in-session state with `SESSION_RESET_STATE`, and sets the new `currentUser`. `currentUser` is never `null` during a switch, so the stack does not swap. Settings stays open and repaints with the new user's colors.
- Location: App-local. Add `src/components/Settings/TestUserRow.tsx`, a named export added to the barrel. Change `SettingsScreen.tsx`, `authSlice.ts`, `authUtils.ts`, and `src/data/users.ts`.
- Patterns reused: The `ColorChoiceRow` and panel and divider styling in Settings. `createStyles(colors)`. `useTranslation`. The `isSigningIn` busy pattern for the row's spinner and disabled state.
- New dependency: none

**Implementation Steps**
1. In `src/data/users.ts`, replace each literal `password` with its env value (`process.env.EXPO_PUBLIC_TEST_USER_JIM_PASSWORD ?? ""` and `EXPO_PUBLIC_TEST_USER_2_PASSWORD`). Keep `IMockAccount`, because the demo list and the switch read these values. Rewrite the header comment to say the passwords come from the env, still ship in the bundle, and are test-only. (depends on: Task 2, step 2)
2. In `authUtils`, add `getTestAccounts(): IMockAccount[]` for the demo list, which replaces `LoginScreen`'s direct import of `MOCK_ACCOUNTS`. Also add `signInAsTestUser(userId: EMockUserId)`, which looks up the account and calls `authenticate(account.email, account.password)`. `authUtils` stays the only module that reads a password. (depends on: 1, Task 3)
3. In `authSlice`, add `isSwitchingUser`, `switchUserError`, `switchTestUser(userId)`, and `clearSwitchUserError`.
   - When the target is already the current user, do nothing.
   - On success, call `set({ ...SESSION_RESET_STATE, currentUser: user })`.
   - On failure, keep the current user. Firebase has not replaced the session, so the app stays signed in as the original user. Then set `switchUserError`.
   - Add the error keys to `settings` in `en.ts`.
   (depends on: 2, Task 6, step 2)
4. Create `TestUserRow` with these props: the user's full name, email, whether it is the current user, whether it is busy, and `onPress`. Use `fullNameOf` and `initialsOf` from `userUtils`. Use `accessibilityRole="button"` and `accessibilityState={{ selected, busy, disabled }}`. (depends on: none)
5. In `SettingsScreen`, add a `settings.testUsers` section title and panel below Colors. Render a row per account, separated by the existing `divider`, plus an error row when `switchUserError` is set. Add the `settings.testUsers.*` strings to `en.ts`. (depends on: 3, 4)

**Validation**
- Lint and typecheck pass.
- Manual check: in Settings, tap John Smith. The row shows a spinner, then a check, and the colors change to John's. Go Home: John's figures show, and Jim's added subscriptions are gone. Switch back. In airplane mode, a switch shows an error and Jim stays signed in. Relaunch after a switch: the switched-to user is restored.

### Task 9: The mock password-based sign-in is removed, and the login screen accepts email only

**Architecture Summary**
- Changes: The username path and the leftover mock code are removed. The login field becomes an email field. The demo list stays, as the user decided, but fills in the email instead of the username.
- Location: App-local, in `LoginScreen.tsx`, `DemoAccountList.tsx`, `authUtils.ts`, and `en.ts`.
- Patterns reused: `AuthTextField`.
- New dependency: none

**Implementation Steps**
1. In `authUtils`, delete `findAccountByIdentifier`, `normalizeIdentifier`, and `findUserById` if they are no longer used. Confirm with a search across `src/`. `userName` stays on `IUser`, because the UI may display it. (depends on: Task 3, Task 5, Task 8)
2. In `LoginScreen`, rename the `identifier` state to `email`. Use `autoComplete="email"`, `textContentType="emailAddress"`, and `autoCapitalize="none"`, and set the label to `login.signIn.emailLabel`. Call `getTestAccounts()` instead of importing `MOCK_ACCOUNTS`. `handleDemoAccountSelect` fills in `account.email`. (depends on: 1)
3. In `DemoAccountList`, show the email instead of `userName`. Update its accessibility label. Replace the "delete this component when real auth arrives" comment with the user's decision to keep it while the app holds only mock data. (depends on: 2)
4. In `en.ts`, replace `usernameOrEmailLabel` and `usernameOrEmailPlaceholder` with `emailLabel` and `emailPlaceholder`, and remove any keys left unused. (depends on: 2, 3)

**Validation**
- Lint and typecheck pass.
- A search for `MOCK_AUTH_LATENCY_MS`, `normalizeIdentifier`, or `usernameOrEmail` in `src/` returns nothing.
- Manual check: typing `testUser` does not sign in. A demo row fills in the email and password, and signing in works.

### Task 10: The app's documentation explains how to set up Firebase, where the configuration lives, and how the test users and the switch work

**Architecture Summary**
- Changes: Documentation only.
- Location: App-local. `AGENTS.md`, plus a new milestone doc `src/features/mvp/08_firebase_login.md` that follows the numbering of the existing milestones. Also `01_mock_it.md`.
- Patterns reused: The existing milestone docs and the `## Auth` section of `AGENTS.md`.
- New dependency: none

**Implementation Steps**
1. Rewrite the `## Auth` section of `AGENTS.md` to cover:
   - Firebase owns credentials and the session. The directory in `users.ts` owns profiles, mapped by email. `authUtils` is the only module that imports `firebase/auth`, and `src/utils/firebase.ts` is the only module that sets it up.
   - Error key mapping and the anti-enumeration rule, which now also covers password reset.
   - `restoreSession` waits on `authStateReady`, and the legacy key is cleaned up.
   - The demo list and the switch are kept on purpose. They read test passwords from env, and those passwords ship in the bundle.
   (depends on: Tasks 2–9)
2. Create `src/features/mvp/08_firebase_login.md` with:
   - One-time setup: create the Firebase project, register the web app, enable Email/Password, add the users, and copy `.env.example` to `.env.local`.
   - The env variable list.
   - How the switch works.
   - A warning that resetting a test user's password requires updating `.env.local`.
   - A warning that the switch and demo list must be removed or locked down before any real data is added.
   (depends on: 1)
3. Update `src/features/mvp/01_mock_it.md`. In "Login security", mark sign-in as no longer mocked and link to `08_firebase_login.md`. Remove the outdated `MOCK_AUTH_LATENCY_MS` and `SESSION_STORAGE_KEY` lines. (depends on: 2)

**Validation**
- Follow `08_firebase_login.md` from a fresh clone, with a new `.env.local`, and confirm the app signs in.

### Suggested build order
Tasks 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10. Task 7 can be built in parallel with Tasks 4–6 once Task 3 is done. Run `npx expo lint` and `npx tsc --noEmit` after every task. The app has no Jest setup, and this plan does not add one, so behavior is checked by hand on a device or simulator as listed above.
