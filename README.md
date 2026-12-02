# claude-android-skill

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill for building, testing and shipping native Android
apps with Kotlin and Jetpack Compose.

It is distilled from building a real app end to end: a habit and health tracker with exact-alarm reminders,
notification actions, Glance widgets, Google sign-in, offline-first Firestore sync, Play Billing subscriptions, a
serverless backend for an LLM feature, R8 release builds and Play Store preparation. Most rules come with the bug
that taught them.

## What it covers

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
- Unit tests with Robolectric, Compose UI tests, instrumented tests, coroutine test pitfalls, lint
- CI with GitHub Actions (a ready workflow in `templates/`)
- Performance and stability: startup, Baseline Profiles, jank, ANRs, LeakCanary, Crashlytics
- R8 and resource shrinking failures and keep rules, local release signing, small debug APKs
- Emulator and phone testing over adb: UI driving by text, screenshots, logcat scans, app data backup, time travel
- Google Play launch checklist, security scanners, backup rules, privacy texts
- Windows and Git Bash pitfalls

## Install

Copy the folder into your Claude Code skills directory:

```bash
git clone https://github.com/tahacan3/claude-android-skill ~/.claude/skills/android
```

or into a project's `.claude/skills/` to scope it to that project. Claude Code loads it when a task matches the
description in `SKILL.md`; you can also invoke it by name with `/android`. Keep the folder name `android` so it
matches the skill's `name`.

## Layout

```
SKILL.md                     entry point: when to use, hard safety rules, workflows, index
references/*.md              one topic per file, loaded only when needed
scripts/find_sdk.sh          locate SDK, adb, emulator, build-tools, JDK (prints exports)
scripts/sign_with_debug_key.sh   zipalign + sign an unsigned release APK with the debug keystore
scripts/ui_drive.py          tap/wait by visible text, screenshots, logcat crash scan
scripts/app_data.sh          back up / restore a debuggable app's data on an emulator
scripts/test_report.py       totals for JUnit XML results and lint reports
templates/android-ci.yml     GitHub Actions workflow: unit tests, lint, debug build
```

Requirements for the scripts: bash (Git Bash on Windows), Python 3.8+, the Android SDK (platform-tools, emulator,
build-tools) and a JDK (Android Studio's bundled `jbr` works).

## Safety

The skill tells Claude to address every adb command to an explicit device serial, never to uninstall or clear data
on a real phone, to test every build on an emulator first, and to ask before installs, deploys, store uploads and paid
API calls. `app_data.sh restore` refuses non-emulator serials.

## Status

Written in December 2026. Library versions in the examples are from that time; Play policies change often, so the
launch checklist names what to check rather than promising current rules. The scripts were developed on Windows with
Git Bash; macOS and Linux paths are handled but less tested. Issues and pull requests are welcome.

## License

MIT. See [LICENSE](LICENSE).
