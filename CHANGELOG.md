# Powell Arbor Solutions Website — Changelog

A running log of website changes, SEO actions, marketing campaigns, and platform decisions. Most recent entries first.

---

## 2026-12-29

### El Niño Campaign — December NOAA Refresh & Winter Messaging
- **Forecast (`/el-nino-tree-preparation/`):** updated the NOAA fact from the Nov 12, 2026 ENSO Diagnostic Discussion to the Dec 10, 2026 discussion: El Niño Advisory remains in effect; strong-to-very strong El Niño likely through January–March 2027 (greater than an 81% chance, up from greater than 79%), then weakening through the spring. Next ENSO update: Jan 14, 2027.
- **California outlook:** added NOAA's Dec 17, 2026 Seasonal Outlook (above-normal precipitation very likely across California and much of the Southwest, January–March 2027), stated as a broad regional outlook and not a local forecast. Next seasonal outlook: Jan 21, 2027.
- **Cal OES reference:** Sept 21, 2026 state-of-emergency proclamation kept, now worded as an earlier-season announcement. "What This Doesn't Mean" disclaimer unchanged.
- **Winter messaging:** replaced fall / before-winter wording with evaluation between storms; new headings "What El Niño Means for California This Winter.", "Throughout the Winter Season" and "Protect Your Property This Winter."
- **Winter tree safety:** added repeated storms and saturated soils, wet snow with wind loading, broken limbs, newly leaning trees, and guidance to stay clear of unstable trees, hanging limbs and downed power lines.
- **Homepage (`index.html`):** El Niño section headline is now "El Niño Is Here. Are Your Trees Ready?" with an updated description; carousel, photos, CTAs and layout unchanged.
- **SEO:** refreshed the landing page meta, Open Graph and Twitter descriptions and the matching WebPage/Service schema descriptions. Titles, URL, canonical and tracking unchanged.
- **Sitemap:** `lastmod` set to 2026-12-29 for the homepage (newly added) and the El Niño page.

---

## 2026-11-17

### El Niño Campaign — November NOAA Advisory Refresh
- Updated the NOAA fact on `/el-nino-tree-preparation/` from the Oct 8, 2026 ENSO Diagnostic Discussion to the Nov 12, 2026 discussion: El Niño continues to strengthen; El Niño Advisory remains in effect; strong-to-very strong El Niño likely through January–March 2027 (greater than a 79% chance, down from greater than 83%). Next NOAA update: Dec 10, 2026.
- Reviewed and left unchanged: homepage El Niño headline/description (still accurate), "What This Doesn't Mean" safety caveat, Cal OES Sept 21, 2026 state-of-emergency reference, page metadata and structured data (no forecast figures).

### Homepage — Service-Area Links, Tree Planting Link Check & Review Count Fallback
- **Grass Valley & Auburn features:** added two equal, side-by-side features to "Serving Grass Valley, Auburn & Surrounding Communities" (`index.html`) — "Tree Service in Grass Valley, CA" → `/service-areas/grass-valley-tree-service` and "Tree Service in Auburn, CA" → `/service-areas/auburn-tree-service` — using standard anchor links and the existing `service-link` style; stacks on mobile. Existing Primary / Surrounding / Extended area lists unchanged.
- **Tree Planting navigation (mobile report):** the homepage card was already correct (only its "View Service" link is clickable; verified with live taps at 412px). The wrong destination came from the Services hub page (`/services/`, reached via the mobile menu), whose Tree Planting card "View Service" link pointed to `/services/` itself, reloading the general "Tree Service" page. Fixed in `services/index.html`. The same self-link existed on three other Services hub cards; all four "View Service" links now go to their dedicated pages: Tree Planting & Installation → `/services/tree-planting`, Plant Health Care → `/services/plant-health-care`, Storm Damage Cleanup → `/services/storm-damage-cleanup`, Stump Grinding & Removal → `/services/stump-grinding`.
- **Google review count:** live function `/.netlify/functions/google-reviews-summary` confirmed working (returned 5.0 / 68 reviews); both homepage displays already update from it. Updated the static HTML fallback (shown before the live value loads and to crawlers/no-JS) from `58+` to `68+` in both locations and the reviews-summary aria-label. No changes to the function, testimonials or schema.

---

## 2026-10-09

### Homepage Gallery — New Job Photography & Heading
- Added 7 new real job photos to the front of the homepage project gallery (`index.html`), in this order: crane-assisted storm removal at a snow-covered home, David limbing a tree, Powell Arbor Solutions crew photo, mini skid steer + chainsaw, Los Gatos before/after (adjacent slides with "Before"/"After" labels), Kayla at the chipper
- New images are web-optimized and served via `<picture>` (WebP 600w/800w + 800w JPG fallback), lazy-loaded, with explicit dimensions and EXIF/GPS metadata stripped: `images/crane-storm-removal-snow-*`, `images/david-climbing-limbing-tree-*`, `images/powell-arbor-crew-*`, `images/david-skid-steer-chainsaw-*`, `images/los-gatos-before-tree-work-*`, `images/los-gatos-after-tree-work-*`, `images/kayla-chipper-operation-*`
- Gallery heading changed from "Recent Projects in Nevada & Placer Counties" to "Professional Tree Care in Action" (the section label above it already reads "Our Work") so out-of-area projects (e.g. Los Gatos) fit
- Removed `auburn-home-and-garden.jpg` from the gallery (blurry); the file itself was not deleted
- Kept all 25 other existing gallery photos in their original relative order, including `crane-sky-view.jpg`; gallery now has 32 slides
- Added small gallery CSS for `<picture>` slides and the Before/After label; no changes to Swiper settings or other sections
- Not added: trailer wood-haul photo and `david.sawdust.jpg`; original full-size phone photos left uncommitted

### El Niño Campaign — October NOAA Advisory Refresh
- Updated the NOAA fact on `/el-nino-tree-preparation/` from the Sept 10, 2026 ENSO Diagnostic Discussion to the Oct 8, 2026 discussion: El Niño continues to strengthen; El Niño Advisory remains in effect; strong-to-very strong El Niño likely through January–March 2027 (greater than an 83% chance). Next NOAA update: Nov 12, 2026.

---

## 2026-10-05

### Live Google Reviews, Clean URLs & Content Accuracy
- **Live Google rating/review count:** homepage trust indicators ("5.0 Rating on Google / Based on N Reviews" in the trust bar and the reviews-section summary) now load from the Netlify function `netlify/functions/google-reviews-summary.mjs` → `/.netlify/functions/google-reviews-summary` (returns only `{ "rating", "reviewCount" }`). Uses Google Places API (New) Place Details with field mask `rating,userRatingCount`; response cached on Netlify's CDN (~6 h). Curated testimonial cards unchanged.
  - **Netlify environment variables required** (Site configuration → Environment variables): `GOOGLE_PLACES_API_KEY` (key from a Google Cloud project with **Places API (New)** enabled — restrict the key to that API) and `GOOGLE_PLACE_ID` (Powell Arbor Solutions' Google Place ID). Never commit either value.
  - Static fallback updated from `38+` to `58+`; it stays visible if the function is unconfigured or Google is unavailable.
- **Clean URLs:** all service and service-area pages now use extensionless canonical URLs (e.g. `/service-areas/grass-valley-tree-service`). Updated canonical tags, `og:url`, sitemap entries and internal links site-wide; added 25 forced 301 redirects in `netlify.toml` from each legacy `.html` URL to its clean URL. Directory hub pages (`/services/`, `/service-areas/`, etc.) unchanged.
- **Grass Valley SRA wording:** no longer states every Grass Valley property is in the State Responsibility Area — now refers to many properties in the unincorporated areas surrounding Grass Valley.
- **Sudden Oak Death wording:** removed claims implying SOD is a confirmed Nevada/Placer County issue and the incorrect beetle/PSHB-vector and February–June pruning-window statements (Grass Valley, Auburn, Penn Valley, Plant Health Care, Tree Trimming). SOD is now described as a California forest-health concern with confirmed natural infestations concentrated elsewhere in the state.
- **Goldspotted oak borer wording:** removed the claim that GSOB has been found in El Dorado and Placer Counties and GSOB as a listed local cause of oak decline (Penn Valley, Plant Health Care); GSOB is now described only as an invasive pest elsewhere in California.
- **SRA wording (service-area pages):** replaced absolute "X is in the State Responsibility Area" statements with "many properties in and around X are located within the SRA" and tied defensible-space requirements to properties within the SRA (Alta Sierra, Applegate, Cedar Ridge, Chicago Park, Christian Valley, Colfax, Lake of the Pines, Lake Wildwood, Meadow Vista, North San Juan, Penn Valley, Rough and Ready).
- **ISA credential wording:** Penn Valley and Alta Sierra no longer say ISA certification is "required" for defensible space; now "professional expertise for tree assessments, defensible-space planning, and written arborist reports".
- **Duplicate `/index.html` URLs:** live check showed `/index.html`, `/about/index.html`, etc. returned 200 duplicates; added forced 301s to `/`, `/about/`, `/contact/`, `/financing/`, `/services/`, `/service-areas/` and `/el-nino-tree-preparation/`.

### Seasonal Campaign — 2026–27 El Niño / Winter Storm Preparedness
- Added El Niño storm-preparedness feature section to homepage (`index.html`), between the trust bar and "Meet David Powell"; reuses the existing Swiper library and gallery arrow styling for a 3-photo storm-response carousel
- Added landing page `/el-nino-tree-preparation/` (`el-nino-tree-preparation/index.html`) with WebPage, BreadcrumbList and Service schema
- Added 6 real Powell storm-response photos (web-optimized JPG + WebP, responsive sizes) as `images/storm-*`, plus `images/storm-og-1200x630.jpg` for social sharing
- Added `/el-nino-tree-preparation/` to `sitemap.xml`
- Added trailing-slash redirect for `/el-nino-tree-preparation` in `netlify.toml`
- Cites NOAA CPC ENSO Diagnostic Discussion (Sept 10, 2026) and Cal OES state-of-emergency announcement (Sept 21, 2026) — review copy after each monthly NOAA update
- To retire after the season: remove the homepage section + its carousel script, then redirect the landing page

---

## 2026-07-31

### Promotion Removal — America's 250
- Removed America's 250 promo banner, CSS, and JS from homepage (`index.html`)
- Deleted `/americas-250/` landing page entirely
- Removed `/americas-250/` entry from `sitemap.xml`
- Added 301 redirects in `netlify.toml` for `/americas-250` and `/americas-250/` → `/`

---

## 2026-07-08

### Repository & Infrastructure
- Confirmed `powellarborsolutions` GitHub repository as the single source of truth for the production website
- Confirmed Netlify deploys automatically from the `main` branch of this repository
- Archived the old `Powell Arbor Solutions Website` working folder (created April 30, 2026); added README.md warning inside it
- Established workflow: all future edits must be made in this repository, committed, and pushed to GitHub

### Analytics & Tracking
- Confirmed GA4 tracking (Measurement ID: `G-CD44Y4C4GR`) is present on all pages
- Confirmed Google Analytics is receiving live traffic
- Linked Google Analytics to Google Ads
- Verified Google Search Console ownership
- Submitted sitemap to Google Search Console (`/sitemap.xml`)

---

## 2026-06-24

### UX & Navigation
- Polished website UX sitewide; standardized all service pages
- Added Financing nav link to desktop and mobile navigation on all pages
- Fixed homepage carousel and standardized service pages

### SEO — Structured Data
- Added FAQ schema (`FAQPage` + `Question`/`Answer`) to all service pages:
  - `services/tree-removal.html`
  - `services/tree-trimming.html`
  - `services/emergency-tree-service.html`
  - (and all remaining service pages)
- Added FAQ schema to primary city pages:
  - `service-areas/grass-valley-tree-service.html`
  - `service-areas/auburn-tree-service.html`
  - `service-areas/nevada-city-tree-service.html`
  - (and all remaining city pages)
- Expanded homepage `areaServed` schema from 7 to 14+ cities/counties

### SEO — Content
- Updated homepage `<title>` to: "Nevada County Tree Service | Powell Arbor Solutions — ISA Certified Arborist"
- Updated homepage meta description with phone number and expanded service list
- Added Nevada County and Placer County as `AdministrativeArea` entries in schema

---

## 2026-06-24 (earlier)

### New Pages
- Added Service Areas hub page (`/service-areas/index.html`)
- Added Services hub page (`/services/index.html`)
- Added additional city/service area pages:
  - Alta Sierra, Applegate, Cedar Ridge, Chicago Park, Christian Valley, Colfax
  - Lake of the Pines, Lake Wildwood, Meadow Vista, North San Juan, Penn Valley
  - Rough and Ready, Truckee

---

## 2026-06-24 (earlier)

### New Pages
- Added Financing page (`/financing/`)
- Added additional service pages:
  - Arborist Reports, Defensible Space, Plant Health Care, Storm Damage Cleanup
  - Stump Grinding, Tree Planting

---

## Earlier — May/June 2026

### Analytics
- Added Google Analytics 4 tracking code (GA4 Measurement ID: `G-CD44Y4C4GR`) sitewide across all pages

### New Pages (initial buildout)
- `about/index.html`
- `contact/index.html`
- `services/tree-removal.html`
- `services/tree-trimming.html`
- `services/emergency-tree-service.html`
- `service-areas/grass-valley-tree-service.html`
- `service-areas/auburn-tree-service.html`
- `service-areas/nevada-city-tree-service.html`

### Platform
- Established Netlify deployment from `powellarborsolutions` GitHub repository
- Added `netlify.toml` with trailing-slash redirect rules

---

## 2026-04-30

### Initial Launch
- Initial website deployed to Netlify from GitHub repository
- Homepage, core service pages, and primary city pages created
- ISA Certified Arborist credential, licensing, and trust signals added
- Jobber estimate form embedded on contact page
- Google Fonts, Swiper.js gallery, and responsive navigation implemented
