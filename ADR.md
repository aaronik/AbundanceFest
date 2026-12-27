# Architecture decision records

## 2026-12-27 — Isolated local, staging, and production environments

**Decision:** Use local emulation with synthetic seed data, a resettable deployed staging environment on a stable URL, and production. Staging and production have separate D1 databases, private R2 buckets, OAuth configuration, secrets, and Stripe environments (test in staging, live in production). Staging sends email only to allowlisted test inboxes. Local development must not default to live services. Seed and reset commands must refuse production and use credentials without production access. Apply and test migrations in staging first.

**Why:** Rehearse checkout, QR delivery and scanning, and volunteer/vendor workflows without charging customers, notifying real users, or exposing their records.

## 2026-12-27 — Stable npm commands, typed configuration, and declarative infrastructure

**Decision:** Keep developer and CI commands behind maintained `npm run` targets. Use Cloudflare’s newer [`cf` CLI](https://developers.cloudflare.com/cf/) for supported tasks, with a pinned project dependency. Keep Wrangler behind the npm scripts only where required.

Keep common non-secret settings in `config/common.ts` and one explicit override file each in `config/local.ts`, `config/staging.ts`, and `config/production.ts`. Use `cloudflare.config.ts` as the typed entry point and select an environment with `--mode`. Require an explicit deployment target and keep secrets out of Git and generated public assets.

Expose `npm run deploy:staging` and `npm run deploy:production` as explicit targets backed by one shared deployment script. It should validate configuration, run checks, build, apply the target's versioned D1 migrations, deploy, and smoke-test. Use the same targets in CI, with approval for production. Don't make application deploys implicitly change infrastructure.

**Infrastructure:** Use OpenTofu across all environments. Share modules and use the `cloudflare/cloudflare` provider for deployed resources such as D1, R2, and DNS. Keep local development on emulated resources with no live provisioning. Use separate staging and production state, with controlled access and locking. Validate provider support in staging before applying production changes. Review infrastructure plans and apply separately. Never let both OpenTofu and the app deploy own the same resource settings; document any provider setup that must remain manual.

**Why:** A reproducible setup and one deploy entry point keep everyday development simple while making production changes explicit and reviewable.

## 2026-12-27 — Publish gallery images as static assets from R2

**Decision:** Keep gallery source images in an R2 bucket separate from vendor paperwork. Use a versioned manifest to select approved image versions and fetch optimized images into the Worker’s static assets at build time. Cloudflare serves published gallery images directly as static assets, not from R2. An upload alone does not update the live site; publishing requires a successful build and deploy.

**Why:** Keep gallery binaries out of Git and avoid visitor-facing R2 reads while keeping each deploy reproducible. The tradeoff is that admin uploads cannot appear on the public site instantly.

**Admin workflow:** Admins can preview uploads before publishing. **Publish gallery** checks admin permissions, snapshots the approved image manifest, and starts a Worker build and deploy from the currently deployed code revision. This workflow reuses the build and upload steps but does not run database migrations or apply infrastructure changes. Show publishing, published, or failed status; keep the existing deployment live if publishing fails.


## 2026-12-27 — Launch ticketing, checkout, and privileged access

**Decision:** Offer a 3-day pass and one pass for each individual day. Use connected gate scanners and enforce one check-in per ticket per valid festival day. No refund, transfer, or check-in override workflows at launch. Stripe handles payment and merch shipping details, and also accepts donations; automatic tax is off for the MVP. No attendance caps or ticket inventory reservations at launch.

**Access:** Request email from Google and Facebook at sign-in. No required second factor at launch. Admins assign roles with checkboxes in a user list sorted with privileged users first. Server-side role assignments, not provider email addresses, authorize access.


## 2026-12-27 — One Cloudflare Worker with Static Assets

**Decision:** Replace Pages and Pages Functions with one Worker per deployed environment that ships the static Astro output and backend together. Use static-first routing. Public HTML, CSS, JavaScript, and images are served directly by Cloudflare without invoking Worker code or consuming Worker request quota. Do not enable `run_worker_first` globally; use narrowly scoped routing only where server code is required. Never ship private files or personalized data as static assets; enforce access on protected routes.

**Why:** One same-origin deployment keeps auth and API routing simple, preserves direct static delivery, and gives the backend searchable logs through Workers Observability. Gallery publishing still builds and deploys from the live code revision without running database migrations or modifying infrastructure.

## 2026-12-27 — Free-tier failure handling and diagnostics

**Decision:** Keep the static site usable during backend quota failures. Explain the affected action and next step to users without exposing provider errors. Give admins the confirmed service and limit, correlation reference, and known reset timing; log the same context for catchable failures. Use provider diagnostics when requests are rejected before code runs. Maintain the incident runbook in `AGENTS.md` and verify the degraded experience by simulating failures in staging.

## 2026-12-27 — In-person cash sales and donations

**Decision:** Authorized gate staff record cash ticket sales and standalone cash donations directly in the app, separately from Stripe transactions. Staff enter the actual variable price per cash ticket. Gate staff authenticate; walk-up buyers do not need an account. Keep ticket sales and donations distinct for reconciliation. Online purchases still require a signed-in buyer and Stripe Checkout.

## 2026-12-27 — Site-managed merchandise and protected Web master

**Decision:** D1 owns merchandise listings, prices, ownership, and stock; R2 holds product images, independently of gallery publishing. Merchants may manage only their own items. Stripe remains the hosted payment and shipping-details provider; do not build site-managed shipping rules for the MVP. This supersedes the Stripe-backed merch catalog. Existing participation forms and vendor operations stay outside the app; Vendor remains a placeholder role, with no on-site paperwork or booth-fee flow at launch.

**Access:** The initial Web master is Aaron Sullivan. Bind the role in server-side code configuration to his confirmed stable OAuth account identifier, not the returned email address. The Web master always has admin access; the admin UI cannot assign or revoke Web master or remove its effective admin access, and API requests cannot bypass that rule. Ordinary admins can grant and remove ordinary admin access. The Web master maintains public editorial content outside the gallery through code changes.

**Why:** The app needs to enforce listing ownership and stock independently of the payment provider. A stable provider account identifier keeps privileged access tied to the intended account if an email changes or is reassigned.

## 2026-12-27 — Google-only sign-in at launch

**Decision:** Supersede the earlier Google-and-Facebook plan. Offer only Google sign-in at launch. Associate the internal user ID with a unique pair of provider (`google`) and provider account identifier (Google `sub`). Request email for contact and display, never as an identity or authorization key. Bind the Web master grant to Aaron’s confirmed Google `sub` in server-side code configuration. Defer Facebook, other providers, and cross-provider account linking.

**Why:** Avoid account-linking complexity at launch without tying tickets or role assignments to an email address or closing the door to additional providers later.

## 2026-12-27 — Worker runtime bindings and deployment credentials

**Decision:** Keep staging and production runtime values in Cloudflare Workers Variables and Secrets, separate from Git, OpenTofu state, and GitHub’s deployment credentials. The server reads `WEB_MASTER_GOOGLE_SUB` from a protected Worker binding; this supersedes hardcoding the identifier in source configuration. The grant remains infrastructure-controlled, not editable by app admins, and fails closed if unset. CI holds the Cloudflare deploy token. Gallery publishes preserve existing runtime bindings and do not manage secrets or apply infrastructure changes. See the README for the planned binding names and setup locations.

## 2026-12-27 — Wristband admission, merchant checkout, and MVP volunteer scope

**Decision:** Give cash ticket buyers custom wristbands as physical proof of admission; gate staff record the ticket type and cash price, but wristband entry does not require a digital scan. Keep the existing QR check-in for online tickets.

**Merchandise:** Merchants configure product option lists and stock per sellable variant. Use an on-site cart and Stripe-hosted payment. Allow optional merchant contributions and zero base prices for pay-what-you-want listings. Proceeds go to the merchant with no festival commission, subject to processor fees. Stripe merchant onboarding and mixed-merchant checkout grouping still need to be decided.

**Volunteers:** Defer shift management. Keep private crew information in the launch portal and list shifts as a potential expansion.

## 2026-12-27 — One festival Stripe account and manual merchant payouts

**Decision:** All online payments go to Abundance Fest’s configured Stripe account. A cart can contain items from multiple merchants and uses one Checkout payment. Attribute verified sale lines and merchant contributions to the merchant in D1. Merchants see only their own sales; admins see all sales. Organizers reconcile and distribute merchant proceeds manually without a festival commission. Separate merchant payment targets and automated payouts are a potential expansion, not an MVP dependency.

## 2026-12-27 — One-time QR redemption and wristbands for all attendees

**Decision:** Supersede per-day QR check-in. Gate staff redeem each online QR once for the entire festival, including three-day passes. The backend records first arrival and redemption time atomically. Gate staff hand the attendee a wristband covering the ticket’s valid days. Cash buyers receive a wristband after their sale is recorded, without scanning. For everyone, the wristband is proof of admission after issuance; entry and re-entry do not require another QR scan.
