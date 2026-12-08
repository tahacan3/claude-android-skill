# claude-android-skill (plugin directory edition)

**One skill that takes Claude Code through the whole life of a native Android app** (Kotlin, Jetpack Compose):
from the first idea to a Google Play release and the revenue after it.

This edition holds the skill and its references. The full edition on GitHub adds helper scripts, a hook that
refuses destructive adb commands on a real phone, and a release-verifier agent: https://github.com/tahacan3/claude-android-skill

## Install

In Claude Code, install it from the plugin directory, or the full edition with:

```
/plugin install android --marketplace tahacan3/claude-android-skill
```

## Build an app with it

It does not only stop mistakes; it gives Claude tested building blocks to start from:

```
/android-field-guide:plan a notes app for students
/android-field-guide:new-app my-notes a list of notes with a title and a short text, and a settings screen
/android-field-guide:add-feature search
```

`/android-field-guide:new-app` asks for the app's name and package, then creates the project from a starter app that already
builds, passes its tests and lint, and runs on an emulator: Compose screens with navigation, a Room database, DataStore
settings, light and dark theme, unit and UI tests, R8 in release and a CI workflow. Claude then reshapes it into
your app step by step, running the tests after each one.

`/android-field-guide:add-feature` adds a common feature from a recipe that was tried on an app made from the starter: search,
swipe to delete with undo, bottom navigation, photo picker, daily reminder, CSV export and import, or a second
language. Each recipe brings its code, its tests and the steps to check it on an emulator.


## Why

Things that went wrong without these rules, and that the skill now catches:

- **Google sign-in worked in debug and failed only in release.** R8's resource shrinking deleted a string that was
  looked up by name. Nothing crashed; it only logged an error.
- **Background work silently never ran** in the release build, because R8 removed a constructor WorkManager creates
  by reflection.
- **A reminder never came back after the user granted notifications**: it had been recorded as "sent" while the
  permission was off.
- **Sync never uploaded old rows**, because `0` was used for "never synced" and `0 == 0` looked like "already
  uploaded".
- **Installing over a different signature** tempts an agent to uninstall first, which deletes the user's data. The
  skill forbids destructive adb commands on a real phone and makes every adb call name its device.


## What it covers

- A tested starter app: Compose, navigation, Room, DataStore settings, light and dark theme, unit and UI tests, R8
  and CI, building and passing lint as generated
- Feature recipes with code, tests and an emulator check: search, swipe to delete with undo, bottom navigation,
  photo picker, daily reminder, CSV export and import, a second language, welcome screens, deep links, a home screen
  widget, Google sign-in, moving to Hilt
- Planning before code: idea, users, competitors, features, money, privacy and milestones in a one-page `PLAN.md`
- Design: one set of decisions for color, type, shape, spacing and icon, the five states of every screen, store graphics, and a checklist to review screens
- Commands: `/android-field-guide:plan` plans an app, `/android-field-guide:design` picks its look, `/android-field-guide:new-app` starts it from the starter, `/android-field-guide:add-feature` adds a recipe
- Project setup: Gradle Kotlin DSL, version catalog, build types, local configuration, dependency constraints
- Architecture: pure Kotlin rules, one repository, a manual DI container (and when to move to Hilt), Room and tested migrations, DataStore
  settings, shared Flows
- Networking: Retrofit or Ktor with OkHttp and kotlinx.serialization, errors as values, offline first, MockWebServer
- Compose UI: localization and plurals, locale-aware text, transitions, themes, tablets and foldables, contrast, motion
- Runtime permissions: when to avoid them, the rationale and settings flow, location, foreground service types
- Notifications, exact alarms under Doze, boot rescheduling, notification actions and inline replies, FCM
- Glance widgets
- Google sign-in with Credential Manager, Firestore sync that survives offline devices, account deletion
- A backend for paid APIs: token verification, server-side entitlement checks, atomic rate limits
- Play Billing subscriptions, trials and server verification
- Making money and finding users: business models, Play fees, taxes, store listing, A/B tests, ratings, retention
- Unit tests with Robolectric, Compose UI tests, instrumented tests, coroutine test pitfalls, lint
- CI with GitHub Actions (a ready workflow in `skills/android/templates/`)
- Performance and stability: startup, Baseline Profiles, jank, ANRs, LeakCanary, Crashlytics
- R8 and resource shrinking failures and keep rules, local release signing, small debug APKs
- Emulator and phone testing over adb: UI driving by text, screenshots, logcat scans, app data backup, time travel
- Google Play launch checklist, security scanners, backup rules, privacy texts
- Staying compliant: Play policy dates, target API, developer verification, user data, children, AI content, privacy law per country
- Windows and Git Bash pitfalls

## License

MIT License - see [LICENSE](LICENSE). Free to use, modify, and distribute. The only requirement is including the
license notice.
