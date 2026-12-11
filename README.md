# littlemiamilabs.com

The public website for Little Miami Labs: a plain home page and one privacy policy per product.

- `index.html`: home page with the product list.
- `clientcloak/index.html`: ClientCloak's product page, at /clientcloak/. Its two Add to Chrome buttons point to `STORE_LINK` until the store listing is live.
- `clientcloak/img/`: screenshots used on the product page.
- `guides/hide-client-names-screen-share/index.html`: the how-to article, at /guides/hide-client-names-screen-share/.
- `sitemap.xml` and `robots.txt`: help search engines find the pages.
- `clientcloak/privacy/index.html`: ClientCloak's privacy policy, served at https://littlemiamilabs.com/clientcloak/privacy/
- `final-pass/privacy/index.html` and `reqlist/privacy/index.html`: the same for Final Pass and Reqlist.
- `CNAME`: tells GitHub Pages to serve this site at littlemiamilabs.com.

To add another product's policy, copy `clientcloak/privacy/index.html` into a new `<product>/privacy/` folder, change the text, and add the product to the list in `index.html`.
