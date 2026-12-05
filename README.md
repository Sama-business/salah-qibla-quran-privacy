# Salah — Qibla Quran — Privacy Policy site

Static privacy policy for **Salah — Qibla Quran** (prayer times, qibla and adhan), published on GitHub Pages.

Live URL: https://sama-business.github.io/salah-qibla-quran-privacy/

| File | Role |
|---|---|
| `index.html` | What users and store reviewers see. Self-contained: no scripts, no external fonts, no images, no cookies. |
| `PRIVACY_POLICY.md` | Same text in markdown — the readable source of truth, and what raw-file links resolve to. |
| `.nojekyll` | Serves the files as-is, no Jekyll build. |

## Updating

1. Edit `PRIVACY_POLICY.md` **and** `index.html` so they stay identical.
2. Bump **Effective** at the top of both. If the change is material, mention it in the app too.
3. Push to `main`; Pages republishes within a minute or two.

The policy was written from the actual code in the app repo, not from a template. Claims that would
break if someone adds an SDK:

| Claim in the policy | What would falsify it |
|---|---|
| No analytics, no ad SDKs, no attribution | Adding `firebase_analytics`, AdMob, AppsFlyer, Adjust… |
| Crash reports are the only telemetry | Adding Sentry, Bugsnag, Performance monitoring (`firebase_performance`) |
| Nothing about you reaches our servers | Adding a backend, feedback form that stores device data, or a support CRM keyed to install data |
| Purchases stay with Apple/Google | Adding Stripe/Paddle direct billing, or a server-side receipt store |
| Location is used on-device only | Sending coordinates to any prayer-times or weather API |

If any of those change, update sections 2, 3, 8 and 12 before shipping, not after.

## Confirm before store submission

Two placeholders are baked in and must be real by the time Play Console / App Store Connect review
sees them (both stores reject unreachable contacts):

- [ ] **Publisher name** — currently “Sama Business”. Must match the developer name shown on the
      store listing and the legal entity in the Play developer account.
- [ ] **privacy@salah-qibla-quran.app** — currently matches the address already printed in the app’s
      About & Privacy screen. Confirm the mailbox exists and receives mail from outside your domain.
- [ ] Add this URL to the app: `lib/features/more/privacy_screen.dart` describes the practice in
      prose but has no link. Play requires the store-listing policy URL and the in-app link to
      resolve to the same document.

## Store declarations this policy supports

**Google Play — Data safety form**

| Question | Answer |
|---|---|
| Data collected | Device or other IDs? **No.** App info & performance **Yes** (crash logs); Device or other IDs — Crashlytics uses an install-scoped crash identifier, declare “App crashes” + “Device or other IDs → no” only if you remove it. Safest: declare *App crashes* and *Device or other IDs*, purpose **App functionality**, not shared. |
| Location | **Not collected** — it is used on-device and only sent to the OS geocoder when the user looks up a place. |
| Encryption in transit | Yes (TLS) for crash reports. |
| Users can request deletion | Yes — uninstall, plus email; describe the Crashlytics purge. |
| Data shared for advertising | No. |

**Apple — App Privacy “Nutrition Labels”**

| Data category | Linked to you | Used for |
|---|---|---|
| Diagnostics (crash data) | No | App Functionality |
| Location (approximate + precise) | No | App Functionality — collected only transiently by the OS geocoder; declare it as collected because a lookup occurs |
| Purchases | No | only if subscriptions are enabled later |

Choose **“Data not used to track you”** and **“No data collected”** is *not* accurate — crash
diagnostics and geocoding mean you must declare both.

**Play Families / target audience**: if you declare children in the target audience, Crashlytics
counts as device telemetry, which is permitted, but you must also pass the Families content program.
The simplest compliant position is general audience (13+).

## History

| Effective | Change |
|---|---|
| 6 Dec 2026 | Product renamed **Waqt → Salah — Qibla Quran**; support contact moved to privacy@salah-qibla-quran.app. Data practices unchanged. |
| 5 Dec 2026 | First published policy, written from the app's actual behaviour. |

`index.html` and `PRIVACY_POLICY.md` must carry the same text; `git log -p` on this repo is the
record of what users were told on any given date.

## Notes

- History of every version of this policy lives in this repo — useful when a regulator or store asks
  what the terms were on a given date.
- The app has two build environments (`dev` and `prod`) pointing at separate Firebase apps; crash
  reports from dev builds go to the dev Firebase app and never touch production data.
