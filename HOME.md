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

No ads. No required sign-up — the backend identity is anonymous unless you choose to link Apple or Google. No analytics SDK, no advertising identifier, nothing sold or shared for advertising.

## Screens

| Surface | What it does |
|---|---|
| **Today** | Prayer list with the next prayer counted down, twelve calculation methods shown with the adjustments that differ between them |
| **Adhan** | Scheduled to the minute, played through to the end where the platform allows it, never over audio you are already listening to |
| **Qibla** | Compass direction from your saved location, calculated on the device |
| **Widgets** | Next prayer on the home and lock screen; the snapshot it reads is written to your device only |

## Privacy

Your location, settings and reading position never leave the device. What does leave it is described in the policy: the place-name lookup you trigger (handled by Apple or Google), crash reports (Firebase Crashlytics), content-catalog and audio downloads, the anonymous backend identity and account tools (export, deletion with a 30-day grace window, merge), and subscription events from our payment processor. No ads, no analytics SDKs, no trackers.

- **Privacy policy:** [/privacy/](PRIVACY_POLICY.md) — effective 10 December 2026
- **Terms of service:** [/terms/](TERMS.md) — effective 10 December 2026
- **Data contact:** privacy@salah-qibla-quran.app
- **Publisher:** Sama Business

This site loads no third-party scripts, fonts or images and sets no cookies.
