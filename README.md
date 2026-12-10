# 43DOU | Waterfront Card Shop

A self-contained, non-commerce static reconstruction using the supplied 16-route research handoff. No build dependencies or package installation needed.

## Preview / upload
1. Unzip into an empty folder. The website root is the folder containing `index.html`, `assets/`, `styles.css`, `site.js`, `blog/` and `vercel.json`.
2. Upload all files to a new GitHub repository (not the existing live site). Import that repository into Vercel as framework **Other**. Leave build and install commands blank; output directory is the repository root. The included Vercel configuration maps the original extensionless routes to their static page files. Alternatively upload the files to a static host that serves directory index.html.
3. Local preview: `python -m http.server 8000` from the website root, then visit `http://localhost:8000/` in a normal browser. Do not open the HTML by double-clicking it: the site uses root-relative paths.
4. On staging, verify navigation, routes, maps, directions, and canonical URLs. Do not connect the production domain until the excluded older article routes and asset permissions have been resolved. The canonical domain intentionally stays waterfrontcard.com for eventual migration. The verification folder is documentation, not application runtime content.

## What is included
- 16 finished HTML routes (6 primary pages and 10 newest articles), common CSS and JS, local media and custom cartography.
- Original public copy preserved from provided HTML, with new visual presentation, no e-commerce.
- `verification/`: exact text checks, route exclusions, test outcomes, screenshots, asset manifest and source licensing notes.

## Important scope and release constraints
Read `verification/QA-SUMMARY.md` before deployment. The source handoff specifically excludes older articles. Out-of-scope links point to the original live domain; do not replace the original domain until those routes are migrated or preserved by the hosting arrangement. Host and third-party integrations have not been verified. This package is a staging-ready static build of the supplied scope, not a complete verified cutover of the larger live site.
