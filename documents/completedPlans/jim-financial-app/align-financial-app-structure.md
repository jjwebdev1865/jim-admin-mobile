# Completed: Align jims-financial-app structure with personal-fitness-app

App: jims-financial-app
Commit: 192c2cb (merged to `main` as aac83d0, PR #5)
Completed: 31/12/2026

## Persona Log
- planner1 wrote the initial plan - 30/12/2026 - 07:28 pm
- architect1 analyzed and architected the plan - 30/12/2026 - 07:58 pm
- architect2 removed firebase and globals from the plan - 30/12/2026 - 08:28 pm
- mobile-engineer1 confirmed this plan is complete - 31/12/2026 - 09:49 am
- reviewer1 reviewed the code - 31/12/2026 - 09:53 am
- maintainer1 wrote the completion summary - 31/12/2026 - 09:57 am

## Summary
The financial app now has the same project setup as the fitness app in four areas: one `CLAUDE.md` for AI guidance, a Jest test setup, a CI pipeline on GitHub, and a document for each screen. This was the first step from the 30/12/2026 file-structure comparison between the two apps. The goal was to make code, conventions, and tooling easy to move between the apps. The app's appearance and behaviour did not change.

## What Was Delivered
- All of the app's AI guidance is now in `CLAUDE.md`, and `AGENTS.md` is gone. The feature specs that mentioned `AGENTS.md` now point to `CLAUDE.md`.
- The app now has tests. A single command (`npm test`) runs them, using the same tools as the fitness app with versions that match the app's Expo version.
- Three starter tests prove the setup works for money and date formatting, adding and removing subscriptions, and the footer button. All 19 tests pass.
- `CLAUDE.md` explains how to run the tests, where tests go, and how to write a store test.
- Lint is now strict, so any warning fails it. Two existing problems were fixed without changing how the app behaves: one on the Home screen and one in the translation setup.
- A GitHub Actions pipeline checks lint, types, and tests on every push to `main` and feature branches, and on every pull request to `main`. Its first three runs all passed.
- Every page folder (11 of them) has an `EXPLANATION.md` describing how its screen works, in the same format as the fitness app's page docs.
- `CLAUDE.md` describes the page docs and holds the rule to keep them up to date. Adding a screen now includes writing its document.
- The unused Firebase dependency was removed from the app.

## Review Outcome
- Fixed: None needed. There were no Must-fix findings. Lint was clean, all 19 tests passed, and all CI runs passed.
- Open or deferred:
  - `CLAUDE.md` gives two opposite instructions about installing packages. It says to always use `npx expo install`, but also says to use `npm install --save-dev` for development-only packages. (Should fix)
  - `CLAUDE.md` still describes a floating chatbot button the app no longer has. The chat is now a button in the screen header, so this conflicts with the new page docs. (Should fix)
  - The Add Subscription and Add Debt screens return to their list in a way that keeps adding to the back history. (Consider)
  - The test setup's navigation stand-in only ever shows the Home screen. (Consider)
  - The Task 2 install command in this plan puts the test packages in the wrong section of `package.json`. (Consider)
  - The page docs found smaller code issues: out-of-date comments and some hard-coded English text. (Consider)
  - Missing tests: nothing checks that translations still work after the translation setup change, or that the Home drawer opens and closes.

## Follow-ups
- Fix the two `CLAUDE.md` problems: the package-install instructions and the chatbot description.
- Fix the Add screens so going back returns to the list instead of adding to the history.
- Add a translation test and a Home screen test.
- Do the two checks the plan asked for on a simulator, which were never recorded: open and close the Home drawer, and compare each page document with its screen.
- Continue aligning the apps, using the comparison report `documents/activeComparisons/comparison-12-30-2026.md`. Items still open include moving the feature specs out of `src/`, the chat menu's location, the Android icons, a README and LICENSE, and EAS build setup.
