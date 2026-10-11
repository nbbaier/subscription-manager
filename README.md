# Subscription Manager

A local-first app to track subscriptions, measure actual usage, and make data-driven decisions about what to keep or cancel.

## Features

- **Subscriptions** — add, edit, delete; categories, billing frequency, status (active / paused / cancelled / trial)
- **Usage tracking** — manual "I used this today" logging, batched events from the browser extension, and API integrations (GitHub, Spotify)
- **Analytics** — spending trend and breakdown by category, usage trends, value scores, cost leaderboard, and alerts for unused, low-value, high-cost, or trial-ending subscriptions
- **Recommendations** — cancel / keep suggestions and overlap detection between similar services
- **ROI** — value rankings, annual summary, industry comparison, what-if scenarios
- **Decision log** — record keep / cancel decisions with reasoning, review dates, and realised savings
- **CSV import** — bulk-load subscriptions
- **Local SQLite** — everything lives in `subscriptions.db` on your machine; no cloud, no accounts

## Tech stack

| Layer     | Choice                                                              |
| --------- | ------------------------------------------------------------------- |
| Runtime   | Bun                                                                 |
| API       | `Bun.serve` REST server, raw SQL over `bun:sqlite`                  |
| Frontend  | React 19, TanStack Start / Router / Query, Vite, Tailwind CSS 4, shadcn/ui, Recharts |
| Schema    | Drizzle Kit for migrations (`drizzle/`)                             |
| Tooling   | Biome (lint + format), Vitest, TypeScript                           |
| Extension | Chrome extension (Manifest V3) in `extension/`                      |

## Project structure

```
app/
  index.ts              # REST API: every route, matched on path + method
  lib/db/index.ts       # bun:sqlite connection, CREATE TABLE statements, nanoid()
  lib/db/schema.ts      # Drizzle mirror of the schema, used by drizzle-kit only
  lib/services/         # one module per domain; all SQL lives here
  lib/integrations/     # GitHub and Spotify usage sync
src/
  routes/               # TanStack Router pages (index, subscriptions, analytics, decisions)
  components/           # charts, dialogs, shadcn ui primitives
extension/              # Chrome extension; see extension/README.md
drizzle/                # generated migrations
plan.md                 # phase-by-phase design
```

## Getting started

Requires [Bun](https://bun.sh).

```bash
bun install
```

Dev runs as two processes in separate terminals:

```bash
bun run dev:api   # API on http://localhost:3000 (creates subscriptions.db on first run)
bun run dev       # frontend on http://localhost:3001
```

The frontend reads the API location from `VITE_API_BASE_URL`, defaulting to `http://localhost:3000`.

## Scripts

| Script                | Purpose                                   |
| --------------------- | ----------------------------------------- |
| `bun run dev`         | Vite dev server for the frontend          |
| `bun run dev:api`     | API server with file watching             |
| `bun run build`       | Production build of the frontend          |
| `bun run check:fix`   | Biome lint + format, applying fixes       |
| `bun run typecheck`   | `tsc --noEmit`                            |
| `bun run test`        | Vitest                                    |
| `bun run db:generate` | Generate a Drizzle migration from `schema.ts` |
| `bun run db:studio`   | Drizzle Studio against `subscriptions.db` |

## API

All routes live under `/api` and return JSON. The complete route table is `app/index.ts`; by resource:

- `/api/subscriptions` — CRUD, `stats`, `import-csv`, and per-subscription `usage`, usage `stats`, and value score
- `/api/usage/batch` — batched usage events from the extension
- `/api/analytics` — `value-scores`, `alerts`, `spending-by-category`, `spending-trend`, `cost-leaderboard`, `usage-trends`, `compute-stats`
- `/api/recommendations` — list, `overlaps`, `summary`
- `/api/roi` — `stats`, `value-rankings`, `annual-summary`, `industry-comparison`, `what-if`
- `/api/decisions` — CRUD, `pending-reviews`, `savings`
- `/api/integrations` — list, per-service connect / OAuth callback / disconnect
- `/api/domain-mappings` — domain-to-subscription mapping for the extension, `bulk`, `config`

Example:

```bash
curl -X POST http://localhost:3000/api/subscriptions \
  -H "Content-Type: application/json" \
  -d '{"name":"Netflix","costCents":1549,"billingFrequency":"monthly","category":"streaming"}'
```

Money is stored as integer cents; timestamps are Unix milliseconds.

## Data

All data is in `subscriptions.db`. Back it up by copying the file. It is gitignored.

## Contributing

Conventions for agents and humans: `AGENTS.md` and `CODING_STANDARDS.md`.

## License

MIT
