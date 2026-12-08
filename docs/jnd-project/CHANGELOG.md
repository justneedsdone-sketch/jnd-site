# Changelog

Meaningful project changes should be recorded here in reverse chronological order. Do not list generated build output or inconsequential formatting-only edits.

## 2026-12-07 — Retail large-format pricing and browser print

- Added a public-facing retail pricing page for standard banners, yard signs, and vinyl stickers, linked from Services.
- Added a bottom Print / Save PDF button and Letter print styling. The quote workflow remains email-based for special orders.
- Display whole dollars rounded down. Banners and signs are per piece; stickers are priced by lot so sub-dollar pieces do not become free.


## 2026-12-07 — B&B Remodeling storefront on Our Work

- Added a project spotlight with four owner-supplied daylight and evening photographs of the completed dimensional lettering.
- Added a direct link target at `/our-work#bb-remodeling-storefront`; preserved the Naplate feature, existing gallery and other routes.

## 2026-11-16 — Randomized website directory

- Randomized the directory display order per browsing session on Home and Websites, preserving all seven entries and links. Removed the obsolete newest-first claim.

## 2026-11-16 — Wagoner logo-only correction

- Corrected the Wagoner card to display only the original business logo, matching the crop used on its live site; removed the visible gift-certificate promotion from both Home and Websites cards.

## 2026-11-16 — Add Wagoner Wash & Lighting to the website directory

- Added Wagoner as the newest listing in the shared Home and `/websites/` directory, linking to its verified public custom domain.
- Reused its published business artwork unchanged and preserved all prior listings, layout, content and hosting settings.

## 2026-11-12 — Update Whatnots and More domain

- Updated the shared website directory link to https://whatnotsandmore.com after its domain and SSL activation were confirmed.
- Preserved the existing listing description, artwork, and ordering.

## 2026-10-30 — Add Small Business Saturday to the website directory

- Added the Small Business Saturday shopping guide as the newest project in the shared directory, first on `/websites/` and in the existing Home website showcase.
- Reused the guide's user-provided Shop Small mark unchanged, with a public custom-domain link and a brief description of its map, shop profiles and visit-planning information.
- Preserved all five existing project records and their order, and retained the earlier correction: no standalone Home banner.

## 2026-10-30 — Move Frosty into the website directory

- Corrected the placement at the owner's request: removed the new standalone Home banner and added Frosty on First to the existing shared website directory.
- Display the curated projects newest first on `/websites/` and in the existing Home website showcase: Frosty, Ghouls, Huck’s Karing for Kids, Whatnots & More, then LBA Event Weekend.
- Preserved all existing project records and destinations; reused the published Frosty artwork and direct public map URL, with the Market caveat in its directory description.
- Kept all unrelated homepage content, branding, contact links, analytics, and hosting configuration unchanged.

## 2026-10-30 — Promote the Frosty on First map

- Added a compact, responsive homepage promotion immediately after the main JND hero, linking directly to the public Frosty map.
- Reused the event site's published City of La Salle artwork unchanged and uncropped, with an accessible text equivalent and a note that the Market section is still being finalized.
- Preserved existing content, contact links, portfolio entries, branding, analytics, and deployment configuration.

## 2026-10-01 — Add Ghouls Night Out to website portfolio

- Added the public Ghouls Night Out website to the shared portfolio collection, appearing on Home and `/websites/`.
- Reused the event site's published storybook artwork without alteration and linked only to its public homepage.
- Balanced the four-project desktop Home showcase into two columns; preserved mobile layout and existing listings.

## 2026-09-29 — Public website portfolio

### Added

- Added a dedicated `/websites/` portfolio page for public sites designed and supported by Just Needs Done.
- Added a compact three-project website showcase to the Home page.
- Added Websites links to the shared header and footer navigation.
- Added public identity artwork for Whatnots & More, LBA Event Weekend, and Huck’s Karing for Kids.

### Content and safeguards

- Listed only confirmed public projects and linked each card directly to its live website.
- Kept private previews, administrative tools, unfinished sites, and hosting details out of the public directory.
- Preserved the existing JND logo, Astro architecture, business facts, contact destinations, and approved visual system.

## 2026-09-05 — Privacy-friendly analytics

### Added

- Added site-wide page-view, referral, device-category, campaign, link-click, and contact-click measurement.
- Kept analytics invisible to visitors and excluded names, telephone numbers, email addresses, full referrer URLs, and IP addresses from the stored event data.
- Analytics respects the browser's Do Not Track setting and begins collecting only after this deployment.
- Added a shared owner opt-out cookie so approved devices can be excluded across the JND, Whatnots & More, and Karing for Kids websites.

## 2026-08-29 — Our Work corrections

### Corrected

- Corrected six Our Work descriptions to accurately identify the memorial banner, magnet, printed flyers, custom T-shirt, sublimated event towel, and DTF company polo.
- Corrected the Geneva Equipment project description to identify it as an 8′ × 20′ large-format banner rather than a floor graphic.
- Corrected the community display description to identify the pictured pieces as sponsorship banners rather than yard signs.
- Replaced the incorrect event-towel gallery photo with the approved white sublimated towel photo supplied by the owner.

## 2026-08-06 — Responsive layout and approved brand alignment

### Changed

- Removed the duplicated 720px `main` cap and introduced one shared shell with approximately 1100px of inner desktop content, fluid 16–32px gutters, and 70-character reading widths for introductions.
- Consolidated the existing hero, button, card, panel, information-bar, color, spacing, and responsive patterns in `global.css` while retaining only focused page-local rules.
- Moved Contact onto `Layout.astro` without changing its business content, destinations, or metadata.
- Reworked the header into a single desktop row and a two-row mobile layout with four equal, non-scrolling navigation targets.
- Updated Gallery's Facebook iframe from a fixed 520px height to a constrained fluid height and a media-appropriate inner width.
- Corrected the Services heading hierarchy from skipped `h3` headings to `h2` headings.

### Brand and accessibility

- Implemented the approved Royal Blue, Deep Blue, Red, and White values as shared CSS custom properties.
- Replaced Atkinson usage with Oswald headings and Inter body copy, loaded through the Google Fonts CSS API with preconnect hints, `display=swap`, and system fallbacks.
- Preserved `public/jnd-logo.png` unchanged and proportionally sized.
- Added a skip link, `aria-current` active navigation state, strong focus-visible outlines, 44px controls, restrained red emphasis, and reduced-motion behavior.

### Validated

- Built the five-page static site without Astro warnings.
- Checked responsive layouts at 320, 375, 390, 768, 1024, and 1280px with no document-level horizontal overflow.
- Preserved production metadata, sitemap, canonical URLs, Gallery fragment, and branded 404 output.

## 2026-08-06 — Production-correctness pass

### Corrected

- Repaired the malformed Services card-heading CSS rule.
- Set Astro's production site URL to `https://justneedsdone.com`.
- Connected the Home promo button to the existing featured Facebook post on Gallery.
- Added a branded Astro `404.astro` page, which builds to top-level `404.html` for Cloudflare Pages not-found handling.
- Replaced the generic social fallback and favicon reference with the existing approved `public/jnd-logo.png` asset.

### Removed from public output

- Removed the unapproved starter About page, Blog index, five demo posts, dynamic Blog route, and demo-only RSS endpoint.
- Removed the now-unused blog content schema, Blog layout, date component, MDX integration, RSS integration, and their direct package dependencies.
- Preserved the six starter JPEGs and generic SVG favicon as unused tracked assets pending explicit asset-cleanup approval.

### Validated

- Confirmed the focused build emits five HTML pages: Home, Services, Gallery, Contact, and `404.html`.
- Confirmed Astro Preview serves Home with HTTP 200 and an unknown path with the branded page and HTTP 404.
- Confirmed the sitemap uses the production domain and excludes the retired starter routes.
- Confirmed no source references remain to `example.com`, RSS, MDX, Blog content, the generic social image, or the generic favicon.
- Recorded dependency-audit findings without performing an out-of-scope major framework upgrade.
- Verified the connected deployment now serves new unknown paths and `/work/` with the branded page and HTTP 404.
- Identified cached pre-deployment responses for `/about/`, `/blog/`, `/blog/first-post/`, and `/rss.xml`; cache-busted requests return the correct 404, while exact cached responses advertise a seven-day shared-cache lifetime. No Cloudflare cache or settings were changed.

## 2026-08-06 — Project documentation baseline

### Added

- Created `docs/jnd-project/` with the project overview, current status, brand guide, asset inventory, page inventory, decisions, next steps, and documentation index.
- Added root `AGENTS.md` with durable operating instructions for future Codex sessions.

### Inspected and validated

- Inventoried repository structure, layouts, pages, components, styles, scripts, content, public assets, source assets, Git state/history, and remote metadata.
- Reviewed the live Cloudflare-served routes and metadata.
- Checked contact information consistency and internal references.
- Ran the existing Astro production build successfully; it generated 11 pages and reported the documented malformed Services CSS warning.
- Made no visual or functional website source changes.
