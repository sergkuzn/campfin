# Environments

> [!WARNING]
> Instant Cloud (hosted InstantDB) has closed new signups and shuts down on 31 August 2027.
> These instructions assume an InstantDB app, which may now mean a
> [self-hosted](https://www.instantdb.com/docs/self-hosting) one. See
> [the README](../README.md#instantdb-is-shutting-down).

Local runs and hosted builds use the same production InstantDB app. Changes made
through the local server affect real camp data. Set `VITE_INSTANT_APP_ID` in
`.env.prod.local` for `pnpm vite:prod` and `pnpm build:prod`, or in the host's
build settings for `pnpm build`.

## Hosting and CI

Vercel Git deployments are disabled for every branch in `vercel.json`.
GitHub Actions runs lint, type checks, tests and a local build on every branch push.
Schema and permission changes require a manual `pnpm db:push:prod`.
