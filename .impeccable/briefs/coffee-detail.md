# Coffee detail page

Scope: `/shop/caffe-ricardo/` — one Astro detail page based on the published Caffé Ricardo listing.
Mode: Operate. Audience: Tagum residents and visitors deciding whether and how to visit this café.
Job: Understand the shop, confirm available details, and call or get directions.
Proof: Published shop description, phone, address, map destinations, amenities, accepted cash payment, and related listings.
Constraints: No published social accounts, café photos, menu, or hours. Keep those sections visible as empty states with a claim link. Treat map placement and distances as approximate. No CMS schema changes.

## Direction contract

**THESIS:** The profile is a compact visit brief. It puts Caffé Ricardo's real description and the paths to call or share first, then shows the location and details in the order people need them. It refuses to make missing listing data look available.

**OWN-WORLD:** Inherit the existing Kapehanap burgundy, coral, warm neutral surfaces, sans-serif type, clear borders, compact labels, and line SVGs. Use one large location-colored cover illustration as a deliberate image fallback, restrained map texture, and flat details rather than nested cards.

**STORY:** A visitor recognizes the café and its Crossing Timog location, checks the published contact, amenities, payment method, and approximate pin, then calls, shares, opens Google Maps or Waze, or compares nearby cafés. Missing social links, photos, menu, and hours each point owners to the live claim flow.

**FIRST VIEWPORT:** Breadcrumbs sit above a full-width featured image section. The café identity, exact live description, phone and share actions, and social empty state sit over the lower left of the image. A photo count and gallery trigger sit at the upper right and open a modal photo viewer; while no photos are published, the viewer shows the illustrated placeholder and a clear empty state. The address, map links, and approximate map begin directly below.

**FORM:** Profile-first, selected by the user as option 1 of 3 after the concept engine proved unavailable. `seed: none (unavailable)`.

**FINISH:** "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"
