# Glen Private Label Service: website

Static site (HTML + CSS + vanilla JS, no build step). Built from the client's approved mockup using the client's supplied images and data.
Repo: https://github.com/ahsannawazch/glen_site.git (branch `main`). Review demo: `https://glen-site-deployment.netlify.app` (client-managed; redeploy after changes).
For launch: upload the contents of this folder (not the folder itself) to `public_html` on Hostinger.

```
index.html                          home page
skincare-line/ factory/ packaging/ certifications/   one static page each; the first three open from the hero tiles
skincare/ haircare/ body-care/      product-category pages (packshots + per-product Enquire CTAs)
photography/ shopify/               service pages: banner → pricing card → portfolio
assets/css, js                      single shared stylesheet + behaviour
assets/img                          optimised images (WebP, two sizes each), logos, favicons, share image
assets/fonts                        Inter (self-hosted, SIL OFL) — no Google Fonts request
worker/                             OBSOLETE contact-form handler (kept for reference only). Do NOT deploy or upload
robots.txt, sitemap.xml, .htaccess, favicon.ico
```

Preview locally: `python3 -m http.server 8000` in this folder, then open http://localhost:8000.

## State of the site (5 Dec 2026)

- **10 pages**, all sharing one stylesheet and one script. Footer copyright year is automatic (JS writes the visitor's current year into `#yr` on load).
- **Contact = WhatsApp + Google Form only** (client decision, 5 Dec — email removed as a channel). Every Contact / Get a Quote / Enquire CTA opens the client's Google Form in a new tab:
  `https://docs.google.com/forms/d/e/1FAIpQLSdqZcY3AtLDk4FbHFNiDhSgZ7Zgy_2eLoJmvkb4oqnjzLqktA/viewform`
  Submissions land in the client's own Google Sheet and the client can edit the form themselves. There is **no on-site form and no `mailto:`/Email Us link anywhere**. The home Contact section is an info block (location, WhatsApp, office hours) with one "Open the Contact Form" button. The `email` field in the home JSON-LD stays (invisible, SEO only).
- **WhatsApp on every page**: `wa.me/923087238187` (+92 308 7238187 — real number confirmed by the client on 4 Dec 2026), including the floating green button.
- **Photo viewers** (one shared native `<dialog>` per page): portfolio photos on /photography (32) and /shopify (3) pop up centered on click — pure zoom, no chrome, click photo / Esc / backdrop to close. Packaging empties open a series viewer with thumbnails and Prev/Next. The home page has no viewer.
- **Packaging page**: 27 empty-container series (GL001–GL029, minus GL027/028) with cover shot per series, chip filter (Droppers / Pumps & Bottles / Tubes / Jars), and a 6-angle photo viewer per series. "Finished Products with Boxes" currently shows the **first three boxed shots from the photography portfolio (pf-01, pf-04, pf-13) as interim content** — swap in dedicated photos when the client supplies them.
- **Home page**: hero tiles open /skincare-line/ (deliberate — the old page stays, client wants it reachable from the top), /factory/ and /packaging/. The "Why Choose Glen" grid and the "State-of-the-Art Production Facility" section were **removed on 4 Dec (client direction, landing page only)** — the factory page keeps its own versions. The Stats Strip stays; its cell reads **"200 pcs MOQ"** (was "200+ Active Formulas").
- **Factory page**: the "What We Make" Skincare Line card links to `/skincare/` — this ONE link was changed deliberately (4 Dec); every other reference to `/skincare-line/` (home hero tile, footers) is intentional and untouched.
- **/skincare/**: 41 real-photo product cards, no placeholders; the Makeup Fixer card is hidden until its packshot arrives.

## Cache-busting (needed since 4 Dec)

Pages load `assets/css/style.css?v=20261204` and `assets/js/main.js?v=20261204`. **Whenever `style.css` or `main.js` changes, bump the `?v=` value in all 10 `index.html` files** (search-and-replace) — otherwise returning visitors, especially in the WhatsApp in-app browser, keep seeing the old cached copy. Background: the client's iPhone WhatsApp browser served a stale stylesheet on 4 Dec, breaking the pricing card and banner on otherwise-current pages. (Amazon, Google and Shopify do the same thing with content-hashed filenames; `?v=` is the no-build-step equivalent.)

## Before launch (open items)

| # | Item | Where |
|---|------|-------|
| 1 | **Domain confirmed: `glenservice.com`** (client, 8 Dec 2026) — replaced the assumed `glenprivatelabel.com` everywhere: canonical + Open Graph + JSON-LD on all 10 pages, sitemap.xml, robots.txt (40 references swept). Registered at an external registrar; listed under **External domains** in the client's Hostinger account. The JSON-LD `email` field was removed — email is no longer a contact channel and no live `info@glenservice.com` address is confirmed. | several |
| 2 | **Founding year unresolved** — client left it open; the site keeps "Since 1984" (the office sign says 1966). The Stats Strip says "40+ Years in Business"; adjust both if the year is ever decided. | home, several |
| 3 | **Certifications**: badge wording is live ("ISO 9001:2015 Certified", "100% Halal Certified", "GMP Certified"); the /certifications/ page still needs scans, certificate numbers, exact issuing bodies/registrars, scope, validity dates. | certifications page |
| 4 | **No privacy policy / terms** yet. Enquiries are collected on the client's Google Form (Google's own privacy notice applies there); a site privacy page is still advised before launch. | footer |
| 5 | **Permissions**: third-party brands shown — Aylin Organics, Ecrin Cosmetics, Fleek Pure, Cosmeze (home portfolio) and ZIVI, LA'FAME, Zyvora, WELLOX, MDOTM (photography portfolio + packaging interim photos), plus the Shopify logo in one image. All supplied by the client; written permission on file is worth confirming. | portfolio / services / packaging |
| 6 | Share image (`og-image.jpg`) and favicons were generated from the logo/hero; ask the designers for proper ones. | assets/img |
| 7 | Send a test WhatsApp message to +92 308 7238187 before launch. | several |
| 8 | Analytics not installed. | |
| 9 | `.htaccess` is untested on the client's plan. Try it on a staging subdomain first, delete it if it causes a 500 error. | `.htaccess` |
| 10 | Makeup Fixer packshot — when it arrives, re-add the card as the last Toners & Fixers item on /skincare/. | skincare page |
| 11 | Real category icons for the skincare/haircare/body-care service tiles are still emoji placeholders. | category pages |
| 12 | Sub-page `DATA NEEDED` comments mark everything the client must still supply (specs, capacity, pack types, catalogue). | sub-pages |

## Design & behaviour notes

- **Hero tiles**: at rest the labels look exactly as in the mockup (faint capitals on the gradient); on hover/keyboard focus a solid chip with an arrow appears; click/tap opens the page. `.htaccess` blocks `README.md` and `worker/` from being served.
- **Banner system** (sub-pages): full-bleed gradient band with breadcrumb, hidden `banner-copy` on desktop, visible heading on ≤600px; `<picture>` swaps to a 900×600 right-anchored 3:2 mobile crop with `fetchpriority=high`.
- **Pricing cards** (photography/shopify): white pop-out card on peach — 1.5px border, soft shadow, centered price + ✓ list; data from the client's PDFs.
- **Empties grid** (packaging): 4 / 3 / 2 columns; chip filter reuses the tap-again-to-show-all pattern.
- **Images**: photos 800×800 WebP (q82), banners native WebP + 900×600 mobile crops, everything below the fold lazy-loaded with explicit dimensions (no CLS).
- **Accessibility**: keyboard focus styles, skip link, ARIA for menu/FAQ/carousel/viewer, reduced-motion support.

## Changelog (condensed)

- **1 Jan** — **Category-tile click now scrolls to the products (all three category pages):** the client wanted the /skincare/ tiles (Serums, Face Washes, …) to glide down to the "Finished Products" grid after filtering, like an anchor jump. Done via a declarative opt-in: `data-scroll="#products"` on the chip/tile grid, handled in the shared filter block in `main.js` with smooth scrolling that collapses to instant under reduced motion. Rolled out to `/skincare/`, `/haircare/` and `/body-care/` (`main.js` bumped to `?v=20270101` on those pages only — the additive code is inert without the attribute). `/packaging/` left out: its chips sit directly above the empties grid, so there is nothing to scroll.

- **31 Dec** — **Mobile hero full-bleed (client's A2 choice):** on phones the client flagged the wrapper's 24px padding showing as brown strips either side of the hero video block. Fix lives in the home page's own `<style>` block (no shared-CSS change, no cross-page cache-bust): at ≤800px the hero's `.wrap` padding drops to 0 so the **video block and the three photo tiles run edge-to-edge**, while the headline/paragraph/buttons keep a 24px inset; desktop (>800px) untouched. Zip regenerated for deployment after client approval of the flush look.

- **30 Dec** — **Hero video added (client request, revised same day):** the home hero text block carries the client's factory clip as a **silent, endless autoplaying loop behind the copy** on all devices — text and buttons untouched. First cut was tap-to-play with sound; the client then switched to always-on loop, so the "▶ Play Video" chip and the click logic were removed. Source `Adobe Express - B-1.mp4` re-encoded 1080×1440 → 720×960, 12.7 s, 60→30 fps, **7.11 MB → ~1.4 MB** as `assets/video/hero-bg.mp4` (audio track stripped — it never plays muted) + a 29 KB first-frame poster (`assets/img/hero-video-poster.webp`) shown while the video loads. Mobile safety (critical per the client): `autoplay muted loop playsinline` is the only combo iOS/Android autoplay, `playsinline`/`webkit-playsinline` prevents the iPhone fullscreen takeover; `muted` is also set as a JS property (older Safari quirk); poster + a JS retry (`loadeddata` + first `pointerdown`) cover iOS Low Power Mode and Android Data Saver, where autoplay waits for a gesture; `prefers-reduced-motion` visitors get the still poster instead of motion; a 55% brown shade keeps the text readable over the bright footage. Implementation: home page-scoped `<style>` + an additive home-only block in `main.js` (`?v=20261230` on the home page only); shared CSS untouched. Zip regenerated; upload to Hostinger pending.

- **15 Dec** — **Client's "minor changes" applied** (nothing pushed/uploaded yet — still on hold): ① the home packages strip moved up from between Portfolio/Testimonials to **between the About/Facility section and "What We Make"** (client's screenshot showed the junction); ② strip headline changed from "Three Ways to Launch Your Brand" to **"All In One Solution — Ecommerce Packages"** ("Ecom." from the client's message rendered as "Ecommerce" — confirmed with the user); ③ package tiers renamed **Starter / Most Popular / Premium** (prices unchanged: 250k / 475k / 999k) on the home chips and the `/packages/` summary cards + detail headings, with anchors `#brand-launch`/`#complete` renamed to `#most-popular`/`#premium` and all chip links updated; ④ `/packages/` meta description + og:description updated to the new names. Not changed: the packages-page tag "Three Ways to Launch" (still literally true — flagged to the user), and the email fix from 14 Dec rides along in the same batch when upload resumes.

- **14 Dec (evening, correction)** — **Contact-page email corrected:** it was published as `glencosmeticsservice@gmail.com` (double s — copied from the WP admin account name instead of the source document); the packages PDF says `glencosmeticservice@gmail.com` (single s). All 4 occurrences fixed (meta, og, card, footer). Lesson recorded: contact strings get copied character-for-character from the client source, and a test-send to any email address is mandatory before it goes live. Pending re-upload: `contact/index.html` only (or the regenerated zip).

- **14 Dec (later)** — **Packages page added at `/packages/`** (client approved) from the 14-Dec PDF: three summary price cards (Starter Rs. 250,000 / Brand Launch Rs. 475,000 / Complete Launch Rs. 999,000), per-package detail blocks with product tables and service checklists, handover strip, standard CTA — all copy from the client's own document. Hero follows the service-page banner template: full-bleed `banner-packages.webp` (1927×816, cropped + upscaled from the client's showcase artwork, icon strip excluded) with a `?v=20261214` 900×600 mobile crop past the laptop screen (no burned-text fragments). Wiring: "Packages" in the header nav + mobile menu of all 12 pages, "Launch Packages" tops the footer Company column, and a home strip between Portfolio and Testimonials — dark band, image showing through a left-to-right gradient, heading "Three Ways to Launch Your Brand", three price chips linking to the package sections + "View Packages →" (left-aligned under the copy). Sitemap now 13 URLs. Two `DATA NEEDED` comments on the page: Starter's social-post count (artwork shows both 6 and 10) and the exact "V. Bead Facewash" name. Footer tweak (all 12 pages): "Contact" moved from the Company column into the Contact column (first link, above WhatsApp Us). Still pending upload to Hostinger: this now covers essentially the whole repo (12 `index.html` + `sitemap.xml` + 3 new images) — regenerate the zip when ready.

- **14 Dec** — **Contact page added at `/contact/`** from the client's new packages PDF (`pricing cards/` in the workspace): office-reception hero photo, contact cards for **Phone/WhatsApp +92 339 4222590**, **email glencosmeticservice@gmail.com** and the **Mustafa Town, Lahore** office (Google Maps link), plus the client's own suggested CTA copy on the form strip. The new number and email appear **on this page only** — every other page keeps the confirmed +92 308 7238187 and the Google Form CTAs untouched. Nav / mobile-menu / footer "Contact" links on all 10 pages now open `/contact/` (previously straight to the Google Form); all "Get a Quote" CTAs still open the form. Sitemap gained `/contact/` (12 URLs). Bug fix: `/certifications/` nav self-links (3×) pointed to a 404 path. **Packages data received, not yet on site** — Starter Rs. 250,000 / Brand Launch Rs. 475,000 / Complete Rs. 999,000 with per-package product tables and services; pending client answers: which phone number is canonical (PDF shows a second one), Starter's social-post count (artwork shows both 6 and 10), and the exact "V. Bead Facewash" product name.

- **13 Dec** — **Blog feature added.** WordPress (Hostinger auto-install, theme Ipsum, branded peach/brown/Inter, buttons fixed via global styles, no plugins beyond LiteSpeed) lives at **`/blog/`** — installed and configured on the client's hosting, outside this repo. This repo: "Blog" links added to the header nav, mobile menu and footer of all 10 pages (pointing to `/blog/`). Old WordPress (pre-8 Dec) retired in `wp-retired-12-2026/` + DB dump; its posts are to be re-imported into the new blog. Client takes over as site admin (no separate editor role). **Deferred request (13 Dec):** a Contact page + price cards on the pages that don't have them.

- **9 Dec** — Client copy tweaks: MOQ 500 → **200 units** (home FAQ, skincare-line facts, three meta descriptions); production time 4–8 → **4–5 weeks** (home FAQ, factory facts, skincare-line facts); custom-formulation timeline 10–14 → **3–10 weeks** (home FAQ, skincare-line facts); Shopify FAQ answer trimmed of the "SEO-optimized descriptions" and "payment gateway setup" claims.

- **8 Dec** — Domain confirmed: **`glenservice.com`** (registered at an external registrar, listed as an External domain in the client's Hostinger account — `glenprivatelabel.com` was only ever an assumption). 40 SEO references swept to the new domain across 12 files; the home JSON-LD `email` field removed. Pending at the host: `glenservice.com` still needs to be attached to the hosting account's website (A-record/connection) before the site appears on it.
- **6 Dec** — Mobile banner crops regenerated on five pages (photography, skincare, haircare, body-care, shopify): the old crops sliced through the banners' burned-in headlines, leaving letter fragments on phones. New crops start past the text; desktop banners untouched (`<picture>` serves them by window width). Mobile `<source>` URLs bumped with `?v=20261206` so phones fetch the new files. Packaging's mobile crop was already clean.
- **5 Dec 2026** — Email removed as a contact channel: home contact section line + "Email Us" footer links on all 10 pages. Contact = WhatsApp + Google Form only. README rewritten to final state.
- **4 Dec (evening)** — Cache-busting `?v=20261204` on all pages (stale-stylesheet fix for the WhatsApp in-app browser); packaging "Finished Products with Boxes" placeholders → pf-01/04/13.
- **4 Dec (morning)** — WhatsApp number confirmed (+92 308 7238187) everywhere incl. SEO block; every contact CTA → Google Form; home form (never connected) replaced by an enquiry card; dead form JS/CSS removed.
- **4 Dec** — Landing page: "Why Choose Glen" grid + "State-of-the-Art Production Facility" removed (home only); Stats Strip "200+ Active Formulas" → "200 pcs MOQ".
- **3–4 Dec** — Photography + Shopify pages rebuilt on the client PDFs (banner → pricing card → portfolio); pricing card pop-out style; photo pop-up viewers added; packaging page built (27 empties, series viewer, chip filter, finished-products placeholders); factory "What We Make" Skincare card → /skincare/ (single link — no site-wide change); Makeup Fixer placeholder removed from /skincare/.
- **5 Nov** — /certifications/ page added; badges re-placed in the About collage; "The Glen Office" block on the factory page; factory image captions removed.
- **25 Oct** — Hero tiles wired to the first three sub-pages; nav / mobile menu / footer / sitemap wiring; pages are plain static HTML (copy a folder to add one).
- **Oct–Nov** — Testimonials finalized: 18 real quotes from `testimonials.pdf` verbatim, 2 drafts dropped at the client's direction, no star ratings (the PDF has none). Home portfolio → four real brands: Aylin Organics, Ecrin Cosmetics, Fleek Pure, Cosmeze. Small-text colours darkened to meet WCAG AA (old light brown was 2.9:1 on peach). SEO tags + structured data, self-hosted font, lazy-loaded responsive images.
- Earlier bug fixes from the mockup build: form submit flow, hamburger icon, ticker loop, testimonial carousel on phones, hero spacing, phone-menu button contrast, dead service-card links, automatic copyright year.

**Left as the client wrote it:** all headline claims and counts, FAQ answers.
