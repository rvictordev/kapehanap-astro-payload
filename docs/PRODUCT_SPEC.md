# Kapehanap V2 product specification

## Product purpose

Kapehanap helps people find coffee shops that fit where they are and what they are looking for. The website is the public discovery experience; the CMS is the editorial workspace used to maintain trustworthy coffee shop information.

## Product principles

- Make local coffee discovery clear and useful on mobile and desktop.
- Present accurate, scannable shop details and useful paths to directions.
- Keep content manageable by the Kapehanap team through Payload.
- Design for accessibility, responsive layouts, and graceful empty/error states.
- Preserve the current Kapehanap visual direction already represented by the project assets and app implementation.

## Information to maintain

The CMS should be the source of truth for published coffee shop content. The content model should support the fields already present in the CMS and web implementation. Candidate shop information includes name, location/address, coordinates when available, description, hours, contact and social links, photos, amenities, publication status, and attribution/source metadata. Treat this list as a planning guide: inspect the current schemas before changing fields, and record approved changes here.

## Scope discipline

Do not invent business rules, data sources, user accounts, or public features that are not supported by existing code or an explicit product decision. When a requirement is unclear, record the assumption in the relevant feature documentation or ask for clarification before implementing irreversible data changes.

## Acceptance baseline

- Visitors can use the public site to browse published coffee shop content.
- Shop information presented publicly comes from the CMS/API contract and does not expose private fields.
- Discovery UI works across phone, tablet, and desktop viewport sizes.
- Loading, no-results, and request-failure states are handled clearly wherever data is fetched.
- Content editors can maintain published content through Payload's admin experience.
