# Kapehanap CMS

Payload CMS application for the Kapehanap V2 monorepo. This app is managed from the repository root; the database adapter is PostgreSQL.

## Start the project

From the repository root:

```bash
cp apps/cms/.env.example apps/cms/.env
# Set a private PAYLOAD_SECRET in apps/cms/.env
pnpm install
pnpm dev
```

The root `pnpm dev` command starts PostgreSQL through Docker Compose, then runs both the CMS and Astro website. The CMS admin is available at [http://localhost:3000/admin](http://localhost:3000/admin). To start only this app, run `pnpm dev:cms` from the root. Stop the local database with `pnpm db:down`.

Docker Desktop must be running for `pnpm db:up` and `pnpm dev`.

## CMS commands

Run these from the repository root:

```bash
pnpm --dir apps/cms generate:types
pnpm --dir apps/cms generate:importmap
pnpm --dir apps/cms lint
pnpm --dir apps/cms test
```

## Current collections

- `users`: Payload admin authentication.
- `media`: uploaded media with required alt text.

The Payload-specific skill and reference guides are in `.agents/skills/payload/`.
