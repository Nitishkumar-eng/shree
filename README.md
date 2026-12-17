# Shree · Indian e-commerce storefront

A Next.js storefront for browsing products, checking delivery availability and ordering in INR. Customers can save items, apply coupons and track orders. The admin interface manages products, orders and discounts.

**Next.js 14** · TypeScript · PostgreSQL · Prisma · NextAuth · Razorpay

## Code map

| Area | Start here | What to inspect |
| --- | --- | --- |
| Catalog | [Storefront](app/%28store%29/page.tsx) | Product queries and featured items |
| Identity | [Authentication](lib/auth.ts) | Sign-in providers and session handling |
| Storage | [Schema](prisma/schema.prisma) · [Client](lib/db.ts) | Product variants, carts, orders and payments |
| Checkout | [Razorpay webhook](app/api/webhook/razorpay/route.ts) | Signature handling and payment updates |

## Local setup

Use Node.js 22.12+ on the 22.x line, npm and an empty development PostgreSQL database. Create a local `.env` file at the repository root. Set `DATABASE_URL` to the development connection string, `NEXTAUTH_URL` to `http://localhost:3000` and `NEXTAUTH_SECRET` to a fresh random value. Keep credentials outside version control.

```bash
npm ci
npx prisma generate
npx prisma db push
npm run dev
```

Open [localhost:3000](http://localhost:3000). The schema command changes the configured database. Check the target before running it. For optional demo data, review [the seed script](prisma/seed.ts) and run `npm run seed` only against a disposable database. Replace any seeded credentials before sharing an environment.

## Verify a checkout

1. Sign in with a test account and add a product variant to the cart.
2. Change the quantity and compare the checkout total with the item prices, shipping and discount.
3. Use Razorpay test mode. Check that a successful payment updates the matching order and that a failed payment leaves it unpaid.
4. Reload the order and verify that the persisted total and payment state match the checkout.

Run `npm run lint` and `npm run build` before testing the production build with `npm start`. Stop the development server first.

## Deployment and integrations

Import the repository as a Next.js project in [Vercel](https://vercel.com/new/clone?repository-url=https://github.com/Nitishkumar-eng/shree). The build script generates the Prisma client. Provision the database separately. Use test credentials for previews and keep secrets out of public variables.

| Variable | Value |
|---|---|
| `DATABASE_URL` | Your Neon connection string |
| `NEXTAUTH_SECRET` | Random 32-char string (`openssl rand -base64 32`) |
| `NEXTAUTH_URL` | The deployed origin |
| `RAZORPAY_KEY_ID` | From Razorpay dashboard |
| `RAZORPAY_KEY_SECRET` | From Razorpay dashboard |
| `NEXT_PUBLIC_RAZORPAY_KEY_ID` | Same as `RAZORPAY_KEY_ID` |
| `GOOGLE_CLIENT_ID` | From Google Cloud Console |
| `GOOGLE_CLIENT_SECRET` | From Google Cloud Console |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Same as `GOOGLE_CLIENT_ID` |
| `SELLER_GSTIN` | Your GSTIN number |
| `CLOUDINARY_CLOUD_NAME` | From Cloudinary dashboard |
| `CLOUDINARY_API_KEY` | From Cloudinary dashboard |
| `CLOUDINARY_API_SECRET` | From Cloudinary dashboard |
| `RESEND_API_KEY` | From Resend dashboard |
| `RAZORPAY_WEBHOOK_SECRET` | Signing secret configured for the payment webhook |

Register `/api/webhook/razorpay` with Razorpay and `/api/auth/callback/google` with Google OAuth on the deployed origin. Verify access to admin pages with both customer and admin accounts, then check the invoice tax split, order emails and product image uploads.

### Sandbox payments

| Method | Test Credentials |
|---|---|
| Card | `4111 1111 1111 1111` · Exp: any future · CVV: any |
| UPI | `success@razorpay` |
| UPI Fail | `failure@razorpay` |

## License

MIT
