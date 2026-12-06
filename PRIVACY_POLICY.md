# Salah — Qibla Quran — Privacy Policy

**Application:** Salah — Qibla Quran (iOS and Android)
**Publisher:** Sama Business
**Effective:** 6 December 2026
**Contact:** privacy@salah-qibla-quran.app
**Rendered at:** https://sama-business.github.io/salah-qibla-quran-privacy/privacy/
**Companion document:** [Terms of Service](TERMS.md) — https://sama-business.github.io/salah-qibla-quran-privacy/terms/

> Edit this file and `privacy/index.html` together — the HTML is what users and store reviewers
> see, this markdown is the readable source and the raw-file link.


## The short version

- There is no account, no sign-in and no profile. We never learn who you are.
- Your location, settings and worship data are stored only on your device. We have no server that holds them.
- No advertising SDKs, no analytics SDKs, no A/B testing tools, no third-party trackers.
- Only two things ever leave your device, and both are described below: place-name lookups you trigger, and crash reports.
- We do not sell your data, and we do not share it for advertising.

## 1. What stays on your device

Salah writes the following into its own private app storage (iOS: app sandbox plus the widget
container; Android: app-private preferences). These files never sync and we cannot read them:

- **Location you choose** — coordinates, the place label you accepted, and the timezone used for
  timing. Used to calculate prayer times on your device.
- **Calculation settings** — method, school of thought, angle adjustments and high-latitude rules.
- **Adhan and notification settings** — which sound, volume, which prayers to announce, silent days.
- **Appearance** — theme and text preferences.
- **Quran reading position** — the surah, page and verse you stopped at, so you can resume.
- **Widget snapshot** — the next prayer name, its time, and a city label, so the home-screen widget
  can draw without waking the app.

Prayer times themselves are computed on your device from astronomical formulas. There is no
prayer-times API call containing your coordinates.

## 2. What leaves your device

### 2.1 Place lookups you start

When you tap “use my current location”, or type a city into search, Salah asks the operating system
to translate between coordinates and place names:

- **iOS** — Apple’s location and geocoding services receive the coordinates or the text you typed.
- **Android** — Google’s location services and geocoder receive the same.

This is Apple’s and Google’s service, governed by their privacy policies, not ours. Salah does not
retain the response on our side: the resulting place name is saved only in your device storage. If
you pick a city from the on-device list or enter coordinates manually, no lookup is made.

### 2.2 Crash reports

If Salah crashes or hits an unexpected error, the details are sent to Firebase Crashlytics (Google
LLC) so we can fix them. A report can contain:

- the error message and code stack trace, and which screen the app was on;
- device model, operating system version, available and total storage, and whether the device was
  rooted or jailbroken;
- the app version and build channel;
- a random, install-scoped crash session identifier.

Crash reports are **not** used for analytics, advertising, profiling or anything other than
debugging. We do not attach your name, email, phone number, coordinates or Quran reading data to
them. Google processes and retains this data under its own terms; Crashlytics reports expire
automatically after a limited period.

Because the app has no account, there is no server-side switch to turn this off for one person. If
you do not want crash diagnostics sent, do not install the app, or remove it — uninstalling stops
all transmission immediately. If you would like a specific report removed, email us the details of
the crash and we will ask Google to purge it.

## 3. What we never collect

Salah has no code path that reads or uploads any of the following:

- name, email, phone number, postal address, or any account identifier;
- contacts, calendar, photos, files, microphone, or camera;
- advertising identifiers (IDFA / GAID) — there is no ad SDK to ask for them;
- browsing history, other apps you use, or your location while Salah is closed;
- payment details. Purchases, if and when the app offers a subscription, are handled by Apple and
  Google. We receive only an entitlement flag on your device, never a card number or transaction
  history held on our servers.

## 4. Permissions, and what each one is for

| Permission | Why the app asks |
|---|---|
| Location (while in use) | Calculate prayer times and qibla for where you are. Never stored or sent to us. |
| Notifications | Post adhan and prayer reminders you asked for. |
| Alarms and reminders | Fire the adhan at the exact prayer time rather than minutes late. |
| Run at startup | Reschedule your reminders after the phone restarts. |
| Foreground service / media playback | Play the adhan audio through to the end, including when the screen is off. |
| Ignore battery optimisation (Android) | Some manufacturers kill scheduled alarms; this keeps reminders reliable. |
| Internet | Send crash reports and fetch optional content downloads. |
| Compass / motion sensors | Show qibla direction. Read on-device, never stored or transmitted. |

Every permission is optional in the sense that the operating system lets you revoke it at any time.
Salah keeps working without location: you can enter a city or coordinates manually.

## 5. Content downloads

Where a build of Salah offers the Quran text or recitation audio for offline use, those files are
downloaded from our content host and stored on your device. Like any internet request, the host sees
your IP address, the time of the request and which file was asked for. That access data is not
combined with anything about you, and the downloaded files are never uploaded back.

## 6. Links to other sites

For attribution, Salah can open the websites of Quran text and audio publishers (for example
tanzil.net and clearquran.com) in your normal browser. Once you are there, that site’s own privacy
practices apply. This policy covers Salah — Qibla Quran only.

## 7. Children

Salah is a general-audience worship tool and is often used by families, including children. It
collects no personal information from anyone, child or adult: no account, no contacts, no
advertising identifiers, no analytics. What it does send — crash diagnostics and the place lookups
described above — is functional, not behavioural tracking.

## 8. Where your data is, and for how long

- **On your device:** until you change the setting, uninstall the app, or clear its storage in system
  settings. Deleting the app deletes everything in section 1.
- **With Apple / Google (place lookups):** governed by their policies; we hold no copy.
- **With Google Firebase (crash reports):** retained for a limited period and then expired
  automatically; we can request earlier deletion.
- **Our own servers:** none. There is no database of users to breach, export or hand over, because
  nothing is sent to us.

## 9. Your rights

Depending on where you live (EU/UK GDPR, California CCPA/CPRA, Brazil LGPD, and similar):

- **Access and portability:** everything Salah knows about you is visible in the app’s own settings
  screens. There is no hidden profile to export.
- **Deletion:** uninstalling the app deletes all of it at once. For crash reports, email us and we
  will have them purged.
- **Rectification:** edit your city, method and reminders in the app.
- **No sale or sharing:** we do not sell personal information and do not share it for cross-context
  behavioural advertising. We have never received a government data request, because there is no
  user data to produce.
- **Do Not Track / opt-out signals:** there is nothing to opt out of; the app does not track you
  across sites or apps.

To exercise any right, or if you simply want to ask a question, write to privacy@salah-qibla-quran.app. We answer
within 30 days.

## 10. Security

Salah’s design is the main control: with no account and no user database, the usual failure modes do
not exist. The limited transmissions described above go over TLS. Your local files sit in the
operating system’s app sandbox, protected by device encryption. We cannot recover your data for you
— if you lose the device, so does the data on it, which is also why a device passcode matters.

## 11. Changes to this policy

If the app starts collecting anything new, this page changes first and the effective date at the top
moves. Material additions will also be announced in the app. Older versions are kept in this
repository’s history, so you can always see what the terms were.

## 12. Who to contact

**Sama Business** — publisher of Salah — Qibla Quran.
Privacy questions, deletion or purge requests: privacy@salah-qibla-quran.app.
If you are not satisfied with our answer, you may complain to your local data protection authority.

## Appendix — processors used by the app

| Service | Provider | Purpose | Data involved |
|---|---|---|---|
| Crashlytics | Google LLC (Firebase) | Crash and error reporting | Stack trace, device model, OS and app version, storage state, random crash session id |
| Location / geocoding | Apple (iOS) · Google (Android) | Place-name ↔ coordinate lookups you trigger | Coordinates or the city text you typed |
| App distribution | Apple App Store · Google Play | Delivery, updates, and purchases if enabled | Their own account and purchase data; we see only an entitlement flag |

No analytics, advertising, attribution, push-notification, or user-account service is used.
