# Prostore

An e-commerce storefront built with **Next.js 15 (App Router)**, **React 19**, and **PostgreSQL**. Work in progress.

**Live demo:** [store-next-js-hazel.vercel.app](https://store-next-js-hazel.vercel.app)

## Features so far

- Home page with the latest products, fetched on the server
- Product details page with an image gallery, price, stock, and rating
- Light and dark mode
- Typed data layer with Prisma on a serverless Postgres database (Neon)
- Product schema validation with Zod
- Seed script with sample products

## Tech stack

Next.js 15 · React 19 · TypeScript · Prisma · PostgreSQL (Neon) · Tailwind CSS · shadcn/ui (Radix UI) · Zod · Lucide icons

## Run locally

1. Clone the repo and install dependencies:
   ```bash
   git clone https://github.com/reemsh2000/store-nextJs.git
   cd store-nextJs
   npm install
   ```
2. Add a `.env` file with your Postgres connection string:
   ```bash
   DATABASE_URL="postgresql://user:password@host/db"
   NEXT_PUBLIC_APP_NAME="Prostore"
   NEXT_PUBLIC_SERVER_URL="http://localhost:3000"
   ```
3. Create the tables, seed sample products, and start the dev server:
   ```bash
   npx prisma migrate dev
   npx tsx ./db/seed.ts
   npm run dev
   ```

---

By [Reem Shamia](https://www.linkedin.com/in/reem-shamia/)
