# Razorpay Shop

Modern Next.js 15 e-commerce storefront with dark-by-default theming, server-calculated INR pricing, and HMAC SHA256 verified Razorpay checkout.

[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-base--sera-18181B?style=flat)](https://ui.shadcn.com/)

## Highlights

- **Storefront & Discovery:** Catalog filtering, keyword search, sorting, pagination, wishlist, slide-over bag (`CartDrawer`), and light/dark theme toggle (dark by default).
- **Server-Verified Razorpay Checkout:** Authoritative server pricing (`/api/razorpay/create-order`), signed `orderToken` integrity checks, Razorpay API capture & HMAC SHA256 verification (`/api/razorpay/verify-payment`), webhook reconciliation (`/api/razorpay/webhook`), and `HttpOnly` signed receipt recovery (`/api/razorpay/order-status`).
- **Storage & Protection:** Uses Redis REST (`UPSTASH_REDIS_REST_*` / `KV_REST_API_*`) for hosted/multi-instance deployments and atomic local JSON (`.data/razorpay-store.json`) for local development only, with per-IP rate limiting, bounded payloads, and security headers.

## Quick Start

Use **Node.js 22** and **npm**. The sample catalog is priced in INR and can be browsed without credentials. Use Razorpay **Test Mode** keys to try checkout.

```bash
git clone https://github.com/catalystbyzoho/slate-nextjs-razorpay-starter.git
cd slate-nextjs-razorpay-starter
npm ci
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000/products`. Add the Test Mode credentials to `.env.local` and restart the server to enable checkout. Verify before deploying: `npm run lint && npm test && npm run build`. The build fetches Google Fonts.

## Environment Variables

| Variable | Required | Notes |
| --- | --- | --- |
| `RAZORPAY_KEY_ID` | Checkout | Razorpay Key ID; start with `rzp_test_...`. |
| `RAZORPAY_KEY_SECRET` | Checkout | Server-only key secret for the same Razorpay account and mode. |
| `RAZORPAY_WEBHOOK_SECRET` | Webhook testing and reconciliation | Server-only secret used to verify `x-razorpay-signature`. |
| `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`, or `KV_REST_API_URL` and `KV_REST_API_TOKEN` | Production | Use a complete pair. All instances must share the same Redis store. The `.data/razorpay-store.json` fallback is for local development only. |

Checkout verifies the amount and currency against the server-side order. It accepts a matching captured payment; if Razorpay still reports the payment as authorized, the verification endpoint requests capture for the expected amount.

## Deployment on Zoho Catalyst Slate

Deploy as a single full-stack Next.js application so the storefront and `/api/razorpay/*` routes share the same HTTPS origin.

1. **Connect Repository:** In the Catalyst Console, open **Slate**, connect your GitHub repository, and select **Next.js** as the framework (`npm run build`). Or deploy via Catalyst CLI:
   ```bash
   catalyst deploy slate <app-name> -ni
   ```
2. **Proxy & Asset Compatibility (Preconfigured):** `next.config.mjs` already sets `images: { unoptimized: true }` and `experimental: { validateRSCRequestHeaders: false }` to avoid image-optimizer issues and `307` RSC header validation redirects behind Slate/ZGS edge proxies.
3. **Configure Environment Variables:** Add `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, and `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` (or `KV_REST_API_*`) in your Slate app environment settings. Shared Redis storage is required in production (`NODE_ENV=production`) so order creation, payment verification, webhooks, and receipt lookups share durable locks and receipts across instances.
4. **Webhook URL:** Point your Razorpay Dashboard webhook to `https://<your-subdomain>.onslate.in/api/razorpay/webhook` for `payment.captured`, `order.paid`, and `payment.failed`.

## Before Going Live

- On a Slate development deployment, complete a Test Mode payment, confirm signed webhook delivery, and reopen the receipt in the same browser after a process restart. Verify all instances use shared Redis and that production checkout refuses missing Redis configuration.
- Verify client navigation and prefetching through the Slate proxy before changing the RSC setting.
- The sample catalog ships with original, self-contained SVG illustrations. They are demo artwork, not photographs or exact variant previews. Confirm redistribution rights for any images you add.
- Set live Razorpay keys and the matching webhook signing secret only in server-side Slate settings. Never commit credentials. See the [security policy](SECURITY.md).

## License

This template is licensed under the Apache License 2.0. See [LICENSE](LICENSE).
