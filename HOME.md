# Salah — Qibla Quran

Prayer times, qibla and adhan — for the diaspora, without the surveillance.

Rendered as the site root: https://sama-business.github.io/salah-qibla-quran-privacy/
Source of the same page: `index.html` (keep the two in step).

The site also publishes the [privacy policy](PRIVACY_POLICY.md) at `/privacy/` and
[terms of service](TERMS.md) at `/terms/`.

## What the app is

Salah calculates the five daily prayers for your location, points you toward the qibla, and plays
the adhan on time — in English, for Muslims living outside the Muslim world and for English-speaking
users in Singapore, Malaysia, Indonesia and Thailand. Times are computed on your device from
astronomical formulas; there is no prayer-times server call carrying your coordinates.

No ads. No required sign-up — the backend identity is anonymous unless you choose to link Apple or Google.
No analytics SDK, no advertising identifier, nothing sold or shared for advertising.

## Screens

| Surface | What it does |
|---|---|
| **Today** | Prayer list with the next prayer counted down, twelve calculation methods shown with the adjustments that differ between them |
| **Adhan** | Scheduled to the minute, played through to the end where the platform allows it, never over audio you are already listening to |
| **Qibla** | Compass direction from your saved location, calculated on the device |
| **Widgets** | Next prayer on the home and lock screen; the snapshot it reads is written to your device only |

## Privacy

Your location, settings and reading position never leave the device. What does leave it is
described in the policy: the place-name lookup you trigger (handled by Apple or Google), crash
reports (Firebase Crashlytics), content-catalog and audio downloads, the anonymous backend
identity and account tools (export, deletion with a 30-day grace window, merge), and subscription
events from our payment processor. No ads, no analytics SDKs, no trackers.

- **Privacy policy:** [/privacy/](PRIVACY_POLICY.md) — effective 10 December 2026
- **Terms of service:** [/terms/](TERMS.md) — effective 10 December 2026
- **Data contact:** privacy@salah-qibla-quran.app
- **Publisher:** Sama Business

## Data-surface index (registry anchors)

This index maps the machine-readable data-surface registry maintained with the backend source
code to the sections of the privacy policy that describe each surface. The HTML landing page
carries these ids as HTML anchors so automated checks can verify every registered surface
stays documented.

| Registry id | What it is | Policy section |
|---|---|---|
| `users` | Account mirror (server-side cache of your authentication record) | §2.3 |
| `users.email` | Email address — only if your sign-in provider supplies one (the app offers Apple and Google, not email sign-in) | §2.3 |
| `users.displayName` | Display name — only if you or your provider set one | §2.3 |
| `users.providerIds` | Sign-in provider list | §2.3 |
| `users.createdAt` | Account creation timestamp | §2.3 |
| `users.lastSignInAt` | Last sign-in timestamp | §2.3 |
| `users.deletionScheduledAt` | Deletion grace-window marker | §2.3 |
| `users.mergedInto` | Merge pointer (records re-point to the account you keep) | §2.3 |
| `account-profile` | Account profile endpoint | §2.3 |
| `account-export` | Data export endpoint (JSON, on demand, never stored) | §2.3 |
| `account-deletion` | Account deletion endpoint (30-day grace, explicit cancel) | §2.3 |
| `account-merge` | Account merge endpoint | §2.3 |
| `account-lifecycle-log` | Account-lifecycle log lines | §2.7 |
| `auth-rejection-log` | Authentication-failure log lines | §2.7 |
| `observability-logs` | Request, service-error and entitlement-verification log lines | §2.7 |
| `healthz` | Token-gated health endpoint | §2.3 |
| `protected-stub` | Token-gated endpoint placeholder | §2.3 |
| `quran-catalog-content` | Public content catalog, pointer and change feed | §2.4 |
| `media-dev` | Recitation media storage (development environment) | §2.5 |
| `media-prod` | Recitation media storage (production environment) | §2.5 |
| `media-delivery` | Signed media links, usage counters and server-side entitlement verification | §2.5 |
| `subscription-events` | Subscription-event delivery from RevenueCat | §2.6 |
| `rcEvents` | Subscription-event journal (24-month rolling window or purge) | §2.6 |
| `rcMappings` | RevenueCat anonymous-id ↔ backend-identity mapping | §2.6 |

This site loads no third-party scripts, fonts or images and sets no cookies.
