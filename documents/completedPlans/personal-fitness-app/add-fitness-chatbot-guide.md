# Completed: Add "Jim Fit - Chatbot Guide" to personal-fitness-app

App: personal-fitness-app
Commit: 258cd2d (feature, merged in PR #21); review fixes fc0326b (merged in PR #22)
Completed: 29/12/2026

## Persona Log
- planner1 wrote the initial plan - 28/12/2026 - 02:24 pm
- planner2 revised the plan to the high-level Tasks format - 28/12/2026 - 02:30 pm
- architect1 analyzed and architected the plan - 28/12/2026 - 02:30 pm
- mobile-engineer1 confirmed this plan is complete - 29/12/2026 - 10:19 am
- reviewer1 reviewed the code - 29/12/2026 - 10:44 am
- reviewer2 logged a change - 29/12/2026 - 11:07 am
- reviewer3 updated the review - 29/12/2026 - 11:33 am
- reviewer4 updated the review - 29/12/2026 - 11:38 am
- maintainer1 wrote the completion summary - 29/12/2026 - 02:07 pm

## Summary
Jim Fit now has a built-in guide, "Jim Fit - Chatbot Guide", that helps users find their way around the app. It is a guided menu (no typing, no AI, no internet) that looks and behaves like the "Jim Fin" chat in the financial app, and each topic opens with the user's own figures.

## What Was Delivered
- A chat icon on the far right of the header on 8 screens. It is hidden on Settings, the "Cindy" Challenge, the Chat screen itself, and on Home while the menu drawer is open.
- A Chat screen with message bubbles, reply options, Back and Start over, and typing dots. Typing dots are skipped when Reduce Motion is on.
- A greeting by time of day on the first open, and "welcome back" on later opens in the same app launch.
- A menu of 9 topics: Workouts, Progress, Yearly Targets, Workout History, Personal Records, Daily Dad Fit, Spiderman Cindy, Beverage Options, and Health Services. Each has a link to its screen and "how do I" answers.
- Each topic opens with one sentence of the user's own figures, worked out the same way as on the matching screen so the numbers always agree.
- Translation support for the chat's text, ready for other languages later.
- Tests and documentation for the chat.

Decisions made along the way:
- Topic figure wording was settled during the build. For example, Yearly Targets says "hit X of Y goals" and Progress uses minutes.
- Step-size and clock-length answers point to Settings only.
- The "Cindy" Challenge header has no chat icon, so a timed session can't be left except through its stop prompt.

## Review Outcome
- Fixed: The chat's links could open a second copy of a screen that was already open. They now go back to the open screen instead.
- Fixed: The "Jim Fit is typing" screen-reader text now lives with the rest of the chat's text, so it can be edited and translated in one place.
- Open or deferred: None of the Must-fix or Should-fix findings. Three "Consider" suggestions were left as ideas: only working out a topic's figures when it is chosen, announcing new messages to screen readers, and a note not to make the greeting update live.

## Follow-ups
- Add direct tests for the yearly stats calculation (no snapshot, and snapshot added on top).
- Add direct tests for the weekly drink count (a drink just before and just after the start of the week, and the "now" setting).
- Add a test that pins the weekly drink count shown on Home's drinks panel.
- Check on a device: the first-time greeting after a relaunch, "1 workout" / "3 workouts" wording, topic figures against their screens, and light and dark themes compared with Jim Fin.
- The financial app's chat has the same duplicate-screen issue that was fixed here.
