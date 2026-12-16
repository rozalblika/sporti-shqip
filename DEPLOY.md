# Deployment notes

## Vercel (recommended)

Add these environment variables in the Vercel dashboard:

- `DATABASE_URL` — PostgreSQL connection string (use Vercel Postgres or Neon).
- `DIRECT_URL` — Non-pooled PostgreSQL connection string for migrations.
- `NEXT_PUBLIC_SITE_URL` — Public URL of the deployment.
- `REVALIDATE_SECRET` — A random token for the on-demand revalidation endpoint.

Build command (set in `vercel.json`):

```bash
prisma generate && prisma migrate deploy && next build
```

## Docker Compose (local / self-hosted)

```bash
docker-compose up -d
npm run db:migrate
npm run db:seed
npm run build
npm start
```

## Health check

`GET /api/health` returns `{ ok: true }` if the database is reachable.

## Revalidation

`POST /api/revalidate?secret=<REVALIDATE_SECRET>` refreshes the digest and club feed after publishing.
