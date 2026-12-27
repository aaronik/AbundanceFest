# Abundance Fest

The public festival site, storefront, and portal for attendees, merchants, and festival staff. This repository documents the planned launch; it does not yet contain the app.

- [SPEC.md](SPEC.md) — detailed product requirements, role permissions, and launch verification.
- [ADR.md](ADR.md) — architecture decisions and their rationale.
- [AGENTS.md](AGENTS.md) — repository instructions and the troubleshooting runbook.
- [PROMPT.md](PROMPT.md) — original creative brief.

## Launch features at a glance

- **Public festival site:** Home, Donate, Our Vision, Get Involved, Tickets, Lineup, Merch, and Gallery. Initial content and photography come from the existing Wix site.
- **Sign-in and tickets:** Google sign-in, four ticket types, Stripe Checkout, and downloadable QR tickets in **My Tickets**.
- **Gate tools:** Mobile camera scanning with permission recovery, manual ticket lookup, and one-time QR redemption. All attendees receive wristbands. Staff can also record variable-price cash sales and cash donations.
- **Merch and donations:** Merchant-managed listings, variants and stock, a site cart, and pay-what-you-want options. One festival Stripe account takes online payments; organizers distribute merchant proceeds and handle fulfillment outside the app.
- **Festival portal:** Private volunteer information, role management, gallery publishing, sales reporting, and site issue reports from users with a non-attendee role.
- **Operations:** Friendly errors for visitors, detailed quota diagnostics for admins, and searchable backend logs. See [the spec’s degraded-service requirements](SPEC.md#free-tier-limits-and-degraded-service).

## Roles

Everyone who signs in can use attendee features. Staff roles can be combined; the backend enforces permissions and record ownership.

| Role | What they can do |
| --- | --- |
| Attendee | Make purchases and see their own orders and tickets. |
| Volunteer | View private crew information. |
| Vendor | Placeholder; vendor operations stay outside the app. |
| Performer | Placeholder for performers, teachers, and speakers. |
| Merchant | Manage their own listings, photos, prices, and stock; see only their own sales and contributions. |
| Gate staff | Redeem online tickets, look up tickets, issue wristbands, and record cash sales and donations. |
| Site admin | Assign roles (including ordinary admin), publish the gallery, review issue reports, and see all sales. |
| Web master | Deployment-configured, protected admin who maintains public editorial content outside the gallery. Site admins can’t grant or revoke this role. |

All signed-in users with at least one non-attendee role can report a site issue. See [the spec](SPEC.md#sign-in-and-permissions) for detailed authorization rules.

## Stack and architecture

| Area | Decision |
| --- | --- |
| Public site | Astro, TypeScript, Vite, and vanilla CSS. Deploy the static site and API together as one Cloudflare Worker with Static Assets per deployed environment, from the private GitHub repo under `Aaronik`. Serve public assets without invoking Worker code. |
| API and data | The same Worker handles API, auth, and webhook routes. Use D1 for app data and R2 for merchant uploads and gallery images. |
| Gallery images | Store source images in a separate R2 bucket. Copy approved, optimized images into the Worker’s static assets at build time using a versioned manifest. Uploads go live only after a successful deploy. |
| Sign-in | Self-host Better Auth on Cloudflare with the Drizzle adapter and D1. Build one custom sign-in screen with Google only at launch. No passwords, email login codes, Clerk embed, or separate admin sign-in system. |
| Permissions | Store role assignments in D1. Users can hold multiple roles: volunteer, vendor, performer, merchant, gate staff, site admin, and the deployment-configured Web master. The UI reflects those roles; the API enforces them and checks record ownership. |
| Payments | Stripe-hosted Checkout for tickets, merch, and donations. Require sign-in for all online Checkout flows. Stripe owns the ticket catalog; D1 owns merch listings, prices, and stock. Merch images live in R2 and are published independently of gallery deploys. |
| Email | Resend for transactional email. |
| Quality | Automated tests and observability, with coverage for permissions, payments, and ticket check-in. |

### How the pieces fit together

Cloudflare serves the static Astro site and published gallery directly from static assets. Requests that need server logic—auth, checkout, Stripe webhooks, gate tools, or portal data—run in the same Worker. D1 stores identities, roles, orders, tickets, merch inventory, and sales records. R2 stores merchant images and gallery source assets; gallery publishing copies approved images into a new static build. Stripe handles checkout and Resend handles transactional email.

Target **$0/month in platform subscriptions**. Domain registration, Stripe processing, and usage beyond free allowances are separate. See [ADR.md](ADR.md) for deployment boundaries and [AGENTS.md](AGENTS.md#finding-errors-and-quota-incidents) for diagnosing failures.

## Development and deployment

Use local development for fast iteration, isolated staging for resettable test data and full-flow rehearsals, and production for real accounts and payments. Staging uses Stripe test mode and only sends email to approved test inboxes.

Planned npm scripts (to be added during scaffolding):

| Command | Purpose |
| --- | --- |
| `npm run dev` / `npm run build` | Run locally or build the app. |
| `npm run lint` / `npm run typecheck` | Run code and type checks independently. |
| `npm run test` / `npm run test:e2e` | Run automated tests or browser-based end-to-end tests. |
| `npm run check` | Run the routine validation suite locally and in CI. |
| `npm run db:seed -- <local\|staging>` / `npm run db:reset -- <local\|staging>` | Seed or reset synthetic data; never target production. |
| `npm run deploy:staging` / `npm run deploy:production` | Validate, build, migrate, deploy, and smoke-test the selected environment. |

Use shared config plus one override file per environment. Use Cloudflare’s `cf` CLI behind the npm scripts, with Wrangler only where needed. Use OpenTofu for infrastructure configuration across local, staging, and production. Local uses emulated resources without provisioning live services; staging and production use separate infrastructure state. See [ADR.md](ADR.md) for the deployment and infrastructure decisions.

### Environment variables and secrets

These are the planned binding names. Configure staging and production separately. Never commit real values or include server-only bindings in Astro’s public client config, generated assets, or logs.

**Cloudflare runtime:** In the Cloudflare dashboard, go to **Workers & Pages → select the staging or production Worker → Settings → Variables and Secrets**. The running Worker reads these bindings; CI does not need to fetch their values to deploy.

| Name | Cloudflare type | Purpose |
| --- | --- | --- |
| `GOOGLE_CLIENT_ID` | Text | OAuth client ID for this environment; register the corresponding callback URL in Google Cloud. |
| `GOOGLE_CLIENT_SECRET` | Secret | Google OAuth client secret for this environment. |
| `BETTER_AUTH_SECRET` | Secret | Independently generated Better Auth secret for this environment. |
| `STRIPE_SECRET_KEY` | Secret | Stripe API key; test in staging, live in production. |
| `STRIPE_WEBHOOK_SECRET` | Secret | Signing secret for this environment’s Stripe webhook endpoint. |
| `RESEND_API_KEY` | Secret | Resend API key. Staging must still restrict delivery to approved test inboxes. |
| `WEB_MASTER_GOOGLE_SUB` | Secret | Confirmed Google account ID for the Web master. This is private configuration, not a login credential. Use a designated test account in staging. If unset, nobody gets Web master access; never fall back to the first login or an email match. |

**Deployment CI:** In GitHub, go to **repository Settings → Environments → staging or production**. Add `CLOUDFLARE_API_TOKEN` as an environment secret with only the deployment permissions the workflow needs and `CLOUDFLARE_ACCOUNT_ID` as an environment variable. Restrict production deployment access. These settings belong to CI, not the running Worker or a site admin’s browser. Keep OpenTofu focused on resource provisioning; do not pass these runtime values through its config or state.

**Local development:** Use a gitignored `.dev.vars` with local/test values. Keep a checked-in `.dev.vars.example` with names and placeholders only. Use test credentials and never copy production secrets into local development.

**Gallery publishing:** The admin button requests a narrowly scoped CI job, not a general-purpose deploy. CI uses the approved image manifest and the currently deployed code revision, preserves existing runtime bindings, and does not apply OpenTofu or run migrations. Admins don’t supply credentials or change environment settings. Verify in staging that sign-in and other runtime bindings still work after a gallery publish.

## Open launch decisions

| Area | Still to decide |
| --- | --- |
| Site content | The final logo is on the way. |

## Potential expansions

- **Volunteer shift management:** Let admins publish shifts with capacities, and let volunteers claim or release spots. Enforce capacity server-side so concurrent claims cannot overbook a shift. For launch, the volunteer portal provides private crew information only.
- **Separate merchant payment targets:** Explore Stripe Connect or another supported payout setup to onboard merchants and route or transfer their proceeds automatically, including from mixed-merchant carts.
