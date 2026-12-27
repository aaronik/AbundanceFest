# Abundance Fest

The public festival website and private portal for volunteers, vendors, gate staff, and admins. See [PROMPT.md](PROMPT.md) for the product and design brief.

## Agreed stack

| Area | Decision |
| --- | --- |
| Public site | Astro, TypeScript, Vite, and vanilla CSS. Deploy the static site to Cloudflare Pages from the private GitHub repo under `Aaronik`. |
| API and data | Cloudflare Pages Functions for backend routes, D1 for app data, and private R2 for vendor paperwork. |
| Sign-in | Self-host Better Auth on Cloudflare with the Drizzle adapter and D1. Build one custom sign-in screen with Google and Facebook only at launch. No passwords, email login codes, Clerk embed, or separate admin sign-in system. |
| Permissions | Store role assignments in D1. Users can hold multiple roles: volunteer, vendor, admin, etc. The UI reflects those roles; the API enforces them and checks record ownership. |
| Payments | Stripe-hosted Checkout for tickets, merch, and vendor booth fees. Allow guest purchases. Load product details, prices, and image URLs from Stripe. |
| Email | Resend for transactional email. |
| Quality | Automated tests and observability, with coverage for permissions, payments, and ticket check-in. |

## Launch decisions and constraints

- **Tickets:** After verified payment, show downloadable QR tickets on a secure order page and email a copy separately. Gate staff scan tickets; each ticket can be checked in only once. Gate connectivity and any offline fallback still need to be confirmed.
- **Portal:** Volunteers can access private information and claim shifts. Vendors can submit private paperwork and pay their booth fee after approval.
- **Email quota:** Resend Free allows 100 emails/day and 3,000/month. Invitations, ticket emails, and other transactional messages share it. Stagger bulk sends, and tell buyers they can download their tickets immediately once payment is confirmed rather than promising a fixed email delivery time.
- **Budget:** Target $0/month in platform subscriptions. Stripe processing, domain registration, and usage beyond applicable free allowances are separate. The goal is only paying for the domain name.
