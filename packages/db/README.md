# @repo/db

Shared Prisma schema and generated client for the workspace. The NestJS API consumes this package; Prisma dependencies and database scripts live here.

## Commands

```sh
pnpm --filter @repo/db db:generate
pnpm --filter @repo/db db:migrate
pnpm --filter @repo/db db:deploy
pnpm --filter @repo/db db:studio
```

Set `DATABASE_URL` in the repository root `.env` file before running database commands. Client generation does not connect to the database, but schema validation and migration commands need the configured URL.

The generated client is written to `src/generated/prisma` and is recreated by `db:generate` or the package build. Do not edit generated files by hand.
