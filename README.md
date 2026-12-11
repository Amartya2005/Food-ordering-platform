# Real-time Food Ordering Platform

One API that serves three kinds of users (customers, restaurant owners and admins), with live order status pushed over Socket.IO.

**Stack:** React 18 + Vite · Node.js + Express 5 · MySQL (mysql2) · Socket.IO · JWT auth · Jest + Supertest

## What it does

- **Customers** browse restaurants and menus, place orders and watch the order status update live.
- **Restaurant owners** manage their menus (ownership enforced in middleware) and move orders through their states.
- **Admins** manage users and restaurants, verify new restaurants and see an analytics overview.

## How it's built

```
React (Vite)  ──REST──▶  Express API  ──▶  MySQL
      ▲                       │
      └──── Socket.IO ◀───────┘   (live order status)
```

- Role checks live in middleware (`authMiddleware`, `roleMiddleware`, `menuOwnershipMiddleware`), so every route states who may call it.
- Request validation, rate limiting (separate limits for auth, admin and order routes), Helmet, CORS and a global error handler.
- Image uploads through Multer with Cloudinary.

## Project layout

```
backend/    Express API: routes, controllers, services, middleware, validations, tests
Frontend/   React + Vite client
```

## Run it locally

```bash
# API
cd backend
cp .env.example .env      # fill in MySQL, JWT and Cloudinary values
npm install
npm run db:setup          # create tables and seed sample data
npm run dev

# Client
cd ../Frontend
cp .env.example .env
npm install
npm run dev
```

## Tests

API tests for auth, orders and admin routes, written with Jest and Supertest:

```bash
cd backend
npm test
```
