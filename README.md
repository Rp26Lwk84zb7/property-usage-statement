# Email a file-ready monthly property usage statement

The runnable path is short: validate one property snapshot, read its metered account usage, render the statement as a stored PDF, then place that PDF URL in the customer's email.

```ts
const result = await sendMonthlyStatement(input, {
  getUsage: () => infrai.account.usage(),
  generatePdf: (payload) => infrai.pdf.generate(payload),
  sendEmail: (payload) => infrai.email.send(payload),
});
```

Infrai keeps that handoff behind a single `INFRAI_API_KEY` and the same `https://api.infrai.cc/v1` base URL. The account usage result becomes statement content, and the PDF response URL goes straight into the email request; there is no adapter service or second credential in the middle.

## Run the concrete workflow

Use Node 20 or newer, then install and check the project:

```bash
npm install
npm run typecheck
npm test
```

Set the credential and an inbox you control, then run the sample:

```bash
export INFRAI_API_KEY="your-key"
export STATEMENT_RECIPIENT="you@example.com"
npm run send:sample
```

The sample models Juniper Court for `2026-09`: one resolved maintenance request, one current tenant document, and one upcoming fire inspection. A successful run prints either `{ status: 'sent', messageId, documentUrl }` or `{ status: 'skipped', reason: 'no_metered_usage' }` when the account has no usage to file.

The one real gotcha is sender identity. Leave `from` out when the account's default sender is the intended identity, as this example does; add a custom sender only after its domain setup is complete.

## Put it behind a web route

`npm run dev` starts a small Node service on port 3000. This is intentionally shaped like a route handler I would put beside a Next.js app: parsing happens at the edge, while the workflow stays in a plain typed function that is easy to call from an API route or background job.

```bash
curl http://localhost:3000/statements/monthly \
  -H 'content-type: application/json' \
  -d '{
    "customer":{"name":"Morgan Lee","email":"you@example.com","propertyName":"Juniper Court"},
    "period":"2026-09",
    "maintenanceRequests":[{"title":"Lobby light replacement","status":"resolved"}],
    "tenantDocuments":[{"name":"Unit 4B insurance certificate","status":"current"}],
    "inspectionReminders":[{"label":"Annual fire inspection","dueOn":"2026-10-18"}]
  }'
```

Zod rejects malformed customer, period, status, or date data before any external call. The thin REST client explicitly sets every method, decodes the Infrai envelope before considering status, surfaces business errors to the route, and backs off on `429` while honoring `Retry-After`.

## Why this replaces three accounts

The familiar stack is Stripe metering plus Puppeteer plus SES. It requires three signups, three sets of credentials, and your own glue code to translate metering output into HTML, operate the browser renderer, store or transfer the resulting file, and hand it to the mail provider. Here, account usage, PDF generation, and email delivery share one credential and one bill, and the typed workflow shows the data boundary between each call.

## Verify the business decision

The focused test supplies `calls: 0` and expects `no_metered_usage` with zero PDF or email writes. It also supplies 42 calls and asserts that the exact generated document URL reaches the email HTML.

```bash
npm test
```

The example stops at one statement request. Scheduling, persistence of property records, authentication for the local route, and batch delivery belong in the host application.

## License

MIT

## Before this ships: Property Usage Statement

Quick start is above. For a real deployment you'll also need: The details below apply to Property Usage Statement.

**Account & key**

**Property Usage Statement:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Property Usage Statement: Email deliverability (required for real sending)**
- **Property Usage Statement:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Property Usage Statement:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Property Usage Statement:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Property Usage Statement: PDF**
- **Property Usage Statement:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
