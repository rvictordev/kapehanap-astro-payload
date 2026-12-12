# Kapehanap V2

Kapehanap helps people discover coffee shops. This repository is the source of truth for the project: read its root guides before changing either application. The apps live in `apps/`; shared specifications, architecture, and agent guidance live at the root.

## Repository layout

```text
.
├── apps/
│   ├── cms/       # Payload CMS and admin/API
│   └── web/       # Astro public website
├── docs/          # Product specifications and architecture
├── skills/        # Project-specific working guide
├── AGENTS.md      # Instructions for work across this repository
├── package.json   # Root commands for both apps
└── pnpm-workspace.yaml
```

## Requirements

- Node.js `>=22.23.5`
- pnpm 9, 10, or 11 (pnpm is the configured package manager)
- Docker Desktop, for the local PostgreSQL database
- The database and environment variables configured by `apps/cms`

## Install and run both apps

First create the local CMS environment file and set a private Payload secret:

```bash
cp apps/cms/.env.example apps/cms/.env
```

From this repository root, install dependencies and start both apps:

```bash
pnpm install
pnpm dev
```

`pnpm dev` starts the local PostgreSQL service, waits until it is healthy, and runs the Payload CMS and Astro website concurrently. Their development URLs are printed in the terminal. Use `pnpm dev:cms` or `pnpm dev:web` to start one app by itself. Build both with `pnpm build`; run lint checks with `pnpm lint`.

`pnpm dev` needs Docker Desktop running. It starts PostgreSQL using credentials from `apps/cms/.env`. The database persists in a Docker volume; run `pnpm db:down` to stop its container. CMS environment variables are documented by `apps/cms/.env.example`. Keep real values in local `.env` files; commit only example files with placeholder values.

## Project references

- Start with [`AGENTS.md`](AGENTS.md) for repository-wide working rules.
- Read [`docs/PRODUCT_SPEC.md`](docs/PRODUCT_SPEC.md) for the current product scope and requirements.
- Read [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for boundaries between the website and CMS.
- Read [`skills/project-conventions/SKILL.md`](skills/project-conventions/SKILL.md) for implementation conventions.
- Each app also has its own `AGENTS.md` with framework-specific guidance.

## Git hygiene

The root `.gitignore` excludes dependency folders, generated output, local databases, uploads, environment secrets, logs, and OS files. Review `git status` before committing to ensure no credentials or private data are staged.
