# Salah — Qibla Quran — Privacy Policy

**Application:** Salah — Qibla Quran (iOS and Android)
**Publisher:** Sama Business
**Effective:** 10 December 2026
**Contact:** privacy@salah-qibla-quran.app
**Rendered at:** https://sama-business.github.io/salah-qibla-quran-privacy/privacy/
**Companion document:** [Terms of Service](TERMS.md) — https://sama-business.github.io/salah-qibla-quran-privacy/terms/

> Edit this file and `privacy/index.html` together — the HTML is what users and store reviewers
> see, this markdown is the readable source and the raw-file link.


## The short version

- There is no login wall and no social profile. The app automatically provisions an anonymous identity — a random identifier, not your name (section 2.3). You can optionally link Sign in with Apple or Google from More → Account; email sign-in is not offered in the app. Account tools — data export, guided merge, and deletion with a 30-day grace window — are available in the app. We never learn who you are unless you choose to tell us.
- Your location, settings and worship data are stored only on your device. No server of ours holds them.
- No advertising SDKs, no analytics SDKs, no A/B testing tools, no third-party trackers.
- The only things that leave your device are described below: place-name lookups you trigger, crash reports, content-catalog and audio downloads, the anonymous-identity and account requests to our backend, and subscription events from our payment processor.
- Subscriptions, where offered, are billed by Apple and Google. Our backend keeps a minimal subscription-event journal (section 2.6) — never card details.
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

Crash reporting has no per-person server-side switch today. If
you do not want crash diagnostics sent, do not install the app, or remove it — uninstalling stops
all transmission immediately. If you would like a specific report removed, email us the details of
the crash and we will ask Google to purge it.

### 2.3 Anonymous identity (our backend)

Salah now has a backend (Firebase, Google LLC) that serves app content and health endpoints. The
backend automatically provisions an **anonymous identity** for each app install — a random
identifier created server-side. There is no login wall, and no name or email is required. You can optionally link Sign in with Apple or Google from More → Account; email sign-in is not offered in the app.

The account-lifecycle tools are available in the app (More → Account):

- **Account profile mirror** — a small server-side cache of your authentication record: your
  email address (only if your sign-in provider supplies one), a display name (only if you or your sign-in
  provider set one), the list of sign-in providers on the account, and the account's creation and
  last-sign-in timestamps. Firebase Authentication remains the source of truth; no photo is stored.
- **Data export** — a JSON copy of everything the backend holds about your identity, generated
  on demand and never stored as a file on our servers.
- **Account deletion** — a 30-day grace window: the account stays fully usable until the window
  ends, deletion can be cancelled explicitly at any time during it, and a daily job then purges
  the identity and every server-side record linked to it.
- **Account merge** — if you link a sign-in method that already belongs to another of your
  accounts, the two identities can be merged: records re-point to the account you keep and the
  other identity is purged immediately.

These tools are available in the app (More → Account). You can also email us to exercise export or deletion rights.

The backend's live surface today is small: Hosting endpoints (`/dev/v1`, `/v1`, `/dev/healthz`,
`/healthz`) exist, and `/healthz` is token-gated (it requires a valid identity token).
Authentication **failures** are logged — route, reason, status, latency and environment — for
security monitoring; successful requests are **not** logged with user identifiers. No location,
settings or worship data is sent to or stored on this backend.

### 2.4 Content catalog and sync

The Quran content catalog served by the backend is public: the catalog snapshot, its version
pointer and the change feed between versions can be fetched without an identity token, and no
user identifier is attached to those requests. The app uses them to download and refresh
licensed content. We do not record who fetched the catalog.

### 2.5 Recitation audio — signed media links

Where a build offers recitation audio, the app asks the backend for short-lived download links
(`POST /v1/media/urls`). Each link is a signed URL that expires within 60 minutes and points at
one content file. The request carries your anonymous identity token and the list of recording identifiers you asked for — nothing else. Your identity token is sent only to our backend API — never to the storage host or any third party.

To bound abuse, the backend keeps per-identity **usage counters**: how many links were issued
today (UTC day) and in total, and whether the identity is anonymous or signed-in. The counters
contain no recording identifiers, no URLs and no listening history; apps can neither read nor
write them. A daily limit of **1,000 issued links per identity** applies: when it is reached the
backend refuses further link requests until the next UTC day (HTTP 429 with a `Retry-After`
hint). Re-downloading the same file counts again — the counter measures issuance work, not
listening.

Premium recordings are additionally protected server-side: before a link to a premium recording
is issued, the backend verifies an active subscription entitlement with RevenueCat through a
**read-only** API lookup of the subscriber record (using the same anonymous-subscriber mapping
as section 2.6). No new personal data is stored for this check — the verification result is held
only in server memory for up to 60 seconds. If the entitlement cannot be verified (for example
during a processor outage), premium link requests are temporarily refused; free recordings are
unaffected.

### 2.6 Subscriptions (RevenueCat)

Purchases are handled by Apple and Google — we never see card details. The subscription is a single yearly plan with a 7-day free trial where offered — there is no monthly or lifetime option. Where the app offers a
subscription, our payment processor **RevenueCat** (RevenueCat, Inc.) delivers subscription
events (purchase, renewal, cancellation, refund and similar) to our backend, which stores them
in an append-only **subscription-event journal**.

Each journal row holds the event's factual fields: event type and identifier, product
identifier, store, price and currency as reported, purchase and expiry timestamps, transaction
identifiers, and the app-user identifiers needed to attach the event to your backend identity.
RevenueCat "subscriber attributes" (such as email or display name set there) are **stripped
before storage and never kept**. Rows are kept for a rolling **24-month window, or until your
account is purged — whichever comes first**.

A small server-only mapping table links RevenueCat's anonymous subscriber identifiers to your
backend identity so events land on the right account. Subscription events are recorded to
operate and support the paid features; they are not used for advertising or profiling.

### 2.7 Service logs

The backend writes minimal operational logs: one line per request (route, HTTP status,
latency, environment — no user identifier); authentication-failure lines (route and a reason
category); aggregate error and health lines (component and reason codes — never request
content); aggregate media-issuance and subscription-ingest counters (event kinds,
environment, durations — no identifiers); and aggregate entitlement-verification outcomes
(verified / refused / unavailable category and environment — no identifiers, no subscription
details). Signed URLs and authorization headers are stripped
from anything logged. Logs are retained for **90 days** under the logging provider's default
policy and are used only to operate and protect the service.

## 3. What we never collect

Salah has no code path that reads or uploads any of the following:

- name, phone number, or postal address — and your email address only if you choose email
  sign-in, or a display name only if you or your sign-in provider set one on the account (the
  account mirror of section 2.3; the anonymous identity itself is a random server-generated
  identifier, not personal information we collect from you);
- contacts, calendar, photos, files, microphone, or camera;
- advertising identifiers (IDFA / GAID) — there is no ad SDK to ask for them;
- browsing history, other apps you use, or your location while Salah is closed;
- payment card details. Purchases are handled by Apple and Google through RevenueCat. Our
  backend stores subscription-event records (product, price, currency, transaction identifiers,
  expiry — section 2.6), never card numbers, and it does not build a behavioural profile from
  your purchases.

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
Recitation audio links are signed, short-lived URLs (section 2.5): an expired link stops working and the app requests a fresh one. Downloaded recitation files live in the app’s private storage and are excluded from iCloud and device backups; you can remove them in the app at any time to reclaim space. Downloaded recitation files live in the app’s private storage and are excluded from iCloud and device backups; you can remove them in the app at any time to reclaim space.

## 6. Links to other sites

For attribution, Salah can open the websites of Quran text and audio publishers (for example
tanzil.net and clearquran.com) in your normal browser. Once you are there, that site’s own privacy
practices apply. This policy covers Salah — Qibla Quran only.

## 7. Children

Salah is a general-audience worship tool and is often used by families, including children. It
collects no personal information from anyone, child or adult: no names, no contacts, no
advertising identifiers, no analytics. The anonymous backend identity (section 2.3) is a random
identifier, not a profile. What it does send — crash diagnostics and the place lookups
described above — is functional, not behavioural tracking.

## 8. Where your data is, and for how long

- **On your device:** until you change the setting, uninstall the app, or clear its storage in system
  settings. Deleting the app deletes everything in section 1.
- **With Apple / Google (place lookups):** governed by their policies; we hold no copy.
- **With Google Firebase (crash reports):** retained for a limited period and then expired
  automatically; we can request earlier deletion.
- **Our backend (Firebase):** anonymous identity records — random identifiers plus the small
  account mirror of section 2.3 (email only if your sign-in provider supplies one, display name only if
  set, sign-in provider list, creation/last-sign-in timestamps) — the media usage counters of
  section 2.5 (purged with the account), the subscription-event journal and identity mapping of
  section 2.6 (rolling 24 months or account purge, whichever first), and the service logs of
  section 2.7 (retained 90 days). No location, settings or worship data. Exports are generated
  on demand and not stored. Deletion keeps the account usable for a 30-day grace window, then a
  daily job purges the identity and all linked records. The in-app tools (More → Account) perform export and deletion; you can also email us.
- **With RevenueCat (subscriptions):** the journal above is our copy; RevenueCat's own
  processing and retention are governed by its privacy policy.

## 9. Your rights

Depending on where you live (EU/UK GDPR, California CCPA/CPRA, Brazil LGPD, and similar):

- **Access and portability:** everything Salah knows about you is visible in the app’s own settings
  screens. The account export (a JSON copy of your identity records, media usage counters and the subscription-journal rows linked to your account) is available in the app (More → Account); you can also email us and we will provide it.
- **Deletion:** uninstalling the app deletes all on-device data at once. For the anonymous
  backend identity and crash reports, email us and we will have them purged. In-app account deletion (30-day grace window, explicit cancel, then full purge) is available in More → Account.
- **Rectification:** edit your city, method and reminders in the app.
- **No sale or sharing:** we do not sell personal information and do not share it for cross-context
  behavioural advertising. We have never received a government data request.
- **Do Not Track / opt-out signals:** there is nothing to opt out of; the app does not track you
  across sites or apps.

To exercise any right, or if you simply want to ask a question, write to privacy@salah-qibla-quran.app. We answer
within 30 days.

## 10. Security

Salah’s design is the main control: data minimisation comes first — the backend holds only
anonymous identity records and the minimal account mirror of section 2.3, not a profile
database. The limited transmissions described above go over TLS. Your local files sit in the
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
| App distribution | Apple App Store · Google Play | Delivery, updates, and purchases if enabled | Their own account and purchase data; card details never reach us |
| Firebase Authentication & backend hosting | Google LLC (Firebase) | Anonymous identity, account lifecycle (mirror, export, deletion, merge — section 2.3), token-gated content/media/health endpoints, usage counters, service logs | Random anonymous user id; account mirror (email only if your sign-in provider supplies one, display name only if set, sign-in provider list, creation/last-sign-in timestamps); media usage counters (no recording ids); service logs (no user identifiers on successful requests) |
| RevenueCat | RevenueCat, Inc. | Subscription purchase processing and event delivery (section 2.6) | Store transaction and subscription event data; app-user identifiers; subscriber attributes stripped before we store anything |

Firebase Authentication provides the anonymous identity described in section 2.3. No analytics,
advertising, attribution, or push-notification service is used.
