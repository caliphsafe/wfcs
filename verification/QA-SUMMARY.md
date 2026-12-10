# Waterfront Card Shop — verification summary

## Passed within supplied scope
- 16 static pages: homepage, three category pages, Sell & Trade, blog archive and ten article pages.
- Every non-whitespace original body text node from the supplied archived HTML retained (multiset comparison; presentation order may change). No missing text nodes in the 16 records.
- All 10 article image assignments replaced with local shop photos from the supplied replacement map; original uncertain cutout images not used. Authentic maritime photos and archival artwork used locally.
- 574 anchor references and 72 image URL references examined; all included internal destinations, fragments and local referenced assets resolved. Excluded routes recorded separately.
- 112 Chromium route/viewport checks (375, 390, 430, 768, 1024, 1440, 1920 pixels); no horizontal overflow, broken visible images or JavaScript exceptions on final pass. All 5 interaction checks passed: menu and Escape focus, hero navigation/pause/reduced motion, review navigation/dots, gallery open/close, 4-second autoplay.
- Representative desktop and mobile screenshots reviewed. All original JSON-LD scripts parse as JSON. SEO titles, descriptions, canonical URLs and original structured data retained, with photo URLs updated where applicable. New scoped sitemap and robots.txt included. No e-commerce functionality.
- No dependency install or compilation required; static HTML/CSS/JS. `node --check site.js` passed.

## Not verified / release blockers
- The handoff explicitly contains only the ten newest articles, not the entire historical archive. 28 distinct excluded original routes are still linked to their live original domain (including Supplies & More, which points to the older `/blog/card-storage` article). These are not part of the static build. They must remain served by the existing host or be migrated before replacing waterfrontcard.com; otherwise the links will break after a domain cutover. This is not a complete archive replacement.
- Chromium policy denies normal URL navigation in this environment. Browser layout and interactions were exercised by loading the actual HTML, CSS, JavaScript and locally embedded image bytes directly in Chromium, without a live host; these do not constitute deployed end-to-end testing. Map iframe disabled in that harness. No live Vercel deploy, DNS cutover, external link response tests, Firefox/WebKit, performance score or full WCAG audit performed.
- The supplied source manifest documents external license terms. Client-origin photos, product art and logo reuse rights not independently verified; some article replacements are contextual rather than exact subject matches. Client must confirm permission. External acquisition targets were not all met in the handoff.
- Original analytics tag not activated pending client approval. Google Maps, directions, phone and social links are preserved; third-party services not tested. The original visible footer credit is preserved per wording requirement.
- The design uses system fonts (Georgia/Arial/monospace) for a self-contained build; no remote fonts or third-party scripts. Added carousel controls, decorative SVG chart/compass, and navigation accessibility labels. Carousel uses original static headline across slides to avoid new copy. No new offers, inventory or events.

Status: static scoped build ready for staging upload, not certified for replacement of the full live domain. No original site changes made.
