# CalorieSnap — case study

> Photograph a meal, get its nutrition. A consumer AI health app that turns a phone camera into a
> calorie + macro tracker — without the manual logging that kills retention in every other tracker.

**Type:** consumer mobile + web (B2C, with a B2B2C coach layer) · **Platforms:** iOS · Android ·
installable PWA · **Status:** live (App Store · Google Play) · **Live:**
[caloriesnapapp.web.app](https://caloriesnapapp.web.app)

## The problem
Calorie tracking *works* — and almost nobody sticks with it, because manual food logging is slow
and tedious. The drop-off is a **friction** problem, not a motivation problem. CalorieSnap removes
the friction: point the camera at the plate, get calories and macros in seconds.

## Positioning
Not "another database you search." The **camera is the input**. The wedge is *speed-to-log*; the
moat is a number you can trust that you didn't have to type.

## Tech stack — and why exactly this
| Layer | Choice | Why this, specifically |
|---|---|---|
| App | React + TypeScript + Vite (PWA), wrapped with **Capacitor** for iOS + Android | One codebase ships **three** targets (web · iOS · Android). Solo-built — native-per-platform would triple the work for no user-visible gain. |
| Vision | **Claude**, server-side, in two passes (validate-it's-food → analyze) | A frontier multimodal model beats owning a custom food classifier: no dataset to maintain, broad coverage on day one. *Use existing models before custom training.* |
| Backend | **Express on Cloud Run** as a thin LLM proxy | Keeps the API key server-side, lets me normalize/clamp the model's output **before** it touches user data, and scales to zero for cost. |
| Data / auth | **Firebase** (Auth, Firestore, Storage, Hosting) | Fastest path to a secure, owner-scoped backend for one developer — no servers to babysit. |
| Health | Apple Health / Health Connect (opt-in) | Pull weight/activity to personalize targets without manual entry. |

## The architecture decision that matters most — *the LLM never invents a number*
Health numbers must be **reproducible and trustworthy**. So the deterministic core — daily calorie
and macro targets — is a **locked, pure function** (Mifflin-St Jeor + fixed activity multipliers +
goal correction), unit-tested, and the LLM is **forbidden from producing calculated values**. The
model only *reads* the meal and *explains*; the server returns measured values; a pure service
computes the targets. **The model proposes, deterministic code disposes.** That single rule is what
makes the product safe to trust — an engineering decision and a product decision at once.

*Other deliberate calls:* business logic lives only in services (never the UI); the server
clamps/normalizes every model response before it's persisted; staging and production are split so
experiments never touch real users.

## Core features
- Photo / gallery → AI nutrition analysis (calories, macros, confidence band).
- **Deterministic** personalized daily calorie + macro targets from the user's profile.
- Meal history, daily stats, streaks.
- Google / Apple sign-in · RU / EN / UK · PWA install · Health sync.
- **Coach portal (B2B2C):** trainers refer clients by link (the link *is* consent), set targets
  that override the client's goal, and track adherence + check-ins — cross-user access mediated by
  the server via role claims, never opened up in the database rules.

## Monetization strategy
Two engines, deliberately layered:

1. **Consumer freemium → subscription (B2C).** Free: a few scans/day + today's totals. **Pro**
   (monthly / annual): unlimited scans, full history & trends, macro targets, health sync, meal
   planner. Pricing tracks the category anchor (~$5–10/mo, annual discount). The paywall sits at
   the moment of *proven* value — after the first few "it just knew" scans — not at signup.
2. **Coach SaaS (B2B2C) — the real leverage.** Trainers pay per seat to manage clients (targets,
   plans, adherence, check-ins): higher-LTV, stickier revenue, and the **cheapest acquisition
   channel there is** — every coach brings their own clients through a referral link. A built-in
   growth loop instead of paid CAC.
3. **Later:** affiliate revenue on the meal planner's shopping list (one-tap grocery order).

## What's designed for the future
- **Weekly meal planner** (built) → **one-tap grocery order** (planned) = a transactional revenue
  surface on top of the subscription.
- **Dynamic TDEE** from measured activity (opt-in) — targets that adapt to real movement, beyond
  the static formula.
- Barcode / nutrition-label mode, restaurant-menu mode, Apple Watch quick-log, more languages.
- The coach layer extends toward clinics & nutritionists (white-label).

## What this case shows
- **Architect** — a locked deterministic core fenced off from the probabilistic model; clean
  UI → service → data layering; split environments.
- **Engineer** — one React/Capacitor codebase → three platforms; an LLM proxy that normalizes
  before persistence; CI to App Store + Google Play.
- **Product** — solved the *real* problem (logging friction); put the paywall at proven value;
  built a consent-first B2B2C coach loop.
- **Marketer** — turned the B2B coach feature into the acquisition channel, and lined up a
  transactional (grocery) revenue surface beyond subscriptions.
