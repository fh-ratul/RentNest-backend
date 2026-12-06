# RentNest — Backend API

RentNest is a home-rental platform for Bangladesh. Tenants browse listings and
request to rent, landlords approve requests, and tenants pay rent online with
Stripe. Admins moderate users and listings.

This repository is the REST API. The website is in
[RentNest-Frontend](https://github.com/fh-ratul/RentNest-Frontend).

| | |
|---|---|
| **Live app** | https://rent-nest-frontend-virid-six.vercel.app (one-click demo logins for tenant, landlord and admin) |
| **API** | https://rent-nest-flax.vercel.app |
| **Stack** | Node.js, Express 5, TypeScript, Prisma 7, PostgreSQL, Redis, Stripe, Zod, deployed on Vercel |

---

## Problems I faced and how I solved them

Most of the work in this project was not the CRUD endpoints. It was the
cases where two things happen at the same time, money is involved, or the
server runs somewhere I didn't expect. These are the problems I hit, and
what I did about each one.

### 1. Two tenants could rent the same property

**Problem.** Approving a request checked "is this property still
available?" in code and then updated it. If a landlord approved two requests
at the same moment, both checks passed and both tenants were approved. A
tenant could also send several open requests for the same property.

**Solution.** I moved the rule into the database with **partial unique
indexes**: a property can have only one APPROVED or ACTIVE request, and a
tenant can have only one open request per property. Postgres now refuses the
second write even when both arrive together, and the API turns that conflict
(Prisma `P2002`) into a clear `409 Conflict`.

**Lesson.** A check in application code can't stop a race. A database
constraint can.

### 2. A payment could be completed twice

**Problem.** After paying on Stripe, two things try to mark the payment as
done: the success page the tenant returns to, and Stripe's webhook. They
often arrive within milliseconds of each other, so the rental could be
activated twice.

**Solution.** Completion runs in a transaction with a **conditional update**:
`UPDATE payment SET status = 'COMPLETED' WHERE id = ? AND status <> 'COMPLETED'`.
Only one caller can change the row. The other sees that 0 rows changed and
returns the result that already exists. Completion is now **idempotent**:
running it twice has the same effect as running it once.

### 3. Clicking "Pay" twice could charge the tenant twice

**Problem.** Every click on Pay created a new Stripe Checkout session. If a
tenant opened two tabs, both were payable. Paying the older one charged
them without activating the rental (the database only remembered the newer
session), and paying both charged them twice.

**Solution.** Starting a payment is now idempotent too:

- If the rental already has an **open** session, the same checkout link is
  returned instead of a new one.
- If that session was **already paid** but the webhook hasn't arrived yet, the
  payment is completed and the tenant is sent to the success page.
- Two clicks at the same instant send Stripe the same **idempotency key**,
  so Stripe returns the same session to both.
- As a safety net, if a second session is ever paid for a rental that's
  already paid, that charge is **refunded automatically**. The refund has its
  own idempotency key, so it can't happen twice.

### 4. The rate limiter didn't work on serverless

**Problem.** The first rate limiter kept its counters in memory. On Vercel
every function instance has its own memory and can restart at any time, so
the limits were effectively random. After fixing that, a second problem
appeared: all requests reach the API through the Next.js server, so the
limiter saw **Vercel's IP for every user**. Every visitor shared one bucket.

**Solution.**

- Counters live in **Postgres** and are updated with one atomic upsert, so
  every instance shares them.
- The frontend forwards the visitor's real IP in an `x-client-ip` header
  together with a shared secret. The API trusts that header **only** when the
  secret matches (compared with `crypto.timingSafeEqual`). Otherwise it falls
  back to the connection IP, so nobody can fake their IP to dodge the limit.
- There are separate limits for auth (10 requests per 15 minutes), general
  traffic, AI and map lookups.

### 5. Email codes could be guessed

**Problem.** A sign-up verification code is 6 digits. With unlimited tries,
it can be guessed.

**Solution.** Failed attempts are counted in **Redis** per email address.
After 5 wrong tries, every attempt fails until a new code is requested.

### 6. Users could make themselves admin (mass assignment)

**Problem.** The validation middleware checked the request body with Zod but
then passed the **original** body on to the handler. Fields the schema didn't
know about, such as `role: "ADMIN"`, went straight into the database update
on `PATCH /api/users/updateMe`.

**Solution.** The middleware now replaces `req.body` with the **parsed**
result, and Zod strips unknown keys by default. Handlers only ever see
fields that were validated.

### 7. The public "Demo Admin" could block real users

**Problem.** The live site has a one-click Demo Admin login so reviewers can
see the admin panel. Anyone could use it to ban real users or see their
data.

**Solution.** The demo admin is a **sandbox**. It only sees the seeded demo
accounts and their listings. Its "block user" actions are saved in a Redis
hash that expires after an hour, never in the database. Demo profile and
password changes are validated and answered normally, but not saved. The
real admin panel is unaffected.

### 8. Every page took 1–7 seconds to load

**Problem.** The database is in Singapore, but Vercel ran the API in the US
(its default region). Each database query crossed the Pacific twice (about
300 ms per query), and one page makes several queries.

**Solution.** I pinned both the API and the frontend to Vercel's Singapore
region (`sin1`), next to the database. A simple request dropped from
0.9–5.6 seconds to about 0.25 seconds.

**Lesson.** Before optimising code, check where each part physically runs.

### 9. Deleting a property could delete payment records

**Problem.** Deletes cascaded from property → rental request → payment, so
removing a listing silently erased the history of money paid for it.

**Solution.** Payments use `onDelete: Restrict`. The database refuses to
delete anything that has a payment, and the API explains why (`409`)
instead of losing financial records.

### 10. Smaller ones

- **Wrong currency:** Stripe was charging rent in USD. It now charges BDT,
  sent in poisha (1/100 taka) as Stripe expects.
- **Wrong error codes:** every error came back as `500`. A global error
  handler now returns the right status: `400` for Zod and Prisma validation
  errors and the error's own status for expected ones (`401`, `403`, `404`,
  `409`).
- **Slow logins:** sending emails over SMTP made login and sign-up wait. Emails
  are now sent **after the response** with Vercel's `waitUntil`.
- **Free map services:** OpenStreetMap's Nominatim allows one request per
  second and asks apps to cache. Lookups are queued 1.1 seconds apart, run
  only on an explicit click (no autocomplete), and are cached in Redis.
- **AI reliability:** listing drafts use Google Gemini, with Groq as a
  fallback when Gemini fails. The neighbourhood summary is told to use only
  the OpenStreetMap data it's given, so it can't invent places.

---

## Features

**Tenants**
- Browse and filter listings by city, category, price and keyword, with
  pagination
- See a map, nearby schools, hospitals and markets, and commute times to
  any place
- Send a rental request, pay with Stripe once it's approved, then leave a
  review

**Landlords**
- Create, edit and delete listings, with photos uploaded to Cloudinary
- **Draft with AI:** upload photos, and get a suggested title, description,
  amenities and category
- Approve or reject rental requests

**Admins**
- Manage users (block and unblock), and view all listings and rentals

**Accounts**
- Email and password sign-up with an email verification code, or Google
  sign-in
- JWT access and refresh tokens in httpOnly cookies, with role-based access
  (TENANT, LANDLORD, ADMIN)

---

## How a rental works

```
PENDING ──approve──▶ APPROVED ──tenant pays──▶ ACTIVE ──▶ COMPLETED
   │
   └──reject──▶ REJECTED
```

Every status change goes through one function that only allows the moves
above. A rental becomes ACTIVE only when Stripe confirms the payment, and
the property becomes RENTED at the same time, in the same transaction.

---

## Architecture

```
Browser ──▶ Next.js frontend (Vercel, sin1)
               │  server actions forward the httpOnly cookie
               │  and the visitor's IP (with a shared secret)
               ▼
            Express API (one Vercel serverless function, sin1)
               ├── PostgreSQL (Prisma Postgres, Singapore): all data and rate limits
               ├── Redis: OTP codes, attempt counters, map cache, demo sandbox
               ├── Stripe: Checkout and webhooks
               ├── Cloudinary: property photos
               ├── Gmail SMTP: verification and login emails
               ├── Gemini / Groq: AI listing drafts and area summaries
               └── OpenStreetMap: geocoding, nearby places and routes
```

**Code layout.** Each feature is a module with the same files: route →
controller → service, plus Zod validation and types.

```
src/
├── app.ts               Express app: security middleware, rate limits, routes
├── server.ts            Local server entry (api/index.ts is the Vercel entry)
├── config/              Environment variables, read in one place
├── lib/                 Clients: prisma, redis, stripe, cloudinary, ai, osm
├── middlewares/         auth, validateRequest, rateLimiter, error handler
├── modules/             auth, user, property, rentalRequest, payment,
│                        reviews, category, admin, ai, geo
└── utils/               ApiError, catchAsync, jwt, otp, email, cache, demo
prisma/
├── schema/              One .prisma file per model
├── migrations/
└── seed.ts              Demo accounts and 29 listings across Bangladesh
```

---

## API overview

All routes are under `/api`. A Postman collection is included in the repo.

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `/auth/verify-email`, `/auth/resend-otp`, `/auth/login`, `/auth/google`, `/auth/refresh-token`, `GET /auth/me` |
| Users | `PATCH /users/updateMe`, `/users/change-password` |
| Properties (public) | `GET /properties`, `/properties/:id`, `/properties/:id/commute`, `/categories`, `/geo/search` |
| Landlord | `GET/POST /landlord/properties`, `PUT/DELETE /landlord/properties/:id`, `POST /landlord/properties/images`, `GET /landlord/requests`, `PATCH /landlord/requests/:id` |
| Tenant | `POST/GET /rentals`, `GET /rentals/:id`, `POST /reviews` |
| Payments | `POST /payments/create`, `/payments/confirm`, `/payments/webhook`, `GET /payments`, `/payments/:id` |
| Admin | `GET /admin/users`, `PATCH /admin/users/:id`, `GET /admin/properties`, `/admin/rentals` |
| AI | `POST /ai/listing-draft` |

Responses share one shape: `{ success, statusCode, message, data }`.

---

## What I would improve next

- Automated tests for the payment and rental flows, and CI that runs lint,
  type-check and tests on every pull request
- Separate development, staging and production databases and Stripe keys
- Refresh-token rotation and revocation, and a "forgot password" flow
- Error tracking (for example Sentry) and alerts for failed webhooks
- Landlord payouts with Stripe Connect, and monthly recurring rent

---

## Running it locally

**Requirements:** Node.js 20+, a PostgreSQL database, a Redis instance, and a
Stripe test account. Cloudinary, Gmail SMTP, Google OAuth, Gemini and Groq
are only needed for the features that use them.

```bash
git clone https://github.com/fh-ratul/RentNest-backend.git
cd RentNest-backend
npm install            # also runs prisma generate
cp .env.example .env   # then fill in the values
```

Main variables in `.env` (see `.env.example` for all of them):

| Variable | What it is |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `PORT` | Port to listen on, for example `5000` |
| `APP_URL` | Frontend URL, used for CORS and Stripe redirects |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Token signing secrets (the frontend needs the same values) |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Stripe test keys |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_USER`, `REDIS_PASSWORD` | Redis connection |
| `INTERNAL_API_SECRET` | Shared with the frontend, lets the rate limiter trust the forwarded IP |

Set up the database and start the server:

```bash
npx prisma migrate deploy   # create the tables
npm run seed                # demo accounts and listings
npm run dev                 # http://localhost:<PORT>
```

To receive Stripe webhooks locally, install the Stripe CLI and run
`npm run stripe:webhook` in another terminal (it forwards to port 5000).

**Scripts:** `npm run build`, `npm run lint:check`, `npm run format:check`
(Biome).
