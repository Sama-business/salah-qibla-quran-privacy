# Salah — Qibla Quran — public site

Static landing page, privacy policy and terms of service for **Salah — Qibla Quran** (prayer times,
qibla and adhan), published on GitHub Pages.

| Page | URL |
|---|---|
| Home | https://sama-business.github.io/salah-qibla-quran-privacy/ |
| Privacy policy | https://sama-business.github.io/salah-qibla-quran-privacy/privacy/ |
| Terms of service | https://sama-business.github.io/salah-qibla-quran-privacy/terms/ |

⚠ **GitHub Pages is not enabled yet** — both URLs 404 until repo Settings → Pages →
Source: *Deploy from a branch* → `main` / `/ (root)`.

## Layout

| File | Role |
|---|---|
| `index.html` | Landing page (site root). |
| `HOME.md` | Landing page in markdown — the readable source; keep it in step with `index.html`. |
| `privacy/index.html` | The policy users and store reviewers see. |
| `PRIVACY_POLICY.md` | Policy in markdown — source of truth and the raw-file link. |
| `terms/index.html` | The terms of service users and store reviewers see. |
| `TERMS.md` | Terms in markdown — source of truth and the raw-file link. |
| `assets/site.css` | One stylesheet, same-origin, shared by both pages. |
| `.nojekyll` | Serve the files as-is, no Jekyll build. |

Both pages are deliberately dependency-free: no scripts, no remote fonts, no images, no cookies.
A privacy site that phoned home would be the joke.

## Updating

1. Policy: edit `PRIVACY_POLICY.md` **and** `privacy/index.html` so they stay identical — same
   headings, same wording (verified: 16 headings on each side, no drift).
   Landing: edit `HOME.md` **and** `index.html` to say the same things. They are deliberately
   *shaped* differently — the markdown lists the four surfaces as a table, the HTML renders them
   as cards — so compare substance, not markup.
   Terms: edit `TERMS.md` **and** `terms/index.html`. Section 12 (governing law) is rendered with
   the `.todo` style so an unfinished clause is visible rather than buried — keep that.
2. Bump **Effective** in the policy (both files) on any material change, and add a History row here.
3. Push to `main`; Pages republishes within a minute or two.

The policy was written from the actual code, not from a template. Claims that break if someone
adds an SDK:

| Claim in the policy | What would falsify it |
|---|---|
| No analytics, no ad SDKs, no attribution | Adding `firebase_analytics`, AdMob, AppsFlyer, Adjust… |
| Crash reports are the only telemetry | Adding Sentry, Bugsnag, or `firebase_performance` |
| Nothing about you reaches our servers | A backend, a feedback form storing device data, or a support CRM keyed to install data |
| Purchases stay with Apple/Google | Stripe/Paddle direct billing, or a server-side receipt store |
| Location is used on-device only | Sending coordinates to any prayer-times or weather API |

If any of those change, update policy sections 2, 3, 8 and 12 — and the landing page's privacy
summary — before shipping.

## Confirm before store submission

- [ ] **Publisher name** — currently “Sama Business”; must match the Play developer account and the
      App Store Connect vendor name.
- [ ] **privacy@salah-qibla-quran.app** — currently matches the address printed in the app’s
      About & Privacy screen; confirm it receives mail from outside your domain.
- [ ] **Add the policy URL to the app**: `apps/waqt/lib/features/more/privacy_screen.dart` describes
      the practice in prose but has no link. Play requires the store-listing policy URL and the
      in-app link to resolve to the same document — use `/privacy/`, not the site root.
- [ ] **Governing law in the terms is a marked placeholder** — section 12 of `TERMS.md` and
      `terms/index.html` still reads `__________`. Fill it with the jurisdiction of the entity named
      on the Play developer account and App Store Connect before publishing.
- [ ] **Add both URLs to the store consoles**: Play has a dedicated *Terms of service* field, and
      App Store Connect takes the privacy policy URL plus (for subscriptions) the terms link in the
      App Review information. The subscription clauses (section 5) are already written for the
      RevenueCat work in plan 02-03, even though purchases are not live yet.
- [ ] **In-app disclosure is thinner than the policy**: the screen predates Firebase Crashlytics and
      does not mention crash reports. Align it before submission.

## Store declarations this policy supports

**Google Play — Data safety**

| Question | Answer |
|---|---|
| Data collected | *App crashes* (Crashlytics) and *Device or other IDs* (install-scoped crash session id), purpose **App functionality**, not shared, not used for tracking |
| Location | **Not collected** — used on-device; only sent to the OS geocoder when the user looks a place up |
| Encrypted in transit | Yes (TLS) for crash reports |
| Users can request deletion | Yes — uninstall, plus email for a Crashlytics purge |
| Shared for advertising | No |

**Apple — App Privacy “Nutrition Labels”**

| Data category | Linked to you | Used for |
|---|---|---|
| Diagnostics (crash data) | No | App Functionality |
| Location (precise + approximate) | No | App Functionality — declare as collected, because a geocoding lookup occurs |
| Purchases | No | only if subscriptions are enabled later |

Choose **“Data not used to track you.”** “No data collected” would be inaccurate.

**Play Families / target audience:** Crashlytics counts as device telemetry (permitted for children's
apps), but declaring a target audience that includes children also brings you into the Families
content program. General audience (13+) is the simpler compliant position.

## History

| Effective | Change |
|---|---|
| 10 December 2026 | **DRAFT — Phase-7 rewrite, pending owner legal review + merge (PRVCY-04).** Declares the full v1.0 backend surface: public content catalog + delta sync (policy §2.4); signed recitation-media links, per-identity usage counters, 1,000/day issuance limit with 429 + Retry-After, RevenueCat subscription-event journal — subscriber attributes stripped, 24-month rolling retention or account purge — plus rcMappings (§2.6); service logs incl. per-request lines and aggregate error/health lines, 90-day retention (§2.7). §3 payment wording corrected (server-side subscription-event records exist; card details still never received); §8 retention and §9 export scope extended; appendix adds RevenueCat. Terms: §5 event records, §6 fair-use daily media limit, §13 rewritten for account export/deletion/merge. Landing + policy pages carry a data-surface index with HTML anchors for every registry id (drift-checker contract). **Phase-15 reconciliation (10 Dec 2026): Google/Apple-only optional linking (email sign-in not offered in the app), App Check claim removed (deferred), yearly-only subscription with 7-day trial (no lifetime), in-app account tools (More → Account), identity token sent only to our API, downloaded audio excluded from backups. Effective date set to 10 December 2026. Owner legal review, ToS §12 governing law, and GitHub Pages enablement still pending; the promotion gate requires ≥14 days between the effective date and the first prod release tag.** |
| 7 Dec 2026 | Phase-2 account-lifecycle surface (paired with be-salah-qq Phase 2, dev environment): account profile mirror declared (email if chosen, display name if set, sign-in provider list, creation/last-sign-in timestamps — no photo); JSON data export (on demand, never stored); account deletion with 30-day grace window + explicit cancel + daily purge; account merge with immediate source purge. "No hidden profile to export" and "deletion/export scheduled" wording corrected; short version, §2.3, §3, §8, §9, §10 + appendix updated, md + html in sync. Effective date unchanged (same-day refinement of the 7 Dec baseline); full accounts re-publish + store declarations remain the Phase-7 production gate (PRVCY-04). |
| 7 Dec 2026 | Accounts-pivot baseline (paired with be-salah-qq Phase 1): identity now exists — backend auto-provisions anonymous Firebase identities, email sign-in available, Apple/Google + deletion/export scheduled with the account features. "No account" claims corrected; Phase-1 backend surface declared (Hosting endpoints, token-gated /healthz, auth-failure logging without success-side user identifiers). Full accounts rewrite still to come before prod auth enforcement. |
| 6 Dec 2026 | Terms of service added at `/terms/` (`TERMS.md` + `terms/index.html`), written for
      the app as it is: calculations-not-rulings disclaimer, store-handled subscriptions, no account.
      Governing law left as a visible placeholder. |
| 6 Dec 2026 | Site restructured: landing page at the root, policy moved to `/privacy/`; shared `assets/site.css`. Product renamed Waqt → Salah — Qibla Quran and contact moved to privacy@salah-qibla-quran.app. Data practices unchanged. |
| 5 Dec 2026 | First published policy, written from the app's actual behaviour. |

`git log -p` on this repo is the record of what users were told on any given date.

## Notes

- The app has two build environments (`dev`, `prod`) pointing at separate Firebase apps; dev crash
  reports go to the dev app and never mix with production data.
- Pushes to this repo need an identity with write access to the `Sama-business` org — on the
  maintainer's machine that is the personal `github-personal` SSH host alias, not the `gh` token.
