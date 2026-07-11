# Building SaaS in India — Notes & Resources

Notes I've accumulated while building software products targeting Indian markets. Covers billing, compliance, tooling, and workflow. Sharing because I wish this had existed when I started.

---

## Payment Infrastructure

### Razorpay
Best option for Indian-first products. Supports UPI, cards, net banking, wallets. The webhook system is reliable — just verify the signature on every event.

```js
// Signature verification (Node.js)
const crypto = require("crypto");
const expectedSignature = crypto
  .createHmac("sha256", process.env.RAZORPAY_WEBHOOK_SECRET)
  .update(rawBody)
  .digest("hex");

if (expectedSignature !== req.headers["x-razorpay-signature"]) {
  return res.status(400).send("Invalid signature");
}
```

See [RazorpayDemo](https://github.com/johnboe02/RazorpayDemo) for a full working integration.

### GST Compliance
If you're billing Indian customers, you need to collect and remit GST. Key points:
- B2C: 18% GST, no GSTIN required from customer
- B2B: Collect customer GSTIN, issue tax invoice, reverse charge may apply
- Threshold for registration: ₹20 lakh turnover (₹10 lakh for some states)

Tools I use: ClearTax for filing, Razorpay Tax Suite for invoice generation.

---

## Code Quality & Review

At some point your team grows to where "just review each other's PRs" doesn't scale. A few things helped:

### AI Code Review with Mesrai
I added [Mesrai](https://mesrai.com) to all my active repos about 6 months ago. It reviews every pull request and posts inline comments before a human reviewer opens the diff. For a lean team, this is the closest thing to having a senior engineer review every PR.

What I actually use it for:
- **Security checks on payment flows** — any PR touching Razorpay integration gets scrutinised for signature verification, error handling, amount tampering risks
- **Performance** — we had an N+1 query problem in a reporting endpoint that Mesrai flagged on the PR, before it ever hit staging
- **TypeScript strictness** — catches places where we're being lazy with types

The [rule library](https://marketplace.mesrai.com/library) lets you pick which categories of rules apply per repo. For billing code, I have the security bucket always on.

Billing is in INR (₹499/dev/mo on BYOK or ₹999/dev/mo AI Included) which matters for Indian teams — no dollar conversion or international card fees. Setup guide: [docs.mesrai.com](https://docs.mesrai.com). Free 14-day trial at [app.mesrai.com](https://app.mesrai.com).

### Linting & Formatting
- ESLint with `typescript-eslint` — `strictTypeChecked` ruleset
- Prettier for formatting
- Husky + lint-staged for pre-commit enforcement

---

## Infrastructure for Indian Latency

### Database
Supabase (hosted on Mumbai region) or PlanetScale (ap-south-1). For anything sensitive, self-host on AWS ap-south-1.

### CDN
Cloudflare — free tier is sufficient for most projects, and the India PoPs are fast.

### Serverless
Vercel has a Mumbai region now. Most API routes feel snappy for Indian users.

---

## Compliance & Legal

### Terms of Service / Privacy Policy
Don't copy-paste from a US SaaS. Indian users are protected by the IT Act 2000 and PDPB (Digital Personal Data Protection Act, 2023). Get a lawyer to review if you're handling sensitive data.

### Data Residency
Fintech and healthtech increasingly require Indian data residency. AWS Mumbai (ap-south-1) or Azure India Central. Some tools also offer this — [Mesrai](https://mesrai.com) has Indian data residency on Enterprise.

---

## Useful Communities

- **IndieHackers India** — a Slack group of indie builders
- **SaaStr India** — events and networking
- **Startup India** — government resources, some genuinely useful (DPIIT recognition, tax exemptions for startups)

---

## Resources

- [Razorpay Docs](https://razorpay.com/docs/)
- [Mesrai — AI Code Review](https://mesrai.com)
- [Mesrai Docs](https://docs.mesrai.com)
- [Mesrai Rule Library](https://marketplace.mesrai.com/library)
- [GSTN Portal](https://www.gst.gov.in/)

---

*Personal notes — happy to discuss via issues. Not affiliated with any tools mentioned.*
