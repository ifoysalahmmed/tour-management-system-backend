# Tour Management API

A REST API for booking tours. Visitors browse tours by division and type, users book and pay through SSLCommerz, and admins manage tours, bookings, guides and users.

Built with TypeScript, Express 5, MongoDB and Redis. The web client is in [tour-management-system-frontend](https://github.com/ifoysalahmmed/tour-management-system-frontend).

## Features

- **Sign-in:** email and password or Google, with JWT access and refresh tokens
- **Email verification:** 6-digit codes stored in Redis, valid for 2 minutes, with one request allowed every 5 minutes
- **Roles:** super admin, admin, guide and user, checked on each protected route
- **Bookings:** the booking and its payment record are created in one MongoDB transaction
- **Payments:** SSLCommerz checkout, with a PDF invoice emailed after payment
- **Images:** uploaded to Cloudinary, and removed again if saving the record fails
- **Lists:** search, filter, sort, field selection and pagination on tours, bookings and users
- **Statistics:** booking, payment, tour and user figures for admins

## How a booking works

```mermaid
sequenceDiagram
  actor U as User
  participant A as API
  participant D as MongoDB
  participant S as SSLCommerz
  U->>A: POST /booking
  A->>D: Save booking (PENDING) and payment (UNPAID) in one transaction
  A->>S: Start a payment session
  S-->>A: Checkout page URL
  A-->>U: paymentUrl
  U->>S: Pay
  S->>A: Payment result
  A->>D: Mark payment PAID and booking CONFIRMED in one transaction
  A-->>U: Email the PDF invoice
```

If the payment fails or is cancelled, the booking and payment are both marked `FAILED` or `CANCELLED`.

## Getting started

### You need

- Node.js 20.19 or later
- MongoDB running as a replica set, because the API uses transactions (a MongoDB Atlas cluster works)
- Redis
- A Google OAuth client, an SSLCommerz sandbox store, a Cloudinary account and an SMTP account

### Run it

```bash
git clone https://github.com/ifoysalahmmed/tour-management-system-backend.git
cd tour-management-system-backend
npm install
cp .env.example .env   # then fill in your own values
npm run dev
```

The API runs at `http://localhost:5000/api/v1`. Open `http://localhost:5000/` to check that it's up.

On the first start, the API creates a super admin from the `SUPER_ADMIN_*` settings.

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Run with `tsx` and restart on changes |
| `npm run build` | Compile `src/` to `dist/` |
| `npm start` | Run the compiled build |
| `npm run lint` | Lint with ESLint |

### Settings

The API stops at startup and lists any required setting that is missing. [`.env.example`](.env.example) has them all, with sample values.

| Settings | Used for |
|---|---|
| `PORT`, `NODE_ENV`, `ALLOWED_ORIGINS`, `FRONTEND_URL` | Server, CORS and redirects to the web client |
| `DATABASE_URL` | MongoDB connection |
| `JWT_*`, `EXPRESS_SESSION_SECRET`, `BCRYPT_SALT_ROUNDS` | Tokens, the Google sign-in session and password hashing |
| `FORGET_PASSWORD_LIMIT_MIN` | Minutes between password reset emails |
| `SUPER_ADMIN_*` | The first super admin account |
| `GOOGLE_*` | Google sign-in |
| `SSL_*` | SSLCommerz store, gateway URLs and return URLs |
| `CLOUDINARY_*` | Image uploads and limits |
| `SMTP_*` | Outgoing email |
| `REDIS_*` | Redis connection |

SSLCommerz can't reach `localhost`, so to receive its payment notifications while developing, point `SSL_IPN_URL` at a public tunnel to your machine.

## API

All routes start with `/api/v1`. "Signed in" means any role, and "Admin" means admin or super admin.

### Authentication

Send the access token in the `Authorization` header on its own, **without** a `Bearer` prefix:

```http
Authorization: <access-token>
```

Signing in also sets `accessToken` and `refreshToken` as HTTP-only cookies. The API reads the refresh cookie at `/auth/refresh-token`. Other routes need the header.

| Method | Route | What it does | Access |
|---|---|---|---|
| `POST` | `/auth/login` | Sign in with email and password | Public |
| `POST` | `/auth/logout` | Clear the token cookies | Public |
| `POST` | `/auth/refresh-token` | Get a new access token | Refresh cookie |
| `POST` | `/auth/change-password` | Change your password | Signed in |
| `POST` | `/auth/set-password` | Add a password to a Google account | Signed in |
| `POST` | `/auth/forgot-password` | Email a reset link, valid for 10 minutes | Public |
| `POST` | `/auth/reset-password` | Set a new password | Reset token |
| `GET` | `/auth/google` | Start Google sign-in | Public |
| `GET` | `/auth/google/callback` | Finish Google sign-in | Google |
| `POST` | `/otp/send` | Email a verification code | Public |
| `POST` | `/otp/verify` | Verify an email address | Public |

### Users

| Method | Route | What it does | Access |
|---|---|---|---|
| `POST` | `/user/register` | Create an account | Public |
| `GET` | `/user` | List users | Admin |
| `GET` | `/user/me` | Get your profile | Signed in |
| `GET` | `/user/:id` | Get one user | Admin |
| `PATCH` | `/user/:id` | Update a user. Users and guides can only update themselves | Signed in |

### Tours

| Method | Route | What it does | Access |
|---|---|---|---|
| `GET` | `/tour` | List tours | Public |
| `GET` | `/tour/:slug` | Get one tour | Public |
| `POST` | `/tour/create` | Create a tour | Admin |
| `PATCH` | `/tour/:id` | Update a tour | Admin |
| `DELETE` | `/tour/:id` | Delete a tour and its images | Admin |
| `GET` | `/division` | List divisions | Public |
| `GET` | `/division/:slug` | Get one division | Public |
| `POST` | `/division/create` | Create a division | Admin |
| `PATCH` | `/division/:id` | Update a division | Admin |
| `DELETE` | `/division/:id` | Delete a division that has no tours | Admin |
| `GET` | `/tour-types` | List tour types | Admin |
| `GET` | `/tour-types/:id` | Get one tour type | Admin |
| `POST` | `/tour-types/create` | Create a tour type | Admin |
| `PATCH` | `/tour-types/:id` | Update a tour type | Admin |
| `DELETE` | `/tour-types/:id` | Delete a tour type that has no tours | Admin |

### Bookings and payments

You need a phone number and address on your profile before you can book.

| Method | Route | What it does | Access |
|---|---|---|---|
| `POST` | `/booking` | Book a tour and get a payment link | User, guide |
| `GET` | `/booking/my-bookings` | List your bookings | Signed in |
| `GET` | `/booking` | List all bookings | Admin |
| `GET` | `/booking/:id` | Get one booking | Admin |
| `PATCH` | `/booking/:id/status` | Change a booking's status | Admin |
| `PATCH` | `/booking/:id/assign-guide` | Assign a guide to a confirmed booking | Admin |
| `POST` | `/payment/init-payment/:bookingId` | Get a new payment link for an unpaid booking | User, guide |
| `GET` | `/payment/invoice/:paymentId` | Get the download link for your own invoice | Signed in |
| `POST` | `/payment/succeeded` | Return URL after a payment | SSLCommerz |
| `POST` | `/payment/failed` | Return URL after a failed payment | SSLCommerz |
| `POST` | `/payment/cancelled` | Return URL after a cancelled payment | SSLCommerz |
| `POST` | `/payment/validate-payment` | Payment notification (IPN), checked with SSLCommerz | SSLCommerz |

### Statistics

| Method | Route | What it does | Access |
|---|---|---|---|
| `GET` | `/stats/bookings` | Totals by status, most booked tours and recent bookings | Admin |
| `GET` | `/stats/payments` | Totals by status, amount paid and average payment | Admin |
| `GET` | `/stats/tours` | Totals by type and division, average starting cost | Admin |
| `GET` | `/stats/users` | Totals by role and account status, recent sign-ups | Admin |

### Searching and paging lists

`/tour`, `/user`, `/booking` and `/booking/my-bookings` accept these query parameters:

| Parameter | Example | What it does |
|---|---|---|
| `search` | `search=beach` | Case-insensitive text search |
| `sort` | `sort=-costFrom` | Sort by one or more fields. `-` means descending, and newest first is the default |
| `fields` | `fields=title,slug,costFrom` | Return only these fields |
| `page`, `limit` | `page=2&limit=20` | Paging: 10 per page by default, 100 at most |
| Any other field | `location=Sylhet` | Exact match on that field |

```bash
curl "http://localhost:5000/api/v1/tour?search=beach&sort=costFrom&fields=title,slug,costFrom&limit=5"
```

### Uploading images

Send `multipart/form-data` with the other fields as one JSON string in `data`:

| Route | File field |
|---|---|
| `/user/register`, `PATCH /user/:id` | `picture` |
| `/division/create`, `PATCH /division/:id` | `thumbnail` |
| `/tour/create`, `PATCH /tour/:id` | `images` (one or more) |

```bash
curl -X POST http://localhost:5000/api/v1/division/create \
  -H "Authorization: <access-token>" \
  -F 'data={"name":"Sylhet","description":"Tea gardens and hills"}' \
  -F "thumbnail=@sylhet.jpg"
```

Without an image, plain JSON works too.

### Responses

Every response has the same shape. Lists also include `meta`:

```json
{
  "success": true,
  "message": "Tours retrieved successfully",
  "meta": { "page": 1, "limit": 10, "total": 42, "totalPages": 5 },
  "data": []
}
```

Validation errors list each problem in `errorSources`:

```json
{
  "success": false,
  "message": "Request validation failed",
  "errorSources": [
    { "path": "guestCount", "message": "At least 1 guest is required" }
  ]
}
```

## Project structure

```
src/
  server.ts        connects to Redis and MongoDB, starts the server, creates the super admin
  app.ts           Express app: sessions, CORS, routes, error handling
  app/
    config/        settings, Passport, Redis, Cloudinary, file uploads
    middlewares/   sign-in and role checks, body validation, errors
    modules/       one folder per feature: route, controller, service, model, validation
    helpers/       Cloudinary uploads and PDF invoices
    errors/        error class and Mongoose error handling
    utils/         tokens, email and its templates, query builder
```

There are no automated tests yet.

## Author

Foysal Ahmmed Limon: [portfolio](https://foysals-portfolio.netlify.app/), [LinkedIn](https://www.linkedin.com/in/ifoysalahmmed/), [email](mailto:ifoysalahmmed@gmail.com)
