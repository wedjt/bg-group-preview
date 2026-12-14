BG Group - static copy of bg-group.com.eg
=========================================

Pages (identical to the live site)
  index.html      - Home            (live: /)
  catalogue.html  - Catalogue       (live: /?page_id=1545)
  contact.html    - Contact us      (live: /?page_id=943)
  404.html        - sends unknown URLs to the home page (what the WordPress site did)
  robots.txt

Everything the pages need is inside this folder: CSS, JavaScript, images, fonts
(self-hosted Tajawal, Roboto, Roboto Condensed, Elementor icons, Font Awesome)
and the two company-profile PDFs.

No WordPress
  No wp-admin, no admin-ajax, no REST API, no feeds, no emoji script, no
  Cloudflare beacon. Only the files the three pages actually load.

To publish
  Upload the whole folder to the web root of bg-group.com.eg
  (public_html on Hostinger). Nothing else is needed - no PHP, no database.
  Any static host works: Apache, Nginx, Netlify, Cloudflare Pages, GitHub Pages.

What stays external
  - The Catalogue page embeds the flipbook from online.fliphtml5.com. That is
    the digital catalogue and it stays a third-party embed.
  - Links to hearts-eg.com, bg-collection.com and the Facebook pages.
  - The contact page uses Cloudflare's e-mail obfuscation; the decoder script
    is included locally, so the addresses still turn into mailto links.

Fonts: only the modern .woff2 files are included (all current browsers use
them). The old .eot/.ttf/.woff/.svg copies are not, so old IE would fall back.
