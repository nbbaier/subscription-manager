# Coding standards

Formatting and lint belong to Biome (`bun run check:fix`). This file covers what Biome cannot see.

## Data

- Money is an integer number of cents (`costCents` / `cost_cents`). Divide by 100 only at the display edge.
- Timestamps are Unix milliseconds stored as integers. Format with `date-fns` at the display edge.
- IDs come from `nanoid()` exported by `app/lib/db/index.ts`.
- Columns are `snake_case` in SQL and `camelCase` in TypeScript. Enumerated columns (`billingFrequency`, `status`, `usageTrackingType`, `source`) are string unions on the service's interface; a new value goes into the union and the column comment in `schema.ts` together.

## API (`app/`)

- A new endpoint is a new `path` + `req.method` branch in `app/index.ts` that calls a service and returns `new Response(JSON.stringify(body), { headers })` with the shared CORS `headers`.
- Validation failures return 400 with `{ error }`; missing rows return 404 with `{ error }`. The outer `try/catch` turns everything else into 500.
- Services own all SQL. Parameterise with `db.query(sql).all(...params)`.
- A schema change edits `initializeDatabase()` in `app/lib/db/index.ts` and `app/lib/db/schema.ts`, then runs `bun run db:generate`.

## Frontend (`src/`)

- Server state goes through TanStack Query, keyed by resource (`["subscriptions"]`, `["subscriptions", id, "usage"]`).
- Fetch helpers build URLs from the module-level `API_BASE` and throw on `!res.ok` so Query surfaces the error.
- UI primitives are shadcn in `src/components/ui/`, added with `bunx shadcn@latest add <name>`; composed components go in `src/components/`.
- Charts are Recharts, one component per file under `src/components/charts/`.

## Tests

- Runner is Vitest: `bun run test`. Test files sit beside the code they cover as `*.test.ts` / `*.test.tsx`.
- `vitest.config.ts` is deliberately separate from `vite.config.ts`: the TanStack Start and Nitro plugins break under the test runner, so keep them out of it.
- Service tests point `DB_PATH` at a throwaway file or `:memory:` so `subscriptions.db` stays untouched.
- Component tests use Testing Library; the config already sets the jsdom environment.
