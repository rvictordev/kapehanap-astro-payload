# Architecture

## Repository map

- `apps/cms/`: Payload CMS application built on Next.js. Owns the admin panel, authentication, content schemas, database adapter, and content API.
- `apps/web/`: Astro public website. Owns public routes, page composition, presentation, and browser-side interactions.
- Repository root: product guidance, shared conventions, and pnpm commands for coordinating the apps.

## Development commands

Run `pnpm install` once from the root, then `pnpm dev` to run both app development servers. Use `pnpm dev:cms` or `pnpm dev:web` for one app. Root build and lint commands delegate to each app.

## Data flow and boundaries

Payload is the source of truth for managed coffee shop content. The web app consumes public CMS data through the API or an explicitly configured server-side integration. Keep the contract narrow and intentional: public output should include only published content and fields required by the visitor experience. Secrets and privileged Payload operations stay in server-only CMS code.

When changing a collection, update Payload types through its existing generation scripts and review all web consumers of the changed fields. Document meaningful cross-app contract changes here and in the product spec.

## Environment and persistence

Each application owns its framework configuration and environment variables. See `apps/cms/.env.example` for CMS setup. Use local `.env` files for real values and never commit secrets. The CMS's database adapter and persistent media configuration are owned by the CMS app.

## Deployment

The apps may deploy independently. Configure CMS database, secret, and public API origin in the CMS host environment, and configure the web app's public CMS endpoint in its host environment. Keep deployment-specific credentials outside the repository. Record a change here if the apps move to a shared deployment or the data flow changes.
