# Google Play launch checklist

Policies change several times a year. Treat the items below as the list of things to check, and confirm the current
rule in Play Console and the Play Help Center before relying on any detail. Mark anything you could not confirm as
unverified when reporting to the user. For the rules behind this list and their dates (target API, developer
verification, user data, children, privacy law) see `policy-and-compliance.md`.

## Account

- **Personal vs organization account.** Some categories (health apps among them, per Play's developer account
  requirements at the time of writing) are expected to come from organization accounts, which need a D-U-N-S number.
  Whether a general habit/wellness tracker without medical claims falls under this was unclear; ask Play support
  before creating the app listing. Never hide features in declarations to get around it.
- **New personal accounts** must run a **closed test with at least 12 testers for 14 continuous days** before they
  can publish to production (Play Help Center at the time of writing). Plan this into the schedule; it is the longest
  item on the list.
- Identity verification, phone verification and device verification happen in Play Console.
- **Trader status** (EU Digital Services Act): declaring yourself a trader shows your legal name, address, phone and
  email on the store page. Use a business address, not a home address, if you sell.

## App setup

- Package name is final.
- Target API level meets the current requirement.
- App bundle (`.aab`) signed with the upload key; Play App Signing on.
- After the first upload: app signing key fingerprints into Firebase and `assetlinks.json` (`release-build-and-r8.md`).
  With Google sign-in on Credential Manager and no Firebase, add a third Android OAuth client (package + app signing
  SHA-1) in Google Cloud. The key only exists after the first upload, so upload to internal testing first, add it,
  and sign in from a Play install before going to production. A sideloaded build signed with the upload key works
  and hides the problem.
- In-app products and subscriptions created, base plans and offers active, license testers added.

## Declarations in Play Console

- **Privacy policy URL**: a public page, in the languages you support, that matches what the app really does. List
  every cloud service that receives data (auth, database, push, backend, AI provider), what is sent, why, how long it
  is kept, and how to delete it. Update it whenever a new kind of data leaves the device.
- **Data safety form**: what is collected (email, name, user id, health and fitness data, user content, device
  tokens), whether it is optional, shared or only processed by service providers, encrypted in transit, deletable.
  Keep your answers in the repo so they can be updated with the code.
- **Account deletion**: in the app **and** at a public web URL that explains how to request deletion and what is
  deleted. Required when the app lets users create accounts.
- **Health apps declaration**, content rating questionnaire, target audience (e.g. 13+), ads declaration ("no ads" if
  true).
- **Permissions declarations**: exact alarms need a justification; `USE_EXACT_ALARM` is only for alarm and calendar
  apps; background location, SMS and call log have their own forms.
- **AI-generated content**: an in-app way to report offensive or harmful output without leaving the app.

## Store listing

- First screenshot carries the download decision: one big, plain promise and a real screen. Say what the app is and
  what the user gets; avoid words nobody says out loud ("effortlessly").
- If the app tracks health or wellness data without being a medical device, say so in the description ("not a
  medical device; does not diagnose or treat") and in the app's About screen.
- Subscription wording in the listing must match the app.

## In the app before release

- About screen: version, privacy policy link, terms (if you have them), open-source licenses (fonts, animations,
  libraries; generate the list from the dependency report).
- Subscription screen: price, period and auto-renewal visible before purchase; manage/cancel link
  (`billing-and-subscriptions.md`).
- Consent screens for sensitive processing (health data to a cloud AI): separate "I have read" (information) from
  "I consent" (explicit consent) where your privacy law requires it; store time and text version.
- No debug-only switches reachable in release.
- R8 release build walked on an emulator and on a real phone (`release-build-and-r8.md`).

## Legal review

Privacy law, consumer law (auto-renewal disclosure, "was" prices, withdrawal rights), hosting liability for user
content and tax registration are country-specific. Prepare a list of concrete questions for a lawyer and an
accountant instead of guessing; note in the project which answers are still open.

## After launch

- Watch Android vitals (crash and ANR rates) and the pre-launch report.
- Real-time developer notifications for subscriptions if the server needs to know about renewals and refunds.
- Keep a changelog per `versionCode`.
