# Zequel Website

The public marketing site: home, features, pricing, docs, blog, about, and contact.

Next.js 16 · React 19 · Tailwind v4 · Supabase (content and contact forms)

## Getting started

```bash
pnpm install
cp .env.example .env.local   # fill in the values
pnpm dev                     # http://localhost:3000
```

Other scripts: `pnpm build`, `pnpm start`, `pnpm type-check`.

## Content

Page content is read from the CMS tables in the shared Supabase project (managed in **zequel-admin**; schema in that repo's `db/admin-extend.sql`). If the database is unreachable the site falls back to the static copy in `lib/site/fallbacks.ts`. Contact and bug-report forms write to the support tables from `support-center.sql` in the platform repo.
