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
- The only things that leave your device are described below: place-name lookups you trigger, crash reports, content downloads, and the anonymous-identity requests to our backend.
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

## 3. What we never collect

Salah has no code path that reads or uploads any of the following:

- name, phone number, or postal address — and your email address only if you choose email
  sign-in, or a display name only if you or your sign-in provider set one on the account (the
  account mirror of section 2.3; the anonymous identity itself is a random server-generated
  identifier, not personal information we collect from you);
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
your IP address, the time of the request and which file was asked for. That access data is not combined with anything about you, and the downloaded files are never uploaded back. Recitation audio links are signed, short-lived URLs: an expired link stops working and the app requests a fresh one. Downloaded recitation files live in the app’s private storage and are excluded from iCloud and device backups; you can remove them in the app at any time to reclaim space.

### Quran catalog content

The backend publishes a **Quran catalog** — the list of surahs, reciters, text editions and
recitations the app can download, filtered to content we have the rights to distribute. Two
endpoints serve it:

- **Catalog pointer** (`/v1/catalog/current`) — tells the app which catalog version is current.
  It requires the app's anonymous identity token, like the health endpoint. The answer is the
  same for everyone: the token is an admission check, not a personalisation input. For speed,
  the answer may be cached at the network edge for up to 60 seconds **per token** — never
  shared between different installs — so a sign-out or token expiry can take up to a minute
  to be noticed on this one endpoint. Nothing about you is stored in that cache.
- **Catalog snapshot** (`/v1/catalog/{version}.json`) — the catalog itself, a public, immutable
  file served through the content-delivery network. It contains only content metadata (titles,
  identifiers, file checksums, distribution rights status) — **no personal data**. Each version
  is kept permanently so an app that downloaded it can always re-verify its bytes; corrections
  are published as new versions, and the pointer simply moves.

The catalog's server-side records (which version is current, per-version checksums and storage
generations) contain no personal data and are not linked to any identity.

### Media delivery

Where a build of Salah offers recitation audio for download, the backend controls how download
URLs are handed out:

- **Download URL mint** (`POST /v1/media/urls`) — a token-gated endpoint that checks distribution
  rights live and returns short-lived signed download URLs for the requested recordings. It is request-scoped: neither the request nor the URLs it returns are stored. Your identity token is sent only to our backend API — never to the storage host or any third party.
- **Per-account download counters** — to bound abuse we keep a small usage counter per account:
  the UTC day the daily counters belong to, media objects and mint requests today, lifetime
  objects and requests, and the identity class (anonymous or signed-in) of the last mint.
  **No recording identifiers are stored in these counters.** They are backend-only (the app can neither read nor write them), kept while the account exists, and deleted with it. A daily limit of 1,000 issued objects per identity applies: beyond it the backend refuses further link requests until the next UTC day (HTTP 429 with a Retry-After hint).
- **Operational logs** — mint monitoring log lines carry only event, reason,
  outcome and environment. No user identifier, URL or token appears in them. They are kept for
  the Cloud Logging default of 90 days.
- **Rights-rotation records (non-personal)** — when distribution rights change, operational
  quarantine records (object hash, recording id, rotation timestamps) and a single catalog
  mutation-lock document coordinate the rotation. They contain no personal data and are not
  linked to any identity. Quarantine records are kept until 24 hours after their not-before
  time, then removed by an operator-run purge command; there is no automatic expiry yet. The
  lock is one document, overwritten per use and deleted on release.

## Subscription Event Journal

### What we collect

The subscription is a single yearly plan with a 7-day free trial where offered — there is no monthly or lifetime option. When a subscription event occurs (purchase, renewal, trial conversion, cancellation, refund, or transfer), our payment processor (RevenueCat) notifies our backend. For each event we store a journal record containing only:

- **Event identifiers and timing** — the event's unique id, its type, the
  provider's event timestamp, and the time our server received it.
- **Account identifiers** — the app user id attached to the event (your Salah
  account id, or RevenueCat's anonymous identifier before you sign in), the
  original app user id, and any RevenueCat anonymous alias ids involved in a
  transfer. These are used solely to attribute the event to your account.
- **Purchase details** — product identifier, subscription period type, store
  (App Store / Play Store / etc.), provider environment (sandbox/production),
  price and currency, transaction identifiers, purchase and expiration times,
  storefront country, offering id, and renewal number.
- **Lifecycle reasons and flags** — cancellation reason, expiration reason,
  family-share flag, and derived flags (refund, trial start, trial conversion).
- **Entitlement identifiers** attached to the event (journaled for record
  completeness only — they never gate access decisions in this backend).

### What we NEVER collect

- **Subscriber attributes are never stored.** RevenueCat events can carry a
  `subscriber_attributes` object (email, advertising identifiers such as
  `$email` / `$idfa`, and other custom attributes). Our backend strips this
  object — at every nesting depth — **before** anything is written, including
  from the raw event copy described below.

### Bounded raw event copy

For debugging and replay we keep a bounded copy of the event JSON (minus
subscriber attributes), capped at 65,536 characters. Events larger than the
cap are reduced to the whitelisted fields above instead of a truncated blob.

### Retention

Journal records are kept for a **24-month rolling window** from the time our
server received the event. **Deleting your account removes all of your journal
records immediately** (after the standard 30-day deletion grace period),
whichever comes first. Records not yet attributable to an account (anonymous
purchases) are removed by the same 24-month window.

### How events arrive

Events arrive at a server-to-server webhook endpoint authenticated by an
HMAC-SHA256 signature over the exact request bytes, with a ±5-minute timestamp
tolerance. Forged, tampered, or stale deliveries are rejected and nothing is
stored. There is **no user-facing surface** for this endpoint. In v1.0 the
endpoint processes synthetic (test) deliveries only; live store registration
is a later, owner-controlled step.

### Logging discipline

Webhook processing logs contain only event names, environment, routing bucket,
event type, reason tags, and counts — **never** your user id, app user id,
event payload, or signature values.

## Purchase-Link Mapping

### What we store

So that purchases follow you across devices and reinstalls, we keep a small
link record for each RevenueCat anonymous identifier involved in your
purchases. Each record contains only:

- **The RevenueCat anonymous identifier** — used as the record's key. This is
  a random id generated by the RevenueCat SDK on a device before you sign in;
  it is not your email, name, or any device hardware identifier.
- **Your Salah account id (Firebase UID)** — the account the anonymous
  identifier is linked to. When you sign in on a new device, or a purchase is
  transferred, the link is updated so the most recent authoritative event
  wins; the full history remains in the subscription event journal.
- **A link timestamp** — when our server last derived or refreshed this link.
- **A source event reference** — the journal event id that produced the
  current link, for audit purposes only.

### Why we store it

Purchases made before you sign in (or on another device) are attributed to
your account once RevenueCat reports the link, so your purchase history is
complete in account exports and support lookups.

### Retention and access

Link records are kept **until you delete your account or accounts are
merged** — they are exempt from the 24-month journal window. They are
server-only: no client app can read or write them. Deleting your account
removes your link records **and** the journal records they point to,
immediately after the standard deletion grace period.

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
  set, sign-in provider list, creation/last-sign-in timestamps) — and authentication-failure logs
  (route, reason, status, latency, environment; retained 90 days). No location, settings or
  worship data. Exports are generated on demand and not stored. Deletion keeps the account
  usable for a 30-day grace window, then a daily job purges the identity and all linked records;
  the in-app tools (More → Account) perform export and deletion, or you can email us.

## 9. Your rights

Depending on where you live (EU/UK GDPR, California CCPA/CPRA, Brazil LGPD, and similar):

- **Access and portability:** everything Salah knows about you is visible in the app’s own settings
  screens. The account export (a JSON copy of your identity records) is available in the app (More → Account); you can also email us and we will provide it.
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
| App distribution | Apple App Store · Google Play | Delivery, updates, and purchases if enabled | Their own account and purchase data; we see only an entitlement flag |
| Firebase Authentication & backend hosting | Google LLC (Firebase) | Anonymous identity, account lifecycle (mirror, export, deletion, merge — section 2.3), token-gated content/health endpoints | Random anonymous user id; account mirror (email only if your sign-in provider supplies one, display name only if set, sign-in provider list, creation/last-sign-in timestamps); auth-failure logs (no user identifiers on successful requests) |

Firebase Authentication provides the anonymous identity described in section 2.3. No analytics,
advertising, attribution, or push-notification service is used.
