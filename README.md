# Baseline

**Track less, know more.** A personal, single-user tracker for food, training and body stats. It is a mobile-first web app (installable as a PWA), and it has an MCP server so Claude can read and log your data in conversation.

- **Food:** a food library, barcode scanning (OpenFoodFacts), saved multi-item meals, recurring defaults (for example a daily breakfast), and macros plus fiber, sugar, salt and sodium. Restaurant and eyeballed meals get a calorie contingency (+20% / +50%) to make up for under-counting.
- **Training:** strength lifts with history and PRs, cardio sessions with GPS routes, and a rest timer.
- **Body:** weight, body-fat, waist and other tape measurements, with BMI, body-fat and waist-to-height charts that show the health cutoffs, plus a weight prediction.
- **Health:** bloodwork, medication doses and check-ins, day status (unwell, injured, vacation, work trip), and a printable doctor report.
- **Integrations (optional):** Google Health (activity, sleep, resting HR), Withings (scale weight and body composition), Anthropic (AI fiber estimates).
- **Claude:** a 33-tool MCP server for Claude Desktop. See [`mcp/README.md`](mcp/README.md).

There are no user accounts: one password protects one person's data.

## Tech stack

- [Next.js 16](https://nextjs.org) (App Router, Turbopack). Note that `proxy.ts` replaces `middleware.ts` in this version.
- React 19, Tailwind CSS v4, Recharts
- [Drizzle ORM](https://orm.drizzle.team) on libSQL: a local SQLite file in development, [Turso](https://turso.tech) in production
- `@modelcontextprotocol/sdk` for the MCP server, `@anthropic-ai/sdk` for fiber estimates
- Node's built-in test runner (`node --test`) with `tsx`

## Run it locally

You need Node.js 20 or later (CI uses 20) and npm.

```bash
git clone https://github.com/sebastianjshaw/health-tracker.git
cd health-tracker
npm install
cp .env.example .env.local
```

Edit `.env.local`. At minimum, set `APP_PASSWORD` to the password you want, and set `SESSION_SECRET` to a long random string:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Then create the database and start the app:

```bash
npm run db:push    # creates the tables in local.db
npm run db:seed    # optional: 7 sample foods and 3 recurring defaults (run once only; it doesn't de-duplicate)
npm run dev
```

Open <http://localhost:3000> and sign in with your `APP_PASSWORD`. Then open the account menu (top right) and go to **Profile** to set your height, sex, birth date and goals. BMI, waist-to-height and the calorie targets all depend on these.

## Environment variables

Everything is read from `.env.local` (git-ignored). [`.env.example`](.env.example) lists every variable with notes.

| Variable | Required | What it's for |
|---|---|---|
| `APP_PASSWORD` | Yes | The login password. The app won't start in production without it. |
| `SESSION_SECRET` | Yes | Signs the session cookie. The app won't start in production without it. |
| `DATABASE_URL` | No | Defaults to `file:local.db`. Use `libsql://…` for Turso. |
| `DATABASE_AUTH_TOKEN` | With Turso | The Turso database token. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | No | Turn on the Google Health connection. |
| `WITHINGS_CLIENT_ID`, `WITHINGS_CLIENT_SECRET` | No | Turn on the Withings connection. |
| `CRON_SECRET` | For scheduled sync | Protects `/api/cron/sync`. Without it, the endpoint returns 401. |
| `ANTHROPIC_API_KEY` | No | AI fiber estimates for foods saved without a fiber value. Without it, fiber is left blank. |
| `ALLOW_REMOTE_DB_PUSH` | No | Set to `1` to let `db:push` change a remote database (see below). |

## Database

The schema is in [`db/schema.ts`](db/schema.ts) and is applied with `drizzle-kit push`. There are no migration files.

- `npm run db:push` targets the `DATABASE_URL` in `.env.local`. If that points at a remote (Turso) database, the push is refused unless you run it as `ALLOW_REMOTE_DB_PUSH=1 npm run db:push`. This guard exists because a push can change live data.
- `npm run db:studio` opens Drizzle Studio on the same database.
- To use Turso, create a database, then set `DATABASE_URL=libsql://<db>.turso.io` and `DATABASE_AUTH_TOKEN`. Use the same values in your deployment so the web app and the MCP server share one database.

## Integrations

Each integration is optional. Once its variables are set, connect it from **Settings → Connections**.

**Google Health** (activities, sleep, resting heart rate)
1. In Google Cloud, create an OAuth client of type *Web application* and enable the Google Health API.
2. Add these redirect URIs: `http://localhost:3000/api/integrations/google/callback`, plus `https://<your-domain>/api/integrations/google/callback` if you deploy.
3. Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`. The app asks for read-only activity, health-metrics and sleep scopes.

**Withings** (weight and body composition from the scale)
1. Create an app on the [Withings developer portal](https://developer.withings.com).
2. Register the callback URL `https://<your-domain>/api/integrations/withings/callback`, or the `localhost` version for development.
3. Set `WITHINGS_CLIENT_ID` and `WITHINGS_CLIENT_SECRET`. Near-instant syncing uses Withings' notify webhook (`/api/integrations/withings/notify`), which only works on a publicly reachable deployment. Locally, use the sync button instead.

**Barcode lookups** use the public OpenFoodFacts API and need no key.

## Deploying (Vercel)

1. Import the repository into Vercel.
2. Add the environment variables: `APP_PASSWORD`, `SESSION_SECRET`, the Turso `DATABASE_URL` / `DATABASE_AUTH_TOKEN`, `CRON_SECRET`, and any integration keys. A local SQLite file doesn't persist on Vercel, so use Turso.
3. Create the tables in Turso from your machine: `ALLOW_REMOTE_DB_PUSH=1 npm run db:push`, with `.env.local` pointing at Turso.
4. Add your production callback URLs to the Google and Withings apps.

Background sync calls `/api/cron/sync` with `Authorization: Bearer $CRON_SECRET`. Two things call it:
- **Vercel cron**, from [`vercel.json`](vercel.json), twice a day. Vercel sends the header automatically when `CRON_SECRET` is set. `vercel.json` also pins the region to `dub1`, so change that if you're far from Dublin.
- **A GitHub Action**, [`.github/workflows/sync.yml`](.github/workflows/sync.yml), every 30 minutes during waking hours. **Its endpoint URL is hard-coded to the original deployment.** Change it to your own domain and add `CRON_SECRET` as a repository secret, or disable the workflow.

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs typecheck, lint and tests on every push.

## Claude (MCP server)

`mcp/server.ts` is a local stdio MCP server that talks directly to the same database as the web app. Point Claude Desktop at it with `npx tsx /absolute/path/to/health-tracker/mcp/server.ts`, and pass `DATABASE_URL` / `DATABASE_AUTH_TOKEN` in its `env`. The full setup and tool list are in [`mcp/README.md`](mcp/README.md).

## Scripts

```bash
npm run dev          # dev server
npm run build        # production build
npm run typecheck    # route types + tsc
npm run lint         # eslint
npm test             # unit tests (lib/*.test.ts)
```

One-off importers in `scripts/` do a **dry run by default**. Add `--apply` to write. Each one targets whatever `DATABASE_URL` the env file points at:

```bash
node --env-file=.env.local --import tsx scripts/import-mfp.ts      # MyFitnessPal data export (.xlsx)
node --env-file=.env.local --import tsx scripts/import-strava.ts   # Strava bulk export
node --env-file=.env.local --import tsx scripts/import-gpx-hikes.ts
node --env-file=.env.local --import tsx scripts/import-races.ts
```

`db/backfill-*.ts` are idempotent backfills, for example `npx tsx db/backfill-fiber.ts --dry`. The file header of each script lists its arguments.

## Project layout

```
app/            routes (App Router): (main)/ pages, api/ (cron, integrations, barcode), login
components/     UI, grouped by page (today, food, stats, activity, …)
lib/            data access, server actions, calculations (+ tests), integrations
db/             Drizzle schema, client, seed and backfills
mcp/            Claude Desktop MCP server
scripts/        one-off importers and migrations
proxy.ts        auth gate (Next 16's replacement for middleware)
```
