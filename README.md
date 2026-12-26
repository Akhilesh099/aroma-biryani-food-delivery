# Aroma Biryani — Food Ordering & Delivery

A Swiggy-style restaurant ordering site for Aroma Biryani and Bombay Special
Chinese Food. Customers browse the menu, build a cart, choose UPI or cash on
delivery, and track an order. Admin and delivery-partner portals support
restaurant operations.

## Showcase

These are screenshots of the local app; no customer orders or account data are
included.

![Aroma Biryani storefront](screenshots/storefront.png)

![Menu and ordering screen](screenshots/menu.png)

![Admin sign-in](screenshots/admin-login.png)

![Backend health endpoint](screenshots/backend-health.png)

## Features

- Menu search and filters for category and vegetarian/non-vegetarian items.
- Product variants, cart, customer details, location, UPI/QR and cash-on-delivery
  options.
- Private order tracking using an order ID and customer-specific tracking token.
- Main-admin tools for products, availability, pricing, orders, settings, audit
  history, and delivery-partner accounts.
- Delivery-partner portal for accepting assigned work, opening directions, and
  updating delivery status.
- Supabase Auth and PostgreSQL with row-level security (RLS).

## Backend overview

```text
Customer storefront ─┐
Admin dashboard ─────┼── Supabase Auth + PostgreSQL (RLS)
Delivery portal ─────┘
       │
       └── POST /api/admin/subadmins
           verifies the signed-in main admin before using the server-only
           Supabase service-role key to create delivery-partner accounts
```

The browser uses the Supabase publishable key. Products, settings, orders,
profiles, price history, and activity history are stored in Supabase. RLS and
database triggers restrict staff access and delivery status changes.

`GET /api/health` is a liveness endpoint for checking that the Next.js backend
is responding; it does not test the Supabase connection.

## Local development

Requirements: Node.js 20.9 or newer and npm.

1. Install dependencies: `npm ci`.
2. Copy `.env.example` to `.env.local` and set the Supabase project URL and
   publishable key.
3. Apply `supabase/migrations/20261220220000_initial_schema.sql` in the
   Supabase SQL Editor.
4. Start the app with `npm run dev` and open <http://localhost:3000>.

To enable admin-created delivery-partner accounts, also set the Supabase
service-role key as `SUPABASE_SERVICE_ROLE_KEY`. Keep it server-side; never
prefix it with `NEXT_PUBLIC_`. The migration pre-invites the main-admin email.
Create that user in Supabase Auth, then sign in at `/admin/login`. The main
admin can create delivery accounts from the **Sub-Admins** tab; partners sign
in at `/delivery/login`.

Without Supabase settings, the storefront uses its local menu preview, but
orders and account changes are not saved.

## Deployment

Deploy this Next.js project to Vercel or another Node.js host. Configure
`NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` for the
browser. Configure `SUPABASE_SERVICE_ROLE_KEY` only as a server-side deployment
secret. Never commit `.env.local` or real keys.

Run the available checks with `npm run lint` and `npm run build`.
