# Decisions

Record durable technical, design, content, and process decisions here. Never silently reverse a documented decision. If an owner-approved decision changes, add a new dated entry that names the superseded decision and explains why.

## 2026-12-07 — Restrict the public price sheet to retail rates

- Decision: The pricing page uses an explicit table of approved retail estimates only. Private pricing, margins, and supplier inputs are not part of the site source or build artifacts.
- Reason: James requested retail-only public prices and a printable version at the bottom of the pricing page.
- Display whole dollars rounded down. Banners and signs are per piece; stickers are priced by lot so sub-dollar pieces do not become free.


## 2026-11-16 — Randomized website directory

- Owner-requested random directory order supersedes newest-first display. Shuffle all seven cards once per browsing session, retaining that order across Home and Websites navigation. Static/no-script fallback keeps all entries accessible.

## 2026-11-16 — Wagoner logo-only correction

- Owner correction: show only Wagoner’s existing logo in its directory cards, not the complete source certificate. Use the existing business-site crop without recreating or recoloring the artwork.

## 2026-11-16 — Include the public Wagoner Wash & Lighting site

- At the owner’s request, list Wagoner first in the existing newest-first shared website directory.
- Link only to `https://wagoner.justneedsdone.com/`; reuse the published business artwork proportionally without exposing private or administrative routes.
- Preserve the existing six entries and their relative order.

## 2026-11-12 — Use Whatnots and More’s dedicated domain

- At the owner's request, use https://whatnotsandmore.com for the Whatnots and More public directory entry, replacing the previous justneedsdone.com subdomain.
- The requested 25+ vendor count belongs on the Whatnots and More site; the JND listing description remains unchanged.

## 2026-10-30 — Include the public Small Business Saturday guide

- Add the owner-requested Small Business Saturday project at the top of the existing shared directory; preserve the newest-first pattern and all previous projects.
- Link to `https://smallbizsaturday.justneedsdone.com/` only after its public custom domain is verified. Keep administrative and signup-management routes out of the directory.
- Use the guide's published, user-provided Shop Small mark unchanged and proportionally contained. Do not imply third-party sponsorship or add unverified event details.
- Keep the directory placement on Home and `/websites/`; do not add a separate promotion banner.

## 2026-10-30 — Use the website directory, newest first

- Owner-approved correction supersedes “Link the public Frosty map from Home” below: remove the standalone hero-adjacent promotion and list Frosty in the existing curated directory instead.
- Keep the shared `websites` collection ordered newest-created first for both `/websites/` and its existing Home showcase. Creation chronology was verified against the existing Sites records; no launch dates are invented or displayed.
- Current order: Frosty on First, Ghouls Night Out, Huck’s Karing for Kids, Whatnots & More, LBA Event Weekend. Preserve existing entries and public destinations when adding later projects.
- Reuse Frosty's public artwork unchanged and link only to `https://frostymap.justneedsdone.com/map`; keep the Market-in-progress caveat with its directory description.

## 2026-10-30 — Link the public Frosty map from Home

- Decision: Add the owner-requested Frosty on First promotion after the primary JND hero without changing the existing website portfolio or business content.
- Link only to `https://frostymap.justneedsdone.com/map`; keep administrative routes and private previews out of the promotion.
- Display the published event artwork directly from its existing public event-site URL, preserve its proportions, and identify the Market section as still being finalized.

## 2026-10-01 — Include the public Ghouls Night Out site

- Decision: Add Ghouls Night Out to the existing curated website portfolio and shared Home showcase at the owner's request.
- Preserve all existing projects and reuse the published event artwork; expose only `https://ghoulsnight.justneedsdone.com/`, with no administrative or private links.

## 2026-09-29 — Present hosted websites as a curated public portfolio

- Decision: Use `/websites/` plus a compact Home-page preview to showcase confirmed public websites designed and supported by Just Needs Done.
- Decision: Maintain the listings explicitly in `src/data/site.ts`; do not automatically expose every subdomain or hosting record.
- Reason: A curated list promotes website work while preventing private, unfinished, administrative, or temporary sites from appearing publicly.
- Initial public projects: Whatnots & More, LBA Event Weekend, and Huck’s Karing for Kids.

## 2026-09-05 — Include privacy-friendly analytics

- Decision: Measure page views, approximate sessions, referral hostnames, device categories, campaign parameters, and link/contact clicks without changing the visible design or storing direct contact information, full referrer URLs, or IP addresses.
- Reason: The owner explicitly requested analytics for the live site and established analytics as a default requirement for future websites.
- Decision: Honor the shared `jnd_analytics_opt_out` cookie before recording any event, allowing the owner's browsers to be excluded without IP-address tracking or device fingerprinting.

## 2026-08-06 — Use one responsive shell and shared visual primitives

- Decision: Use a shared 1164px outer shell that yields approximately 1100px of inner content at full width, with a fluid 16–32px gutter, 70-character introductory text limit, a 900px card-grid breakpoint, a 760px header breakpoint, and a 480px stacked-CTA breakpoint.
- Reason: This removes the accidental 720px cap and nested padding while keeping text readable and providing predictable behavior from 320px through wide desktop screens.

## 2026-08-06 — Bring Contact into the shared layout

- Decision: Render Contact through `Layout.astro` like every other current page, without changing its business facts, links, title, or description.
- Reason: Contact's hand-built document duplicated the shared shell and caused desktop/mobile alignment differences.

## 2026-08-06 — Load approved fonts through Google Fonts

- Decision: Load Inter weights 400–800 and the used Oswald weight 600 through the Google Fonts CSS API using preconnect hints, `display=swap`, and system font fallbacks. Retain the old Atkinson files unused until asset deletion is separately approved.
- Reason: This implements the explicitly approved typography without adding npm dependencies, recreating font files, or deleting tracked assets; visible fallback text limits the impact of a slow or blocked font request.

## 2026-08-06 — Centralize approved color variables and accessible interaction states

- Decision: Define the four approved colors in `global.css`, use Deep/Royal Blue for structure and primary interaction, reserve Red for selected calls to action, the footer accent, error code, and focus cues, and provide shared focus-visible/reduced-motion behavior.
- Reason: Central variables prevent page drift, controlled red usage follows the brand guide, and consistent interaction states improve keyboard and motion accessibility.

## 2026-08-06 — Preserve the existing content and logo during responsive polish

- Decision: Keep all business copy, contact destinations, route structure, and the approved logo file unchanged; change only markup semantics and presentation required for responsive/accessibility consistency.
- Reason: The task authorizes brand/layout alignment but not business-fact normalization, new claims, content redesign, or logo modification.

## 2026-08-06 — Preserve the existing Astro application

- Decision: Continue from the current Astro repository and architecture; do not initialize, replace, or broadly redesign the site.
- Reason: The site is live, connected to the existing repository, and already contains JND-specific pages and shared structure.

## 2026-08-06 — Documentation-only first run

- Decision: Limit this first run to inspection, documentation, root operating instructions, validation attempts, and a proposed plan.
- Reason: The owner explicitly requires approval before later visual or functional work.

## 2026-08-06 — Treat repository facts as primary but do not silently normalize discrepancies

- Decision: Preserve existing business details during inspection and document discrepancies involving the legal name, tagline, phone, address formatting, and Facebook display name.
- Reason: The owner requires approval before business facts change and prohibits invented claims.

## 2026-08-06 — Adopt the supplied brand guide as the approved baseline

- Decision: Document Royal Blue `#0452AC`, Deep Blue `#08316F`, Red `#DE0C10`, White `#FCFCFC`, Oswald headlines, and Inter body copy as approved standards.
- Reason: These values were explicitly supplied by the owner. Current source colors and Atkinson typography are implementation discrepancies, not alternate approvals.

## 2026-08-06 — Preserve all assets pending approval

- Decision: Do not delete, rename, or replace the logo, starter assets, fonts, or favicon during inspection.
- Reason: Asset cleanup must follow a reviewed route/content strategy, and approved assets must be protected.

## 2026-08-06 — Describe deployment with explicit confidence limits

- Decision: Record the site as an externally configured GitHub-connected Cloudflare deployment, likely Cloudflare Pages, while marking exact account-side settings as unverified.
- Reason: Live headers, current output, repository copy, and absence of tracked deployment configuration support Cloudflare delivery but do not expose the Cloudflare account configuration.

## 2026-08-06 — Fix production correctness before visual polish

- Decision: Recommend metadata, malformed CSS, fragment navigation, public demo-route, and 404 behavior corrections before broad responsive or visual polish.
- Reason: These defects affect correctness, credibility, accessibility, and search behavior and can be addressed in a focused pass.

## 2026-08-06 — Retire unapproved starter publishing routes

- Decision: Remove the starter About, Blog, demo posts, RSS endpoint, and their route-only infrastructure instead of presenting or inventing JND business content.
- Reason: The owner explicitly prohibited public Astro starter content and invented business claims. No approved About or editorial content exists to replace it.

## 2026-08-06 — Use the existing approved logo for metadata

- Decision: Reuse `public/jnd-logo.png` unchanged as the favicon reference and default Open Graph/Twitter image; retain the old SVG and starter JPEGs as unused files pending asset-cleanup approval.
- Reason: The approved logo already exists in the tracked repository, preserves its original proportions, and avoids generating or recreating brand artwork.

## 2026-08-06 — Let static output provide Cloudflare's 404 signal

- Decision: Add `src/pages/404.astro` so Astro emits top-level `404.html`; do not add a catch-all rewrite or change Cloudflare account settings in this pass.
- Reason: Cloudflare Pages documents that a top-level `404.html` disables its automatic SPA fallback and is served for unmatched static routes. The repository contains no tracked fallback configuration.

## 2026-08-06 — Defer dependency major-version remediation

- Decision: Record the current npm audit findings and defer Astro/Sharp major upgrades to a separately reviewed task.
- Reason: The audit requires major-version updates with broader compatibility risk, which exceeds this focused production-correctness pass.
