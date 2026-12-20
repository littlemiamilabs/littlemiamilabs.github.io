# littlemiamilabs.com

The public website for Little Miami Labs: a plain home page and one privacy policy per product.

- `index.html`: home page with the product list.
- `clientcloak/index.html`: ClientCloak's product page, at /clientcloak/. Its two Add to Chrome buttons point to the Chrome Web Store listing.
- `clientcloak/img/`: screenshots used on the product page.
- `guides/<name>/index.html`: how-to articles, one folder each, at /guides/<name>/. Each ends with a More guides list; add new guides to those lists and to `sitemap.xml`.
- `sitemap.xml` and `robots.txt`: help search engines find the pages.
- `clientcloak/privacy/index.html`: ClientCloak's privacy policy, served at https://littlemiamilabs.com/clientcloak/privacy/
- `final-pass/privacy/index.html` and `reqlist/privacy/index.html`: the same for Final Pass and Reqlist.
- `style.css`: the one stylesheet, in the Little Miami Labs brand (IBM Plex type, paper background, river green links and buttons). Every page starts with the same `site-header` line.
- `fonts/`: IBM Plex Sans and Mono (woff2) with their license, `OFL.txt`.
- `img/`: the company mark and lockup, and `img/icons/<product>.svg` for the home page list.
- `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`: browser and phone icons, linked from every page.
- `CNAME`: tells GitHub Pages to serve this site at littlemiamilabs.com.

To add another product's policy, copy `clientcloak/privacy/index.html` into a new `<product>/privacy/` folder, change the text, and add the product to the list in `index.html`.
