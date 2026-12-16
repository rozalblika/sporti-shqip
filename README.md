# Sporti Shqip

Lajmet e Serie A dhe Superligës në shqip, çdo mëngjes. Çdo transferim tregon qartë burimin: i konfirmuar, nga një gazetë e emëruar, apo thjesht zë.

## Stack

- Next.js 14 (App Router) + TypeScript
- Tailwind CSS
- Prisma ORM + PostgreSQL
- Reader preferences stored in `localStorage` (no accounts in this first cut)

## Run locally

```bash
# 1. Start Postgres
docker-compose up -d

# 2. Copy environment file and install dependencies
cp .env.example .env
npm install

# 3. Run migrations and seed data
npm run db:migrate
npm run db:seed

# 4. Start dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Build for production

```bash
npm run build
npm start
```

## Useful commands

| Command | What it does |
|---|---|
| `npm run db:migrate` | Apply Prisma migrations |
| `npm run db:deploy` | Deploy migrations in CI / production |
| `npm run db:seed` | Seed sample stories, clubs and matches |
| `npm run db:reset` | Reset the database and re-seed |
| `npm run typecheck` | Run TypeScript checks |

## Deploy to Vercel

1. Push the repo to GitHub.
2. Import the project in Vercel.
3. Add the environment variables from `.env.example`:
   - `DATABASE_URL`
   - `DIRECT_URL`
   - `NEXT_PUBLIC_SITE_URL`
   - `REVALIDATE_SECRET`
4. Vercel runs `prisma generate && prisma migrate deploy && next build` automatically.

## Brand

- Name: Sporti Shqip
- Colors: `#1B3A6B`, `#E8502A`, `#F7F8FA`, `#1A1D24`
- Type: System sans, heavy condensed-feel headlines, roomy body
- Signature: orange diagonal slash before section titles and source badges
