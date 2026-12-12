---
name: kapehanap-project-conventions
description: Use when planning, implementing, or reviewing work across the Kapehanap V2 Astro and Payload repository.
---

# Kapehanap V2 project conventions

## Read first

1. Root `AGENTS.md` for shared instructions.
2. `docs/PRODUCT_SPEC.md` for product scope.
3. `docs/ARCHITECTURE.md` for application boundaries and data flow.
4. The relevant app's `AGENTS.md`, package manifest, and existing implementation.

## Choose the right app

- Put Payload schemas, hooks, access rules, admin changes, and database behavior in `apps/cms/`.
- Put visitor-facing routes, components, styles, and browser interactions in `apps/web/`.
- Put shared requirements or cross-app decisions in root `docs/` and keep root scripts focused on orchestration.
- Follow app-level agent guides for framework-specific workflows. Preserve those guides unless the user requests a change.

## Cross-app changes

- Treat Payload as the content source of truth and the Astro website as a consumer of public content.
- Check how the CMS exposes a field and every web consumer before changing the content contract.
- Regenerate types using existing CMS scripts when schemas change.
- Keep private data and credentials server-side; examples use placeholders only.
- Update the product or architecture docs when a decision affects future work.

## Interface quality

- Preserve Kapehanap's coffee discovery purpose and established design direction.
- Make changes responsive and accessible, with clear loading, empty, and error states for data-backed experiences.
- Reuse patterns already present in the relevant app before introducing new dependencies or conventions.

## Git hygiene

- Keep `.env` files, dependencies, local databases, uploads, build output, and generated caches out of commits.
- Do not include real user or business credentials in examples, logs, screenshots, or docs.
