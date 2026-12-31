# Bookly: Local Service Booking Platform

A web app for finding local businesses (hairdressers, clinics, sports pitches and more), seeing their free time slots and booking an appointment. It has three roles: customer, business owner and admin.

Course project for SENG 330, OSTİM Technical University. Built by a Scrum team of 7. The interface is in Turkish.

> The listed businesses and their first reviews are fictional. The app takes no payments.

## Screenshots

| Home screen | Booking receipt |
|---|---|
| <img src="docs/images/home.jpg" alt="Bookly home screen with search, categories and a business card" width="280"> | <img src="docs/images/receipt.jpg" alt="Receipt of a confirmed booking with date, time, service and price" width="440"> |

## Features

- **Customers** search businesses, book, reschedule or cancel, message the business, and review a visit once it has taken place.
- **Business owners** manage appointments, services, opening hours, photos and the layout of their page.
- **Admins** approve new businesses, manage users and roles, and moderate reviews.
- **Assistant (optional)** suggests businesses from a plain-language request through the Claude API. Without an API key it falls back to keyword matching.

## Backend highlights

- **No double bookings:** the server compares the full duration of each appointment and answers an overlapping request with `409 Conflict`.
- **Authentication:** 7-day JWT sessions, bcrypt password hashing and optional Google sign-in with server-side token verification.
- **Authorization:** protected routes check role and ownership on the server and read the role from the database on each request. Users cannot choose the admin role at sign-up; only addresses in `ADMIN_EMAILS` or invited by an admin get it.
- **Login throttling:** an account is locked for 15 minutes after 10 failed attempts.
- **Cancellation rule:** customers can cancel or reschedule until 2 hours before the start.
- **Private documents:** only the owner and admins can download a business's uploaded documents.

## Tech stack

| Part | Technologies |
|---|---|
| Frontend | TypeScript, React 19, React Native Web, Expo Router, NativeWind |
| Backend | Node.js, Express 5, jsonwebtoken, bcryptjs |
| Storage | JSON file (`db.json`) |
| Tests | Node.js built-in test runner |

## Architecture

![Client-server architecture: the Expo client calls the Express REST API, which handles authorization and stores data in db.json](docs/images/architecture.png)

## Run locally

Requires Node.js 20 or newer.

```bash
# Terminal 1: API on http://localhost:5000
cd bookly-backend
cp .env.example .env
npm install
npm start

# Terminal 2: web app on http://localhost:8081
cp .env.example .env
npm install
npx expo start --web
```

- There are no ready-made accounts. Create one in the app.
- To get an admin account, put your own address in `ADMIN_EMAILS` and register with it.
- Google Maps, Google sign-in and the assistant need your own keys. The rest works without them.

## Main API endpoints

| Method | Path | Access |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Public |
| GET | `/api/businesses/:id/busy` | Public, doesn't reveal who booked |
| GET, POST | `/api/appointments` | Signed in |
| PUT | `/api/appointments/:id/reschedule` | Customer, that business's owner, admin |
| DELETE | `/api/appointments/:id` | Customer, that business's owner, admin |
| PUT | `/api/businesses/:id` | That business's owner, admin |
| POST | `/api/reviews` | Customer, once per past appointment |
| GET, POST | `/api/messages/:businessId` | Customer and that business's owner |
| GET, PUT, POST, DELETE | `/api/admin/*` | Admin |

The full list is in `bookly-backend/server.js`.

## Tests

```bash
cd bookly-backend
npm test
```

23 API tests cover overlapping bookings, access to other users' data, the 2-hour rule, login lockout, private documents, reviews and messaging.

## Known limitations

- `db.json` suits a single server. A real deployment needs a database such as PostgreSQL.
- Email addresses aren't verified at sign-up.
- The server accepts the service price and duration sent by the client instead of looking them up.

## Team

Built together by a team of 7. My role was Product Owner.

## Third-party notices

The project started from an Expo template; its MIT license is in `third-party/`. Fonts use the SIL Open Font License (`assets/fonts/`).
