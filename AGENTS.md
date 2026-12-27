# Agent instructions for Abundance Fest web app

* PROMPT.md is human written and modified only, please don't alter that file.
* Make sure all functionality is thoroughly tested
* Make sure all major stack/tech/architecture decisions are documented in in ADR.md, with the decision and a date


## Finding errors and quota incidents

The diagnostic features in [SPEC.md](SPEC.md#free-tier-limits-and-degraded-service) are planned until implemented. See [README.md](README.md) for setup and deployment. Verify the deployed version and use read-only diagnostics first. Do not replay a live purchase or webhook, reset data, or exhaust quotas to reproduce a production incident.

1. Identify the environment, UTC time window, failing action, and any reference ID shown to the user. In Cloudflare, open **Workers & Pages → the matching Worker → Observability**. Filter by time, correlation ID, affected operation, and provider error code. Check Worker metrics for invocation failures. Tail live logs only for new events; it won’t recover earlier entries.
2. Confirm the limit in the provider dashboard: **Workers** request usage; **D1** rows read, rows written, or storage; **R2** storage or operation usage and billing; **Resend** daily/monthly email usage and send logs. Check the Stripe Dashboard for payment or webhook delivery issues rather than assuming every failure is quota-related. Record the specific limit and reset time only when evidence supports them. A `429` alone does not identify the quota.
3. If no application log exists, check the platform response and usage first. Cloudflare Error `1027` can mean the Workers daily request limit was reached before the script ran. The admin API and app logs may be unavailable in that case; static assets can still be served. Check that you're on the correct account and Worker and consider log retention before concluding an event never happened.
4. Summarize the affected action, confirmed limit or uncertainty, incident reference, and next safe step. For uncertain purchases, verify payment and ticket issuance before suggesting any retry. Do not paste secrets, personal data, or QR codes into incident notes.

Update this section with actual dashboard locations, log fields, and tested commands as monitoring is implemented or changes.
