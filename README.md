# MB Gifts – D1-Ready Masonry Catalog (Next.js 15 + Tailwind + Cloudflare D1)

This starter uses **Cloudflare D1** via Next.js **Edge** API routes (`cloudflare:env`) and provides a Masonry catalog UI.

## Quick Start (Local preview without DB)
You can run UI without DB by switching API calls to mock later, but here we set up D1 for real usage.

## Cloudflare D1 Setup (Recommended)

1. **Create a D1 database** (Cloudflare Dashboard or Wrangler CLI):
   ```bash
   wrangler d1 create mb_gifts_db
   ```

2. **Import schema and seed**:
   ```bash
   wrangler d1 execute mb_gifts_db --file=./db/schema.sql
   wrangler d1 execute mb_gifts_db --file=./db/seed.sql
   ```

3. **Bind D1 to Cloudflare Pages project**:
   - Pages → Your project → **Settings → Functions → D1 database bindings**
   - Add a binding named **`DB`** pointing to your D1 database.

4. **Deploy** (Cloudflare Pages → Create project → connect GitHub repo)
   - Framework: **Next.js**
   - Build command: `pnpm install && pnpm build` (or npm/yarn)
   - No special output dir needed.

> The API routes import `env` from `cloudflare:env` and expect a binding called `DB`.

## Local Dev Options

- If you use `wrangler pages dev` to emulate bindings locally, add a `wrangler.toml` like below and run:
  ```bash
  wrangler d1 create mb_gifts_db
  wrangler d1 execute mb_gifts_db --file=./db/schema.sql
  wrangler d1 execute mb_gifts_db --file=./db/seed.sql
  wrangler pages dev .
  ```

## Where Things Live

- **API (Edge)**: `app/api/products/route.ts`, `app/api/products/[slug]/route.ts`
- **Repo (fetches API)**: `lib/repos/d1Products.ts`
- **Types**: `lib/types.ts`
- **UI**: `components/*`, pages in `app/products/*`
- **DB schema/seed**: `db/schema.sql`, `db/seed.sql`

## Notes
- The UI is language-agnostic (content is English-only in seed). For i18n, extend DB schema or add a CMS later.
- For performance, consider caching layers (KV/Cache API) once data grows.
