# Fee Today

Fee Today is a monorepo for a coaching-centre fee management application.

## Apps

- `apps/api`: NestJS API
- `apps/web`: Next.js web application

## Shared tooling

- `@repo/db` owns the shared Prisma schema, generated client and database commands; the API consumes it as a workspace package.
- `@repo/oxlint-config` provides the Oxlint rules used by both apps.
- `@repo/typescript-config` provides shared TypeScript presets.
- The root Prettier configuration and Tailwind class sorter are shared across the workspace.
- Husky runs lint-staged before commits to lint and format staged files.

## Common commands

```sh
pnpm install
pnpm dev
pnpm lint
pnpm format
pnpm check-types
pnpm build
```

## Database

Set `DATABASE_URL` in the repository root `.env` file. Run database commands from the app root:

```sh
pnpm db:generate
pnpm db:validate
pnpm db:migrate
pnpm db:deploy
pnpm db:studio
pnpm db:reset
```
