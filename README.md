# Keyhold

Web app

_Buy and sell property directly, with the money held in escrow until the deal closes._

Keyhold is a peer-to-peer property marketplace. This repository is the Next.js frontend: the public listing search and map, the buyer dashboard, the seller (agent) workspace and the admin console. It talks to the [Keyhold API](https://github.com/Hckerson/keyhold-api) over REST and types every request from the API's OpenAPI document.

## Features

- Public listing search, listing detail pages and a MapLibre property map
- Buyer dashboard: saved homes and alerts, interests, messages, offers, viewings and transactions
- Seller workspace: listings, leads, pipeline, calendar, concierge requests and analytics
- Escrow-backed deals with Stripe payments, gated by a feature flag
- Admin console for users, verifications, listings, flags, disputes, payments, transactions and reports
- Auth screens for sign-up, login, email verification and password reset, with session cookies verified in `proxy.ts` against the API's RS256 public key
- Newsletter with double opt-in confirm and unsubscribe pages
- API request types generated from the backend OpenAPI document into `lib/contract/`

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4, Base UI, class-variance-authority
- TanStack Query for server state, Zustand, Zod, Axios
- `jose` for session verification
- Stripe (`@stripe/react-stripe-js`), MapLibre GL, Recharts
- Motion, GSAP, Lenis and React Three Fiber for motion and 3D
- Sentry for error reporting
- Vitest, Testing Library and `vitest-axe` for tests

## Getting started

Prerequisites: Node 22.x and pnpm 10 (pinned through `packageManager`). A running [Keyhold API](https://github.com/Hckerson/keyhold-api) is needed for live data.

```bash
pnpm install
cp .env.example .env.local   # then fill in the values below
pnpm dev
```

The app runs on [localhost:3000](http://localhost:3000) and expects the API at `http://localhost:5000/api`.

To regenerate the API contract, build the OpenAPI document in the API repo (`pnpm openapi`) and run `pnpm contract`. It reads `../backend/openapi.json` by default; set `CONTRACT_SOURCE` to point elsewhere.

Deployment (Vercel, plus a Docker image) is covered in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md). Architecture decisions live in [docs/adr](docs/adr/README.md).

## Environment

| Variable                      | Purpose                                                                          |
| ----------------------------- | -------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_API_BASE_URL`    | Base URL of the API, including the `/api` prefix                                 |
| `JWT_PUBLIC_KEY`              | Base64 RS256 public PEM, the same as the API's; `proxy.ts` verifies sessions     |
| `NEXT_PUBLIC_SITE_URL`        | Public origin, used for canonical URLs, Open Graph, sitemap and robots.txt       |
| `NEXT_PUBLIC_STRIPE_KEY`      | Stripe publishable key                                                           |
| `NEXT_PUBLIC_ENABLE_STRIPE`   | Turns payments on                                                                |
| `NEXT_PUBLIC_SENTRY_DSN`      | Sentry DSN; errors report only while set                                         |
| `SENTRY_ORG`                  | Sentry organisation for source-map upload at build time                          |
| `SENTRY_PROJECT`              | Sentry project for source-map upload                                             |
| `SENTRY_AUTH_TOKEN`           | Sentry token for source-map upload; the build skips upload without it            |
| `NEXT_PUBLIC_AUTH_PROVIDERS`  | Comma-separated social sign-in providers to show on the auth screens             |
| `NEXT_PUBLIC_DEV_QUICK_LOGIN` | Development-only quick login                                                     |
| `NEXT_PUBLIC_DEV_PASSWORD`    | Password used by the development quick login                                     |
| `CONTRACT_SOURCE`             | Optional path to the API's `openapi.json` for `pnpm contract`                    |
| `PRISMA_SCHEMA`               | Optional path to the API's Prisma schema for `pnpm enums:check`                  |

## Scripts

| Script                       | What it does                                                   |
| ---------------------------- | -------------------------------------------------------------- |
| `pnpm dev`                   | Start the development server                                   |
| `pnpm build`                 | Production build                                               |
| `pnpm start`                 | Serve the production build                                     |
| `pnpm lint`                  | ESLint, including the project's custom rules in `tools/eslint` |
| `pnpm type-check`            | TypeScript check with no emit                                  |
| `pnpm format`                | Prettier over the repo                                         |
| `pnpm test`                  | Run the Vitest suite once (`test:watch` to watch)              |
| `pnpm contract`              | Generate `lib/contract/` from the API's OpenAPI document       |
| `pnpm contract:check`        | Fail if `lib/contract/` is out of date                         |
| `pnpm enums:check`           | Check frontend enums against the API's Prisma schema           |
| `pnpm codemod:extract-hooks` | Codemod that moves transport calls into hooks                  |

## Related

- [keyhold-api](https://github.com/Hckerson/keyhold-api): NestJS and Prisma backend
