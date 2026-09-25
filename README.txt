TeleHeights website - deployment package
=========================================

Contents
  index.html            The website (single page)
  assets/               Logos, favicon, social-sharing image
  robots.txt            Search engine instructions
  sitemap.xml           Sitemap for search engines

How to publish
  1. Upload EVERYTHING in this folder (keep the "assets" folder beside index.html)
     to the web root of teleheights.com - usually "public_html" on cPanel hosting.
  2. Visit https://teleheights.com to confirm it loads.
  3. Make sure HTTPS (SSL) is switched on in your hosting control panel.

Notes
  - No database, PHP or build step is needed. It is plain HTML/CSS.
  - Fonts load from Google Fonts. If they are blocked, the site falls back to system fonts.
  - The page follows the visitor's light/dark mode setting automatically.
  - assets/logo-large.png is a high-resolution logo for other uses; the site does not need it.
  - Contact details (phones, email, offices) are near the bottom of index.html.
