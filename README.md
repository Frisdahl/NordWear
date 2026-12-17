# NordWear

A full-stack webshop for the fictional clothing brand NordWear, built as my bachelor exam project. Customers browse, filter and buy products with Stripe; admins manage products, orders and stock in a dashboard.

## Stack

- **Client:** React, TypeScript, Vite, React Router, Zustand, MUI, Recharts (`apps/client`)
- **Server:** Node.js, Express, TypeScript, Prisma on MySQL, Redis, Zod validation (`apps/server`)
- **Payments and services:** Stripe (checkout and webhooks), SendGrid email, Cloudinary images
- **Security:** JWT in httpOnly cookies, bcrypt, Helmet, rate limiting, HPP
- **Delivery:** Docker images, GitHub Actions CI (type-check, client and server tests, build) and CD (Prisma migrations), Render blueprint in `render.yaml`

## Architecture

npm workspaces monorepo. The server follows routes → controllers → services, with Prisma as the data layer and Zod schemas validating every request body. The client talks to the API through a typed service layer and keeps cart and auth state in Zustand stores.

## Run locally

```bash
npm install
# create apps/server/.env with DATABASE_URL, JWT, Stripe, SendGrid and Cloudinary values
npx prisma migrate dev
npm run db:seed
npm run dev
```

Or run MySQL, Redis, server and client together with Docker: `docker compose -f docker/docker-compose.yml up`.

| Command | What it does |
|---|---|
| `npm run typecheck` | Type-check both apps |
| `npm test` | Client and server tests |
| `npm run build` | Build both apps |

## Showcase

[![The NordWear homepage scrolling on a MacBook](docs/showcase/nordwear-homepage-loop-poster.webp)](docs/showcase/nordwear-homepage-loop.mp4)

The homepage scrolling on a MacBook mockup, as a 7 second seamless loop with no audio:

-   [`nordwear-homepage-loop.webm`](docs/showcase/nordwear-homepage-loop.webm) (VP9, 3680x2760, 60 fps)
-   [`nordwear-homepage-loop.mp4`](docs/showcase/nordwear-homepage-loop.mp4) (H.264, 2304x1728, 60 fps)

## Reviewer & Testing Information

To assist with reviewing and testing the application, here are the necessary credentials and instructions.

### User Accounts

For testing the application from different user perspectives, you can use the following pre-seeded accounts:

-   **Admin User:**
    -   **Email:** `admin@example.com`
    -   **Password:** `admin123`

-   **Standard User:**
    -   **Email:** `user@example.com`
    -   **Password:** `user123`

### Test Checkout (Stripe)

The application uses Stripe for payment processing. You can perform a complete checkout flow without using real money by using the following test card details at the payment step:

-   **Card Number:** `4242 4242 4242 4242`
-   **Expiration Date:** `12 / 26`
-   **CVC:** `123`
-   **Name on Card / Postal Code:** Any value can be used.