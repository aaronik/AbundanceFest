# Abundance Fest product specification

Detailed launch requirements and acceptance expectations. This describes planned functionality, not implementation status. See [README.md](README.md) for the project overview, architecture, setup, open launch decisions, and potential expansions; [ADR.md](ADR.md) for architecture decisions; and [PROMPT.md](PROMPT.md) for the original creative brief.

## Product requirements

### Public site

| Page | Purpose |
| --- | --- |
| Home | Introduce Abundance Fest and link visitors to tickets, the lineup, and ways to get involved. |
| Donate | Accept festival donations through Stripe-hosted Checkout. Offer **$1, $3, $11, $33, $111, $444**, and **Other** with a custom amount input. Validate the amount on the server before creating checkout. |
| Our Vision | Describe the festival’s vision and values. |
| Get Involved | Link to dedicated **Volunteer**, **Perform**, **Vend**, and **Teach / Speak** pages. Keep the existing public application forms and review processes outside the app. Admins assign roles in the app as needed. |
| Tickets | Show ticket options and prices from Stripe. Browsing is public; buying requires sign-in. |
| Lineup | Show the festival lineup. |
| Merch | Show the site-managed merchant catalog with product descriptions, prices, images, and availability. Buying requires sign-in. |
| Gallery | Show the published festival photos. |

- Include the festival Instagram, **@abundance.festival**.
- Use the supplied Abundance Fest logo as the basis of the design. If it’s missing, stop and ask for it. Use the subtitle **“Nature, Music, commUNITY, Creator God.”**
- Aim for a darker, tasteful, magical festival design. Adapt the floating creatures from `~/projects/procedural` for selected sections, using the lowest graphics settings. Keep content usable on phones and offer a reduced-motion experience.
- Use the [existing Wix site](https://abundancemusicfest.wixsite.com/my-site-1) for the initial event dates, location, lineup, page copy, and photos, but not its design. Optimize photos for the web; the public gallery serves images directly from Cloudflare Workers Static Assets. After the initial import, only the Web master maintains public editorial content outside the gallery, through normal code changes. Merchant listings are managed separately through the merch portal.

### Sign-in and permissions

- One custom sign-in screen for everyone, with **Google only** at launch. Request the email address from Google. Facebook and other providers are deferred. No passwords, login codes, required second factor (including for admins), guest checkout, or separate admin login at launch. Sign-in does not use Resend.
- Anyone who signs in can use the attendee features; a social login never grants a privileged role. Site admins assign volunteer, vendor, performer, merchant, gate staff, and ordinary site admin roles. Site admins can grant or remove ordinary admin access. An account can have multiple roles. Plan for roughly 200 volunteers and five admins, plus vendors, gate staff, and buyers.
- Show tools based on the account’s roles. Independently verify sessions, roles, and record ownership on the server for protected pages, API calls, and files. Attendees see only their own tickets and orders. Merchants can manage only their own listings and inventory. Gate access does not grant site admin access.
- **Web master:** Aaron Sullivan (`aasullivan1618@gmail.com`) is the initial Web master and always has effective admin access. The server grants this role only from the environment’s protected `WEB_MASTER_GOOGLE_SUB` binding; it cannot be assigned in the app. Set it to Aaron’s confirmed Google `sub`, not an email match. Show his admin checkbox as checked and disabled, and enforce the protection on the backend. No ordinary admin can grant, remove, or override the Web master role.
- **Identity:** Link each internal account to a unique `(provider, provider account ID)` pair (`google` and Google’s `sub` at launch). Keep roles on the internal account, with the deployment-configured Web master exception above. Keep email for contact and display, not as an account identifier or authorization rule. The provider field lets us add other sign-in methods later without changing account IDs.

### Purchases, tickets, and check-in

- Use Stripe-hosted Checkout for tickets, merch, and donations. Require sign-in before creating checkout and tie the order to the signed-in account. Read ticket products and prices from Stripe. For merch, use the app catalog as the source of truth and build Checkout from server-validated prices and stock. Stripe Checkout collects shipping details for merch; do not add a separate site address form or a site-managed shipping region/rate system. Do not enable automatic tax calculation for the MVP; confirm applicable obligations before accepting live payments.
- Confirm payment server-side using verified Stripe events. Reprocessing a payment event must not create duplicate orders or tickets. Don’t issue tickets just because the buyer returned from Checkout.
- Offer four ticket types: **3-day pass**, **Day 1 only**, **Day 2 only**, and **Day 3 only**. All attendees receive a wristband matching their ticket type. The wristband is proof of admission for the days it covers. No attendance caps or ticket inventory reservations at launch.
- Issue one QR per online ticket. After Stripe payment is confirmed, buyers can view and download their tickets in **My Tickets**. Send an email copy separately; an email delay or failure must not block access to tickets.
- Give signed-in gate staff a mobile **Scan ticket** screen that uses the device’s camera to read online ticket QR codes. Use large controls and clear, high-contrast status text. A valid scan redeems the ticket automatically, with no extra confirmation tap. Staff hand the attendee the matching wristband and the scanner is ready for the next ticket. If camera access is denied or dismissed, show a large **Retry camera access** button that requests permission again when allowed by the browser. If the browser blocks another prompt, explain how to enable camera access in site settings, then retry. Keep manual lookup by buyer name or email available throughout, including when a QR code won’t scan.
- The backend validates the ticket for the current festival day and atomically records first arrival and redemption time. A QR ticket is redeemable only once for the entire festival, including a three-day pass. Duplicate or simultaneous scans cannot issue a second wristband. After redemption, staff check the wristband for entry or re-entry without scanning the ticket again. Show **Accepted** only after the backend confirms it; show distinct messages for **Already redeemed**, **Invalid for today**, and **Unable to verify**. Assume gate connectivity; offline scanning, refunds, transfers, and check-in overrides are out of scope for launch.

### Merch storefront and cart

- Merchants configure each of their own products with zero or more option lists, each with a name and allowed values. A painted rock might have **Color**; a shirt might have **Color** and **Size**. Buyers select an available combination; track stock per sellable combination, or at the product level when there are no options.
- Build a cart in the festival site’s design. Buyers can add products, review selected variants and quantities, edit or remove items, and see their total before proceeding to Stripe-hosted payment. Verify prices and stock on the server when checkout starts.
- Let buyers add an optional contribution to the merchant. Merchants can set a base price of zero and offer pay-what-you-want pricing. Show the contribution separately from the item price and keep it distinct from donations to the festival. No contribution is required: if the merchant sets a $0 base price and the entire order total is $0, allow the signed-in buyer to place a free order. Use Stripe Checkout’s no-cost order flow to collect shipping details without a payment method. Confirm completion server-side, record the order as free rather than paid, and enforce the same stock checks and duplicate-order prevention.
- Use one Stripe Checkout payment for a merch cart, even if it contains items from multiple merchants. All payments go to the single configured Abundance Fest Stripe account. No client-side split, merchant Stripe onboarding, or automated payouts at launch. Festival organizers reconcile and distribute merchant proceeds manually; the festival takes no commission.
- After verified payment, record each sale line and contribution against its merchant in D1, including quantities, actual amounts paid, and the order reference. Merchants can view only their own sales and contribution totals; admins can view all sales for reconciliation. A merchant’s view of a mixed order must not reveal other merchants’ line items or totals.
- Festival staff handle merch fulfillment outside the app. Stripe Checkout still collects shipping details; no in-app fulfillment workflow at launch.

### Cash at the gate

- Gate staff set the cash price on the spot. Keep the mobile flow fast: large, clearly labeled ticket-type buttons, a numeric price field, and one prominent confirmation after cash is received. No buyer details or Stripe checkout. Record the ticket type and actual price paid, then show a clear saved state ready for the next sale.
- The staff member must be signed in; the buyer does not need a festival account to pay cash at the gate. The online sign-in requirement is unchanged. After recording a cash sale, gate staff hand the buyer a custom festival wristband appropriate to their ticket. A valid wristband is proof of admission at the gate; no QR code, buyer account, or digital re-scan is required for wristband entry. The sale record still includes the ticket type.
- Gate staff can optionally record a cash donation, including one made without a ticket purchase. Record it separately from admission revenue; it does not issue a ticket or go through Stripe.
- Record the amount, currency, time, and staff account for each cash transaction. Give admins separate ticket-sale and donation totals for cash reconciliation. Prevent duplicate records if staff retry a submission.

### Roles and portal features

| Role or feature | Planned behavior |
| --- | --- |
| Attendee | Default for signed-in users. Purchase tickets or merchandise, donate, and see their own tickets and orders. No staff permissions. |
| Gate staff | Redeem online QR tickets, use manual ticket lookup, and record cash ticket sales and donations. Issue wristbands at the gate. |
| Volunteer | View private crew information. Shift management is out of scope for launch. |
| Vendor | Placeholder role. Vendor applications, paperwork, and booth fees stay outside the app at launch. The non-attendee issue reporting rule still applies. |
| Merchant | Create and edit their own merch listings, upload product photos, and set prices and stock counts. View their own sales and contributions. No access to another merchant’s items or sales. |
| Performer | Placeholder role for performers, teachers, and speakers. No performer-specific tools or permissions at launch. The site issue reporting rule for non-attendee roles still applies. |
| Site admin | Publish the gallery, review site issue reports, and view all sales for reconciliation. Use an admin-only user list with checkboxes for each privileged role; list users with any privileged role first. Only authorized admins can save changes. |
| Web master | Deployment-configured, protected admin; maintains public editorial content outside the gallery. |
| Gallery publishing | Admins upload and preview images before publishing. **Publish gallery** snapshots the approved images and deploys the public site using the currently deployed code revision. Show publishing, success, or failure. A failed publish leaves the current gallery live. Publishing does not run migrations or change infrastructure. |
| Report a site issue | Give all signed-in users with at least one non-attendee role a reporting page. Reject attendee-only submissions on the server. Reports are available to admins for review. |

## Operational requirements and constraints

- **Email:** Resend Free allows 100 emails/day and 3,000/month. Invitations, ticket emails, and other transactional messages share it. Stagger bulk sends and defer non-urgent emails when needed. Direct buyers to **My Tickets** instead of promising a delivery deadline. No SMS at launch.
- **Observability:** Enable Cloudflare Workers Observability for searchable backend logs and use Cloudflare metrics for technical failures. Keep a small history in D1 of business events needed for support, such as payment confirmation, ticket issuance, email deferral, and check-in. Log internal IDs rather than emails, QR codes, payment secrets, or paperwork. Document service limits and what users see if a limit or outage is reached.

### Free-tier limits and degraded service

- **Public and volunteer experience:** Keep static pages available independently of the API. If sign-in, checkout, ticket lookup, or access to the volunteer portal is unavailable, show a plain-language message about the affected action and what to do next. Don’t show provider errors or promise a retry time we don’t know. If payment status is uncertain, tell the buyer not to pay again and to check **My Tickets** or contact festival support. If only email is delayed, keep downloadable tickets available and don’t imply the payment failed.
- **Admin diagnostics:** Show which service and limit were hit (for example, Resend daily sends versus monthly sends, Workers requests, D1 reads/writes/storage, or R2 storage/operations), affected features, incident time, and reset or retry timing when known. If the provider doesn’t identify the limit, say it’s unconfirmed rather than guessing. Give admins a reference ID for investigation. Clearly distinguish a quota breach from a temporary rate limit or outage.
- **Structured logs:** For quota failures the application can catch, log the environment, provider, quota name if known, provider status/error code, affected operation, correlation ID, and known usage/reset details. Exclude secrets, payment details, QR codes, and personal data. Keep provider dashboards as a fallback: if Cloudflare rejects an invocation before our code runs, we cannot write an app log or serve a custom API response. Static pages should handle failed API calls gracefully; direct requests to blocked dynamic routes may still show Cloudflare’s own error.
- **Agent runbook:** Keep [AGENTS.md](AGENTS.md#finding-errors-and-quota-incidents) up to date with where to find logs and usage metrics, how to correlate reports, and what to check if no app log exists.

### Launch verification

- **Quota testing:** Simulate provider quota errors and an unreachable API in staging without exhausting production quotas. Verify user messages, admin details, structured logs, and that an unavailable scanner never reports a successful check-in.
- **Launch testing:** In staging, test Google sign-in and access denials, purchase through QR scan on real phones (including camera permission denial, retry, and manual lookup), repeated Stripe events, simultaneous QR scans, merch variant availability, cart totals, free orders without a payment method, mixed-merchant payments and contribution attribution, cross-merchant sales access, edit and upload denials, attempts to remove Web master access, eligible and ineligible issue submissions, and failed gallery publishing. Verify one-time redemption across festival days and wristband handoff for both online and cash tickets. Test variable-price cash sales, standalone cash donations, and safe retries at the gate. Mock the expected festival load to check real usage against free-tier quotas.
- **Budget:** Target $0/month in platform subscriptions. Stripe processing, domain registration, and usage beyond applicable free allowances are separate. The goal is only paying for the domain name apart from transaction fees.
