# Completed: Financial app comparison follow-up 2 (test coverage, commands, and rules)

App: jims-financial-app
Commit: 6902823 (PR #6, merges 0d70d7f). Reviewer fixes merged as cf9c424 (PR #7).
Completed: 31/12/2026

## Persona Log
- planner1 wrote the initial plan - 31/12/2026 - 10:18 am
- architect1 analyzed and architected the plan - 31/12/2026 - 10:31 am
- mobile-engineer1 confirmed this plan is complete - 31/12/2026 - 01:09 pm
- reviewer1 reviewed the code - 31/12/2026 - 01:12 pm
- reviewer1 updated the review - 31/12/2026 - 01:31 pm
- reviewer1 updated the review - 31/12/2026 - 02:13 pm
- reviewer1 updated the review - 31/12/2026 - 02:20 pm
- maintainer1 wrote the completion summary - 31/12/2026 - 02:30 pm

## Summary
The financial app now has well-tested code and the same Claude rules and helper commands as the fitness app. This was the second step from the 30/12/2026 comparison between the two apps, aimed at getting them to a common state. Test coverage went from about 9% to about 91% of the code. Nine coding rules and three commands were brought over and adapted, the app was checked against every rule, and each screen's document was brought up to date. The app's appearance and behaviour did not change.

## What Was Delivered
- **Tests across the app.** Every shared component, every helper file, and every screen now has its own tests: 199 tests in total, all passing. They cover what each screen shows, what happens when the user has no data, adding and removing items, the confirm dialogs, sign-in, the Home menu, and the guided chat. The plan's target was 50% coverage; the app reached 90.7%.
- **One shared test setup.** All tests start from the same test user, the same fresh app state, and the same stand-in for screen navigation, so each test file stays short. A new testing rule describes this, so future tests are written the same way.
- **Nine coding rules from the fitness app, adapted to this app**: accessibility, code style, keeping screen docs up to date, no empty props, no inline styles, project structure, the safe-area screen wrapper, state management, and theme colours. Where the fitness version disagreed with this app's own conventions, the app's conventions won.
- **Three Claude commands**:
  - `/bump` raises the app version and build numbers, and prints a release checklist that fits this app.
  - `/stale-code` reports whether a function is still used anywhere.
  - `/update-explanations` checks every screen document against its screen.
- **The app checked against every rule, with fixes that change nothing on screen:**
  - 17 places that styled things inline now use small shared helpers.
  - The Home menu's wording (menu items, Sign Out, the close button, the title) now comes from the translation file instead of being typed into the code.
  - A few code-style slips were cleaned up.
- **Version build numbers.** The app now has an iOS build number and an Android version code, which `/bump` raises together with the version.
- **Screen documents updated.** The reasoning that used to sit in long comments inside the screens now lives in each screen's document, and out-of-date details in those documents were corrected.
- **`CLAUDE.md` updated.**
  - It lists the new rules and commands, and explains the shared test setup.
  - It no longer describes the old floating chat button, which was flagged as a follow-up by the previous plan.
- **Earlier follow-ups now done.** The previous plan's follow-ups asked for a Home screen test and a drawer open/close check, and both are now covered by tests.

## Review Outcome
- Fixed (merged in PR #7):
  - Two list tests depended on specific entries in the app's demo data. They now create their own sample data.
  - Fourteen test files repeated the same setup. It now lives in one shared place, and a testing rule keeps it that way.
  - The chat test copied the typing-dots delay. It now reads the same setting the app uses.
  - Small styling helpers were copied between screens. They now live in one shared theme helper file.
- Open or deferred:
  - `CLAUDE.md` still gives two opposite instructions about installing packages: "always use `npx expo install`" and "use `npm install --save-dev`" for development-only packages. This was carried over from the previous review. (Should fix)
  - The Crypto, Roth IRA, and brokerage tests still rely on the demo user owning those accounts to show their filled-in view. They only check headings and sections, not specific numbers. (Consider)
  - The Crypto balance panel keeps a text colour that is always overridden and never shows. (Consider)
  - A layout helper sits in a hooks file. (Consider)
  - One dialog test reaches into the component in an "unsafe" way; a test ID on the dialog would avoid that. (Consider)
  - If EAS is later set up to number builds automatically, `/bump` will need a note about it. (Consider)
  - Missing tests:
    - The Crypto panel's "gain" colour.
    - The "down" direction of the Roth IRA growth and dividend changes.
    - Tapping Settings in the Home menu.
    - The add forms' focus highlight.
    - Saving a $0 debt.

## Follow-ups
- Fix the package-install wording in `CLAUDE.md`.
- Add the missing tests listed above.
- Fix the three outdated dependency warnings from `expo-doctor`: install `expo-font`, remove the duplicate copy of it, and update `expo`. These existed before this plan.
- Decide whether to delete `formatIsoMonth`, a date helper that only its own test uses.
- Run `/bump` once for real, and remember to run `npm install` afterwards, because `/bump` doesn't update the version in `package-lock.json`.
- Continue aligning the two apps using `documents/activeComparisons/comparison-12-30-2026.md`. Items still open there:
  - Moving the feature specs out of `src/`.
  - The chat menu's location and the chat helper's name.
  - The Android icons.
  - A README, `eas.json`, and test mocks folder in the financial app.
  - A LICENSE in the fitness app.
