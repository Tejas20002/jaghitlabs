# Jaghit Labs website

Home page for Jaghit Labs, a software and cloud studio in Bhuj, Kutch.

- `index.html`: home page with glass windows, a Dawn/Night switch and Three.js animation
- `classic.html`: simpler classic page (light and dark theme)
- `spatial.html`: redirects to the home page (old link)
- `img/`: project screenshots, and `og.jpg`, the preview image shown when the link is shared
- `sitemap.xml` and `robots.txt`: for search engines
- `CNAME`: tells GitHub Pages to serve the site at `jaghitlabs.com`

The site is live at https://jaghitlabs.com/ (GitHub Pages; DNS on Cloudflare). That address appears in the canonical link, the share tags and the business data of both pages, and in `sitemap.xml` and `robots.txt`.

Both pages are plain HTML, CSS and JavaScript with no build step. Open either file in a browser to view it.

`index.html` loads Three.js 0.160.0 from jsDelivr. Without internet it falls back to a CSS background.
