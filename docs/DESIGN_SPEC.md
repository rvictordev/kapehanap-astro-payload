# Kapehanap Web Design Specification

This document records the approved visual system and interface patterns for the public café discovery site. It follows the selected **Café Docket** direction and the Kapehanap Elements & Assets reference.

## Product scene

Kapehanap is a Tagum City café directory. Visitors search by café name, street, or area, compare address details, and use the result list and map together to decide where to go. The directory and location information lead the page; promotional content stays secondary.

The brand voice is **“Next coffee stop mo, nandito na.”** Keep copy direct, warm, and locally grounded. Do not claim hours, proximity, or address verification unless the underlying data supports it.

## Color tokens

| Token | Value | Use |
| --- | --- | --- |
| `--cream` | `#F8F7F5` | Main page surface and quiet input backgrounds |
| `--white` | `#FFFFFF` | Header, result list, controls, and popovers |
| `--burgundy` | `#68263B` | Wordmark, navigation, links, headings, selected map marker |
| `--burgundy-deep` | `#421323` | Contrast color on coral controls |
| `--coral` | `#EA634F` | Primary action, available markers, selected result accent |
| `--coral-hover` | `#D94F3D` | Hover and active coral state |
| `--ink` | `#211D1F` | Main text and headlines |
| `--muted` | `#71686A` | Supporting text and secondary labels |
| `--border` | `#E8E1E1` | Dividers and control outlines |
| `--map` | `#ECE8E6` | Map surface |

Use cream and white for most surfaces, burgundy for identity and navigation, and coral for actions, selected-result accents, and location markers. Keep contrast and visible keyboard focus clear.

## Typography

- Use one sans-serif family throughout: `Inter`, then system sans-serif fallbacks.
- Page heading: 36–64 px, soft-black, medium or semibold, tight line height and tracking.
- Section headings: around 22 px, semibold.
- Body copy: 14–15 px with a comfortable line height.
- Eyebrows: 10–11 px, uppercase, semibold, and tracked.
- Result names: 15–17 px semibold; addresses: 10.5–12 px with readable line height; metadata: 10 px.

Do not introduce a serif display face or a second typographic voice for café content.

## Components and layout

- **Header:** centered floating panel, fixed 10 px from the top, maximum width 1080 px, 60 px tall, 12 px corner radius, soft border, translucent cream surface, and restrained shadow. Keep it fixed at all scroll positions. It contains only the burgundy `k.` mark and wordmark, a search field, and a square menu button.
- **Hero:** use a 1980 px maximum-width, viewport-height landing banner. On desktop, the map fills the right 60% from the top to the bottom of the viewport. The left 40% holds the guide copy and popular mood filters, with only a rounded center tab protruding over the map edge. Use Open Now, Matcha, Study Friendly, Quiet Place, and Aesthetic as direct links to their matching filters on the live directory while V2 has only sample content. Keep the sample count explicit and mark V2 pin positions as illustrative until coordinates are verified. On phones, split the viewport vertically into an information half and a full-width map half; put a full-directory CTA in the map section.
- **Search:** centered, 42 px tall, cream-tinted surface, soft border, search icon, and the prompt “Search cafés, streets, or areas.” Cap the field at 360 px on desktop, 320 px on tablet, 220 px on phones, and 170 px on narrow phones so the logo and menu retain room.
- **Menu:** right-side cream drawer over a subdued backdrop. Include links to café results, the map, and listing corrections. Closing by the close button, backdrop, Escape, and navigation must work; keyboard focus stays within the open drawer.
- **Primary action:** coral fill with deep burgundy text. Secondary controls use a white surface, soft border, and burgundy text. Controls have clear labels and touch-friendly hit areas.
- **Area filter:** native select styled as a 40 px white control with a location icon. Include All Tagum areas, Timog / Capitol Road, Magugpo Poblacion, and Visayan Village for the current sample listings.
- **Results and map:** paired panels with 12 px corner radii and a 16 px gap. Each result and its map marker share an index. Selecting either updates the selected state in both places and the map detail panel.
- **Result row:** café name, full address, source/freshness metadata, and a directions link. Avoid truncating the address into an ambiguous location.
- **Map pins:** coral marks an unselected location; burgundy marks the selected café. The current schematic map and pin coordinates are illustrative until verified.
- **Footer and correction path:** keep a direct correction contact visible beneath the directory. The footer uses a compact three-part layout for Kapehanap identity, directory navigation, and shop-owner listing, then groups Privacy Policy, Terms of Use, Contact Us, and Data Sources & Corrections in a distinct lower row, matching the current public site's footer inventory.

## Responsive behavior

- At tablet widths, stack the heading and description, then keep the results and map side by side while space permits.
- At phone widths (650 px and below), keep the logo, search, and menu together in the floating header row, split the viewport-height hero into stacked information and map sections, and let area controls wrap without horizontal scrolling.
- Preserve full café names, addresses, marker numbers, and directions actions on narrow screens.
- Respect `prefers-reduced-motion`; transitions and smooth scrolling must not be required to understand or operate the page.

## Content and interaction rules

- Search matches café name, address, street, and area. The area filter narrows the same results and markers.
- “Use my location” requests browser location only after the visitor activates it. Do not rank or label cafés as nearby without usable, verified café coordinates.
- Directions links open a map search for the named café and its supplied address.
- Hours remain “not confirmed” until sourced data is available. Every listing should retain its address source or correction path.
- The current three café rows are sample directory content pending CMS/API integration. The map is explicitly a preview; never present its pins as verified coordinates.

## Source files

- The selected composition and palette are represented by the workspace `elements.html` visual reference and `.impeccable/mocks/decision/cafe-docket.html`.
- The current Astro homepage and its interactions live in `apps/web/src/pages/index.astro` and `apps/web/src/components/Header.astro`.
