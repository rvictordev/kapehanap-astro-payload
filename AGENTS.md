# Repository instructions

Before making changes, read `README.md`, `docs/PRODUCT_SPEC.md`, `docs/ARCHITECTURE.md`, and `skills/project-conventions/SKILL.md`. Treat these as the shared project baseline; then read the relevant app's `AGENTS.md` and existing implementation. The app-level guides provide framework-specific details and do not replace this root product context.

## Boundaries

- `apps/cms/` owns Payload configuration, content schemas, editorial workflows, authentication, and CMS API behavior.
- `apps/web/` owns the Astro public experience and its presentation.
- Root files own shared specifications, guides, and commands that coordinate the applications.
- Keep application dependencies in their own app manifests. Keep root dependencies limited to tooling for the whole repository.

## Product and data consistency

- Follow the product requirements in `docs/PRODUCT_SPEC.md` and the app boundaries in `docs/ARCHITECTURE.md`.
- Keep data fields, public API behavior, URL expectations, and terminology consistent across CMS and web.
- Do not expose CMS secrets, admin-only fields, or server-only environment variables in public code.
- When an implementation changes an assumption or cross-app contract, update the relevant root docs and app-level documentation.

## Safety and repository hygiene

- Never copy credentials from local `.env` files into source, documentation, or examples.
- Keep local databases, uploads, generated files, and dependencies out of Git.
- Preserve existing app-level guides and framework conventions unless the user explicitly asks to revise them.
