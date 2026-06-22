# FinPOS — case study

> A spending tracker that reads your bank's push notifications **on the device** and never sends a
> byte anywhere. Privacy isn't a setting here — it's the architecture.

**Type:** consumer Android utility (fintech) · **Platform:** Android · **Status:** POC → Google Play
internal · **Live:** [store & privacy](https://drdanila.github.io/finpos-store/)

## The problem
Spending trackers want your bank login (Plaid-style) or your data. In Ukraine the big banks
(monobank, Privat24, ПУМБ) don't expose open banking to third parties — so the integration path is
broken — and users are wary of handing their finances to an app, so the **trust** is broken too.

## The insight / positioning
Your bank already tells you about every transaction — in the **notification**. Read *that*, locally,
and you need no bank API, no login, no server. **Privacy-by-construction becomes the product**, not
a compliance checkbox: this is the tracker that *can't* leak your data — and you can verify it in
the permission list.

## Tech stack — and why exactly this
| Layer | Choice | Why this, specifically |
|---|---|---|
| App | **Kotlin + Jetpack Compose + Material 3**, single module | Native is mandatory — the whole product rides on a system-level Android capability. |
| Capture | `NotificationListenerService` | The one path to transactions that needs **no** per-bank API deal; works across banks that have no public API. |
| Store | **Room**, local only | The database never leaves the phone. |
| Parsing | **pure Kotlin** (`parser-core`, zero Android imports) | The parser decides what lands in the DB — so it's isolated and unit-tested as plain JVM code, no device needed. |
| Network | **none — no `INTERNET` permission** | The app *physically cannot* exfiltrate; `allowBackup=false` keeps the data out of cloud backup. |

## The architecture decision that matters most — *remove the ability to betray the user*
The strongest privacy promise isn't a policy — it's an app with **no networking code that doesn't
even request the `INTERNET` permission**, so leaking data is *impossible*, not merely *disallowed*.
That one constraint cascades through everything: no backend, no analytics, no third-party SDKs, no
data-liability surface — and a claim the user can confirm themselves. It's a **positioning decision
enforced in the manifest.**

## Core features
- One permission (Notification access), with an in-app rationale + shortcut to settings.
- Captures monobank, Privat24 / ПриватБанк, ПУМБ, Google Pay / Wallet.
- **Raw log** of every captured notification — the ground truth for real-world formats.
- Best-effort parse → amount, currency, merchant, masked card, source bank, confidence.
- Dedup between a bank charge and its Google Pay echo.
- Local spending summary; "clear database" wipes everything on explicit confirmation.

## Monetization strategy
The privacy architecture **constrains** monetization on purpose — and that constraint *is* the
brand:
- **No server-dependent subscriptions, no ads, no data sale** — each would break the promise.
- **One-time "Pro" unlock** (local in-app purchase): categories & budgets, export, a home-screen
  widget, more banks. A paid unlock fits an audience that is paying *for* privacy.
- **"Pay what you want" / donation** as an alternative that matches the trust-first ethos.
- **Distribution realism (the marketer lens):** notification-access apps that read *financial* data
  face Google Play's restricted-permission review and can be rejected — so the plan carries a
  **direct signed-APK sideload** fallback, and the public store page hosts the privacy policy +
  builds. Knowing the channel risk up front *is* part of the strategy.

## What's designed for the future
- More banks + smarter parsers — driven by the raw-log corpus from real devices.
- Budgets / categories analytics, CSV export, a home-screen widget.
- Optional **user-controlled** encrypted backup (still no vendor cloud) — more utility without
  breaking the promise.
- Honest platform boundary: iOS has no equivalent notification listener, so it isn't a quick port —
  documented, not hand-waved.

## What this case shows
- **Architect** — enforced the core guarantee in the manifest (no `INTERNET`); isolated the parser
  as pure, testable code.
- **Engineer** — a system-integration POC validated on **real hardware** (the only place the core
  question can be answered), not on a green build.
- **Product** — found the path (notifications) that routes around a missing open-banking ecosystem.
- **Marketer** — made privacy the paid value prop, chose a monetization model that doesn't
  contradict it, and planned for the real distribution/regulatory risk instead of being surprised
  by it.
